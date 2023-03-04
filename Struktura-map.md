Mapa `content` z vsebino spletne strani ima sledečo strukturo:
```
.
└── content/                                       (1)
    ├── gradiva_za_pouk/                           (2)
    │   ├── index.md                               (3)
    │   └── gradiva/                               (4)
    │       ├── Delo in energija.docx
    │       ├── Elektricna vezja.docx
    │       └── ...
    ├── dogodki/                                   (5)
    │   ├── 06_07/
    │   ├── ...
    │   └── 22_23/                                 (6)
    │       ├── _index.md                          (7)
    │       ├── gradiva/                           (8)
    │       │   ├── _index.md                      (9)
    │       │   ├── Prvo gradivo.docx
    │       │   └── ...
    │       ├── prva delavnica/                    (10)
    │       │   ├── index.md                       (11)
    │       │   ├── gradiva/                       (12)
    │       │   │   └── gradivo za delavnico.pdf
    │       │   └── slike/                         (13)
    │       │       └── slika o delavnici.jpg
    │       ├── druga delavnica/
    │       └── ...
    └── ...
```

1. **content** - Vsa vsebina spletne strani se nahaja v tej mapi.
2. **gradiva_za_pouk** - Mapa s podatki za podstran z učnimi gradivi, _Gradiva za pouk_.
3. **index.md** - Vsebuje podatke o podstrani, ki jih potrebuje program _Hugo_.
4. **gradiva** - V to mapo naložimo vsa gradiva za pouk. Vse datoteke v tej mapi se avtomatsko prikažejo na spletni strani v zavihku _Gradiva za pouk_.
5. **dogodki** - Mapa s podatki o dogodkih (delavnicah in predavanjih) in pripadajočimi gradivi.
6. **22_23** - Mapa za posamezno šolsko leto. Dogodki so na spletni strani organizirani po šolskih letih, zato je pomembno, da je vsak dogodek v pravilni mapi.
7. **_index.md** - Vsako šolsko leto mora vsebovati prazno `_index.md` datoteko.
8. **gradiva** - Mapa s splošnimi gradivi, vezanimi na šolsko leto. Niso del konkretnega dogodka. Prikažejo se v arhivu v razdelku za posamezno šolsko leto.
9. **_index.md** - Mapa z gradivi mora poleg datotek z gradivi vsebovati prazno `_index.md` datoteko.
10. **prva delavnica** - Mapa s podatki in gradivi za neko delavnico.
11. **index.md** - Datoteka s podatki o dogodku. Glej odsek dodajanje dogodkov.
12. **gradiva** - Mapa z gradivi za posamezen dogodek.
13. **slike** - Slike k dogodku. Prva izmed slik se prikaže na strani domov, ostale pa na strani dogodka.

> **Opomba**. Nekatere datoteke se imenujejo `_index.md`, druge le `index.md`.
> Bodite pozorni na razliko, sicer stran ne bo delovala pravilno.
