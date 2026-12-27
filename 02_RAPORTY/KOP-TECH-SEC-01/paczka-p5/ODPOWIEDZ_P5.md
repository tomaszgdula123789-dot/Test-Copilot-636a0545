# KOP-TECH-MULTI-02 — odpowiedź zbiorcza (paczka p5)

STATUS: **W TOKU (BLOCKED na Windows).** Paczka p5 zbudowana, zweryfikowana i uruchomiona na Linux w izolowanej kopii deweloperskiej. Produkcja pozostaje STOP. Brak uruchomień na ASUS.

## Zastrzeżenie o listach problemów
Zlecenie odwołuje się do problemów **P4-01–P4-05 wskazanych przez Dorotę**. Lista nie była dostępna w tej sesji (ani w repo, ani w komentarzach PR, ani w zleceniu). Numery P4-01–P4-05 zostały nadane wyłącznie przez analizę autora i są oznaczone jako takie. Jeśli Dorota ma inną listę, prosi się o jej przesłanie; wtedy trzeba ją zmapować na ten raport.

## Problemy zamknięte (wg mojej analizy)
- **P4-01 (krytyczny):** RUN mógł podrobić podpis zapisując `.sig` w tym samym katalogu co `.req`. Teraz podpisy są w `odpowiedzi/` (zapis tylko podpisujący).
- **P4-02 (wysoki):** izolacja testów poza Windows była nieistniejąca, a testy uruchamiały się po cichu. Teraz BLOCKED bez `KOP_IZOLACJA_DEV=1`.
- **P4-03 (wysoki):** domyślne `--dane` (w katalogu programu) i `--zatwierdzone` (obok danych). Teraz wymagane jawnie bez `KOP_DEV=1`; instalator generuje skrypty z jawnymi ścieżkami i inicjalizuje zatwierdzenia rolą admin.
- **P4-04 (średni):** przy błędzie zainstalowana kopia zostawiała katalog `.tmp`. Teraz sprzątanie w każdym przypadku.
- **P4-05 (średni):** w zestawie testów metoda `run` przesłaniała `unittest.TestCase.run`, przez co moduł bezpieczeństwa się nie uruchamiał. Naprawione.

## Zweryfikowane (przez kod i testy)
- **Podpisy:** HMAC identyczny z rdzeniem; sfałszowany `.sig` w katalogu zadań jest ignorowany; zły format odrzucany.
- **Jednorazowość zgód:** zużycie w `stan.zuzyte` w tej samej transakcji co start zmiany; zgoda dla innego skrótu nie działa.
- **Integralność kodu:** lista zamknięta plików, brak bytecode, wykonanie z bajtów odczytanych raz.
- **Kolejność uruchamiania:** instalator najpierw tworzy zatwierdzenia rolą admin, dopiero potem uruchamia rolę run; podpisujący musi działać przed rolą run (bez niego publikacja jest wstrzymana, nie wysyłana bez podpisu).

## Nie zweryfikowane — BLOCKED
- Job Object na Windows: stałe i struktury zgodne z dokumentacją MS (potwierdzone raportem), ale przydział po starcie procesu ma okno czasowe, a `Popen._handle` jest prywatnym atrybutem. Wymaga testu na Windows.
- Uprawnienia NTFS i kont (KOP-RUN / KOP-ADM / KOP-TST / KOP-SIG): nie zastosowane (zakaz). K4 wymaga konta.
- Zachowanie `mode=ro` przy braku pliku `-journal` na Windows: nie potwierdzone dokumentacją.

## Dowody
Paczka, manifest SHA-256, logi z kodami wyjścia, diffy p4→p5 i p3→p5, macierz wymagań — w tym katalogu.

## Blokady
1. Lista P4-01–P4-05 od Dorota AI (do zmapowania).
2. Konta, ACL i próba na Windows (decyzja Tomka).
3. Wynik niezależnego przeglądu (subagent w tle; zostanie dołączony, jeśli wpłynie przed odbiorem).

## Wynik niezależnego przeglądu (subagent, tylko do odczytu) i reakcja
Przegląd dotyczył p3→p4 (statyczny). Część ustaleń nadal dotyczy p5.

**Zamknięte w p5 (lokalnie):**
- #8 podpisujący padał na błędach systemu plików i czytał duży plik przed sprawdzeniem rozmiaru → rozmiar przed odczytem, błędy per zadanie.
- #13 archiwum wersji zapisywane przed zatwierdzeniem / usuwane przed zatwierdzeniem → po zatwierdzeniu.
- #14 `json.loads` na pustej migawce w `_wznow` powodował wyjątek w każdym obiegu → BLOCKED.
- #15 domyślne `--dane` w katalogu programu → od p4 wymagane jawnie (dev tylko z `KOP_DEV=1`).

**Potwierdzone, NIE zamknięte w kodzie — BLOCKER architektoniczny:**
- #1 (KRYTYCZNE) F1 to flaga CLI, nie granica tożsamości. Ten sam konto może uruchomić `--rola admin` i wskazać inny `--zatwierdzone`. Zamknięcie wymaga oddzielnych kont systemowych i ACL NTFS, których nie wolno zmieniać w tym zleceniu. Dopóki tego nie ma, p5 nie spełnia zabezpieczenia zatwierdzeń.
- #2 (KRYTYCZNE) `testuj` uruchamia kod propozycji w roli admin, który ma klucz i zatwierdzenia. Poza Windows izolacja jest tylko flagą deweloperską. Wymaga konta TEST bez dostępu do danych i Job Object potwierdzonego na Windows.
- #3 (WYSOKIE) zatwierdzona umiejętność wykonuje się jako zwykły proces tego samego konta, więc `mode=ro` nie chroni przed zapisem bezpośrednio do pliku bazy.
- #4 (WYSOKIE) zgoda w `stan.db` (zapisywalnej przez RUN) — można ją usunąć i wykonać ponownie. Wymaga przeniesienia zużycia do magazynu tylko-do-zapisu dla podpisującego lub do konta administratora.
- #5 (WYSOKIE) `_wznow`/`_cofnij` wykonują fazę `cofnij` na podstawie wiersza `W_TOKU` w `stan.db` bez sprawdzenia zgody. Ta sama przyczyna co #4.
- #6 (WYSOKIE) podpisujący podpisuje dowolne wiadomości w poprawnym formacie, więc RUN może uzyskać podpis fałszywych RESULT/ACK. Konta mogą ograniczyć RUN; sama walidacja formatu tego nie rozstrzyga.
- #7 (ŚREDNIO-WYSOKIE) STOP usuwalny przez RUN — ACL katalogu zatwierdzeń.
- #9 (ŚREDNIE) klucz `0o600` na Windows nie chroni; wymaga ACL.
- #10 (ŚREDNIE) `.sig` nie jest weryfikowane przez klienta (bez klucza nie da się) — świadoma granica.
- #11 (ŚREDNIE) TOCTOU ścieżek sandboxu (junction) — wymaga izolacji procesu.
- #12 (NISKIE) łańcuch napraw umożliwia zmianę bez zgody w trybie PELNY — do decyzji.

**Wniosek:** p5 jest kandydatem zawierającym poprawki lokalne, ale **nie zamyka granic bezpieczeństwa**. Odbiór jako zamknięcie etapu bezpieczeństwa wymaga decyzji Tomka o kontach i ACL (BLOCKER), oraz testów na Windows.

## Status
**BLOCKED** (architektura i Windows), nie DONE. Produkcja STOP.
