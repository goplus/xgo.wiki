## 1. Background and Motivation
 
XGo classfiles (such as `spx`) adopt a **decoupled configuration design** to keep project structure clean and maintainable. Each logical entity owns its own configuration file, co-located alongside its assets:
 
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
 
While this layout is ergonomic for authoring and version control, it poses a problem at **runtime**: loading dozens of small configuration files results in many filesystem (or network) round-trips, increasing latency and I/O overhead—especially in web-deployed or resource-constrained environments.
 
The `xgo pack` command solves this by merging the scattered configuration tree into a single, consolidated file (`index_pack.*`) that can be loaded in one shot.
 
---
 
## 2. Goals
 
- **Performance:** Reduce configuration load time by replacing N small file reads with a single file read.
- **Correctness:** Preserve all configuration data without loss or mutation.
- **Generality:** Work for any XGo classfile that follows the `index.*` convention, not just `spx`.
- **Non-destructiveness:** Leave the original `index.*` files untouched; `index_pack.*` is an additive artifact.
- **Determinism:** Given the same source tree, always produce the same `index_pack.*` output.
 
---
 
## 3. Out of Scope
 
- Packing non-configuration assets (images, audio, shaders, etc.).
- Hot-reload or watch mode for packed files.
- Unpacking (`xgo unpack` is a separate, inverse command, tracked in a future proposal).
 
---
 
## 4. Design
 
### 4.1 Supported Configuration Formats
 
`xgo pack` recognizes the following configuration filenames and produces the corresponding packed output:
 
| Source file | Packed output |
|---|---|
| `index.json` | `index_pack.json` |
| `index.yml` | `index_pack.yml` |
| `index.yaml` | `index_pack.yaml` |
 
If a directory contains more than one of these files, `xgo pack` reports a fatal error.
 
### 4.2 Discovery: Finding the Root Configuration Files
 
`xgo pack` performs a **depth-first traversal** of the target directory tree. The **first** configuration file (`index.*`) encountered along any given path is designated the **root** for that subtree; any configuration files nested beneath it are treated as **children** and are merged into it.
 
Formally:
 
> A directory `D` is a **pack root** if it contains an `index.*` file AND no ancestor of `D` (up to the project root passed to `xgo pack`) contains an `index.*` file.
 
### 4.3 Merge Algorithm
 
The merge is driven entirely by the **directory structure**: every subdirectory of a pack root that itself contains an `index.*` file contributes its contents into the packed output.
 
For a pack root `R` with configuration file `<R>/index.<ext>`:
 
1. Parse `<R>/index.<ext>` into an object `root`.
2. Recursively walk the subtree under `R`. For every directory `<R>/<rel>/` that contains an `index.<ext>` (where `<rel>` is a relative path of one or more path segments):
   a. Parse that `index.<ext>` into an object `child`.
   b. Split `<rel>` into path segments, e.g. `sprites/Cat` → `["sprites", "Cat"]`.
   c. Nest `child` into `root` at the path denoted by those segments, creating intermediate objects as needed.
3. Write the merged object to `<R>/index_pack.<ext>`.
 
**Example:** For the `spx` layout—
 
```
assets/
  index.json
  sprites/Cat/index.json
  sprites/Balloon/index.json
  sounds/bgm/index.json
```
 
The path segments for each child are:
 
| Child file | Relative path segments | Merged into `root` at |
|---|---|---|
| `sprites/Cat/index.json` | `["sprites", "Cat"]` | `root.sprites.Cat` |
| `sprites/Balloon/index.json` | `["sprites", "Balloon"]` | `root.sprites.Balloon` |
| `sounds/bgm/index.json` | `["sounds", "bgm"]` | `root.sounds.bgm` |
 
Producing:
 
```json
{
  // Fields from assets/index.json
  "zorder": [...],
  "map": { ... },
 
  "sprites": {
    "Cat":     { /* contents of sprites/Cat/index.json     */ },
    "Balloon": { /* contents of sprites/Balloon/index.json */ }
  },
  "sounds": {
    "bgm":  { /* contents of sounds/bgm/index.json */ }
  }
}
```
 
The algorithm makes no assumption about how many levels of nesting exist or what the path segments are named. Any directory tree structure is handled uniformly by the segment-walking logic.
 
**Classfile design convention:** If a directory `D` contains an `index.*` file, its immediate subdirectories should be treated as **category** directories (e.g. `sprites/`, `sounds/`), not as named entity directories (e.g. `Cat/`, `Balloon/`). Following this convention ensures that the keys introduced by the directory-driven merge never collide with top-level fields already present in `D/index.*`. Classfile authors are responsible for upholding this convention; `xgo pack` will report a fatal error if a collision is detected.
 
### 4.4 Collision Detection
 
Before writing `index_pack.*`, `xgo pack` checks that no key produced by the directory-driven merge conflicts with a key already present at the same level of the root object. If a conflict is found, `xgo pack` aborts with a descriptive error identifying the colliding key and the source file that introduced it.
 
### 4.5 Command Interface
 
```
xgo pack [-t] [directory]
```
 
| Argument / Flag | Default | Description |
|---|---|---|
| `directory` | `.` (current dir) | Root directory to scan for pack roots. |
| `-t` | `false` | **Test mode.** Do not write any files. Instead, verify that every `index_pack.*` file already exists and that its content matches what `xgo pack` would produce. Exits with a non-zero status if any file is missing or out of date. Intended for use in CI (e.g. GitHub Actions) to assert that packed files have been committed and are up to date. |
 
**Examples:**
 
```sh
# Pack a specific project directory
xgo pack ./myproject/assets
 
# Pack the current directory
xgo pack
 
# CI check: verify all index_pack files are present and up to date
xgo pack -t
```
 
### 4.6 Error Handling
 
| Condition | Behavior |
|---|---|
| A directory contains more than one of `index.json`, `index.yml`, `index.yaml` | Fatal error; report the directory. |
| Root or child configuration file is invalid / unparseable | Fatal error; report the file path and parse error. |
| A merge would overwrite an existing key at the same level | Fatal error; report the colliding key and the source file. |
| A subdirectory exists but contains no `index.*` file | Skip silently (the subdirectory may contain only assets). |
| No `index.*` found anywhere in the tree | Warning; no output files produced. |
| `-t` mode: `index_pack.*` is missing or content does not match | Non-zero exit; report each missing or stale file. |
 
---
 
## 5. Implementation Notes
 
### Language & Location
Implemented in Go, as part of the `xgo` CLI, under `cmd/xgo/pack.go`.
 
### Key Steps
1. Use `fs.WalkDir` to traverse the directory tree and identify pack roots.
2. Parse JSON with `encoding/json` and YAML with a standard Go YAML library (e.g. `gopkg.in/yaml.v3`), representing all objects as `map[string]any` to remain schema-agnostic.
3. Build the merged object by walking relative path segments and nesting child objects.
4. Detect key collisions before writing output.
5. In `-t` mode, serialize the expected output and compare it byte-for-byte against the existing file on disk.
 
### Testing
- Unit tests for the merge algorithm with synthetic fixture trees.
- Integration tests using a minimal `spx` project fixture, covering JSON and YAML variants.
- Edge cases: empty category directory, missing child config, colliding keys, multi-segment relative paths, and a directory containing multiple `index.*` formats.