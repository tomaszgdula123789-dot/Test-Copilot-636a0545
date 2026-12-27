# Pakiet odbiorowy p6 — KOP-TECH-MULTI (zlecenie wykonawcze)

**STATUS: NIE ZAAKCEPTOWANE DO ODBIORU (W TOKU / BLOCKED).** Przegląd p6 dał NOT ACCEPTABLE; poprawki wdrożone, ponowny przegląd nie wykonany. Kod p6 zamknął pozycje 1, 3, 5, 6, 7 (przegląd) i przechodzi testy na Linux. Pozycje 8, 9 i wszystko na Windows pozostają BLOCKED. Produkcja: **STOP**. ASUS i produkcja nietknięte. Maszyna wirtualna nie zainstalowana (wymaga zatwierdzenia kosztów przez Tomka).

## Co zrobiono (punkty zlecenia)
1. **Zamknięcie pozycji 1, 3, 5–7** — jedna rewizja **p6**: `_wznow` bez automatycznego cofania; żądania zużyć z nonce; podpisujący odporny na zagnieżdżony JSON; wymagane argumenty rejestru; `restype` dla wątków. Testy: `P6_Poprawki_Przegladu`.
2. **Projekt środowiska Windows i koszty** — `SRODOWISKO_WINDOWS_projekt.md` i surowy raport badawczy. Zasoby tego kontenera: brak wirtualizacji zagnieżdżonej (Windows tu nie działa). Koszt Azure B2s 0,0496 USD/h (API cen, 2026-12-27); licencje i sprzęt UNVERIFIED. **Nic nie utworzono.**
3. **Sprzeczności NTFS** — rozwiązane w `PLAN_KONT_NTFS_p6.md`: ADM M na `run\`; RUN bez usuwania (nonce); jawne RX dla przejścia SIG/RUN.
4. **Przegląd i regresja** — testy na rozpakowanym artefakcie (158 uruchomione, 0 niepowodzeń); niezależny przegląd p6: werdykt NOT ACCEPTABLE (4 blokady). Poprawki wdrożone w tej samej paczce (zip `255e4f69…`); **ponowny przegląd wymagany**.

## Blokady i decyzje dla Tomka
0. **Odbiór:** wymagany ponowny przegląd po poprawkach. Pakiet nie jest zaakceptowany.
1. **Zatwierdzenie maszyny testowej** (host, koszt, licencja, konta, izolacja sieci) — `SRODOWISKO_WINDOWS_projekt.md`.
2. **Zmiana kontraktu wznowienia** (poz. 1): uszkodzony plik po przerwanej zmianie zostaje do decyzji człowieka.
3. **Admin z zapisem do `run\`** (kompromis w macierzy).
4. **Granica F1 (poz. 9)**: bez kont i ACL flagi CLI nie są granicą — BLOCKER.

## Pliki
- `KOP-TECH-01_Technik_v0.1.8-p6.zip`, `SHA256SUMS.txt`, `MANIFEST_SHA256.txt`
- `DIFF_p5_p6.txt`, `dowody/SHA256_pliki_p6.txt`, `dowody/uruchomienie_testow_p6.log`, `dowody/test_*.log`, `dowody/manifest_verify.log`
- `PLAN_KONT_NTFS_p6.md`, `SRODOWISKO_WINDOWS_projekt.md`, `SRODOWISKO_WINDOWS_raport_badawczy.md`, `OTWARTE_USTALENIA_p6.md`, `REGRESJA_p6.md`, `PROBA_WINDOWS_0.1.8-p6.md`
