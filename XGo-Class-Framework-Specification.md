An XGo class framework project typically consists of one **project class** and one or more **work classes**. The framework is configured via a `gox.mod` file that declares how classfiles map to base types, and how the compiler should wire them together at build time.

---

## Core Concepts

### Project Class

The **project class** is the entry point of a classframework application. It is declared in the `gox.mod` file using the `project` directive. XGo compiles any top-level (global) code in the project classfile into a `MainEntry` function, which serves as the application entry point.

### Work Class

**Work classes** implement the units of functionality (e.g., sprites, commands, HTTP handlers, MCP tools). They are declared in `gox.mod` using `class` directives. Top-level code in a work classfile is compiled into a `Main` function. Work classes may optionally be auto-embedded into the project class.

### Template Recv Method

The framework wires the project class to its work classes through a **Template Recv Method** — a specially named Go function (prefixed `XGot_` or `Gopt_`) that the XGo compiler recognizes and uses to synthesize the project class's `Main` method. This function receives the project class instance (satisfying some interface) and all work class instances (satisfying another interface or grouped by type).

---

## `gox.mod` Directives

```
project <filePattern> <BaseType> <importPath> [extraImports...]
class [-embed] [-prefix=<prefix>] <filePattern> <BaseType> [ProtocolType]
```

| Field | Description |
|---|---|
| `filePattern` | Glob pattern matching the classfile names (e.g., `main.spx`, `*_cmd.gox`) |
| `BaseType` | The Go type (from the framework package) that the class automatically embeds |
| `importPath` | Go import path providing the base types |
| `-embed` | Auto-embeds work class instances as fields in the project class |
| `-prefix=<prefix>` | Prepends a prefix to the generated work class type name |
| `ProtocolType` | (for multi-kind work classes) The interface protocol identifying this class category |

---

## Examples

### 1. spx — 2D Game Engine

**Repository:** `github.com/goplus/spx`

#### `gox.mod`

```go.mod
xgo 1.7

project main.spx Game github.com/goplus/spx/v2 math

class -embed *.spx SpriteImpl
```

#### Semantics

- `main.spx` is the **project classfile**; its class automatically embeds `spx.Game`.
- All other `*.spx` files are **work classfiles**; each embeds `spx.SpriteImpl`.
- The `-embed` flag causes the XGo compiler to auto-embed each work class instance as a field in the project class.

#### Example Project Structure

```
main.spx        // Game entry
Bullet.spx      // Bullet sprite
Enemy.spx       // Enemy sprite
MyAircraft.spx  // Player sprite
```

#### Generated Go Code (simplified)

```go
// main.spx → project class

type Game struct {
    spx.Game           // embedded base
    Bullet     *Bullet
    Enemy      *Enemy
    MyAircraft *MyAircraft
}

func (this *Game) MainEntry() { ... }

func (this *Game) Main() {
    // synthesized by XGo compiler
    bullet     := new(Bullet)
    enemy      := new(Enemy)
    myAircraft := new(MyAircraft)
    spx.XGot_Game_Main(this, bullet, enemy, myAircraft)
}

// Bullet.spx → work class

type Bullet struct {
    spx.SpriteImpl
    *Game
}

func (this *Bullet) Main() { ... }

// (Enemy and MyAircraft follow the same pattern)

// Global entry

func main() {
    new(Game).Main()
}
```

#### Template Recv Method

```go
func XGot_Game_Main(game Gamer, sprites ...Sprite)
```

- `Gamer` — interface satisfied by the project class (`*Game`).
- `Sprite` — interface satisfied by every work class (`*Bullet`, `*Enemy`, `*MyAircraft`).

The XGo compiler synthesizes `(*Game).Main` to:
1. Instantiate all work classes.
2. Initialize the `-embed` fields on the project class.
3. Call `XGot_Game_Main(this, bullet, enemy, myAircraft)`.

The framework's `XGot_Game_Main` implementation then loads resources and calls each sprite's `Main` function.

---

### 2. cobra — CLI Tool Framework

**Repository:** `github.com/goplus/cobra`

#### `gox.mod`

```go.mod
xgo 1.7

project *_app.gox App github.com/goplus/cobra/xcmd

class -prefix=Cmd_ *_cmd.gox Command
```

#### Semantics

