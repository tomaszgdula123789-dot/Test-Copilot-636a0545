# Odpowiedź na wstrzymanie odbioru p1 — KOP-TECH-01 Technik 0.1.8-p2

Status: **DONE (ETAP)**. Nie READY-FOR-ASUS: wymagany niezależny odbiór p2. ASUS nie był uruchamiany.
Paczka: `KOP-TECH-01_Technik_v0.1.8-p2.zip`, SHA-256 `de153aa968f5513d6728b54c81f42b93315b2c7e158590dd7b938f094750714b`.
Poprzednie paczki bez zmian: 0.1.8 `b1f2a6e4…` (oryginał), 0.1.8-p1 `179ff8d5…` (wstrzymana).

## Braki z odbioru p1 i poprawki
| # | Ustalenie | Poprawka | Dowód |
|---|---|---|---|
| 1 | Niekompletny zestaw pomiarów przechodzi | `czasy_s` musi mieć dokładnie klucze import, dziennik, uslugi, procesy (`technik.sprawdz_czasy`, `kod.py` `typy_wyniku_ok`) | `SpojnoscPomiarow.test_niekompletny_zestaw_odrzucony` (p1: FAIL) |
| 2 | Sprzeczne pomiary (49 s etapów, 1,5 s łącznie) dają PASS | Czasy są skumulowane od startu skryptu, więc muszą być niemalejące i `procesy` ≤ `powershell_s` + 0,05 s | `test_sprzeczne_pomiary_odrzucone` (p1: FAIL); `test_spojne_pomiary_przyjete` (dodatni) |
| 3 | Bardzo duże liczby powodują nieobsłużony wyjątek | `math.isfinite` na liczbie całkowitej dawało `OverflowError`. Teraz liczby całkowite są sprawdzane bez `isfinite` | `test_bardzo_duze_liczby_bez_wyjatku` (p1: ERROR) |
| 4 | Procedura Windows wymaga GitHub Actions | `PROBA_WINDOWS.md` przepisana: tylko próba na ASUS-ie po odbiorze i zgodzie Tomka, skrzynka folderowa, bez runnera i usług płatnych | `test_procedura_bez_wariantu_github` (p1: FAIL) |
| 5 | Akceptacja rozdziela poprawność od szybkości | Bez zmian: poprawność w `sprawdz_wynik_diagnozy`, próg < 10 s w `sprawdz_zaliczenia_proby` | `dowody/` |

Dodatkowo: `WBUDOWANE` przeliczone po zmianie `kod.py`. Spójność dwóch implementacji (umiejętność i rdzeń) sprawdza `test_zgodnosc_dwoch_implementacji`.

## Zmiany w testach (do przeglądu)
- Fixture w `test_regresja_017.py` i `test_regresja_018.py`: pełny zestaw czasów (4 klucze, rosnące).
- Test `test_poprawny_wynik_to_dane` (017): zamockowany `subprocess` nie zajmuje czasu, więc `powershell_s` ≈ 0 s. Fixture ma czasy 0.0, zgodne z tym pomiarem. Asercja bez zmian.
- Nie usunięto żadnego testu. Asercje nie zostały osłabione.

## Testy (Linux, Python 3.13.18, czysty rozpakowany zip, `python3 -B`)
| Plik | Wynik | Kod |
|---|---|---|
| test_technik | 72/72 | 0 |
| test_regresja_017 | 15/15 | 0 |
| test_regresja_018 | 25/25 (11 starych + 14 nowych) | 0 |
| test_diagnoza_srodowisko | 3/3 | 0 |
| **Razem** | **115** | — |

Manifest 25/25 OK. Mutacja: testy p2 na kodzie p1 dają 4 FAIL + 2 ERROR (`dowody/mutacja_testy_p2_na_kodzie_p1.log`).

## NIEZWERYFIKOWANE
- Windows/ASUS: nic nie uruchomiono. Czasy PowerShell nie zostały zmierzone.
- Akceptacja zgłoszeń Doroty dotyczących identyczności GitHub: potwierdzone przez Dorotę tylko dla zipów. Kod TECHNIK nie występuje w repozytorium sesji.
- Brak niezależnego odbioru p2.
