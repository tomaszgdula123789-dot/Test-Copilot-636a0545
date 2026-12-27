# Macierz wymagań i wyników testów — KOP-TECH-01 Technik 0.1.8-p5 (finalna paczka)

Wykonanie: Linux, Python 3.13.18, rozpakowany zip, `python3 -B`, syntetyczne dane, bez ASUS i bez TECHNIKA na produkcji.
Wynik ogólny: **152 uruchomione, 0 niepowodzeń, 2 pominięte** (K4 — wymaga konta KOP-TST; test wznowienia wątków — tylko Windows).

| Wymaganie | Mechanizm w p5 | Test | Wynik |
|---|---|---|---|
| P4-01 autoryzacja podpisu | typy `TYPY_DOZWOLONE`, cele `--cel`, odpowiedzi w osobnym katalogu | `test_typ_niedozwolony_odrzucony`, `test_cel_spoza_konfiguracji_odrzucony`, `test_sfalszowany_sig_w_katalogu_zadan_ignorowany`, `test_podpis_zgodny_z_rdzeniem` | ZALICZONE (Linux) |
| P4-02 proces przed Job | `CREATE_SUSPENDED` → Job → `ResumeThread` | `test_wznowienie_watkow_istnieje` (Windows) | **BLOCKED** (Windows) |
| P4-03 zużycia zgód zapisywalne przez RUN | rejestr podpisującego, klient `KlientZuzycia`, `_zuzyj` przed mutacją | `test_rejestr_zuzyc_dedupe_i_po_restarcie`, `test_klient_zuzycia_bez_odpowiedzi_wyjatek`, `test_klient_i_podpisujacy_zgodne_ukladem`, `test_zuzycie_blokuje_zmiane`, `test_11_stop_nie_zjada_zgody` | ZALICZONE (Linux); ochrona zapisu = BLOCKER (konta) |
| P4-04 domyślna lokalizacja zatwierdzeń | brak domyślnej ścieżki, instalator wymaga `--zatwierdzone` poza instalacją | `test_brak_zatwierdzonych_bez_dev_zablokowany`, `test_regresja_p3` | ZALICZONE (Linux); ACL = BLOCKER |
| P4-05 zakaz testów w pierwszej próbie | `KOP_PROBA_PIERWSZA=1` blokuje `testuj` | `test_testy_zablokowane_w_pierwszej_probie` | ZALICZONE (kod + procedura) |
| K1 pliki umiejętności | lista zamknięta, brak bytecode | 5 testów `K1_PlikiUmiejetnosci` | ZALICZONE |
| K2 rola run nie zapisuje zatwierdzeń | `mode=ro`, `_wymagaj_admina` | `K2_...` (2) | ZALICZONE (Linux) |
| K3 wykonanie z bajtów | `wczytaj` raz, `faza(pliki)` | `K3_...` (1) | ZALICZONE |
| K4 konto testu nie czyta klucza | acceptance | `K4_...` | **BLOCKED** (konto, Windows) |
| K5 zgoda dla innego skrótu | operacja liczona ze skrótu | `K5_...` (2) | ZALICZONE |
| K6 zgoda jednorazowa | zużycie w rejestrze | `K6_...` (1) | ZALICZONE |
| K7 STOP w zatwierdzeniach | `stop` admin, `wznow` admin + klawiatura | `K7_...` (2) | ZALICZONE |
| K8 run nie tworzy klucza | `podpisz=None`, klient zużyć | `K8_...` (1) | ZALICZONE |
| K9 wersja i pliki | `WERSJA`, `DOZWOLONE_PLIKI` | `K9_...` (1) | ZALICZONE |
| Regresja 0.1.8 | zmiany mechaniczne | `test_technik` 72, `test_regresja_017` 15, `test_regresja_018` 25, `test_regresja_p3` 4, `test_diagnoza_srodowisko` 3 | ZALICZONE (Linux) |
| Procedura próby ASUS | sekcja 0 zakazy, kolejność, jawne ścieżki | — | NIEWYKONANA (decyzja Tomka) |
