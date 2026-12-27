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
