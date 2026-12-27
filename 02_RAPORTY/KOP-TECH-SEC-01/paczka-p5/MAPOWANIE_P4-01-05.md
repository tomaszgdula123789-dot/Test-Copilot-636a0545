# Mapowanie ustaleń Doroty P4-01–P4-05 na paczkę p5 (rewizja po przeglądzie)

Paczka: `KOP-TECH-01_Technik_v0.1.8-p5.zip`, SHA-256 `fdb75cccd61486a72070d03e88240e3797742204e680126d7ec7a00c7b9c2b2b` (finalna, commit `3fe7bac`). Legenda statusów: **ZAMKNIĘTE-KOD** = kod + testy, nie wymaga kont; **CZĘŚCIOWO** = kod ogranicza ryzyko, pełne zamknięcie wymaga kont/ACL; **BLOCKER** = wymaga decyzji Tomka lub Windows.

| ID | Ustalenie Doroty | Przyczyna w p4 (odniesienie) | Co robi p5 (odniesienie) | Test / dowód | Status |
|---|---|---|---|---|---|
| P4-01 | brak autoryzacji żądań podpisania | `podpisujacy.py` podpisywał każdy poprawny format; `KlientPodpisu` czytał `.sig` z katalogu zapisywanego przez RUN | (a) podpis tylko dla typów z listy `TYPY_DOZWOLONE` (`podpisujacy.py`, walidacja); (b) jawna lista celów `--cel` operatora (`obsluz(..., dozwolone_cele=)`); (c) odpowiedzi w osobnym katalogu `odpowiedzi/` pisanym wyłącznie przez podpisującego (`KlientPodpisu`, `technik.py`) | `P5_Autoryzacja...test_typ_niedozwolony_odrzucony`, `test_cel_spoza_konfiguracji_odrzucony`, `test_sfalszowany_sig_w_katalogu_zadan_ignorowany` | **CZĘŚCIOWO**. Pełna autoryzacja RUN wymaga tożsamości procesu (nazwany potok z SID klienta; MS: `GetNamedPipeClientProcessId`, ACL potoku) — BLOCKER: konta KOP-RUN/KOP-SIG |
| P4-02 | proces uruchamiany przed przypisaniem do Job Object | `uruchom` tworzył proces, a Job przydzielał po starcie | `uruchom`: `CREATE_SUSPENDED` → `_ogranicz_zadanie_windows` (Job) → `_wznow_watki_windows` (Toolhelp32 + `OpenThread` + `ResumeThread`); brak uchwytu = wyjątek (`Popen._handle` prywatny) | brak testu wykonalnego poza Windows; szkielet `test_wznowienie_watkow_istnieje` (Windows) | **CZĘŚCIOWO** (kod; niezweryfikowane na Windows = BLOCKED). Otwarte: brak wykrycia błędu `ResumeThread` (rec. #7); limit `ActiveProcessLimit=1` (rec. #8). Uwaga z dokumentacji MS: wstrzymany start udokumentowano tylko dla `JOB_OBJECT_SECURITY_ONLY_TOKEN`; wzorzec „wstrzymaj–przydziel–wznów” jest **projektem własnym** |
| P4-03 | rejestr zużytych zgód zapisywalny przez RUN | zużycie w `stan.db` (zapisywalnej przez RUN) i brak sprawdzenia przez niezależny podmiot | Autorytatywny rejestr zużyć prowadzi podpisujący: `obsluz_zuzycia` (tylko dopisywanie, fsync, odpowiedź `.ok`/`.dup`); RUN tylko prosi (`KlientZuzycia`, zawsze usuwa przestarzałą odpowiedź); `_zuzyj` przed mutacją; zgoda zużywana po migawce | `test_rejestr_zuzyc_dedupe_i_po_restarcie`, `test_klient_zuzycia_bez_odpowiedzi_wyjatek`, `test_klient_i_podpisujacy_zgodne_ukladem`, `test_zuzycie_blokuje_zmiane` | **CZĘŚCIOWO**. Kopia `zuzyte` w `stan.db` pozostaje tylko informacyjna. Ochrona zapisu rejestru = konto KOP-SIG + ACL (BLOCKER) |
| P4-04 | niebezpieczna domyślna lokalizacja zatwierdzeń | domyślne `dane/zatwierdzone`, instalator tworzył zatwierdzenia obok programu | Brak domyślnej lokalizacji (`Technik.__init__` rzuca `ValueError` bez `KOP_DEV=1`); CLI wymaga `--dane` i `--zatwierdzone`; instalator wymaga `--zatwierdzone` poza katalogiem instalacji i odmawia zagnieżdżenia; skrypty START/STOP/WZNOW/STATUS z bezwzględną ścieżką | `test_brak_zatwierdzonych_bez_dev_zablokowany`; CLI: `testy/test_regresja_p3.py` | **CZĘŚCIOWO**. Otwarte: `KOP_DEV=1` i `--rola admin` z dowolnym `--zatwierdzone` (rec. #9, BLOCKER F1). ACL = BLOCKER (konta) |
| P4-05 | brak zakazu testowania propozycji w pierwszej próbie | procedura nie zakazywała wprost, kod nie blokował `testuj` | `testuj` rzuca `PermissionError` przy `KOP_PROBA_PIERWSZA=1`; `PROBA_WINDOWS.md` sekcja 0 — zakaz obowiązkowy (testuj, zainstaluj, kod propozycji; `KOP_DEV`, `KOP_IZOLACJA_DEV` zakazane) | `test_testy_zablokowane_w_pierwszej_probie` | **ZAMKNIĘTE** (kod + procedura). Zależy od operatora ustawiającego zmienną w środowisku próby |

## Ustalenia z przeglądu subagenta (p3→p4), stan w p5
| # | Ustalenie | Stan w p5 |
|---|---|---|
| 1 | F1 to flaga CLI, nie granica tożsamości | BLOCKER (konta + ACL) — kod nie rozstrzyga |
| 2 | `testuj` uruchamia kod propozycji jako admin; izolacja tylko na Windows | CZĘŚCIOWO: zakaz w pierwszej próbie (P4-05); izolacja na Windows = BLOCKED; konto TST = BLOCKER |
| 3 | zatwierdzona umiejętność omija `mode=ro` | BLOCKER (ta sama tożsamość procesu) |
| 4 | zgoda replayowalna w `stan.db` | CZĘŚCIOWO (P4-03, rejestr podpisującego) |
| 5 | `_wznow`/`_cofnij` bez sprawdzenia zgody | CZĘŚCIOWO: dla braku migawki zamknięte (R14); pozostałe: `_cofnij` z wiersza `stan.db` — BLOCKER (ta sama przyczyna co #4) |
| 6 | podpisujący podpisuje dowolne poprawne wiadomości | CZĘŚCIOWO (P4-01: typy i cele; pełna = tożsamość) |
| 7 | STOP usuwalny przez RUN | BLOCKER (ACL katalogu zatwierdzeń) |
| 8 | podpisujący pada na błędach systemu plików | ZAMKNIĘTE (rozmiar przed odczytem, błędy per zadanie) |
| 9 | klucz `0o600` na Windows nie chroni | BLOCKER (ACL) |
| 10 | `.sig` nieweryfikowany przez klienta | Świadoma granica: klient nie zna klucza |
| 11 | TOCTOU ścieżek sandboxu (junction) | BLOCKER (izolacja procesu) |
| 12 | łańcuch napraw bez zgody w PELNY | Do decyzji operatora (tryb PELNY) |
| 13 | archiwum zapisywane przed zatwierdzeniem | ZAMKNIĘTE (zapis po zatwierdzeniu; usunięcie po zatwierdzeniu) |
| 14 | `json.loads(None)` w `_wznow` | ZAMKNIĘTE (BLOCKED bez migawki) |
| 15 | domyślne `--dane` w katalogu programu | ZAMKNIĘTE (P4-04) |

## Błędy wykryte w trakcie tej pracy (własne, naprawione)
- Klient rejestru zużyć i podpisujący używały różnych układów katalogów; CLI nie tworzyło klienta (rola run blokowałaby każdą zmianę). Naprawione, test integracyjny.
- Klient rejestru akceptował przestarzałą odpowiedź `.ok` z poprzedniego zużycia (ponowne wykonanie). Naprawione (usuwanie odpowiedzi przed żądaniem), test.
- Zużycie zgody było po `migawka`, a sprawdzenie zgody w `_wykonaj` przed nią — przywrócono kolejność z p3 (STOP przed zmianą nie zjada zgody; test `test_11`).
