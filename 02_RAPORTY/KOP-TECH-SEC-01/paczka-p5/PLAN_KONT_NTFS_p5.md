# Docelowy plan separacji kont i uprawnień NTFS (KOP-TECH-MULTI-03, punkty 1–2)

**Stan: PROJEKT. Nic nie zostało wykonane na ASUS ani na maszynie testowej.** Identyfikatory SID nie są wymyślone: każdy SID `<SID_xxx>` ustala administrator po utworzeniu konta. Nazwy kont są konwencją projektu, nie wpisami systemu.

## 1. Konta i ich rola
| Konto | Rola | Co wykonuje | Czego NIE może |
|---|---|---|---|
| **KOP-RUN** | wykonawcze | `technik.py --rola run` (pętla), zapis stanu i wyjścia, prośby do podpisującego i rejestru zużyć | zapisywać zatwierdzeń, katalogu programu, klucza, rejestru zużyć, odpowiedzi podpisu |
| **KOP-ADM** | administracyjne (konsola) | `technik.py --rola admin` (zgoda, sesja, testuj*, zainstaluj, wycofaj, przywroc, wznow, przeglad) | czytać klucza podpisu; uruchamiać pętli RUN |
| **KOP-TST** | testy propozycji (przyszłość) | kod propozycji wyłącznie w katalogu tymczasowym | czytać cokolwiek z `run\`, `zatwierdzone\`, `podpis\` |
| **KOP-SIG** | podpis i rejestr zużyć | `podpisujacy.py uruchom` | uruchamiać rdzenia; zapisywać do `run\` poza `podpis\odpowiedzi` i `podpis\zuzycia\odpowiedzi` |

\* `testuj` w pierwszej próbie jest zablokowany (`KOP_PROBA_PIERWSZA=1`). Konto KOP-TST zostaje zaprojektowane, ale nie jest używane do czasu osobnej decyzji.

## 2. Układ katalogów i macierz uprawnień
Wszystkie katalogi poza `C:\KOPARKA\...` bez zmian. `zatwierdzone` NIE może leżeć w `program` ani w `run`.

| Ścieżka | Właściciel / zapis | Odczyt | Brak dostępu | Uwagi |
|---|---|---|---|---|
| `C:\KOPARKA\program\` | KOP-ADM (F) | KOP-RUN (RX), KOP-SIG (RX), KOP-ADM | KOP-TST, zleceniodawcy | kod programu i wbudowane umiejętności |
| `C:\KOPARKA\zatwierdzone\` | KOP-ADM (F) | KOP-RUN (R), KOP-ADM | KOP-TST, KOP-SIG | `zatwierdzenia.db`, `umiejetnosci\`, `archiwum\`, `STOP` |
| `C:\KOPARKA\run\` | KOP-RUN (M) | KOP-ADM (R) | KOP-TST, KOP-SIG | `stan.db`, `zapotrzebowania\`, `propozycje\` (ADM: M) |
| `C:\KOPARKA\run\skrzynka\wejscie\` | zleceniodawcy (W, dopisywanie) | KOP-RUN (R) | pozostali | bez prawa usuwania |
| `C:\KOPARKA\run\skrzynka\wyjscie\` | KOP-RUN (M) | zleceniodawcy (R) | pozostali | |
| `C:\KOPARKA\run\podpis\zadania\` | KOP-RUN (M), KOP-SIG (M) | KOP-RUN, KOP-SIG | pozostali | żądania `.req` |
| `C:\KOPARKA\run\podpis\odpowiedzi\` | KOP-SIG (M) | KOP-RUN (R) | KOP-ADM | `.sig`; **RUN bez zapisu** (P4-01) |
| `C:\KOPARKA\run\podpis\zuzycia\` | KOP-RUN (M), KOP-SIG (M) | KOP-RUN, KOP-SIG | pozostali | żądania zużycia |
| `C:\KOPARKA\run\podpis\zuzycia\odpowiedzi\` | KOP-SIG (M) | KOP-RUN (R) | KOP-ADM | `.ok` / `.dup`; **RUN bez zapisu** (P4-03) |
| `C:\KOPARKA\podpis\` | KOP-SIG (F) | KOP-SIG | KOP-RUN, KOP-ADM, KOP-TST | `podpis.key`, `rejestr_zuzyc.txt` (tylko dopisywanie) |
| `C:\KOPARKA\test-tmp\` | KOP-TST (F) | KOP-TST | pozostali | przyszłość |

Szablon icacls (SID-y do podstawienia; `/inheritance:r` usuwa dziedziczone ACE; `(OI)(CI)` dziedziczy na podkatalogi; litery `F M RX R W` wg dokumentacji icacls):
```
icacls C:\KOPARKA\program                 /inheritance:r /grant:r <SID_ADM>:(OI)(CI)F <SID_RUN>:(OI)(CI)RX <SID_SIG>:(OI)(CI)RX
icacls C:\KOPARKA\zatwierdzone            /inheritance:r /grant:r <SID_ADM>:(OI)(CI)F <SID_RUN>:(OI)(CI)R
icacls C:\KOPARKA\run                     /inheritance:r /grant:r <SID_RUN>:(OI)(CI)M <SID_ADM>:(OI)(CI)R
icacls C:\KOPARKA\run\podpis\zadania      /inheritance:r /grant:r <SID_RUN>:(OI)(CI)M <SID_SIG>:(OI)(CI)M
icacls C:\KOPARKA\run\podpis\odpowiedzi   /inheritance:r /grant:r <SID_SIG>:(OI)(CI)M <SID_RUN>:(OI)(CI)R
icacls C:\KOPARKA\run\podpis\zuzycia      /inheritance:r /grant:r <SID_RUN>:(OI)(CI)M <SID_SIG>:(OI)(CI)M
icacls C:\KOPARKA\run\podpis\zuzycia\odpowiedzi /inheritance:r /grant:r <SID_SIG>:(OI)(CI)M <SID_RUN>:(OI)(CI)R
icacls C:\KOPARKA\podpis                  /inheritance:r /grant:r <SID_SIG>:(OI)(CI)F
icacls C:\KOPARKA\test-tmp                /inheritance:r /grant:r <SID_TST>:(OI)(CI)F
```
Uwaga o SQLite (dokumentacja sqlite.org, „Temporary Files”): dziennik `-journal` leży w katalogu bazy, więc `run\` wymaga zapisu dla KOP-RUN. Dlatego `stan.db` jest w `run\`, a `zatwierdzenia.db` w `zatwierdzone\` (zapis tylko KOP-ADM).

## 3. Kryteria odbioru ACL (weryfikacja administratora, bez zmian w systemie poza wdrożeniem)
Dla każdej ścieżki z tabeli: (a) `icacls <ścieżka>` nie zawiera ACE dla kont spoza kolumny „Odczyt/Zapis”; (b) brak dziedziczenia z katalogu nadrzędnego (`(I)`); (c) ACE zgodne z macierzą co do litery uprawnień. Wynik zapisany przed i po wdrożeniu (`icacls ... > acl_*.txt`) i porównany — różnica poza macierzą = STOP.

## 4. Zasady kolejności uruchamiania
1. Konta i ACL zatwierdzone przez Tomka (decyzja).
2. `podpisujacy.py init` jako KOP-SIG — klucz powstaje w `podpis\`; `init` nie nadpisuje.
3. `podpisujacy.py uruchom` jako KOP-SIG z `--cel` (wymagane), `--zuzycia`, `--rejestr`.
4. `technik.py --rola admin ... status` jako KOP-ADM (inicjalizacja zatwierdzeń).
5. `technik.py --rola run ... petla` jako KOP-RUN. RUN bez podpisującego: publikacja zablokowana; bez klienta zużyć: zmiany zablokowane (fail closed).
6. Przed krokiem 5 sprawdzić, że podpisujący działa (log `{"podpisane":...}`).

## 5. Granice tego planu (co NIE jest zamknięte)
- Tożsamość żądającego podpisu/zużycia opiera się na ACL katalogu zadań, nie na uwierzytelnieniu procesu. Pełne zamknięcie = nazwany potok z kontrolą SID klienta (do potwierdzenia, MS: `GetNamedPipeClientProcessId`, `ImpersonateNamedPipeClient`, ACL potoku) — osobny etap.
- Każdy proces działający jako KOP-RUN może wysłać żądanie w dozwolonych typach i celach. To jest akceptowany zakres ryzyka do odbioru.
- Zatwierdzone umiejętności działają z prawami KOP-RUN (proces, nie piaskownica). To ograniczenie architektury; zob. ZAMKNIECIE_LUK_I_WDROZENIE.md.
