# Testy regresji zmienionych elementów (p6)

Środowisko: Linux, Python 3.13.18, rozpakowany zip, `python3 -B`, syntetyczne dane. Nie uruchamiano na Windows ani na ASUS.

| Zestaw | Wynik | Kod | Uwagi |
|---|---|---|---|
| test_bezpieczenstwo_p4 | 37 OK, 2 pominięte | 0 | pominięte: K4 (konto KOP-TST), test wątków (Windows) |
| test_technik | 72/72 | 0 | **zmieniona asercja** `test_zabity_proces_zmiana_uszkodzona`: wynik `WZNOWIENIE_NIEZGODNE`, plik zostaje (świadoma zmiana, poz. 1) |
| test_regresja_017 | 15/15 | 0 | — |
| test_regresja_018 | 25/25 | 0 | — |
| test_regresja_p3 | 4/4 | 0 | — |
| test_diagnoza_srodowisko | 3/3 | 0 | — |
| **Razem** | **158 uruchomione, 0 niepowodzeń, 2 pominięte** | | |

## Zmiany w testach (jawnie)
1. `test_zabity_proces_zmiana_uszkodzona` — **zmiana kontraktu** (nie łagodzenie): dawna asercja oczekiwała automatycznego cofnięcia. Nowa: brak automatycznego cofnięcia, wynik zablokowany. To jest decyzja do zatwierdzenia przez Tomka.
2. Nowe testy `P6_Poprawki_Przegladu` (7): poz. 1, 3, 5, 6, 7.
3. Pierwsza wersja testu JSON miała wejście za duże (60 000 B limitu); poprawiona na wejście pod limitem, które faktycznie wywołuje `RecursionError` (10 000 zagnieżdżeń, sprawdzone).
