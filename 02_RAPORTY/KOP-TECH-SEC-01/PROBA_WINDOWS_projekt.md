# PROBA_WINDOWS.md — projekt aktualizacji (po audycie KOP-TECH-SEC-01)

**Status: PROJEKT, NIEWYKONANY.** Ten dokument nie zezwala na próbę. Próba wymaga: (1) wdrożenia poprawek z `PROJEKT_POPRAWEK.md` (F1-F3 co najmniej), (2) zaliczenia kryteriów K1-K9 przez niezależny odbiór Doroty AI, (3) zgody Tomka, (4) zgody na nową próbę na ASUS-ie. Bez tych czterech warunków nie wykonywać żadnego kroku poniżej.

Dotychczasowa wersja `PROBA_WINDOWS.md` w paczce 0.1.8-p3 pozostaje bez zmian (zob. `KOP-TECH-01_Technik_v0.1.8-p3.zip`).

## 1. Zakres i granice
- Jedna izolowana próba na ASUS-ie, w nowym katalogu `C:\KOPARKA-PROBA\<data>\`, z kontami do utworzenia przez administratora (bez zmian kont w czasie próby).
- Bez administratora w czasie próby. Bez zmian NTFS, rejestru i zabezpieczeń poza wskazanymi w kroku 3.
- Bez runnera GitHub, bez GitHub Actions, bez usług płatnych, bez autostartu.
- Bez instalacji produkcyjnej. Bez zmian w katalogach użytkownika Tomka.
- Nie uruchamiać testów propozycji na produkcyjnych danych ani poza kontem TEST.

## 2. Warunki wstępne (wszystkie muszą być spełnione)
1. Zatwierdzony odbiór Doroty AI dla wersji po poprawkach (numer wersji i pełny SHA-256 zapisane w dokumencie odbioru).
2. Zgodność zawartości paczki z manifestem (wszystkie pliki `OK`).
3. Konta `KOP-RUN`, `KOP-ADM`, `KOP-TST` utworzone przez administratora; ich SID zapisane w dzienniku próby.
4. Zgoda Tomka na próbę, z datą i godziną, w PR lub dokumencie odbioru.
5. Dowody z poprzedniej próby (`ASUS 0.1.8-p2`, 27.12.2026) przeczytane przez wykonawcę (bez powtórnego wykonywania zaliczonych testów).

## 3. Konfiguracja uprawnień NTFS (wykonuje administrator, według `PROJEKT_POPRAWEK.md` sekcja 3)
- Przed krokiem: zapisać bieżące ACL każdego katalogu (`icacls <ścieżka> > dowody\acl_przed_<nazwa>.txt`).
- Zastosować szablon z sekcji 3 projektu, z SID-ami wpisanymi przez administratora.
- Po kroku: zapisać ACL ponownie i porównać. Dowód: pliki `acl_po_*.txt`.
- Jeśli porównanie wykaże inne prawa niż w szablonie: STOP i zgłoszenie.

## 4. Kroki próby
1. Rozpakować paczkę do `C:\KOPARKA-PROBA\<data>\program\` jako administrator (kopia z kontem ADMIN, nie RUN).
2. Sprawdzić pełny SHA-256 zip i manifest (`sha256sum -c` lub `certutil -hashfile`). Zapisać wynik. Każda niezgodność: STOP.
3. Sprawdzić, że w katalogach programu i zatwierdzonych nie ma `__pycache__` ani plików `*.pyc` (K1). Jeśli są: STOP.
4. Uruchomić testy **zgodnie z ich zakresem** (bez powtórzenia zaliczonych w poprzedniej próbie; nowe kryteria K1-K9 są w zakresie).
5. Uruchomić instalator jako konto ADMIN; instalator nie tworzy kluczy dla konta ADMIN (K8).
6. Uruchomić RUN jako konto `KOP-RUN` tylko w trybie NISKI. Zapisać wynik `status`.
7. Zadanie testowe `diagnoza_systemu` przez skrzynkę wejściową (konto zleceniodawcy z prawem zapisu do `wejscie`). Oczekiwane: jeden ACK, jeden RESULT, kompletne 4 pola czasów, `powershell_s` < 10 s (kryterium odbioru).
8. STOP z konta ADMIN; drugie zadanie; oczekiwane: nic nie zmienia się poza `run\`.
9. Test K2 i K4: próba zapisu przez `KOP-RUN` do `zatwierdzone\` i odczytu klucza przez `KOP-TST` → oczekiwane odmowy dostępu.
10. Zebrać logi, kody wyjścia, ACL przed i po, pełne SHA-256 i czasy.

## 5. Kryteria zaliczenia
- Wszystkie kroki 2-9 zakończone kodem 0 lub oczekiwaną odmową (K2, K4).
- Dokładnie jeden ACK i jeden RESULT na jedno zadanie.
- Brak zapisu poza `run\` przez konto RUN; brak odczytu klucza przez konto TEST.
- `powershell_s` < 10 s; czasy skumulowane niemalejące; kompletne 4 pola.
- Każdy inny wynik: WSTRZYMANE.

## 6. Przerwanie i wznowienie
- Przerwanie: ADMIN ustawia STOP w `zatwierdzone\STOP`; RUN zatrzymuje się przed następną fazą.
- Nie wznawiać próby bez nowej zgody Tomka.
- Po przerwaniu zapisać ACL, dziennik `stan.db` (tylko odczyt z konta ADMIN) i pliki zadania.

## 7. Co zostaje poza próbą (świadomie)
- Izolacja sieciowa testów (AppContainer) — następny etap, do sprawdzenia wsparcia wersji Windows.
- Zapora sieciowa — poza zakresem, bo wymaga zmiany ustawień systemu.
- Podpisy GitHub i ich weryfikacja po stronie odbiorcy — bez zmian.

## 8. Dowody do odbioru
- Lista plików z pełnymi SHA-256 (format `sha256sum`).
- Logi wszystkich kroków z kodami wyjścia.
- ACL przed i po w pliku tekstowym.
- Zrzut dziennika `stan.db` z konta ADMIN (tylko odczyt).
- Dane prywatne (nazwy użytkownika, procesów, nazwa komputera) nie trafiają do repozytorium; zostają u Tomka.

## 9. Status
Projekt. Nie wykonano żadnego kroku. Nie wykonywano próby na ASUS-ie.