- `*_app.gox` — project classfile; embeds `xcmd.App`.
- `*_cmd.gox` — work classfiles; each embeds `xcmd.Command`. The `-prefix=Cmd_` option prepends `Cmd_` to each generated type name (e.g., `run_cmd.gox` → type `Cmd_run`).

#### Template Recv Method

```go
func XGot_App_Main(app iAppProto, cmds ...iCommandProto)
```

#### Custom `Main` Signature for Work Classes

`iCommandProto` specifies a non-default signature for the work class `Main` function:

```go
type iCommandProto interface {
    ...
    Main(fname string)
}
```

The XGo compiler recognizes this and generates the work class `Main` with the matching signature, including an automatic call to the base class `Main`:

```go
type Cmd_run struct {
    xcmd.Command
    *xcmd.App
}

func (this *Cmd_run) Main(_xgo_arg0 string) {
    this.Command.Main(_xgo_arg0) // base class call, synthesized by compiler
    ...                          // user code
}
```

The same mechanism applies to the project class `MainEntry`: when the framework defines a custom `MainEntry` signature, the compiler synthesizes the base class call automatically.

---

### 3. yap — Web Development Framework

**Repository:** `github.com/goplus/yap`

#### `gox.mod`

```go.mod
xgo 1.7

project *.yap AppV2 github.com/goplus/yap

class *.yap Handler
```

#### Template Recv Method

```go
func XGot_AppV2_Main(app AppType, handlers ...iHandlerProto)
```

#### Custom `Main` Signature for Work Classes

```go
type iHandlerProto interface {
    ...
    Main(ctx *Context)
}
```

Each handler work class has its `Main` function synthesized with the `*Context` parameter, following the same pattern as cobra.

---

### 4. mcp — MCP Server Framework

**Repository:** `github.com/goplus/mcp`

#### `gox.mod`

```go.mod
xgo 1.7

project *_mcp.gox MCPApp github.com/goplus/mcp/server

class *_res.gox    ResourceApp ResourceProto
class *_tool.gox   ToolApp     ToolProto
class *_prompt.gox PromptApp   PromptProto
```

#### Semantics

- `*_mcp.gox` — project classfile; embeds `server.MCPApp`.
- Three categories of work classfile, distinguished by filename suffix and protocol type:

| Suffix | Base Type | Protocol |
|---|---|---|
| `*_res.gox` | `server.ResourceApp` | `ResourceProto` |
| `*_tool.gox` | `server.ToolApp` | `ToolProto` |
| `*_prompt.gox` | `server.PromptApp` | `PromptProto` |

When multiple `class` directives appear, each carries an extra **ProtocolType** argument. The XGo compiler uses this to group work class instances by kind.

#### Template Recv Method

```go
func Gopt_MCPApp_Main(
    app       iAppProto,
    resources []ResourceProto,
    tools     []ToolProto,
    prompts   []PromptProto,
)
```

Unlike the single variadic parameter used in `spx`, `cobra`, and `yap`, this method accepts **three separate slices**, one per work class category. The XGo compiler collects work class instances by their declared protocol type and passes them into the corresponding slice arguments.

---

## Summary Comparison

| Framework | Project Pattern | Work Pattern(s) | Work Class Modifier | Main Grouping |
|---|---|---|---|---|
| **spx** | `main.spx` | `*.spx` | `-embed` | Single variadic |
| **cobra** | `*_app.gox` | `*_cmd.gox` | `-prefix=Cmd_` | Single variadic |
| **yap** | `*.yap` | `*.yap` | — | Single variadic |
| **mcp** | `*_mcp.gox` | `*_res.gox`, `*_tool.gox`, `*_prompt.gox` | Protocol types | Three typed slices |

---

## Compiler Behavior Summary

1. **Type synthesis** — For each classfile, the compiler generates a struct type embedding the declared base type, plus a pointer to the project class.
2. **`Main` / `MainEntry` synthesis** — The compiler generates the entry functions, forwarding to the base class when the framework specifies a custom interface signature.
3. **Embedding** — When `-embed` is set, each work class instance is stored as a named field on the project class struct.
4. **Prefix** — When `-prefix=<P>` is set, the generated type name is `P + <classfile stem>`.
5. **Template Recv Method dispatch** — The compiler synthesizes the project class `Main` to instantiate all work classes and call the framework-provided `XGot_`/`Gopt_` function, grouping instances by protocol type when multiple `class` directives are present.
