# Otwarte ustalenia po przeglądzie i odbiorze WSTRZYMANE (p5, commit 3fe7bac)

Status ogólny: **WSTRZYMANE (FAIL-CLOSED)**. Produkcja: **STOP**. Nie ma niezatwierdzonych zmian kodu w repozytorium: ustalenia poniżej są dokumentacją długu, a nie wprowadzonymi poprawkami.

| # | Ustalenie (przegląd subagenta; potwierdzone odczytem kodu) | Waga | Stan | Co trzeba |
|---|---|---|---|---|
| 1 | `_wznow` przy niezgodnym `sprawdz` wywołuje `_cofnij` z wiersza `W_TOKU` w `stan.db` (zapisywalnym przez RUN) — mutacja bez zgody i bez rejestru | WYSOKA | OTWARTE | `_wznow`: przy niezgodności → BLOCKED do decyzji człowieka, bez automatycznego cofania; brak poprawnego JSON w migawce → BLOCKED (nie wyjątek) |
| 2 | Macierz NTFS: KOP-ADM bez zapisu do `run\` (gdzie leży `stan.db`), a admin pisze do dziennika i wykonuje migrację — sprzeczność | WYSOKA | OTWARTE | ADM: M na `run\` (zapis do stanu/dziennika) albo przeniesienie dziennika do `zatwierdzone\`. Decyzja przy planowaniu ACL |
| 3 | Klient rejestru zużyć usuwa odpowiedzi `.ok`/`.dup` (`technik.py` ~558–559), a macierz nie daje RUN prawa usuwania → `PermissionError` i trwała blokada ponowień | ŚREDNIA | OTWARTE | żądania z losowym przyrostkiem (nonce) zamiast usuwania; RUN nie usuwa niczego |
| 4 | Utrata zużycia przy timeoucie / awarii między rejestrem a transakcją `W_TOKU` → zgoda zużyta bez wykonania (fail-closed, nie podwójne wykonanie) | ŚREDNIA | OTWARTE, udokumentowane | ścieżka ponownego nadania zgody przez admina (procedura) |
| 5 | Podpisujący: `RecursionError` na głęboko zagnieżdżonym JSON nie jest łapany → pęknięcie pętli (DoS) | ŚREDNIA | OTWARTE | łapać `RecursionError` w `walidacja` i w pętli głównej |
| 6 | `--zuzycia`/`--rejestr` opcjonalne: bez nich rejestr jest wyłączony, a sukces jest drukowany | ŚREDNIA | OTWARTE | uczynić wymaganymi |
| 7 | `ResumeThread`: brak `restype` (ctypes zwraca `c_int`), więc błąd `-1` nie jest wykrywany | ŚREDNIA | OTWARTE | `restype = DWORD` + sprawdzenie |
| 8 | `ActiveProcessLimit=1` liczy proces hosta; dzieci nie wystartują | ŚREDNIA | NIEZWERYFIKOWANE (Windows) | ustalić limit na podstawie testu na Windows |
| 9 | `KOP_DEV=1` i `--rola admin` z dowolnym `--zatwierdzone` — RUN może wskazać katalog zatwierdzeń | KRYTYCZNA (F1) | BLOCKER | granica tożsamości: konta i ACL, nie flagi CLI |
| 10–13 | luki macierzy (traverse), `LokalnyRejestrZuzyc`/`PodpisLokalny` pod `run\`, brak odczytu ograniczonego w podpisującym, brak fsync katalogu | NISKA | OTWARTE | przeniesienie domyślnych ścieżek lokalnych, ograniczony odczyt, fsync katalogu |

**Przegląd zawiera także błędne twierdzenia, które odrzucam:** test `test_zatwierdzenia_wymagaja_klawiatury` istnieje (`testy/test_technik.py`, klasa `Konsola`). Odwołanie do `test_regresja_p3` jest odwołaniem do pliku, a nie do testu w `test_bezpieczenstwo_p4.py`.

## Co było błędne w dokumentacji (poprawione w tym commicie)
- Mapowanie wskazywało SHA-256 wcześniejszej rewizji (`b55335…`); poprawione na `fdb75ccc…` (commit `3fe7bac`).
- Statusy P4-02, P4-03, P4-04 były zawyżone (ZAMKNIĘTE-KOD); zmienione na CZĘŚCIOWO z listą otwartych punktów.
- Zerwane odwołanie `ZAMKNIECIE_LUK_I_PROJEKT.md` w planie NTFS — poprawione na `ZAMKNIECIE_LUK_I_WDROZENIE.md`.
- Test N12 wskazywał nieistniejący test; poprawione.

## Rekomendacja (zgodna z opinią koordynatora)
1. Zamrozić nowe funkcje. Nie wdrażać kolejnych poprawek bez decyzji o granicy tożsamości.
2. Przygotować bezpieczne środowisko Windows (maszyna testowa, nie ASUS, nie produkcja): konta KOP-RUN, KOP-ADM, KOP-SIG, KOP-TST i ACL — wyłącznie po zgodzie Tomka. To rozstrzyga pozycje 9 i 2.
3. Dopiero potem zamknąć pozycje 1, 3, 5–7 w jednej kontrolowanej rewizji z pełnym przeglądem.
