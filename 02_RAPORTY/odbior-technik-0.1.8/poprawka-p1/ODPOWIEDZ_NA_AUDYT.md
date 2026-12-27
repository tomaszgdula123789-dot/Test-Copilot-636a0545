# Odpowiedź na audyt Doroty AI — KOP-TECH-01 Technik 0.1.8 → 0.1.8-p1

Status: **DONE (ETAP)**. Nie READY-FOR-ASUS: poprawka wymaga niezależnego odbioru. ASUS nie był uruchamiany.
Paczka: `KOP-TECH-01_Technik_v0.1.8-p1.zip`, SHA-256 `179ff8d57b2e631d406ea4d705370a56869cabdd035b7e295cffa4c25d7979a7` (`SHA256SUMS.txt`).
Paczka 0.1.8 (audytowana) pozostaje bez zmian: SHA-256 `b1f2a6e47d3f331a4203c09c5fe6edc86269ced43c813389c24a340f5bc31c46`.

## Punkty z audytu
| # | Ustalenie Doroty | Odpowiedź | Dowód |
|---|---|---|---|
| 1 | Walidator przyjmuje pusty `czasy_s` | Naprawione: niepusty słownik, klucze z {import, dziennik, uslugi, procesy}, wartości 0–50 s (`kod.py` `typy_wyniku_ok`, `technik.sprawdz_wynik_diagnozy`) | `test_regresja_018.PomiaryCzasu` |
| 2 | Przyjmuje nieprawidłowe wartości pomiarów | Naprawione: bool, tekst, `None`, ujemne, >50, `NaN`, `inf`, nieznane klucze odrzucane | `test_zle_wartosci_czasow_odrzucone` |
| 3 | `powershell_s` 99 s przechodzi | Naprawione: `powershell_s` wymagane na Windows i w 0–50 s (timeout). 99 s → BLOCKED. Osobno kryterium odbioru 10 s w `sprawdz_zaliczenia_proby` (instalator 3/4 i `ZADANIE_TESTOWE`) | `test_powershell_s_99_odrzucone_jako_niemozliwe`, `test_proba_wymaga_ponizej_10_s` |
| 4 | Procedura Windows opisuje 0.1.7 | Zaktualizowano `PROBA_WINDOWS.md` (stan 0.1.8-p1, kryterium 10 s, wariant A przed B) | `README.md` sekcja „Zmiany w 0.1.8-p1” |
| 5 | Subagenci nie zostali użyci | Nie użyto. Zadanie było sekwencyjne i małe, bez realnej potrzeby równoległej. Niezależnym kontrolerem jest odbiór Doroty; nie uruchamiałem recenzenta-agenta. | — |
| 6 | Manifest 25/25 (Dorota) | Zgodne: manifest 0.1.8 ma 25 wpisów. Wcześniej w moich dokumentach błędnie napisałem 26. Poprawiono. | `dowody/manifest_0.1.8_verify.log` |
| 7 | Identyczność GitHub i Drive potwierdzona | **Nie mogę tego potwierdzić.** Repo `Test-Copilot-636a0545` nie zawiera kodu TECHNIK (tylko `test-copilot.txt` i `.vscode/launch.json`). Proszę wskazać ścieżkę lub commit z paczką na GitHub. | — |

## Zmiany względem 0.1.8 (diff)
Dotyczą wyłącznie walidacji pomiarów, instalatora/ZADANIE_TESTOWE (użycie nowej funkcji), sumy `WBUDOWANE` (po zmianie `kod.py`), fixture w testach 017/018 i nowych testów, README i PROBA_WINDOWS. Pełny diff: `dowody/diff_0.1.8_vs_0.1.8-p1.txt`.

Uwaga do fixture: w `test_regresja_017.py` pusty `czasy_s` i w obu plikach brak `powershell_s` były wartościami „dobrymi” w fixture. Teraz są realne wartości (`{"import": 0.1}`, `powershell_s: 1.5`). Asercje nie zostały osłabione; to wymaga przeglądu.

## Testy (Linux, Python 3.13.18, czysty rozpakowany zip)
| Plik | Wynik | Kod |
|---|---|---|
| test_technik | 72/72 | 0 |
| test_regresja_017 | 15/15 | 0 |
| test_regresja_018 | 19/19 (11 starych + 8 nowych) | 0 |
| test_diagnoza_srodowisko | 3/3 | 0 |
| **Razem** | **109** | — |

Mutacja: nowe testy uruchomione na starym kodzie 0.1.8 dają 18 FAIL i 2 ERROR (`dowody/mutacja_nowe_testy_na_starym_kodzie_018.log`), czyli wykrywają opisane luki.

## NIEZWERYFIKOWANE
- Windows/ASUS: nic nie uruchomiono.
- Zgodność z GitHub: patrz punkt 7.
- Brak niezależnego audytu poprawki: wymagany odbiór Doroty.
