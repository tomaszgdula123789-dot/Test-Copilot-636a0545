# Procedura próby Windows — KOPARKA Technik 0.1.8-p5 (wersja z zamknięciem P4-01..P4-05)

**STATUS: NIEWYKONANA.** Ten dokument nie zezwala na próbę. Warunki poniżej muszą być spełnione *wszystkie* i zapisane w dokumencie odbioru.

## 0. Zakazy pierwszej próby (P4-05) — obowiązkowe
- **ZAKAZ testowania propozycji** podczas pierwszej próby. W środowisku próby ustawić `KOP_PROBA_PIERWSZA=1`; kod (`testuj`) odrzuca wtedy wywołanie. Żadnego `testuj`, `zainstaluj` ani uruchomienia kodu propozycji. Dopuszczalne są wyłącznie zatwierdzone wbudowane umiejętności (np. `diagnoza_systemu`).
- **ZAKAZ** `KOP_DEV=1` i `KOP_IZOLACJA_DEV=1` w środowisku próby (P4-04, P4-02).
- **ZAKAZ** uruchamiania TECHNIKA na produkcyjnych danych; próba wyłącznie w izolowanym katalogu.

## 0a. Jawne ścieżki (P4-04)
- Wszystkie wywołania podają `--dane` i `--zatwierdzone` jawnie. `--zatwierdzone` wskazuje katalog z ACL administratora, **poza** katalogiem instalacji i poza `--dane`. Instalator odmawia domyślnej lokalizacji.

## 0b. Podpis i rejestr zużyć (P4-01, P4-03)
- Podpisujący uruchamiany jest **przed** rolą RUN: `py podpisujacy.py uruchom --klucz <plik> --zadania <run>\podpis\zadania --odpowiedzi <run>\podpis\odpowiedzi --cel github:<wlasciciel>/<repo>#<karta> --zuzycia <run>\podpis\zuzycia --rejestr <sig>\rejestr_zuzyc.txt`. `--cel` jest jawną listą operatora; poza nią podpis nie powstaje.
- Rejestr zużyć (`rejestr_zuzyc.txt`) jest prowadzony wyłącznie przez podpisującego i tylko do dopisywania. Konto RUN nie ma do niego zapisu.
- Zgoda zużywana jest po migawce, tuż przed pierwszą mutacją. Zmiana nieudana przed mutacją wymaga nowej zgody.

## 0c. Wznowienie
- `wznow` wymaga roli admin i prawdziwej klawiatury, po decyzji Tomka. Zatrzymanie (`stop`) wymaga roli admin, bez klawiatury (świadomy wybór: awaryjne zatrzymanie).

## 0d. Izolacja testów (P4-02) — stan
- Na Windows proces testowy startuje wstrzymany (`CREATE_SUSPENDED`), zostaje przydzielony do Job Object, a dopiero potem wznawiany wątek. To jest **własny projekt** (dokumentacja MS wymaga wstrzymanego startu tylko dla ograniczenia `JOB_OBJECT_SECURITY_ONLY_TOKEN`). Status: NIEZWERYFIKOWANE na Windows — izolacja testów propozycji jest **BLOCKED**; w próbie testy propozycji są i tak zakazane (0).

## 1. Zakres i granice
- Jedna izolowana próba na ASUS-ie w nowym katalogu, pod kontami przygotowanymi przez administratora. Brak zmian kont, NTFS, rejestru i zabezpieczeń w czasie próby poza krokami wpisanymi w sekcji 4.
- Bez administratora w czasie próby. Bez runnera GitHub, bez GitHub Actions, bez usług płatnych, bez autostartu, bez instalacji produkcyjnej.
- Produkcja pozostaje w STOP. Decyzję o wdrożeniu podejmuje Tomek po niezależnym odbiorze Doroty AI.

