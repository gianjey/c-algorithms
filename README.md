# C Algorithms

**English** | [Italiano](README.it.md)

## About this repository

This is a fork of [fragglet/c-algorithms](https://github.com/fragglet/c-algorithms), the C Algorithms library written by Simon Howard (see `AUTHORS` and `COPYING`). It is a collection of common data structures and algorithms for C projects, released under the ISC license (copyright 2005-2008 Simon Howard). The original, short introduction is in the [`README`](README) file, which is left as it is; `configure.ac` states version 1.2.0 and [`NEWS`](NEWS) lists the changes of each release.

What the repository contains:

- `src/`: the library, 19 `.c` files with their headers plus `libcalg.h`, which includes them all. All the data structures store `void` pointers.
  - Collections: `arraylist` (automatically resizing array), `sortedarray` (automatically sorted and resizing array), `list` (doubly linked list), `slist` (singly linked list), `queue` (double-ended queue), `set`, `bloom-filter`.
  - Mappings: `hash-table`, `trie` (string keys).
  - Balanced binary search trees: `avl-tree`, `rb-tree` (red-black tree).
  - Heaps: `binary-heap`, `binomial-heap`.
  - Helper functions to compare and to hash integers, strings and pointers: `compare-int`, `compare-string`, `compare-pointer`, `hash-int`, `hash-string`, `hash-pointer`.
- `test/`: the test suite, 16 `test-*.c` programs (one per data structure, plus the comparison functions, the hash functions and the allocation checker), a small test framework (`framework.c`), a wrapper around memory allocation used to check for leaks and to simulate out-of-memory conditions (`alloc-testing.c`), a C++ compilation test (`test-cpp.cpp`) and a wrapper script for valgrind.
- `doc/`: the Doxygen configuration and `intro.h`, the main page of the generated documentation.
- `tools/`: a maintenance script (`smart-indent`).
- Build files for the GNU autotools: `autogen.sh`, `configure.ac`, the `Makefile.am` files and `libcalg-1.0.pc.in` for pkg-config. The library is built as `libcalg`.
- `.travis.yml` and `.github/CONTRIBUTING.md` from the original project.

Build, as the repository files describe it: `./autogen.sh` runs the autotools and then `./configure`; `make` builds the library and `make check` runs the tests. `configure` accepts `--enable-coverage` (gcc only; `src/gencov` then produces the gcov report) and `--enable-valgrind` (runs the tests under valgrind).

Build check (29 December 2026, on Windows with MinGW gcc and g++ 15.2). The autotools were not available, so the sources were compiled directly with `gcc`, without `configure`. The 19 library sources compile, both normally and with `-DALLOC_TESTING` as the test build requires; the 16 C test programs and `test-cpp.cpp` build, and all 17 run to the end with exit status 0. The autotools build itself (`autogen.sh`, `configure`, `make check`), the coverage and valgrind options and the Doxygen documentation were not tried.

The 17 test programs print nothing when they succeed, so the picture shows them run one after the other from the shell (30 December 2026, the executables of the check above):

<img src="images/test-suite.png" alt="The 17 test programs of the library run in a loop: each one ends with PASS" width="520">

A short example of how the library is used, written for this page (it is not a file of the repository): it counts the occurrences of some words with a `HashTable` and prints them in alphabetical order with an `ArrayList`.

```c
#include <stdio.h>
#include "arraylist.h"
#include "hash-table.h"
#include "hash-string.h"
#include "compare-string.h"

int main(void)
{
    static char *words[] = { "pear", "apple", "fig", "apple", "pear", "apple" };
    static int counts[6];
    HashTable *table = hash_table_new(string_hash, string_equal);
    ArrayList *seen = arraylist_new(0);
    unsigned int i;

    /* count how many times each word occurs */
    for (i = 0; i < 6; ++i) {
        int *n = hash_table_lookup(table, words[i]);
        if (n == HASH_TABLE_NULL) {
            n = &counts[seen->length];
            hash_table_insert(table, words[i], n);
            arraylist_append(seen, words[i]);
        }
        ++*n;
    }

    /* print the distinct words in alphabetical order */
    arraylist_sort(seen, (ArrayListCompareFunc) string_compare);
    for (i = 0; i < seen->length; ++i) {
        int *n = hash_table_lookup(table, seen->data[i]);
        printf("%-6s %d\n", (char *) seen->data[i], *n);
    }

    arraylist_free(seen);
    hash_table_free(table);
    return 0;
}
```

Compiled together with the four library sources it uses (`gcc -Wall -Isrc example.c src/arraylist.c src/hash-table.c src/hash-string.c src/compare-string.c`), it prints:

```
apple  3
fig    1
pear   2
```
