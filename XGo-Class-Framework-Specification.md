## What Is a Class Framework?

A **class framework** in XGo is a reusable application skeleton that defines the structure of a program through two roles:

- A **project class** — the singleton root of the application. There is exactly one per project.
- One or more **work class** kinds — the units of work the application is composed of. A project typically has multiple instances of these.

The framework author writes the scaffolding (base types, lifecycle orchestration, resource management) in plain Go. The application developer fills in the classfiles — lightweight XGo source files that contain only the domain-specific logic. The XGo compiler handles all the wiring automatically.

---

## The `gox.mod` File

Every class framework ships a `gox.mod` file that tells the XGo compiler how to interpret classfiles in a project. It uses two directives:

```
project <filePattern> <BaseType> <importPath> [extraImports...]
class   [flags] <filePattern> <BaseType> [ProtocolType]
```

The `project` directive registers the project classfile pattern and its base type. The `class` directive (which may appear multiple times) registers work classfile patterns. Optional flags modify how the compiler processes a class kind:

| Flag | Effect |
|---|---|
| `-embed` | Auto-declare each work class instance as a named field on the project class struct |
| `-prefix=<P>` | Prepend `P` to the generated type name of every work class in this kind |

### File Pattern Constraint

The `<filePattern>` used in `gox.mod` must be a **dedicated suffix** for the framework — either a custom extension (e.g. `*.spx`, `*.yap`) or the `*_<class>.gox` form (e.g. `*_script.gox`). Using the bare `*.gox` pattern is not permitted, because `.gox` is a shared suffix that multiple class frameworks may register simultaneously in the same project. A dedicated suffix guarantees unambiguous ownership of all matching files by a single framework.

When a framework defines **multiple work class kinds**, each `class` directive carries a `ProtocolType` argument — an interface that identifies instances of that kind. The compiler uses this to route instances into the correct parameter of the Template Recv Method (see below).

---

## What the Compiler Generates

Given the `gox.mod` declarations and the user's classfiles, the XGo compiler automatically produces:

### 1. A struct type for each classfile

Each project classfile becomes a struct that embeds the declared `BaseType`. Each work classfile becomes a struct that embeds its own `BaseType` and holds a pointer back to the project class instance.

If `-embed` is set, the project class struct also gets one field per work class instance, named after the work class type.

### 2. Entry functions

- Top-level code in the **project classfile** is compiled into `MainEntry()`.
- Top-level code in each **work classfile** is compiled into `Main()`.

The compiler automatically inserts a call to the base class `Main` (or `MainEntry`) before the user code runs, whenever the base type itself implements that entry function. This happens unconditionally — it is not triggered by having a custom signature. The `ProtocolType` interface serves a separate purpose: it defines the expected signature of `Main` so that the compiler can generate the correct method prototype for the work class.

### 3. A synthesized project `Main`

The compiler synthesizes a `Main` method on the project class. It:

1. Instantiates all work class objects.
2. Initialises the `-embed` fields on the project class (if applicable).
3. Calls the framework's **Template Recv Method**, passing in the project instance and all work class instances.

### 4. A global entry point

```go
func main() {
    new(ProjectClass).Main()
}
```

---

## The Template Recv Method

