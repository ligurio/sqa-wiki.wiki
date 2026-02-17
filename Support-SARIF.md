The Static Analysis Results Interchange Format (SARIF) is an industry standard format for the output of static analysis tools [^1].
See a user-friendly documentation for the SARIF file format [^2].

This page contains tools that support SARIF format and thus can be easily integrated in CI.

## Supported

- CMake, https://cmake.org/cmake/help/latest/manual/cmake.1.html#cmdoption-cmake-sarif-output
- Infer, see https://github.com/facebook/infer/commit/9ec6cef8d1f48462919eff3e6758bb6a4f9a230e
- [gosec](https://github.com/securego/gosec?tab=readme-ov-file#integrating-with-code-scanning) - Go security checker.
- [SpotBugs](https://github.com/spotbugs/spotbugs) is FindBugs' successor. A tool for static analysis to look for bugs in Java code. Option `-sarif=filepath`, see [documentation](https://spotbugs.readthedocs.io/en/latest/running.html#text-ui-options).
- [GCC](https://gcc.gnu.org/onlinedocs/gcc/Static-Analyzer-Options.html) — The GCC compiler has static analysis capabilities since version 10. This option is only available if GCC was configured with analyzer support enabled. It can also output its diagnostics to a JSON file in the SARIF format (from v13).
- Clang with diagnostic messages, https://lists.llvm.org/pipermail/cfe-dev/2021-March/067907.html
- Clang-Tidy
  - [Adding SARIF result format support for clang-tidy](https://github.com/llvm/llvm-project/issues/55647)
  - [ZedThree/clang-tidy-review](https://github.com/ZedThree/clang-tidy-review) - Github Action that creates a pull-request review based on the warnings from clang-tidy.
  - [clang-tidy-sarif](https://crates.io/crates/clang-tidy-sarif) - Rust crate provides a command line tool to convert clang-tidy diagnostic output into SARIF.
- Github, [Documentation](https://docs.github.com/en/code-security/code-scanning/integrating-with-code-scanning/sarif-support-for-code-scanning)
- [cfn-lint](https://github.com/aws-cloudformation/cfn-lint), [pull-request](https://github.com/aws-cloudformation/cfn-lint/pull/2126)
- ESlint, via [eslint-formatter-sarif](https://www.npmjs.com/package/@microsoft/eslint-formatter-sarif)
- JetBrains Qodana, [Documentation](https://www.jetbrains.com/help/qodana/qodana-sarif-output.html)
- Svace, [Documentation](https://svacer.ispras.ru/mediawiki/index.php?title=Help:Sarif)
- PVS Studio, [Documentation](https://pvs-studio.com/en/docs/manual/0038/)
- semgrep, [Documentation](https://semgrep.dev/docs/cli-reference/)
- OSS Fuzz, [Documentation](https://google.github.io/oss-fuzz/getting-started/continuous-integration/)
- CodeQL, [Documentation](https://docs.github.com/en/code-security/codeql-cli/using-the-advanced-functionality-of-the-codeql-cli/sarif-output)
- PyLint supports SARIF output with [pylint-sarif](https://github.com/GrammaTech/pylint-sarif)
- [BinSkim](https://github.com/Microsoft/binskim) is a binary static analysis tool that provides security and correctness results for Windows Portable Executable and *nix ELF binary formats.
- SonarQube can import [Static Analysis Results Interchange Format (SARIF)](https://docs.oasis-open.org/sarif/sarif/v2.1.0/sarif-v2.1.0.html) reports. The issues will be taken into account by SonarQube in the analysis report, but the rules corresponding to these issues will not be visible on the Rules page nor reflected in quality profiles. This means that the rules that raise external issues must be managed in your third-party tool. See [documentation](https://docs.sonarsource.com/sonarqube/latest/analyzing-source-code/importing-external-issues/importing-issues-from-sarif-reports/).
- [GitLeaks](https://github.com/gitleaks/gitleaks) protect and discover secrets in Git. 
- [tfsec](https://github.com/aquasecurity/tfsec) is a security scanner for your Terraform code 
- [TerraScan](https://runterrascan.io) detect compliance and security violations across Infrastructure as Code (IaC) to mitigate risk before provisioning cloud native infrastructure. See [documentation](https://runterrascan.io/docs/integrations/_print/).
- [CASR](https://github.com/ispras/casr) (`--sarif out.sarif`) collect crash (or UndefinedBehaviorSanitizer error) reports, triage, and estimate severity.
- [DefectDojo](https://documentation.defectdojo.com/integrations/parsers/file/sarif/).
- [njsscan](https://github.com/ajinabraham/njsscan) is a semantic aware SAST tool that can find insecure code patterns in your Node.js applications.
- [FlawFinder](https://github.com/david-a-wheeler/flawfinder) is a static analysis tool for finding vulnerabilities in C/C++ source code.
- [Bandit](https://bandit.readthedocs.io/en/latest/index.html) with [bandit-sarif-formatter](https://pypi.org/project/bandit-sarif-formatter/). Bandit is a tool designed to find common security issues in Python code. To do this, Bandit processes each file, builds an AST from it, and runs appropriate plugins against the AST nodes. Once Bandit has finished scanning all the files, it generates a report.
- Shellcheck, https://github.com/psastras/sarif-rs
- Clang-Tidy, https://github.com/psastras/sarif-rs
- GCC (13+, `-fdiagnostics-format=sarif-file`), https://gcc.gnu.org/wiki/SARIF
- Frama-C, https://frama-c.com/download/user-manual-25.0-Manganese.pdf
- [cppcheck](https://sourceforge.net/p/cppcheck/news/2024/10/cppcheck-2160/)

## Unsupported

- GitLab, [Issue#118496](https://gitlab.com/gitlab-org/gitlab/-/issues/118496)
- Clang Analyzer, [pull-request](https://reviews.llvm.org/D53814)
- [CodeChecker](https://codechecker.readthedocs.io/en/latest/) is an analyzer tooling, defect database and viewer extension for the Clang Static Analyzer and Clang Tidy. [Issue#4036](https://github.com/Ericsson/codechecker/issues/4036).
- Codespell, [Issue#1455](https://github.com/codespell-project/codespell/issues/1455)
- CTest, [Issue#23486)](https://gitlab.kitware.com/cmake/cmake/-/issues/23486)
- CBMC (cbmc-viewer), [PR#8835](https://github.com/diffblue/cbmc/pull/8835) adds an option `--sarif-ui`, [Issue#149](https://github.com/model-checking/cbmc-viewer/issues/149)
- [LuaCheck](https://luacheck.readthedocs.io/en/stable/)
- Mull, [Issue#953](https://github.com/mull-project/mull/issues/953)
- [pip-audit](https://github.com/pypa/pip-audit/issues/206)

## SARIF converters

- https://github.com/microsoft/sarif-sdk/tree/master/src/Sarif.Converters
- [ReviewDog](https://github.com/reviewdog/reviewdog#input-format) converts popular output formats to SARIF.
- [SARIF Tools](https://github.com/microsoft/sarif-tools) - is set of command line tools and Python library for working with SARIF files.
- JUnit
  - [sarif-junit](https://github.com/GridexX/sarif-junit) aims to convert a SARIF output file from a linter to a JUnit XML output file. It could be used inside GitLab to show which tests are failing in the CI/CD pipeline.
- HTML, https://github.com/microsoft/sarif-web-component

## Which are the viewers supporting SARIF?

- https://github.com/trailofbits/vscode-sarif-explorer
- https://marketplace.visualstudio.com/items?itemName=MS-SarifVSCode.sarif-viewer
- https://marketplace.visualstudio.com/items?itemName=WDGIS.MicrosoftSarifViewer
- https://github.com/microsoft/sarif-web-component
- https://www.shiftleft.io/scan/

[^1]: https://sarifweb.azurewebsites.net/
[^2]: https://github.com/microsoft/sarif-tutorials