# Odpowiedź na wynik próby ASUS 0.1.8-p2 (WSTRZYMANE) — KOP-TECH-01 Technik 0.1.8-p3

Status: **DONE (ETAP)**. Nie READY-FOR-ASUS. Nowa próba na ASUS-ie nie została wykonana i nie będzie bez odbioru Doroty i zgody Tomka.
Paczka: `KOP-TECH-01_Technik_v0.1.8-p3.zip`, SHA-256 `6c44afd18ae4e0860fde9cf146b23a4b5b986eab99753864f863f69ae94864d5`.
Wcześniejsze paczki bez zmian: 0.1.8 `b1f2a6e4…`, p1 `179ff8d5…`, p2 `de153aa9…`.

## Dwa problemy z próby Windows (p2) i poprawki
| # | Problem | Przyczyna (odtworzona) | Poprawka | Dowód |
|---|---|---|---|---|
| 1 | `test_A_podmiana_w_trakcie_przegladu`: ERROR w tearDown, PermissionError na `stan.db`, ResourceWarning „unclosed database” | `main()` tworzył `Technik` (połączenia `stan.db` i `praca.lock`) i nigdy go nie zamykał. Na Windows otwarty plik blokował sprzątanie. | `Technik.zamknij()` zamyka oba połączenia (idempotentnie). `main()` deleguje do `_polecenie(a, t)` w `try/finally: t.zamknij()`. `tearDown` używa `zamknij()` i nie wycisza błędów. | `testy/test_regresja_p3.py`: na p2 wykryte ResourceWarning i 3 błędy (`dowody/mutacja_testy_p3_lifecycle_na_kodzie_p2.log`) |
| 2 | `test_diagnoza_naprawde_dziala`: stara asercja oczekuje 3 pól | Kontrakt p2 ma 4 pola (`czasy_s` obowiązkowe) | Asercja: dokładnie {bledy, uslugi, procesy, czasy_s} oraz `sprawdz_wynik_diagnozy` = None. Asercja nie osłabiona. | `test_technik.py` (uruchomiony na Windows przez Dorotę, na Linux w gałęzi `win32` pominięta) |

Uwaga: poprawka 1 nie została odtworzona na Windows (brak Windows tutaj). Dowodem jest zachowanie na Linuksie: nieprzywolne połączenie daje ResourceWarning, a po poprawce go nie ma. Blokada pliku `stan.db` wynika z tego samego połączenia i zamknięcie usuwa ją na obu systemach.

## Testy (Linux, Python 3.13.18, czysty rozpakowany zip, `python3 -B`)
| Plik | Wynik | Kod |
|---|---|---|
| test_technik | 72/72 | 0 |
| test_regresja_017 | 15/15 | 0 |
| test_regresja_018 | 25/25 | 0 |
| test_regresja_p3 (nowy) | 4/4 | 0 |
| test_diagnoza_srodowisko | 3/3 | 0 |
| **Razem** | **119** | — |

Manifest 26/26 OK. Diff p2→p3: `dowody/diff_0.1.8-p2_vs_p3.txt`.

## Czego nie zrobiono
- Nie uruchomiono testów na Windows. Wynik Doroty 113/115 pochodzi od Dorota; nie potwierdzam go.
- Nie zmieniano kodu rdzenia poza połączeniami i nie dotykano pomiarów (p2 zostaje).
- Nie publikowano komentarza w PR bez zgody Tomka (ACK na PR nie został wysłany).

## NIEZWERYFIKOWANE
- Zachowanie na Windows (blokada pliku, sprzątanie): nieprzetestowane tutaj.
- Brak niezależnego odbioru p3.