The **[Template Recv Method](https://github.com/goplus/xgo/blob/main/doc/template-recv-method.md)** is the hook the framework author writes to receive control after the compiler has assembled everything. It is a Go function whose name follows the convention `XGot_<BaseType>_Main` (or `Gopt_<BaseType>_Main`).

Its signature encodes the framework's structural contract:

```go
// Single work class kind — variadic
func XGot_Game_Main(app Gamer, sprites ...Sprite)

// Multiple work class kinds — one slice per kind
func Gopt_MCPApp_Main(app iAppProto, resources []ResourceProto, tools []ToolProto, prompts []PromptProto)
```

The compiler reads this signature to know how many kinds of work classes exist, and how to group instances when calling the method. The framework implementation of this function handles the rest: setting up the runtime, loading resources, calling each work class's `Main`, and so on.

---

## Examples

### spx — 2D Game Engine

`github.com/goplus/spx`

#### `gox.mod`

```go.mod
xgo 1.7

project main.spx Game github.com/goplus/spx/v2 math

class -embed *.spx SpriteImpl
```

This declares:

- `main.spx` is the project classfile; its class automatically embeds `spx.Game`. Top-level code in `main.spx` becomes the body of `MainEntry`.
- All other `*.spx` files are work classfiles; each embeds `spx.SpriteImpl`. Top-level code becomes the body of `Main`. The `-embed` flag causes each work class instance to be declared as a named field on the project class.

#### Example project

A "Aircraft War" game might have:

```
main.spx        // game loop and setup
Bullet.spx      // bullet behaviour
Enemy.spx       // enemy behaviour
MyAircraft.spx  // player behaviour
```

#### Generated Go code

```go
// From main.spx — project class

type Game struct {
    spx.Game           // embedded base type
    Bullet     *Bullet // auto-generated by -embed
    Enemy      *Enemy
    MyAircraft *MyAircraft
    ... // user defined members in main.spx
}

func (this *Game) MainEntry() {
    ... // user code from main.spx
}

// Synthesized by the XGo compiler:
func (this *Game) Main() {
    bullet     := new(Bullet)
    enemy      := new(Enemy)
    myAircraft := new(MyAircraft)
    // initialise -embed fields
    this.Bullet     = bullet
    this.Enemy      = enemy
    this.MyAircraft = myAircraft
    // call the Template Recv Method
    spx.XGot_Game_Main(this, bullet, enemy, myAircraft)
}

// From Bullet.spx — work class

type Bullet struct {
    spx.SpriteImpl // embedded base type
    *Game          // pointer back to project instance
    ...            // user defined members in Bullet.spx
}

func (this *Bullet) Main() {
    ... // user code from Bullet.spx
}

// Enemy and MyAircraft follow the same pattern.

// Global entry point

func main() {
    new(Game).Main()
}
```

#### Template Recv Method

```go
func XGot_Game_Main(game Gamer, sprites ...Sprite)
```

`Gamer` is the interface satisfied by `*Game`; `Sprite` is the interface satisfied by every work class (`*Bullet`, `*Enemy`, `*MyAircraft`). All sprite instances are passed together as a single variadic. The engine implementation loads each sprite's resources and calls its `Main` to run its behaviour loop.

---

### cobra — CLI Tool Framework

`github.com/goplus/cobra`

#### `gox.mod`

```go.mod
xgo 1.7

project *_app.gox App github.com/goplus/cobra/xcmd

class -prefix=Cmd_ *_cmd.gox Command
```

This declares:

- `*_app.gox` is the project classfile pattern; the class embeds `xcmd.App`.
- `*_cmd.gox` files are work classfiles; each embeds `xcmd.Command`. The `-prefix=Cmd_` flag prepends `Cmd_` to each generated type name. For example, `run_cmd.gox` produces type `Cmd_run` rather than `run`, avoiding collisions with common identifiers.

#### Example project

```
myapp_app.gox   // application entry
run_cmd.gox     // "run" subcommand
build_cmd.gox   // "build" subcommand
```

#### Custom `Main` signature

The `xcmd.Command` base type implements `iCommandProto`:

```go
type iCommandProto interface {
    ...
    Main(fname string)
}
```

By defining this interface, the framework tells the compiler that every work class `Main` must accept a `string` argument. The compiler generates accordingly, and also inserts a call to the base class `Main` first, since `xcmd.Command` itself implements `Main`:

```go
type Cmd_run struct {
    xcmd.Command
    *xcmd.App
}

func (this *Cmd_run) Main(_xgo_arg0 string) {
    this.Command.Main(_xgo_arg0) // base class call, auto-inserted by compiler
    ...                          // user code from run_cmd.gox
}
```

The same mechanism works for the project class: if the framework defines a custom `MainEntry` signature via a protocol interface, the compiler synthesises the base class call there too.

#### Template Recv Method

```go
func XGot_App_Main(app iAppProto, cmds ...iCommandProto)
```

`iAppProto` is satisfied by the project class; `iCommandProto` is satisfied by every `Cmd_*` work class. The framework implementation registers each command with the underlying `cobra.Command` infrastructure and launches the CLI.

---

### yap — Web Framework

`github.com/goplus/yap`

#### `gox.mod`

```go.mod
xgo 1.7

project main.yap AppV2 github.com/goplus/yap

class *.yap Handler
```

#### Custom `Main` signature

`iHandlerProto` specifies:

```go
type iHandlerProto interface {
    ...
    Main(ctx *Context)
}
```

Every handler's `Main` is generated with a `*Context` parameter, giving each handler direct access to the HTTP request and response. As with cobra, the compiler inserts a call to the base class `Main` automatically if `yap.Handler` implements it.

#### Template Recv Method

```go
func XGot_AppV2_Main(app AppType, handlers ...iHandlerProto)
```

The framework receives all handler instances and registers their routes, then starts the HTTP server.

---

### mcp — MCP Server Framework

`github.com/goplus/mcp`

#### `gox.mod`

```go.mod
xgo 1.7

project *_mcp.gox MCPApp github.com/goplus/mcp/server

class *_res.gox    ResourceApp ResourceProto
class *_tool.gox   ToolApp     ToolProto
class *_prompt.gox PromptApp   PromptProto
```

This declares:

- `*_mcp.gox` is the project classfile; it embeds `server.MCPApp`.
- There are **three distinct work class kinds**, each with its own file suffix, base type, and protocol interface:

| File suffix | Base type | Protocol |
|---|---|---|
| `*_res.gox` | `server.ResourceApp` | `ResourceProto` |
| `*_tool.gox` | `server.ToolApp` | `ToolProto` |
| `*_prompt.gox` | `server.PromptApp` | `PromptProto` |

#### Example project

```
MyServer_mcp.gox    // MCP server entry
Files_res.gox       // resource: file listing
Search_tool.gox     // tool: search
Summarize_tool.gox  // tool: summarize
Greet_prompt.gox    // prompt: greeting template
```

#### Generated Go code

```go
// From myserver_mcp.gox — project class

type MyServer struct {
    server.MCPApp
}

func (this *MyServer) MainEntry() {
    ... // user code from myserver_mcp.gox
}

// Synthesized by the XGo compiler:
func (this *MyServer) Main() {
    filesRes      := new(Files)
    searchTool    := new(Search)
    summarizeTool := new(Summarize)
    greetPrompt   := new(Greet)

    server.Gopt_MCPApp_Main(this,
        []server.ResourceProto{filesRes},
        []server.ToolProto{searchTool, summarizeTool},
        []server.PromptProto{greetPrompt},
    )
}

// From search_tool.gox — work class

type Search struct {
    server.ToolApp
    *MyServer
}

func (this *Search) Main() {
    ... // user code from search_tool.gox
}

// Resources and prompts follow the same pattern with their respective base types.
```

#### Template Recv Method

```go
func Gopt_MCPApp_Main(
    app       iAppProto,
    resources []ResourceProto,
    tools     []ToolProto,
    prompts   []PromptProto,
)
```

This is the key structural difference from the previous frameworks. Because the MCP protocol distinguishes resources, tools, and prompts at runtime, the framework needs to receive them as separate typed slices rather than a single variadic. The compiler groups each work class instance by its declared `ProtocolType` and passes them into the corresponding slice argument. The framework implementation then registers each group with the MCP server accordingly.

---

## Framework Design Patterns at a Glance

| Concern | Mechanism |
|---|---|
| Grouping all work classes together | Single variadic parameter in Template Recv Method |
| Distinguishing work class kinds at runtime | Multiple `class` directives + `ProtocolType` + typed slice parameters |
| Accessing work instances from the project class | `-embed` flag |
| Avoiding type name collisions | `-prefix=<P>` flag |
| Custom `Main` / `MainEntry` parameter signature | `ProtocolType` interface declares the desired signature |
| Auto-calling base class entry functions | Compiler inserts the call unconditionally when the base type implements the entry function |
