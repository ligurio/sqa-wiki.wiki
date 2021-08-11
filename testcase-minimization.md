# How to reduce C/C++ code to reproduce bug with library

creduce https://github.com/csmith-project/creduce не умеет собирать код с зависимостями. ему нужен самодостаточный файл.

--------

- creduce для множества файлов
- усечение файлов для антивируса
- усечение тесткейса для снифера сетевого

--------

- учесение makefile https://github.com/brushtechnology/fabricate/wiki/HowItWorks
- https://www.sqlite.org/amalgamation.html
- https://github.com/rindeal/Amalgamate
- https://github.com/vinniefalco/Amalgamate
- https://github.com/edlund/amalgamate
- `CIL` https://github.com/cil-project/cil/blob/develop/README.md
- `CIL` https://people.eecs.berkeley.edu/~necula/cil/merger.html
- https://www.npmjs.com/package/codingame-cpp-merge
- https://github.com/dwd31415/single-c-file
- http://tigress.cs.arizona.edu/usage.html
- https://en.wikipedia.org/wiki/Delta_debugging
- https://github.com/fitzgen/preduce
- https://www.mikeash.com/pyblog/friday-qa-2018-06-29-debugging-with-c-reduce.html
