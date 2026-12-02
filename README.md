# CSSO — Tema 4: Coadă de joburi interprocese

Autori: Savin Mihai-Alexandru (3B3) · Zaharia Octavian (grupa 3B3 · 3E3)

Un coordonator (`t4_coord.exe`) și K workeri (`t4_worker.exe`, K între 1 și 16) calculează, zi cu zi, pentru fiecare job
`[a, b]` numărul cu cele mai multe pasuri Collatz. Cooperează printr-o coadă circulară (ring) în memorie partajată,
sincronizată cu un mutex și trei semafoare. O zi începe abia după ce toate joburile zilei anterioare sunt gata.

## Compilare

- Visual Studio 2022 sau mai nou, workload „Desktop development with C++", **x64**.
- Cea mai sigură variantă este `build.bat`, din folderul `CSSO_Tema_4\` (caută singur `vcvars64.bat`):

```
build.bat
```

- Echivalent, dintr-un *x64 Native Tools Command Prompt for VS* (un prompt x86 produce executabile pe 32 de biți):

```
cl /W4 /std:c++17 /DUNICODE /D_UNICODE /D_CRT_SECURE_NO_WARNINGS /O2 t4_worker.cpp t4_lib.cpp /Fe:t4_worker.exe /link shell32.lib
cl /W4 /std:c++17 /DUNICODE /D_UNICODE /D_CRT_SECURE_NO_WARNINGS /O2 t4_coord.cpp t4_engine.cpp t4_lib.cpp /Fe:t4_coord.exe /link shell32.lib
cl /W4 /std:c++17 /DUNICODE /D_UNICODE /D_CRT_SECURE_NO_WARNINGS /O2 t4_gui.cpp t4_engine.cpp t4_lib.cpp /Fe:t4_gui.exe /link /SUBSYSTEM:WINDOWS /MANIFEST:EMBED /MANIFESTINPUT:t4_gui.manifest user32.lib gdi32.lib comctl32.lib ole32.lib uuid.lib shell32.lib
```

- Cele trei executabile trebuie să fie în **același director** (coordonatorul pornește `t4_worker.exe` de lângă el).
- Fișierul `.sln`/`.vcxproj` este rămas din generarea proiectului în Visual Studio și **nu** conține toate sursele
  (lipsesc `t4_engine.cpp` și `t4_gui.cpp`); `CSSO_Tema_4.cpp` este un `Hello World` neutilizat. Se compilează cu `build.bat`.

## Rulare

```
t4_coord.exe <days_dir> <num_workers> [--results <dir>] [--session <hex>] [--delay-ms <T>] [--capacity <N>]
t4_coord.exe <dir> <K> --experiment throughput [--capacity <N>] [--log yes|no] [--repetitions <R>] [--results <dir>]
t4_worker.exe <session> <worker_id> <results_dir> [--delay-ms <T>] [--no-job-log]     (pornit de coordonator)
t4_gui.exe                                                                            (varianta cu fereastră)
```

Implicit, rezultatele merg în `C:\Faculty\CSSO\T4\Results` (experimentul: `...\T4\Experiments`). Se creează `day_XX_results.tsv`,
`summary.tsv` și `log.txt`; experimentul adaugă în `experiments.tsv`.

Testare (datele publice din kit):

```
t4_coord.exe <Kit>\T4\days 4
python <Kit>\T4\check_t4.py
python <Kit>\check_experiments.py T4 --md EXPERIMENTS.md
```

| Cod de ieșire | Înțeles |
|---|---|
| 0 | toate zilele procesate |
| 1 | oprit cu Ctrl+C (rezultate parțiale) |
| 2 | argumente invalide, director lipsă sau fără `day_01.tsv` |
| 3 | eroare fatală (obiect deja existent, header corupt, un worker a murit, `WAIT_ABANDONED`) |

## Structura surselor

| Fișier | Rol |
|---|---|
| `t4_common.h` | formatul memoriei partajate și sufixele obiectelor (din kit, același conținut, doar reformatat) |
| `t4_lib.h/.cpp` | nume de obiecte, Collatz cu overflow, log (`log_line`), parsarea `day_XX.tsv`, scrierea fișierelor de ieșire |
| `t4_worker.cpp` | workerul |
| `t4_engine.h/.cpp` | motorul coordonatorului (sesiune, zile, oprire, experiment), folosit de linia de comandă și de GUI |
| `t4_coord.cpp` | linia de comandă a coordonatorului (doar parsarea argumentelor) |
| `t4_gui.cpp`, `t4_gui.manifest` | interfața Win32 (bonus) |
| `run_experiments.py`, `experiment_common.py`, `check_experiments.py` | rularea și verificarea experimentului E1 |
| `EXPERIMENTS.md` | predicția, rezultatele și explicația E1 |

## Formatul memoriei partajate

Regiunea (`T4_AREA`) conține: un **header** de 64 de octeți (`magic`, `version`, `header_size`, `total_size`, `capacity`,
`max_jobs`, contoarele monotone `published` și `consumed`, `current_day`, `job_count`, `initialized`), inelul `ring[16]` cu
joburi de 32 de octeți (`day`, `id`, `index`, `a`, `b`) și tabelul `results[4096]` cu rezultate de 48 de octeți (`state`
FREE/QUEUED/IN_PROGRESS/DONE, `worker`, `worker_pid`, `status`, `n_max`, `max_steps`, `duration_us`). Nu conține pointeri,
iar tipurile au lățime fixă. Poziția de scriere este `published % capacity`, cea de citire `consumed % capacity`
(capacitatea efectivă se citește din header, nu din constantă). Formatul nu diferă de cel din kit.

Obiectele sesiunii (`Local\CSSO_T4_<sesiune>_<sufix>`; sesiunea implicită este PID-ul coordonatorului în hex, 8 cifre):

| Sufix | Obiect | Rol |
|---|---|---|
| `mem` | file mapping | memoria partajată (`INVALID_HANDLE_VALUE`) |
| `mtx` | mutex | protejează toată regiunea |
| `empty` | semafor (N/N) | locuri libere în inel |
| `full` | semafor (0/N) | joburi în inel |
| `done` | semafor (0/max) | notificări „un job s-a terminat" |
| `log` | mutex | protejează `log.txt` |
| `stop` | eveniment manual-reset | oprire |

## Ce este implementat

- **Sesiune și memorie (T4.1):** coordonatorul creează toate obiectele și refuză sesiunea dacă un `Create*` întoarce
  `ERROR_ALREADY_EXISTS` (exit 3); completează header-ul sub mutex înainte să pornească workerii; workerii folosesc doar
  `Open*`, cu drepturi minime (de exemplu `full` doar cu `SYNCHRONIZE`), și validează header-ul sub mutex (altfel exit 3).
- **Coada inel (T4.2):** `empty`, `full` și `mtx`; semaforul se ia întotdeauna înaintea mutexului; calculul se face în afara
  mutexului; fără busy waiting (toate așteptările sunt `WaitForSingleObject/WaitForMultipleObjects`); capacitate 1–16.
- **Rezultate (T4.3):** zilele se procesează strict secvențial; o zi se încheie când toate joburile ei sunt `DONE` în tabel
  (se numără sub mutex, nu notificările); `day_XX_results.tsv` sortat după `id`, `summary.tsv`, overflow raportat ca `OVERFLOW`.
- **Erori și curățenie (T4.4):** liniile invalide sunt ignorate și logate (`INVALID_LINE`); un worker mort este detectat din
  handle-ul lui de proces (în lista de așteptare a coordonatorului) → `WORKER_DEAD`, `STOP`, oprire curată, exit 3;
  `WAIT_ABANDONED` este eroare fatală; toate handle-urile și view-urile se eliberează pe orice cale.
- **Log și Ctrl+C (T4.5):** `log.txt` comun, cu mutexul `log`, ora citită după luarea mutexului, un singur `WriteFile` pe linie;
  handler-ul Ctrl+C doar setează `stop`; workerii ignoră Ctrl+C și se opresc prin `stop`; oprirea așteaptă cel mult 5 s,
  apoi `TerminateProcess` doar pe supraviețuitori (exit 1).
- **Experiment E1:** `--experiment throughput` pornește sesiunea o dată și parcurge zilele de R+1 ori (prima trecere este
  încălzirea); măsoară cu `QueryPerformanceCounter` de la `DAY_START` până când toate joburile sunt `DONE`; scrie în
  `experiments.tsv`, cu numărul de handle-uri înainte și după.
- **GUI (bonus):** `t4_gui.exe` rulează motorul pe un thread separat. Are selector de director (`IFileOpenDialog` cu
  `FOS_PICKFOLDERS`), numărul de workeri, întârzierea, capacitatea, modul experiment, Start/Stop, un ListView pe worker,
  bară de progres, jurnal într-un EDIT multilinie, butonul „Kill Selected Worker", `WM_SIZE` și DPI Per-Monitor.
  Thread-ul motorului comunică cu fereastra prin `PostMessageW` cu mesaje `WM_APP + k`.

## Fluxul programului

**Coordonator.** Validează argumentele (exit 2), verifică `day_01.tsv`, creează sesiunea, completează header-ul, deschide
log-ul, instalează handler-ul Ctrl+C și pornește workerii (`CreateProcessW`, păstrează `hProcess`). Pentru fiecare zi: pregătește
tabelul de rezultate, loghează `DAY_START`, apoi (1) **publică**: așteaptă pe `{stop, workeri, empty}`, iar când e loc pune
jobul în inel, îl marchează `QUEUED` și crește `full`; (2) **așteaptă finalul**: pe `{stop, workeri, done}`, numărând la
fiecare trezire joburile `DONE` din tabel; apoi copiază rezultatele sub mutex, scrie fișierele și loghează `DAY_DONE`.
Oprirea este aceeași pe orice cale: `SetEvent(stop)`, așteptare de 5 s, `TerminateProcess` pe supraviețuitori, `SESSION_END`.

**Worker.** Ignoră Ctrl+C, deschide obiectele, validează header-ul, apoi în buclă: așteaptă pe `{stop, full}` (stop are
prioritate) → sub mutex ia slotul `consumed % capacity`, îl marchează `IN_PROGRESS` și crește `empty` → calculează în afara
mutexului → loghează `JOB_DONE` → sub mutex scrie rezultatul și `DONE` → crește `done`.

## Cine eliberează fiecare resursă

| Resursă | Obținută cu | Eliberată cu | Unde |
|---|---|---|---|
| obiectele sesiunii (7) | `Create*` | `CloseHandle` | coordonator, la oprire (și pe căile de eroare) |
| view-ul memoriei | `MapViewOfFile` | `UnmapViewOfFile` | coordonator și worker, la oprire |
| `hProcess` al unui worker | `CreateProcessW` | `CloseHandle` | coordonator, după oprirea workerilor |
| `hThread` al unui worker | `CreateProcessW` | `CloseHandle` | coordonator, imediat după lansare |
| obiectele deschise de worker | `Open*` | `CloseHandle` | worker, la ieșire |
| fișierul de log | `CreateFileW` | `CloseHandle` | `log_close`, în fiecare proces |

Regula: cine obține resursa o eliberează, pe orice cale de ieșire (în coordonator, toate căile trec prin același punct de curățenie).

## Limitări cunoscute

- Doar x64; nu am testat pe x86 sau ARM64.
- Un worker mort nu este reprogramat: sesiunea se oprește curat (cum cere enunțul).
- Numele sesiunii implicite (PID-ul) este previzibil: un proces rău intenționat poate bloca o rulare, dar obiectul lui nu este folosit niciodată.
- `WAIT_ABANDONED` este tratat ca eroare fatală (nu se încearcă validarea și continuarea).
- **GUI:** la `WM_CLOSE` în timpul lucrului, codul cere oprirea și așteaptă într-o buclă `PeekMessage` + `Sleep(20)` (cel mult 6 s),
  apoi `WaitForSingleObject(thread, 2000)` pe thread-ul interfeței; fereastra rămâne receptivă, dar o variantă mai curată ar fi o
  stare `CLOSING` care distruge fereastra abia la mesajul de final.
- Fișierul `.vcxproj` nu este la zi (vezi „Compilare").
- Predicția din `EXPERIMENTS.md`: [COMPLETEAZĂ — când a fost scrisă și dacă tabelele sunt cele din ultima rulare].

## Teste rulate

- Rulare pe datele publice (5 zile, K = 4): `day_01_results.tsv` și coloanele `jobs`, `invalid`, `sum_max_steps`, `overflows` din
  `summary.tsv` coincid cu cele din `expected/`; ziua 3 raportează 3 linii invalide și un overflow; `log.txt` începe cu
  `SESSION_START` și se termină cu `SESSION_END code=0`. *(Verificat pe prima versiune, în C; [COMPLETEAZĂ: și pe versiunea C++ finală].)*
- `python check_t4.py`: 18/18.