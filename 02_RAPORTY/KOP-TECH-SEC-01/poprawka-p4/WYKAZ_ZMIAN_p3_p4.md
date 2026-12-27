# Wykaz zmian p3 → p4 (KOP-TECH-SEC-01)

Pełny diff: `DIFF_p3_p4.txt` (1140 linii). Statusy plików z pełnymi SHA-256: `dowody/STATUS_PLIKOW_p3_p4.txt`. Numery linii dotyczą `technik.py` z paczki p4.

Zachowano bez zmian: `umiejetnosci/*` (w tym `WBUDOWANE`), `zadanie_testowe.py`, `INSTALUJ.cmd`, `testy/test_zabicia.py`, `testy/atrapa_gh.py`, `testy/dowod_*.py`. Usunięto przestarzałe logi p3 (`testy.log`, `zabicia_*.log`), bo opisywały kod p3.

## F1 — role i magazyny zatwierdzeń (technik.py)
| Linia | Zmiana |
|---|---|
| 21–23 | `DOZWOLONE_PLIKI`, `NAZWA_ZATWIERDZEN`, `KOD_DLUGOSC = 16` |
| 531 | `Technik.__init__(..., rola="admin", zatwierdzone=None, podpisz=None)`. Schemat: `stan.db` = zadania, wychodzace, zuzyte, dziennik. |
| 564 | `_otworz_zatwierdzenia`: rola run → `mode=ro` (brak pliku = wyjatek); rola admin → zapis. Tabele: zgody, umiejetnosci, propozycje, wycofane, sesja |
| 584 | `_zapisz_wbudowane` tylko w roli admin |
| 593 | `_wymagaj_admina` (PermissionError) |
| 625 | `txz()`: transakcja w zatwierdzeniach |
| 642 | `zamknij()` zamyka tez `zat` |
| 658–669 | `stop` / `wznow_po_stop` wymagaja admina; STOP w `zatwierdzone\`; `bramka` czyta STOP stamtad |
| 703 | `ustaw_sesje` (admin, `txz`) |
| 1160 | `zgoda` (admin, kod 16 znakow) |
| 1095–1158 | `zainstaluj` (admin, kopia atomowa: tmp → `os.replace`, F10), `wycofaj`, `przywroc` (admin, `txz`) |
| 758–771 | `uprawnienie`: zgoda = `zat.zgody` i brak w `stan.zuzyte`; kod 16 znakow |
| 931–960 | `_wykonaj`: zuzycie zgody = `INSERT OR IGNORE INTO zuzyte` (stan) |
| 994 | `_zapotrzebowanie` zapisuje do `zapotrzebowania\`, nie do `propozycje` |
| 1074 | `przeglad_propozycji` (admin) |
| 1172–1250 | CLI: `--rola {run,admin}` (domyslnie run), `--zatwierdzone`, polecenie `przeglad`, `BLOCKED` przy braku zatwierdzen |
| 1212–1217 | `ADMIN_POLECENIA`, `KLAWIATURA_POLECENIA` (bez `stop`), `_polecenie` z kontrola roli |

## F2 — integralnosc kodu
| Plik / linia | Zmiana |
|---|---|
| `technik.py` 280–299 `pliki_folderu` | Tylko `umiejetnosc.json` i `kod.py`. Katalogi (w tym `__pycache__`), `.pyc`, dowiazania i obce pliki = ValueError. Wymagane oba pliki. |
| `uruchom.py` (cały) | Kod z bajtow (`base64` w stdin), `exec(compile(...))` w `types.ModuleType`. Brak `importlib`, brak sciezki. |
| `technik.py` 732–756 `faza` | Argument `pliki` (bajty); `-I -B -S`; izolacja ustawia TEMP w katalogu tymczasowym |

## F3 — TOCTOU
| Linia | Zmiana |
|---|---|
| 719–730 `wczytaj` | Czyta pliki raz; skrot liczony z tych samych bajtow; zwraca `(pliki, opis, skrot)` |
| 931 `_wykonaj(mid, pliki, ...)`, `_cofnij`, `_wznow`, `_napraw`, `testuj` | Wszystkie fazy przyjmuja bajty, nie sciezke |

## Separacja podpisu
| Linia | Zmiana |
|---|---|
| 364–460 `SkrzynkaGitHub` | `self.podpisz` (funkcja) zamiast `sekret`; `tresc` = `self.podpisz(kanon([cel, w]))` — ten sam tekst, te same bajty, te same podpisy |
| 473–497 | `klucz_podpisu_wczytaj`, `PodpisLokalny` (tylko administracja i testy; klucz tworzony leniwie) |
| 499–528 | `KlientPodpisu` (RUN): zapis `<skrot>.req`, czekanie na `<skrot>.sig`, timeout = wyjatek (fail closed) |
| `podpisujacy.py` (nowy) | Osobny proces, osobne konto; nie importuje technik.py; sprawdza nazwe = SHA-256 tresci, rozmiar, format; podpisuje HMAC-SHA256 |

## Izolacja testow propozycji
| Linia | Zmiana |
|---|---|
| 90–127 `_ogranicz_zadanie_windows` (nowe) | Job Object: 1 proces, 256 MiB, zamkniecie przy zamknieciu uchwytu. **NIEZWERYFIKOWANE na Windows.** |
| 129 `uruchom(..., izolacja=False)` | Na Windows z `izolacja=True` → Job; brak Job = wyjatek |
| `testuj` 1016–1072 | Wszystkie fazy z `izolacja=True`; `_wymagaj_admina` |

## Integralnosc skrotow i kodu zatwierdzenia
- Pelny SHA-256 przy instalacji (`zainstaluj`, sprawdzenie przed i po kopii); kopia pod robocza nazwa i `os.replace`.
- Kod zatwierdzenia 16 znakow (64 bity) zamiast 8 — `zgoda`, `zainstaluj`, CLI.
- Skrot wbudowany `diagnoza_systemu` nie zmienił sie (`WBUDOWANE` bez zmian).

## Instalator i testy
- `instaluj.py`: przed proba `--rola admin status` (tworzy zatwierdzenia); STOP przez `--rola admin stop` (bez klawiatury).
- Testy istniejace (zmiany mechaniczne, asercje bez zmian): `test_technik.py` (magazyny: `t.zat`, sciezka STOP, sciezka specyfikacji, `[:16]`, `hmac`, `dont_write_bytecode`, CLI z rola), `test_regresja_p3.py` (`--rola admin`), `test_regresja_017/018.py` i `test_diagnoza_srodowisko.py` (`dont_write_bytecode`).
- Nowe: `testy/test_bezpieczenstwo_p4.py` (20 testow + 1 pomijany K4, razem 21 metod).

## Czego wykaz nie pokrywa
- Wynik wykonania zestawow: NIEWYKONANY (zakaz uruchamiania w tym zleceniu).
- Sciezki ACL: nie zastosowane (wymagaja kont i zgody administratora).
