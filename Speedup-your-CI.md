There is an [article](https://bronevichok.ru/posts/regression.html) in Russian about speeding up building and testing in CI.
This page contains a list of tools that helps with speedup.

## Fast source code checkout

- Use `--depth N` in Git.
- Enable parallel mode in Git:
  - `git config fetch.parallel 0`
  - `git config submodule.fetchJobs 0`

## Hints with CI setup

- Ignoring paths with non-relevant files
  - Github CI: `paths-ignore` ([Documentation](https://docs.github.com/en/actions/using-workflows/workflow-syntax-for-github-actions#example-excluding-paths))
- Use caching dependencies
  - Github Actions ([Documentation](https://docs.github.com/en/actions/using-workflows/caching-dependencies-to-speed-up-workflows))

## Hints with OS setup

- Disable unnecessary triggers in packages (`Processing triggers for man-db (2.9.4-2) ...`).
  - Debian - https://wiki.debian.org/DpkgTriggers

## Compilation and linking

- Profile build system
  - [ninjatracing](https://github.com/nico/ninjatracing) - converts `.ninja_log` files to chrome's `about:tracing` format.
  - [buildbloat](https://github.com/nico/buildbloat) converts [ninja](http://martine.github.io/ninja/) build logs to [webtreemap](https://github.com/martine/webtreemap) JSON files.
- Use parallel mode.
  - Make - option `-j`
  - Ninja - option `-j`
  - CMake - https://www.kitware.com//cmake-building-with-all-your-cores/
- Replace Make with Ninja.
- Replace default linker with [Mold](https://github.com/rui314/mold). Faster in 17 times in comparison with GNU gold and 3-5 times in comparison with LLVM lld.
- [Include what you use](https://include-what-you-use.org/) - is a tool for use with clang to analyze `#includes` in C and C++ source files.
- Use cache
  - [ccache](https://ccache.dev/) - is cache is a compiler cache. ccache could speed up your build in 30 (!) times. See [performance](https://ccache.dev/performance.html) results.
  - [sccache](https://github.com/mozilla/sccache) - is ccache with cloud storage. Supported C, C++ and Rust.
- Use distributed compilation (boost 2-4 times)
  - [Goma](https://chromium.googlesource.com/infra/goma/) (C/C++) - is a distributed compiler service for open-source project such as Chromium and Android. It's some kind of replacement of distcc+ccache. Used by Google.
  - [nocc](https://github.com/VKCOM/nocc) (C/C++) - is distributed C++ compiler. Used by VK.
  - [distcc](https://www.distcc.org/) is a fast, free distributed C/C++ compiler.
  - [icecream](https://github.com/icecc/icecream) - is a distributed compiler with a central scheduler to share build load. Created by SUSE.

## Running unit tests

- Use distributed running
  - [gg](https://github.com/stanfordsnr/gg) - the Stanford Builder. Uses lambdas for running self-contained binaries, see a paper [From Laptop to Lambda: Outsourcing Everyday Jobs to Thousands of Transient Functional Containers](https://www.usenix.org/conference/atc19/presentation/fouladi).
  - [llama](https://github.com/nelhage/llama) - is a tool for running UNIX commands inside of AWS Lambda. Its goal is to make it easy to outsource compute-heavy tasks to Lambda, with its enormous available parallelism, from your shell.

##  Running e2e tests

- Fail fast
- Parallel execution
- Profile your tests
  - Python [pytest-profiling](https://pypi.org/project/pytest-profiling/)
  - Ruby [test-prof](https://github.com/test-prof/test-prof)
- Test prioritization
- Test minimization
- Test impact analysis


## Setup test environment

