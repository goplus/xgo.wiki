## 1. Background and Motivation
 
XGo classfiles (such as `spx`) adopt a **decoupled configuration design** to keep project structure clean and maintainable. Each logical entity owns its own `index.json` file, co-located alongside its assets:
 
```
assets/
  index.json                          # Game / Stage level config
  sprites/
    <SpriteName>/
      index.json                      # Per-sprite config
  sounds/
    <SoundName>/
      index.json                      # Per-sound config
```
 
While this layout is ergonomic for authoring and version control, it poses a problem at **runtime**: loading dozens of small JSON files results in many filesystem (or network) round-trips, increasing latency and I/O overhead—especially in web-deployed or resource-constrained environments.
 
The `xgo pack` command solves this by merging the scattered configuration tree into a single, consolidated file (`index_pack.json`) that can be loaded in one shot.
 
---
 
## 2. Goals
 
- **Performance:** Reduce configuration load time by replacing N small file reads with a single file read.
- **Correctness:** Preserve all configuration data without loss or mutation.
- **Generality:** Work for any XGo classfile that follows the `index.json` convention, not just `spx`.
- **Non-destructiveness:** Leave the original `index.json` files untouched; `index_pack.json` is an additive artifact.
- **Determinism:** Given the same source tree, always produce the same `index_pack.json` output.
 
---
 
## 3. Out of Scope
 
- Packing non-JSON assets (images, audio, shaders, etc.) — this is deferred to a separate `xgo bundle` concept.
- Hot-reload or watch mode for packed files.
- Unpacking (`xgo unpack` is a separate, inverse command, tracked in a future proposal).
 
---
 
## 4. Design
 
### 4.1 Discovery: Finding the Root `index.json` Files
 
`xgo pack` performs a **depth-first traversal** of the target directory tree. At each directory it checks for an `index.json`. The **first** `index.json` encountered along any given path is designated the **root** for that subtree; any `index.json` files nested beneath it are treated as **children** and are merged into it.
 
Formally:
 
> A directory `D` is a **pack root** if it contains an `index.json` AND no ancestor of `D` (up to the project root passed to `xgo pack`) contains an `index.json`.
 
For a standard `spx` project the sole pack root is `assets/`, and its `index.json` becomes the base of `assets/index_pack.json`.
 
### 4.2 Merge Algorithm
 
For each pack root `R` at path `<R>/index.json`:
 
1. Parse `<R>/index.json` into a JSON object `root`.
2. For every immediate subdirectory `<R>/<category>/` of `R`:
   a. Enumerate its immediate subdirectories `<R>/<category>/<name>/`.
   b. For each `<name>`, if `<R>/<category>/<name>/index.json` exists, parse it into `child`.
   c. Set `root["<category>"]["<name>"] = child`.
3. Write the merged object to `<R>/index_pack.json`.
 
The merge is **shallow at the root level**: only direct child directories (one level of `<category>/<name>/`) are merged. Deeper nesting is not recursed unless the classfile explicitly documents additional levels.
 
> **Classfile contract:** The `index.json` at a pack root MUST NOT define top-level fields that collide with any `<category>` subdirectory name (e.g., `sprites`, `sounds`). This is a design responsibility of the classfile author. `xgo pack` will emit an error if a conflict is detected.
 
### 4.3 Output Format
 
For `spx`, the resulting `assets/index_pack.json` looks like:
 
```json
{
  // Fields from assets/index.json (game / Stage config)
  "zorder": [...],
  "map": { ... },
 
  // Merged sprite configs
  "sprites": {
    "Cat": {
      // Contents of assets/sprites/Cat/index.json
    },
    "Balloon": {
      // Contents of assets/sprites/Balloon/index.json
    }
  },
 
  // Merged sound configs
  "sounds": {
    "bgm": {
      // Contents of assets/sounds/bgm/index.json
    },
    "jump": {
      // Contents of assets/sounds/jump/index.json
    }
  }
}
```
 
