### Theorem Prover

- [Designing a Theorem Prover](https://www.cl.cam.ac.uk/techreports/UCAM-CL-TR-192.pdf), Lawrence C Paulson, [slides](https://www.inf.ed.ac.uk/teaching/courses/ar/LCFSlides2016.pdf)
  - Implementation in OCaml, https://github.com/jubnzv/folderol

### SMT

- SAT-MICRO, a Sat solver in 60 lines of code, https://gist.github.com/Drup/4dc772ff82940608834fc65e3b80f583
- SAT-MICRO: petit mais costaud! - Sylvain Conchon, Johannes Kanig, Stéphane Lescuyer, https://inria.hal.science/inria-00202831/document
  - Haskell version, https://hackage.haskell.org/package/sat-micro-hs
  - OCaml version, https://gist.github.com/Drup/4dc772ff82940608834fc65e3b80f583
- Semantics and applications to verification - Sylvain Conchon, Antoine Miné and Xavier Rival, https://www.di.ens.fr/~rival/semverif-2016/
  - toy-smt in OCaml, https://github.com/Ekdohibs/toy-smt
- A poor man’s MaxSMT, https://yurichev.com/blog/maxsmt/
- SMT Solvers: Theory and Implementation, https://leodemoura.github.io/files/oregon08.pdf
- Internals of SMT Solvers, https://leodemoura.github.io/files/SATSMT2013.pdf
- [kissat](https://github.com/arminbiere/kissat) is an SMT solver written by Armin Biere on a plain C. Simple enough for understanding.
- [SATurne](https://github.com/acorrenson/SATurne) - is a simple, purely functional SAT solver written and verified in [Coq](https://coq.inria.fr/). It's a tiny solver, absolutely not designed for performances nor scalability. It is, however, intended to be well-documented, easy to understand and extremely trustworthy.
- [Modulus](https://github.com/acorrenson/modulus) - building an SMT solver from the ground up.
- https://github.com/zutshi/ToySMT - is a small SMT solver made by Denis Yurichev. It supports only booleans and bitvecs. No integers, let alone reals and arrays and tuples and whatever.
- [SATurne](https://github.com/acorrenson/SATurne) - a tiny verified SMT solver.
- [SAT Solvers: An Introduction and Go Implementation](https://akshay-kumar.hashnode.dev/sat-solvers-an-introduction-and-go-implementation)

### SAT

- [A Very Small SAT Solver](https://web.archive.org/web/20201109101535/http://www.cse.chalmers.se/~algehed/blogpostsHTML/SAT.html)
- https://github.com/marijnheule/microsat
- [lsat](https://github.com/amzuko/lsat) - Lua implementation of a classic dpll SAT solver 
- [satch](https://github.com/arminbiere/satch)

### Static Analyzer

- Semantics and application to program verification. The goal of the project is to implement a small static analyzer by abstract interpretation for a simple language. [Slides](https://www-apr.lip6.fr/~mine/enseignement/l3/2015-2016/project_ok.pdf), [Project page](https://www-apr.lip6.fr/~mine/enseignement/l3/2015-2016/project.html)
- [UNO](https://github.com/nimble-code/Uno)
- [500 Lines or Less Static Analysis](https://aosabook.org/en/500L/static-analysis.html)

### Model Checker

- Build your own model checker in one month - Jin Song Dong, Jun Sun, https://ieeexplore.ieee.org/document/6606751
- X.21 Analysis Revisited: the Micro-Tracer, AT&T Bell Laboratories, Technical Memorandum 11271-8710230-12, October 23, 1987. [(PDF)](https://spinroot.com/gerard/pdf/micro87.pdf). Source code - https://spinroot.com/gerard/micro.html

### Fuzzing Engine

- Build simple fuzzer: [part 1](https://carstein.github.io/2020/04/18/writing-simple-fuzzer-1.html), [part 2](https://carstein.github.io/2020/04/25/writing-simple-fuzzer-2.html), [part 3](https://carstein.github.io/2020/05/02/writing-simple-fuzzer-3.html), [part 4](https://carstein.github.io/2020/05/21/writing-simple-fuzzer-4.html), [part 5](https://carstein.github.io/2021/03/13/build-your-own-fuzzer-5.html), [part 6](https://carstein.github.io/2023/10/01/build-simple-fuzzer-part-6.html).
- Minimal symbolic model checker & fuzzer - https://github.com/xiw/mini-mc
- A very minimal implementation of the core idea of Hypothesis, https://github.com/DRMacIver/minithesis
- [Writing the Fuzzer](https://epi052.gitlab.io/notes-to-self/blog/2021-11-26-fuzzing-101-with-libafl-part-4/#writing-the-fuzzer)
- The Fuzzing Book, https://www.fuzzingbook.org/

### Sanitizer

- KASAN-Baremetal, https://github.com/androidoffsec/baremetal_kasan/
- Mini-ASAN, https://github.com/andreafioraldi/asan-giovese
- MiniValgrind,
  - https://github.com/artemmukhin/MiniValgrind, [MINIVALGRIND: ПРОСТОЙ ДЕТЕКТОР УТЕЧЕК ПАМЯТИ](http://ipo.spb.ru/journal/content/1905/MiniValgrind:%20%D0%BF%D1%80%D0%BE%D1%81%D1%82%D0%BE%D0%B9%20%D0%B4%D0%B5%D1%82%D0%B5%D0%BA%D1%82%D0%BE%D1%80%20%D1%83%D1%82%D0%B5%D1%87%D0%B5%D0%BA%20%D0%BF%D0%B0%D0%BC%D1%8F%D1%82%D0%B8.pdf)
  - https://github.com/rauhul/cs241/tree/94960ae9b15b8e4288dd893742384e9a8654ca08/mini_valgrind
  - http://ipo.spb.ru/journal/content/1905/MiniValgrind:%20%D0%BF%D1%80%D0%BE%D1%81%D1%82%D0%BE%D0%B9%20%D0%B4%D0%B5%D1%82%D0%B5%D0%BA%D1%82%D0%BE%D1%80%20%D1%83%D1%82%D0%B5%D1%87%D0%B5%D0%BA%20%D0%BF%D0%B0%D0%BC%D1%8F%D1%82%D0%B8.pdf