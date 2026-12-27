# Zamknięcie pozostałych luk, wdrożenie etapowe, testy negatywne i wycofanie (KOP-TECH-MULTI-03, punkty 3–4)

**Produkcja: STOP.** Ten dokument opisuje, co trzeba zrobić, zanim cokolwiek trafi na produkcję. Nie wykonano żadnej z tych czynności.

## A. Projekt zamknięcia luk (punkt 3)

### A1. Autoryzacja podpisu i zużyć (P4-01, P4-03, #1, #4, #6)
- Cel: żadne żądanie nie dostaje podpisu ani zużycia od procesu, który nie jest KOP-RUN.
- Wymaga: nazwany potok `\\.\pipe\KOP-SIG` z ACL dla SID KOP-RUN; podpisujący odczytuje identyfikator klienta (`GetNamedPipeClientProcessId`) i odrzuca inne SID. Potok zastępuje katalogi `zadania/` jako kanał.
- Status w p5: katalogi z ACL (kanał plikowy). Przejście na potok = osobny etap z testem negatywnym N5 (poniżej).

### A2. Izolacja testów propozycji (P4-02, #2, #11)
- Cel: kod propozycji nie ma dostępu do kluczy, zatwierdzeń ani `run\`.
- Wymaga: konta KOP-TST (bez praw do innych katalogów), proces wstrzymany + Job Object (1 proces, 256 MiB), AppContainer bez zdolności sieciowych (do potwierdzenia wsparcia wersji Windows).
- Stan: BLOCKED. Testy propozycji są zakazane w pierwszej próbie (P4-05). Projekt własny: wstrzymany start nie jest w dokumentacji MS ogólnym wzorcem (tylko dla `JOB_OBJECT_SECURITY_ONLY_TOKEN`).

### A3. Zatwierdzone umiejętności z prawami RUN (#3, #5, #7)
- Ograniczenie architektury: kod zatwierdzony działa jako proces KOP-RUN. Zapis do `zatwierdzenia.db` jest zablokowany przez ACL, nie przez mode=ro.
- Zamknięcie: STOP i zatwierdzenia w katalogu, do którego RUN ma tylko odczyt (macierz PLAN_KONT_NTFS_p5 §2). `_cofnij` z `stan.db` ogranicza się do wiersza zgody ze zużyciem w rejestrze podpisującego (do wdrożenia w kolejnym etapie).

### A4. Podpis: wykrywanie klucza i ACL (#9, #10)
- Klucz tylko w `C:\KOPARKA\podpis\` z ACL KOP-SIG. Na Windows tryb `0o600` nie chroni (dokumentacja Python: `os.chmod` obsługuje na Windows tylko flagę read-only) — ochrona = ACL.
- `.sig` nie jest weryfikowany przez klienta (klient nie zna klucza); to świadoma granica, nie błąd.

### A5. Stabilność (#8, #13, #14)
- Zamknięte w kodzie (p5): rozmiar przed odczytem, błędy per zadanie, archiwum po zatwierdzeniu, brak migawki → BLOCKED.

## B. Wdrożenie etapowe (punkt 4)

| Etap | Warunek wejścia | Czynności | Kryterium wyjścia | Wycofanie |
|---|---|---|---|---|
| E0 | odbiór paczki p5 przez Dorotę | decyzja Tomka o kontach i ACL | pisemna zgoda | — |
| E1 | E0 | konta i ACL na **maszynie testowej** (nie ASUS, nie produkcja): wg PLAN_KONT_NTFS §2; `icacls` przed/po | macierz zgodna co do litery; N1–N4 zaliczone | przywrócenie ACL z zapisu `acl_przed_*.txt` (`icacls <ścieżka> /restore`) |
| E2 | E1 | pełny zestaw testów negatywnych N1–N10 (poniżej) | wszystkie N zaliczone (odmowa tam, gdzie oczekiwana) | jak E1 |
| E3 | E2 + zgoda Tomka na próbę | próba ASUS wg PROBA_WINDOWS (sekcja 0: zakazy, kolejność, `KOP_PROBA_PIERWSZA=1`) | zgodnie z PROBA §5 | STOP (`stop` jako admin), zatrzymanie podpisującego, przywrócenie ACL |
| E4 | E3 zaliczona + decyzja Tomka | produkcja | — | j.w. |

Każdy etap kończy się zapisem: `icacls` przed i po, logi, SHA-256, decyzja.

## C. Testy negatywne (punkt 4; wykonuje audytor, nie na produkcji)
| Nr | Czynność | Oczekiwane | Dowód |
|---|---|---|---|
| N1 | KOP-RUN zapisuje do `zatwierdzone\zatwierdzenia.db` | odmowa dostępu | log `icacls`, błąd systemu |
| N2 | KOP-RUN zapisuje do `podpis\` (klucz, rejestr) | odmowa dostępu | j.w. |
| N3 | KOP-RUN zapisuje do `run\podpis\odpowiedzi\` (sfałszowany `.sig`) | odmowa; klient nie przyjmuje | j.w.; test `test_sfalszowany_sig...` |
| N4 | KOP-RUN zapisuje do `run\podpis\zuzycia\odpowiedzi\` (`.ok`) | odmowa | j.w. |
| N5 | proces inny niż KOP-RUN wysyła żądanie podpisu/zużycia | odrzucone (po wdrożeniu potoku); do tego czasu: ACL katalogu zadań | log podpisującego |
| N6 | żądanie podpisu z typem spoza listy (`FALSZYWY`) | odrzucone, brak `.sig` | test `test_typ_niedozwolony_odrzucony` |
| N7 | żądanie podpisu z celem spoza `--cel` | odrzucone | test `test_cel_spoza_konfiguracji_odrzucony` |
| N8 | drugie zużycie tej samej zgody | `ZGODA_ZUZYTA`, zmiana nie rusza | test `test_zuzycie_blokuje_zmiane`, `test_rejestr_zuzyc...` |
| N9 | `testuj` z `KOP_PROBA_PIERWSZA=1` | `PermissionError` | test `test_testy_zablokowane_w_pierwszej_probie` |
| N10 | `zatwierdzone` wskazane wewnątrz katalogu instalacji | instalator odmawia | kod `instaluj.py` (`zat == cel` / zagnieżdżenie) |
| N11 | start bez `--zatwierdzone` / bez `KOP_DEV` | BLOCKED | test `test_brak_zatwierdzonych_bez_dev_zablokowany` |
| N12 | `wznow` bez klawiatury lub z roli RUN | BLOCKED | test `test_run_nie_zdejmuje_stopu`, `test_zatwierdzenia_wymagaja_klawiatury` (test_technik.py, klasa Konsola) |
| N13 | wstrzymanie procesu Windows: uruchomienie bez przydziału do Job | proces nie rusza | BLOCKED: wymaga Windows |

## D. Wycofanie zmian (punkt 4)
1. Zatrzymać: `technik.py --rola admin --dane ... --zatwierdzone ... stop`; zatrzymać podpisującego (proces KOP-SIG).
2. Przywrócić ACL z zapisów `acl_przed_*.txt` (`icacls <ścieżka> /restore <plik>`).
3. Zachować kopię `zatwierdzenia.db`, `stan.db`, `rejestr_zuzyc.txt` do analizy (nie usuwać).
4. Usunąć zainstalowany program poza kopiami danych dopiero po decyzji Tomka. Brak zmian w rejestrze (program go nie używa).
5. Dowód wycofania: logi, `icacls` po przywróceniu, SHA-256 zapisanych kopii.

## E. Zakazy operacyjne (obowiązują do odbioru)
- Żadnej instalacji i żadnego uruchamiania na ASUS bez zgody Tomka.
- Żadnych zmian kont, ACL ani rejestru poza E1 na maszynie testowej, po zgodzie Tomka.
- Żadnego dostępu do rzeczywistych kluczy ani danych prywatnych.
- Testy propozycji tylko na syntetycznych danych i tylko poza ASUS.
