
<img width="1024" height="1024" alt="8" src="https://github.com/user-attachments/assets/1165ea8e-1b42-4e4f-b142-3873a087642b" />


BenchGen currently has a beta version that supports the creation of benchmarks for different programming languages such as **C, C++, Go, and Julia**.  
However, due to its flexibility, with a common interface, it is possible to add other programming languages!

This tutorial aims to show how to add new programming languages to BenchGen.

---

## Step 1 - Setup

This step explains how to prepare BenchGen to receive your programming language.

BenchGen has the *src* folder at the first level of the directory tree as shown below:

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

## Step 2 - Build

This step explains how to start integrating your language into BenchGen.

It is strongly recommended that the files you will create be copied from an existing directory such as *ast/c/* and *generator/c/*.  
To do this, simply run:

```bash
cp ast/c/* ast/<YOUR_LANGUAGE> && cp generator/c/* generator/<YOUR_LANGUAGE> 
```

Since the files are named with the prefix *c* for the C programming language, rename all files with the prefix `<YOUR_LANGUAGE>`.

The *ast* directory contains two files: one `.h` and one `.cpp`, as shown below:

```
ast
├── <YOUR_LANGUAGE>Ast.cpp
├── <YOUR_LANGUAGE>Ast.hpp
```

For each file, you should open it and replace object names, variables, class names, function names, and library names with the *C* prefix by `<YOUR_LANGUAGE>`.

Similarly, the *generator* directory contains four files, as shown below:

```
generator
├── <YOUR_LANGUAGE>Generator.cpp
├── <YOUR_LANGUAGE>Generator.hpp
├── <YOUR_LANGUAGE>GeneratorVariable.cpp
├── <YOUR_LANGUAGE>GeneratorVariable.h
```

As in *ast*, you must replace object names, variables, class names, function names, and library names with the *C* prefix by `<YOUR_LANGUAGE>`.