### 4.4 Command Interface
 
```
xgo pack [flags] [directory]
```
 
| Argument / Flag | Default | Description |
|---|---|---|
| `directory` | `.` (current dir) | Root directory to scan for pack roots. |
| `--output <name>` | `index_pack.json` | Output filename written next to each root `index.json`. |
| `--indent <n>` | `2` | JSON indentation spaces. Use `0` for minified output. |
| `--dry-run` | `false` | Print what would be written without writing files. |
| `--verbose` | `false` | Log each merged file path. |
| `--overwrite` | `true` | Overwrite an existing `index_pack.json`. Set to `false` to fail if it already exists. |
 
**Example:**
 
```sh
# Pack a specific project directory
xgo pack ./myproject/assets
 
# Pack current directory, minified output
xgo pack --indent 0
 
# Dry run to inspect what would be merged
xgo pack --dry-run --verbose
```
 
### 4.5 Error Handling
 
| Condition | Behavior |
|---|---|
| Root `index.json` is invalid JSON | Fatal error; abort with file path and parse error. |
| Child `index.json` is invalid JSON | Fatal error; abort with file path and parse error. |
| Root `index.json` defines a key that collides with a category subdirectory name | Fatal error; report the conflicting key and directory. |
| A category subdirectory exists but contains no `index.json` | Skip silently (the subdirectory may contain only assets, not config). |
| No `index.json` found anywhere in the tree | Warning; no output files produced. |
| `index_pack.json` already exists and `--overwrite=false` | Fatal error. |
 
---
 
## 5. Loader Integration
 
At runtime, XGo's asset loader should adopt the following lookup order for configuration:
 
1. Check for `<root>/index_pack.json`. If present, use it as the sole configuration source.
2. Fall back to loading `<root>/index.json` and all child `index.json` files individually.
 
This makes packed and unpacked projects fully interchangeable, and allows development workflows to skip packing entirely.
 
---
 
## 6. Lifecycle and Tooling Integration
 
| Phase | Action |
|---|---|
| **Development** | Use individual `index.json` files; no packing required. |
| **CI / Build** | Run `xgo pack` as a build step before packaging the project. |
| **Distribution** | Ship `index_pack.json`; `index.json` files may be omitted from the distribution bundle. |
| **Source Control** | Commit individual `index.json` files. Treat `index_pack.json` as a **generated artifact** (add to `.gitignore`). |
 
---
 
## 7. Implementation Notes
 
### Language & Location
Implemented in Go, as part of the `xgo` CLI, under `cmd/xgo/pack.go`.
 
### Key Steps
1. Use `fs.WalkDir` to traverse the directory tree and identify pack roots.
2. Use `encoding/json` for parsing and serialization.
3. Merge using `map[string]any` to remain schema-agnostic.
4. Detect key collisions before writing output.
5. Use `json.MarshalIndent` with the configured indent level.
 
### Testing
- Unit tests for the merge algorithm with synthetic fixture trees.
- Integration tests using a minimal `spx` project fixture.
- Edge cases: empty `sprites/` directory, missing child `index.json`, conflicting keys, deeply nested but non-root directories.
 
---
 
## 8. Future Work
 
- **`xgo unpack`:** The inverse operation — split an `index_pack.json` back into individual `index.json` files.
- **Watch mode (`xgo pack --watch`):** Re-pack on file changes during development.
- **Schema validation:** Optionally validate merged output against a classfile-provided JSON Schema.
- **Multi-root projects:** Support projects with multiple independent classfile roots in a single `xgo pack` invocation.
 
---
 
## 9. Summary
 
`xgo pack` is a simple, non-destructive build-time tool that consolidates scattered `index.json` configuration files into a single `index_pack.json` per pack root. It improves runtime load performance without changing the developer-facing project structure, and integrates cleanly into existing CI and distribution pipelines.