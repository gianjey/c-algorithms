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

Il README originale, in inglese, è il file [`README`](README).
