# Web programiranje - IPI Akademija Tuzla

Web projekat izrađen u sklopu predmeta **Web programiranje** na Internacionalnoj poslovno-informacionoj akademiji Tuzla.

## Korištene tehnologije
- **HTML5**, **CSS3** i **JavaScript** 
- **html2canvas** - izvoz sadržaja u PNG format i priprema za PDF
- **jsPDF** - generisanje i preuzimanje PDF dokumenata
- **Web Storage (`localStorage`)** - lokalno čuvanje stanja aplikacija u pregledniku
- **Mailto / Gmail compose** - slanje obavijesti i pregleda putem e-maila

## Struktura stranica i aplikacija
- `index.html` - početna stranica (*O Akademiji*) sa logotipom, studijskim programima i pregledom sekcije *Student Fun Zone*
- `popis.html` - pregled studijskih programa i predmeta
- `raspored.html` - akademski / nastavni raspored
- `kontakt.html` - kontakt forma i informacije o IPI Akademiji Tuzla
- `studentfunzone.html` - centralna stranica za šest interaktivnih aplikacija:
  - `bingo.html` - interaktivni Bingo sa unosom inicijala, ograničenjem na najviše dva polja po osobi i detekcijom pet spojenih polja
  - `kviz.html` - interaktivni kviz znanja
  - `kanban.html` - Kanban ploča za organizaciju zadataka uz PNG/PDF izvoz i e-mail modal
  - `visionboard.html` - vizuelna ploča za ideje i kartice uz PNG/PDF izvoz i e-mail modal
  - `whiteboard.html` - interaktivno platno sa alatima (olovka, hemijska, četka, marker, gumica), paletom boja, PNG/PDF izvozom i e-mail modalom
  - `akvarijum.html` - interaktivni akvarijum sa ribama po zonama (površina, sredina, dno), dekoracijama, drag-and-drop premještanjem, promjenom boje vode, hranjenjem, `localStorage` čuvanjem, PNG/PDF izvozom i e-mail modalom

## Resursi i izvori
- Logotip IPI Akademije Tuzla (`slike/ipi-logo.png`) - lokalni resurs preuzet za potrebe akademskog projekta
- Ikone i ilustracije riba, dekoracija i značaka - vlastiti inline SVG elementi
