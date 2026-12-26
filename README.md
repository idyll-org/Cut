# Cut

Cut is the intermediate representation every front end hands Idyll's back end: a sequent calculus, typed only by how values are represented, which Idyll's runtimes lower to AxCut and run — on [Glade](https://github.com/idyll-org/Glade), the bytecode VM (`glade run`), or compiled natively through [Silo](https://github.com/idyll-org/Silo) (`silo run`). Its definition is `docs/CUT.md` in [Glade](https://github.com/idyll-org/Glade).

This package is Cut as a [Lingua](https://github.com/idyll-org/Lingua) language. It holds what a front end written in Idyll builds a program with, and the text the runtimes read. It knows no front end: Idyll's compilers, the Rust one and the bootstrap compiler in `IdyllBoot/`, each lower their core to it.

```idris
use Std.Collections.Vector as V
use Cut.*

helloRoot : () -> CutFile ! CutWriting
helloRoot u =
  let body = give nowhere (str nowhere "hi") (cont nowhere "k")
      main = defDecl nowhere "app:Main/main" V.empty (V.singleton (param nowhere "k" "ptr")) body
  in file nowhere "app:Main/main" "str" (V.singleton main)

hello : () -> String
hello u = text (written helloRoot)
```

`hello ()` is:

```
cut 0
entry app:Main/main
answer str

def app:Main/main (; k: ptr) =
  <"hi" | k>
```

and `glade run hello.cut` prints `hi`.

## AI disclosure

This port of Cut to Idyll was written with an AI coding agent: Anthropic's Claude, through Claude Code. The code, the tests, this README and the commit messages were written by an agent, under the direction of the project's author, who decides the design and what goes in. Read it, and rely on it, with that in mind.

## Using it

```toml
[dependencies]
Cut = { git = "https://github.com/idyll-org/Cut", branch = "main" }
```

A program is written in the effect `CutWriting`, which `written` runs: it
answers the program whose root — a `file` — the body answers. (Lingua's
`writingCut` runs a body that answers something else beside the tables.)
The builders take where in the source each piece came from (a `Lingua.Span`'s
`Span`, or `nowhere` where it came from nowhere) and write a node, answering its row. `text` writes a
whole program; `textOf` writes some of its declarations, for a compiler that
writes a unit at a time. The text format is versioned by its first line,
`cut 0`, and may change with Idyll until 1.0.

A program is read as Lingua reads any table language: `cutArena` and
`cutRoot`, a node's fields (`cutFileDecls a root`, `cutOpParams a op`), its
production (`kindCutStmt a s`), and a view to match on:

```idris
case viewCutStmt a s of
  CutStmtView.Cut p k -> ...
  CutStmtView.Prim op args ks -> ...
  _ -> ...
```

(Inside this package the language's pattern macros do the same,
`cutStmtCut!{p, k} -> ...`; a pattern macro cannot be used from another one.)

## A program to debug

A program built to be debugged says where its statements were written and what the source calls what they bind, which the runtimes take off before they run anything and a debugger reads (`docs/CUT.md` in Glade, "Positions and names"; Idyll's `docs/DEBUGGER.md`): `sourceDecl` declares a file by a symbol, `at` puts a statement at bytes of one, `shownParam` and `shownBinding` make a binder with its source name and type, and `titled` gives a `val` or a `def` its source name.

```
source app:Main/"src/Main.idl" = "/home/me/app/src/Main.idl"

def app:Main/d1f @"double" (v3: i64 @"x" "Int"; k: ptr) =
  @app:Main/"src/Main.idl":15-20 prim add(v3, v3; k)
```

## Building

```sh
idyll build
idyll test             # on Glade
idyll test --release   # on Silo
```
