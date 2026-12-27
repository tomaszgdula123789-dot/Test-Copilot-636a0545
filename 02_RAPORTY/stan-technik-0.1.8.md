# Stan: KOPARKA Technik 0.1.8 (KOP-TECH-01) — zlecenie KOP-TECH-FINAL-01 v3

Data sporządzenia: 2026-12-26 (UTC). Koordynacja: ChatGPT (koordynator), Codex (wykonawca ASUS), Claude (analityk/audytor).
Status na dziś: **DONE (ETAP)** — przygotowanie paczki i testy wykonalne bez ASUS-a zakończone. Gotowość do odbioru niezależnego: patrz `odbior-technik-0.1.8/`. FINAL-DONE nie jest osiągnięte (wymaga próby Windows i odbioru).

## Ukończone zadania
1. Odszukano paczkę 0.1.8 na Dysku: `KOP-TECH-01_Technik_v0.1.8.zip`, id `1EqiBU5XwEEJEM3zFxDpX9Moq00ZxN3-y`, 57833 B.
2. Pobrano paczkę bazową 0.1.7 (id `12kuRlDs9VWCiXW3jBKOeHkN-jw-bk-0J`) i zweryfikowano SHA-256 — zgodne z deklaracją.
3. Zweryfikowano manifest 0.1.8 (25 pozycji, `sha256sum -c` exit 0, brak plików spoza manifestu) i manifest 0.1.7 (24 pozycje, exit 0).
4. Przegląd zmian 0.1.7 → 0.1.8 (`odbior-technik-0.1.8/dowody/diff_0.1.7_vs_0.1.8.txt`).
5. Uruchomiono testy wymagane przez zlecenie (surowe logi, kody wyjścia — `odbior-technik-0.1.8/dowody/uruchomienie_testow.log`).
6. Zweryfikowano, że skrót wbudowanej umiejętności `diagnoza_systemu` (`47b86e82…`) jest zgodny z `sha_folderu()` programu.
7. Sprawdzono, że poprawki L i M z README 0.1.8 są w kodzie umiejętności (`umiejetnosci/diagnoza_systemu/kod.py`: `ocen_powershell`, `typy_wyniku_ok`, `stderr_czysty`) i pokryte testami.
8. Sprawdzono zmianę w `test_regresja_017.py`: jedyna zmiana to dodanie `czasy_s` do fixture „dobry”. Oryginalny fixture 0.1.7 nie przechodzi na kodzie 0.1.8 (1 FAIL), więc zmiana wynika z nowej reguły M.
9. Przygotowano pakiet do odbioru i przekazanie: `odbior-technik-0.1.8/`.

## Wyniki testów (Linux, Python 3.13.18)
| Plik | Wymagane | Wynik | Kod wyjścia |
|---|---|---|---|
| test_technik.py | 72 | 72 OK | 0 |
| test_regresja_017.py | 15 | 15 OK | 0 |
| test_regresja_018.py | 11 | 11 OK | 0 |
| test_diagnoza_srodowisko.py | 3 | 3 OK | 0 |
| **Razem** | **101** | **101 OK** | — |

Brak pominięć (`skip`/`xfail`) w testach i logach. Pytest w trybie `-q` także: 101 passed.

## Dowody (SHA-256)
- Paczka 0.1.8: `b1f2a6e47d3f331a4203c09c5fe6edc86269ced43c813389c24a340f5bc31c46` (policzone lokalnie).
- Paczka 0.1.7: `e02f8c76f78625f2fd6b021c14d80a3307521fc0aa4001a5a77e75e19c353de2` (zgodne z deklaracją).
- Dokument przekazania 0.1.7 (`…przekazanie_do_odbioru_2026-12-26.md`): `759ee3a5…`.

## Aktywne blokady
- **B1 — dostęp do ASUS-a:** z tej sesji brak dostępu do fizycznego ASUS-a z Windows. Próba Windows nie została wykonana.
- **B2 — brak niezależnego audytu:** przygotowanie wykonał Claude. Zgodnie z zasadą „nie audytuj własnej pracy” wynik wymaga odbioru przez innego agenta (Dorota AI). Brak tej weryfikacji = brak READY-FOR-ASUS.
- **B3 — brak dowodów 0.1.8 na Dysku:** na Dysku jest `DOWODY_0.1.7` (`1Y7tmdn4…`), ale brak `DOWODY_0.1.8` i brak odpowiedniego dokumentu przekazania. Dokument przekazania dla 0.1.8 przygotowano lokalnie (`odbior-technik-0.1.8/PRZEKAZANIE_ODBIOR_0.1.8.md`), nie wysłano go.
- **B4 — zgodność z repozytorium GitHub NIEZWERYFIKOWANA:** repo `Test-Copilot-636a0545` w sesji zawiera tylko `test-copilot.txt` i `.vscode/launch.json`; nie ma w nim kodu TECHNIK. Brak dostępu do karty GitHub #16.

