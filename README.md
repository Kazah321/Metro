# Metro — podniszczona stacja metra w 3D

> **Stan na 08.12.2026: projekt wraca do rozwoju. Osoby, które nad nim pracowały —
> zapraszam z powrotem.**

Studencki projekt zespołowy w Blenderze: scena podniszczonej stacji metra
z wyposażeniem (ławki, kosze, fontanna, kolejka). Prace trwały od 28.02.2020
do 27.04.2020.

## Kto nad nim pracował

| Osoba | Commity | Wkład |
|---|---|---|
| Masiek9 | 6 | ławka i kosz na śmieci (.fbx), zdjęcia szkiców dworca, tutorial wypalania tekstur |
| Kazah321 (Mateusz Błachacz) | 3 | założenie repozytorium, fontanna, tutorial materiałów |
| qjuba2211 | 2 | model kolejki (`ciufcia.blend`) |
| Speaker3gp | 1 | model stacji (`Metro_stat.blend`) |

## Co jest zrobione — gałąź po gałęzi

Każdy element powstawał na osobnej gałęzi. `master` zawiera tylko ten plik.

| Gałąź | Autor | Data | Zawartość |
|---|---|---|---|
| `Dworzec` | Speaker3gp | 13.03.2020 | `Metro_stat.blend` (1 MB) — model stacji |
| `Projekt_Dworca` | Masiek9 | 13.03.2020 | 3 zdjęcia szkiców projektu dworca (06.03.2020) |
| `MB_fonntanna` | Kazah321 | 27.03.2020 | `fontanna.blend` (4,8 MB) — fontanna |
| `JM_MetroModel` | qjuba2211 | 10.04.2020 | `ciufcia.blend` (1,3 MB) — kolejka; zawiera też fontannę z `MB_fonntanna` |
| `kosz` | Masiek9 | 03.04.2020 | `kosz_na_smieci.fbx` |
| `ML_lawka` | Masiek9 | 09.04.2020 | `lawka.fbx` (5 MB) i `kosz_na_smieci.fbx` |
| `MB_lawka` | Kazah321 | 28.02.2020 | pusta (sam start, ławki nie dodano) |
| `tutorial_materialy` | Kazah321 | 18.04.2020 | `material.blend` + tekstury: beton, drewno, plener |
| `tutorial_bake` | Masiek9 | 27.04.2020 | `Bake_tutorial_kamienie.blend` — wypalanie tekstur kamieni |

## W jakim stanie jest projekt

- **Gotowe pojedyncze modele:** stacja, kolejka, fontanna, ławka, kosz.
- **Gotowe materiały szkoleniowe:** tutorial materiałów i tutorial wypalania tekstur.
- **Nie zrobione:** złożenie wszystkiego w jedną scenę stacji, efekt „podniszczenia”
  (zużyte materiały, gruz, oświetlenie), render końcowy, opis projektu.
- Żadna gałąź nie została scalona do `master`.

## Co dalej — propozycja na wznowienie

1. Scalić modele z gałęzi do jednego katalogu (`modele/`) na `master`.
2. Złożyć scenę stacji w `Metro_stat.blend` z gotowym wyposażeniem.
3. Dodać zniszczenia i oświetlenie, zrobić render.
4. Opcjonalnie: przenieść scenę do silnika gry (Godot/Unity) jako poziom do zwiedzania.

## Powrót do projektu

Jeśli pracowałeś nad Metro i chcesz wrócić: otwórz zgłoszenie (issue) albo napisz
do Kazah321, którą część chcesz wziąć.
