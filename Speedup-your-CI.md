There is an [article](https://bronevichok.ru/posts/regression.html) in Russian about speeding up building and testing in CI.
This page contains a list of tools that helps with speedup.

CI/CD Pipelines are the fundamental building blocks for CI/CD. Making pipelines more efficient helps you save developer time, which:

- Speeds up your DevOps processes
- Reduces costs
- Shortens the development feedback loop

It’s common that new teams or projects start with slow and inefficient pipelines, and improve their configuration over time through trial and error. A better process is to use pipeline features that improve efficiency right away, and get a faster software development lifecycle earlier.

## Source code

- Code layout
  Good structure of files in a project helps to make proper dependencies. The rule of thumb is putting tests on the same level with source code that these tests covers. See recommendations for CMake in [How to structure your project](https://cliutils.gitlab.io/modern-cmake/chapters/basics/structure.html).
- Replace asynchronous synchronization (`sleep()`) with synchronous one in tests and production source code.

## Fast source code checkout

- Use `--depth N` in Git.
- Enable parallel mode in Git:
  - `git config fetch.parallel 0`
  - `git config submodule.fetchJobs 0`

## Hints with CI setup

- Profile your CI to eliminate bottlenecks:
  - [github-actions-profile](https://github.com/utgwkk/github-actions-profiler) - is a profiler for GitHub Actions workflow.
- Analyze the performance of your pipeline to find ways to improve efficiency.
  - [Spendesk/github-actions-exporter](https://github.com/Spendesk/github-actions-exporter) - github-actions-exporter for Prometheus.
  - [mvisonneau/gitlab-ci-pipelines-exporter](https://github.com/mvisonneau/gitlab-ci-pipelines-exporter) - Prometheus / OpenMetrics exporter for GitLab CI pipelines insights.
  - [cpanato/github_actions_exporter](https://github.com/cpanato/github_actions_exporter) - Prometheus exporter exposing [GitHub Actions](https://github.com/features/actions) metrics.
  - [Gitlab CI](https://docs.gitlab.com/ee/ci/pipelines/pipeline_efficiency.html) helps with pipeline efficiency.
- Ignoring paths with non-relevant files
  - Github CI: `paths-ignore` ([Documentation](https://docs.github.com/en/actions/using-workflows/workflow-syntax-for-github-actions#example-excluding-paths))
  - Gitlab CI: `rules:changes` ([Documentation](https://docs.gitlab.com/ee/ci/yaml/index.html#ruleschanges))
- Use caching dependencies
  - Github Actions ([Documentation](https://docs.github.com/en/actions/using-workflows/caching-dependencies-to-speed-up-workflows))

## Hints with OS setup

- Disable unnecessary triggers in packages (`Processing triggers for man-db (2.9.4-2) ...`).
  - Debian - https://wiki.debian.org/DpkgTriggers

## Compilation and linking

- Profile build system to eliminate bottlenecks:
  - [ninjatracing](https://github.com/nico/ninjatracing) - converts `.ninja_log` files to chrome's `about:tracing` format.
  - [buildbloat](https://github.com/nico/buildbloat) converts [ninja](http://martine.github.io/ninja/) build logs to [webtreemap](https://github.com/martine/webtreemap) JSON files.
  - [Debugging Build Performance](https://android.googlesource.com/platform/build/soong/+/HEAD/docs/perf.md)
- Use parallel mode.
  - Make - option `-j`
  - Ninja - option `-j`
  - Meson - option `-j`
  - CMake - https://www.kitware.com//cmake-building-with-all-your-cores/
- Use fast build system. In some projects, Ninja could be faster than Make. CMake supports both build systems, so you could compare build time for both and choose the fastest. See [build time comparison](https://mesonbuild.com/Simple-comparison.html). 
- Replace default linker with [Mold](https://github.com/rui314/mold). Faster in 17 times in comparison with GNU gold and 3-5 times in comparison with LLVM lld.
- [Include what you use](https://include-what-you-use.org/) - is a tool for use with clang to analyze `#includes` in C and C++ source files.
- Use cache:
  -[ccache](https://ccache.dev/) - is a compiler cache. `ccache` could speed up your build in 30 (!) times. See [performance](https://ccache.dev/performance.html) results.
  - [sccache](https://github.com/mozilla/sccache) - is ccache with cloud storage. Supported C, C++ and Rust.
  - [firebuild](https://firebuild.com/) - is an automatic build accelerator. It works by caching the outputs of executed commands and replaying the results when the same commands are executed with the same parameters within the same environment.
- Use distributed compilation (boost 2-4 times)
  - [Goma](https://chromium.googlesource.com/infra/goma/) (C/C++) - is a distributed compiler service for open-source project such as Chromium and Android. It's some kind of replacement of distcc+ccache. Used by Google.
  - [nocc](https://github.com/VKCOM/nocc) (C/C++) - is distributed C++ compiler. Used by VK.
  - [distcc](https://www.distcc.org/) is a fast, free distributed C/C++ compiler. See performance [results](https://www.distcc.org/benchmark.html).
  - [icecream](https://github.com/icecc/icecream) - is a distributed compiler with a central scheduler to share build load. Created by SUSE.

## Running unit tests

- Use distributed running
  - [gg](https://github.com/stanfordsnr/gg) - the Stanford Builder. Uses lambdas for running self-contained binaries, see a paper [From Laptop to Lambda: Outsourcing Everyday Jobs to Thousands of Transient Functional Containers](https://www.usenix.org/conference/atc19/presentation/fouladi).
  - [llama](https://github.com/nelhage/llama) - is a tool for running UNIX commands inside of AWS Lambda. Its goal is to make it easy to outsource compute-heavy tasks to Lambda, with its enormous available parallelism, from your shell.

##  Running e2e tests

- Test frameworks:
  - Speeding up pytest: https://github.com/zupo/awesome-pytest-speedup
  - Javascript: [Speeding up Javascript Test Time 1000x](https://medium.com/shyp-engineering/speeding-up-javascript-test-time-1000x-460c528418e7)
- Profile your tests to eliminate bottlenecks:
  - Python [pytest-profiling](https://pypi.org/project/pytest-profiling/), read [Profiling and improving the runtime of a large pytest test suite](https://www.niklas-meinzer.de/post/2019-07_pytest-performance/).
  - Ruby [test-prof](https://github.com/test-prof/test-prof)
- Fail fast
- Parallel execution
- Test prioritization (TODO)
- Test minimization (TODO)
- Use test selection
  - Ruby: [Crystalball](https://github.com/toptal/crystalball)
  - Python: https://python-tia.readthedocs.io/en/latest/alternatives.html

## Code coverage

- [fastcov](https://github.com/RPGillespie6/fastcov) - a massively parallelized gcov wrapper. Time to process all gcda and parse all gcov: fastcov: ~700ms, lcov: ~90s, gcovr: ~30s.

## Setup test environment

- [DjangoCon 2021 | Speed up your tests with setUpTestData](https://www.youtube.com/watch?v=_8qLxaWMdzE)
- [Improving C++ Compilation Times: Tools & Techniques](https://www.youtube.com/watch?v=PfHD3BsVsAM)

### References

- [Get up to speed with partial clone and shallow clone](https://github.blog/2020-12-21-get-up-to-speed-with-partial-clone-and-shallow-clone/)
- https://www.stickyminds.com/article/test-faster-how-we-cut-our-test-cycle-time-half
- [2020-08-25 GitLab CI Monitoring](https://docs.google.com/presentation/d/1ONwIIzRB7GWX-WOSziIIv8fz1ngqv77HO1yVfRooOHM/edit#slide=id.g8fbf87d376_1_21)
- [Faster Python Tests — Ramp Engineering](https://engineering.ramp.com/faster-python-tests)
- [Predicting Test Failures](https://tenderlovemaking.com/2015/02/13/predicting-test-failues.html)
- [Stuck with slow tests? Speed up your feedback loop](https://pythonspeed.com/articles/slow-tests-fast-feedback/)