# Example: and2

The smallest end-to-end example. A two-input AND gate written in Verilog is translated into HIF, then regenerated back into Verilog.

By the end you will have run both tools by hand, looked at what they produce, and know what each file is.

```mermaid
flowchart LR
    a["and2.v<br/>Verilog"] -- verilog2hif --> b(["and2.hif.xml<br/>HIF"]) -- hif2verilog --> c["generated/and2.v<br/>Verilog"]
    classDef core fill:#7cb7ff,stroke:#1d4ed8,stroke-width:2px,color:#111
    classDef fe fill:#6ee7a0,stroke:#15803d,stroke-width:2px,color:#111
    classDef be fill:#fdba74,stroke:#c2410c,stroke-width:2px,color:#111
    classDef mu fill:#d8b4fe,stroke:#7e22ce,stroke-width:2px,color:#111
    classDef rg fill:#fde047,stroke:#a16207,stroke-width:2px,color:#111
    classDef hif fill:#f9a8d4,stroke:#be185d,stroke-width:2px,color:#111
    classDef file fill:#67e8f9,stroke:#0e7490,stroke-width:2px,color:#111
    classDef bad fill:#fca5a5,stroke:#b91c1c,stroke-width:2px,color:#111
    classDef neutral fill:#e5e7eb,stroke:#4b5563,stroke-width:2px,color:#111
    linkStyle default stroke:#8b949e,stroke-width:2px
    class a,c file
    class b hif
```

Each tool belongs to a different repository:

```mermaid
flowchart LR
    subgraph frontend["hif-frontend"]
        v2h["verilog2hif"]
    end
    subgraph backend["hif-backend"]
        h2v["hif2verilog"]
    end
    subgraph core["hif-core"]
        lib["libhif.so"]
    end
    v2h -. uses .-> lib
    h2v -. uses .-> lib
    classDef core fill:#7cb7ff,stroke:#1d4ed8,stroke-width:2px,color:#111
    classDef fe fill:#6ee7a0,stroke:#15803d,stroke-width:2px,color:#111
    classDef be fill:#fdba74,stroke:#c2410c,stroke-width:2px,color:#111
    classDef mu fill:#d8b4fe,stroke:#7e22ce,stroke-width:2px,color:#111
    classDef rg fill:#fde047,stroke:#a16207,stroke-width:2px,color:#111
    classDef hif fill:#f9a8d4,stroke:#be185d,stroke-width:2px,color:#111
    classDef file fill:#67e8f9,stroke:#0e7490,stroke-width:2px,color:#111
    classDef bad fill:#fca5a5,stroke:#b91c1c,stroke-width:2px,color:#111
    classDef neutral fill:#e5e7eb,stroke:#4b5563,stroke-width:2px,color:#111
    linkStyle default stroke:#8b949e,stroke-width:2px
    class v2h fe
    class h2v be
    class lib core
    style frontend fill:#dcfce7,stroke:#15803d,stroke-width:2px,color:#111
    style backend fill:#ffedd5,stroke:#c2410c,stroke-width:2px,color:#111
    style core fill:#dbeafe,stroke:#1d4ed8,stroke-width:2px,color:#111
```

## What you need

