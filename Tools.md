## Static Analysis

* [GenMC](https://github.com/MPI-SWS/genmc) - is a stateless model checker for C programs that works on the level of LLVM Intermediate Representation.
* [CBMC](http://www.cprover.org/cbmc/) - bounded model-checker for C programs, user-defined assertions, standard assertions, several coverage metric analyses
* [clang-tidy](http://clang.llvm.org/extra/clang-tidy/) - clang static analyser
* [CMetrics](https://github.com/MetricsGrimoire/CMetrics) - Measures size and complexity for C files
* [CodeSonar from GrammaTech](https://www.grammatech.com/products/codesonar) :copyright: - Advanced, whole program, deep path, static analysis of C and C++ with easy-to-understand explanations and code and path visualization.
* [Corrode](https://github.com/jameysharp/corrode) - Semi-automatic translation from C to Rust. Could reveal bugs in the original implementation by showing Rust compiler warnings and errors.
* [cppcheck](https://github.com/danmar/cppcheck) - static analysis of C/C++ code
* [CppDepend](https://www.cppdepend.com) :copyright: - Measure, query and visualize your code and avoid unexpected issues, technical debt and complexity.
* [cpplint](https://github.com/google/styleguide/tree/gh-pages/cpplint) - automated C++ checker that follows Google's style guide
* [cqmetrics](https://github.com/dspinellis/cqmetrics) - quality metrics for C code
* [CScout](https://www.spinellis.gr/cscout/) - complexity and quality metrics for for C and C preprocessor code
* [flawfinder](http://www.dwheeler.com/flawfinder/) - finds possible security weaknesses
* [flint++](http://l2program.co.uk/category/flint) - cross-platform, zero-dependency port of flint, a lint program for C++ developed and used at Facebook.
* [Frama-C](http://frama-c.com/) - a sound and extensible static analyzer for C code
* [IKOS](https://github.com/nasa-sw-vnv/ikos) - a sound static analyzer for C/C++ code based on LLVM
* [oclint](http://oclint.org/) - static analysis of C/C++ code
* [Polyspace Bug Finder](https://www.mathworks.com/products/polyspace-bug-finder.html) :copyright: - identifies run-time errors, concurrency issues, security vulnerabilities, and other defects in C and C++ embedded software.
* [Polyspace Code Prover](https://www.mathworks.com/products/polyspace-code-prover.html) :copyright: - provide code verification that proves the absence of overflow, divide-by-zero, out-of-bounds array access, and certain other run-time errors in C and C++ source code.
* [scan-build](https://clang-analyzer.llvm.org/scan-build.html) - Analyzes C/C++ code using LLVM at compile-time
* [splint](https://github.com/ravenexp/splint) - Annotation-assisted static program checker
* [vera++](https://bitbucket.org/verateam/vera/wiki/Introduction) - Vera++ is a programmable tool for verification, analysis and transformation of C++ source code.

## Dynamic Analysis

- https://software.intel.com/en-us/articles/pin-a-dynamic-binary-instrumentation-tool
- http://dynamorio.org/
- https://dyninst.org/
- https://www.frida.re/
- DynInst https://dyninst.github.io/scalable_tools_workshop/petascale2018/assets/slides/dyninst_updates.pdf
- [Online Decision Table for testing](http://decision-table.com/)
- LD_PRELOAD
  - more https://github.com/gaul/awesome-ld-preload
  - https://github.com/yugr/valgrind-preload
  - https://github.com/yugr/sortcheck
  - https://github.com/yugr/libdebugme
  - https://github.com/yugr/sigcheck
  - https://github.com/zardus/preeny
  - Memory: [failmalloc](https://www.nongnu.org/failmalloc/), [mi-malloc](https://microsoft.github.io/mimalloc/overrides.html)

Если сделать обёртку для вызовов `malloc()` и `free()`, то можно собирать статистику о потреблении памяти и выявлять утечки памяти. Можете написать свою обёртку, а можете взять `libtcmalloc`.

Благодаря `LD_PRELOAD` работает множество бибилиотек для fault injection:
- https://github.com/yasuoka/mleakdetect
- `libfaketime` - изменение скорости течения времени
- `libeatmydata` - выключить вызов `fsync()` для нашей программы
- `fakeroot` - запуск программы в Linux с привилегиями суперпользователя для выполнения любых файловых операций
- `libshape` и `trickle` - ограничение пропускной способности при работе с сетью
- `unreliablefs` - сбои в работе файловой системы

И что немаловажно - такой подход не требует изменения исходного кода программы, то есть у вас не возникнет ситуации, когда для тестирования собирают одну версию исходного кода, а для релиза другую.

## Mutation Testing

- [Mutation Testing: From Theory to Practice](https://repository.uantwerpen.be/docman/irua/479e80/161581.pdf) - Ali Parsai

| Tool        | Operators     | Engine  | Description     | Mutant generation level 
| --------------- |:---------------------:| ------------:| ----------:| ----------:|
| Mull      | [Supported mutations](https://mull.readthedocs.io/en/latest/SupportedMutations.html) | LLVM   |
| Frama-C mutation plugin        | Replacement of a binary operator, Condition reversal, Loop invariant deletion, Postcondition deletion, Conjunction pruning, Replacement of numerical values   | Frama-C   | 
| Mutate++ | 
| accmut     | [Supported mutations](https://github.com/wangbo15/accmut#mutant-opreators) | LLVM-IR | http://sei.pku.edu.cn/~xiongyf04/papers/ISSTA17.pdf
| MUSIC    |    | LLVM
| dextool   |   | LLVM | 
| CCMutator | [Supported operators](https://github.com/markus-kusano/CCMutator#operators)  | LLVM | 
| MuCPP | 

- [Mull](https://github.com/mull-project/mull), publication - [Mull it over: mutation testing based on LLVM](https://lowlevelbits.org/pdfs/Mull_Mutation_2018.pdf).
- [Frama-C plugin](https://github.com/gpetiot/Frama-C-Mutation/)
- [mutate_cpp](https://github.com/nlohmann/mutate_cpp)
- [MuCPP](https://neptuno.uca.es/redmine/projects/mucpp-mutation-tool/wiki), publication - [Assessment of Class Mutation Operators for C++ with the MuCPP Mutation System](https://pdfs.semanticscholar.org/05d5/2ba68ed4ba8505cc92e4f27ad68c1b944842.pdf)
- [accmut](https://github.com/wangbo15/accmut), publication - [Faster mutation analysis via equivalence modulo states](http://sei.pku.edu.cn/%7Exiongyf04/papers/ISSTA17.pdf)
- [MUSIC](https://github.com/swtv-kaist/MUSIC), publication - [MUSIC: Mutation Analysis Tool with High Configurability and Extensibility](http://swtv.kaist.ac.kr/publications/music-mutation18.pdf)
- [yuejia/Milu](https://github.com/yuejia/Milu) [abandoned]
- [MILU: A Customizable, Runtime-Optimized Higher Order Mutation Testing Tool for the Full C Language](https://www.researchgate.net/publication/228609925_MILU_A_Customizable_Runtime-Optimized_Higher_Order_Mutation_Testing_Tool_for_the_Full_C_Language)
- [dextool](https://github.com/joakim-brannstrom/dextool)
- [markus-kusano/CCMutator](https://github.com/markus-kusano/CCMutator) [abandoned]
- [CCmutator: A Mutation Generator for Concurrency Constructs in Multithreaded C/C++ Applications](http://www-bcf.usc.edu/~wang626/pubDOC/Kusano13CCmutator.pdf)
- [SRCIROR](https://github.com/TestingResearchIllinois/srciror) - A mutation tool for source and IR
- https://en.wikipedia.org/wiki/Mutation_testing#External_links

## Test Results

- https://github.com/bbc/testmine