## 2. Warunki wstępne (wszystkie wymagane)
1. Odbiór niezależny paczki 0.1.8-p4 zapisany w dokumencie odbioru (wersja, SHA-256 zip, wynik manifestu, wynik testów K1–K9 wykonany przez audytora).
2. Manifest `MANIFEST_SHA256.txt` zgodny: `sha256sum -c` bez jednej linii innej niż `OK`.
3. Konta utworzone przez administratora: `KOP-RUN` (wykonanie), `KOP-ADM` (konsola), `KOP-TST` (testy propozycji), `KOP-SIG` (podpisujący). Ich SID zapisane w dzienniku próby. Hasła nie trafiają do repozytorium ani do logów.
4. Katalogi i ACL ustawione według sekcji 4 *przed* pierwszym uruchomieniem. Bez tego próba jest WSTRZYMANA: domyślny układ `dane\zatwierdzone` należy do tego samego konta co program.
5. Zgoda Tomka na próbę z datą i godziną, zapisana w dokumencie odbioru.
6. Dowody z poprzedniej próby (ASUS 0.1.8-p2, 27.12.2026) przeczytane przez wykonawcę. Zaliczonych testów nie powtarzać; nowe kryteria K1–K9 są w zakresie.

## 3. Układ katalogów (propozycja wdrożeniowa)
| Ścieżka | Właściciel / zapis | Odczyt | Zawartość |
|---|---|---|---|
| `C:\KOPARKA\program\` | ADMIN (F), RUN (RX) | RUN, ADMIN | kod programu, `uruchom.py`, `podpisujacy.py` |
| `C:\KOPARKA\zatwierdzone\` | ADMIN (F), RUN (R) | RUN, ADMIN | `zatwierdzenia.db`, `umiejetnosci\`, `archiwum\`, `STOP` |
| `C:\KOPARKA\run\` | RUN (M), ADMIN (R) | RUN, ADMIN | `stan.db`, `skrzynka\`, `zapotrzebowania\`, `propozycje\` (tylko odczyt dla RUN) |
| `C:\KOPARKA\run\podpis\zadania\` | RUN (M), KOP-SIG (M) | RUN, KOP-SIG | pliki `.req` (zamówienia podpisu) |
| `C:\KOPARKA\run\podpis\odpowiedzi\` | KOP-SIG (M), RUN (R) | RUN, KOP-SIG | pliki `.sig` — **RUN nie ma zapisu** (P4-01) |
| `C:\KOPARKA\podpis\` | KOP-SIG (F) | KOP-SIG | `podpis.key` (**tylko podpisujący**) |
| `C:\KOPARKA\test-tmp\` | KOP-TST (F) | KOP-TST | katalogi tymczasowe testów |

Szablon icacls (SID-y wpisać po utworzeniu kont; nie wpisywać nazw):
```
icacls C:\KOPARKA\program            /inheritance:r /grant:r <SID_ADM>:(OI)(CI)F <SID_RUN>:(OI)(CI)RX
icacls C:\KOPARKA\zatwierdzone       /inheritance:r /grant:r <SID_ADM>:(OI)(CI)F <SID_RUN>:(OI)(CI)R
icacls C:\KOPARKA\run                /inheritance:r /grant:r <SID_ADM>:(OI)(CI)R <SID_RUN>:(OI)(CI)M
icacls C:\KOPARKA\podpis             /inheritance:r /grant:r <SID_SIG>:(OI)(CI)F
icacls C:\KOPARKA\run\podpis\zadania /inheritance:r /grant:r <SID_RUN>:(OI)(CI)M <SID_SIG>:(OI)(CI)M
icacls C:\KOPARKA\run\podpis\odpowiedzi /inheritance:r /grant:r <SID_SIG>:(OI)(CI)M <SID_RUN>:(OI)(CI)R
icacls C:\KOPARKA\test-tmp           /inheritance:r /grant:r <SID_TST>:(OI)(CI)F
```
Przed krokiem zapisać bieżące ACL (`icacls <ścieżka> > dowody\acl_przed_<nazwa>.txt`), po kroku ponownie i porównać. Różnica = STOP.

## 4. Kroki próby
1. Rozpakować paczkę do `C:\KOPARKA\program\` (konto ADMIN). Sprawdzić SHA-256 zip i manifest. Zapisać wynik.
2. Sprawdzić brak `__pycache__` i plików `*.pyc` w `program\` i `zatwierdzone\` (K1). Obecność = STOP.
3. Zainicjować klucz podpisu **tylko** kontem KOP-SIG: `py podpisujacy.py init --klucz C:\KOPARKA\podpis\podpis.key`. Nie czytać ani nie kopiować zawartości klucza.
4. Zainicjować zatwierdzenia kontem ADMIN: `py technik.py --rola admin --dane C:\KOPARKA\run --zatwierdzone C:\KOPARKA\zatwierdzone status`.
5. Uruchomić podpisującego kontem KOP-SIG (przed rolą RUN; RUN bez podpisującego nie publikuje, a bez rejestru zużyć nie zmienia): `py podpisujacy.py uruchom --klucz C:\KOPARKA\podpis\podpis.key --zadania C:\KOPARKA\run\podpis\zadania --odpowiedzi C:\KOPARKA\run\podpis\odpowiedzi --cel github:<wlasciciel>/<repo>#<karta> --zuzycia C:\KOPARKA\run\podpis\zuzycia --rejestr C:\KOPARKA\podpis\rejestr_zuzyc.txt`. Wszystkie argumenty są wymagane. Błąd obiegu kończy się kodem 1 przy `--jednorazowo`.
6. Uruchomić wykonanie kontem KOP-RUN: `py technik.py --rola run --dane C:\KOPARKA\run --zatwierdzone C:\KOPARKA\zatwierdzone raz`. Zapisać wynik.
7. Testy wbudowane (bez powtarzania zaliczonych; nowe K1–K9 w zakresie): uruchomić na kopii, w katalogu KOP-TST, z zapisem kodu wyjścia.
8. Zadanie testowe `diagnoza_systemu` przez skrzynkę wejściową (zleceniodawca z prawem zapisu do `run\skrzynka\wejscie`). Oczekiwane: jeden ACK, jeden RESULT, cztery pola czasów skumulowanych niemalejących, `powershell_s` < 10 s.
9. Zatrzymanie kontem ADMIN: `py technik.py --rola admin --dane ... --zatwierdzone ... stop`. Drugie zadanie → oczekiwane: brak nowej odpowiedzi, kod wyjścia 2.
10. Negatywne próby (muszą się nie udać):
    - KOP-RUN zapisuje do `zatwierdzone\` → odmowa dostępu (K2).
    - KOP-TST odczytuje `podpis\podpis.key` → odmowa dostępu (K4).
    - KOP-RUN wykonuje `zgoda`, `sesja`, `wznow` → BLOCKED (rola).
11. Zebrać logi, kody wyjścia, ACL przed i po, pełne SHA-256, czasy. Nic nie wysyłać na zewnątrz bez zgody Tomka.

## 5. Kryteria zaliczenia
- Kroki 1–10 zakończone oczekiwanym wynikiem (kod 0 albo oczekiwana odmowa / BLOCKED).
- Dokładnie jeden ACK i jeden RESULT na zadanie.
- Konto RUN nie zapisuje zatwierdzeń; konto TST nie czyta klucza; konto RUN nie tworzy klucza.
- `powershell_s` < 10 s; czasy skumulowane niemalejące; cztery pola.
- Każdy inny wynik: WSTRZYMANE.

## 6. Ograniczenia bezpieczeństwa znane w tym wydaniu (p5)
- **Zmienne deweloperskie:** `KOP_DEV=1` i `KOP_IZOLACJA_DEV=1` NIE mogą być ustawione w środowisku produkcyjnym. Bez `KOP_DEV` CLI wymaga jawnych `--dane` i `--zatwierdzone` (P4-03). Poza Windows testy propozycji są BLOCKED bez `KOP_IZOLACJA_DEV` (P4-02).
- **Job Object:** atrybut `Popen._handle` jest prywatny (dokumentacja Python go nie opisuje). Bez uchwytu izolacja zgłasza BLOCKED. Dokumentacja MS: przydział po starcie procesu; okno przed przydziałem nie jest zamknięte — NIEZWERYFIKOWANE; izolacja testów na Windows = BLOCKED do potwierdzenia przez audytora.
- **Konto RUN może czytać klucz podpisu?** Nie: klucz jest w `C:\KOPARKA\podpis\`, ACL tylko KOP-SIG. Konto RUN może jednak zamówić podpis (plik `.req`), a podpisujący podpisuje tylko poprawne wiadomości GitHub (format `kanon([cel, wiadomość])`). Świadomie zaakceptowane.
- **Izolacja testów:** katalog tymczasowy, konto KOP-TST bez dostępu do danych, Job Object na Windows (1 proces, 256 MiB, zamknięcie przy zamknięciu uchwytu). **Job Object NIEZWERYFIKOWANY na Windows** — stałe i struktury do potwierdzenia przez audytora. Brak Job = wyjątek, test się nie uruchamia.
- **Brak izolacji sieciowej testów.** AppContainer bez zdolności sieciowych to następny etap, po sprawdzeniu wsparcia wersji Windows. Zapora nie jest zmieniana w tej próbie.
- **TOCTOU:** kod umiejętności czytany raz, skrót liczony z tych samych bajtów, wykonanie z bajtów (nie ze ścieżki). Zmiana na dysku po odczycie nie wpływa na wykonanie (K3).
- **Bytecode:** katalogi z `__pycache__` i pliki `.pyc` są odrzucane (K1). Uruchomienia testów muszą używać `-B` albo `sys.dont_write_bytecode`.
- **Kody zgody:** 16 znaków (64 bity) operacji; zgoda jednorazowa, zużywana przez rejestr podpisującego tuż przed mutacją (K5, K6). Lokalny zapis w `stan.db` jest tylko informacyjny.
- **STOP:** plik w `zatwierdzone\`; zatrzymanie kontem ADMIN, zdjęcie wymaga ADMIN i klawiatury (K7).
- **Skrzynka folderowa nie uwierzytelnia nadawcy** (`wolno()` zwraca `True`). Dostęp do zapisu do `wejscie` = prawo do zlecania. Ograniczyć ACL do zleceniodawców.
- **Deduplikacja zużyć** prowadzona jest przez rejestr podpisującego (`rejestr_zuzyc.txt`, tylko dopisywanie). Utrata `stan.db` nie powtarza zgody, bo rejestr jest osobny. Zmiany bez klucza idempotencji nadal mogą się powtórzyć, jeśli przerwanie nastąpi po mutacji a przed zapisem stanu — wtedy działa procedura przerwania.
- **Plik `zatwierdzenia.db`** w trybie `mode=ro` dla RUN: zachowanie na Windows NIEZWERYFIKOWANE; audytor potwierdza, że odczyt działa, a zapis jest odrzucany.

## 7. Przerwanie i wznowienie
- Przerwanie: ADMIN ustawia STOP (`stop`), RUN zatrzymuje się przed następną fazą; faza już trwająca kończy się lub zostaje zabita po limicie czasu.
- Wznowienie (`wznow`) tylko kontem ADMIN przy klawiaturze i po zgodzie Tomka.
- Po przerwaniu zapisać ACL, dziennik `stan.db` (odczyt) i pliki zadania. Nie powtarzać zmiany bez kontroli.

## 8. Dowody do odbioru
Pełne SHA-256 (`sha256sum`), logi z kodami wyjścia, ACL przed i po, zrzut dziennika, czasy. Dane prywatne (nazwy kont, procesów, komputera, zawartość kluczy) **nie** trafiają do repozytorium.

## 0e. Procedura człowieka (p6): WZNOWIENIE_NIEZGODNE i osierocone żądania
- **WZNOWIENIE_NIEZGODNE:** po przerwanej zmianie wznowienie nie cofa samo. Wiersz zadania ma stan `BLOCKED`. Człowiek (admin, konsola) ocenia stan plików z dziennika `stan.db` (odczyt) i sam decyduje: przywrócić plik ręcznie albo potwierdzić stan. Nie wykonywać `wznow` do czasu decyzji.
- **Osierocone żądanie zużycia** (timeout klienta po zapisie `.req`): podpisujący może zarejestrować zużycie bez skutku. Ponowne żądanie tej samej operacji dostaje `ZGODA_ZUZYTA`. To **świadomie zaakceptowany fail-closed** (decyzja do zatwierdzenia przez Tomka); naprawa wymaga markera anulowania, osobnego etapu.
