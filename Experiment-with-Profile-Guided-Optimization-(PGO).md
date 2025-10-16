## 1 - Introduction

<div style="text-align: justify">

Profile-Guided Optimization (PGO) is a compiler optimization technique that uses data from test runs to produce a faster and more efficient final binary. This technique can be found in compilers such as Go, GCC, Clang, and Rust. In LLVM (Clang), this technique uses a `.profdata` file to capture this real execution data.

In this research context, a specific PGO experiment was conducted. The objective of this study was to vary Path Coverage, a metric for test exhaustiveness. To execute this precise control and generate the necessary synthetic benchmarks, the [BenchGen](https://benchgen.github.io/) tool was utilized. The goal was to evaluate the effectiveness of compiler optimizations with and without PGO, when applied with execution profiles representing different levels of logical path coverage.

## 2 - Control Flow

The program's path execution flow defines the logical order and behavior of a program's execution. Program paths are formed by sequences of instructions executed, defined by how the control flow is diverted by logical code structures such as branches and loops.

<p align="center">
<img src="https://github.com/user-attachments/assets/764f8c8a-4c21-4501-a56d-2977222dd1f0">
</p>
<center style="font-size:12px;"><strong>Figure 1: Binary mapping representation of execution paths in conditional code in a CFG.
</strong></center></br></br></br>


In the code of **Figure 1**, we have some control structures (if) that define a new path to be followed upon successful verification. It is not difficult to perceive that depending on the value of the variable controlling the execution flow (in this case, PATH), we can have a program that executes faster or slower.

The use of variables or other artifices to control the execution flow helps us map the paths a program has taken. For this purpose, we can build a Control Flow Graph (CFG), which will show the possible paths of a program, as detailed in **Figure 1**.

## 3 - Profile Guided Optimization

Profile-Guided Optimization (PGO) is a form of optimization that collects information from "training" executions with the aim of improving the generated code. PGO saves this information in a `.profdata` file. By replacing purely static heuristics with empirical execution data, PGO allows the compiler to make more informed decisions about branch prediction, function inlining, loop unrolling, and code layout, thereby enhancing performance and efficiency.

In typical C, C++, and Rust compilers, PGO is integrated into the standard optimization pipeline rather than constituting a separate optimization level. Specifically in Clang, PGO acts as a refinement of existing optimization levels, especially -O2 and -O3. When profile data is provided via the `-fprofile-use` flag, Clang applies the chosen basic optimizations but supplements them with profile-guided information, generating code that more accurately reflects the observed run-time behavior of the program.

## 4 - Methodology

This section describes the entire process of conducting this experiment, as well as the tools used, addressing two methodological questions:

*RQ1: Where do the programs come from?*

*RQ2: How are we measuring performance?*

### 4.1 RQ1: Where do the programs come from?

Each experiment is linked with the benchmark used to produce it. These programs were generated automatically, via a new methodology to create benchmarks. Said methodology is based on L-Systems. Programs are described via an <a href="https://en.wikipedia.com/wiki/L-system">L-grammar</a>, whose expansions are mapped to C constructs. Next to each chart we shall provide the grammar that produced the program used in that experiment, plus a link to the actual program. For those interested, the benchmark generator is available (<a href="https://github.com/lac-dcc/BenchGen/">here</a>).

### 4.2 RQ2: Data Collection Process

#### 4.2.1 Hardware

To host the experiment, a machine with the following resources was used:

| Resource Type | Details |
| ------------- | ---------------- |
| Processor | Intel(R) Xeon(R) CPU E5-2680 v2 @ 2.80GHz |
| Memory | 32GB |
| Disk | 2TB |

#### 4.2.2 Software

For the software environment, the following resources were used:

| Operating System | Version |
| ---------------- | ------- |
| Ubuntu | [20.04 LTS](https://releases.ubuntu.com/focal/) |

| Compilers | Version |
| --------- | ------- |
| Clang | [16.0.6](https://clang.llvm.org/docs/ReleaseNotes.html) |

#### 4.2.3 Generated Programs

The generated programs started from the same grammar, yielding a structure that favored the generation of multiple paths with various operations performed in each path: *insert* and *contains* within a LOOP structure.

```txt
A = new B B
B = IF(LOOP(insert A contains), LOOP(insert A contains))
```

In total, 4 programs were generated with distinct generations: Generation 6, 7, 8, and 9. These values represent the depth levels at which BenchGen generates the programs and are associated with the program size (number of lines): the larger the integer value, the larger the program in lines of code.

#### 4.2.4 Reproducing the Experiments

The following commands were applied to reproduce the experiments:

```python
clang -fprofile-generate -O2 -o prog_gen benchmark.c
BENCH_PATH=1 ./prog_gen
llvm-profdata merge -output=default.profdata default.profraw
clang -fprofile-use=default.profdata -O2 -o prog_pgo benchmark.c
```

This sequence enables PGO optimization, trains by executing the binary the first time so that the default.profraw file with profile data is generated, converts the data from the .profraw file to default.profdata, and compiles the program again using the profile data for optimization of the generated binary.

Subsequently, our experiment executed the same program by varying the execution path controlled by the BENCH_PATH variable. To update this variable, we used an index i ranging from 1 to 63, and the final algorithm for updating the BENCH_PATH variable is:

```python
BENCH_PATH = BENCH_PATH | (1 << i)
```

Thus, the final algorithm captures metrics such as execution time and hardware counters:

```python
for i in 1..63:
    Compute:
        BENCH_PATH = BENCH_PATH | (1 << i)

    Run:
        BENCH_PATH ./prog_pgo

    Measure:
        Execution time via hyperfine
        Hardware counters via perf
```

<a href="https://github.com/sharkdp/hyperfine">Hyperfine</a> was used to collect compilation and benchmarking times, as it is capable of executing commands in an automated and configurable manner. Hardware information was extracted using the Linux command *perf*.

## Analysis of the Experiments

The results in <strong>Figure 2</strong> reveal two distinct behaviors of Profile-Guided Optimizations (PGO). In the expected case (Generations 6–8), the performance trend aligns with our intuition: when the execution path during the test resembles the path exercised during training, we observe significant speedups, often reaching 2×. Similar results in real-world applications have been reported in previous works [8, 27, 34].

As the number of bit inversions in PATH increases, however, the executed control flow diverges from the profiled execution, and the PGO benefit diminishes. Eventually, for highly divergent inputs, the profiled and unprofiled binaries converge to similar performance, as the compiler's profile-driven decisions no longer apply.

*Profile Overfitting*: The unexpected case arises in Generation 9. Here, PGO generates a very large speedup when execution follows the training path (more than 2.2×). However, as the path diverges, the optimized binary becomes slower than its unprofiled counterpart. This behavior suggests a case of profile overfitting: because PGO directs optimizations towards the observed hot path, the code in unprofiled paths may suffer from unfavorable decisions.

<p align="center"> <img src="https://github.com/user-attachments/assets/95cb3331-1019-452c-ad65-c2e3a43a899e"> </p> <center style="font-size:12px;"><strong>Figure 2: The impact of profile guided optimizations on clang -O2.</strong></center></br></br></br>


Reading the performance counters (perf counters), we observe in <strong>Figure 3</strong> that the impact of profiling is ambivalent, depending on the iteration. In all iterations (6, 7, 8, and 9), the use of the profile introduces an initial overhead manifested by CPU cycle peaks. In iterations 6, 7, and 8, after the initial drop, the performance of both cases stabilizes, suggesting that profiling did not bring gains for these programs. The scenario changes in Iteration 9, where optimization with profiling demonstrates superior performance, requiring approximately 10% fewer CPU cycles. This indicates that while the profiling phase always adds initial cost, in some cases it enables optimizations that result in resource savings.

<p align="center"> <img src="https://github.com/user-attachments/assets/49574324-22ef-4058-8001-190d322a3d66"> </p> <center style="font-size:12px;"><strong>Figure 3: The impact of profile guided optimizations on clang -O2 in terms of CPU Cycle. </strong></center></br></br></br>


We also observed that the program optimized with profile data presents more cache references and misses than the program optimized without them, as shown in <strong>Figure 4</strong> and <strong>Figure 5</strong>, as the test path diverges from the training path. The branch miss rate, on the other hand, does not show a large variation with the path divergence.

<p align="center"> <img src="https://github.com/user-attachments/assets/cb94d4fa-1f95-4c37-8d79-c698910172bb"> </p> <center style="font-size:12px;"><strong>Figure 4: The impact of profile guided optimizations on clang -O2 in terms of Cache Miss. </strong></center></br></br></br></br></br>


A plausible explanation for this effect is the difference in the number of inlined functions with and without profile data. Clang/LLVM makes inlining decisions at the call site level. A function call along the hot path may be aggressively inlined, while the same call on a cold path may not be inlined, leading to inconsistencies in call overhead, code size, and optimization opportunities.

Combined with profile-driven code layout and branch prediction, these selective optimizations can make unprofiled paths slower than in a neutral binary (without PGO). Thus, Generation 9 highlights a limitation of PGO: while it can offer substantial performance gains when training inputs are representative, it can degrade performance when the profile data overfits a restricted subset of execution paths.

<p align="center"> <img src="https://github.com/user-attachments/assets/3066c65e-0969-405b-89b0-dbc380b927f2"> </p> <center style="font-size:12px;"><strong>Figure 5: The impact of profile guided optimizations on clang -O2 in terms of Cache Reference. </strong></center></br></br></br>


The results demonstrate that PGO offers performance gains when the training profiles accurately reflect the real execution scenarios. However, when there is divergence between the profiled and tested paths, performance can worsen due to the overfitting of optimizations. This highlights that the success of PGO heavily depends on the quality and representativeness of the profile data used.
</div>
