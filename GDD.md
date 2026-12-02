# Neurohorror — Game Design Document

> Wersja: 0.1 · Ostatnia aktualizacja: 02-12-2026

## Spis treści

1. [Przegląd](#1-przegląd)
2. [Założenia](#2-założenia)
3. [Rozgrywka](#3-rozgrywka)
4. [Mechaniki EEG](#4-mechaniki-eeg)
5. [Sterowanie](#5-sterowanie)
6. [Postacie](#6-postacie)
7. [Przeciwnicy](#7-przeciwnicy)
8. [Przedmioty](#8-przedmioty)
9. [Lokacje i level design](#9-lokacje-i-level-design)
10. [Świat i lore](#10-świat-i-lore)
11. [Fabuła](#11-fabuła)
12. [Styl graficzny](#12-styl-graficzny)
13. [Dźwięk](#13-dźwięk)
14. [UI / UX](#14-ui--ux)
15. [Technologia](#15-technologia)
16. [Zakres: MVP i stretch goals](#16-zakres-mvp-i-stretch-goals)
17. [Historia zmian](#17-historia-zmian)

---

## 1. Przegląd

**Pitch:** Psychologiczny horror w duchu Lovecrafta, w którym badacz zjawisk nadprzyrodzonych trafia do niepokojącej 
posiadłości. Grą sterujesz własnym mózgiem: twój stan umysłu, odczytywany przez czepek EEG, zmienia świat wokół ciebie.

**Gatunek:** horror psychologiczny, eksploracyjny, z elementami zagadek i sterowaniem BCI (EEG)

**Perspektywa:** pierwszoosobowa (FPP)

**Platforma:** PC (+ czepek EEG)

**Silnik:** Godot / Unity

**Czas rozgrywki:** 
- Demo: ok. 10-15 minut

## 2. Założenia

- Horror psychologiczny w FPP, klimat Lovecrafta
- Wersja demo jest robiona z myślą o pokazywaniu jej na stanowisku koła
- Jedna lokacja: większy dom + podwórko, reszta poza borderem
- Na początku szare klocki zamiast finalnych assetów - skupiamy się na kodzie i mechanikach
- Każda mechanika EEG ma fallback na klawiaturę
- Mechaniki to osobne moduły, które da się przenieść do innej gry

## 3. Rozgrywka

**Cel gracza:** przejść przez "lokacje" domu i dotrzeć do [celu] [do ustalenia]

**Główna pętla rozgrywki:** 

1. Eksplorujesz dom i szukasz wskazówek
2. Trafiasz na przeszkodę/zagrożenie i pokonujesz je własnym stanem umysłu
3. Zdobywasz przejście/wskazówkę/item i idziesz dalej

**Warunki przegranej:** [do ustalenia]

**Warunki wygranej / zakończenia:** [do ustalenia]

## 4. Mechaniki EEG

### Szablon mechaniki

| Pole | Opis |
| --- | --- |
| Nazwa | |
| Sygnał EEG | |
| Co robi gracz | |
| Co dzieje się w grze | |
| Feedback (obraz / dźwięk) | |
| Fallback na klawiaturze | |
| Związek z lore | |
| Właściciel | |
| Status | pomysł / prototyp / działa z klawiaturą / działa z czepkiem |


### Kalibracja [ zależy od Neurostate ]

**Przebieg:**

**Czas trwania:**

**Co zapisujemy:**

## 5. Sterowanie

| Akcja                     | Klawiatura / mysz | EEG             |
|---------------------------|-------------------|-----------------|
| Ruch                      | WASD              | -               |
| Rozglądanie się           | mysz              | -               |
| Interakcja z przedmiotami | E/LPM             | -               |
| Interakcje za pom. EEG    | -                 | [do ustalenia ] |

## 6. Postacie [poza MVP]

### [Bohater]

**Opis wyglądu:**

**Historia:**

**Motywacja:**

**Zdolności:**

### [NPC]

**Opis wyglądu:**

**Rola w fabule:**

**Prawdziwe zamiary:**

**Dialogi:** [link]

## 7. Przeciwnicy

### [Przeciwnik]

**Opis:**

**Zachowanie:**

**Jak go unikać:**

**Związek z mechanikami EEG:**

### Potwór

**Opis wyglądu:** [do ustalenia, ziomek co szybko sie porusza, po drzewach itp.]

**Rola w fabule:** Jest on na podwórku oraz poza borderem, randomowo śledzi gracza.

**Związek z mechanikami EEG:** przy dużym stresie może zacząć gonić gracza

## 8. Przedmioty [później]

| Przedmiot | Opis | Gdzie występuje | Funkcja w grze |
| --- | --- | --- | --- |
| | | | |

## 9. Lokacje i level design

### Lokacja dema

**Opis:** większy dom (grywalny) + podwórko, reszta mapy poza borderem (w początkowej fazie nie musi nawet istnieć ta 'reszta')

**Klimat:** [do ustalenia]

**Kluczowe miejsca:** [do ustalenia]

**Szkic mapy:** [link do FigJama]

## 10. Świat i lore

**Setting (miejsce, czas):** [do ustalenia]

**Oś czasu:**

| Kiedy | Wydarzenie |
| --- | --- |
| | |

**Frakcje i motywy:**

## 11. Fabuła [później]

**Zawiązanie akcji:**

**Rozwinięcie:** [poza MVP]

**Zakończenia:** [poza MVP]

## 12. Styl graficzny

**Kierunek:** kanciaste modele w stylu ery PS1, ziarno na teksturach; w MVP szare klocki

**Kolorystyka:** [do ustalenia]

**Oświetlenie i atmosfera:** [do ustalenia]

**Moodboard:** [link do FigJama]

## 13. Dźwięk

**Muzyka:**

**Efekty dźwiękowe:**

**Głosy:**

## 14. UI / UX

**HUD:**

**Menu:**

**Ekran kalibracji:**

**Feedback stanów gracza:**

## 15. Technologia

**Silnik:** Godot / Unity

**Odbiór sygnału EEG:** apka Neurostate [do uzgodnienia z teamem projektu]

**Czepek:** [do ustalenia czepek czy czepek + opaska]

**Repozytorium:** [Github](https://github.com/KN-Neuron/neurohorror-2)

## 16. Zakres: MVP i stretch goals

**MVP:**

- Małe demo na zaproponowanej lokacji nadające się do prezentowania na stanowisku koła, nie zajmujące dużo czasu

**Kryterium ukończenia MVP:**

- osoba spoza zespołu przechodzi grę w czepku bez podpowiedzi, a każda zaimplementowana mechanika zadziałała przynajmniej raz (propozycja)


## 17. Historia zmian

| Data | Kto | Co zmieniono |
| --- | --- | --- |
| 02-12-2026 | Kamil | Pierwsza wersja GDD dla MVP |
