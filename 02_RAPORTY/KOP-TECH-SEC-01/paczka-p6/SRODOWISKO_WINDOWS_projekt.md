# Projekt izolowanego środowiska testowego Windows (punkt 2)

**Stan: PROJEKT. Niczego nie utworzono ani nie zainstalowano. Wymaga zatwierdzenia konfiguracji i kosztów przez Tomka.**

## Zasoby tego kontenera (sprawdzone odczytem)
- Ubuntu 24.04, 4 vCPU (Xeon 2,3 GHz), 16,5 GB RAM (ok. 14,5 GB dostępne), 57 GB wolnego miejsca.
- **Brak `/dev/kvm` i brak flag `vmx`/`svm`: wirtualizacja zagnieżdżona niedostępna. Windows nie uruchomi się w tym kontenerze.**

## Opcje (ceny: tylko zweryfikowane oznaczone; reszta UNVERIFIED)
| Opcja | Co to daje | Koszt | Uwagi |
|---|---|---|---|
| **a. Lokalna maszyna wirtualna na osobnym komputerze** (Hyper-V / VirtualBox / VMware) | prawdziwe jądro Windows, pełne ACL, Job Object, blokowanie plików SQLite | sprzęt i licencja: UNVERIFIED | **Rekomendacja.** Osobny komputer, nie ASUS, nie produkcja. |
| b. Azure, Windows VM Standard_B2s (East US) | prawdziwe Windows w chmurze, łatwe zatrzymywanie | 0,0496 USD/h — zweryfikowane w API cen Azure (2026-12-27 UTC); licencja klienta Windows na Azure UNVERIFIED; większy rozmiar UNVERIFIED | Wymaga konta, subskrypcji, limitu budżetu i harmonogramu wyłączania. Koszt przy 8 h/miesiąc ok. 0,40 USD (B2s), bez VAT i dysku — UNVERIFIED w cenniku dysku. |
| c. Microsoft Evaluation Center (Windows 11 Enterprise, 90 dni) | darmowy obraz do testów | 0 USD (licencja: UNVERIFIED dla celu osobistego) | Warunki wskazują odbiorców z IT dla organizacji; **wymaga sprawdzenia przez Tomka**. Po wygaśnięciu pulpit czarny. |
| d. Windows Sandbox | jednorazowe, szybkie | 0 | Tylko Pro/Enterprise/Education (nie Home). Sieć domyślnie włączona. **Nieodpowiednie** do testów ACL i Job Object. |
| e. Runner GitHub | — | — | **Wykluczony przez właściciela.** |

## Wymagania Windows 11 (dokumentacja Microsoft, zaktualizowana 2026-07-21)
CPU 1 GHz, 2 rdzenie, 64-bit; RAM 4 GB; dysk 64 GB; TPM 2.0; UEFI z Secure Boot. Maszyna: Gen 2, Secure Boot + vTPM, min. 2 vCPU, 4 GB+, 64 GB+.

## Rekomendacja
Opcja **a** (osobny komputer z lokalnym Hyper-V), zapasowo **b** z budżetem i automatycznym wyłączaniem. Opcja d nie nadaje się do wymaganych testów.

## Do zatwierdzenia przez Tomka (przed utworzeniem czegokolwiek)
1. Wybór hosta (osobny komputer lub Azure).
2. Dla Azure: subskrypcja, konto, region, rozmiar, limit budżetu, harmonogram wyłączania, kto trzyma hasło administratora.
3. Podstawa licencyjna obrazu Windows (własna licencja lub warunki ewaluacji — do sprawdzenia).
4. Izolacja sieciowa maszyny testowej od ASUS i produkcji; brak prawdziwych kluczy i danych.
5. Migawka przed każdym przebiegiem testów.
6. Akceptacja kosztu.

Wykonanie tych kroków **nie** jest częścią zlecenia bez tej zgody.
