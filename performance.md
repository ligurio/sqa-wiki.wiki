### References

- Community wiki about performance testing: https://github.com/qaload/qaload.github.io

### Performance results analysis

- (!) https://github.com/AndreyAkinshin/perfolizer
- [Change Point Detection in Software Performance Testing](https://arxiv.org/abs/2003.00584)
- Chrome: [Regression Detection for Performance Tests](https://www.chromium.org/chromium-os/testing/perf-regression-detection)

### Methodology

- http://www.brendangregg.com/activebenchmarking.html
- http://www.brendangregg.com/ActiveBenchmarking/bonnie++.html
- http://www.brendangregg.com/blog/2014-04-26/the-noploop-cpu-benchmark.html

### Tuning environment

- https://perf.readthedocs.io/en/latest/system.html#pin-cpu
- https://rt.wiki.kernel.org/index.php/HOWTO:_Build_an_RT-application
- [How to Benchmark Code Execution Times on Intel® IA-32 and IA-64 Instruction Set Architectures](https://www.intel.com/content/dam/www/public/us/en/documents/white-papers/ia-32-ia-64-benchmark-code-execution-paper.pdf)
 [My journey to stable benchmark, part 1 (system)](https://vstinner.github.io/journey-to-stable-benchmark-system.html)

### Microbenchmarks

- low-overhead timers https://github.com/jdmccalpin/low-overhead-timers
- https://github.com/ligurio/microb/
- https://github.com/leo-yuriev/cicro-benchmarks/blob/master/README.md
- https://github.com/jku-ssw/cicro-benchmarks
- http://www.serpentine.com/criterion/fibber.html#grokularation
- https://github.com/bos/criterion
- https://github.com/Gabriel439/bench
- https://docs.python.org/3/library/timeit.html
- https://github.com/sharkdp/hyperfine
- https://github.com/japaric/criterion.rs
- https://blog.anp.lol/rust/2018/09/29/lolbench/
- https://github.com/brendanashworth/bench
- https://github.com/clibs/bench/
- [mhz: Anatomy of a micro-benchmark](https://www.usenix.org/conference/1998-usenix-annual-technical-conference/mhz-anatomy-micro-benchmark)
- https://github.com/softdevteam/softdevbib/blob/master/softdev.bib

### Vis

- http://hdrhistogram.org/
- airspeed https://github.com/airspeed-velocity/asv/
- https://wiki.jenkins.io/display/JENKINS/Plot+Plugin
- https://github.com/undera/perf-target-site
- https://sense.blazemeter.com/
- https://overload.yandex.net/login/?next=/
- [A Better Way of Reporting Performance Test Results](https://www.stickyminds.com/article/better-way-reporting-performance-test-results) [картинка](https://www.stickyminds.com/sites/default/files/shared/2018-11-19%20MichaelStahl%20A%20Better%20Way%20of%20Reporting%20Performance%20Test%20Results%20image1.png)
- https://gist.github.com/hellerbarde/2843375, [viz](https://people.eecs.berkeley.edu/~rcs/research/interactive_latency.html)
- [jmh](https://openjdk.java.net/projects/code-tools/jmh/)?
- [BenchmarkDotNet](https://github.com/dotnet/BenchmarkDotNet)
- `Caliper` https://microbenchmarks.appspot.com/, https://github.com/google/caliper/wiki/OnlineResults
- [criterion.rs пример](http://www.serpentine.com/criterion/fibber.html#grokularation) 
- [flamescope](https://github.com/Netflix/flamescope), https://medium.com/netflix-techblog/netflix-flamescope-a57ca19d47bb
- flamegraphs http://www.brendangregg.com/flamegraphs.html
- [benchdraw](https://github.com/cep21/benchdraw), [benchcmp](https://godoc.org/golang.org/x/tools/cmd/benchcmp), [benchstat](https://godoc.org/golang.org/x/perf/cmd/benchstat), [benchmany](https://godoc.org/github.com/aclements/go-misc/benchmany)

### Форматы

- [Go](https://github.com/golang/proposal/blob/master/design/14313-benchmark-format.md)
- [Jenkins](https://wiki.jenkins.io/display/JENKINS/Performance+Plugin)
- [JMeter](https://github.com/jmeter-maven-plugin/jmeter-maven-plugin/wiki/Test-Results-File-Format)
- [Google Benchmark](https://github.com/google/benchmark#output-formats)
- [criterion.rs](https://github.com/japaric/criterion.rs/issues/147), [CSV](https://github.com/bheisler/criterion.rs/blob/master/book/src/user_guide/csv_output.md)
- https://sense.blazemeter.com/wiki/help:supported_formats/
- `CodeSpeed`
- [BenchmarkAnything](http://www.benchmarkanything.org/)
- [Chrome Performance Dashboard Data Format](https://github.com/catapult-project/catapult/blob/master/dashboard/docs/data-format.md)
- [Skia](https://github.com/google/skia-buildbot/blob/master/perf/FORMAT.md)
- [catapult](https://github.com/catapult-project/catapult/blob/master/docs/histogram-set-json-format.md)

### Анализ, выявление регрессии

- `stat` https://github.com/thorduri/ministat
- `stat` https://github.com/nferraz/st
- `stat` https://github.com/simonccarter/sta
- `stat` https://github.com/dpmcmlxxvi/clistats
- `stat` https://sourceforge.net/projects/average/
- `stat` https://github.com/tonyfischetti/qstats
- `stat` http://www.numcommand.com/
- `stat` http://web.cs.wpi.edu/%7Eclaypool/misc/stats/stats.html
- `stat` https://www.gnu.org/software/datamash/
- `ml` https://github.com/blue-yonder/tsfresh
- `ml` https://github.com/lytics/anomalyzer
- `ml` https://github.com/yzhao062/Pyod
- `ml` https://github.com/yui0/catseye/
- `ml` https://github.com/attractivechaos/kann
- `ml` https://github.com/attractivechaos/sann
- k-means
  - http://bonsai.hgc.jp/~mdehoon/software/cluster/software.htm#source
  - https://github.com/dcasella/k-means/tree/master/C
  - https://github.com/pramsey/kmeans
  - http://homepages.cae.wisc.edu/~brodskye/mr/kmeans/
  - https://github.com/jamiebullock/k-means/blob/master/README.md
- [lolbench: automagically and empirically discovering Rust performance regressions](https://blog.anp.lol/rust/2018/09/29/lolbench/)
- [criterion.rs анализ](https://github.com/bheisler/criterion.rs/blob/master/book/src/analysis.md)

**Статьи:**

- [How not to lie with statistics: the correct way to summarize benchmark results](http://citeseerx.ist.psu.edu/viewdoc/download?rep=rep1&type=pdf&doi=10.1.1.174.8565)
- [Detecting Benchmark Regression](https://bitworking.org/news/2014/11/detecting-benchmark-regressions) ([слайды](http://bit.ly/ml-4-ci))
- https://www.chromium.org/chromium-os/testing/perf-regression-detection
- https://github.com/yzhao062/anomaly-detection-resources
- [Automatic Detection of Performance Deviations in the Load Testing of Large Scale Systems](https://sail.cs.queensu.ca/Downloads/ICSE2013_AutomaticDetectionOfPerformanceDeviationsInTheLoadTestingOfLargeScaleSystems.pdf) -- Haroon Malik, Hadi Hemmati, Ahmed E. Hassan

### Benchmarks for anomaly detection

- http://odds.cs.stonybrook.edu/
- http://www.dbs.ifi.lmu.de/research/outlier-evaluation/