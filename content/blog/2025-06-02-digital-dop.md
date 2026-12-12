---
title: "Digital DoP&C - Cyfrowa Deklaracja Właściwości Użytkowych i Zgodności (CPR 2024)"
reviewed: "2026-03-31"
date: "2025-06-02"
author: "mgr inż. Violetta Gładysz-Oczalska | Redakcja NowyCPR.pl | Multicert Sp. z o.o."
category: "Cyfryzacja"
tags: ["Digital DoP&C", "DoP&C", "cyfryzacja", "XML", "dokumentacja", "CPR 2024"]
excerpt: "CPR 2024/3110 zastępuje DoP cyfrową DoP&C (Deklaracją Właściwości Użytkowych i Zgodności). Format XML, QR kody, repozytoria cyfrowe. Jak się przygotować i jakie są wymagania techniczne?"
image_url: /images/blog/digital-dop.jpg
template: "aktualnosci"
sources:
  - Rozporządzenie (UE) 2024/3110 art. 7–9 — EUR-Lex|https://eur-lex.europa.eu/eli/reg/2024/3110/oj
  - EUR-Lex — akty delegowane KE do CPR 2024|https://eur-lex.europa.eu/search.html?query=2024/3110&DB_TYPE_OF_ACT=regulation
---

# Digital DoP&C — Cyfrowa Deklaracja Właściwości Użytkowych i Zgodności

Producent przekazuje kopię Deklaracji Właściwości Użytkowych i Zgodności (DoP&C) drogą elektroniczną (art. 16 ust. 1 CPR 2024/3110). Może też udostępnić ją na stronie internetowej, jeżeli spełni warunki z art. 16 ust. 2. Nowa nazwa dokumentu — DoP&C zamiast dotychczasowej DoP — odzwierciedla rozszerzone wymogi: deklaracja musi teraz potwierdzać nie tylko właściwości użytkowe, ale też **zgodność** wyrobu z wymaganiami CPR 2024.

## Czym jest DoP&C i czym różni się od DoP?

DoP (Deklaracja Właściwości Użytkowych) to dokument z CPR 305/2011. CPR 2024/3110 zastępuje go **DoP&C** (Deklaracją Właściwości Użytkowych i Zgodności), która:

| Cechy | Stara DoP (CPR 305/2011) | Nowa DoP&C (CPR 2024/3110) |
|---|---|---|
| Format | Papier lub PDF | Papier/PDF nadal dopuszczalne; docelowo XML po aktach delegowanych KE |
| Zawartość | Właściwości użytkowe | Właściwości użytkowe + potwierdzenie zgodności |
| Dostępność | Dołączana do wyrobu | Kopia przekazywana drogą elektroniczną albo udostępniana na stronie internetowej (art. 16) |
| Środowisko | Opcjonalnie | Obowiązkowo etapami — oddzielnie dla każdej grupy wyrobów |
| System | AVCP | AVS |

> **Ważne**: Publikacja DoP&C na stronie internetowej jest **dozwoloną alternatywą**, a nie obowiązkiem (art. 16). Format XML oraz centralny system europejski wymagają aktów delegowanych KE — oczekiwanych nie wcześniej niż 2027.

## Wymagania techniczne (stan na luty 2026)

### Co jest wymagane od producenta, który sporządza DoP&C
- przekazanie kopii DoP&C drogą elektroniczną albo udostępnienie jej na stronie internetowej na warunkach z art. 16 ust. 2
- Przechowywanie przez **10 lat** od daty wprowadzenia wyrobu do obrotu
- Format PDF jest akceptowany jako forma "cyfrowej" dostępności

### Co jest planowane, ale wymaga aktów delegowanych KE
- **Format XML/JSON** — Komisja Europejska opracowuje standard techniczny; oczekiwany nie wcześniej niż 2027
- **Schema XSD** — zostanie dostarczona przez KE razem z aktem delegowanym
- **Centralny europejski system dostępu** (repozytorium KE) — planowany na 2027-2028
- **Unikalne identyfikatory** (np. DOI) — do określenia przez akty delegowane

