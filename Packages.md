# Packages

A program can use libraries other people wrote. A library is a **git repository** of `.zila` files; a project lists the ones it needs in `zila.toml`, and the tool downloads them once into a cache. There is no registry: the address of a repository is its name. Building never uses the network.

<a id="quickstart" name="quickstart"></a>

## In practice

```sh
zila --init myapp                                   # writes zila.toml
zila --add https://github.com/someone/codec@1.2.0   # adds, downloads, writes zila.lock
zila main.zila -o main.exe                            # builds from the cache, offline
```

and in `main.zila`:

```zila
package main

use codec

func main()
    print(codec.version())
end
```

Commit `zila.toml` and `zila.lock`. Anyone who clones the project and runs `zila --fetch` gets the same sources, checked byte by byte.

<a id="manifest" name="manifest"></a>

## The manifest

```text
[package]
name = "myapp"
version = "0.1.0"

[dependencies.codec]
git = "https://github.com/someone/codec"
version = "1.2.0"
```

`zila.toml` is written in a small, strict subset of TOML: tables, `key = "string"` lines and comments. Arrays, inline tables and multi-line strings are rejected with the line number and the name of the construct. The table name after `dependencies.` is the name you write after `use`. `version` is a *minimum*. Unknown keys are errors.

`[package]` may hold an `edition`. It is stored and ignored for now: no edition exists before version 1.0, and 1.0 will use it to let a package choose the rules of the language it was written for. `--init` leaves it out.

<a id="versions" name="versions"></a>

## Versions

A version is `MAJOR.MINOR.PATCH` and the tags of the repository are `vMAJOR.MINOR.PATCH`. The tool picks versions by **minimal version selection**: for each package, the highest of the minimums that your manifest and the manifests of the packages you use ask for. It never picks a newer version just because one exists, and it has no solver, so you can work the result out by hand and adding a package never upgrades another. `--update` is what raises a minimum, to the newest tag of the same major.

A different **major version** is a different package. Version 2 and up ends its module path with `/v2` (the same repository, tags `v2.*`) and gets its own import name, so both can be used, even by different dependencies, and their types are different types:

```sh
zila --add https://github.com/someone/codec@1.2.0
zila --add https://github.com/someone/codec/v2@2.0.0     # named codec_v2
```

A package whose manifest asks for another major than yours is compiled against its own: two packages can each `use codec` and mean different ones, without clashing. Major 0 is one package like any other.

<a id="lock" name="lock"></a>

## The lock file and the cache

`zila.lock` is written by the tool. For every package in the final selection it records the version, the full 40-character commit the tag points to and a `sha256:` hash of the files. Fetched sources go to `~/.zila` (`%USERPROFILE%\.zila` on Windows, or the directory named by `ZILA_HOME`), one directory per package version and commit, shared by all your projects and written atomically.

Every build recomputes the hash of each package in the cache and compares it with the lock. A changed file stops the build and says what was expected and what was found; a manifest the lock does not cover says `zila.lock is out of date`; a missing cache entry says `package 'X' is not in the cache; run zila --fetch`. If a tag is later moved to another commit, `--fetch` reports it and leaves the lock alone; `--update` accepts it.

<a id="commands" name="commands"></a>

## Commands

**--init [name]**  

Writes `zila.toml`.

**--add git-url[@version] [--as name]**  

Adds the dependency and fetches. Without a version, the newest tag of the highest major that matches the URL. The name defaults to the last part of the URL (`codec_v2` for `/v2`).

**--fetch**  

Resolves the graph, downloads what the cache lacks, verifies, writes the lock.

**--tidy**  

Removes dependencies no source file uses and trims the lock. No network.

**--update [name]**  

Raises minimums to the newest tag of the same major, then fetches.

**--offline**  

Never contacts a remote; a command that needs to fails and names what is missing.

They act on the project that holds the current directory (the nearest `zila.toml` upward) and need no source file.

<a id="effects" name="effects"></a>

## What a package can do

A matching hash proves that you got the code that was locked, not that the code is harmless. So the tool also tells you what each package contains that can break memory safety or reach outside the language: an `unsafe` block, an `extern` declaration (with the libraries it names) or an `asm` block. These are a package's *effects*; a package with none is written `none`.

