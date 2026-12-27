# KOP-TECH-SEC-01 — projekt poprawek TECHNIK 0.1.8-p3 (audyt niezależny)

**STATUS: DONE (projekt i analiza).** Implementacja i weryfikacja na Windows: poza tym etapem. Nie wykonywano instalacji, uruchamiania TECHNIKA, testów propozycji ani zmian NTFS, rejestru czy kont. Nie odczytywano kluczy ani tokenów (nie otwierano `podpis.key`).

**Zachowana wersja:** `KOP-TECH-01_Technik_v0.1.8-p3.zip`, SHA-256 `6c44afd18ae4e0860fde9cf146b23a4b5b986eab99753864f863f69ae94864d5`. Pełne SHA-256 wszystkich analizowanych plików: `dowody/SHA256_artefakty.txt`.

**Produkcja: STOP.** Decyzję o wdrożeniu podejmuje Tomek po niezależnym odbiorze Doroty AI.

Numery linii odnoszą się do `technik.py` z paczki p3, chyba że podano inaczej.

---

## 1. Wykryte problemy (potwierdzone w kodzie)

| ID | Waga | Problem | Dowód w kodzie | Potwierdzenie |
|---|---|---|---|---|
| F1 | KRYTYCZNA | Stan, zgody, sesja i katalog umiejętności leżą w **jednym pliku `stan.db`** zapisywanym przez to samo konto, które uruchamia program. Konto programu może wpisać `sesja` = PELNY, dopisać `zgody`, wstawić `propozycje` = PRZETESTOWANA albo `umiejetnosci`. Ominie wtedy konsolę, zgodę i przegląd. | Tabele: `zgody` 428, `umiejetnosci` 429, `propozycje` 430, `sesja` 432. Zapisy: `ustaw_sesje` 555, `zgoda` 983-990, `zainstaluj` 948-950. | Zachowanie wynika z kodu (brak dodatkowej ochrony wpisów). Dokumentacja SQLite: dziennik `-journal` leży w tym samym katalogu co baza, więc konto zapisujące bazę musi mieć zapis w jej katalogu. Nie da się więc chronić samego pliku bazy przed tym kontem. |
| F2 | WYSOKA | **Skrót pomija `__pycache__`.** Program ładuje `kod.py` przez importlib, a `-B` blokuje tylko *zapis* `.pyc`, nie odczyt. Podrzucony `.pyc` z pasującym mtime i rozmiarem wykona się mimo niezmienionego skrótu. | Wykluczenie: `pliki_folderu` 234. Ładowanie: `uruchom.py` 5-9. Wywołanie `-I -B`: `faza` 580. | **Potwierdzone laboratorium** (syntetyczny katalog): podrzucony bytecode wykonał się (`wynik wykonania: EVILL`), skrót folderu był niezmieniony. Dowód: `dowody/pyc_lab_skrypt_i_wynik.txt`. Dokumentacja Python: `-B` = „won't try to write .pyc files”. |
| F3 | WYSOKA | **TOCTOU między sprawdzeniem skrótu a wykonaniem.** `wczytaj` sprawdza skrót raz na obsługę zadania. Każda faza (`migawka`, `wykonaj`, `sprawdz`, `cofnij`) to nowy proces, który czyta `kod.py` od nowa z tej samej ścieżki. Nic nie kontroluje zgodności między fazami. | `wczytaj` 564-574; `faza` 575-591; `_obsluz` 715-745; `_wykonaj` 765-797; `_napraw` 748-763 (ponowne `wczytaj`). | Wynika z kodu. Katalog umiejętności jest w katalogu danych użytkownika (`dane\umiejetnosci\nazwa@hash`, linia 940) lub w katalogu programu (`TU\umiejetnosci`, linia 570). Oba są zapisywalne przez konto (instalator kopiuje program do `%USERPROFILE%`, `instaluj.py` 77, 86, 92). |
| F4 | ŚREDNIA | **Izolacja testów propozycji jest tylko nazwą.** `testuj` uruchamia kod w katalogu tymczasowym tym samym kontem, z tym samym dostępem do plików, sieci i ścieżek `dane\`. `{TEST}` to tylko ścieżka do katalogu tymczasowego. | `testuj` 852-927; `piaskownica` = `mkdir` w `tempfile`. | Wynika z kodu. Dokumentacja AppContainer: izolacja „protects the process, the device, and the network” (cytat zweryfikowany). Job Objects: nie udało się zweryfikować treści limitów w pobranej stronie (NIEZWERYFIKOWANE). |
| F5 | ŚREDNIA | **Kod zgody = 8 znaków SHA** (32 bity), wyświetlany operatorowi. To potwierdzenie, nie sekret. Przy F1 nie stanowi bariery. | `uprawnienie` 614 (`op[:8]`), `czekajace` 981, `zainstaluj` 938 (`kod != w[0][:8]`). | Pełny skrót jest sprawdzany (`zainstaluj` 936, 943), więc samo porównanie jest poprawne. Słabość to zapis w bazie (F1). |
| F6 | ŚREDNIA | **Klucz podpisu w katalogu danych.** Tryb `0o600` przy `os.open` nie chroni na NTFS. Ochronę daje ACL. Klucz tworzy się przed blokadą `praca.lock` (wyścig dwóch instancji przy pierwszym uruchomieniu). | `_klucz_podpisu` 443-455; wywołanie w `__init__` 419; blokada `wylacznosc` 499-505. | Zachowanie NTFS wobec trybu POSIX: NIEZWERYFIKOWANE na Windows. Wyścig wynika z kolejności wywołań. |
| F7 | ŚREDNIA | **Skrzynka folderowa nie uwierzytelnia nadawcy.** `wolno()` zwraca zawsze `True`. Kto może pisać do `wejscie`, ten zleca zadania, także odczyty. | `SkrzynkaFolder.wolno` 279-280. | Wynika z kodu. |
| F8 | NISKA | **STOP to plik w katalogu danych.** Sprawdzany między krokami (`bramka` 516-518). Faza już trwająca kończy się lub zostaje zabita po limicie 60 s (`uruchom` 85-103). Każdy z dostępem do zapisu może ustawić lub zdjąć STOP. | `stop` 507-509, `wznow_po_stop` 511-513, `bramka` 516-518. | Wynika z kodu. |
| F9 | NISKA | **Deduplikacja działa w obrębie bazy.** `message_id` jest kluczem (423), zmiana treści daje `KONFLIKT` (682-683), a `zgoda` jest zużywana przed wykonaniem (785). Po utracie bazy zadanie wykona się ponownie, bo akcja nie ma klucza idempotencji. | `_odbierz` 653-690, `_znane` 645-651, `_wykonaj` 785. | Wynika z kodu. Odzysk po przerwaniu: `_wznow` 809-826 (sprawdź albo cofnij). |
| F10 | NISKA | **Przy odtworzeniu katalogu propozycji zostaje śmieć.** `zainstaluj` kopiuje do `cel`, a przy niezgodnym skrócie zostawia katalog; kolejna próba nie kopiuje (`if not cel.exists()` 941) i zawsze odmawia. | `zainstaluj` 940-943. | Wynika z kodu (ryzyko odmowy usługi, nie obejścia). |

### 1.1 Sprawdzone i poprawne
- **Pełny SHA-256:** `sha_plikow` 239-245 hashuje nazwy i treść każdego pliku; `pliki_folderu` 228-236 odrzuca dowiązania (232-233); `zainstaluj` sprawdza pełny skrót przed i po kopii (936, 943); `testuj` liczy skrót z bajtów, które przeczytał (860-864).
- **Dedupe zadań i zgód:** `message_id` jako klucz (423), `KONFLIKT` przy innej treści (682), jednorazowość zgody (785 w transakcji).
- **Brak ścieżek poza katalogiem:** nazwa umiejętności w `wczytaj` (570) to `Path.name`, więc bez przechodzenia katalogów.
- **Odczyt skrzynki:** plik JSON ze zbyt wieloma zagnieżdżeniami i BOM obsługiwane (`odbierz` 282-293).

---

## 2. Model rozdzielenia (cel)

Trzy konta i trzy procesy. Każdy proces ma tylko własne prawa, a komunikacja idzie przez pliki o znanych skrótach.

| Składnik | Gdzie (propozycja) | Kto zapisuje | Kto czyta | Uwagi |
|---|---|---|---|---|
| Kod programu (`technik.py`, `uruchom.py`, `instaluj.py`, `zadanie_testowe.py`) | `C:\KOPARKA\program\` | Konto ADMIN | Konto RUN | Zmiana kodu wymaga konta ADMIN. |
| Zatwierdzone umiejętności (katalog o nazwie = pełny SHA-256) | `C:\KOPARKA\zatwierdzone\umiejetnosci\` | Konto ADMIN | Konto RUN | RUN ładuje kod tylko stąd i tylko po sprawdzeniu pełnego skrótu. |
| Zgody, sesja, rejestr zatwierdzeń (osobna baza `zatwierdzenia.db`) | `C:\KOPARKA\zatwierdzone\` | Konto ADMIN (konsola) | Konto RUN (tylko odczyt) | Osobny plik i katalog: F1. Otwarcie tylko do odczytu po stronie RUN (do potwierdzenia na Windows). |
| STOP | `C:\KOPARKA\zatwierdzone\STOP` | Konto ADMIN | Konto RUN | Plik w katalogu tylko-do-odczytu dla RUN: F8. |
| Stan zadań, wychodzące, dziennik (`stan.db`) | `C:\KOPARKA\run\` | Konto RUN | Konto ADMIN (odczyt) | Ta baza nie zawiera zgód ani sesji: F1. |
| Skrzynka: wejście | `C:\KOPARKA\run\skrzynka\wejscie\` | Zleceniodawcy (dopisywanie) | Konto RUN | Zleceniodawcy bez prawa do usuwania. |
| Skrzynka: wyjście | `C:\KOPARKA\run\skrzynka\wyjscie\` | Konto RUN | Zleceniodawcy | |
| Klucz podpisu `podpis.key` | `C:\KOPARKA\run\` | tworzy instalator (konto RUN) | Konto RUN | ADMIN nie czyta klucza (zasada najmniejszych uprawnień); CLI nie tworzy klucza, jeśli go brak (wymaga zmiany). |
| Propozycje i testy | `C:\KOPARKA\propozycje\` | Konto ADMIN i konto TEST (wyniki) | Konto ADMIN | Kod testu działa na kopii w katalogu konta TEST. |
| Katalog tymczasowy testów | `C:\KOPARKA\test-tmp\` | Konto TEST | Konto TEST | Bez dostępu do `run\` i `zatwierdzone\`. |

### 2.1 Procesy
- **RUN** (konto `KOP-RUN`): pętla `przebieg`, odbiór skrzynki, dedupe, sprawdzenie zgody, wykonanie zatwierdzonych faz. **Nie** tworzy, nie zmienia ani nie testuje umiejętności. Odczytuje `zatwierdzenia.db` tylko do odczytu.
- **ADMIN** (konto `KOP-ADM`, konsola przy klawiaturze): `testuj`, `zainstaluj`, `wycofaj`, `przywroc`, `zgoda`, `sesja`, `stop`, `wznow`. Pisze do `zatwierdzone\` i `propozycje\`. Nie działa w tle.
- **TEST** (konto `KOP-TST`, uruchamiane przez ADMIN): wykonuje testy propozycji na kopii w `test-tmp\`. Nie ma dostępu do `run\`, `zatwierdzone\` ani kluczy. Wynik zapisuje do `propozycje\`.

Komunikacja: RUN ↔ ADMIN tylko przez pliki z pełnym SHA-256 (zatwierdzenia i STOP). Brak wspólnego procesu.

### 2.2 Podział kodu (propozycja, bez przepisywania)
- Zostaje bez zmian: funkcje skrótów (57-65, 228-250), protokół `uruchom.py` (stdin/stdout JSON), `SkrzynkaFolder`, `SkrzynkaGitHub`, `_odbierz`/`_znane` (dedupe), `_wykonaj`/`_cofnij`/`_wznow` (logika odzysku), `testuj` (logika testów), walidacja wyników (`sprawdz_*`).
- Przenieść do modułu `zatwierdzenia.py`: `testuj`, `zainstaluj`, `wycofaj`, `przywroc`, `zgoda`, `ustaw_sesje`, `przeglad_kodu`, tabele `zgody`, `sesja`, `umiejetnosci`, `propozycje`.
- Zmienić: `wczytaj` (564-574) — czyta z `zatwierdzenia.db` przez URI `mode=ro`, sprawdza pełny skrót, zwraca **bajty kodu** (nie ścieżkę); `faza` (575-591) — przekazuje bajty do procesu, nie ścieżkę; `uruchom.py` (5-9) — `compile` bajtów zamiast `spec_from_file_location`; `pliki_folderu` (234) — usunąć wykluczenie `__pycache__` i odrzucać każdy plik spoza listy dozwolonych; `_klucz_podpisu` (443-455) — tylko odczyt, bez tworzenia; `wylacznosc` (499-505) — przed kluczem.
- Szacunek: zmiany w kilku funkcjach i jednym nowym module; bez przepisywania działających części.

---

## 3. Model minimalnych uprawnień NTFS (propozycja, NIE zastosowana)

Składnia icacls wg dokumentacji Microsoft: `/inheritance:r` usuwa dziedziczone ACE, `/grant:r` zastępuje jawne prawa, `(OI)` i `(CI)` dziedziczą na pliki i podkatalogi. Litery uprawnień: `F` pełny, `M` modyfikacja, `RX` odczyt i wykonanie, `R` odczyt, `W` zapis. Zalecenie: używać **SID**, nie nazw kont (nazwy są zlokalizowane; dokumentacja icacls to dopuszcza, ale SID jest jednoznaczny).

Szablon (SID-y `<SID_*>` do ustalenia na docelowej maszynie; nie są wpisane z góry):

```
icacls C:\KOPARKA\program            /inheritance:r /grant:r <SID_ADM>:(OI)(CI)F <SID_RUN>:(OI)(CI)RX
icacls C:\KOPARKA\zatwierdzone       /inheritance:r /grant:r <SID_ADM>:(OI)(CI)F <SID_RUN>:(OI)(CI)R
icacls C:\KOPARKA\run                /inheritance:r /grant:r <SID_ADM>:(OI)(CI)R <SID_RUN>:(OI)(CI)M
icacls C:\KOPARKA\run\skrzynka\wejscie /inheritance:r /grant:r <SID_ZLEC>:(OI)(CI)W <SID_RUN>:(OI)(CI)R
icacls C:\KOPARKA\run\podpis.key     /inheritance:r /grant:r <SID_RUN>:R
icacls C:\KOPARKA\propozycje         /inheritance:r /grant:r <SID_ADM>:(OI)(CI)M <SID_TST>:(OI)(CI)M
icacls C:\KOPARKA\test-tmp           /inheritance:r /grant:r <SID_TST>:(OI)(CI)F
```

Uwagi:
- `run\`: RUN musi mieć `M` (baza i jej dziennik `-journal` w tym katalogu, wg dokumentacji SQLite). ADMIN ma tylko odczyt, żeby odczytać stan.
- `zatwierdzone\`: RUN tylko `R`. Dzięki temu nie może dopisać zgody ani zmienić kodu (F1, F3).
- `podpis.key`: tylko RUN. ADMIN nie ma dostępu (zasada najmniejszych uprawnień).
- `propozycje\` i `test-tmp\`: konto TEST nie czyta `run\`, `zatwierdzone\` ani kluczy.
- Ograniczenie: konto RUN może czytać klucz i pisać do `wyjscie\`. To jest świadomie zaakceptowane (patrz 6).
- Konta `KOP-RUN`, `KOP-ADM`, `KOP-TST` i ich SID: do utworzenia przez administratora przy wdrożeniu. Ten projekt ich nie tworzy.

---

## 4. Izolacja testów nowych umiejętności

Wymagania: brak dostępu do kluczy i do danych prywatnych; brak zapisu poza katalogiem testu; brak wpływu na `zatwierdzone\`.

Trzy warstwy (od najtańszej):
1. **Konto TEST bez prawa do `run\`, `zatwierdzone\`, kluczy** (wyłącznie NTFS, sekcja 3). Najważniejsza bariera przeciw F1/F2 w teście. Wymaga konta.
2. **Limity procesu** przez Job Object (liczba procesów, pamięć, zakończenie drzewa przy zamknięciu). Dokumentacja: strona Job Objects istnieje, ale treść limitów NIEZWERYFIKOWANA w pobranej wersji — do sprawdzenia przed wdrożeniem.
3. **AppContainer bez zdolności sieciowych** (wg dokumentacji: izolacja chroni proces, urządzenie i sieć). Wymaga osobnego launchera i nadania uprawnień kontenerowi do katalogu kopii. To nie jest dziś w kodzie: osobny etap.

Kolejność wdrożenia: 1 + 2 w tym etapie; 3 jako następny etap, po sprawdzeniu, że wersja Windows obsługuje wymagane elementy.

Dodatkowo: środowisko procesu testu tylko z `PATH`, `SYSTEMROOT`, `TEMP`; bez `USERPROFILE`, bez `LOCALAPPDATA`; katalog roboczy = katalog kopii; ścieżki kluczy nie są przekazywane.

Blokada sieci przez zaporę Windows wymaga zmiany ustawień systemu, więc w tym projekcie nie jest zalecana.

---

## 5. Pełny SHA-256, kod zgody, dedupe i TOCTOU

| Element | Ocena | Zalecenie |
|---|---|---|
| Pełny SHA-256 folderu | Poprawny z jednym wyjątkiem: `__pycache__` pominięte (234). | Hashować wszystko; odrzucać każdy plik spoza listy dozwolonych; odrzucać `__pycache__` i `*.pyc`. |
| Kod zgody 8 znaków | Potwierdzenie, nie uwierzytelnienie (F5). | Pokazać pełny skrót i wymagać 16 znaków (64 bity). Zapisywać w `zatwierdzenia.db` przez konto ADMIN. |
| Dedupe zadań | Działa w obrębie bazy (F9). | Dodać klucz idempotencji do akcji i zapisywać go w `dziennik` przed wykonaniem. |
| TOCTOU między fazami | Istnieje (F3). | Jedno wczytanie bajtów, sprawdzenie skrótu, przekazanie bajtów do każdej fazy; najlepiej jeden proces na zadanie. |
| TOCTOU przy instalacji | Chronione (936, 943), z ryzykiem śmieci (F10). | Kopiować do katalogu tymczasowego, sprawdzić skrót, dopiero potem przenieść. |
| TOCTOU przy teście | Chronione (kopia z bajtów, 860-864; sprawdzenie skrótu kopii 884). | Bez zmian. |

---

## 6. Ryzyko po wdrożeniu proponowanych zmian (rezydualne)
- Konto RUN ma dostęp do klucza podpisu. Każdy proces tego konta może podpisać komentarz. Akceptowane, bo konto RUN jest zaufane w tym modelu.
- Konto RUN może czytać dane, do których ma dostęp, także innych zadań. Brak izolacji procesów RUN od siebie.
- Brak zapory sieciowej dla testów, dopóki nie wdrożono AppContainer.
- Tryb NISKI nie zmienia się przez RUN (zatwierdzenia tylko do odczytu), ale zmiana sesji wymaga konta ADMIN.
- Ryzyko odmowy usługi: uszkodzona baza lub zablokowany katalog zatrzymuje RUN (dziś też).

---

## 7. Kryteria odbioru zmian (przed jakąkolwiek próbą)

Każde kryterium jest testem do dodania. Żaden nie został uruchomiony w tym projekcie.

| Nr | Kryterium | Test |
|---|---|---|
| K1 | Podrzucony `__pycache__` w zatwierdzonym katalogu → BLOCKED, kod nie jest wykonywany. | Test regresji z syntetycznym `.pyc` (jak w laboratorium). |
| K2 | Konto RUN nie może zapisać do `zatwierdzenia.db` ani do `zatwierdzone\`. | Test na Windows: próba zapisu → odmowa dostępu. |
| K3 | Zmiana pliku między fazami → BLOCKED. | Test: podmiana `kod.py` po fazie `migawka` → wykonanie odrzucone. |
| K4 | Konto TEST nie odczyta klucza ani `stan.db`. | Test na Windows: próba odczytu → odmowa. |
| K5 | Zgoda nie wystarcza, jeśli skrót zmieniony. | Test: zgoda dla starego skrótu, nowa wersja → brak wykonania. |
| K6 | Zgoda jednorazowa, po restarcie nie powtarza się. | Istniejący test + test po przerwaniu. |
| K7 | STOP z konta ADMIN zatrzymuje RUN przed następną fazą. | Test: STOP w trakcie kolejki. |
| K8 | Brak klucza → CLI nie tworzy go. | Test: start bez `podpis.key` → błąd, brak pliku. |
| K9 | Testy 0.1.8-p3 (119) nadal zielone po zmianach. | Ponowne uruchomienie, nie „powtórzenie zaliczonych”: uruchomić całość po zmianie kodu. |

---

## 8. Ocena możliwości użycia obecnej architektury
**Tak, bez przepisywania.** Architektura (rdzeń, skrzynki, dedupe, odzysk, test na kopii, zatwierdzenie przez pełny skrót) jest sensowna. Problemy to miejsca magazynowania i ładowania kodu (F1-F3), nie logika. Zmiany są lokalne: trzy funkcje (`wczytaj`, `faza`, `uruchom.py`), jedna lista plików (`pliki_folderu`), jeden moduł przeniesiony (zatwierdzenia), konta i ACL przy wdrożeniu. Nie widzę powodu do przepisania rdzenia.

---

## 9. Ocena ryzyka (ogólna)
- **Przed poprawkami:** wysoka. Konto programu może obejść konsolę, zgody i przegląd (F1), a podrzucony bytecode wykona kod przy poprawnym skrócie (F2).
- **Po poprawkach F1-F3 i kryteriach K1-K5:** niska-średnia. Pozostaje zaufanie do konta RUN i brak izolacji sieciowej testów.
- **Przed przyjęciem:** wymagane wykonanie K1-K9 na Windows przez Dorotę.

---

## 10. Źródła i dowody
- Dowody SHA-256 wszystkich analizowanych plików: `dowody/SHA256_artefakty.txt`.
- Laboratorium `pyc`: `dowody/pyc_lab_skrypt_i_wynik.txt`.
- Numery linii: `dowody/linie_kodu_p3.txt`.
- Dokumentacja oficjalna (pobrana 2026-12-27, skróty w `dowody/SHA256_artefakty.txt`):
  - SQLite, „Temporary Files Used By SQLite”: dziennik `-journal` w tym samym katalogu co baza (zweryfikowane).
  - SQLite, „File Locking And Concurrency”: ten sam wymóg katalogu (zweryfikowane w treści).
  - Microsoft, icacls: `/inheritance:r`, `/grant:r`, `(OI)`, `(CI)`, litery `F M RX R W` (zweryfikowane).
  - Python, `-B`: nie zapisuje `.pyc` (zweryfikowane). Brak wzmianki o odczycie: wniosek z laboratorium.
  - Microsoft, AppContainer: „protects the process, the device, and the network” (zweryfikowane).
  - Microsoft, Job Objects: strona pobrana, ale bez treści limitów (NIEZWERYFIKOWANE).
- Nie zweryfikowano na Windows: zachowanie NTFS wobec `0o600`; odczyt `zatwierdzenia.db` w trybie `mode=ro` w katalogu tylko-do-odczytu; działanie AppContainer z Pythonem; zachowanie junctions (`is_symlink`).
