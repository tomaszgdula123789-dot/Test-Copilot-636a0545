# Analiza dowodów z próby ASUS 0.1.8-p2 (Dorota AI, 27.12.2026) i pokrycie przez 0.1.8-p3

Wynik próby: WSTRZYMANE. Testy Windows: 113/115 (regresja 017 15/15, regresja 018 25/25, diagnostyka środowiska 3/3, główny 70/72 z 1 FAIL i 1 ERROR).

## Integralność dowodów
- Dwa przesłane archiwa są identyczne: SHA-256 `91069726e200c7561dcf34fd3a8c536ed44b2191faf3475e3493af5ce5299303`.
- Wewnętrzny `SHA256SUMS.txt`: 5 pozycji, wszystkie OK (archiwum `dowody-windows.zip` i 4 logi).
- Log główny zawiera kody wyjścia (EXIT=1 dla testu głównego, EXIT=0 dla pozostałych).

## Usterka 1: blokada SQLite (WinError 32)
- ERROR w `tearDown` (`test_technik.py:19`), `PermissionError` na `dane\stan.db`. Test `test_A_podmiana_w_trakcie_przegladu` sam przeszedł do sprzątania.
- Jedyne wywołanie `main()` w zestawie to ten test. `main()` tworzył `Technik` bez zamknięcia połączenia do `stan.db`. `tearDown` zamykał tylko połączenie testu, więc otwarte połączenie z `main()` blokowało plik.
- Dowód na Linuksie: `ResourceWarning: unclosed database` w zestawie na p2 (2 wystąpienia, test `test_N02`). Na p3 — 0 wystąpień (`-X dev -W always::ResourceWarning`).
- Poprawka p3: `Technik.zamknij()`, `main()` przez `try/finally`, `tearDown` przez `zamknij()`.
- NIEZWERYFIKOWANE: zachowanie na Windows po poprawce.

## Usterka 2: nieaktualna asercja 3 pól
- `test_diagnoza_naprawde_dziala` oczekiwał `{bledy, uslugi, procesy}`. Rzeczywisty wynik zawierał też `czasy_s` (wymagane w kontrakcie p2).
- Poprawka p3: asercja na 4 pola i sprawdzenie `sprawdz_wynik_diagnozy` = None.
- Sprawdzono: wartości czasów z przebiegu ASUS (skumulowane 0,512 / 0,776 / 1,808 / 1,896 s, `powershell_s` 2,77 s) przechodzą walidację p3 (`sprawdz_wynik_diagnozy` = None, `sprawdz_zaliczenia_proby` = None).

## Obserwacje spoza zakresu (nie zmieniano)
- Czas testu głównego na Windows: 414 s (na Linuksie ~27 s). Nie badano przyczyny.
- Testy `test_zabicia`, instalator, `ZADANIE_TESTOWE` i pełne testy przerwań nie zostały wykonane.

## Zakres poprawki p3 (diff p2→p3)
Zmieniono tylko: `technik.py` (zamknij, main/try-finally, WERSJA), `testy/test_technik.py` (tearDown, asercja diagnostyki), nowy `testy/test_regresja_p3.py`. Bez zmian: pomiary, kod umiejętności, procedura.

Dane z maszyny ASUS (nazwa komputera, nazwy użytkownika i procesów) celowo nie są kopiowane do repozytorium.
