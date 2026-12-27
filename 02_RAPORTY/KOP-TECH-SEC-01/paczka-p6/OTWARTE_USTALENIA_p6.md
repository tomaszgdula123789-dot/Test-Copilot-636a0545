# Status ustaleń z przeglądu po rewizji p6

| # | Ustalenie | Status p6 |
|---|---|---|
| 1 | `_wznow` cofał automatycznie z wiersza `stan.db` | **ZAMKNIĘTE W KODZIE**: niezgodność → BLOCKED, bez `_cofnij`. **Decyzja do Tomka:** uszkodzony plik po przerwanej zmianie zostaje do decyzji człowieka (test `test_zabity_proces_zmiana_uszkodzona` zmieniony, ujawniony). |
| 2 | ADM bez zapisu do `run\` (sprzeczność macierzy) | **ROZWIĄZANE W MACIERZY**: ADM M na `run\` (`PLAN_KONT_NTFS_p6.md`). Kompromis: admin może zmienić stan RUN. |
| 3 | klient usuwał odpowiedzi, RUN bez prawa usuwania | **ZAMKNIĘTE W KODZIE**: żądania z nonce; RUN nic nie usuwa (test `test_klient_nie_usuwa_odpowiedzi`). |
| 4 | utrata zużycia przy timeoucie/awarii (fail-closed) | UDOKUMENTOWANE: wymaga ponownego nadania zgody przez admina. |
| 5 | `RecursionError` w podpisującym | **ZAMKNIĘTE W KODZIE** (`walidacja` + pętla per obieg; test `test_zagniezdzony_json_odrzucony_bez_wyjatku`). |
| 6 | `--zuzycia`/`--rejestr` opcjonalne | **ZAMKNIĘTE W KODZIE**: wymagane (test `test_podpisujacy_wymaga_rejestru_zuzyc`). |
| 7 | `ResumeThread` bez `restype` | **ZAMKNIĘTE W KODZIE**: `restype` dla `OpenThread` i `ResumeThread` (test tekstowy). Wykonanie tylko na Windows: BLOCKED. |
| 8 | `ActiveProcessLimit=1` liczy proces hosta | NIEZWERYFIKOWANE: wymaga testu na Windows. |
| 9 | `KOP_DEV=1` i `--rola admin` z dowolnym `--zatwierdzone` | **BLOCKER F1**: granicę tożsamości zapewniają konta i ACL, nie flagi. |
| 10–13 | luki macierzy (traverse), domyślne ścieżki lokalne pod `run\`, ograniczenie odczytu, fsync katalogu | NISKIE, częściowo rozwiązane w macierzy; reszta UDOKUMENTOWANA. |

Odrzucone twierdzenia przeglądu (błędne): test `test_zatwierdzenia_wymagaja_klawiatury` istnieje (`test_technik.py`, klasa `Konsola`).
