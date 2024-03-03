Support for alternative build methods, such as cmake; is not supported by documentation,
but using it in different kinds of build processes is not difficult due to it's nature
of only needing 1 header and 1 implementation.

Library is relatively easy to import in your own projects by adding it as a sub-module
to directory json and using following variables:
 - CXX (compiler)
 - CXXFLAGS (at least `-std=c++17`)
 - INCLUDES

Then you only need to `include json/Makefile.inc` in your project and link with `$(JSON_OBJS)`.
You can also change sub-module directory, if before including _json/Makefile.inc_ you set
variable `JSON_DIR` to directory where you added it as sub-module. Check [Makefile](../blob/main/Makefile) for
example.