## Projects utilizing or inspired by libFuzzer

### libFuzzer-based engines and frameworks

- Fazi https://github.com/landaire/fazi
- Nezha https://github.com/nezha-dt/nezha
- DeepState https://github.com/trailofbits/deepstate
- Library for structured fuzzing with ProtoBuf https://github.com/google/libprotobuf-mutator

### libFuzzer-based integrations with programming languages

- Swift https://github.com/apple/swift/blob/main/docs/libFuzzerIntegration.md
- Java https://github.com/CodeIntelligenceTesting/jazzer
- Python
    - https://github.com/google/atheris
    - https://pypi.org/project/pyfuzzer/
    - (LPM) https://pypi.org/project/atheris-libprotobuf-mutator/
- Javascript
    - https://github.com/guidovranken/libfuzzer-js
    - https://github.com/CodeIntelligenceTesting/jazzer.js
- Rust https://github.com/rust-fuzz/cargo-fuzz
- Go https://github.com/dvyukov/go-fuzz
- Lua https://github.com/ligurio/luzer/
- WASM https://github.com/jonathanmetzman/wasm-fuzzing-demo/
- C# https://github.com/ispras/FuzzedDataProviderCS

### Fuzzing targets generation

- Golang
    - [Ngolo-fuzzing](https://github.com/catenacyber/ngolo-fuzzing) - Automatic fuzz targets generation for Golang packages
- C/C++
    - [UTopia](https://github.com/Samsung/UTopia) - is a tool for automatically generating fuzz drivers from unit tests.
    - [FUTAG](https://github.com/ispras/Futag) - FUzzing Target Automated Generator.
    - https://github.com/HexHive/FuzzGen
    - [FuzzBuilder](https://github.com/hksecurity/FuzzBuilder)
- Python
    - HypoFuzz https://hypofuzz.com/docs/roadmap.html
    - Hypothesis - https://hypothesis.readthedocs.io/en/latest/ghostwriter.html
    - Hypothesys, https://timothycrosley.github.io/hypothesis-auto/
- Java
    - Jazzer with autofuzz, https://www.code-intelligence.com/blog/autofuzz
- Haskell
    - https://github.com/nick8325/quickspec
    - https://hackage.haskell.org/package/quickspec-2.1.5/docs/QuickSpec.html
    - https://smallbone.se/papers/quickspec2.pdf
- Lua
    - Unit test code generator for lua programming language, Conference: 2015 International Conference on Data and Software Engineering (ICoDSE)

References:

- A Case Study on Automated Fuzz Target Generation for Large Codebases - https://arxiv.org/pdf/1907.12214.pdf