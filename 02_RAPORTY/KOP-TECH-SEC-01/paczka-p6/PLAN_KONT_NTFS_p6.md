# Plan kont i NTFS — rewizja p6 (rozwiązane sprzeczności)

Poprzednia wersja: `PLAN_KONT_NTFS_p5.md`. SID-y `<SID_*>` ustala administrator po utworzeniu kont; nic nie zostało utworzone.

## Rozwiązane sprzeczności z przeglądu
| Sprzeczność (przegląd) | Decyzja p6 | Uzasadnienie |
|---|---|---|
| ADM bez zapisu do `run\`, a `stan.db` tam leży; migracja i dziennik adminа się nie udają | **ADM: M na `run\`** | Admin zapisuje dziennik (`stop`, `zgoda`, `sesja`) i wykonuje migrację. Kompromis: admin może zmienić stan RUN. Admin jest zaufany w modelu; RUN nadal nie zapisuje zatwierdzeń. |
| RUN musi usuwać odpowiedzi `.ok`/`.dup`, a macierz mu tego nie daje | **RUN nie usuwa nic** | Żądania z losowym przyrostkiem (`<op>-<nonce>`): odpowiedź jest unikalna, nic nie trzeba kasować (`KlientZuzycia`, p6). |
| SIG bez wejścia (traverse) na `run\` i `run\podpis\` przy `/inheritance:r` | **SIG: RX na `run\` i `run\podpis\`; RUN: RX na `run\podpis\`** | Jawne prawo przejścia. Uwaga: RX na `run\` daje SIG odczyt `stan.db` (treści zadań, bez kluczy). UNVERIFIED na Windows: czy wystarcza `SeChangeNotifyPrivilege`. |
| Ścieżka `zatwierdzone` bez prawa przejścia dla RUN | **RUN: RX na `zatwierdzone\`** (odczyt bez zapisu) | Ta sama logika co wyżej. |
| Odwołanie do nieistniejącego dokumentu (`ZAMKNIECIE_LUK_I_PROJEKT.md`) | poprawione (`ZAMKNIECIE_LUK_I_WDROZENIE.md`) | — |

## Macierz (p6)
| Ścieżka | ADM | RUN | SIG | TST |
|---|---|---|---|---|
| `program\` | F | RX | RX | — |
| `zatwierdzone\` | F | RX (bez zapisu) | — | — |
| `zatwierdzone\STOP` (plik) | F | R | — | — |
| `run\` | M | M | RX | — |
| `run\skrzynka\wejscie\` | W (zleceniodawcy) | R | — | — |
| `run\skrzynka\wyjscie\` | R | M | — | — |
| `run\podpis\` | — | RX | RX | — |
| `run\podpis\zadania\` | — | M | M | — |
| `run\podpis\odpowiedzi\` | — | R | M | — |
| `run\podpis\zuzycia\` | — | M | M | — |
| `run\podpis\zuzycia\odpowiedzi\` | — | R | M | — |
| `podpis\` (klucz, rejestr) | — | — | F | — |
| `test-tmp\` | — | — | — | F |

Szablon icacls (dla każdej ścieżki: `/inheritance:r`, `(OI)(CI)`; SID-y do podstawienia):
```
icacls C:\KOPARKA\program              /inheritance:r /grant:r <SID_ADM>:(OI)(CI)F <SID_RUN>:(OI)(CI)RX <SID_SIG>:(OI)(CI)RX
icacls C:\KOPARKA\zatwierdzone         /inheritance:r /grant:r <SID_ADM>:(OI)(CI)F <SID_RUN>:(OI)(CI)RX
icacls C:\KOPARKA\run                  /inheritance:r /grant:r <SID_ADM>:(OI)(CI)M <SID_RUN>:(OI)(CI)M <SID_SIG>:(OI)(CI)RX
icacls C:\KOPARKA\run\podpis           /inheritance:r /grant:r <SID_RUN>:(OI)(CI)RX <SID_SIG>:(OI)(CI)RX
icacls C:\KOPARKA\run\podpis\zadania   /inheritance:r /grant:r <SID_RUN>:(OI)(CI)M <SID_SIG>:(OI)(CI)M
icacls C:\KOPARKA\run\podpis\odpowiedzi /inheritance:r /grant:r <SID_SIG>:(OI)(CI)M <SID_RUN>:(OI)(CI)R
icacls C:\KOPARKA\run\podpis\zuzycia  /inheritance:r /grant:r <SID_RUN>:(OI)(CI)M <SID_SIG>:(OI)(CI)M
icacls C:\KOPARKA\run\podpis\zuzycia\odpowiedzi /inheritance:r /grant:r <SID_SIG>:(OI)(CI)M <SID_RUN>:(OI)(CI)R
icacls C:\KOPARKA\podpis               /inheritance:r /grant:r <SID_SIG>:(OI)(CI)F
```
Uwaga: `icacls /grant:r` zastępuje jawne prawa; kolejność wpisów nie ma znaczenia; po każdym kroku `icacls <ścieżka>` jest porównywany z tabelą.

## Kryteria odbioru ACL (bez zmian względem p5 §3 + nowe)
- Dla każdej ścieżki: zgodność co do liter i zakresu z macierzą, brak ACE spoza macierzy, brak dziedziczenia `(I)`.
- Nowe: KOP-RUN nie ma prawa usuwania (`D`) w `run\podpis\odpowiedzi\` ani `zuzycia\odpowiedzi\` (test negatywny: `del` musi się nie udać).
- Nowe: KOP-SIG nie czyta klucza z innego konta niż własne (klucz tylko w `podpis\`).

## Granice (co pozostaje ryzykiem)
- Admin może zmienić stan RUN (ADM: M na `run\`). Akceptowane jako zaufanie do administratora; do decyzji Tomka.
- Tożsamość procesu w kanale podpisu i zużyć opiera się na ACL katalogu, nie na SID klienta (potok — osobny etap).
- Wszystkie założenia dotyczące dziedziczenia i traverse są UNVERIFIED do czasu testu na Windows.