- A Linux machine. macOS also works, see [Running on macOS](#running-on-macos).
- The two tools of the stack built and runnable: `verilog2hif` (from `hif-frontend`) and `hif2verilog` (from `hif-backend`). Both need `hif-core` to be built first.

If you have not built them yet, follow [docs/full-stack.md](../../docs/full-stack.md) up to the end of "Make the tools available", then come back here.

## The input

[and2.v](and2.v) describes a module with two one-bit inputs, `a` and `b`, and one output, `y`. The output is the logical AND of the inputs.

```mermaid
flowchart LR
    a["a (input)"] --> g(("AND"))
    b["b (input)"] --> g
    g --> y["y (output)"]
    classDef core fill:#7cb7ff,stroke:#1d4ed8,stroke-width:2px,color:#111
    classDef fe fill:#6ee7a0,stroke:#15803d,stroke-width:2px,color:#111
    classDef be fill:#fdba74,stroke:#c2410c,stroke-width:2px,color:#111
    classDef mu fill:#d8b4fe,stroke:#7e22ce,stroke-width:2px,color:#111
    classDef rg fill:#fde047,stroke:#a16207,stroke-width:2px,color:#111
    classDef hif fill:#f9a8d4,stroke:#be185d,stroke-width:2px,color:#111
    classDef file fill:#67e8f9,stroke:#0e7490,stroke-width:2px,color:#111
    classDef bad fill:#fca5a5,stroke:#b91c1c,stroke-width:2px,color:#111
    classDef neutral fill:#e5e7eb,stroke:#4b5563,stroke-width:2px,color:#111
    linkStyle default stroke:#8b949e,stroke-width:2px
    class a,b,y file
    class g rg
```

| a | b | y |
| - | - | - |
| 0 | 0 | 0 |
| 0 | 1 | 0 |
| 1 | 0 | 0 |
| 1 | 1 | 1 |

## Step 0: set up the shell

> **macOS:** different. Skip the `LD_LIBRARY_PATH` line: the library is `libhif.dylib` and the tools find it by themselves.

Work from this directory:

```sh
cd examples/and2
```

Check that both tools are found:

```sh
which verilog2hif hif2verilog
```

Each should print a path. If one prints nothing, add the right build directory to your `PATH` (adjust the paths to where you cloned the repositories):

```sh
export PATH=/path/to/hif-frontend/build:/path/to/hif-backend/build:$PATH
```

If a tool starts but fails with an error about `libhif.so`, the shared library built by `hif-core` is not found. Add it to the loader path:

```sh
export LD_LIBRARY_PATH=/path/to/hif-core/build:$LD_LIBRARY_PATH
```

Both `export` lines only last for the current terminal. Run them again in every new terminal.

## Step 1: Verilog to HIF

> **macOS:** same as Linux.

```sh
verilog2hif and2.v -o and2.hif.xml
```

- `and2.v` is the input file.
- `-o and2.hif.xml` is the name of the output file. The extension is optional: `-o and2` writes the same `and2.hif.xml`, which is the form the other examples use.

The tool prints a long log. The lines to look for are the first and the last ones:

```text
-- INFO: Parsing file: and2.v Line:1
...
[VERILOG2HIF] ... - INFO: HIF description written in: and2.hif.xml
[VERILOG2HIF] ... - INFO: HIF translation has been completed.
```

Between them the tool refines and standardizes the design (the `STD 01` ... `STD 09` lines). You do not need to read them. If the tool fails, the problem is reported in the log, usually as an `ERROR` line.

When it finishes, `and2.hif.xml` exists in the current directory.

### Look at the HIF

HIF is an XML description of the design. Open it with any editor or with `less and2.hif.xml`. It is about 85 lines for this tiny design. It is a tree, and the parts that matter look like this:

```mermaid
flowchart TB
    du["DESIGNUNIT<br/>and2"] --> view["VIEW<br/>behav"]
    view --> ent["ENTITY<br/>the interface"]
    view --> con["CONTENTS<br/>the body"]
    ent --> pa["PORT a<br/>IN"]
    ent --> pb["PORT b<br/>IN"]
    ent --> py["PORT y<br/>OUT"]
    con --> st["STATETABLE<br/>sensitive to a, b"]
    st --> as["ASSIGN<br/>y = ..."]
    as --> ex["EXPRESSION<br/>operator #38;"]
    ex --> ea["a"]
    ex --> eb["b"]
    classDef core fill:#7cb7ff,stroke:#1d4ed8,stroke-width:2px,color:#111
    classDef fe fill:#6ee7a0,stroke:#15803d,stroke-width:2px,color:#111
    classDef be fill:#fdba74,stroke:#c2410c,stroke-width:2px,color:#111
    classDef mu fill:#d8b4fe,stroke:#7e22ce,stroke-width:2px,color:#111
    classDef rg fill:#fde047,stroke:#a16207,stroke-width:2px,color:#111
    classDef hif fill:#f9a8d4,stroke:#be185d,stroke-width:2px,color:#111
    classDef file fill:#67e8f9,stroke:#0e7490,stroke-width:2px,color:#111
    classDef bad fill:#fca5a5,stroke:#b91c1c,stroke-width:2px,color:#111
    classDef neutral fill:#e5e7eb,stroke:#4b5563,stroke-width:2px,color:#111
    linkStyle default stroke:#8b949e,stroke-width:2px
    class du,view core
    class ent,con mu
    class pa,pb,py file
    class st,as,ex be
    class ea,eb neutral
```

The `ASSIGN` is not directly in `CONTENTS`: `verilog2hif` turns every `assign` into a small process, a `STATETABLE` that runs when `a` or `b` changes. That is why step 2 gives back an `always` block instead of an `assign`.

How the tree maps to the Verilog you wrote:

```mermaid
flowchart LR
    m["module and2"] --> du["DESIGNUNIT"]
    ports["input a, input b<br/>output y"] --> ports2["ENTITY with 3 PORT"]
    asg["assign y = a #38; b"] --> asg2["STATETABLE with<br/>ASSIGN and EXPRESSION"]
    classDef core fill:#7cb7ff,stroke:#1d4ed8,stroke-width:2px,color:#111
    classDef fe fill:#6ee7a0,stroke:#15803d,stroke-width:2px,color:#111
    classDef be fill:#fdba74,stroke:#c2410c,stroke-width:2px,color:#111
    classDef mu fill:#d8b4fe,stroke:#7e22ce,stroke-width:2px,color:#111
    classDef rg fill:#fde047,stroke:#a16207,stroke-width:2px,color:#111
    classDef hif fill:#f9a8d4,stroke:#be185d,stroke-width:2px,color:#111
    classDef file fill:#67e8f9,stroke:#0e7490,stroke-width:2px,color:#111
    classDef bad fill:#fca5a5,stroke:#b91c1c,stroke-width:2px,color:#111
    classDef neutral fill:#e5e7eb,stroke:#4b5563,stroke-width:2px,color:#111
    linkStyle default stroke:#8b949e,stroke-width:2px
    class m,ports,asg file
    class du,ports2,asg2 hif
```

You can find the main elements quickly:

```sh
grep -nE "<(DESIGNUNIT|PORT|ASSIGN|EXPRESSION)[ >]" and2.hif.xml
```

It prints six lines: the `DESIGNUNIT`, the three `PORT`s, the `ASSIGN` and the `EXPRESSION`.

Everything else in the file is detail about types and source positions.

## Step 2: HIF to Verilog

> **macOS:** same as Linux.

```sh
hif2verilog and2.hif.xml -D generated
```

- `and2.hif.xml` is the input HIF file.
- `-D generated` is the output **directory**. The tool creates it if it does not exist. Note that this tool uses `-D` for the directory; it has no `-o` option, and passing it fails with `Not allowed usage or not available option`.

The last lines of the log are:

```text
INFO: Code generation completed.
INFO:  -- Command "hif2verilog -D generated and2.hif.xml " Done --
```

### Look at the result

```sh
cat generated/and2.v
```

Compare it with the input. It is the same circuit, written differently:

```mermaid
flowchart LR
    subgraph before["and2.v (input)"]
        i1["output wire y"]
        i2["assign y = a #38; b"]
    end
    subgraph after["generated/and2.v (output)"]
        o1["output reg y"]
        o2["always @( a, b )<br/>y #60;= a #38; b"]
    end
    i1 --> o1
    i2 --> o2
    classDef core fill:#7cb7ff,stroke:#1d4ed8,stroke-width:2px,color:#111
    classDef fe fill:#6ee7a0,stroke:#15803d,stroke-width:2px,color:#111
    classDef be fill:#fdba74,stroke:#c2410c,stroke-width:2px,color:#111
    classDef mu fill:#d8b4fe,stroke:#7e22ce,stroke-width:2px,color:#111
    classDef rg fill:#fde047,stroke:#a16207,stroke-width:2px,color:#111
    classDef hif fill:#f9a8d4,stroke:#be185d,stroke-width:2px,color:#111
    classDef file fill:#67e8f9,stroke:#0e7490,stroke-width:2px,color:#111
    classDef bad fill:#fca5a5,stroke:#b91c1c,stroke-width:2px,color:#111
    classDef neutral fill:#e5e7eb,stroke:#4b5563,stroke-width:2px,color:#111
    linkStyle default stroke:#8b949e,stroke-width:2px
    class i1,i2 file
    class o1,o2 be
    style before fill:#cffafe,stroke:#0e7490,stroke-width:2px,color:#111
    style after fill:#ffedd5,stroke:#c2410c,stroke-width:2px,color:#111
```

- The ports are unchanged: `a` and `b` in, `y` out.
- The continuous `assign` became an `always @( a, b )` block that updates `y` whenever `a` or `b` changes. That is why `y` is now declared `reg` instead of `wire`.
- `y` is assigned with `<=`. The backend writes every `always` block this way, even a combinational one like this, where `=` is more common. The result is the same.
- The header comment says the file was generated.

This difference is expected. The backend regenerates the design from the HIF tree, not from your original text, so the formatting and constructs are its own.

## Files created

After running both steps this directory contains:

```mermaid
flowchart LR
    v["and2.v"] -- verilog2hif --> x["and2.hif.xml"]
    x -- hif2verilog --> g["generated/and2.v"]
    x -- hif2verilog --> t["HIF2VERILOG_01_Final_tree.hif<br/>HIF2VERILOG_01_Final_tree.hif.xml"]
    classDef core fill:#7cb7ff,stroke:#1d4ed8,stroke-width:2px,color:#111
    classDef fe fill:#6ee7a0,stroke:#15803d,stroke-width:2px,color:#111
    classDef be fill:#fdba74,stroke:#c2410c,stroke-width:2px,color:#111
    classDef mu fill:#d8b4fe,stroke:#7e22ce,stroke-width:2px,color:#111
    classDef rg fill:#fde047,stroke:#a16207,stroke-width:2px,color:#111
    classDef hif fill:#f9a8d4,stroke:#be185d,stroke-width:2px,color:#111
    classDef file fill:#67e8f9,stroke:#0e7490,stroke-width:2px,color:#111
    classDef bad fill:#fca5a5,stroke:#b91c1c,stroke-width:2px,color:#111
    classDef neutral fill:#e5e7eb,stroke:#4b5563,stroke-width:2px,color:#111
    linkStyle default stroke:#8b949e,stroke-width:2px
    class v,g file
    class x hif
    class t neutral
```

| File | Created by | What it is |
| ---- | ---------- | ---------- |
| `and2.hif.xml` | `verilog2hif` | The HIF translation of the design |
| `generated/and2.v` | `hif2verilog` | The regenerated Verilog |
| `HIF2VERILOG_*` | `hif2verilog` | Intermediate dumps of the tree, written in the current directory |

The two `HIF2VERILOG_*` files are by-products you can ignore. Git ignores all of the generated files.

## Running on macOS

Tested on Apple Silicon with AppleClang (Xcode Command Line Tools) and Homebrew. The steps are the same as on Linux, with these differences.

Notes:

- Skip the `LD_LIBRARY_PATH` line in step 0. The library is built as `hif-core/build/libhif.dylib` (not `libhif.so`) and the tools find it by themselves.
- Every other command works as written, and the outputs are the ones shown above.

## Clean up

> **macOS:** same as Linux.

```sh
rm -rf generated *.hif *.hif.xml
```

## Try it yourself

- Change `a & b` into `a | b` in `and2.v`, run both steps again and see what changes in the HIF and in the generated Verilog.
- Add a third input `c` and make `y = a & b & c`.
- Run `verilog2hif -h` and `hif2verilog -h` to see all the options of each tool.
- Do the same round trip starting from VHDL in the [adder_reg example](../adder_reg/README.md).
