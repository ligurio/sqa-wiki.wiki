### Books

- https://www.debuggingbook.org/

### Algorithms and Implementations

- https://github.com/DRMacIver/shrinkray
- [preduce](https://github.com/fitzgen/preduce). Language-agnostic.
- [C-Reduce](http://embed.cs.utah.edu/creduce/), according to [comparison](https://blog.regehr.org/extra_files/creduce21.png) C-Reduce is significantly better than Delta
- C-Vise https://github.com/marxin/cvise
- Delta-Debugging algorithm, see paper *Simplifying Failure-Inducing Input*, Ralf Hildebrandt and Andreas Zeller, 2000. Implementations:
  - https://www.st.cs.uni-saarland.de/dd/
  - Python (reference implementation) https://www.st.cs.uni-saarland.de/dd/DD.py
  - Python https://github.com/br0ns/ddmin
  - Python [picire](https://github.com/renatahodovan/picire) - Parallel Delta Debugging Framework
  - Python https://github.com/MarkusTeufelberger/afl-ddmin-mod/blob/master/afl-ddmin-mod.py
  - Perl https://github.com/mpflanzer/delta/blob/master/delta
  - JS https://github.com/wala/jsdelta
  - https://en.wikipedia.org/wiki/Delta_debugging#Software
  - https://github.com/MarkusTeufelberger/afl-ddmin-mod
- halfempty https://github.com/googleprojectzero/halfempty
- DustMite https://dlang.org/blog/2020/04/13/dustmite-the-general-purpose-data-reduction-tool/
- [afl-tmin](https://github.com/google/AFL/blob/master/afl-tmin.c), [description](https://github.com/google/AFL/blob/61037103ae3722c8060ff7082994836a794f978e/docs/technical_details.txt#L281-L313)
- [lithium](https://github.com/MozillaSecurity/lithium/) (testcase reduction algorithm is a modified version of the "ddmin" algorithm in Andreas Zeller's paper, Simplifying and Isolating Failure-Inducing Input)
- [picipreny](https://github.com/renatahodovan/picireny) - Hierarchical Delta Debugging Framework.
- [perses](https://github.com/uw-pluverse/perses) - language-agnostic program reducer using ANTLR grammar.
- (without implementation) Generalized Tree Reduction (GTR), Jibesh Patra Satia Herfert and Michael Pradel -- Automatically Reducing
Tree-Structured Test Inputs.
- (without implementation) "ORBS: language-independent program slicing"

![image](https://user-images.githubusercontent.com/1151557/177765418-538d1e40-2fbd-4d85-9ea4-98c4a7fdcf1d.png)

### C/C++ amalgamation 

- https://github.com/rindeal/Amalgamate
- https://github.com/vinniefalco/Amalgamate
- https://github.com/edlund/amalgamate
- https://www.mikeash.com/pyblog/friday-qa-2018-06-29-debugging-with-c-reduce.html