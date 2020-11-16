### Safety of distributed databases, queues, consensus systems, etc. 

- [Generalized Isolation Level Definitions](http://pmg.csail.mit.edu/papers/icde00.pdf)
- [Weak Consistency: A Generalized Theory and Optimistic Implementations for Distributed Transactions](http://pmg.csail.mit.edu/papers/adya-phd.pdf)
- Knossos Research https://github.com/jepsen-io/knossos/tree/master/research
- [Elle: Inferring Isolation Anomalies from Experimental Observations](https://github.com/jepsen-io/elle/raw/master/paper/elle.pdf)
- [Linearizability versus Serializability](http://www.bailis.org/blog/linearizability-versus-serializability)
- [A Critique of ANSI SQL Isolation Levels](http://arxiv.org/pdf/cs/0701157.pdf) ([notes](https://blog.acolyer.org/2016/02/24/a-critique-of-ansi-sql-isolation-levels/))
- [Testing for Linearizability](http://www.cs.ox.ac.uk/people/gavin.lowe/LinearizabiltyTesting/paper.pdf) - Gavin Lowe
- [Principles of Eventual Consistency](https://www.microsoft.com/en-us/research/publication/principles-of-eventual-consistency/)
- [Consistency in Non-Transactional Distributed Storage Systems](http://www.vukolic.com/consistency-survey.pdf)
- [Linearizability: A Correctness Condition for Concurrent Objects](https://cs.brown.edu/~mph/HerlihyW90/p463-herlihy.pdf)
- [A Read-Only Transaction Anomaly Under Snapshot Isolation](https://www.cs.umb.edu/~poneil/ROAnom.pdf)
- [PRECISELY SERIALIZABLE SNAPSHOT ISOLATION](https://www.cs.umb.edu/~srevilak/srevilak-dissertation.pdf)

### Linearizability checkers

Linearizability checking based on pseudocode from [Lu et al., SOSP '15](http://sigops.org/s/conferences/sosp/2015/current/2015-Monterey/printable/240-lu.pdf), and checking of consistency semantics describing causality and monotonicity of operations within and across sessions (e.g., monotonic writes, monotonic reads, sequential consistency, regular semantics, causal consistency --- [survey](https://arxiv.org/abs/1512.00168) provides an overview of all these consistency semantics).

- `C++` [Linearizability checker](https://github.com/ahorn/linearizability-checker)
- `Java` [WatCA](https://github.com/wgolab/WatCA)
- `Scala` [conver](https://github.com/pviotti/conver/) ([Paper](https://www.info.ucl.ac.be/~pvr/papoc-2016-viotti-cr.pdf), [Slides](https://github.com/jepsen-io/knossos/blob/master/research/papoc_viotti.pdf))
- `Clojure` [Knossos](https://github.com/jepsen-io/knossos)
- `Clojure` [Elle](https://github.com/jepsen-io/elle)
- `Clojure` [fast-jepsen](https://github.com/rystsov/fast-jepsen/blob/master/jepsen/src/src/mongo_http/fchecker.clj)
- [Line-up: a complete and automatic linearizability checker](https://www.microsoft.com/en-us/research/publication/line-up-a-complete-and-automatic-linearizability-checker/)
- `SPIN` [SPIN as a Linearizability Checker under Weak Memory Models](https://link.springer.com/chapter/10.1007/978-3-319-03077-7_21)
- `Go` https://github.com/pingcap/tipocket/tree/master/pkg/elle
- `Go` [porcupine](https://github.com/anishathalye/porcupine)

### Collections of papers and articles about distributed systems

- [Awesome Distributed Systems](https://github.com/theanalyst/awesome-distributed-systems)
- [Testing of distributed systems](https://github.com/asatarin/testing-distributed-systems)
- [An introduction to distributed systems](https://github.com/aphyr/distsys-class)