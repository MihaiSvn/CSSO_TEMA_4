# AI_USAGE — Tema 4 — Savin Mihai-Alexandru (3B3) · Zaharia Octavian (grupa 3B3 · 3E3)

## Unelte
Claude (Anthropic), în interfața de chat.

## Pentru ce l-am folosit
- **Planificare:** citirea enunțului și a modulelor 4A/4B, explicarea cerințelor (ring, semafoare `empty`/`full`, mutex, de ce
  semaforul se ia înaintea mutexului, de ce o zi se încheie după tabel și nu după notificări, de ce așteptarea cu semafoare nu este
  busy waiting) și împărțirea temei în două părți paralele.
- **Cod:** prima versiune a coordonatorului, a workerului și a bibliotecii comune (nume de obiecte, Collatz cu overflow, log,
  parsarea și scrierea fișierelor), scrisă în C, apoi comentată în detaliu ca să o putem explica.
- **Explicații ale codului:** descrieri pas cu pas ale coordonatorului și ale workerului, pentru oral.
- **`README.md` și `AI_USAGE.md`:** structura și redactarea, pornind de la cele de la Tema 3.

## Cum am verificat
- Am compilat și rulat pe Windows. Pe datele publice, `day_01_results.tsv` și `summary.tsv` (coloanele `jobs`, `invalid`,
  `sum_max_steps`, `overflows`, pentru toate cele 5 zile) coincid cu `expected/`; am citit `log.txt` (primul eveniment,
  ultimul, ordinea zilelor, cele 3 `INVALID_LINE` din ziua 3).
- Am testat separat funcția Collatz pe ziua 1 față de rezultatele așteptate.
- `python check_t4.py`: [COMPLETEAZĂ: X/X]. Teste manuale (Ctrl+C, worker omorât, sesiune existentă, GUI): [COMPLETEAZĂ].
- Experiment E1: [COMPLETEAZĂ: `check_experiments.py T4`, și ce am comparat cu predicția].

## Greșeli găsite și corectate
1. **`EXPERIMENTS.md` generat de script:** `run_experiments.py` scria predicția și explicația ca text fix, iar acestea contraziceau
   măsurătorile (de exemplu „capacitatea 16 bate capacitatea 1" când tabelul arăta contrariul; „logarea încetinește de 10–50 de
   ori" când măsurătorile arătau aproape nicio diferență). [COMPLETEAZĂ: cum am corectat — explicația rescrisă manual pe baza
   rezultatelor, cu menționarea momentului în care a fost scrisă predicția.]
2. **Proiectul Visual Studio nu era la zi:** `.vcxproj` nu includea `t4_engine.cpp` și `t4_gui.cpp`, iar `CSSO_Tema_4.cpp` era un
   `Hello World`. Compilarea se face cu `build.bat`.
3. **GUI, închiderea în timpul lucrului:** bucla `PeekMessage` + `Sleep(20)` din `WM_CLOSE` este sleep-polling.