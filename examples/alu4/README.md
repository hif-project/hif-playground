# Example: alu4 (fault injection on a CPU's ALU)

A second, bigger example. The first one, [and2](../and2/README.md), only moved a design between formats. Here `muffin` does the real work: it injects stuck-at faults into a 4-bit ALU, and you measure which faults a set of test vectors can detect.

The ALU is the block of a CPU that does the arithmetic and the logic. If one of its wires is permanently stuck at 0 or 1, the CPU silently computes wrong results, so it is one of the most important blocks to test.

By the end you will have:

- listed every stuck-at fault `muffin` finds in the ALU,
- built one design that carries all of them and can switch between them at runtime,
- run a fault campaign and read its coverage,
- seen why a weak test misses faults.

## What you need

- `verilog2hif`, `hif2verilog` and `muffin` on your `PATH`.
- Icarus Verilog, to simulate: `iverilog` and `vvp`.

If you have not built the tools yet, follow [docs/full-stack.md](../../docs/full-stack.md), including `hif-muffin` (on macOS, see [Running on macOS](#running-on-macos)). Install the simulator with:

```sh
sudo apt install iverilog
```

> **macOS:** different. Install it with `brew install icarus-verilog`.

Check that everything is found:

```sh
which verilog2hif hif2verilog muffin iverilog vvp
```

If a tool complains about `libhif.so`, add the `hif-core` build to the loader path (see [and2, step 0](../and2/README.md#step-0-set-up-the-shell)).

> **macOS:** different. Skip this hint: the library is `libhif.dylib` and the tools find it by themselves.

## The idea in one picture

```mermaid
flowchart LR
    v["alu4.v<br/>Verilog"] -- verilog2hif --> h(["alu4.hif.xml<br/>HIF"])
    h -- "muffin --list-faults" --> j["faults.json<br/>the fault list"]
    h -- "muffin --instrument" --> hi(["alu4_instrumented.hif.xml<br/>HIF + fault port"])
    hi -- hif2verilog --> g["generated/alu4.v<br/>Verilog"]
    g -- "iverilog + tb.v" --> s["fault campaign<br/>coverage report"]
    j -. "tells you what each<br/>fault id means" .-> s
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
    class h,hi hif
    class j mu
    class s rg
```

The key trick: `muffin --instrument` does not create one design per fault. It adds one input port, `muffinMutPort`, to the design. That single port selects which fault is active:

```mermaid
flowchart LR
    p["muffinMutPort = 0"] --> g["golden design<br/>no fault"]
    q["muffinMutPort = N"] --> f["fault N active<br/>all others off"]
    g --> d["same compiled design"]
    f --> d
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
    class p,q mu
    class g fe
    class f bad
    class d be
```

So a campaign over many faults is one compilation and many simulations, each one only changing the value of that port.

## The design

[alu4.v](alu4.v) is a purely combinational 4-bit ALU. It has two 4-bit operands, a 3-bit operation code and three outputs: the result and two flags.

| op | Operation | result |
| -- | --------- | ------ |
| 000 | ADD | a + b |
| 001 | SUB | a - b |
| 010 | AND | a & b |
| 011 | OR | a \| b |
| 100 | XOR | a ^ b |
| 101 | Shift left | a << 1 |
| 110 | Shift right | a >> 1 |
| 111 | Pass B | b |

The flags are `zero` (the result is 0) and `carry` (carry out of ADD, borrow out of SUB, 0 for the other operations).

Inside, the adder and the subtractor each drive a 5-bit wire, a multiplexer driven by `op` picks one 5-bit value, and the three outputs are taken from it:

```mermaid
flowchart LR
    a["a [3:0]"] --> sum["sum<br/>a + b"]
    b["b [3:0]"] --> sum
    a --> diff["diff<br/>a - b"]
    b --> diff
    a --> lg["AND, OR, XOR,<br/>shifts, pass B"]
    b --> lg
    sum --> mux{{"multiplexer<br/>selected by op"}}
    diff --> mux
    lg --> mux
    op["op [2:0]"] --> mux
    mux --> full["full [4:0]"]
    full --> result["result [3:0]"]
    full --> carry["carry"]
    full --> zero["zero"]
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
    class a,b,op file
    class sum,diff fe
    class lg neutral
    class mux rg
    class full hif
    class result,carry,zero be
```

Why it is written this way: `muffin` finds fault locations in assignments. Writing the ALU as separate `assign`/`wire` statements gives a small, readable fault list. (Writing it as one `always` block with blocking assignments makes the frontend add helper variables, and the fault list roughly quadruples with duplicates. If you want to see it, try it after finishing this example.)

## Step 0: set up

> **macOS:** same as Linux.

Work from this directory, and keep every generated file in `work/`:

```sh
cd examples/alu4
mkdir -p work
```

## Step 1: Verilog to HIF

> **macOS:** same as Linux.

```sh
verilog2hif -o work/alu4 alu4.v
```

`-o work/alu4` is the output name without extension. The tool writes `work/alu4.hif.xml`.

## Step 2: list the faults

> **macOS:** same as Linux, but check the order of the ids: see the note below.

```sh
muffin work/alu4.hif.xml --list-faults work/faults.json
```

`muffin` reports:

```text
INFO: Found 6 injectable location(s).
INFO: Enumerated 42 stuck-at fault(s).
INFO: Wrote fault list to work/faults.json.
```

A **location** is a signal `muffin` can force. A **fault** is a location stuck at 0 or at 1, on one bit. Each location gives two faults for every bit of its width:

```mermaid
flowchart TB
    L["6 locations"] --> s["sum<br/>5 bits"]
    L --> d["diff<br/>5 bits"]
    L --> f["full<br/>5 bits"]
    L --> r["result<br/>4 bits"]
    L --> z["zero<br/>1 bit"]
    L --> c["carry<br/>1 bit"]
    s --> s2["10 faults"]
    d --> d2["10 faults"]
    f --> f2["10 faults"]
    r --> r2["8 faults"]
    z --> z2["2 faults"]
    c --> c2["2 faults"]
    s2 --> T["42 faults<br/>5+5+5+4+1+1 = 21 bits, x2"]
    d2 --> T
    f2 --> T
    r2 --> T
    z2 --> T
    c2 --> T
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
    class L mu
    class s,d fe
    class f hif
    class r,z,c be
    class s2,d2,f2,r2,z2,c2 neutral
    class T rg
```

Open `work/faults.json`. Each fault looks like this:

| Field | Meaning |
| ----- | ------- |
| `id` | The number you drive on `muffinMutPort` to activate this fault |
| `type` | `stuck-at-0` or `stuck-at-1` |
| `signal` | Which signal is forced |
| `bit` / `width` | Which bit, out of how many |
| `source` / `line` | Where the signal is written in `alu4.v` |

`golden_fault_id` is `0`: the value of `muffinMutPort` that means "no fault".

The ids follow a regular pattern. Within a signal, a bit takes two consecutive ids: stuck-at-0, then stuck-at-1.

```mermaid
flowchart LR
    subgraph ids["fault ids"]
        direction LR
        A["1 to 10<br/>sum"] --- B["11 to 20<br/>diff"] --- C["21 to 30<br/>full"] --- D["31 to 38<br/>result"] --- E["39, 40<br/>zero"] --- F["41, 42<br/>carry"]
    end
    G["example: id 31 = result bit 0 stuck-at-0<br/>id 32 = result bit 0 stuck-at-1<br/>id 33 = result bit 1 stuck-at-0"]
    ids --> G
    style ids fill:#dbeafe,stroke:#1d4ed8,stroke-width:2px,color:#111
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
    class A,B fe
    class C hif
    class D,E,F be
    class G neutral
```

You can check any id yourself:

```sh
grep -B2 -A6 '"id": 31,' work/faults.json
```

> **Check the order of your ids.** `verilog2hif` does not always write the signals in the same order: on macOS, running it again on the same `alu4.v` sometimes puts `zero` before `result` (4 runs out of 10 in our test; not yet checked on Linux). `muffin` numbers the faults in that order, so in those runs `zero` is 31 and 32 and `result` is 33 to 40. Check with:
>
> ```sh
> grep '"signal"' work/faults.json | uniq -c
> ```
>
> It must list `sum`, `diff`, `full`, `result`, `zero`, `carry` in this order. If `zero` comes before `result`, run step 1 again: the ids in the rest of this README, and in the demo of step 6, assume the order shown above.

## Step 3: instrument the design

> **macOS:** same as Linux.

```sh
muffin work/alu4.hif.xml --instrument -o work/alu4_instrumented.hif.xml
```

Among the log lines:

```text
INFO: Wired activation port through 1 view(s) and 0 instance(s).
INFO: Instrumented 6 location(s).
```

The activation port has been added to the design and every location has been rewritten so that the right value of that port forces it.

## Step 4: back to Verilog

> **macOS:** same as Linux.

`hif2verilog` leaves intermediate dumps in the current directory, so run it from inside `work/` to keep them out of the source tree:

```sh
cd work
hif2verilog alu4_instrumented.hif.xml -D generated
cd ..
```

The result is `work/generated/alu4.v`.

## Step 5: look at what changed

> **macOS:** same as Linux.

```sh
grep -c muffinMutPort work/generated/alu4.v
sed -n 6,16p work/generated/alu4.v
```

The module has a new input, `muffinMutPort`, 32 bits wide:

```mermaid
flowchart LR
    subgraph before["alu4.v (original)"]
        o1["a, b, op"]
        o2["result, zero, carry"]
    end
    subgraph after["generated/alu4.v (instrumented)"]
        n1["a, b, op"]
        n2["muffinMutPort [31:0]<br/><b>new input</b>"]
        n3["result, zero, carry"]
    end
    o1 --> n1
    o2 --> n3
    style before fill:#cffafe,stroke:#0e7490,stroke-width:2px,color:#111
    style after fill:#ffedd5,stroke:#c2410c,stroke-width:2px,color:#111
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
    class o1,o2 file
    class n1,n3 be
    class n2 mu
```

Each location is now a chain of conditions. For example, the first one, `sum`, becomes a multiplexer on the port:

```mermaid
flowchart LR
    m{"muffinMutPort"}
    m -- "= 1" --> f1["sum with bit 0<br/>forced to 0"]
    m -- "= 2" --> f2["sum with bit 0<br/>forced to 1"]
    m -- "= 3 ... 10" --> f3["other bits<br/>of sum"]
    m -- "anything else<br/>including 0" --> g["the original<br/>a + b"]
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
    class m mu
    class f1,f2,f3 bad
    class g fe
```

Two things in the generated file will look different from your source, and both are expected:

- The outputs are `reg` driven by `always` blocks instead of `assign`, as in the and2 example.
- The intermediate wires `sum`, `diff` and `full` were folded into each `always` block by the frontend, so the same logic appears three times, once per output. The three copies compute the same values, and the same fault id forces the same bit in all of them.

## Step 6: run the fault campaign

> **macOS:** same as Linux.

[tb.v](tb.v) is the testbench. It instantiates the generated, instrumented ALU as the design under test, and computes the correct answer by itself with a separate model written in the testbench, so the check does not depend on the design. It does four things:

```mermaid
flowchart TB
    s1["1. Golden run<br/>muffinMutPort = 0<br/>all 2048 vectors vs the model"] --> s2
    s2["2. Campaign<br/>for each fault id 1 to 42<br/>apply the vectors, count the wrong outputs"] --> s3
    s3["3. Summary<br/>fault coverage =<br/>faults seen / total faults"] --> s4
    s4["4. Demo<br/>switch faults with the inputs held still"]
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
    class s1 fe
    class s2 mu
    class s3 rg
    class s4 file
```

A vector is one combination of `op`, `a` and `b`: 3 + 4 + 4 = 11 bits, so 2048 vectors cover every possible input. A fault is **detected** when at least one vector makes the faulty design differ from the model.

Compile and run:

```sh
iverilog -o work/sim work/generated/alu4.v tb.v
vvp work/sim
```

### Read the golden run

```text
=== Golden run: muffinMutPort = 0 ===
  2048 vectors, 0 mismatches against the model
```

With the port at 0 the instrumented design behaves exactly like the original. If this line ever shows mismatches, stop: the instrumentation or the model is wrong, and the campaign results mean nothing.

### Read the campaign

For each fault the testbench prints how many of the 2048 vectors expose it. You get 42 lines; the groups look like this:

| Fault ids | Signal | Vectors that expose each fault | Why |
| --------- | ------ | ------------------------------ | --- |
| 1 to 8 | `sum`, bits 0 to 3 | 128 | `sum` only reaches the output when `op` is ADD, which is 256 vectors. A stuck-at-0 shows only when the bit should be 1, which is half of them |
| 9, 10 | `sum`, bit 4 | 120 and 136 | Bit 4 is the carry out: it is 1 for 120 of the 256 pairs of operands, and 0 for the other 136 |
| 11 to 20 | `diff` | same as `sum` | Same reasoning, for SUB |
| 21 to 30 | `full` | 240 to 1808 | `full` feeds the output for every operation, so many more vectors see it |
| 31 to 38 | `result` | 896 to 1152 | Forced on the output itself |
| 39 to 42 | `zero`, `carry` | 210 to 1838 | Single-bit flags |

Compare with the output you got: the numbers should match this table.

This table is the main thing to understand about fault injection: **a fault deep inside one branch of the logic is exposed by few vectors, a fault near the output by many.**

### Read the summary

```text
=== Summary ===
  detected 42 of 42 faults  (100% fault coverage)
```

Exhaustive testing detects every fault, so this ALU has no redundant logic hiding a fault.

### Read the demo

The last section holds the inputs still at `a=7, b=1, op=ADD` and only moves `muffinMutPort`:

| mut | Result | Carry | Zero | What happened |
| --- | ------ | ----- | ---- | ------------- |
| 0 | 8 | 0 | 0 | Golden |
| 40 | 8 | 0 | **1** | `zero` stuck-at-1 is visible |
| 0 | 8 | 0 | 0 | Cleared: back to golden |
| 42 | 8 | **1** | 0 | `carry` stuck-at-1 is visible |
| 0 | 8 | 0 | 0 | Cleared |
| 32 | **9** | 0 | 0 | `result[0]` stuck-at-1 is visible |
| 31 | 8 | 0 | 0 | `result[0]` stuck-at-0 is **not** visible |

The last row is the important one. The fault is real and active, but bit 0 of 8 is already 0, so forcing it to 0 changes nothing. This input cannot detect that fault. Another input would.

```mermaid
flowchart LR
    f["fault is active"] --> q{"does the input put the<br/>opposite value on the wire?"}
    q -- yes --> v["output changes<br/>fault DETECTED"]
    q -- no --> n["output unchanged<br/>fault NOT detected<br/>by this vector"]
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
    class f mu
    class q rg
    class v bad
    class n neutral
```

## Step 7: see a weak test fail

> **macOS:** same as Linux.

Fault coverage depends on the vectors you apply, not only on the design. Run the campaign again with only the first 256 vectors. Since `op` is the top 3 bits of the vector, these are all the ADD vectors and nothing else:

```sh
iverilog -P tb.NUM_VECTORS=256 -o work/sim256 work/generated/alu4.v tb.v
vvp work/sim256
```

The golden run still passes, but the summary now reads:

```text
  detected 32 of 42 faults  (76% fault coverage)
```

and ten faults are reported as `NOT DETECTED`: ids 11 to 20, the `diff` faults.

```mermaid
flowchart LR
    t["test: ADD vectors only"] --> sum["sum is used"]
    t --> diff["diff is never selected<br/>by the multiplexer"]
    sum --> d1["faults 1 to 10<br/>detected"]
    diff --> d2["faults 11 to 20<br/>NOT detected"]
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
    class t rg
    class sum,diff,d1 fe
    class d2 bad
```

The subtractor is broken in 10 different ways and this test would pass the chip. That is exactly what fault injection is for: it measures how good a test is. A test that only exercises ADD looks fine until you ask which faults it can see.

Now try other values yourself. The vector is `{op, a, b}`, so each operation owns a block of 256 vectors:

| `NUM_VECTORS` | Operations covered |
| ------------- | ------------------ |
| 256 | ADD |
| 512 | ADD, SUB |
| 768 | ADD, SUB, AND |
| 2048 | all |

Find the smallest `NUM_VECTORS` that gives 100% coverage.

## Files created

```mermaid
flowchart LR
    v["alu4.v"] -- verilog2hif --> x["work/alu4.hif.xml"]
    x -- "muffin --list-faults" --> j["work/faults.json"]
    x -- "muffin --instrument" --> xi["work/alu4_instrumented.hif.xml"]
    xi -- hif2verilog --> g["work/generated/alu4.v"]
    g --> sim["work/sim"]
    tb["tb.v"] --> sim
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
    class v,g,tb file
    class x,xi hif
    class j mu
    class sim rg
```

Everything in `work/` is generated and can be deleted. Git ignores it.

## Running on macOS

Tested on Apple Silicon with AppleClang (Xcode Command Line Tools) and Homebrew. The steps are the same as on Linux, with these differences.

Notes:

- Install Icarus Verilog with `brew install icarus-verilog`.
- Skip the `libhif.so` hint: the library is `hif-core/build/libhif.dylib` and the tools find it by themselves.
- Every other command works as written, and the outputs are the ones shown above.

## Clean up

> **macOS:** same as Linux.

```sh
rm -rf work
```

## Try it yourself

- Change an operation in `alu4.v` (for example make SUB compute `b - a`), run the flow again and see how the fault list and the campaign change.
- Widen the ALU to 8 bits. How many faults does `muffin` find now, and how many vectors does exhaustive testing need?
- Write a test that reaches 100% coverage with far fewer than 2048 vectors.
- Read [hif-muffin's known limitations](https://github.com/hif-project/hif-muffin/blob/develop/docs/known-limitations.md) to see what `muffin` cannot do yet. For instance, in a design with several instances of one module, a fault is active in all of them at once.
