# Procedura próby Windows na ASUS-ie (tryb NISKI) — wersja 0.1.8-p2

**Stan:** próba NIEWYKONANA. Warunki startu: (1) niezależny odbiór paczki 0.1.8-p2 przez Dorotę AI (status ZALICZONE), (2) zgoda Tomka na izolowaną próbę na ASUS-ie.

**Zakres.** Jedna izolowana próba, tylko na ASUS-ie, w nowym katalogu. Brak runnera GitHub, brak GitHub Actions, brak usług płatnych, brak administratora, brak zmian ustawień Windows, brak autostartu, brak YOLO, brak wyłączania zabezpieczeń. Skrzynka folderowa (bez `--publikuj`, bez karty GitHub).

**Wersje.** Nie uruchamiać 0.1.6 ani 0.1.7. Próbę wykonuje się wyłącznie na paczce zaakceptowanej przez odbiór.

## Kryterium zaliczenia
Próba jest ZALICZONA tylko, gdy wszystkie poniższe są spełnione:
1. `py testy\test_technik.py` — 72 OK, kod wyjścia 0.
2. `py testy\test_zabicia.py odczyt` i `py testy\test_zabicia.py zmiana 1 15` — kod wyjścia 0 (można dzielić zakresami).
3. `INSTALUJ.cmd` — kroki 1–4/4 kończą się bez BLOCKED. Krok 3/4 (`sprawdz_zaliczenia_proby`) przechodzi.
4. `ZADANIE_TESTOWE.cmd` — ZALICZONE.
5. W wyniku RESULT: `windows.czasy_s` ma dokładnie klucze import, dziennik, uslugi, procesy; wartości 0–50 s; są niemalejące (czasy są skumulowane od startu skryptu); `procesy` nie przekracza `powershell_s`.
6. `powershell_s` jest liczbą z zakresu 0–50 s i **poniżej 10 s**.
7. Skrzynka: dokładnie jeden ACK i jeden RESULT na jedno zadanie.
8. `py technik.py stop`, drugie zadanie: BLOCKED TRYB_NISKI albo brak zmian poza folderem danych; nic poza `dane\` się nie zmieniło.

Każdy inny wynik (także BLOCKED z kodem `POWERSHELL_*` lub NIEZALICZONE) oznacza WSTRZYMANE. BLOCKED przy błędzie jest poprawnym zachowaniem, ale próba jest wtedy wstrzymana.

## Kroki
1. Rozpakować paczkę do nowego katalogu `C:\Test\technik0.1.8-p2\`. Sprawdzić SHA-256 zip (zgodny z `SHA256SUMS.txt`) i `sha256sum`/`certutil` dla pliku `MANIFEST_SHA256.txt`. Zapisać wynik.
2. Kroki z kryterium 1–2, zapis logów i kodów wyjścia.
3. `INSTALUJ.cmd`, zapis pełnego wyjścia.
4. `ZADANIE_TESTOWE.cmd` przy działającym `START.cmd`, zapis wyniku JSON.
5. Kroki 7–8, zapis logów.
6. Zebrać logi, kody wyjścia, SHA-256 i czasy do odbioru. Nic nie wysyłać na zewnątrz bez zgody Tomka.

## Konfiguracja NISKI (z kodu 0.1.8-p2)
- Domyślnie i po wygaśnięciu sesji: NISKI. Tylko operacje `ryzyko: odczyt` (np. `diagnoza_systemu`).
- Operacje zmiany w NISKI: BLOCKED TRYB_NISKI. Zmiana sesji wymaga poleceń Tomka, nie zadania.
- Start: `START.cmd` (`TECHNIK petla --co 30`). Stop: `STOP.cmd` lub `py technik.py stop`. Wznowienie: `WZNOW.cmd`.

## Przerwanie i wznowienie
Jeśli próba zostanie przerwana, nie powtarzać zmiany. Sprawdzić `STATUS.cmd` i dziennik, zapisać stan, zgłosić WSTRZYMANE z pełnym logiem. Wznowienie tylko po decyzji Tomka.
