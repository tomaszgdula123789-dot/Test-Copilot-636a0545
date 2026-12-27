# Prośba o odbiór niezależny: KOP-TECH-01 Technik 0.1.8

Status: **DONE (ETAP)** — przygotowanie zakończone; FINAL-DONE nie jest możliwe bez próby na ASUS-ie i odbioru.
Dla: Dorota AI (odbiór niezależny). Kopia: Tomek. Autor przygotowania: Claude — **nie jest to audyt niezależny**.

## 1. Paczki i skróty
- Technik 0.1.8: `KOP-TECH-01_Technik_v0.1.8.zip`, 57833 B, SHA-256 `b1f2a6e47d3f331a4203c09c5fe6edc86269ced43c813389c24a340f5bc31c46` (plik w tym katalogu; `SHA256SUMS.txt`).
- Źródło: Dysk, id `1EqiBU5XwEEJEM3zFxDpX9Moq00ZxN3-y`.
- Baza 0.1.7: id `12kuRlDs9VWCiXW3jBKOeHkN-jw-bk-0J`, 55817 B, SHA-256 `e02f8c76f78625f2fd6b021c14d80a3307521fc0aa4001a5a77e75e19c353de2` (zgodne z deklaracją).

## 2. Co sprawdzić (kroki odbioru)
1. Policz SHA-256 zip 0.1.8 i porównaj z `SHA256SUMS.txt`.
2. Rozpakuj do nowego pustego katalogu. Wejdź do `technik/` i wykonaj `sha256sum -c MANIFEST_SHA256.txt` — oczekiwany wynik: 25 × OK, exit 0.
3. Przegląd zmian: `dowody/diff_0.1.7_vs_0.1.8.txt`. Zmiany: L (stderr PowerShell przy exit 0 → BLOCKED), M (typy pól wyniku), diagnoza_systemu 0.1.4, test_regresja_018 (nowy), zmiana fixture w test_regresja_017 (dodano `czasy_s`).
4. Powtórz testy na czystej kopii:
   `python test_technik.py` (72), `python testy/test_regresja_017.py` (15), `python testy/test_regresja_018.py` (11), `python testy/test_diagnoza_srodowisko.py` (3). Oczekiwany exit 0 i łącznie 101 (dla 0.1.8 oryginalnej; dla 0.1.8-p1 patrz poprawka-p1/).
5. Oceń, czy reguły `technik.sprawdz_wynik_diagnozy` i `ocen_powershell` (diagnoza_systemu/kod.py) nie są za luźne ani za ostre.
6. Zdecyduj: READY-FOR-ASUS albo WSTRZYMANE.

## 3. Dowody dołączone (`dowody/`)
- `uruchomienie_testow.log` — polecenia, kody wyjścia, sumy, SHA-256 plików testowych.
- `test_*.log` — surowe logi czterech plików wymaganych.
- `manifest_0.1.8_verify.log`, `manifest_0.1.7_verify.log` — wyniki `sha256sum -c`.
- `diff_0.1.7_vs_0.1.8.txt` — pełny diff bez `__pycache__`.
- `probe_017_orig_on_018.log` — oryginalny fixture 0.1.7 uruchomiony na kodzie 0.1.8: 1 FAIL (brak `czasy_s`). Uzasadnia zmianę fixture.
- `ref_0.1.7_*` — dokument przekazania 0.1.7 i jego sumy, do porównania.

Środowisko testów: Linux (6.18), Python 3.13.18. Testy nie były uruchamiane na Windows.

