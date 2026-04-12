## 1. Summary
 
This proposal introduces a new `pack` directive to `gox.mod`, enabling classfile framework packages to declare that an asset directory should be automatically packed (via `xgo pack`) before an XGo project is run, built, or tested. The `pack` directive is **project-scoped** — it follows a `project` declaration and applies exclusively to that project, just like `class` and `import`. At most one `pack` directive is permitted per `project` block. When the toolchain detects a `pack` directive in the resolved `gox.mod`, it invokes `xgo pack` on the specified directory prior to compilation, ensuring that `index_pack.*` configuration files are always present and up to date at runtime.
 
---
 
## 2. Motivation
 
### 2.1 Background
 
`xgo pack` merges a tree of scattered `index.*` configuration files into a single `index_pack.*` file, eliminating many small filesystem or network round-trips when loading asset metadata at runtime. This is especially important for web-deployed XGo applications (e.g., games built on the `spx` framework) where latency is sensitive to the number of individual resource fetches.
 
### 2.2 Problem
 
Currently, calling `xgo pack` is a **manual, out-of-band step**. There is no mechanism for a classfile framework to declare that packing is required, or to specify which directory should be packed. As a result:
 
- Developers frequently forget to run `xgo pack` before `xgo run`, leading to stale or missing `index_pack.*` files.
- CI pipelines must be configured separately and redundantly to invoke `xgo pack`, duplicating knowledge that the framework itself already possesses.
- New users following a framework's getting-started guide face an unexpected extra step with no clear diagnostic when they skip it.
 
### 2.3 Solution
 
Because `gox.mod` already serves as the canonical metadata file for classfile framework configuration, it is the natural place to declare that a project using the framework requires asset packing. The `pack` directive is placed inside a `project` block — alongside `class` and `import` — because the asset directory to pack is a property of that specific classfile project type, not a global property of the framework module. This scoping also makes the directive's intent unambiguous in `gox.mod` files that declare multiple `project` entries.
 
---
 
## 3. Proposal
 
### 3.1 New Directive: `pack`
 
```
pack <directory>
```
 
**Scope:** Project-scoped. Must appear after a `project` declaration and before the next `project` declaration (or end of file). It is a sibling of `class` and `import` within the same project block.
 
**Constraint:** At most **one** `pack` directive is permitted per `project`. A second `pack` within the same project block is a parse error.
 
**Argument:**
 
| Argument | Required | Description |
|----------|----------|-------------|
| `directory` | Required | A path, **relative to the `go.mod` file of the user's project**, that `xgo pack` should be invoked on. |
 
### 3.2 Updated Directive Table
 
The full set of directives recognized in `gox.mod`, including the new one:
 
| Directive | Scope   | Purpose |
|-----------|---------|---------|
| `xgo`     | File    | Declares the required XGo version |
| `project` | File    | Declares a classfile project entry point |
| `class`   | Project | Declares a work class within the current project |
| `import`  | Project | Declares auto-imported packages for the current project |
| `pack`    | Project | Declares the asset directory to pack before running the project |
 
### 3.3 Syntax Example
 
```
xgo 1.6.0
 
project main.spx Game github.com/goplus/spx/v2 math
 
class -embed *.spx SpriteImpl
pack assets
```
 
This tells the XGo toolchain: when running (or building) any project that uses the `spx` classfile framework, invoke `xgo pack assets` relative to that project's root directory before compilation.
 
### 3.4 Multiple Projects in One `gox.mod`
 
When a `gox.mod` declares multiple `project` blocks, each may independently declare its own `pack` directory (or none at all):
 
```
xgo 1.6.0
 
project main.spx Game github.com/goplus/spx/v2 math
 
class -embed *.spx SpriteImpl
pack assets
 
project .yap YapApp github.com/goplus/yap
 
import "github.com/goplus/yap/test"
# no pack directive — this project needs no asset packing
```
 
The toolchain packs only the directory declared for the matched project's classfile type.
 
