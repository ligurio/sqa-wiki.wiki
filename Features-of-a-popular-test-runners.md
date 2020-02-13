### Parallel

parallel and concurrent testing

### Fail Fast

- Pros: Same computation resource.
- Pros: Failed test always show at the bottom so that you don't need to scroll up to find them.
- Cons: If there are multiple failed tests and you rely on CI to flush them out, it will take more iterations.

### Last Failed

TODO

### Impact Analysis

TODO

### Grouping

TODO

### Shuffle

- https://adamj.eu/tech/2018/01/08/pytest-randomly-history/
- golang example

See also: [Comparison of JS-frameworks/wrappers for automation e2e-testing [2020]](https://docs.google.com/spreadsheets/d/132A8gAo6t0pS_GUnIx6iT5fPH02jz4EFvDZzJ-NgkZ4/edit#gid=60266495)

| Tool         | Language   | Parallel           | Fail Fast   | Last Failed | Impact Analysis      | Grouping   | Shuffle
| ------------ |:----------:|:------------------:| -----------:|------------:|---------------------:|-----------:|---------:|
| GTest        | C++        | Yes<sup>1</sup>    | ?           | ?           | ?                    |            |
| CTest        | C++        | Yes                | No          | Yes<sup>13</sup> | No              |            |
| Pytest       | Python     | Yes<sup>2</sup>    | Yes         | Yes         | Yes<sup>8</sup>      |            | Yes<sup>20</sup>
| nose         | Python     | Yes                | Yes         | Yes         | Yes<sup>6</sup>      |            |
| `go test`    | Go         | Yes<sup>15</sup>   | Yes<sup>14</sup> | ?           | Yes<sup>3</sup> | Yes<sup>18</sup> | Yes?<sup>19</sup>
| `cargo test` | Rust       | Yes                | Yes (by default) | No<sup>4</sup> |              |            |
| RSpec        | Ruby       | Yes                | Yes<sup>16</sup> | Yes<sup>17</sup> | Yes<sup>5</sup> |       |
| PHPUnit      | PHP	      | Yes<sup>11</sup>   | Yes<sup>12</sup> | Yes<sup>9</sup> |             |            |
| JUnit        | Java	      |                    | Yes<sup>10</sup> |         |                     |            | 
| TestNG       | Java       |                    |                  |                               |            |
|              | C#         |                    | ?           | ?            | Yes<sup>7</sup>     |            |
| `prove`      | Perl       | Yes                | No          | Yes          | No                  |            |

1. [`gtest-parallel`](https://github.com/google/gtest-parallel), [gg](https://github.com/StanfordSNR/gg)
2. `pytest-xdist`, `pytest-parallel`
3. The go test command now caches test results: if the test executable and command line match a previous run and the files and environment variables consulted by that run have not changed either, go test will print the previous test output, replacing the elapsed time with the string “(cached).” Test caching applies only to successful test results; only to go test commands with an explicit list of packages; and only to command lines using a subset of the -cpu, -list, -parallel, -run, -short, and -v test flags. The idiomatic way to bypass test caching is to use -count=1. ([Go 1.10+](https://golang.org/doc/go1.10))
4. https://github.com/rust-lang/cargo/issues/6826
5. [Crystalball](https://toptal.github.io/crystalball/), [what_to_run](https://github.com/DyegoCosta/what_to_run)
6. [nose-knows](https://pypi.org/project/nose-knows/) is a nose plugin for figuring out which unit tests you should run after modifying code. It works by tracing your code while you run unit tests, and creating an output file that can be used later.
7. https://www.ncrunch.net/
8. [pytest-knows](https://pypi.org/project/pytest-knows/), [pytest-incremental](https://pypi.org/project/pytest-incremental/), [pytest-picked](https://pypi.org/project/pytest-picked/), [pytest-cache](https://pypi.org/project/pytest-cache/), [pytest-testmon](https://github.com/tarpas/pytest-testmon), [smother](https://pypi.org/project/smother/), [python-tia](https://github.com/fkromer/python-tia), [pytest-smartcollect](https://github.com/vardaofthevalier/pytest-smartcollect) and [more](https://python-tia.readthedocs.io/en/latest/alternatives.html)
9. Since [PHPUnit v7.3](https://github.com/sebastianbergmann/phpunit/pull/3147)
10. https://maven.apache.org/surefire/maven-surefire-plugin/test-mojo.html#skipAfterFailureCount
11. [fastest](https://github.com/liuggio/fastest), [paratest](https://github.com/paratestphp/paratest)
12. `--stop-on-*`, https://phpunit.de/manual/6.5/en/textui.html
13. The `--rerun-failed` option was added to CTest in CMake 3.0
14. The new go test `-failfast` flag disables running additional tests after any test fails. Note that tests running in parallel with the failing test are allowed to complete. ([Go 1.10+](https://golang.org/doc/go1.10))
15. Allow parallel execution of test functions that call t.Parallel. The value of this flag is the maximum number of tests to run
simultaneously; by default, it is set to the value of GOMAXPROCS. Note that -parallel only applies within a single test binary. The 'go test' command may run tests for different packages in parallel as well, according to the setting of the -p flag.
16. [--fail-fast](https://relishapp.com/rspec/rspec-core/v/3-9/docs/command-line/fail-fast-option)
17. [--only-failures](https://relishapp.com/rspec/rspec-core/v/3-9/docs/command-line/only-failures)
18. The -short mode for go test allows us to mark any long-running tests to be skipped in this mode. go test and the testing package support this via the t.Skip(), the testing.Short() functions and the -short flag.
19. https://github.com/golang/go/issues/28592
20. [pytest-random-order](https://pypi.org/project/pytest-random-order/), [pytest-randomly](https://pypi.org/project/pytest-randomly/)