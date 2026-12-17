# Example: rv32i (fault injection on a RISC-V CPU)

A third example, and a bigger one. [and2](../and2/README.md) moved a design between formats and [alu4](../alu4/README.md) injected faults into one ALU. Here the target is a whole CPU: a single-cycle RISC-V core (RV32I subset).

This example takes the CPU as far as the toolchain can go today, and then reaches a known problem. That is deliberate: it shows both what scales and where the limits are.

By the end you will have:

- translated a real CPU to HIF,
- listed its 2248 stuck-at faults and seen where they are,
- instrumented the whole core with `muffin`,
- hit the point where the regenerated Verilog stops compiling, and understood why.

## Where the design comes from

[mini_rv32i.v](mini_rv32i.v) is copied, unchanged, from [Borto71/rv32-verilator-demo](https://github.com/Borto71/rv32-verilator-demo), under the MIT license (see [LICENSE](LICENSE)). It is kept unchanged on purpose so that the result can be reproduced on the original file.

That repository also has a firmware, testbenches for Verilator and Icarus, and Makefiles that run the core. They need a RISC-V toolchain and are not needed here: this example only uses the HIF tools.

## What you need

- `verilog2hif`, `hif2verilog` and `muffin` on your `PATH` (see [docs/full-stack.md](../../docs/full-stack.md); on macOS, see [Running on macOS](#running-on-macos)).
- Icarus Verilog (`iverilog`), used to check the generated Verilog: `sudo apt install iverilog`.

> **macOS:** different. Install Icarus Verilog with `brew install icarus-verilog`.

## The design

The core executes one instruction per clock cycle. It supports eight instructions: `LUI`, `ADDI`, `ADD`, `SUB`, `LW`, `SW`, `BEQ` and `EBREAK`.

```mermaid
flowchart LR
    pc["pc<br/>program counter"] --> imem["imem<br/>256 words<br/>instruction memory"]
    imem --> instr["instr"]
    instr --> dec["decode<br/>opcode, funct3, funct7<br/>rs1, rs2, rd, immediates"]
    dec --> rf["x[0:31]<br/>register file"]
    rf --> alu["ADD, SUB<br/>address adder"]
    dec --> alu
    alu --> wb["write back to x[rd]"]
    wb --> rf
    alu --> sel{"address<br/>0x8... ?"}
    sel -- no --> dmem["dmem<br/>256 words<br/>data memory"]
    sel -- yes --> mmio["MMIO<br/>io_in_a, io_in_b, io_op<br/>io_out_res"]
    dec --> br["BEQ: compare<br/>and branch"]
    rf --> br
    br --> pc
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
    class pc,sel rg
    class imem,instr,dmem file
    class dec mu
    class rf,wb hif
    class alu fe
    class mmio be
    class br neutral
```

Two details matter for what follows:

- The CPU has **memories**: `imem`, `dmem` and the register file `x` are all declared as Verilog arrays (for example `reg [31:0] x[0:31];`).
- It talks to the outside through a small **MMIO** window at address `0x8000_0000`: two operands, an operation code and a result. The firmware in the original repository reads them, adds or subtracts, and writes the result back.

## Step 0: set up

> **macOS:** same as Linux.

Work from this directory, and keep generated files in `work/`:

```sh
cd examples/rv32i
mkdir -p work
```

## Step 1: Verilog to HIF

> **macOS:** same as Linux.

```sh
verilog2hif -o work/rv32i mini_rv32i.v
```

This works on the first try, even though the design has a function, a task, arrays and an `integer` loop. The tool writes `work/rv32i.hif.xml`.

## Step 2: list the faults

> **macOS:** same as Linux.

```sh
muffin work/rv32i.hif.xml --list-faults work/faults.json
```

```text
INFO: Found 44 injectable location(s).
INFO: Enumerated 2248 stuck-at fault(s).
INFO: Wrote fault list to work/faults.json.
```

The ALU of the previous example had 6 locations and 42 faults. This CPU has 44 locations and 2248 faults, about 50 times more. A location is a place in the source where a signal is assigned, and each bit of it gets a stuck-at-0 and a stuck-at-1.

### Where the faults are

Each group of faults belongs to a part of the CPU:

```mermaid
flowchart TB
    T["2248 faults"] --> A["Program counter<br/>and control<br/><b>644</b>"]
    T --> B["Register file<br/><b>542</b>"]
    T --> C["Fetch and decode<br/><b>354</b>"]
    T --> D["Memory and MMIO<br/><b>580</b>"]
    T --> E["Debug output x3_out<br/><b>128</b>"]
    A --> A1["pc 640<br/>done 4"]
    B --> B1["x 512<br/>rd, rs1, rs2 30"]
    C --> C1["instr 64, opcode 14<br/>funct3 6, funct7 14<br/>four immediates 256"]
    D --> D1["mmio_read_return 256<br/>io_out_res 128, io_out_valid 4<br/>addr_i, addr_s, dmem 192"]
    E --> E1["x3_out 128"]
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
    class T mu
    class A rg
    class B hif
    class C fe
    class D be
    class E,A1,B1,C1,D1,E1 neutral
```

You can count any signal yourself:

```sh
grep -c '"signal": "pc"' work/faults.json
```

This prints `640`. The `pc` is the most faulted signal because it is assigned in 10 different places (one per instruction kind), and each place is 32 bits wide: 10 x 32 x 2 = 640.

Note that `muffin` counts the register file `x` by the width of one register, 32 bits, so `x` contributes 512 faults. It does not count one per register. The same holds for the data memory `dmem`: 64 faults, not one pair per word.

To check every number of the diagram at once:

```sh
grep -o '"signal": "[^"]*"' work/faults.json | sort | uniq -c | sort -rn
```

Compare with the ALU of the previous example:

| | alu4 | rv32i |
| --- | ---- | ----- |
| Locations | 6 | 44 |
| Faults | 42 | 2248 |
| Inputs to try | 2048, all of them | astronomically many: two 32-bit operands plus a whole program |
| How to test | one exhaustive loop | run a program per fault |

For the ALU, exhaustive testing was easy. For a CPU it is impossible, so a real fault campaign runs a **test program** on every faulty version of the core and compares the outcome with the fault-free run. That is why this example, in the original repository, comes with a firmware.

## Step 3: instrument the design

> **macOS:** same as Linux.

```sh
muffin work/rv32i.hif.xml --instrument -o work/rv32i_instrumented.hif.xml
```

```text
INFO: Wired activation port through 1 view(s) and 0 instance(s).
INFO: Instrumented 44 location(s).
```

It works. Compare the sizes:

```sh
ls -lh work/rv32i.hif.xml work/rv32i_instrumented.hif.xml
```

The file grows from about 300 KB to about 18 MB. Each of the 2248 faults adds a branch to the multiplexer that selects between the fault and the normal value, and all of them live in the one design.

```mermaid
flowchart LR
    a["rv32i.hif.xml<br/>~300 KB"] -- "muffin --instrument<br/>+ 2248 fault branches" --> b["rv32i_instrumented.hif.xml<br/>~18 MB"]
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
    class a hif
    class b mu
```

## Step 4: back to Verilog

> **macOS:** same as Linux.

```sh
cd work
hif2verilog rv32i_instrumented.hif.xml -D generated
cd ..
```

The tool reports success and writes `work/generated/mini_rv32i.v`. This is where the example stops being green.

## Step 5: try to compile the result

> **macOS:** same as Linux.

First, check that the original design is valid. It is:

```sh
iverilog -o /dev/null mini_rv32i.v
echo $?
```

This prints `0`. Now the regenerated one:

```sh
iverilog -o /dev/null work/generated/mini_rv32i.v
```

The output starts with:

```text
work/generated/mini_rv32i.v:23: warning: Extra digits given for sized binary constant.
work/generated/mini_rv32i.v:23: syntax error
```

It does not compile. Look at the three memories in the generated file:

```sh
grep -nE "reg \[[0-9]+:0\] (x|imem|dmem) " work/generated/mini_rv32i.v | cut -c1-80
```

| Memory | Original | Generated |
| ------ | -------- | --------- |
| `x` | `reg [31:0] x[0:31]` | `reg [31:0] x = 032'bxxxx132'bxxxx...` |
| `imem` | `reg [31:0] imem [0:255]` | `reg [255:0] imem = 32'bxxxx...` |
| `dmem` | `reg [31:0] dmem [0:255]` | `reg [255:0] dmem = 32'bxxxx...` |

The word width is lost, the number of words becomes a bit width, and the initial value is garbage.

### Is muffin to blame?

No. Regenerate the **uninstrumented** HIF and compile it:

```sh
cd work
hif2verilog rv32i.hif.xml -D golden
cd ..
iverilog -o /dev/null work/golden/mini_rv32i.v
```

It fails in the same way (on line 22, because without `muffinMutPort` the file has one line less), with `muffin` out of the chain. The problem is in `hif2verilog`, which cannot write memory arrays.

```mermaid
flowchart LR
    v["mini_rv32i.v"] -- verilog2hif --> h(["HIF"])
    h -- "muffin<br/>list and instrument<br/>OK" --> hi(["instrumented HIF"])
    h -- hif2verilog --> g1["Verilog<br/>broken arrays"]
    hi -- hif2verilog --> g2["Verilog<br/>broken arrays"]
    g1 --> x1["iverilog:<br/>syntax error"]
    g2 --> x2["iverilog:<br/>syntax error"]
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
    class h,hi hif
    class g1,g2,x1,x2 bad
```

This is a documented backend problem, with a 12-line input that reproduces it: see [Reproducing Problems](../../docs/reproducing-problems.md#backend-memory-arrays-are-written-as-broken-verilog).

## What you learned

```mermaid
flowchart LR
    s1["verilog2hif<br/>handles a full CPU"] --> s2["muffin<br/>lists 2248 faults<br/>and instruments them"] --> s3["hif2verilog<br/>cannot write<br/>memory arrays"] --> s4["no simulation<br/>of the faulty CPU yet"]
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
    class s3 bad
    class s4 neutral
```

- The frontend and `muffin` scale from a 2-gate example to a CPU.
- The fault list of a CPU is large and dominated by control and data paths, so a campaign needs a test program, not an exhaustive loop.
- The backend does not support memory arrays yet, which blocks simulating this core. Until it does, designs that use memories, or a register file, can be listed and instrumented but not simulated through this flow.

## Files created

- `work/rv32i.hif.xml`: the CPU in HIF.
- `work/faults.json`: the 2248 faults.
- `work/rv32i_instrumented.hif.xml`: the instrumented CPU.
- `work/generated/mini_rv32i.v` and `work/golden/mini_rv32i.v`: the regenerated Verilog, with and without faults. Neither compiles.

Everything in `work/` is generated and can be deleted. Git ignores it.

## Running on macOS

Tested on Apple Silicon with AppleClang (Xcode Command Line Tools) and Homebrew. The steps are the same as on Linux, with these differences.

Notes:

- Install Icarus Verilog with `brew install icarus-verilog`.
- Every other command works as written, and the outputs are the ones shown above, including the errors of step 5.

## Clean up

> **macOS:** same as Linux.

```sh
rm -rf work
```

## Try it yourself

- Write a tiny design with just one memory (the [problem input](../../docs/problems/memory-array/mem4.v) is 12 lines) and see that it fails in the same way.
- In `work/faults.json`, find the faults on `done`. What does each one do to the CPU? A stuck-at-1 on `done` stops the program on the first cycle.
- Use the original repository's firmware and testbenches to run the **fault-free** core on its own simulator, and think about what outcome a fault should produce for the campaign to count it as detected.