---
 
## 4. Toolchain Behavior
 
### 4.1 Trigger Points
 
The `pack` directive is honored by the following toolchain commands:
 
| Command | Behavior |
|---------|----------|
| `xgo run` | Packs before running. |
| `xgo build` | Packs before building. |
| `xgo install` | Packs before installing. |
| `xgo test` | Packs before testing. |
 
The `pack` step is **not** triggered by `xgo fmt`, `xgo vet`, `xgo mod`, or other non-compilation commands.
 
### 4.2 Execution Order
 
For any invocation that triggers packing, the toolchain follows this order:
 
1. Resolve the project's `go.mod` and identify all `//xgo:class` dependencies.
2. For each such dependency, locate and parse its `gox.mod`.
3. Identify which `project` block applies to the current project's source files (based on file extension matching).
4. If that `project` block contains a `pack` directive, resolve the target directory relative to the project's `go.mod` location and invoke `xgo pack <directory>`.
5. Proceed with compilation.
 
Because `pack` is project-scoped, the toolchain invokes at most one `xgo pack` call per resolved `gox.mod` — the one associated with the matched project.
 
### 4.3 Staleness Check and Incremental Behavior
 
To avoid redundant work on repeated `xgo run` calls, the toolchain performs a **staleness check** before invoking `xgo pack`:
 
- If `index_pack.*` already exists in the target pack-root directory and its modification time is **newer** than every `index.*` file in the subtree, packing is skipped for that root.
- Otherwise, `xgo pack` is invoked.
 
This mirrors the behavior of existing incremental compilation and keeps `xgo run` fast for the common case where assets have not changed.
 
### 4.4 Path Resolution
 
The `directory` argument in a `pack` directive is always resolved **relative to the directory containing the user project's `go.mod`** — not relative to the framework's own package directory or the module cache. This is consistent with the principle that `gox.mod` configures the structure of user projects.
 
**Example:**
 
Given a project at `/home/user/mygame/go.mod` and the directive `pack assets`, the toolchain invokes:
 
```
xgo pack /home/user/mygame/assets
```
 
### 4.5 Missing Directory Handling
 
| Condition | Behavior |
|-----------|----------|
| Target directory does not exist | Non-fatal warning; packing is skipped. |
| Target directory contains no `index.*` files | Follows existing `xgo pack` behavior (warning; no output produced). |
| `xgo pack` fails on the target directory | Fatal error; compilation does not proceed; error message includes the directory path and the underlying pack error. |
 
---
 
## 5. `gox.mod` Grammar Changes
 
The updated (simplified) grammar for `gox.mod`. `PackDir` is added as a project-level directive alongside `ClassDir` and `ImportDir`:
 
```
GoxMod       = XgoDir? ProjectBlock*
ProjectBlock = ProjectDir ProjectItem*
ProjectItem  = ClassDir | ImportDir | PackDir
 
PackDir      = "pack" Directory
Directory    = string   // relative path, forward-slash separated, no ".." components
```
 
**Constraints enforced at parse time:**
 
- A `pack` directive appearing before any `project` declaration is a parse error.
- A second `pack` directive within the same `project` block is a parse error, with a message identifying the duplicate and the line numbers of both occurrences.
- `..` path components in the `directory` argument are not permitted and constitute a parse error. This prevents a framework from directing the toolchain to pack directories outside the project tree.
 
---
 
## 6. Real-World Example: SPX Game Framework
 
The updated `gox.mod` for `spx` would read:
 
```
xgo 1.6.0
 
project main.spx Game github.com/goplus/spx/v2 math
 
class -embed *.spx SpriteImpl
pack assets
```
 
A typical `spx` project layout:
 
