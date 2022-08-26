The challenge binaries, valid test inputs, and sample vulnerabilities create an industry standard benchmark suite for evaluating:

- Bug-finding tools
- Program-analysis tools (e.g. automated test coverage generation, value range analysis)
- Patching strategies
- Exploit mitigations
- Learning software testing techniques

Software projects with injected defects:

- `C/C++` FuzzBench https://google.github.io/fuzzbench/
- `C/C++` [Memory sanitizer benchmark](https://github.com/mediakind-video/memory-sanitizer-benchmark)
- `C/C++`, `Java` [Juliet Test Suite](https://samate.nist.gov/SARD/testsuite.php)
- `Java` [droixbench](https://github.com/stan6/droixbench) is a benchmark that contains 24 reproducible crashes in open source Android apps.
- `Java` [Defects4J](https://github.com/rjust/defects4j) is a benchmark of 341 Java bugs from 5 open-source projects. It contains the corresponding patches, which cover a variety of patch type.
- `Java` [Bears](https://github.com/bears-bugs/bears-benchmark) is a benchmark of continuous integration build failures focusing on test failures.
- `Java` [Bugs.jar](https://github.com/bugs-dot-jar/bugs-dot-jar) — a large-scale, diverse dataset of bugs for Java program repair.
- `Java` [REST service](https://github.com/hamvocke/spring-testing) (https://martinfowler.com/articles/practical-test-pyramid.html)
- `Java` [Juliet Test Suite for Java](https://samate.nist.gov/SARD/testsuite.php)
- `Java` [tarpit-java](https://github.com/ShiftLeftSecurity/tarpit-java) - a web application seeded with vulnerabilities, rootkits, backdoors and data leaks.
- `Java` `Web` [EasyBuggy](https://github.com/k-tamura/easybuggy) is a broken web application in order to understand behavior of bugs and vulnerabilities, for example, memory leak, deadlock, JVM crash, SQL injection and so on.
- `Python` [tarpit-python](https://github.com/ShiftLeftSecurity/tarpit-python) - a web application seeded with vulnerabilities, rootkits, backdoors and data leaks.
- `C` `C++` [IntroClass](http://repairbenchmarks.cs.umass.edu/) — automated program repair benchmark that consists of 998 defects in small student-written programming assignments.
- `C` `C++` [DBGBench](https://dbgbench.github.io/) — 291 (in)correct patches from real software professionals for 27 real bugs in C for the qualitative evaluation of automated repair techniques.
- `C` `C++` [Codeflaws](https://codeflaws.github.io/) — 3902 bugs from Codeforces programming competition for evaluating program repair tools across different defect classes.
- `C` [Space](https://sir.csc.ncsu.edu/portal/bios/schedule.php)
- `C` ["Siemens" programs](https://sir.csc.ncsu.edu/portal/bios/schedule.php) were assembled by Tom Ostrand and colleagues at Siemens Corporate Research for a study of the fault detection capabilities of control-flow and data-flow coverage criteria [Hutchins94], and were made available to us by Tom Ostrand.
- `C` `C++` [ManyBugs](https://repairbenchmarks.cs.umass.edu/) is a benchmark of 185 C bugs in nine open-source programs.
- `C` [tarpit-c](https://github.com/ShiftLeftSecurity/tarpit-c) - a set of C/C++ code snippets seeded with vulnerable conditions.
- `C` [Program Bug Examples](http://courses.cs.vt.edu/~cs1206/Fall00/bugs_CAS.html)
- `Web` [ParkCalc](https://www.infoq.com/news/2010/05/testing_challenge#anch56429) - Agile Testing Challenge
- `Multilingual` [BugSwarm](http://www.bugswarm.org/) — a dataset of thousands of real software bugs and their fixes.
- `Multilingual` [QuixBugs](https://jkoppel.github.io/QuixBugs/) — a parallel corpus of 40 programs in both Python and Java, each with a bug on one line.
- [DARPA Challenge Binaries](https://github.com/trailofbits/cb-multios) are custom-made programs specifically designed to contain vulnerabilities that represent a wide variety of crashing software flaws.
- [DARPA Cyber Grand Challenge Sample Challenges](https://github.com/CyberGrandChallenge/samples) - [What is the Cyber Grand Challenge?](https://blog.legitbs.net/2016/05/what-is-cyber-grand-challenge.html)

-----

- [BugZoo](https://squareslab.github.io/BugZoo/) - is a decentralised platform for distributing, reproducing, and interacting with historical software bugs.
- https://samate.nist.gov/SARD/testsuite.php
- [Software-artifact Infrastructure Repository](https://sir.csc.ncsu.edu/php/previewfiles.php)