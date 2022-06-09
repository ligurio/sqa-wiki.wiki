# Testcase minimization

### C/C++

- C-Reduce http://embed.cs.utah.edu/creduce/, comparison [Delta vs C-Reduce](https://blog.regehr.org/extra_files/creduce21.png).
- https://github.com/fitzgen/preduce

### Any data

- Delta-Debugging algorithm, see paper *Simplifying Failure-Inducing Input*, Ralf Hildebrandt and Andreas Zeller, 2000
  - Python https://github.com/br0ns/ddmin
  - https://en.wikipedia.org/wiki/Delta_debugging#Software
- halfempty https://github.com/googleprojectzero/halfempty
- DustMite https://dlang.org/blog/2020/04/13/dustmite-the-general-purpose-data-reduction-tool/

### C/C++ amalgamation 

- https://github.com/rindeal/Amalgamate
- https://github.com/vinniefalco/Amalgamate
- https://github.com/edlund/amalgamate
- https://www.mikeash.com/pyblog/friday-qa-2018-06-29-debugging-with-c-reduce.html