## 4. Konfiguracja trybu NISKI (z istniejącego kodu, `technik.py` 0.1.8)
- Tryby: `TRYBY = ("NISKI", "KONTROLNY", "PELNY")`.
- Domyślnie i po wygaśnięciu sesji: **NISKI** (`Technik.sesja()` zwraca `{"tryb":"NISKI","umiejetnosci":[],"katalogi":[]}`, gdy brak wpisu lub `wygasa` minęło).
- Ustawienie sesji: `py technik.py sesja <TRYB> [--umiejetnosci …] [--katalogi C:\Test] [--minuty N]` (`ustaw_sesje`). Dla próby: tylko NISKI, bez sesji KONTROLNY/PELNY.
- W NISKI:
  - umiejętności z `"ryzyko": "odczyt"` działają (np. `diagnoza_systemu`);
  - każda inna operacja (zmiana) → `BLOCKED / TRYB_NISKI` (`uprawnienie`).
- Kolejność kontroli w `uprawnienie`: najpierw `TRYB_NISKI` (zmiana w NISKI jest odrzucona zanim sprawdzona zostanie ścieżka), potem ścieżki (pola muszą być absolutne, inaczej `POZA_ZAKRESEM`; poza katalogami sesji też `POZA_ZAKRESEM`), dopiero w KONTROLNY/PELNY zgoda (`WYMAGA_ZGODY`).
- Instalator: `START.cmd` uruchamia `TECHNIK petla --co 30` w trybie NISKI, „tylko odczyt”.
- Bez `--publikuj`: odpowiedzi nie są publikowane na GitHub. Skrzynka folderowa: `dane\skrzynka\wejscie`.
- STOP: `py technik.py stop`; wznowienie: `wznow`.

## 5. Procedura próby Windows (wariant B — ASUS; NIEWYKONANA)
Warunek wstępny: odbiór niezależny ZALICZONY i zgoda Tomka. Izolowany katalog testowy, bez administratora, bez zmian ustawień Windows.

1. SHA-256 zip i manifest (sekcja 2, kroki 1–2), zapis wyniku.
2. Rozpakowanie do `C:\Test\technik0.1.8\` (nowy katalog).
3. `py testy\test_technik.py` → 72 OK, exit 0.
4. `py testy\test_zabicia.py odczyt` i `py testy\test_zabicia.py zmiana 1 15` (można dzielić zakresami).
5. `INSTALUJ.cmd` → krok 1–4/4; krok 3/4 i `ZADANIE_TESTOWE.cmd` mają zakończyć się ZALICZONE, `powershell_s` poniżej 10 s, `windows.czasy_s` obecne.
6. Jedno zadanie `diagnoza_systemu` przez skrzynkę folderową (`dane\skrzynka\wejscie`), oczekiwany dokładnie jeden ACK i jeden RESULT.
7. `py technik.py stop`, drugie zadanie, sprawdzenie, że nic poza folderem danych się nie zmieniło.
8. Zbiór logów i SHA-256 do odbioru.

Zaliczenie: wszystkie testy OK, dokładnie jeden ACK i jeden RESULT, brak zmian poza folderem danych, STOP działa, `powershell_s` < 10 s. Każdy inny wynik → WSTRZYMANE. BLOCKED z kodem `POWERSHELL_*` przy błędzie jest poprawnym zachowaniem, ale próba jest wtedy wstrzymana.

Granice: bez administratora, bez YOLO, bez wyłączania zabezpieczeń, bez dodatkowych kosztów, bez instalowania narzędzi, bez runnera GitHub.

## 6. NIEZWERYFIKOWANE / braki
- Brak testów Windows, instalatora i pomiarów czasu w tym przygotowaniu.
- `test_zabicia.py`: nie uruchomiono.
- Przyczyna usterki I (21–37 s): nieustalona.
- Zgodność z repozytorium GitHub: nieweryfikowana (sesja nie ma kodu TECHNIK; karta #16 niedostępna).
- Brak dowodów 0.1.8 na Dysku (jest tylko 0.1.7).
- Brak niezależnego audytu: przygotowanie wykonał Claude.

## 7. Oczekiwana decyzja
Dorota AI: READY-FOR-ASUS lub WSTRZYMANE (zgodnie z zasadą FAIL-CLOSED).
