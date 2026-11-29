# Aircraft Lab 1.0

České testovací prostředí z výkonností letadel. Obsahuje 130 typů označených šedě v ICAO sloupci tabulky AIRCRAFT k 29. 11. 2026:

- Airliners: 58
- Business jets: 24
- General aviation: 36
- Military: 12

## Použití

Otevři `index.html` v prohlížeči. Aplikace je samostatná, bez instalace a externích závislostí; funguje také offline.

Vyber jednu či více kategorií, výrobce a délku testu. Kompletní mix zahrnuje všechny typy. Otázky se v jednom testu neopakují. Zadávají se ICAO, WTC, APC, Cruise TAS (kt) a Ceiling FL. Tab přepíná pole, Enter vyhodnocuje a pokračuje. Chybná a nevyplněná pole zčervenají a zobrazí řešení. Prázdné pole má nula bodů, každé správné pole jeden bod.

Číselné odpovědi se porovnávají přesně s tabulkou. TAS se zadává v kt, dostup jako FL: 390 nebo FL390. Mezery a velikost písmen se ignorují, lze psát i 450 kt. Výšky v celých stopách (39000) se automaticky nepřevádějí na flight level.

Debrief zahrnuje úspěšnost kolonek i celých letadel, průměrný čas odpovědi, chyby, opakování chybných typů a export výsledků do CSV. Posledních 30 ukončených testů a rozpracovaný test se ukládají do localStorage daného prohlížeče a adresy. Při blokovaném úložišti lze testovat, výsledky se ale nepřenášejí přes obnovení stránky. Data se neposílají na server.

## GitHub Pages

1. Nahraj obsah balíčku do kořenové složky repozitáře (přímo index.html, ne celou nadřazenou složku).
2. Zapni GitHub Pages pro požadovanou větev a kořenovou složku.
3. Otevři adresu své stránky.

Stačí i samotný index.html. Pro funkční odkaz ke stažení balíčku přidej vedle něj také původní ZIP s názvem Aircraft_Lab_GitHub_Pages_v1_0.zip. Na zveřejněné stránce jsou přibalená data dostupná návštěvníkům s přístupem na stránku.

## Zdroj

https://docs.google.com/spreadsheets/d/1bRkZGmQVvdvOZnwPe6JE4GGxJlTonJfar9hA_Ifcm-o/edit

Výběr je určen efektivním pozadím #e0e0e0 v ICAO buňce. Hodnoty pocházejí přesně ze sloupců A (ICAO), B (výrobce), C (typ), D (WTC), E (APC), M (Cruise TAS) a O (Ceiling FL). Sloupce ROC a IAS se nepoužívají. Bombardier Aerospace (Canada) se ve filtru řadí pod Bombardier. Data jsou uložený snímek, nepřipojují se živě k tabulce.

## Vývoj

Zdrojové soubory jsou v src/, data v data/aircraft.json. `python3 build.py` sestaví samostatné dist/index.html a balíček pro GitHub Pages. `node --test qa/engine.test.js` ověří výběr dat a pravidla hodnocení. Nejsou potřeba npm závislosti.