`--add`, `--fetch` and `--update` print the effects of every package they download or whose version changed, and `--update` marks a package that gained one:

```text
locked 1 package(s)
  example.org/codec@1.1.0: effects: unsafe  [CHANGED: was none, gained unsafe]
```

`zila file.zila --explain-link` shows the effects of the code your program actually reaches next to the size of each package. To refuse an effect, add a policy to `zila.toml`:

```text
[policy]
forbid = "asm"
```

The value is one of `"unsafe"`, `"extern"` or `"asm"` (one value; the manifest has no lists). A build then fails when any dependency, direct or indirect, has that effect, naming the package and the file. Your own code is not checked.

<a id="git" name="git"></a>

## Git

Only the commands that download (`--add`, `--fetch`, `--update`) run `git`, found on your `PATH`, with fixed arguments and no shell, and with password prompts turned off (ssh agents and credential helpers work as you configured them). URLs may be `https://`, `ssh://`, `git@host:path` or `file://`. If git is missing the tool says `git was not found on PATH. It is used only to download dependencies`. Building from a populated cache needs neither git nor a network, and the compiler needs no other external tool: `zila` writes executables itself.

<a id="use" name="use"></a>

## How `use` finds a package

For `use a.b.c` the first name is looked up among the **standard library**, the project's **dependencies** and its **local packages** (a directory `a/` next to `zila.toml`). A name can be in only one place, and the names of the **core** standard library (`text`, `list`, `set`, `sorted`, `format`, `bufio`, `errors`, `math`, `float`, `fs`, `net`, `sync`, `task`, `future`, `thread`, `sys`, `reflect`, `derive`) are reserved: `--add` and the manifest refuse them. The other standard libraries (`json`, `crypto`, `tls`, `ui`, `web`, `ai`, `mcp`, `rag`, `db`, `postgres`, `sqlserver`) are *packages of the Zila Lang repository* that the compiler embeds, so `use json` needs no manifest; a dependency or a local package of the project may take their name, which then means that package, with a warning that it shadows the standard one. The standard libraries keep using their own copies of each other, so shadowing `json` does not change what `rag` does inside. Their sources are in `packages/` of the Zila Lang repository, one directory each with a `zila.toml`; that is the only copy, and the directory can be used as a project to try them as local packages. The remaining names are directories inside the package, and the name you write in code is the last one:

```zila
use codec.stream        // the directory stream/ of the dependency codec
...
stream.next()
```

A package is the `.zila` files directly in its directory, merged into one module: they see each other's names, a name declared twice is an error that names both files, and each file's `package` line must be the package's name (the directory name; for a dependency, its `name` in `[package]`). Files ending in `_test.zila` are left out of builds; `zila --test dir/name_test.zila` runs their `#[test]` functions together with the package's own files. A dependency's own `use`s are looked up with *its* manifest, not yours.

A name found nowhere is an error: `unknown package 'x' (not in the standard library, zila.toml or the project directory); to add one: zila --add <git-url>`. A program with no `zila.toml` still sees the standard library and the `name.zila` files next to it, as before.

Across a package boundary only `pub` items are visible; see [visibility](Syntax#visibility).

<a id="linking" name="linking"></a>

## What goes into the executable

Every package a program names with `use`, from the standard library or from a dependency, is compiled together with the program into one executable. Nothing is loaded when it runs: the program does not read `.zila` files, the cache, `zila.toml` or `zila.lock`, and there are no shared libraries of Zila Lang code. The only thing the operating system links at run time is C code that the program declares with `extern`.

Only what the program can reach is kept. A function, global or string that nothing reachable refers to is left out, and a package's start-up code runs only when it does something the program can observe or sets a global that kept code reads. So `use json` without calling it adds no bytes, and a program that never opens a window does not import the window system. `zila --no-prune` turns this off, and `zila file.zila --explain-link` shows how many bytes of code and data each package adds to the program.

<a id="sample" name="sample"></a>

## A sample project

The repository has one in `examples/packages/`: a `zila.toml` with one dependency, its `zila.lock`, a local package (`util/`, two files) and `main.zila`. The tests build it offline from a cache they fill from the fixture next to it.
