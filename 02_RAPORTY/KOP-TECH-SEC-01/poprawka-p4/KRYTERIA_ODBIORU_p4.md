# Kryteria niezaleznego odbioru: KOP-TECH-01 Technik 0.1.8-p4

**Zasada:** ZALICZONE tylko, gdy wszystkie bramki G0–G5 są zielone. Każda czerwona = WSTRZYMANE (FAIL-CLOSED). Odbiór wykonuje audytor (Dorota AI); autor paczki nie może zaliczać własnej pracy.

## G0 — integralnosc paczki
- SHA-256 zip = `0ee4f83ef236e51e146ffb0c44a5042997ec6f60bc90c07021ebe3fdeb4e95ae`.
- `sha256sum -c MANIFEST_SHA256.txt` w rozpakowanym katalogu `technik\`: 25 × OK, exit 0, bez brakujących i nadmiarowych plików.
- Brak `__pycache__` i `*.pyc` w paczce.
- Skrot wbudowanej umiejetnosci: `WBUDOWANE["diagnoza_systemu"]` = `f9e052d08ae815b6fb775f076344ff6b70d25e5a0bb321d00b81889363339b91` (bez zmian wzgledem p3).

## G1 — testy nowych kryteriow K1–K9 (nowe, `testy/test_bezpieczenstwo_p4.py`)
Uruchomienie w katalogu `technik\`: `py -B testy\test_bezpieczenstwo_p4.py` (z `-B`). Oczekiwane: 20 OK, 1 pominiety (K4 poza kontem KOP-TST), exit 0.

| Kryterium | Test (klasa) | Co udowadnia |
|---|---|---|
| K1 — bytecode i obce pliki odrzucone | `K1_PlikiUmiejetnosci` (5 testow) | `__pycache__`, `.pyc`, obcy plik, brak wymaganego pliku = ValueError; wbudowana umiejetnosc przyjeta, skrot bez zmian |
| K2 — rola run nie zapisuje zatwierdzen | `K2_RolaRunNieZapisujeZatwierdzen` (2) | zapis SQL do `zat` w roli run = `OperationalError` (readonly); `zgoda`/`ustaw_sesje` = PermissionError |
| K3 — wykonanie z bajtow | `K3_KodZPamieci` (1) | zmiana pliku na dysku po odczycie nie zmienia wyniku `faza` |
| K4 — konto testu nie czyta klucza | `K4_KontoTestuNieCzytaKlucza` (1, **acceptance**) | odmowa odczytu klucza pod kontem KOP-TST; poza kontem pomijany |
| K5 — zgoda dla innego skrotu nie dziala | `K5_ZgodaDlaSkrotu` (2) | zmiana skrotu → CZEKA; kod zgody 16 znakow |
| K6 — zgoda jednorazowa | `K6_ZgodaJednorazowa` (1) | po zuzyciu w `stan.zuzyte` → CZEKA |
| K7 — STOP z admina zatrzymuje run; run nie zdejmuje | `K7_StopWZatwierdzeniach` (2) | `Zatrzymano` w roli run; `wznow` w roli run = PermissionError |
| K8 — run nie tworzy klucza | `K8_BrakKluczaWRunie` (1) | brak `podpis.key`, `skrzynka.podpisz is None` |
| K9 — wersja i dozwolone pliki | `K9_Wersja` (1) | `WERSJA == "0.1.8-p4"`, `DOZWOLONE_PLIKI` |

## G2 — proces podpisujacy i klient
Testy klasy `Podpisujacy` (5): zgodnosc HMAC z rdzeniem (`PodpisLokalny`), odrzucenie zlej nazwy, zlego formatu, brak nadpisania klucza, timeout klienta bez podpisujacego. Oczekiwane: wszystkie OK.

## G3 — regresja istniejacego zestawu (zmiany mechaniczne)
Uruchomic kolejno, z `-B`: `test_technik.py` (72), `test_regresja_017.py` (15), `test_regresja_018.py` (25), `test_regresja_p3.py` (4), `test_diagnoza_srodowisko.py` (3). Oczekiwane: wszystkie OK, exit 0.
- **Uwaga:** zestaw p3 (119) jest zmodyfikowany w miejscach wymienionych w `WYKAZ_ZMIAN_p3_p4.md`. Asercje nie zostaly osłabione. Kazda czerwona asercja = WSTRZYMANE, nawet jesli wynika z zmiany mechanicznej.
- Nie powtarzac zaliczonych testów p3 ponad to, co wymaga zmiany.

## G4 — procedura Windows (acceptance na ASUS, osobna zgoda)
Wykonywana dopiero po ZALICZENIU G0–G3 i zgodzie Tomka. Kroki i oczekiwane wyniki: `PROBA_WINDOWS.md` sekcja 4 (w tym negatywne próby K2, K4, rola). Bez skonfigurowanych kont i ACL próba nie rusza (warunek 2 i 4 w sekcji 2).

## G5 — przeglad zalozen (audytor)
- Stałe Job Object i uklad struktur wg Windows SDK (`_ogranicz_zadanie_windows`, linie 90–127): potwierdzic dokumentacja producenta. Dotad NIEZWERYFIKOWANE.
- Uzycie `Popen._handle` (atrybut prywatny) do przydzialu procesu do Job: potwierdzic lub zastapic.
- Zachowanie `sqlite3` z `mode=ro` w katalogu tylko-do-odczytu na Windows.
- Ryzyko TOCTOU przy zmianie folderu zatwierdzonego miedzy `zainstaluj` a `wczytaj`: skrot chroni, ale potwierdzic.

## Decyzja
- **ZALICZONE** tylko przy G0–G3 zielonych oraz pisemnym przeglądzie G5.
- **WSTRZYMANE** w pozostalych przypadkach. Produkcja pozostaje w STOP do decyzji Tomka.
