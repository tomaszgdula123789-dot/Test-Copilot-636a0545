# Macierz wymagań i wyników — KOP-TECH-01 Technik 0.1.8-p5

Wykonanie: Linux, Python 3.13.18, izolowana kopia deweloperska z paczki (rozpakowana), syntetyczne dane, bez ASUS, bez TECHNIKA na produkcji. Testy wbudowane w paczkę, uruchamiane z `-B`. Status: ZALICZONE = uruchomione i zielone na Linux; BLOCKED = wymaga Windows lub niezweryfikowanej izolacji.

| Wymaganie | Mechanizm (p5) | Test / dowód | Wynik |
|---|---|---|---|
| P4-01 fałszywy podpis przez RUN | odpowiedzi/ zapisywane tylko przez podpisującego; klient czyta tylko odpowiedzi | `Podpisujacy.test_sfalszowany_sig_w_katalogu_zadan_ignorowany`, `test_podpis_zgodny_z_rdzeniem` | ZALICZONE (Linux) |
| P4-02 izolacja poza Windows po cichu | `faza(izolacja=True)` poza Windows wymaga `KOP_IZOLACJA_DEV=1` | `IzolacjaBramka.test_bez_flagi_testy_zablokowane` | ZALICZONE (Linux) |
| P4-03 niebezpieczne domyślne ścieżki | CLI wymaga `--dane` i `--zatwierdzone` bez `KOP_DEV=1` | `test_regresja_p3` (CLI z jawnymi ścieżkami), instalator | ZALICZONE (Linux) |
| P4-04 zostawione katalogi tymczasowe przy błędzie | `zainstaluj`: try/except sprzątający | kod; test `test_zainstaluj...` w zestawie technik | ZALICZONE (Linux, pośrednio) |
| P4-05 nazwa `run` przesłaniała `unittest.TestCase.run` | zmiana nazwy `rola_run` w testach | `test_bezpieczenstwo_p4` uruchamia się | ZALICZONE |
| K1 bytecode i obce pliki | `pliki_folderu` lista zamknięta | K1 (5 testów) | ZALICZONE |
| K2 rola run nie zapisuje zatwierdzeń | `mode=ro` + `_wymagaj_admina` | K2 (2) | ZALICZONE (Linux) |
| K3 wykonanie z bajtów | `wczytaj` raz, `faza(pliki)` | K3 (1) | ZALICZONE |
| K4 konto testu nie czyta klucza | acceptance z kontem KOP-TST | K4 | **BLOCKED** (wymaga konta i Windows) |
| K5 zgoda dla innego skrotu | op z `skrot` | K5 (2) | ZALICZONE |
| K6 zgoda jednorazowa | `zuzyte` w stan.db | K6 (1) + asercja w `test_11_stop_nie_zjada_zgody` | ZALICZONE |
| K7 STOP w zatwierdzeniach | `stop` = admin, `wznow` = admin+klawiatura | K7 (2) | ZALICZONE |
| K8 run nie tworzy klucza | `podpisz=None` w roli run | K8 (1) | ZALICZONE |
| K9 wersja i pliki | `WERSJA`, `DOZWOLONE_PLIKI` | K9 (1) | ZALICZONE |
| Podpis: zgodność HMAC | `PodpisLokalny` = `podpisujacy` | Podpisujacy | ZALICZONE |
| Izolacja testów na Windows (Job Object) | ctypes, stałe zweryfikowane w MS Learn (raport dokumentacji) | brak testu wykonanego | **BLOCKED** (Windows; przydział po starcie — okno niezamknięte; `Popen._handle` prywatny) |
| Regresja 0.1.8 (72 / 15 / 25 / 4 / 3) | zmiany mechaniczne | zestawy | ZALICZONE (Linux) |
| Procedura próby ASUS | PROBA_WINDOWS.md p5 | — | NIEWYKONANA (wymaga kont, ACL, zgody Tomka) |

Sumarycznie uruchomione: 142 testy, 0 niepowodzeń, 1 pominięty (K4). Pozycje BLOCKED nie są zaliczone.
