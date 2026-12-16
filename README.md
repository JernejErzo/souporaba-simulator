# Simulator souporabe

Spletno orodje, ki iz 15-minutnih podatkov portala [Moj elektro](https://mojelektro.si) izračuna, kolikšen delež viškov sončne elektrarne se splača oddati v **souporabo** drugemu merilnemu mestu in koliko pri tem prihrani prejemnik.

**Uporaba:** odpri stran na GitHub Pages, naloži dva CSV izvoza (oddajnik in prejemnik) in nastavi cene.

## Kako pridobiti podatke

1. Prijavi se v mojelektro.si in odpri merilno mesto oddajnika. Pri samooskrbi izberi *obračunsko MT odjema*, ker vsebuje prevzem (A+) in oddajo (A−).
2. Zavihek **15 minutni podatki** → obdobje *To leto* ali *Prejšnje leto* (najbolje celih 12 mesecev) → **Izvozi CSV**.
3. Enako za merilno mesto prejemnika.

Datoteki se obdelata samo v brskalniku. Stran nima strežnika in podatkov nikamor ne pošilja.

## Kaj izračuna

- V vsakem 15-minutnem intervalu prejemnik dobi `delež × oddaja oddajnika`, porabi pa največ toliko, kolikor v tem intervalu prevzame iz omrežja. Ostanek pripade dobavitelju prejemnika.
- Pri letnem net meteringu se dodeljena energija odšteje od oddaje oddajnika. Dokler skupna dodeljena energija ne preseže letnega presežka, oddajnik izgubi le morebitni odkup presežka.
- Optimalni mesečni deleži (koraki po 1 %), enoten delež in sezonski urnik 70/30/10 %, z neto koristjo v evrih.
- Drsnik **rezerva**: koliko letnega presežka naj oddajniku ostane ob koncu leta (npr. zaradi večje porabe prihodnje leto). Optimalni deleži porabijo le preostanek.
- Prejemnik prihrani samo postavko za energijo. Omrežnina ostane enaka.

Izračun je informativen in ni uradni obračun. Pravila souporabe: [ELES – Souporaba energije](https://sodo.si/sl/souporaba-energije/souporaba).
