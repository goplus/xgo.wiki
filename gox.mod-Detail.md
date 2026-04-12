## Overview
 
`gox.mod` is the module configuration file for **XGo** (formerly known as Go+), analogous to `go.mod` in standard Go projects. It defines XGo language version requirements and — most importantly — declares **classfile frameworks**: the project structure, work classes, package dependencies, and auto-imports that power XGo's domain-specific programming model.
 
> **Note:** In older versions of XGo, this file was named `gop.mod`. The `gop` directive is still accepted as an alias for backward compatibility.
 
---
 
## File Structure
 
A `gox.mod` file is composed of a small set of directives. Each directive occupies one line (or a line block). The supported directives are:
 
| Directive | Scope | Purpose |
|-----------|-------|---------|
| `xgo`     | File  | Declares the required XGo version |
| `project` | File  | Declares a classfile project entry point |
| `class`   | Project | Declares a work class within the current project |
| `import`  | Project | Declares auto-imported packages for the current project |
 
---
 
## Directives
 
### `xgo` — XGo Version
 
```
xgo <version>
```
 
Specifies the minimum XGo language version required by this module. The version must follow the `1.x` or `1.x.y` format.
 
**Example:**
```
xgo 1.6.0
```
 
The directive was historically also written as `gop` and is still accepted under that name.
 
---
 
### `project` — Project Declaration
 
```
project [*.projExt ProjectClass] classFilePkgPath ...
```
 
Declares a classfile project. A project defines the entry-point file extension, the Go class that represents the project, and one or more Go package paths that implement the classfile framework.
 
**Arguments:**
 
| Argument | Required | Description |
|----------|----------|-------------|
| `*.projExt` or `*_projTag.gox` | Optional | Glob pattern for the project file extension (e.g. `main.spx`, `*_app.gox`) |
| `ProjectClass` | Required if ext given | The Go type name used as the project class (e.g. `Game`) |
| `classFilePkgPath ...` | Required | One or more Go package import paths; the first is the primary classfile package |
 
**Examples:**
```
# Project with extension and class
project main.spx Game github.com/goplus/spx/v2 math
 
# Project with package path only (no dedicated entry file)
project github.com/example/myframework
```
 
**Extension formats:**
 
The project extension (`*.projExt`) can be expressed in several forms:
 
| Pattern | Meaning |
|---------|---------|
| `main.spx` | Only `main.spx` is a project file |
| `*.spx` | Any `.spx` file is a project file |
| `main_yap.gox` | Only `main_yap.gox` is a project file |
| `*_yap.gox` | Any `*_yap.gox` file is a project file |
 
---
 
### `class` — Work Class Declaration
 
```
class [-embed] [-prefix=Prefix] *.workExt WorkClass [WorkPrototype]
```
 
Declares a **work class** within the most recently declared `project`. A work class represents the individual actor or object type (e.g. a sprite in a game) that operates within the project. Multiple `class` directives can follow a single `project`.
 
**Flags:**
 
| Flag | Description |
|------|-------------|
| `-embed` | The class instance is embedded in the project struct (composition via embedding) |
| `-prefix=Prefix` | Attaches a name prefix to the work class |
 
**Arguments:**
 
| Argument | Required | Description |
|----------|----------|-------------|
| `*.workExt` or `*_workTag.gox` | Required | Glob pattern for work class source files (e.g. `*.spx`, `*_cmd.gox`) |
| `WorkClass` | Required | The Go type name of the work class (e.g. `SpriteImpl`) |
| `WorkPrototype` | Optional | The prototype type when multiple work classes share the same extension |
 
**Example:**
```
class -embed *.spx SpriteImpl
```
 
This declares that every `*.spx` file (other than the project entry file) is compiled as a `SpriteImpl` work class, and that the class instance is embedded into the project.
 
---
 
### `import` — Auto-Import Declaration
 
```
import [name] pkgPath
```
 
Declares a package to be **automatically imported** into every source file of the current project. This allows classfile frameworks to inject utility packages transparently.
 
**Arguments:**
 
| Argument | Required | Description |
|----------|----------|-------------|
| `name` | Optional | Local alias for the imported package |
| `pkgPath` | Required | The Go package import path |
 
**Example:**
```
project .yap YapApp github.com/goplus/yap
 
import "github.com/goplus/yap/test"
```
 
---
 
## Real-World Example: SPX Game Framework
 
The following is the `gox.mod` configuration for the **spx** classfile framework, which powers XGo's 2D game programming environment:
 
```
xgo 1.6.0
 
project main.spx Game github.com/goplus/spx/v2 math
 
class -embed *.spx SpriteImpl
```
 
### What this means
 
1. **`xgo 1.6.0`** — This module requires XGo version 1.6.0 or later.
 
2. **`project main.spx Game github.com/goplus/spx/v2 math`**
   - The file `main.spx` is the **project entry point**.
   - It is compiled as a `Game` class (from `github.com/goplus/spx/v2`).
   - The `math` standard library package is also part of the classfile's package set.
 
3. **`class -embed *.spx SpriteImpl`**
   - Every other `*.spx` file in the project (i.e., files that are *not* `main.spx`) is compiled as a `SpriteImpl` work class.
   - The `-embed` flag means each sprite instance is embedded directly into the `Game` project struct, enabling direct method calls between the game and its sprites.
 
### Typical project layout
 
```
mygame/
├── gox.mod         # classfile configuration
├── main.spx        # project file → compiled as Game
├── Cat.spx         # work file → compiled as SpriteImpl
└── Dog.spx         # work file → compiled as SpriteImpl
```
 
---
 
## `project` vs `class`: IsProj Logic
 
When the XGo toolchain encounters a `.spx` source file, it determines whether the file is a **project file** or a **work class file** using the following rule (see `IsProj` in the source):
 
- If the file's extension matches a declared **work class** extension (`*.spx`), it is a work file — **unless** it also matches the project extension and its filename is `main<ext>` (e.g. `main.spx`).
- Otherwise it is treated as a project file.
 
In short: `main.spx` → `Game` (project); `Anything.spx` → `SpriteImpl` (work class).
 
---
 
## Parsing Behaviour
 
`gox.mod` reuses the low-level syntax of `go.mod` (via `golang.org/x/mod/modfile`) but defines its own set of directives on top. Two parse modes are available:
 
| Function | Behaviour |
|----------|-----------|
| `Parse`  | Strict mode — unknown directives produce an error |
| `ParseLax` | Lenient mode — unknown directives are silently ignored (used for dependency modules) |
 
This design mirrors the Go toolchain's own philosophy: strict parsing for the main module, lenient parsing for transitive dependencies, ensuring forward compatibility as new directives are introduced.
 
---
 
## Summary
 
`gox.mod` is the heart of XGo's classfile system. By combining a handful of expressive directives — `project`, `class`, and `import` — framework authors can define rich, type-safe, domain-specific programming environments (games, web servers, data pipelines, etc.) that XGo source files compile into directly, without any boilerplate.