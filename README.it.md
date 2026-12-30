# C Algorithms

[English](README.md) | **Italiano**

## Informazioni su questo repository

Questo è un fork di [fragglet/c-algorithms](https://github.com/fragglet/c-algorithms), la libreria C Algorithms scritta da Simon Howard (vedi `AUTHORS` e `COPYING`). È una raccolta di strutture dati e algoritmi di uso comune per progetti in C, rilasciata con licenza ISC (copyright 2005-2008 Simon Howard). La breve introduzione originale è nel file [`README`](README), lasciato così com'è; `configure.ac` indica la versione 1.2.0 e [`NEWS`](NEWS) elenca le modifiche di ogni versione.

Cosa contiene il repository:

- `src/`: la libreria, 19 file `.c` con i relativi header più `libcalg.h`, che li include tutti. Tutte le strutture dati memorizzano puntatori `void`.
  - Collezioni: `arraylist` (array che si ridimensiona da solo), `sortedarray` (array ordinato che si ridimensiona da solo), `list` (lista doppiamente concatenata), `slist` (lista semplicemente concatenata), `queue` (coda a doppia estremità), `set`, `bloom-filter`.
  - Mappe: `hash-table`, `trie` (chiavi di tipo stringa).
  - Alberi binari di ricerca bilanciati: `avl-tree`, `rb-tree` (albero rosso-nero).
  - Heap: `binary-heap`, `binomial-heap`.
  - Funzioni di supporto per confrontare e per calcolare l'hash di interi, stringhe e puntatori: `compare-int`, `compare-string`, `compare-pointer`, `hash-int`, `hash-string`, `hash-pointer`.
- `test/`: la suite di test, 16 programmi `test-*.c` (uno per struttura dati, più le funzioni di confronto, le funzioni di hash e il controllo delle allocazioni), un piccolo framework di test (`framework.c`), un wrapper dell'allocazione di memoria usato per rilevare i memory leak e simulare l'esaurimento della memoria (`alloc-testing.c`), un test di compilazione in C++ (`test-cpp.cpp`) e uno script wrapper per valgrind.
- `doc/`: la configurazione di Doxygen e `intro.h`, la pagina principale della documentazione generata.
- `tools/`: uno script di manutenzione (`smart-indent`).
- File di build per i GNU autotools: `autogen.sh`, `configure.ac`, i file `Makefile.am` e `libcalg-1.0.pc.in` per pkg-config. La libreria viene compilata come `libcalg`.
- `.travis.yml` e `.github/CONTRIBUTING.md` del progetto originale.

Compilazione, come la descrivono i file del repository: `./autogen.sh` esegue gli autotools e poi `./configure`; `make` compila la libreria e `make check` esegue i test. `configure` accetta `--enable-coverage` (solo con gcc; `src/gencov` produce poi il report di gcov) e `--enable-valgrind` (esegue i test sotto valgrind).

Verifica di compilazione (29 dicembre 2026, su Windows con MinGW gcc e g++ 15.2). Gli autotools non erano disponibili, quindi i sorgenti sono stati compilati direttamente con `gcc`, senza `configure`. I 19 sorgenti della libreria compilano, sia normalmente sia con `-DALLOC_TESTING` come richiede la build dei test; i 16 programmi di test in C e `test-cpp.cpp` compilano, e tutti e 17 arrivano alla fine con codice di uscita 0. La build con gli autotools (`autogen.sh`, `configure`, `make check`), le opzioni per coverage e valgrind e la documentazione Doxygen non sono state provate.

I 17 programmi di test non stampano nulla quando hanno successo: l'immagine li mostra eseguiti uno dopo l'altro dalla shell (30 dicembre 2026, con gli eseguibili della verifica qui sopra):

<img src="images/test-suite.png" alt="I 17 programmi di test della libreria eseguiti in un ciclo: ognuno termina con PASS" width="520">

Un breve esempio di uso della libreria, scritto per questa pagina (non è un file del repository): conta le occorrenze di alcune parole con una `HashTable` e le stampa in ordine alfabetico con un `ArrayList`.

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

Compilato insieme ai quattro sorgenti della libreria che usa (`gcc -Wall -Isrc example.c src/arraylist.c src/hash-table.c src/hash-string.c src/compare-string.c`), stampa:

```
apple  3
fig    1
pear   2
```

Il README originale, in inglese, è il file [`README`](README).
