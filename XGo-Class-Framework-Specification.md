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

The **Template Recv Method** is the hook the framework author writes to receive control after the compiler has assembled everything. It is a Go function whose name follows the convention `XGot_<BaseType>_Main` (or `Gopt_<BaseType>_Main`).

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

```go.mod
xgo 1.7

project main.spx Game github.com/goplus/spx/v2 math

class -embed *.spx SpriteImpl
```

A game has one `main.spx` (the game loop) and any number of sprite files. The `-embed` flag means each sprite type becomes a named field on `Game`, so `Game.Bullet`, `Game.Enemy`, etc. are accessible directly.

The Template Recv Method:

```go
func XGot_Game_Main(game Gamer, sprites ...Sprite)
```

Single variadic parameter — all sprite instances are passed together. The engine then calls each sprite's `Main` concurrently to run their behaviour loops.

---

### cobra — CLI Tool Framework

`github.com/goplus/cobra`

```go.mod
xgo 1.7

project *_app.gox App github.com/goplus/cobra/xcmd

class -prefix=Cmd_ *_cmd.gox Command
```

Each subcommand lives in a `*_cmd.gox` file. The `-prefix=Cmd_` flag avoids type name collisions: `run_cmd.gox` generates type `Cmd_run`, not `run`.

The framework defines a non-default work class `Main` signature:

```go
type iCommandProto interface {
    Main(fname string)
}
```

So the compiler generates each subcommand's `Main` as `Main(fname string)`, and prepends a call to `this.Command.Main(fname)` automatically — no boilerplate for the user to write.

Template Recv Method:

```go
func XGot_App_Main(app iAppProto, cmds ...iCommandProto)
```

---

### yap — Web Framework

`github.com/goplus/yap`

```go.mod
xgo 1.7

project *.yap AppV2 github.com/goplus/yap

class *.yap Handler
```

Handlers have a `Main(ctx *Context)` signature specified by the framework, so each handler automatically receives the request context. The Template Recv Method:

```go
func XGot_AppV2_Main(app AppType, handlers ...iHandlerProto)
```

---

### mcp — MCP Server Framework

`github.com/goplus/mcp`

```go.mod
xgo 1.7

project *_mcp.gox MCPApp github.com/goplus/mcp/server

class *_res.gox    ResourceApp ResourceProto
class *_tool.gox   ToolApp     ToolProto
class *_prompt.gox PromptApp   PromptProto
```

This framework introduces **multiple work class kinds**. Three `class` directives register three file patterns, each with its own base type and protocol interface. The compiler groups instances by protocol and passes them as separate slices:

```go
func Gopt_MCPApp_Main(
    app       iAppProto,
    resources []ResourceProto,
    tools     []ToolProto,
    prompts   []PromptProto,
)
```

This is the key structural difference from the single-variadic pattern used by `spx`, `cobra`, and `yap`: when a framework needs to distinguish between kinds of work classes at runtime, it declares multiple `class` directives and uses typed slices in the Template Recv Method instead of a single variadic.

---

## Framework Design Patterns

| Concern | Mechanism |
|---|---|
| Grouping all work classes together | Single variadic parameter in Template Recv Method |
| Distinguishing work class kinds | Multiple `class` directives + `ProtocolType` + typed slice parameters |
| Accessing work instances from the project class | `-embed` flag |
| Avoiding type name collisions | `-prefix=<P>` flag |
| Customising `Main` / `MainEntry` signature | Framework defines interface with the desired signature; compiler synthesises the call |
