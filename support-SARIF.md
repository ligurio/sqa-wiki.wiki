The Static Analysis Results Interchange Format (SARIF) is an industry standard format for the output of static analysis tools [^1].

This page contains tools that support SARIF format and thus can be easily integrated in CI.

### Web

- Github, SARIF support status: [supported](https://docs.github.com/en/code-security/code-scanning/integrating-with-code-scanning/sarif-support-for-code-scanning)
- GitLab, SARIF support status: [in progress](https://gitlab.com/gitlab-org/gitlab/-/issues/118496)

### Static Analyzers

- Clang-Tidy
  - [Adding SARIF result format support for clang-tidy](https://github.com/llvm/llvm-project/issues/55647)
  - [ZedThree/clang-tidy-review](https://github.com/ZedThree/clang-tidy-review) - Github Action that creates a pull-request review based on the warnings from clang-tidy.
  - [clang-tidy-sarif](https://crates.io/crates/clang-tidy-sarif) - Rust crate provides a command line tool to convert clang-tidy diagnostic output into SARIF.
- [cfn-lint](https://github.com/aws-cloudformation/cfn-lint), SARIF support status: [supported](https://github.com/aws-cloudformation/cfn-lint/pull/2126)
- eslint, SARIF support status: [implemented](https://www.npmjs.com/package/@microsoft/eslint-formatter-sarif)
- JetBrains Qodana, SARIF support status: [supported](https://www.jetbrains.com/help/qodana/qodana-sarif-output.html)

### Spellchecking

- Codespell, SARIF support status: [not implemented](https://github.com/codespell-project/codespell/issues/1455)

### Misc

- [CASR](https://github.com/ispras/casr) collects crash reports, triage, and estimate severity. SARIF support status: supported.
- [Mull](https://github.com/mull-project/mull) is a practical mutation testing and fault injection for C and C++. SARIF support status: [supported](https://mull.readthedocs.io/en/latest/HowMullWorks.html#reporting)
- [ReviewDog](https://github.com/reviewdog/reviewdog#input-format) converts popular output formats to SARIF.
- [SARIF Tools](https://github.com/microsoft/sarif-tools) - is set of command line tools and Python library for working with SARIF files.

[^1]: https://sarifweb.azurewebsites.net/