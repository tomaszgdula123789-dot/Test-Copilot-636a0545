# Odpowiedź na zlecenie: poprawki F1–F3, separacja i zestaw K1–K9 (KOP-TECH-SEC-01, wersja p4)

**STATUS: W TOKU.** Paczka 0.1.8-p4 jest kompletna i zintegrowana, ale **nie została uruchomiona**. Zlecenie zakazuje uruchamiania TECHNIKA i testów propozycji, więc nie mogę zgłosić DONE ani zaliczenia. Odbiór należy do audytora.

Produkcja: **STOP**.

## Co zostało zrobione (pliki i linie: `WYKAZ_ZMIAN_p3_p4.md`)
- **F1 — magazyny i role.** Zatwierdzenia (zgody, sesja, umiejetnosci, propozycje, wycofane) w `zatwierdzenia.db`. Rola run otwiera ją `mode=ro`. Stan zadań w `stan.db`. Zużycie zgody w `stan.zuzyte`. STOP w katalogu zatwierdzeń. Polecenia administracyjne wymagają roli admin, a zmiany sesji i zgód także klawiatury.
- **F2 — integralność kodu.** Tylko `umiejetnosc.json` i `kod.py`; katalogi, `__pycache__`, `.pyc` i obce pliki odrzucane. Kod wykonywany z bajtów (`uruchom.py`), bez importlib.
- **F3 — TOCTOU.** Pliki czytane raz; skrót i wykonanie z tych samych bajtów. Zmiana na dysku po odczycie nie wpływa na wynik (K3).
- **Separacja podpisu.** Klucz tylko w `podpisujacy.py` na osobnym koncie. Rdzeń roli run nie zna klucza i nie tworzy go. Brak podpisu = wyjątek, wiadomość czeka.
- **Izolacja testów propozycji.** Katalog tymczasowy jako TEMP i Job Object na Windows (1 proces, 256 MiB). Brak Job = wyjątek.
- **Kod zatwierdzenia i deduplikacja.** Kod 16 znaków (64 bity). Pełny SHA-256 przed i po kopii; kopia atomowa (naprawa F10). Deduplikacja zadań bez zmian; zgoda jednorazowa.
- **Manifest i dokumentacja.** Manifest 25 wpisów, README, PROBA_WINDOWS.md (nowa, z ograniczeniami i warunkami wstępnymi).
- **Zestaw testów.** `testy/test_bezpieczenstwo_p4.py`: 20 testów + 1 acceptance (K4), razem 21 metod. Istniejące testy dopasowane mechanicznie; asercje bez zmian.
- **Dowody.** Skróty wszystkich plików (`dowody/SHA256_p4_pliki.txt`, `SHA256_p3_pliki.txt`, `STATUS_PLIKOW_p3_p4.txt`), diff p3→p4 (`DIFF_p3_p4.txt`), kontrole statyczne (`dowody/STATYCZNE_KONTROLE_p4.txt`), weryfikacja manifestu na czystym rozpakowaniu (`dowody/manifest_verify.log`).

## Czego NIE zrobiono i dlaczego
- **Brak uruchomienia testów** (zakaz zlecenia). Oczekiwany wynik jest w `KRYTERIA_ODBIORU_p4.md`. Istniejące zestawy mogą mieć czerwone asercje w miejscach zmienionych mechanicznie — audytor ma je wskazać.
- **Brak zmian NTFS, kont i rejestru** (zakaz zlecenia). Układ katalogów i ACL są w PROBA_WINDOWS.md jako warunek przed próbą. Domyślny `dane\zatwierdzone` należy do tego samego konta co program — próba bez ręcznego ustawienia ACL jest wstrzymana.
- **Brak izolacji sieciowej** testów. AppContainer jest następnym etapem, po sprawdzeniu wsparcia wersji Windows.
- **Bez uwierzytelnienia nadawcy w skrzynce folderowej** (`wolno()` zwraca `True`). Ograniczenie ACL do zleceniodawców jest warunkiem wdrożenia.

## Ryzyka (rezydualne, po wdrożeniu)
- **Wysokie do zweryfikowania:** Job Object (stałe i struktury z Windows SDK) i `Popen._handle`. Oba niezweryfikowane.
- **Średnie:** regresje w zmienionym zestawie testów (20 nowych nie wykonanych, ok. 15 zmian mechanicznych w istniejących). Bez uruchomienia nie wiadomo, czy zestaw jest zielony.
- **Średnie:** podpisujący podpisuje każdą wiadomość w poprawnym formacie wysłaną przez RUN. Konto RUN nie zna klucza, ale może zamówić podpis. Zaakceptowane, do przeglądu.
- **Niskie:** deduplikacja bez klucza idempotencji (utrata `stan.db` może powtórzyć akcję); KLAWIATURA dotyczy zgody i sesji, nie `stop` (stop wymaga roli admin, ale nie klawiatury — świadomy wybór, by instalator mógł zatrzymać test).

## Ocena architektury
Obecna architektura została zachowana: rdzeń, skrzynki, dedupe, odzysk, zatwierdzanie przez pełny skrót i kopia testowa nie zostały przepisane. Zmiany dotyczą magazynów, ładowania kodu, podpisu i CLI.

## Odbiór
Audytor: `KRYTERIA_ODBIORU_p4.md` (G0 integralność → G1 K1–K9 → G2 podpis → G3 regresja → G4 procedura Windows po zgodzie → G5 przegląd założeń). ZALICZONE tylko przy zielonych G0–G3 i pisemnym G5.
