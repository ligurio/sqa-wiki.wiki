# Портируемость

- [binfmt_misc](https://www.kernel.org/doc/Documentation/admin-guide/binfmt-misc.rst)
- QEMU
- Запуск ядра ОС в пространстве пользователя:
 - [User-Mode Linux](http://user-mode-linux.sourceforge.net/)
 - [RUMP](https://www.netbsd.org/gallery/presentations/justin/2015_AsiaBSDCon/justincormack-abc2015.pdf), [RUMP Kernel Book](http://www.fixup.fi/misc/rumpkernel-book/)

**Rent Hardware**

|  CPU     | URL              | Price  |
|----------|:----------------:|-------:|
| Baikal   | https://baik.al/ | Free 
| Cavium   | https://www.packet.net/bare-metal/servers/ | 0.07-2$ USD
| ARM      | https://www.packet.net/bare-metal/servers/ |  -
| Power    | https://www.ibm.com/cloud/bare-metal-servers/power | -
| Scaleway | https://www.scaleway.com/baremetal-cloud-servers/  | -
| MIPS     | https://cloud.oracle.com/tryit?intcmp=ocom-cloud   | -

Также см. https://github.com/sanxiyn/blog/blob/master/posts/2019-11-12.md

# Двоичная совместимость

- [ABI Compliance Checker](https://github.com/lvc/abi-compliance-checker) — a tool for checking backward binary and source-level compatibility of a C/C++ software library
- [ABI Dumper](https://github.com/lvc/abi-dumper) - a tool to dump ABI of an ELF object containing DWARF debug info
- icheck - C interface ABI/API checker
- BCS - The Symbian binary compatibility suite
- [shlib-compat](https://github.com/glk/shlib-compat) - ABI compatibility checker that uses DWARF debug info
- qbic - A tool to check for binary incompatibilities in Qt4 Toolkit
- [libabigail](https://sourceware.org/libabigail/apidoc/index.html) - A C++ library for ABI analysis
- chkshlib, cmpdylib, cmpshlib - Tools to compare binary symbols
- [abicheck](http://abicheck.sourceforge.net/abicheck.html)
- https://github.com/MattPD/cpplinks/blob/master/interoperability.portability.md#abi

### Stress

* [sysutils/stress](http://ports.su/sysutils/stress)
* [sysutils/torture](http://ports.su/sysutils/torture)
* [sysutils/fsstress](http://ports.su/sysutils/fsstress)
* [sysutils/iogen](http://ports.su/sysutils/iogen)
* [xenocara/app/x11perf](http://cvsweb.openbsd.org/cgi-bin/cvsweb/xenocara/app/x11perf/)
* [fstorture](https://github.com/macosforge/fstools/tree/master/src/fstorture)
* [benchmark](https://github.com/google/benchmark)
* [entropy](http://www.fourmilab.ch/random/)
* [dieharder](http://www.phy.duke.edu/~rgb/General/dieharder.php) - [WIP port](http://openbsd-archive.7691.n7.nabble.com/NEW-math-dieharder-td148495.html)
* [hackbench](https://people.redhat.com/mingo/cfs-scheduler/tools/hackbench.c)
* [misc/vttest](http://ports.su/misc/vttest)
* [security/isic](http://ports.su/security/isic)
* [sysutils/memtester](http://ports.su/sysutils/memtester)
* [sysutils/memtest86+](http://ports.su/sysutils/memtest86+)
* [x11/rendercheck](http://ports.su/x11/rendercheck)
* [www/slowhttptest](http://ports.su/www/slowhttptest)
* [nfstest](http://wiki.linux-nfs.org/wiki/index.php/NFStest) - sysutils/nfstest
* [NFSometer](http://linux-nfs.org/wiki/index.php/NFSometer)
* [stress2](https://people.freebsd.org/~pho/stress/) - sysutils/stress2
* [dEQP](https://android.googlesource.com/platform/external/deqp/) - DrawElements Quality Program ([FOSDEM](https://archive.fosdem.org/2015/schedule/event/gl_testing/attachments/slides/670/export/events/attachments/gl_testing/slides/670/slides.pdf))
* http://pracrand.sourceforge.net/
* [File System Stress Testing Framework](http://code.google.com/p/file-system-stress-testing-framework/)
* [blktests](https://github.com/osandov/blktests)
* [ffsb](http://sourceforge.net/projects/ffsb/)
* [smtpscript](https://github.com/poolpOrg/smtpscript)
* [dnsblast](https://github.com/jedisct1/dnsblast)
* dnsperf https://github.com/DNS-OARC/dnsperf
* [charybdefs](https://github.com/scylladb/charybdefs)

--------

* `Почта` postal <https://doc.coker.com.au/projects/postal/>
* `Почта` postmark <https://koala.cs.pub.ro/redmine/attachments/download/605/Katcher97-postmark-netapp-tr3022.pdf>
* `Firewall` https://github.com/regit/opensvp
* `GUI` https://git.yoctoproject.org/cgit.cgi/matchbox-tests/ ```Xnee```
* `Crypto` https://github.com/jedisct1/supercop
* `Database` pgbench

### Hardware

- `CPU` https://github.com/cirosantilli/dhrystone
- `Video` [glean](http://glean.sourceforge.net/run.html)
- `Video` [intel-gpu-tools](https://cgit.freedesktop.org/xorg/app/intel-gpu-tools/)
- `Video` [graphics/piglit](http://ports.su/graphics/piglit)
* `Video` SpecView <https://www.spec.org/gwpg/downloadindex.html>
* `Video` intel-gpu-testsuite <https://github.com/freedesktop/xorg-intel-gpu-tools>
* `Video` qtperf https://github.com/shuttie/qtperf
* `Video` qgears https://zrusin.blogspot.com/2008/08/fast-graphics.html
* `Video` gtkperf http://gtkperf.sourceforge.net/
- `Video` [cairogears](https://github.com/bonzini/glitz/tree/master/examples/cairogears)
* `Video` https://github.com/jar/c-ray-1.1-coprthr2>
* `Video` c-ray https://github.com/jar/c-ray-1.1-coprthr2
* `Video` smallpt
  - https://github.com/matt77hias/smallpt
  - http://www.kevinbeason.com/smallpt/
* `Video` Windows: `dxdiag.exe`
* `Video` Linux: `glxgears`
- `Filesystem` https://github.com/gkostka/lwext4/tree/master/fs_test
- `Filesystem` [crashmonkey](https://github.com/utsaslab/crashmonkey)
- `Filesystem` [XFS tests](http://git.kernel.org/cgit/fs/xfs/xfstests-dev.git)
- `Filesystem` https://github.com/tytso/xfstests-bld
- `Filesystem` [fsx](https://web.archive.org/web/20171021112723/http://codemonkey.org.uk/projects/fsx/)
- `Filesystem` https://github.com/ARMmbed/littlefs/tree/master/tests
- `Filesystem` [fio](http://git.kernel.dk/?p=fio.git)
- `Filesystem` https://github.com/billziss-gh/winfsp/tree/master/tst/winfsp-tests
- `Network` [nemesis](https://github.com/troglobit/nemesis) - a command-line network packet crafting and injection utility 
- `Network` isic
- `Network` [trex](https://trex-tgn.cisco.com/)
- `Network` iperf, netperf or [nuttcp, mz](https://twitter.com/webernetz/status/1052101269505155072?s=03)
- `Network` [mininet](http://mininet.org/) - эмуляция компьютерной сети, например для тестирования сложных сетевых протоколов, [simnet](https://www.mail-archive.com/opensolaris-arc@mail.opensolaris.org/msg09920.html)
- `Network` https://github.com/mtcp-stack/mtcp
- `Network` http://dunkels.com/adam/twip.html
- `Network` http://git.savannah.nongnu.org/cgit/lwip.git/tree/test
- `USB` TTCN: https://git.osmocom.org/titan.TestPorts.USB/about/
- `USB` [MUTT](https://docs.microsoft.com/en-us/windows-hardware/drivers/usbcon/microsoft-usb-test-tool--mutt--devices) (https://docs.microsoft.com/en-us/windows-hardware/drivers/usbcon/usb-driver-testing-guide)
- "USB Reverse Engineering: Down the rabbit hole"
- `USB` [Facedancer](https://github.com/usb-tools/Facedancer)
  - [umap documentation](https://github.com/nccgroup/umap/wiki/umap-documentation)
- `USB` [EZUSB](http://www.linux-usb.org/ezusb/)
- `USB` NGW100
- `USB` [Tomu](https://tomu.im/) (see [tomu-samples](https://github.com/im-tomu/tomu-samples))
- `USB` "Massive Scale USB Device Driver Fuzz WITHOUT device": [slides](https://2018.zeronights.ru/wp-content/uploads/materials/11-Massive-Scale-USB-Device-Driver-Fuzz-WITHOUT-device.pdf), [video](https://www.youtube.com/watch?reload=9&v=7F4yDAHoPgs&feature=youtu.be)
- `ACPI` https://wiki.ubuntu.com/FirmwareTestSuite
* `Батарея` https://01.org/powertop/
* `Батарея` `powercfg.exe -energy`
* `Батарея` Win: [BatteryEater](http://www.batteryeater.com/)
* `Батарея` BLTK <https://www.systutorials.com/docs/linux/man/1-bltk/>

### Conformance Tests (System Libraries and Interfaces)

- `TCP` [packetdrill](https://github.com/google/packetdrill):
- `TCP` TTCN-3 and [intel/net-test-suites](https://github.com/intel/net-test-
suites), [zephyrproject-rtos/net-tools](https://github.com/zephyrproject-rtos/net-tools), echo server - https://github.com/zephyrproject-rtos/zephyr/tree/master/samples/net/sockets/echo_server/src
- `POSIX Conformance` https://github.com/mpieuchot/libpthread-regress
- `POSIX Conformance` [modernish](https://github.com/modernish/modernish) - Library for writing robust, portable, readable, and powerful programs for POSIX-based shells and utilities.
- `POSIX Conformance`  https://sortix.org/os-test/
- `POSIX Conformance`  ~~[Open Posix Tests](http://posixtest.sourceforge.net/)~~
- `POSIX Conformance` [POSIX regex](https://wiki.haskell.org/Regex_Posix), [re_bench](https://github.com/vstakhov/re_bench)
- `POSIX Conformance` [PCTS:151-2, POSIX Test Suite](https://www.itl.nist.gov/div897/ctg/posix_form.htm)
- `POSIX Conformance` [https://git.musl-libc.org/cgit/libc-testsuite/](https://git.musl-libc.org/cgit/libc-testsuite/)
- `POSIX Conformance` [https://github.com/linux-test-project/ltp/tree/master/testcases/open_posix_testsuite/conformance/interfaces](https://github.com/linux-test-project/ltp/tree/master/testcases/open_posix_testsuite/conformance/interfaces)
- `POSIX Conformance` Using a model-based test generator to test for standard conformance (10 vs 12 person months)
- `POSIX Conformance` https://github.com/daanx/mimalloc-bench
- [mimalloc tests](https://github.com/microsoft/mimalloc/tree/master/test)

### Testing of operating systems

* `Android` [cs.android.com](https://cs.android.com/android/platform/superproject/+/master:kernel/tests/net/test/multinetwork_test.py)
* `ZephyrOS` [github.com/zephyrproject-rtos/zephyr-testing](https://github.com/zephyrproject-rtos/zephyr-testing/tree/master/tests/kernel/)
* `SEL4` https://github.com/seL4/sel4test/blob/master/apps/sel4test-tests/
* `OpenBSD` https://github.com/ligurio/openbsd-tests/wiki
* `FreeBSD` [QA community](https://wiki.freebsd.org/TestSuite)
* `FreeBSD` regression tests: [tools/regression](https://svnweb.freebsd.org/base/head/tools/regression/), [tests](https://svnweb.freebsd.org/base/head/tests/)
* `FreeBSD` [FreeBSD Test Cluster Automation](https://www.youtube.com/watch?v=FXE9zMVmU1o) -- Kamil Czekirda
* `NetBSD` regression tests: [src/regress](http://cvsweb.netbsd.org/bsdweb.cgi/src/tests/?only_with_tag=MAIN#dirlist)
* `DragonFlyBSD` regression tests: [tools/regression](https://gitweb.dragonflybsd.org/dragonfly.git/tree/HEAD:/tools/regression) and [test](https://github.com/DragonFlyBSD/DragonFlyBSD/tree/master/test)
* `Android` network regression tests: https://android.googlesource.com/kernel/tests/+/sdk-release/net/
* `ChromeOS` [GTAC 2015: Chrome OS Test Automation Lab](https://www.youtube.com/watch?v=08CyrK2d1t0)
* `ChromeOS` https://chromium.googlesource.com/chromiumos/third_party/autotest/+/master/client/tests/
* `Solaris` regression tests: https://bitbucket.org/illumos/illumos-stc
* `Linux` [Putting LTP to test—Validating both the Linux kernel and Test-cases](https://www.kernel.org/doc/ols/2009/ols2009-pages-209-220.pdf)
* `Linux` [Building a Robust Linux kernel piggybacking The Linux Test Project](https://www.kernel.org/doc/ols/2008/ols2008v2-pages-91-100.pdf)
* `Linux` https://launchpad.net/qa-regression-testing