## Brakujące / niezweryfikowane
- Testy Windows, `test_zabicia.py`, `instaluj.py` (krok 4/4), `ZADANIE_TESTOWE.cmd`, pomiary czasu PowerShell (cel < 10 s): **NIE URUCHOMIONO** — wymagają Windows.
- Przyczyna usterki I (21–37 s w diagnostyce PowerShell): NIEZWERYFIKOWANA.
- Nie wykryto nowych, potwierdzonych usterek w tym przebiegu. Nie prowadzono pełnego audytu bezpieczeństwa.
- Subagenci: nie uruchomiono (brak realnej potrzeby równoległej; sekwencyjne zadanie wykonano inline). Rola Recenzenta NIE została obsadzona przez osobnego agenta — stąd B2.

## Następny krok
Jeden konkretny krok, który odblokowuje następny etap: **niezależny odbiór paczki 0.1.8 przez Dorotę AI** wg `odbior-technik-0.1.8/PRZEKAZANIE_ODBIOR_0.1.8.md` (sprawdzenie SHA-256 i manifestu, powtórzenie testów na czystej kopii, decyzja o READY-FOR-ASUS). Dopiero po tym: zgoda Tomka na próbę Windows na ASUS-ie (wariant B wg `PROBA_WINDOWS.md`).

## Ciągłość
Plik stanu prowadzony w tym pliku. Po przerwaniu sesji wznowić od sekcji „Następny krok”; wszystkie dowody są w `odbior-technik-0.1.8/dowody/`.

## Aktualizacja po audycie Doroty AI (ta sama data)
- Audyt wykazał: pusty `czasy_s` przechodzi, nieprawidłowe wartości czasów przechodzą, `powershell_s` 99 s przechodzi, procedura Windows opisuje 0.1.7, brak użycia subagentów, manifest 25 (nie 26).
- Wykonano poprawkę **0.1.8-p1** (`odbior-technik-0.1.8/poprawka-p1/`): SHA-256 `179ff8d5…`. Walidacja `czasy_s` i `powershell_s` (0–50 s), kryterium odbioru `powershell_s` < 10 s (`sprawdz_zaliczenia_proby`), zaktualizowana procedura Windows.
- Testy na czystym rozpakowaniu: 72 + 15 + 19 + 3 = **109**, kody wyjścia 0. Manifest 25/25 OK. Nowe testy na starym kodzie: 18 FAIL + 2 ERROR (wykrywają luki).
- Oryginalna paczka 0.1.8 (`b1f2a6e4…`) pozostaje do porównania.
- Nieprzyjęte / niezweryfikowane: identyczność z repozytorium GitHub (repo nie zawiera kodu TECHNIK); brak uruchomienia na Windows; brak niezależnego audytu poprawki.
- Subagenci: nie użyto (sekwencyjne, małe zadanie), niezależnym kontrolerem jest odbiór Doroty.
- Status: **DONE (ETAP)**. Następny krok: odbiór Doroty 0.1.8-p1. Po jej zatwierdzeniu i zgodzie Tomka: próba Windows wg `PROBA_WINDOWS.md`.

## Aktualizacja po wstrzymaniu odbioru p1 (Dorota AI)
- Wstrzymano z powodu: niekompletny `czasy_s` przechodzi; sprzeczne pomiary (49 s / 1,5 s) dają PASS; wyjątek `OverflowError` przy dużych liczbach; procedura Windows wymagała GitHub Actions.
- Wykonano **0.1.8-p2** (`odbior-technik-0.1.8/poprawka-p2/`): SHA-256 `de153aa9…`. Kompletność i rosnące skumulowane czasy, `procesy` ≤ `powershell_s`, bez `isfinite` na liczbach całkowitych, `PROBA_WINDOWS.md` bez GitHub Actions.
- Testy na czystym rozpakowaniu: 72 + 15 + 25 + 3 = **115**, kody wyjścia 0. Manifest 25/25 OK. Testy p2 na kodzie p1: 4 FAIL + 2 ERROR.
- Potwierdzono przez Dorotę: identyczność zipów na GitHub i Dysku (nie kodu w repo).
- Status: **DONE (ETAP)**. Następny krok: niezależny odbiór p2. Próba na ASUS-ie dopiero po odbiorze i zgodzie Tomka.

