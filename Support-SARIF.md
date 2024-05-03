The Static Analysis Results Interchange Format (SARIF) is an industry standard format for the output of static analysis tools [^1].

This page contains tools that support SARIF format and thus can be easily integrated in CI.

### Supported

- [GCC](https://gcc.gnu.org/onlinedocs/gcc/Static-Analyzer-Options.html) — The GCC compiler has static analysis capabilities since version 10. This option is only available if GCC was configured with analyzer support enabled. It can also output its diagnostics to a JSON file in the SARIF format (from v13).
- Clang with diagnostic messages, https://lists.llvm.org/pipermail/cfe-dev/2021-March/067907.html
- Clang-Tidy
  - [Adding SARIF result format support for clang-tidy](https://github.com/llvm/llvm-project/issues/55647)
  - [ZedThree/clang-tidy-review](https://github.com/ZedThree/clang-tidy-review) - Github Action that creates a pull-request review based on the warnings from clang-tidy.
  - [clang-tidy-sarif](https://crates.io/crates/clang-tidy-sarif) - Rust crate provides a command line tool to convert clang-tidy diagnostic output into SARIF.
- Github, [Documentation](https://docs.github.com/en/code-security/code-scanning/integrating-with-code-scanning/sarif-support-for-code-scanning)
- [cfn-lint](https://github.com/aws-cloudformation/cfn-lint), [pull-request](https://github.com/aws-cloudformation/cfn-lint/pull/2126)
- eslint, via [eslint-formatter-sarif](https://www.npmjs.com/package/@microsoft/eslint-formatter-sarif)
- JetBrains Qodana, [Documentation](https://www.jetbrains.com/help/qodana/qodana-sarif-output.html)
- Svace, [Documentation](https://svacer.ispras.ru/mediawiki/index.php?title=Help:Sarif)
- PVS Studio, [Documentation](https://pvs-studio.com/en/docs/manual/0038/)
- semgrep, [Documentation](https://semgrep.dev/docs/cli-reference/)
- OSS Fuzz, [Documentation](https://google.github.io/oss-fuzz/getting-started/continuous-integration/)
- CodeQL, [Documentation](https://docs.github.com/en/code-security/codeql-cli/using-the-advanced-functionality-of-the-codeql-cli/sarif-output)

### In progress

- GitLab, [Issue#118496](https://gitlab.com/gitlab-org/gitlab/-/issues/118496)
- Clang Analyzer, [pull-request](https://reviews.llvm.org/D53814)

### Unsupported

- Codespell, [Issue#1455](https://github.com/codespell-project/codespell/issues/1455)
- CTest, [Issue#25953](https://gitlab.kitware.com/cmake/cmake/-/issues/25953)
- cbmc-viewer, [Issue#149](https://github.com/model-checking/cbmc-viewer/issues/149)

### Misc

- [ReviewDog](https://github.com/reviewdog/reviewdog#input-format) converts popular output formats to SARIF.
- [SARIF Tools](https://github.com/microsoft/sarif-tools) - is set of command line tools and Python library for working with SARIF files.

[^1]: https://sarifweb.azurewebsites.net/