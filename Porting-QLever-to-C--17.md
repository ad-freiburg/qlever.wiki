There currently is an ongoing project to make QLever compliant with C++-17 (in particular with GCC versions starting at 8.3). This page tracks the progress and substeps of the endeavor.

## Replacing `<ranges>`
* The [range-v3](https://github.com/ericniebler/range-v3) library has been integrated into qlever.
* In the file `src/backports/algorithm.h` (includable via `#include "backports/algorithm.h`) we have implemented the namespaces `ql::ranges` and `ql::views`. These have to be used instead of `std::ranges` and `std::views`.
* `ql::views` / `ql::ranges` can be configured at compile time to internally either use C++20 `<ranges>` or `range-v3` (via the CMake option) `-DUSE_CPP_17_BACKPORTS=ON/OFF`.
* Most of the uses of `std::ranges/std::views` are already replaced in the current master, only a few remaining (see [this PR](https://github.com/ad-freiburg/qlever/pull/1667/).
* There is a CI check on `GitHub actions` that automatcially checks that QLever can be compiled with the above cmake options set to `ON`.
#### Caveats and oddities when using `range-v3`
This subsection documents aspects, in which `range-v3` is not a simple drop-in replacement for `std::ranges` as well as the workarounds that currently should be used. The longterm solution would be to patch `range-v3`, but that is currently out of scope.
* `unique` has a different interface: `range-v3::unique` returns an iterator, whereas `std::ranges::unique` returns a `std::ranges::subrange`. Current workaround: Simply use `std::unique(something.begin(), something.end())`.
*  `<range-v3>` uses a strongly typed signed integer as the `difference_type` of the implemented ranges, which cannot be directly converted to unsigned integers. This currently prevents the rewrite of the two `std::views::iota` in `test/ThreadSafeQueueTest.cpp`. The short-term workaround here is to explicitly setup a `std::vector` instead of the `views::iota` (it is only a test context, the memory overhead is negligible).
#### Deliverables for the next step
* Write a small standalone test program that uses the `range-v3` library and verify that (in C++-17-mode) this library in principle works on GCC 8.3.
* Replace the remaining occurences of range algorithms and views (all functions and types in the namespace `std::ranges/std::views`.)
* Do **not** replace the usage of range concepts (`std::ranges::range`, `std::ranges::forward_ranges` etc.), because they additionally require the rewriting of the surrounding concept techniques.
