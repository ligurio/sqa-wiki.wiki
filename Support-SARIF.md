The Static Analysis Results Interchange Format (SARIF) is an industry standard format for the output of static analysis tools [^1].
See a user-friendly documentation for the SARIF file format [^2].

This page contains tools that support SARIF format and thus can be easily integrated in CI.

## Supported

- Tracked in another place

## WIP

- GitLab, [Issue#118496](https://gitlab.com/gitlab-org/gitlab/-/issues/118496)
- Clang Analyzer, [pull-request](https://reviews.llvm.org/D53814)
- Clang
- [CodeChecker](https://codechecker.readthedocs.io/en/latest/) is an analyzer tooling, defect database and viewer extension for the Clang Static Analyzer and Clang Tidy. [Issue#4036](https://github.com/Ericsson/codechecker/issues/4036).
- Codespell, [Issue#1455](https://github.com/codespell-project/codespell/issues/1455)
- CTest, [Issue#23486](https://gitlab.kitware.com/cmake/cmake/-/issues/23486)
- CBMC (cbmc-viewer), [PR#8835](https://github.com/diffblue/cbmc/pull/8835) adds an option `--sarif-ui`, [Issue#149](https://github.com/model-checking/cbmc-viewer/issues/149)
- [LuaCheck](https://luacheck.readthedocs.io/en/stable/), PR https://github.com/lunarmodules/luacheck/pull/120
- Mull, [Issue#953](https://github.com/mull-project/mull/issues/953)
- pip-audit, https://github.com/pypa/pip-audit/issues/206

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