> **Uwaga**: CPR 2024 **nie wskazuje żadnej istniejącej normy EN** określającej format XML dla Digital DoP&C — taki standard jest dopiero opracowywany. Wszelkie odwołania do konkretnych norm są przedwczesne.

### Oznakowanie wyrobu (stan na luty 2026)
- **Dobrowolny QR kod** na etykiecie CE prowadzący do DoP&C — dobra praktyka, ale jeszcze nie obowiązkowy
- **Numer referencyjny lub link URL** w dokumentacji — ułatwia odbiorcy znalezienie dokumentu
- Obowiązkowy QR kod na etykiecie: dopiero po aktach delegowanych KE

## Harmonogram zmian CPR

| Data | Wymóg |
|------|-------|
| **7 stycznia 2025** | Wejście w życie CPR 2024/3110 |
| **8 stycznia 2026** | Ogólna data rozpoczęcia stosowania CPR 2024/3110. DoP&C staje się obowiązkowa osobno dla każdej rodziny wyrobów (art. 95 ust. 9) |
| **8 stycznia 2027** | Sankcje za naruszenia (Art. 92 CPR 2024) |
| **Osobno dla każdej rodziny wyrobów** | Obowiązek deklarowania GWP w DoP&C — rok po przyjęciu przez Komisję aktu wykonawczego dla tej rodziny, chyba że akt wskaże późniejszą datę (art. 95 ust. 9) |

## Dane środowiskowe w DoP&C

Nowością w DoP&C jest konieczność uwzględnienia **danych środowiskowych** (osobno dla każdej rodziny wyrobów). Producent będzie musiał deklarować:
- **GWP** (Global Warming Potential) — kg CO₂ eq na jednostkę wyrobu
- Od 9 stycznia 2030 r. także wskaźniki ODP, AP, EP, POCP, ADP i WDP (art. 15 ust. 3)

Dane te mogą być weryfikowane przez **System AVS 3+** (nowy system w CPR 2024 przeznaczony do walidacji danych środowiskowych) — jednostka notyfikowana sprawdza poprawność obliczeń LCA i wydaje raport walidacyjny.

## Dostawcy rozwiązań Digital DoP&C

Europejskie platformy DoP&C:
- **CSTB** (Francja) — Construction Digital Hub
- **IBU** (Niemcy) — Digital Product Passport (z EPD)

## Korzyści Digital DoP&C

- Automatyczna aktualizacja informacji (bez druku nowych dokumentów)
- Łatwiejszy dostęp dla projektantów, wykonawców i organów nadzoru
- Redukcja kosztów druku i dystrybucji
- Integracja z systemami BIM (IFC, Revit, Archicad)
- Śledzenie wyrobów w łańcuchu dostaw (blockchain, QR)
- Gotowość do Cyfrowego Paszportu Wyrobu (DPP)

## Jak się przygotować?

1. **Zaktualizuj terminologię** — zmień "DoP" na "DoP&C" we wszystkich dokumentach, na stronie internetowej i w materiałach handlowych
2. **Wybierz dostawcę platformy** Digital DoP&C lub zbuduj własne repozytorium XML
3. **Przeszkol zespół** w zakresie XML, nowej terminologii i systemów cyfrowych
4. **Zaktualizuj etykiety CE** — dodaj QR kody prowadzące do DoP&C online
5. **Zmigruj dokumentację** istniejących wyrobów (stare DoP → nowe DoP&C)
6. **Zbierz dane środowiskowe** od dostawców (pod kątem przyszłego obowiązku GWP)
7. **Przetestuj system** przed rozpoczęciem nowych obowiązków dla Twojej rodziny wyrobów

---

**Digital DoP&C to przyszłość dokumentacji budowlanej** — przygotuj się już dziś! O ocenę zgodności w systemach AVS przez partnerskie jednostki notyfikowane możesz zapytać [Multicert](https://www.multicert.pl) – ich przedstawiciela w Polsce. Weryfikację deklaracji EPD prowadzi program [EPD Polska](https://www.epd.org.pl).

---

*Jeśli cyfrowa deklaracja właściwości użytkowych i zgodności budzi Wasze pytania, chętnie na nie odpowiemy. Zapraszamy do kontaktu na biuro@multicert.pl, bez zobowiązań.*
