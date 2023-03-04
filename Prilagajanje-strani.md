# Spreminjanje besedila podstrani _Domov_ in _O programu_
Vsebina podstrani _Domov_ je definirana v datoteki `content/_index.md`, vsebina podstrani _O programu_ je definirana v datoteki `content/o_programu.md`.

# Spreminjanje videza in logike prikaza
Način prikaza vsebine je definiran v _html_ predlogah, ki se nahajajo v mapah `layouts` in `themes/predloga/layouts`.

Glava strani in navigacijska vrstice sta definirani v datoteki `themes/predloga/layouts/partials/header.html`, noga strani pa v `themes/predloga/layouts/partials/footer.html`.

Prikaz strani _Domov_ je definiran v `layouts/shortcodes/letosnji_dogodki.html`, prikaz strani _Arhiv_
v `layouts/shortcodes/arhiv_po_solskih_letih.html` in prikaz strani _Gradiva za pouk_ v `layouts/_default/gradiva.html`.

Splošne predloge so v mapi `themes/predloga/layouts`.
