# Status ustaleń z przeglądu po rewizji p6

| # | Ustalenie | Status p6 |
|---|---|---|
| 1 | `_wznow` cofał automatycznie z wiersza `stan.db` | **ZAMKNIĘTE W KODZIE**: niezgodność → BLOCKED, bez `_cofnij`. **Decyzja do Tomka:** uszkodzony plik po przerwanej zmianie zostaje do decyzji człowieka (test `test_zabity_proces_zmiana_uszkodzona` zmieniony, ujawniony). |
| 2 | ADM bez zapisu do `run\` (sprzeczność macierzy) | **ROZWIĄZANE W MACIERZY**: ADM M na `run\` (`PLAN_KONT_NTFS_p6.md`). Kompromis: admin może zmienić stan RUN. |
| 3 | klient usuwał odpowiedzi, RUN bez prawa usuwania | **ZAMKNIĘTE W KODZIE**: żądania z nonce; RUN nic nie usuwa. Testy rozróżniające: `test_klient_ignoruje_odpowiedz_bez_nonce`, `test_dwa_nonce_tego_samego_op_ok_potem_dup`. |
| 4 | utrata zużycia przy timeoucie/awarii (fail-closed), osierocone `.req` | **DECYZJA DO TOMKA** (zaakceptować fail-closed czy wdrożyć marker anulowania): udokumentowane w `PROBA_WINDOWS.md` §0e. |
| 5 | `RecursionError` w podpisującym | **ZAMKNIĘTE W KODZIE** (`walidacja` + pętla per obieg; test `test_zagniezdzony_json_odrzucony_bez_wyjatku`). |
| 6 | `--zuzycia`/`--rejestr` opcjonalne | **ZAMKNIĘTE W KODZIE**: wymagane (test `test_podpisujacy_wymaga_rejestru_zuzyc`). |
| 7 | `ResumeThread` bez `restype` | **ZAMKNIĘTE W KODZIE**: `restype` dla `OpenThread` i `ResumeThread` (test tekstowy). Wykonanie tylko na Windows: BLOCKED. |
| 8 | `ActiveProcessLimit=1` liczy proces hosta | NIEZWERYFIKOWANE: wymaga testu na Windows. |
| 9 | `KOP_DEV=1` i `--rola admin` z dowolnym `--zatwierdzone` | **BLOCKER F1**: granicę tożsamości zapewniają konta i ACL, nie flagi. |
| 10–13 | luki macierzy (traverse), domyślne ścieżki lokalne pod `run\`, ograniczenie odczytu, fsync katalogu | NISKIE, częściowo rozwiązane w macierzy; reszta UDOKUMENTOWANA. |

Odrzucone twierdzenia przeglądu (błędne): test `test_zatwierdzenia_wymagaja_klawiatury` istnieje (`test_technik.py`, klasa `Konsola`).

## Przegląd p6 (subagent, tylko do odczytu) — ustalenia i reakcja
- B2 (dokumentacja sprzeczna z kodem): **naprawione** — komenda startu podpisującego z wszystkimi argumentami; usunięto stały tekst o `stan.db`; README zaktualizowany.
- B3 (podpisujący `--jednorazowo` nie kończył się przy błędzie; błąd bez komunikatu): **naprawione** — komunikat i typ w logu; `--jednorazowo` kończy się kodem 1; test.
- B1 (osierocone żądania): **decyzja do Tomka**, udokumentowana.
- B4 (brak blokady między wieloma podpisującymi): założenie **jednego podpisującego** na raz. Nie jest jeszcze wymuszone blokadą; wymaga decyzji Tomka (blokada O_EXCL albo zakaz uruchamiania dwóch instancji).
- B5/B6: poza zakresem poprawek; B6 (dwa źródła prawdy `zuzyte`) opisane w README jako informacyjne.
- Werdykt przeglądu: NOT ACCEPTABLE. **Po poprawkach ponowny przegląd nie został uruchomiony** — odbiór wymaga nowej recenzji.
