### Fuzzing targets generation

- Many programming languages
    - CIFuzz, https://github.com/CodeIntelligenceTesting/cifuzz
- Golang
    - [Ngolo-fuzzing](https://github.com/catenacyber/ngolo-fuzzing) - Automatic fuzz targets generation for Golang packages.
    - https://github.com/thepudds/fzgen - auto-generation Go 1.18 fuzzing wrappers from normal code. Finds buggy call sequences, including data races & deadlocks. Supports rich signature types.
- C/C++
    - [UTopia](https://github.com/Samsung/UTopia) - is a tool for automatically generating fuzz drivers from unit tests.
    - [FUTAG](https://github.com/ispras/Futag) - **FU**zzing **T**arget **A**utomated **G**enerator.
    - https://github.com/UnitTestBot/UTBotCpp- tool that generates unit test by C/C++ source code,
      trying to reach all branches and maximize code coverage.
    - https://github.com/HexHive/FuzzGen
    - [FuzzBuilder](https://github.com/hksecurity/FuzzBuilder)
    - [Auto-Fuzz](https://github.com/ossf/fuzz-introspector/tree/main/tools/auto-fuzz) (JVM, Python, C/C++)
    - [FuzzDriverGPT](https://github.com/occia/fuzzdrivergpt)
    - [APICraft](https://github.com/occia/apicraft)
- Python
    - HypoFuzz https://hypofuzz.com/docs/roadmap.html
    - Hypothesis - https://hypothesis.readthedocs.io/en/latest/ghostwriter.html
    - Hypothesis, https://timothycrosley.github.io/hypothesis-auto/
- Java
    - Jazzer with autofuzz, https://www.code-intelligence.com/blog/autofuzz
    - [Rubick](https://github.com/occia/Rubick)
- Haskell
    - https://github.com/nick8325/quickspec
    - https://hackage.haskell.org/package/quickspec-2.1.5/docs/QuickSpec.html
    - https://smallbone.se/papers/quickspec2.pdf
- Lua
    - Unit test code generator for lua programming language, Conference: 2015 International Conference on Data and Software Engineering (ICoDSE)

### References:

- A Case Study on Automated Fuzz Target Generation for Large Codebases - https://arxiv.org/pdf/1907.12214.pdf
- [Hypothesis: A note for test-generation researchers](https://hypothesis.readthedocs.io/en/latest/reference/integrations.html#a-note-for-test-generation-researchers)