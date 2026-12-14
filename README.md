# MORAS - od logičkih sklopova do asemblera i jezika Jack

Zadaće i projekt iz kolegija **Moderni računalni sustavi**,
Fakultet primijenjene matematike i informatike Osijek.
Gradivo prati pristup *Nand2Tetris*: računalo se gradi od logičkih vrata,
preko asemblera, do programa pisanih u jeziku višeg reda.

**Autorica:** Mia Macan

---

## Sadržaj

- [Struktura repozitorija](#struktura-repozitorija)
- [Projekt: standardna biblioteka](#projekt-standardna-biblioteka)
- [Zahtjevi](#zahtjevi)
- [Kako pokrenuti](#kako-pokrenuti)

---

## Struktura repozitorija

| Mapa | Sadržaj |
| --- | --- |
| `zadaca_1/` | logički izrazi i sklopovi (HDL), dokazi u Coqu, uključujući model ALU-a |
| `zadaca_2/` | čipovi `IsPalindrome`, `RAM512`, `TwosCompl` i program u Hack asembleru |
| `zadaca_3/` | asembler za Hack u Pythonu s makro naredbama |
| `zadaca_4/` | prevoditelj VM koda u Pythonu i primjeri VM programa (binarno pretraživanje, dijeljenje, ostatak, minimum, Lucasovi brojevi) |
| `Zadaća_5/` | Jack programi: QuickSort, klasa `Vint` i crtanje grafa funkcije |
| `Mia Macan - projekt Standardna biblioteka/` | strukture podataka u jeziku Jack |

## Projekt: standardna biblioteka

Svaka mapa sadrži implementaciju u `.jack` datotekama, prevedene `.vm`
datoteke i `Main.jack` s primjerom korištenja.

| Mapa | Struktura |
| --- | --- |
| `List/` | dvostruko povezana lista |
| `Stack/` | stog |
| `Queue/` | red |
| `PQueue/` | prioritetni red |
| `Set/` | skup |
| `Vector/` | dinamički niz |
| `BST/` | binarno stablo pretraživanja |
| `Vec/` | matematički vektor |
| `Mat/` | matrica i operacije s vektorima |

## Zahtjevi

- [Nand2Tetris Software Suite](https://www.nand2tetris.org/software) (Hardware Simulator, CPU Emulator, Jack Compiler, VM Emulator)
- Python 3
- Coq

## Kako pokrenuti

- **HDL:** otvoriti `.hdl` datoteku u Hardware Simulatoru.
- **Asembler:** učitati `.asm` datoteku u CPU Emulator (datoteke s makro naredbama prvo treba prevesti asemblerom iz `zadaca_3/`).
- **Jack:** prevesti mapu pomoću `JackCompiler`, zatim je učitati u VM Emulator.
- **VM:** `.vm` datoteke iz `zadaca_4/` prevode se pomoću `VMparser.py`.
- **Coq:** otvoriti `.v` datoteku u CoqIDE-u.
