## TODO

- [Pex]() https://docs.microsoft.com/en-us/archive/msdn-magazine/2009/december/generation-test-automated-unit-tests-for-legacy-code-with-pex
- [Randoop](https://randoop.github.io/randoop/)
- [Randoop.NET](https://github.com/abb-iss/Randoop.NET)
- PathCrawler http://pathcrawler-online.com:8080/
- KLEE http://klee.doc.ic.ac.uk/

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
* See also: https://github.com/MattPD/cpplinks/blob/master/testing.fuzzing.md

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
- See also: [open-source-tools-for-model-based-testing](http://robertvbinder.com/open-source-tools-for-model-based-testing/)
- See also: http://notes.virtuousprogrammer.com/Model%20Based%20Testing%20(MBT).html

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
- See https://github.com/ksluckow/awesome-symbolic-execution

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