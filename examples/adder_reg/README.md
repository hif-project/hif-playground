# Example: adder_reg (VHDL in and out)

The other examples all start from Verilog. This one starts from **VHDL**: a full adder with registered outputs goes through `vhdl2hif`, then out again as VHDL with `hif2vhdl` and as Verilog with `hif2verilog`. Finally the generated Verilog is sent back to VHDL, and you will see where that direction still stops.

By the end you will have:

- used the two VHDL tools of the stack, `vhdl2hif` and `hif2vhdl`,
- seen how HIF stores the two halves of a VHDL architecture,
- translated a VHDL design into Verilog, including a clocked process,
- seen why Verilog to VHDL does not yet produce valid VHDL.

```mermaid
flowchart LR
    s["adder_reg.vhd<br/>VHDL"] -- vhdl2hif --> h(["adder_reg.hif.xml<br/>HIF"])
    h -- hif2vhdl --> o1["generated/src/adder_reg.vhd<br/>VHDL"]
    h -- hif2verilog --> o2["generated/adder_reg.v<br/>Verilog"]
    o2 -- verilog2hif --> h2(["adder_reg_v.hif.xml<br/>HIF"])
    h2 -- hif2vhdl --> o3["generated/from-verilog/src/adder_reg.vhd<br/>invalid VHDL"]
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
    class s,o1,o2 file
    class h,h2 hif
    class o3 bad
```

Each tool belongs to a different repository:

```mermaid
flowchart LR
    subgraph frontend["hif-frontend"]
        vh2h["vhdl2hif"]
        v2h["verilog2hif"]
    end
    subgraph backend["hif-backend"]
        h2vh["hif2vhdl"]
        h2v["hif2verilog"]
    end
    subgraph core["hif-core"]
        lib["libhif.so"]
    end
    vh2h -. uses .-> lib
    v2h -. uses .-> lib
    h2vh -. uses .-> lib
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
    class vh2h,v2h fe
    class h2vh,h2v be
    class lib core
    style frontend fill:#dcfce7,stroke:#15803d,stroke-width:2px,color:#111
    style backend fill:#ffedd5,stroke:#c2410c,stroke-width:2px,color:#111
    style core fill:#dbeafe,stroke:#1d4ed8,stroke-width:2px,color:#111
```

## What you need

- `vhdl2hif`, `verilog2hif` (from `hif-frontend`), `hif2vhdl` and `hif2verilog` (from `hif-backend`) on your `PATH`.

