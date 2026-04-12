## 1. Summary
 
This proposal introduces a new `pack` directive to `gox.mod`, enabling classfile framework packages to declare that one or more asset directories should be automatically packed (via `xgo pack`) before an XGo project is run, built, or tested. When the toolchain detects a `pack` directive in the resolved `gox.mod`, it invokes `xgo pack` on the specified directory prior to compilation, ensuring that `index_pack.*` configuration files are always present and up to date at runtime.
 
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
 
Because `gox.mod` already serves as the canonical metadata file for classfile framework configuration, it is the natural place to declare that a project using the framework requires asset packing. The `pack` directive expresses this intent once, in the framework package itself, so that the toolchain can enforce it automatically whenever the framework is in use.
 
---
 
## 3. Proposal
 
### 3.1 New Directive: `pack`
 
```
pack <directory>
```
 
**Scope:** File-level (sibling to `project`, not nested beneath it).
 
**Argument:**
 
| Argument | Required | Description |
|----------|----------|-------------|
| `directory` | Required | A path, **relative to the `go.mod` file of the user's project**, that `xgo pack` should be invoked on. |
 
**Multiple `pack` directives** are allowed within a single `gox.mod`. Each specifies an independent directory to pack. They are processed in declaration order.
 
### 3.2 Syntax Example
 
```
xgo 1.6.0
 
project main.spx Game github.com/goplus/spx/v2 math
 
class -embed *.spx SpriteImpl
 
pack assets
```
 
This tells the XGo toolchain: before running (or building) any project that depends on `spx`, invoke `xgo pack assets` relative to that project's root directory.
 
### 3.3 Multiple Directories
 
A framework may declare more than one directory to pack:
 
```
pack assets
pack data/levels
```
 
Both directories will be packed in order before the project is compiled.
 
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
3. Collect all `pack` directives from every resolved `gox.mod`.
4. For each collected `pack` directive, resolve the target directory relative to the project's `go.mod` location and invoke `xgo pack <directory>`.
5. Proceed with compilation.
 
If multiple frameworks each declare `pack` directives, all packing steps complete before any compilation begins.
 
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
| Target directory does not exist | Non-fatal warning; packing for that directory is skipped. |
| Target directory contains no `index.*` files | Follows existing `xgo pack` behavior (warning; no output produced). |
| `xgo pack` fails on the target directory | Fatal error; compilation does not proceed; error message includes the directory path and the underlying pack error. |
 
---
 
## 5. `gox.mod` Grammar Changes
 
The updated (simplified) grammar for `gox.mod` adds `pack` as a new top-level directive:
 
```
GoxMod     = Directive*
Directive  = XgoDir | ProjectDir | ClassDir | ImportDir | PackDir
 
PackDir    = "pack" Directory
Directory  = string   // relative path, forward-slash separated, no ".." components
```
 
`..` path components in the `directory` argument are **not permitted** and constitute a parse error. This prevents a framework from accidentally or maliciously directing the toolchain to pack directories outside the project tree.
 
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
2. Loads `spx/v2`'s `gox.mod`, finds `pack assets`.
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
 
### 8.1 Convention-Based Auto-Detection
 
The toolchain could automatically scan for `assets/` (or any directory containing `index.*` files) and pack them without any explicit directive. This was rejected because:
 
- It is non-deterministic: the toolchain would have no way to know which directories were *intended* to be packed.
- It would impose an implicit performance cost on all projects, including those that do not use packed configs.
- It couples the toolchain to naming conventions that frameworks should own.
 
### 8.2 A Separate `xgo.toml` or Manifest File
 
Rather than extending `gox.mod`, packing behavior could be declared in a new per-project configuration file. This was rejected because:
 
- It requires users to maintain an additional file.
- The knowledge of which directory to pack is inherently framework-specific, not project-specific; it belongs in the framework's `gox.mod`, not in the user project.
 
### 8.3 `project`-Scoped `pack` Subdirective
 
The `pack` directive could be written nested under a `project` block rather than at the file level. This was rejected because packing is an I/O preparation step tied to the filesystem, not to a specific classfile project type. A single `gox.mod` with multiple `project` declarations would likely share the same asset directory, making file-level scope cleaner and less redundant.
 
---
 
## 9. Backward Compatibility
 
The `pack` directive is purely additive. Existing `gox.mod` files without the directive are unaffected. Older toolchain versions that do not recognize `pack` will either ignore the unknown directive (if lenient parsing is already implemented) or report a parse error — the latter is acceptable because old toolchain versions predate the frameworks that would ship this directive.
 
---
 
## 10. Summary of Changes
 
| Area | Change |
|------|--------|
| `gox.mod` grammar | New `pack <directory>` file-level directive |
| `xgo/gox.mod` parser | Parse and validate `pack` directives; reject `..` components |
| `xgo run` / `xgo build` / `xgo install` / `xgo test` | Invoke `xgo pack` on declared directories before compilation |
| Staleness check | Skip packing if `index_pack.*` is newer than all `index.*` in the subtree |
| Error handling | Fatal error on pack failure; warning on missing directory |
| Documentation | Update `gox.mod` reference; update `xgo run` command reference |