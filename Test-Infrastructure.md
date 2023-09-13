# Test Environment Provisioning

- https://github.com/DSpeichert/netbootd
- [Pixie](https://github.com/google/netboot/blob/master/pixiecore/README.booting.md)
- [Waitron](https://github.com/jhaals/waitron) (see https://jhaals.se/2015/11/14/replacing-foreman-with-waitron.html)
- [Foreman](https://theforeman.org/)
- [FAI](http://fai-project.org/)
- Cobbler, [Terraform + Cobbler](https://www.terraform.io/docs/providers/cobbler/r/system.html)
- [OpenStack Ironic](https://wiki.openstack.org/wiki/Ironic)
- [bacio](https://github.com/phips/bacio)
- [iPXE](http://www.ipxe.org/) https://gist.github.com/robinsmidsrod/2234639
- [Stamper](https://github.com/jetbrains-infra/stamper)
- [cloud-init](https://cloudinit.readthedocs.io/en/latest/)

# Power Management

- [pxe-pilot](https://github.com/ggiamarchi/pxe-pilot/blob/master/USECASE.md)
- [pdu-gateway](https://gitlab.freedesktop.org/mupuf/pdu-gateway/)
- [pdudaemon](https://github.com/pdudaemon/pdudaemon)

# Performance Evaluation Services

| Tool          | Known users  | Resources   |
|-----------------|:-------------------:|:-------------------:|
| [ResultsDB](https://fedoraproject.org/wiki/ResultsDB)   | Fedora Linux (Red Hat) | [Demo](https://taskotron.fedoraproject.org/resultsdb/results)
| [Test Report Center](https://github.com/01org/TestReportCenter) | Intel   | [Demo](https://testing.hpdd.intel.com/signin), [Documentation](https://01.org/test-reporter-center/documentation/rest-apis)
| [Perfomatic](https://wiki.mozilla.org/Perfomatic)       | Mozilla | -
| [Perfherder](https://github.com/averyvery/perfherder)   | Mozilla | [Demo](https://treeherder.allizom.org/)
| [Treeherder](https://treeherder.readthedocs.io/)        | Mozilla | [Demo](https://treeherder.mozilla.org/perf.html#/e10s-trend), [Documentation](https://treeherder.readthedocs.io/)
| [Codespeed](https://github.com/tobami/codespeed)  | Python Community | [Demo](http://speed.pypy.org/)
| [JMeter-Control-Center](https://github.com/innogames/JMeter-Control-Center) | |

# Test Case Management Systems

- [Nitrate](https://github.com/Nitrate/Nitrate)
- [testcasedb](https://github.com/msjit/testcasedb)
- [Tarantula](https://github.com/prove/tarantula)
- [Kiwi TCMS](http://kiwitcms.org/features/)
- [testicase](https://github.com/ligurio/snippets/tree/master/testicase)

# Test Results Systems

| Tool          | Known users  | Resources   |
|-----------------|:-------------------:|:-------------------:|
| [Subunit2SQL](https://github.com/openstack-infra/subunit2sql) |  OpenStack  | Формат: SubUnit. [Видео](https://www.youtube.com/watch?v=rGyDlExOs94), [слайды](http://www.slideshare.net/openstackil/matthew-subunit2sql), [Using SubUnit2SQL with the gate](http://blog.kortar.org/?p=212)
| [Badger](https://github.com/2gis/badger) |  2ГИС    | Форматы: JUnit. Видео: [CodeFest](http://techno.2gis.ru/lectures/66), [SQAdays](http://sqadays.com/ru/talk/37798)
| [Allure](https://tech.yandex.ru/allure/) | Яндекс и другие | Форматы: JUnit. Расширение для Jenkins CI.
| [Tapper](http://tapper.github.io/Tapper/) | Амазон | Формат: TAP (Test Anything Protocol). Разработка приостановлена.
| [Jenkins: Test Results Analyzer Plugin](https://wiki.jenkins-ci.org/pages/viewpage.action?pageId=80642517)  | ?  | Форматы: JUnit, TAP (Test Anything Protocol). Расширение для Jenkins CI.
| [testrepository](https://pypi.python.org/pypi/testrepository) | ? | Форматы: SubUnit.
| [Report Portal](http://reportportal.io/)     |  EPAM                 |
| [Treeherder](https://treeherder.readthedocs.io/)        | Mozilla | [Demo](https://treeherder.mozilla.org/perf.html#/e10s-trend), [Документация](https://treeherder.readthedocs.io/)
| [ResultsDB](https://fedoraproject.org/wiki/ResultsDB)   | Fedora Linux (Red Hat) | [Demo](https://taskotron.fedoraproject.org/resultsdb/results)
| [Test Report Center](https://github.com/01org/TestReportCenter) | Intel   | [Demo](https://testing.hpdd.intel.com/signin) 
| [SQUAD](https://github.com/Linaro/squad)  | Linaro  | [Demo](https://qa-reports.linaro.org/login/?next=/)
| [Taskotron](https://taskotron.fedoraproject.org/) | Fedora Project, RedHat | [Demo](https://taskotron.fedoraproject.org/resultsdb/results)
| [SystemTestPortal](http://www.systemtestportal.org/) | |
| [QA Reports](https://github.com/Linaro/qa-reports) | Linaro | [Demo](https://qa-reports.linaro.org/)
| [Avocado Server](https://github.com/avocado-framework/avocado-server) | RedHat | 
| [app--prove--history](https://github.com/Ovid/app--prove--history) | ? |
| [TAP-DOM-Db](https://github.com/renormalist/TAP-DOM-Db) | ? |

# Code coverage tools

* https://github.com/uber/uberalls
* Compare Coverage https://github.com/zachriggle/covpare
* coverage of patch - dgcov ([source](http://bazaar.launchpad.net/~maria-captains/mariadb-tools/trunk/annotate/head%3A/dgcov.pl))
* [coverage2sql](https://git.openstack.org/cgit/openstack/coverage2sql/)
* https://github.com/gabrielcsapo/lcov-server
* https://github.com/tuvistavie/opencov
* https://github.com/ddunbar/zcov
* https://github.com/Telmo/thong
* https://www.sonarqube.org/
* [coverage-report-server.py](https://github.com/llvm-mirror/llvm/blob/master/tools/sancov/coverage-report-server.py)
* https://git.esheavyindustries.com/esell/hoptocopter
* https://pypi.python.org/pypi/pycobertura
* https://github.com/xing/hardcover
* parallel lcov https://github.com/mozilla/grcov
* https://github.com/Telmo/thong
* https://github.com/mavak/trucov
* **(!)** https://github.com/xaizek/uncov

# Test Runners

* https://cmake.org/cmake/help/latest/manual/ctest.1.html
* https://github.com/ligurio/openbsd-tests/tree/master/tools/runtest
* https://perldoc.perl.org/prove.html
* https://github.com/exclave/exclave
* https://git.yoctoproject.org/cgit.cgi/patchtest/
* https://git.yoctoproject.org/cgit.cgi/ptest-runner2/
* https://github.com/labgrid-project/labgrid

# Distributed Bug Tracking

- https://sny.no/2014/04/dbts
- Mark Shuttleworth http://www.markshuttleworth.com/archives/145
- LWN https://lwn.net/Articles/281849/
- http://tychoish.com/post/supporting-distributed-bug-tracking/
- https://erlangish.blogspot.ru/2007/06/distributed-bug-tracking-again.html
- http://ericsink.com/entries/dbts_fossil.html
- https://blog.liw.fi/posts/distributed-bug-tracking/
- https://www.youtube.com/watch?v=ysgMlGHtDMo
- Fossil SCM - sqlite
- Artemis
- https://dist-bugs.branchable.com/

Tools:

- List http://www.cs.unb.ca/~bremner/blog/posts/git-issue-trackers/
- List https://dist-bugs.branchable.com/software/
- Over VCS
  - https://github.com/droundy/entomonitor
  - http://docs.bugseverywhere.org/master/tutorial.html#introduction
  - https://github.com/jwiegley/git-issues/ (Git)
  - https://github.com/schacon/ticgit/wiki (unmaintained, and subsequently deprecated)
  - http://www.ditrack.org/ (Subversion)
  - SD http://syncwith.us/sd/ ([LWN review](https://lwn.net/Articles/434922/) and https://blog.liw.fi/posts/experiences-with-sd/)
- Hg https://www.mercurial-scm.org/wiki/BugtrackerExtension
- Fossil SCM https://www.fossil-scm.org/xfer/doc/trunk/www/bugtheory.wiki
- https://github.com/driusan/bug

# Logs Processing

- [Improving Log-Based Fault Diagnosis by Log Classification](https://hal.inria.fr/hal-01403114/document)
- openstack
  * https://github.com/openstack-infra/puppet-log_processor/blob/master/files/classify-log.crm
  * https://github.com/openstack-infra/elastic-recheck
  * [Openstack Elastic-recheck: Powered by the Elk Stack](https://www.elastic.co/blog/openstack-elastic-recheck-powered-elk-stack)
  * https://docs.openstack.org/infra/elastic-recheck/readme.html
  * https://github.com/mtreinish/ciml
  * https://github.com/afrittoli/ciml_talk/blob/master/ciml.pdf
  * https://docs.openstack.org/infra/publications/processing-ci-log-events/
  * http://crm114.sourceforge.net/ ([openstack](https://git.openstack.org/cgit/openstack-infra/puppet-log_processor/tree/files/classify-log.crm))
- [bmf?](https://sourceforge.net/p/bmf/code/)
- https://github.com/mcholste/elsa
- http://osbf-lua.luaforge.net/
- logreduce
  * https://opensource.com/article/18/9/quiet-log-noise-python-and-machine-learning
  * https://blogs.rdoproject.org/2017/11/anomaly-detection-in-ci-logs/
  * [logreduce](https://softwarefactory-project.io/r/#/admin/projects/logreduce)
  * https://github.com/TristanCacqueray/presentation-berlin-log-classify/blob/gh-pages/presentation.md
  * https://www.cio.com/article/2382644/big-data/anomaly-detection-lets-you-find-patterns-in-log-data.html
- cibuglog https://intel-gfx-ci.01.org/cibuglog/

logreduce uses a model to learn successful logs and detect novelties in failed logs:

> Random words are manually removed using regular expression
> Then lines are converted to a matrix of token occurrences (using HashingVectorizer),
> An unsupervised learner implements neighbor searches (using NearestNeighbors).