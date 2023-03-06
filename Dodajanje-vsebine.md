# Nalaganje gradiv za pouk
Gradiva enostavno naložimo v mapo `content/gradiva_za_pouk/gradiva`. Če želimo določiti poglavje ali spremeniti ime za prikaz na spletni strani, v datoteki `content/gradiva_za_pouk/index.md` dodamo ustrezne parametre v polju _resources_.

Zgled:
```yaml
...
resources:
    - title: Prvi zakon termodinamike
      src: gradiva/1ZTd.docx
      params:
        poglavje: Termodinamika
    - src: "gradiva/Delo in energija.docx"
      params:
        poglavje: Termodinamika
    - src: "gradiva/Elektricna vezja 1.docx"
      params:
        poglavje: Elektrika in magnetizem
...
```
**Po spremembah ne pozabimo zgraditi strani!**

# Dodajanje novega šolskega leta
Znotraj mape `content/dogodki` ustvarimo novo mapo s pravilnim imenom, za šolsko leto 2022 / 2023 naj se mapa imenuje `22_23`. Znotraj ustvarjene mape `22_23` naredimo prazno `_index.md` datoteko. Če želimo naložiti spremljevalno gradivo, ki ni del posamezne delavnice, naredimo znotraj
mape `22_23` mapo `gradiva`, ki naj prav tako vsebuje prazno `_index.md` datoteko, in vanjo naložimo gradiva. **Po spremembah ne pozabimo zgraditi strani!**

Struktura map za neko šolsko leto je torej sledeča:
```
22_23/
├── _index.md
├── gradiva/
│   ├── _index.md
│   ├── Prvo gradivo.docx
│   └── ...
├── prva delavnica/
├── druga delavnica/
├── aktivni pouk elektrostatika/
└── ...
```

# Dodajanje novega dogodka
Najprej znotraj ustreznega šolskega leta naredimo mapo za dogodek. Za dogodek z imenom _Aktivni pouk: Teme iz elektrostatike_ bi npr. naredili mapo
`content/dogodki/22_23/aktivni pouk elektrostatika`. Znotraj te mape naredimo datoteko z imenom `index.md`, ki bo vsebovala podatke o dogodku.

V datoteki `index.md` na vrhu navedemo spremenljivke oziroma polja v [YAML](https://yaml.org/) formatu, ki jih obdamo z začetnimi in končnimi `---`. Pod tem imamo prostor za besedilo, kamor lahko vnesem opis delavnice. Besedilo naj bo oblikovano v [Markdown](https://www.markdownguide.org/) formatu.

Primer datoteke `index.md`:
```yaml
---
title: "Aktivni pouk: Teme iz elektrostatike"
nosilec: Andreja Šarlah
vrsta: delavnica
kraj: FMF UL
datum: 2023-03-01
neznan_tocni_dan: true
kratek_opis: Presunljivi utrinki iz elektrostatike, atraktivno za male in velike!
---
Na delavnici _Aktivni pouk - Teme iz elektrostatike_ se bomo ukvarjali z vključevanjem visokonapetostnih virov v aktivni pouk,
da dijakom nazorno prikažemo učinke električnega polja.
```

Obvezni polji sta
* `title` - Naslov dogodka, kot se prikaže na spletni strani.
* `datum` - Datum dogodka, obvezno v formatu `LETO-MESEC-DAN` z vodilnimi ničlami. Če točnega datuma ne poznamo, si ga izmislimo in dodamo polje `neznan_tocni_dan` z vrednostjo `true` (potem bo na strani prikazan le mesec dogodka). Ko je datum starejši od današnjega, se dogodek
prikaže tudi na strani _Arhiv_ (stran se seveda posodobi šele ko jo zgradimo).

Poleg tega so na voljo še polja `nosilec`, `vrsta` (delavnica ali predavanje), `kraj` in `kratek_opis` (se prikaže na strani domov).

**Spremljevalno gradivo** naložimo v mapo `gradiva` znotraj mape dogodka, **spremljevalne slike** pa v mapo `slike`. Prva izmed slik se prikaže na strani domov, ostale pa le na strani dogodka.

Celotna mapa za dogodek izgleda tako:
```
aktivni pouk elektrostatika/
├── index.md
├── gradiva/
│   ├── gradivo za delavnico 1.pdf
│   ├── drugo gradivo za delavnico.docx
│   └── ...
└── slike/
    ├── slika o delavnici.jpg
    └── ...
```
**Po spremembah ne pozabimo zgraditi strani!**