```
mygame/
├── go.mod              # requires github.com/goplus/spx/v2 //xgo:class
├── main.spx            # project file → compiled as Game
├── Cat.spx             # work file → compiled as SpriteImpl
├── Dog.spx             # work file → compiled as SpriteImpl
└── assets/
    ├── index.json          # Stage/Game config
    ├── sprites/
    │   ├── Cat/
    │   │   └── index.json  # Cat sprite config
    │   └── Dog/
    │       └── index.json  # Dog sprite config
    └── sounds/
        └── bgm/
            └── index.json  # Background music config
```
 
When the developer runs `xgo run`, the toolchain:
 
1. Reads `go.mod`, finds `spx/v2` annotated `//xgo:class`.
2. Loads `spx/v2`'s `gox.mod`, matches the project block for `*.spx` files, finds `pack assets`.
3. Resolves `assets` relative to `mygame/`.
4. Runs `xgo pack mygame/assets`, producing `mygame/assets/index_pack.json`.
5. Compiles and runs the project.
 
The developer never has to remember to run `xgo pack` manually.
 
---
 
## 7. Interaction with `xgo pack -t` (CI Mode)
 
The `pack` directive integrates naturally with the existing `-t` (test) mode of `xgo pack`. CI pipelines that want to **verify** rather than **regenerate** packed files can still call `xgo pack -t ./assets` independently. The `pack` directive in `gox.mod` does not interfere with this workflow; it only affects the behavior of `xgo run` and related build commands.
 
A future enhancement could add an `xgo run -verify-pack` flag that substitutes `xgo pack -t` for `xgo pack` at the packing step, causing the build to fail if any packed file is missing or stale rather than regenerating it. This is out of scope for the current proposal.
 
---
 
## 8. Alternatives Considered
 
### 8.1 File-Level `pack` Directive
 
An earlier design treated `pack` as a file-level directive (a sibling of `project` rather than a child of it), allowing multiple independent `pack` declarations anywhere in the file. This was rejected because:
 
- It detaches the packing requirement from the specific project type it belongs to. The asset directory is a property of a particular classfile project's runtime needs, not of the framework module as a whole.
- In a `gox.mod` with multiple `project` declarations, a file-level `pack` would be ambiguous — it would be unclear which project the directive was associated with.
- The project-scoped model is consistent with the existing design of `class` and `import`, keeping the mental model uniform.
 
### 8.2 Convention-Based Auto-Detection
 
The toolchain could automatically scan for directories containing `index.*` files and pack them without any explicit directive. This was rejected because:
 
- It is non-deterministic: the toolchain would have no way to know which directories were *intended* to be packed.
- It would impose an implicit performance cost on all projects, including those that do not use packed configs.
- It couples the toolchain to naming conventions that frameworks should own.
 
### 8.3 A Separate `xgo.toml` or Manifest File
 
Rather than extending `gox.mod`, packing behavior could be declared in a new per-project configuration file. This was rejected because:
 
- It requires users to maintain an additional file.
- The knowledge of which directory to pack is inherently framework-specific, not project-specific; it belongs in the framework's `gox.mod`, not in the user project.
 
---
 
## 9. Backward Compatibility
 
The `pack` directive is purely additive. Existing `gox.mod` files without the directive are unaffected. Older toolchain versions that do not recognize `pack` will either ignore the unknown directive (if lenient parsing is implemented) or report a parse error — the latter is acceptable because old toolchain versions predate the frameworks that would ship this directive.
 
---
 
## 10. Summary of Changes
 
| Area | Change |
|------|--------|
| `gox.mod` grammar | New project-scoped `pack <directory>` directive; at most one per `project` block |
| `xgo/gox.mod` parser | Parse and validate `pack` directives; error on duplicate within same project; reject `..` path components |
| `xgo run` / `xgo build` / `xgo install` / `xgo test` | Invoke `xgo pack` on the directory declared in the matched project block before compilation |
| Staleness check | Skip packing if `index_pack.*` is newer than all `index.*` in the subtree |
| Error handling | Fatal error on pack failure; warning on missing directory |
| Documentation | Update `gox.mod` reference; update `xgo run` command reference |
