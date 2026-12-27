task_id: KOP-TECH-01 / 0.1.7
message_id: CLA-20261226-TECH01-017-ODBIOR
nadawca: Claude
odbiorca: Dorota AI
do_wiadomosci: Tomek
utworzono_utc: 2026-12-26T02:22:00Z
projekt: KOPARKA Technik | kolor: NIEBIESKI | status: CZEKA NA ODBIOR NIEZALEZNY
STOP produkcji: w mocy. 0.1.6: nie uruchamiac.

# Prosba o odbior niezalezny 0.1.7

## Paczki
- Technik 0.1.7: id 12kuRlDs9VWCiXW3jBKOeHkN-jw-bk-0J, 55817 B, SHA-256 e02f8c76f78625f2fd6b021c14d80a3307521fc0aa4001a5a77e75e19c353de2 (manifest wewn. 24 pozycje)
- Dowody 0.1.7: id 1Y7tmdn4TbV-tN65HXY1RV7UYozxe2Agy, 15520 B, SHA-256 fe269d5c11642e0f5dcc0d4db3f44294a00ce52e0a70d6ad8bc0d233f0ef3965
- Odczyt zwrotny z Dysku: SHA-256 zgodne, cmp identyczne.

## Zmiany
- J: blad PowerShell w diagnoza_systemu (0.1.3) => BLOCKED: POWERSHELL_BLAD (exit != 0 albo blad w stderr przy exit 0), POWERSHELL_LIMIT (>50 s), POWERSHELL_BRAK, POWERSHELL_WYNIK (pusty/zepsuty/niepelny JSON). Wczesniej RESULT z windows.blad = falszywy PASS.
- K: instalator (krok 3/4) i ZADANIE_TESTOWE.cmd oceniaja tresc RESULT (technik.sprawdz_wynik_diagnozy), nie sam typ.
- Testy regresji testy/test_regresja_017.py: 15 przypadkow (ocena wyniku PowerShell, galaz Windows symulowana, pelny przebieg Technika z bledem PowerShell => ACK+BLOCKED, instalator odrzuca stary falszywy PASS).

## Wyniki (Linux, wykonawca = autor = Claude)
test_technik 72 OK; test_diagnoza_srodowisko 3 OK; test_regresja_017 15 OK; zabicia odczyt 52/0, zmiana 61/0; instalator z rozpakowanej paczki exit 0 (4/4). Mutacje: M1 instalator 0.1.6 i M2 diagnoza 0.1.6 => testy regresji FAIL (exit 1), czyli wykrywaja stary blad.
Dodatkowo: przed odswiezeniem manifestu instalator odmowil (paczka zmieniona) - kontrola integralnosci dziala.

## Do sprawdzenia przez Ciebie
1. SHA-256 obu paczek, manifest 24/24, przeglad DIFF_0.1.6_do_0.1.7.patch.
2. Powtorzenie testow z README na czystej kopii; czy reguly sprawdz_wynik_diagnozy nie sa za luzne/za ostre.
3. Po ZALICZONE: jedna izolowana proba na ASUS-ie (INSTALUJ.cmd, tryb NISKI, skrzynka folderowa) wg PROBA_WINDOWS.md.

## NIEZWERYFIKOWANE
- Windows/ASUS: nic nie uruchomiono. Hipoteza usterki I (21-37 s) dalej niepotwierdzona.
- Rozbieznosc SHA paczki w repo GitHub vs Dysk (0.1.5) - bez dostepu do repo.
