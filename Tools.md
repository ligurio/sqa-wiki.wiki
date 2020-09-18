## Grammar Testing

- [yagg](https://metacpan.org/pod/release/DCOPPIT/yagg-1.4001/yagg)
- [gramfuzz](https://github.com/d0c-s4vage/gramfuzz)
- [dharma](https://github.com/mozillasecurity/dharma)
- [gromit](https://github.com/ligurio/gromit)
- [quickfuzz](https://github.com/CIFASIS/QuickFuzz)
- [go-gramgen](https://github.com/dgryski/go-gramgen)
- langfuzz
- [SynTesk](http://www.ispras.ru/en/technologies/syntesk/)
- [Pinery?]( http://www.ispras.ru/proceedings/docs/2008/14/1/isp_2008_14_1_119.pdf)
- [Hypothesis](https://hypothesis.readthedocs.io/en/latest/extras.html#hypothesis-lark)
- [blab](https://gitlab.com/akihe/blab)

Also:

- [Collection of Lark grammars](https://github.com/ligurio/snippets/tree/master/grammars) - suitable for Hypothesis
- [The BNF Converter Build Status](https://github.com/BNFC/bnfc)
- [BNF wrangling and railroad diagrams](https://github.com/katef/kgt)

## Static Analysis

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
- LD_PRELOAD
  - more https://github.com/gaul/awesome-ld-preload
  - https://github.com/yugr/valgrind-preload
  - https://github.com/yugr/sortcheck
  - https://github.com/yugr/libdebugme
  - https://github.com/yugr/sigcheck
  - https://github.com/zardus/preeny

Если сделать обёртку для вызовов `malloc()` и `free()`, то можно собирать статистику о потреблении памяти и выявлять утечки памяти. Можете написать свою обёртку, а можете взять `libtcmalloc`.

Благодаря `LD_PRELOAD` работает множество бибилиотек для fault injection: `libfaketime` - изменение скорости течения времени, `libeatmydata` - выключить вызов `fsync()` для нашей программы, `fakeroot` - запуск программы в Linux с привилегиями суперпользователя для выполнения любых файловых операций, `libshape` - ограничение пропускной способности при работе с сетью и другие.

И что немаловажно - такой подход не требует изменения исходного кода программы, то есть у вас не возникнет ситуации, когда для тестирования собирают одну версию исходного кода, а для релиза другую.

## Mutation Testing

- [Mull](https://github.com/mull-project/mull)
- [Frama-C plugin](https://github.com/gpetiot/Frama-C-Mutation/)
- [mutate_cpp](https://github.com/nlohmann/mutate_cpp)
- [MuCPP](https://neptuno.uca.es/redmine/projects/mucpp-mutation-tool/wiki)
- [Assessment of Class Mutation Operators for C++ with the MuCPP Mutation System](https://pdfs.semanticscholar.org/05d5/2ba68ed4ba8505cc92e4f27ad68c1b944842.pdf)
- [accmut](https://github.com/wangbo15/accmut)
- [Faster mutation analysis via equivalence modulo states](http://sei.pku.edu.cn/%7Exiongyf04/papers/ISSTA17.pdf)
- [MUSIC](https://github.com/swtv-kaist/MUSIC)
- [MUSIC: Mutation Analysis Tool with High Configurability and Extensibility](http://swtv.kaist.ac.kr/publications/music-mutation18.pdf)
- [yuejia/Milu](https://github.com/yuejia/Milu) [abandoned]
- [MILU: A Customizable, Runtime-Optimized Higher Order Mutation Testing Tool for the Full C Language](https://www.researchgate.net/publication/228609925_MILU_A_Customizable_Runtime-Optimized_Higher_Order_Mutation_Testing_Tool_for_the_Full_C_Language)
- [dextool](https://github.com/joakim-brannstrom/dextool)
- [markus-kusano/CCMutator](https://github.com/markus-kusano/CCMutator) [abandoned]
- [CCmutator: A Mutation Generator for Concurrency Constructs in Multithreaded C/C++ Applications](http://www-bcf.usc.edu/~wang626/pubDOC/Kusano13CCmutator.pdf)
- [SRCIROR](https://github.com/TestingResearchIllinois/srciror) - A mutation tool for source and IR
- https://en.wikipedia.org/wiki/Mutation_testing#External_links

## Property-Based Testing

- ```C```: [qcc](https://github.com/skhoroshavin/qcc)
- ```C```: [qc](https://github.com/mcandre/qc/blob/master/lib/example.c)
- ```C```: [theft](https://github.com/silentbicycle/theft)
- ```Python``` hypothesis
- ```F#``` [FsCheck](https://fscheck.github.io/FsCheck/QuickStart.html)
- `Rust` [fuzzcheck-rs](https://github.com/loiclec/fuzzcheck-rs)
- https://hypothesis.works/articles/quickcheck-in-every-language/
- ```Java``` [pholser/junit-quickcheck](https://github.com/pholser/junit-quickcheck)
- [https://en.wikipedia.org/wiki/QuickCheck](https://en.wikipedia.org/wiki/QuickCheck)
- [https://gist.github.com/npryce/4147916](https://gist.github.com/npryce/4147916)

## Fuzzing

* https://github.com/MattPD/cpplinks/blob/master/testing.fuzzing.md
* [pythonfuzz](https://github.com/fuzzitdev/pythonfuzz)
* csmith
* afl
* zzuf
* [radamsa](https://github.com/aoh/radamsa)
* [fsfuzzer](https://github.com/sughodke/fsfuzzer)
* https://git.2f30.org/fsfuzz/files.html
* syzcaller: [Fuzzing the OpenBSD Kernel](https://www.openbsd.org/papers/fuzz-slides.pdf) ([bugs found by syzcaller](https://syzkaller.appspot.com/#openbsd))
* [A Genetic File, Syscall and Network Fuzzer](https://github.com/hbowden/nextgen)
* https://github.com/mwrlabs/KernelFuzzer
* [GLFuzz](http://www.imperialinnovations.co.uk/media/uploads/files/8213-GLFuzz-WP.pdf)
  * http://glslsandbox.com/
  * http://webglreport.com/
* see https://oss-security.openwall.org/wiki/tools
* ftp://ftp.cs.wisc.edu/paradyn/fuzz/fuzz-nt-src.zip
* https://github.com/renatahodovan/fuzzinator
* [Fuzzing Management](https://github.com/MozillaSecurity/FuzzManager)

## Model-based Testing

- ```Python```: [Hypothesis](https://hypothesis.readthedocs.io/en/latest/stateful.html)
- ```Python```: [PyModel](https://github.com/jon-jacky/PyModel)
- ```Python```: [graphwalker](https://pypi.org/project/graphwalker/)
- ```C#```: [NModel](https://archive.codeplex.com/?p=nmodel)
- ```C#``` [Spec_Explorer](https://en.wikipedia.org/wiki/Spec_Explorer)
- ```Java```: [GraphWalker](https://github.com/GraphWalker/)
- ```Java```: [Modbat](http://fmv.jku.at/modbat/)
- ```C/C++```: [fMBT](https://github.com/intel/fMBT/)
- ```C/C++```: CTESK
- [TorXakis](https://github.com/TorXakis/TorXakis) - a tool for Model Based Testing
- [korolvs/rpetri](https://github.com/korolvs/rpetri) - Petri nets with Ruby
- Tools: [open-source-tools-for-model-based-testing](http://robertvbinder.com/open-source-tools-for-model-based-testing/)
- Tools: http://notes.virtuousprogrammer.com/Model%20Based%20Testing%20(MBT).html

## Code-based tests generation

- [http://mit.bme.hu/~micskeiz/pages/code_based_test_generation.html](http://mit.bme.hu/~micskeiz/pages/code_based_test_generation.html)

## Search-Based Testing

- `C/C++` Austin https://github.com/kiranlak/austin-sbst ([Paper](http://www0.cs.ucl.ac.uk/staff/K.Lakhotia/docs/ist12.pdf))
- `C/C++` CAVM https://bitbucket.org/teamcoinse/cavm/src/master/
- `Python` https://pypi.org/project/covgen/
- `Python` https://github.com/agb94/wakanda

## Concolic Testing

- `Python` DeepConcolic https://github.com/TrustAI/DeepConcolic
- `C/C++` CREST https://www.burn.im/crest/
- `C/C++` KLEE https://klee.github.io/
- `Go` https://github.com/DieracDelta/DuckeeGO
- See https://en.wikipedia.org/wiki/Symbolic_execution

## Test Results

- https://github.com/bbc/testmine