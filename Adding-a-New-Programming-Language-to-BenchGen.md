

<img width="1124" height="700" alt="8" src="https://github.com/user-attachments/assets/1165ea8e-1b42-4e4f-b142-3873a087642b" />

# Adding a New Programming Language to BenchGen

BenchGen currently has a beta version that supports the creation of benchmarks for different programming languages such as **C, C++, Go, and Julia**.  
However, due to its flexibility, with a common interface, it is possible to add other programming languages!

This tutorial aims to show how to add new programming languages to BenchGen.

---

## Step 1 - Setup

This step explains how to prepare BenchGen to receive your programming language.

BenchGen in branch `multilang` has the *src* folder at the first level of the directory tree as shown below:

```
BenchGen (root)
├── docs/
├── src/
│   └── gen/
├── .gitignore
├── LICENSE
└── README.md
```

Navigate to the path *src/gen* with the command:

```bash
cd $BENCHGEN/src/gen
```

Then create directories for your programming language with the command:

```bash
mkdir -p ./ast/<YOUR_LANGUAGE> ./generator/<YOUR_LANGUAGE>
```

Still in the *src/gen* directory, open the file *shared/consts.h* and add the following line to the *ProgrammingLanguage* class:

```cpp
inline static const std::string <YOUR_LANGUAGE> = "<YOUR_LANGUAGE>";
```

Now, open the file *CodeGeneratorDriver.cpp* and add your language name to the list of valid languages so that the program understands that your language is being implemented in BenchGen:

```cpp
if(language != ProgrammingLanguage::C && ProgrammingLanguage::<YOUR_LANGUAGE> && ...)
{
    std::cout << "Programming language " + language + " is wrong!" << std::endl;
    std::cout << "Available '" + ProgrammingLanguage::C + "', " + ProgrammingLanguage::CPP + "' and '" + ProgrammingLanguage::RUST << std::endl;
    return 1;
}
```

---

## Step 2 - Connecting Your Module to BenchGen

This final step shows how to connect your module to the BenchGen
interface.\
This interface is composed of the files:

-   `ast/languageAst.cpp`
-   `generatorVariable.cpp`
-   `generator/languageGenerator.cpp`

------------------------------------------------------------------------

#### 1. Include Your Language in `ast/languageAst.cpp`

``` cpp
#include "<YOUR_LANGUAGE>/<YOUR_LANGUAGE>Ast.h"
```

Now, you must call your language's function inside each of the following
functions:

``` cpp
void printIndentationSpaces()
void generateIfCondition()
Insert get_insert()
Remove get_remove()
New get_new()
Contains get_contains()
StatementCode get_statementcode()
Loop get_loop()
Call get_call()
Call get_call(int id, std::shared_ptr<Node> code)
Seq get_seq(std::shared_ptr<Node> code)
If get_if(std::shared_ptr<Node> c1, std::shared_ptr<Node> c2)
Id get_id(std::string id)
```

#### Example

``` cpp
Call get_call(int id, std::shared_ptr<Node> code)
{
    if(ProgrammingLanguage::LANGUAGE == ProgrammingLanguage::C)
    {
        return CCall(id, code);
    }else if(ProgrammingLanguage::LANGUAGE == ProgrammingLanguage::CPP)
    {
        return CppCall(id, code);
    }else if(ProgrammingLanguage::LANGUAGE == ProgrammingLanguage::RUST)
    {
        return RustCall(id, code);
    }else if(ProgrammingLanguage::LANGUAGE == ProgrammingLanguage::JULIA)
    {
        return JuliaCall(id, code);
    }else if(ProgrammingLanguage::LANGUAGE == ProgrammingLanguage::<YOUR_LANGUAGE>)
    {
        return <YOUR_LANGUAGE>Call(id, code);
    }
}
```

------------------------------------------------------------------------

#### 2. Call `gen()` and `print()` of Your Language

### Example

``` cpp
void Loop::gen(ProgrammingLanguageGenerator& generator) {
    if (ProgrammingLanguage::LANGUAGE == ProgrammingLanguage::C)
    {
        CLoop(this->code).gen(generator);
    }else if(ProgrammingLanguage::LANGUAGE == ProgrammingLanguage::CPP)
    {
        CppLoop(this->code).gen(generator);   
    }else if(ProgrammingLanguage::LANGUAGE == ProgrammingLanguage::RUST)
    {
        return RustLoop(this->code).gen(generator);
    }else if(ProgrammingLanguage::LANGUAGE == ProgrammingLanguage::JULIA)
    {
        return JuliaLoop(this->code).gen(generator);
    }else if(ProgrammingLanguage::LANGUAGE == ProgrammingLanguage::<YOUR_LANGUAGE>)
    {
        return <YOUR_LANGUAGE>Loop(this->code).gen(generator);
    }
};
```