## Aktualizacja po próbie ASUS 0.1.8-p2 (Dorota AI, WSTRZYMANE)
- Próba wykonana przez Dorotę na Windows (Python 3.14.11) po zatwierdzeniu Tomka: 113/115. Dwa problemy w `test_technik.py`: ERROR w tearDown (PermissionError na `stan.db`, ResourceWarning „unclosed database”) oraz FAIL asercji 3 pól (kontrakt ma 4).
- Odtworzono na Linuksie: `main()` nie zamykał połączeń. Naprawiono: `Technik.zamknij()`, `main()` z `try/finally`, `tearDown` zamyka blokadę.
- **0.1.8-p3** (`odbior-technik-0.1.8/poprawka-p3/`): SHA-256 `6c44afd1…`. Testy 72 + 15 + 25 + 4 + 3 = **119**, kody wyjścia 0. Manifest 26/26 OK. Test regresji wykrywa ResourceWarning na p2.
- Nie uruchamiano nowej próby na ASUS-ie. Nie wdrażano produkcyjnie.
- Status: **DONE (ETAP)**. Następny krok: niezależny odbiór p3 przez Dorotę; ACK w PR po zgodzie Tomka.

## KOP-TECH-SEC-01 — projekt poprawek po audycie niezależnym (27.12.2026)
- Wynik: **DONE (projekt i analiza)**. Dokumenty: `02_RAPORTY/KOP-TECH-SEC-01/PROJEKT_POPRAWEK.md`, `PROBA_WINDOWS_projekt.md`, dowody w `dowody/`.
- Najpoważniejsze ustalenia: F1 (stan, zgody i sesja w jednej bazie zapisywalnej przez konto programu); F2 (skrót pomija `__pycache__`, potwierdzone laboratorium); F3 (TOCTOU między fazami, każda faza czyta `kod.py` od nowa).
- Zaproponowano: rozdział trzech kont (RUN / ADMIN / TEST), osobną bazę zatwierdzeń tylko do odczytu dla RUN, szablon NTFS (niezastosowany), izolację testów (konto, Job Object; AppContainer jako następny etap), kryteria K1-K9.
- Nie wykonano: instalacji, uruchamiania TECHNIKA, testów propozycji, zmian NTFS/rejestru/kont, odczytu kluczy. Paczka 0.1.8-p3 bez zmian.
- Niezweryfikowane na Windows: zachowanie NTFS wobec `0o600`, otwarcie bazy `mode=ro` w katalogu tylko-do-odczytu, AppContainer z Pythonem, junctions, limity Job Objects.
- Produkcja: STOP. Próba na ASUS-ie: wymaga nowej zgody.

## KOP-TECH-SEC-01 — paczka 0.1.8-p4 (27.12.2026): STATUS W TOKU
- Paczka: `02_RAPORTY/KOP-TECH-SEC-01/poprawka-p4/KOP-TECH-01_Technik_v0.1.8-p4.zip`, SHA-256 `0ee4f83ef236e51e146ffb0c44a5042997ec6f60bc90c07021ebe3fdeb4e95ae`. Manifest 25/25 OK na czystym rozpakowaniu.
- Wdrożono: F1 (zatwierdzenia w `zatwierdzenia.db`, rola run ro), F2 (lista zamknięta plików, bez bytecode), F3 (jeden odczyt, wykonanie z bajtów), separacja podpisu (`podpisujacy.py`, rola run bez klucza), izolacja testów (TEMP + Job Object, NIEZWERYFIKOWANE), kod zgody 16 znaków, STOP w zatwierdzeniach, CLI z rolami.
- Zestaw: `testy/test_bezpieczenstwo_p4.py` (20 testów + 1 acceptance K4); istniejące testy dopasowane mechanicznie.
- NIE uruchomiono (zakaz zlecenia). Wynik: oczekiwany zgodnie z `KRYTERIA_ODBIORU_p4.md`; audytor uruchamia i zgłasza.
- Produkcja: STOP. Próba ASUS: nie wykonana, wymaga kont, ACL i zgody Tomka.
