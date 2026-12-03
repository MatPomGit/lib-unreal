# lib-unreal: roadmapa

**Wersja planu:** 1.0.0 · **Data:** 2026-12-03 · **Priorytet:** P2 (uruchomić po potwierdzeniu odbiorcy lub środowiska)
**Szacunek:** 1–2 po dostępie do edytora PR do odbioru zaplanowanego zakresu. To liczba pakietów pracy, nie procent gotowości ani gwarancja wydania.

## Punkt wyjścia

0.1.0: lokalny klient inicjalizacji i `tools/list` z paginacją; brak E2E z uruchomionym edytorem.

Wersja źródłowa zapisana w metadanych: `0.1.0`.

Źródła: [main ce2a60f2b1](https://github.com/MatPomGit/lib-unreal/commit/ce2a60f2b118ca41e879c8a755ace90b5883f6be) · [README](https://github.com/MatPomGit/lib-unreal/blob/ce2a60f2b118ca41e879c8a755ace90b5883f6be/README.md) · [PROJECT_STATE.yaml](https://github.com/MatPomGit/lib-unreal/blob/ce2a60f2b118ca41e879c8a755ace90b5883f6be/PROJECT_STATE.yaml) · [kod](https://github.com/MatPomGit/lib-unreal/blob/ce2a60f2b118ca41e879c8a755ace90b5883f6be/src/lib_unreal/__main__.py).

## Kolejność realizacji

1. **Pierwsze zadanie.** Potwierdzić handshake i listowanie na rzeczywistym edytorze, zapisując wersję, tryb odpowiedzi i ograniczenia widocznej listy. Użyć projektu testowego.
2. **Weryfikacja.** Sprawdzić limit czasu, niespójną odpowiedź, paginację i utrzymanie połączenia wyłącznie z loopback. Zbudować wheel oraz sprawdzić czystą instalację.
3. **Odbiór i dalszy zakres.** Przypiąć działający przykład diagnostyczny. Bez `tools/call`, modyfikacji scen i zdalnego dostępu.

## Kryterium zamknięcia

Pakiet albo minimalny przepływ offline zweryfikowany poza checkoutem, udokumentowane testy na docelowym SHA i jeden opisany przypadek użycia. Walidacja urządzenia wyłącznie tam, gdzie jest wymagana przez zakres. Stabilne wydanie wymaga dodatkowo niezależnej recenzji, licencji, zgodności kontraktu, autoryzacji oraz testu instalacji wydanego artefaktu.