All four are built by [docs/full-stack.md](../../docs/full-stack.md) (on macOS, see [Running on macOS](#running-on-macos)); `muffin` is not needed here. No simulator is needed either: the stack has no VHDL simulator, so this example checks its results by reading them.

## The design

[adder_reg.vhd](adder_reg.vhd) is a one-bit full adder whose two outputs are stored in flip-flops. Its architecture has the two kinds of code that every VHDL design is made of:

- **Concurrent signal assignments**: `p <= a xor b;` and the next two lines. They sit directly in the architecture body and are always active, like `assign` in Verilog.
- **A process**: `regs`, which runs when `clk` or `rst` changes. An asynchronous reset clears both outputs; otherwise, on a rising edge of `clk`, they take the values computed by the adder.

```mermaid
flowchart LR
    a["a"] --> p(("p = a xor b"))
    b["b"] --> p
    p --> sn(("s_nxt = p xor cin"))
    cin["cin"] --> sn
    p --> cn(("c_nxt = (a and b)<br/>or (p and cin)"))
    cin --> cn
    sn --> r1["flip-flop"] --> sum["sum"]
    cn --> r2["flip-flop"] --> cout["cout"]
    clk["clk, rst"] -.-> r1
    clk -.-> r2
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
    class a,b,cin,clk,sum,cout file
    class p,sn,cn rg
    class r1,r2 neutral
```

| Signal | Kind | Meaning |
| ------ | ---- | ------- |
| `clk`, `rst` | input | Clock, and asynchronous reset active at `'1'` |
| `a`, `b`, `cin` | input | The two bits to add and the carry in |
| `sum`, `cout` | output | Sum and carry out, updated on the rising edge of `clk` |
| `p`, `s_nxt`, `c_nxt` | internal signal | Propagate, and the next values of `sum` and `cout` |

## Step 0: set up

> **macOS:** different. Skip the `libhif.so` hint: the library is `libhif.dylib` and the tools find it by themselves.

Work from this directory:

```sh
cd examples/adder_reg
```

Check that the tools are found:

```sh
which vhdl2hif verilog2hif hif2vhdl hif2verilog
```

If a tool complains about `libhif.so`, add the `hif-core` build to the loader path (see [and2, step 0](../and2/README.md#step-0-set-up-the-shell)).

## Step 1: VHDL to HIF

> **macOS:** same as Linux.

```sh
vhdl2hif adder_reg.vhd -o adder_reg.hif.xml
```

The options are the same as `verilog2hif`'s: the input file, and `-o` for the output file. The log ends with:

```text
[VHDL2HIF] ... - INFO: HIF description written in: .../adder_reg.hif.xml
[VHDL2HIF] ... - INFO: HIF translation has been completed.
```

### Look at the HIF

```sh
grep -nE "<(PORT|SIGNAL|STATETABLE|GLOBALACTION)[ >]" adder_reg.hif.xml
```

It prints twelve lines. Besides the seven `PORT`s and the three `SIGNAL`s, you find the two halves of the architecture stored in two different places:

```mermaid
flowchart LR
    subgraph src["adder_reg.vhd"]
        c1["p <= a xor b;<br/>s_nxt <= ...;<br/>c_nxt <= ...;"]
        c2["regs : process (clk, rst)"]
    end
    subgraph hif["adder_reg.hif.xml"]
        g["GLOBALACTION<br/>three ASSIGNs"]
        st["STATETABLE name=regs"]
    end
    c1 --> g
    c2 --> st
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
    class c1,c2 file
    class g,st hif
    style src fill:#cffafe,stroke:#0e7490,stroke-width:2px,color:#111
    style hif fill:#fce7f3,stroke:#be185d,stroke-width:2px,color:#111
```

- The **concurrent assignments** go into the `GLOBALACTION` of the design unit.
- The **process** becomes a `STATETABLE`, the HIF node for a process, with the same name, `regs`.

Keep this in mind for step 4: `verilog2hif` does not use `GLOBALACTION`. It rewrites every Verilog `assign` into a process, so the same circuit can reach HIF in two different shapes depending on the language it came from.

## Step 2: HIF to VHDL

> **macOS:** same as Linux.

```sh
hif2vhdl adder_reg.hif.xml -D generated
```

Like `hif2verilog`, it takes `-D` for the output directory. The last lines of the log are:

```text
[HIF2VHDL] ... - INFO: Generating VHDL code for unit adder_reg.
[HIF2VHDL] ... - INFO: Code generation completed.
[HIF2VHDL] ... - INFO:  -- Command "hif2vhdl -D generated adder_reg.hif.xml " Done --
```

### Look at the result

`hif2vhdl` puts its files in a `src/` subdirectory of the one you give:

```sh
cat generated/src/adder_reg.vhd
```

It is the same design, with a few changes of spelling:

| Original | Generated |
| -------- | --------- |
| `signal p : std_logic;` | `signal p: std_logic := 'U';` |
| `s_nxt <= p xor cin;` | `s_nxt <= cin xor p;` |
| `c_nxt <= (a and b) or (p and cin);` | `c_nxt <= (a and b) or (cin and p);` |
| `elsif rising_edge(clk) then` | `ELSIF ieee.std_logic_1164.rising_edge(clk) THEN` |

- Every signal gets an explicit initial value, `'U'` ("uninitialized"). It is the default VHDL would use anyway, so nothing changes.
- The operands of `xor` and `and` may be swapped. The operations are commutative, so nothing changes either.
- `rising_edge` is written with the full name of the package it comes from.
- Some keywords are in upper case (`ENTITY`, `PROCESS`, `IF`...), others in lower case (`signal`, `xor`...). VHDL does not care.

The concurrent assignments are still concurrent assignments, and the process still has its name, `regs`.

## Step 3: HIF to Verilog

> **macOS:** same as Linux.

The same HIF file can be written as Verilog:

```sh
hif2verilog adder_reg.hif.xml -D generated
```

```sh
cat generated/adder_reg.v
```

```verilog
    wire p;
    wire s_nxt;
    wire c_nxt;

    assign p = a ^ b;
    assign s_nxt = cin ^ p;
    assign c_nxt = (a & b) | (cin & p);

    always @( posedge clk, posedge rst ) begin
        if ( rst === 1'b1 ) begin
            sum <= 1'b0;
            cout <= 1'b0;
        end
        else begin
            sum <= s_nxt;
            cout <= c_nxt;
        end

    end
```

The two halves are translated differently:

```mermaid
flowchart LR
    subgraph before["VHDL"]
        i1["p <= a xor b;"]
        i2["process (clk, rst)"]
        i3["elsif rising_edge(clk)"]
    end
    subgraph after["Verilog"]
        o1["wire p;<br/>assign p = a ^ b;"]
        o2["always @( posedge clk, posedge rst )"]
        o3["else"]
    end
    i1 --> o1
    i2 --> o2
    i3 --> o3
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
    class i1,i2,i3 file
    class o1,o2,o3 be
    style before fill:#cffafe,stroke:#0e7490,stroke-width:2px,color:#111
    style after fill:#ffedd5,stroke:#c2410c,stroke-width:2px,color:#111
```

- Each **concurrent assignment** becomes a continuous `assign`, and the signals it drives become `wire`s.
- The **clocked process** needs more work. VHDL has no edges in a sensitivity list: the process wakes up on any change of `clk` and tests the edge in its body with `rising_edge(clk)`. Verilog does the opposite: the edge goes in the sensitivity list. So `hif2verilog` moves the edges there (`posedge clk`, and `posedge rst` for the asynchronous reset) and the `elsif rising_edge(clk)` branch becomes a plain `else`.
- `sum` and `cout` are now `output reg`, because a process assigns them.
- The reset is tested with `rst === 1'b1`. Here `===` works like `==`.

Both directions from VHDL work. If you have Icarus Verilog, you can simulate the generated Verilog to check its behavior: that is how `hif-regression` tests VHDL designs, since it has no VHDL simulator either.

## Step 4: Verilog back to VHDL

> **macOS:** same as Linux.

Now go the other way. Take the Verilog you just generated, translate it into HIF, and write it as VHDL. Use a different output directory, so you do not overwrite the result of step 2:

```sh
verilog2hif generated/adder_reg.v -o adder_reg_v.hif.xml
hif2vhdl adder_reg_v.hif.xml -D generated/from-verilog
```

Both tools report success. Look at the result:

```sh
cat generated/from-verilog/src/adder_reg.vhd
```

The declarations at the top of the architecture are the interesting part:

```vhdl
ARCHITECTURE behav OF adder_reg IS

    variable p: std_logic := 'X';
    variable s_nxt: std_logic := 'X';
    variable c_nxt: std_logic := 'X';
    PROCEDURE hif_cone_c_nxt_0 IS
    BEGIN

        p := a xor b;
        c_nxt := (a and b) or (cin and p);

    END;
```

This is **not valid VHDL**. A plain `variable` can only be declared inside a process or a subprogram; in the declarative part of an architecture VHDL only allows a `shared variable`. Any VHDL compiler or simulator rejects the file.

The rest of the file also differs from step 2, because the design went through Verilog first: the process `regs` is now `process_0`, the architecture `rtl` is now `behav`, and the clock edge is written `clk'event and (clk = '1')`.

### Where does it come from?

```mermaid
flowchart LR
    v["generated/adder_reg.v<br/>assign s_nxt = ...;<br/>always @(posedge clk ...)"] -- "verilog2hif<br/>OK" --> h(["HIF<br/>VARIABLE p, s_nxt, c_nxt<br/>PROCEDURE hif_cone_*<br/>STATETABLE process_0"])
    h -- "hif2vhdl<br/>reports success" --> o["VHDL<br/>variable in the architecture"]
    o --> x["rejected by<br/>any VHDL compiler"]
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
    class v file
    class h hif
    class o,x bad
```

`verilog2hif` handles an `assign` whose result is read by a clocked process in its own way: it turns the assigned wire into a `VARIABLE` and the assignment into a small `PROCEDURE` (a logic "cone", `hif_cone_*`), and the process calls that procedure right before it reads the value. You can see it in the generated file: `hif_cone_s_nxt_0;` comes just before `sum <= s_nxt;`. The HIF has no `GLOBALACTION` content at all, as step 1 said.

That HIF is fine for Verilog. `hif2vhdl` then prints the variables where they stand, at the level of the architecture, where VHDL does not accept them. So the failing stage is `hif2vhdl`, in `hif-backend`. It is tracked upstream as [hif-backend#94](https://github.com/hif-project/hif-backend/issues/94).

Do not use `vhdl2hif` as a judge here. It is more tolerant than the VHDL standard and reads this file back without complaints, so "it reparses" does not mean "it is valid VHDL". Try it:

```sh
vhdl2hif generated/from-verilog/src/adder_reg.vhd -o check
```

It ends with `HIF translation has been completed.`, even though the file is invalid. The clean up below removes `check.hif.xml`.

The problem has a 12-line input that reproduces it: see [Reproducing Problems](../../docs/reproducing-problems.md#backend-verilog-to-vhdl-declares-variables-in-the-architecture).

## What you learned

```mermaid
flowchart LR
    vhd["VHDL"] -- "vhdl2hif<br/>works" --> h(["HIF"])
    v["Verilog"] -- "verilog2hif<br/>works" --> h
    h -- "hif2vhdl<br/>works for VHDL-sourced HIF" --> o1["VHDL"]
    h -- "hif2verilog<br/>works" --> o2["Verilog"]
    h -. "hif2vhdl on Verilog-sourced HIF<br/>invalid VHDL (#94)" .-> o3["VHDL"]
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
    class vhd,v,o1,o2 file
    class h hif
    class o3 bad
```

- HIF is shared by both languages, so one frontend and any backend can be combined.
- VHDL concurrent assignments are stored in `GLOBALACTION`, processes in `STATETABLE`s.
- VHDL → VHDL and VHDL → Verilog work on this design, clocked process included.
- Verilog → VHDL runs without errors but its output is not valid VHDL as soon as a process reads an `assign`ed wire. A tool that exits with 0 is not proof that its output is correct: check it with an independent tool.

## Files created

```mermaid
flowchart LR
    s["adder_reg.vhd"] -- vhdl2hif --> h["adder_reg.hif.xml"]
    h -- hif2vhdl --> o1["generated/src/adder_reg.vhd"]
    h -- hif2verilog --> o2["generated/adder_reg.v"]
    h -- hif2verilog --> t["HIF2VERILOG_01_Final_tree.hif<br/>HIF2VERILOG_01_Final_tree.hif.xml"]
    o2 -- verilog2hif --> h2["adder_reg_v.hif.xml"]
    h2 -- hif2vhdl --> o3["generated/from-verilog/src/adder_reg.vhd"]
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
    class s,o1,o2 file
    class h,h2 hif
    class o3 bad
    class t neutral
```

| File | Created by | What it is |
| ---- | ---------- | ---------- |
| `adder_reg.hif.xml` | `vhdl2hif` | The HIF translation of the VHDL design |
| `generated/src/adder_reg.vhd` | `hif2vhdl` | The regenerated VHDL |
| `generated/adder_reg.v` | `hif2verilog` | The design translated into Verilog |
| `adder_reg_v.hif.xml` | `verilog2hif` | The HIF translation of the generated Verilog |
| `generated/from-verilog/src/adder_reg.vhd` | `hif2vhdl` | The Verilog translated back into VHDL (invalid, see step 4) |
| `HIF2VERILOG_*` | `hif2verilog` | Intermediate dumps of the tree, written in the current directory |

Git ignores all of the generated files.

## Running on macOS

Tested on Apple Silicon with AppleClang (Xcode Command Line Tools) and Homebrew. The steps are the same as on Linux, with these differences.

Notes:

- Skip the `libhif.so` hint in step 0: the library is `hif-core/build/libhif.dylib` and the tools find it by themselves.
- Every other command works as written, and the outputs are the ones shown above, including the invalid VHDL of step 4.

## Clean up

> **macOS:** same as Linux.

```sh
rm -rf generated *.hif *.hif.xml
```

## Try it yourself

- Remove the asynchronous reset: make `regs` sensitive to `clk` only and drop the `if rst = '1'` branch. How does the `always` line change in step 3?
- Turn the reset into a synchronous one by moving the `if rst = '1'` test inside `if rising_edge(clk)`. Does `rst` stay in the Verilog sensitivity list?
- Write `clk'event and clk = '1'` instead of `rising_edge(clk)`, the older spelling of the same test, and check that step 3 gives the same Verilog.
- In step 4, start from [and2.v](../and2/and2.v) instead: it has no process, so is its VHDL valid?
- Run `vhdl2hif -h` and `hif2vhdl -h` to see all the options of each tool.