------------------------------------------------------------------------

#### 3. Edit `generatorVariable.cpp`

Include the module of your programming language:

``` cpp
#include "<YOUR_LANGUAGE>/<YOUR_LANGUAGE>GeneratorVariable.h"
```

Then call the functions of the programming language module inside:

``` cpp
std::vector<std::string> new_(bool inFunction = false) override;
std::vector<std::string> insert() override;
std::vector<std::string> remove() override;
std::vector<std::string> contains(bool shouldReturn = false) override;
std::vector<std::string> free() override;
std::vector<std::string> genIncludes() override;
std::vector<std::string> genGlobalVars() override;
std::vector<std::string> genParams(std::string paramName,
std::vector<GeneratorVariable*> varsParams) override;
```

#### Example

``` cpp
std::vector<std::string>  GeneratorArray::insert()
{
    if(ProgrammingLanguage::LANGUAGE == ProgrammingLanguage::C)
    {
        return CGeneratorArray().insert();
    }else if(ProgrammingLanguage::LANGUAGE == ProgrammingLanguage::CPP)
    {
        return CppGeneratorArray().insert();
    }else if(ProgrammingLanguage::LANGUAGE == ProgrammingLanguage::RUST)
    {
        return RustGeneratorArray().insert();
    }else if(ProgrammingLanguage::LANGUAGE == ProgrammingLanguage::JULIA)
    {
        return JuliaGeneratorArray().insert();
    }else if(ProgrammingLanguage::LANGUAGE == ProgrammingLanguage::<YOUR_LANGUAGE>)
    {
        return <YOUR_LANGUAGE>GeneratorArray().insert();
    }
}
```

------------------------------------------------------------------------

#### 4. Edit `generator/languageGenerator.cpp`

Include the module of your programming language:

``` cpp
#include "<YOUR_LANGUAGE>/<YOUR_LANGUAGE>Generator.h"
```

Then edit the following functions:

``` cpp
addLine(std::vector<std::string> lines, int d)
addLine(std::string line, int d)
startScope
startFunc(int funcId, int nParameters)
functionExists(int funcId)
callFunc(int funcId, int nParameters)
addVar(std::string type)
freeVars(bool hasReturn, int returnVarPos)
returnFunc(int returnVarPos)
endScope()
endIfScope()
endFunc()
generateFiles(std::string benchmarkName)
getGenerator(std::string language, std::string varType)
```

### Example

``` cpp
void ProgrammingLanguageGenerator::generateFiles(std::string benchmarkName){
    if (ProgrammingLanguage::LANGUAGE == ProgrammingLanguage::C)
    {
        CGenerator(this->varType).generateFiles(benchmarkName);
    }else if(ProgrammingLanguage::LANGUAGE == ProgrammingLanguage::CPP)
    {
        CppGenerator(this->varType).generateFiles(benchmarkName);
    }else if(ProgrammingLanguage::LANGUAGE == ProgrammingLanguage::RUST)
    {
        RustGenerator(this->varType).generateFiles(benchmarkName);
    }else if(ProgrammingLanguage::LANGUAGE == ProgrammingLanguage::JULIA)
    {
        JuliaGenerator(this->varType).generateFiles(benchmarkName);
    }else if(ProgrammingLanguage::LANGUAGE == ProgrammingLanguage::<YOUR_LANGUAGE>)
    {
        <YOUR_LANGUAGE>Generator(this->varType).generateFiles(benchmarkName);
    }
};
```

## Experiments

In this experiment we demonstrate the usability of the multi-language implementation in BenchGen. In this case, we compare 4 languages — C, C++, Julia, V and Go — in terms of program execution time.

# 2 Methodology

This section describes the entire process of conducting this experiment, as well as the tools used, addressing two methodological questions:

*RQ1: Where do the programs come from?*  
*RQ2: How are we measuring performance?*

## 2.1 RQ1: Where do the programs come from?

<p style='text-align: justify;'>
Each experiment is linked with the benchmark used to produce it. These programs were generated automatically, via a new methodology to create benchmarks. Said methodology is based on L-Systems. Programs are described via an 
<a href="https://en.wikipedia.org/wiki/L-system">L-grammar</a>, whose expansions are mapped to C constructs. Next to each chart we shall provide the grammar that produced the program used in that experiment, plus a link to the actual program. For those interested, the benchmark generator is available (<a href="https://github.com/lac-dcc/BenchGen/">here</a>).
</p>


## 2.2 RQ2: Data Collection Process

### 2.2.1 Hardware

To host the experiment, a machine with the following resources was used:

| Resource Type | Details          |
| ------------- | ---------------- |
| Processor     | AMD Ryzen Threadripper 7970X 32-Cores |
| Memory        | 128GB             |
| Disk          | 915GB            |

### 2.2.2 Software

For the software environment, the following resources were used:

