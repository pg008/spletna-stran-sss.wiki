Spletna stran uporablja ogrodje [Hugo](https://jekyllrb.com/), ki iz _.md_ datotek, v
katerih navedemo vsebino spletne strani, in _.html_ predlog, ki nadzorujejo izgled strani,
ustvari končno spletno stran. Tako pri posodabljanju vsebine spletne strani ni treba
skrbeti za izgled in le dodamo nove podatke v _.md_ datoteke, hkrati pa lahko izgled strani
na enem mestu spremenimo s popravljanjem .html predlog.
Pri navadnem vzdrževanju spletne strani nam .html datotek ni
treba spreminjati.

Stran zgradimo s klikom na
```
zgradi.cmd
```

V mapi _public_ se bo pojavila zgrajena stran.

Datoteke z vsebino (_.md_) so razdeljene na dva dela; na vrhu je odsek s strukturiranimi
podatki (metapodatki), zapisanimi v formatu YAML in označen z začetnimi in končnimi
`---`, pod tem pa je prostor za poljubno besedilo v Markdown formatu. V _.html_ predlogi
se lahko sklicujemo na oboje, strukturirani YAML podatki služijo za semantično reprezentacijo
vsebine (delujejo kot neke vrste spremenljivke pri programskih jezikih), prosto
besedilo pa se prevede v navaden html.