| Operating System | Version |
| ---------------- | ------- |
| Ubuntu           | [24.04 LTS](https://releases.ubuntu.com/noble/) |

| Programming Language | Compilers | Version |
|---------| --------- | ------- |
|C        | gcc       | [13.3.0](https://gcc.gnu.org/gcc-13/) |
|CPP      | g++       | [13.3.0](https://gcc.gnu.org/gcc-13/) |
|GO       | go        | [1.25.0](https://tip.golang.org/doc/go1.25/)      |
|JULIA    | julia     | [1.11.6](https://docs.julialang.org/en/v1/NEWS/)  |
|V        | v         | [0.4.12](https://github.com/vlang/v/releases/tag/0.4.12) |
|V        | v         | [0.4.12](https://github.com/vlang/v/releases/tag/0.4.12) |
|ODIN        | odin         | [dev-2025-11-nightly](https://odin-lang.org/docs/nightly/) |
|ZIG        | zig         | [0.16.0-dev.1458+755a3d957](https://github.com/ziglang/zig) |
|  D      |     ldc2      | [1.42.0](https://github.com/ldc-developers/ldc/releases/) |    
|  NIM     |     nim      | [2.2.10](https://nim-lang.org/blog/2026/04/24/nim-2210.html) |   

| Language |Program |Iterations |
|---------| ------- |------- |
|C        | [program](https://github.com/lac-dcc/benchMetrics/tree/main/data/multilang_comparison/program_c) |8 |
|CPP Vector     | [program](https://github.com/lac-dcc/benchMetrics/tree/main/data/multilang_comparison/program_cpp_vector) |8 |
|CPP Array     | [program](https://github.com/lac-dcc/benchMetrics/tree/main/data/multilang_comparison/program_cpp_array) |8 |
|GO       | [program](https://github.com/lac-dcc/benchMetrics/tree/main/data/multilang_comparison/program_go)      |8 |
|JULIA    | [program](https://github.com/lac-dcc/benchMetrics/tree/main/data/multilang_comparison/program_julia)  |8 |
|V    | [program](https://github.com/lac-dcc/benchMetrics/tree/main/data/multilang_comparison/program_v)  |8 |
|ODIN    | [program](https://github.com/lac-dcc/benchMetrics/tree/main/data/multilang_comparison/program_odin)  |8 |
|ZIG   | [program](https://github.com/lac-dcc/benchMetrics/tree/main/data/multilang_comparison/program_zig)  |8 |
| D    | [program](https://github.com/lac-dcc/benchMetrics/tree/main/data/multilang_comparison/program_d) | 8 |

### 2.2.3 Reproducing the Experiments

To collect execution time information and other metrics, the Linux command **perf** was used.

# 3 Discussion

<p style='text-align: justify;'>
In this section, we will discuss the results obtained from programs generated by BenchGen.
</p>

<p style='text-align: justify;'>
All programs in each programming language were generated using the following grammar <a href="https://github.com/lac-dcc/BenchGen/tree/main/src/gen/examples/ex8">(ex8)</a>. Also, during the experiment we varied the number of iterations of the program generated by BenchGen, which increasingly affects the program size and execution time. 
</p>

This experiment gives us the material to answer a research question:

*RQ1: How does the execution time of equivalent algorithms vary across programming languages considering compiler optimizations?*

## Answer RQ1
<p style='text-align: justify;'>
Considering the 4 compared languages, C and C++ have an optimization level <span>-O3</span> that implements optimizations such as function inlining, loop unrolling, and automatic vectorization with the goal of reducing execution time. 
</p>

<p style='text-align: justify;'>
Julia is a JIT (just-in-time) compiled language that uses LLVM as a backend, allowing it to generate optimized native code at runtime. The compiler infers variable and function types, creating specialized versions for each concrete type, which reduces dynamic dispatch overhead and improves performance. Loops and numerical operations can be automatically vectorized and inlined, and the compiler also performs constant propagation and dead code elimination.
</p>

<p style='text-align: justify;'>
Go has a compiler that performs optimizations at compile time and link time, focusing on generating efficient and fast code without sacrificing language simplicity. It applies inlining of short functions, dead code elimination, constant propagation, and simple loop optimizations. Go also automatically manages memory with an efficient garbage collector, which reduces allocation and deallocation overhead, allowing concurrent and parallel programs to maintain good performance even under intensive workloads.
</p>

<p style='text-align: justify;'>
Compiling C and C++ programs with the <span>-O3</span> flag allows the compiler to apply aggressive optimizations, such as function inlining, loop unrolling, and automatic vectorization, reducing redundant instructions and increasing code efficiency. This is important for a fair comparison with languages such as Julia, which generates optimized native code via JIT, and Go, which also performs inlining and loop optimizations at compile time. Without <span>-O3</span>, C/C++ performance would be underestimated, making the comparison results less accurate.
</p>

**Figure 1** shows the results obtained:


<p align="center">
<img src="https://raw.githubusercontent.com/lac-dcc/benchMetrics/refs/heads/main/data/multilang_comparison/multilang.png">
</p>
<center style="font-size:12px;"><strong>Figure 1: Comparison between C, C++, Julia, V, and Go.
</strong></center></br></br></br>

<p style='text-align: justify;'>
The <strong>Figure 1</strong> x-axis represents the number of iterations used to generate the program. The higher the iteration, the larger the program size (in lines of code). The y-axis represents the program execution time. Programming languages are represented by lines. "cpp Vector" is the C++ program implemented using the vector data structure (<span>std::vector&lt;int&gt; data;</span>) and "cpp Array" is the C++ program implemented using the array data structure (<span>int *data;</span>).
</p>
    
<p style='text-align: justify;'>
Overall, it can be observed that time grows exponentially with program depth, where C and C++ with Array implementations show the best results at all depths, with practically identical performance. This shows that using arrays close to the C model is highly efficient, with little or no additional overhead. Meanwhile, C++ with Vector is significantly slower, reflecting the extra cost associated with dynamic management of <span>std::vector</span>. Even so, it remains competitive compared to other languages such as Go. Julia shows intermediate performance: in the initial depths, but it manages to outperform C++ Vector as the program grows, showing the strong optimization power of its compiler, capable of surpassing g++ <span>-O3</span> optimization in vector-based programs. Finally, Go has the worst performance throughout the experiment, being outperformed by all other languages, especially at higher depths. This can be explained by the greater overhead of its runtime, including memory management and garbage collection.
</p>

<p style='text-align: justify;'>
The results show that V (Native) performs worse overall, and the gap becomes more evident as program depth increases. This suggests that the native backend of the V compiler still lacks important optimizations. The absence of typical compiler optimizations such as function inlining, removal of redundant calls, and efficient heap and stack management likely contributes to the observed result. In contrast, V (C Backend) achieves much better performance, with execution times close to those of C and C++ (Array) in the iteration number 6. Its execution time grows in a predictable way and remains competitive even at higher program depths, showing performance similar to Julia and C++ using <span>std::vector</span> and much better than Go — about 59.6% faster!
</p>

<p align="center">
<img src="https://raw.githubusercontent.com/lac-dcc/benchMetrics/refs/heads/main/data/multilang_comparison/execution_time.png">
</p>
<center style="font-size:12px;"><strong>Figure 2: Comparison between C, C++, Julia, V, Go, Zig and Odin.
</strong></center></br></br></br>

<p style='text-align: justify;'><br/><br/>
The <strong>Figure 2</strong> the focus of the analysis falls on the Zig and Odin languages. Zig exhibits a low median execution time and a very reduced dispersion. Its boxplot is positioned very closely to C++ implementations (such as V (C Backend)), indicating that the Zig compiler is effective at generating optimized machine code, approaching the performance of traditional systems languages. The narrow interquartile range suggests high predictability in its performance. Odin, although still demonstrating a very competitive performance, has its median positioned at a level higher than Zig and Julia, but below Go and C++ (std::Vector). The dispersion observed for Odin is greater than that of Zig, implying superior variability in execution times across test repetitions. The direct comparison between Zig and Odin reveals that, in this execution time benchmark, Zig stands out as the most efficient of the two. Odin, in turn, proves to be a language with robust performance, but with a consistently higher median execution time. Programming Language D performs better than v (Native) and is slightly faster than Go. However, it trails behind the C, C++ (Array), and Zig. We can observe the D box is essentially a flat line that indicates an almost consistent execution time across multiple runs. which appears very stable in this specific test environment unlike Odin or C++ (std::Vector) which show a wider range of variance. Nim's performance better than Julia stems from its static compilation to C/C++, which bypasses JIT overhead and allows for optimizations similar to those found in Zig. By utilizing deterministic reference counting with move semantics (ARC/ORC) instead of a traditional tracing garbage collector, Nim achieves predictable, low-latency memory management. Furthermore, compile-time metaprogramming shifts complex computations to the build phase, delivering a highly efficient binary that balances high-level syntax with "near-metal" execution speed.
</p>


## Conclusion
<p style='text-align: justify;'>
In conclusion, the results show that C and C++ with Array offer the best performance, confirming the efficiency of implementations with direct memory control and low overhead. C++ Vector, while more convenient, shows performance loss compared to static arrays. Julia proves to be very competitive, presenting better execution time than C++ Vector in programs generated with iterations greater than 8. Go, on the other hand, shows the worst performance among the evaluated languages. Thus, for applications that demand maximum efficiency, C and C++ Array are the most suitable choices, while Julia can be considered a good trade-off between productivity and performance.
</p>
