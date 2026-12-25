UVIS FIPU — Interactive Solver

<p align="center">
  <strong>Interaktivni alat za učenje, provjeru i korak-po-korak rješavanje zadataka iz vjerojatnosti i statistike.</strong>
  <br />
  Fakultet informatike u Puli · Akademska godina 2026./2027.
</p><p align="center">
  <a href="https://antoniolabinjan.github.io/FIPU_UVIS_solver/">
    <img src="https://img.shields.io/badge/LAUNCH-OPEN%20SOLVER-4361ee?style=for-the-badge&logo=githubpages&logoColor=white" alt="Open Solver" />
  </a>
</p><p align="center">
  <img src="https://img.shields.io/badge/Platform-GitHub%20Pages-222222?style=flat-square&logo=github" />
  <img src="https://img.shields.io/badge/Architecture-100%25%20Client--Side-2ea44f?style=flat-square" />
  <img src="https://img.shields.io/badge/JavaScript-Vanilla-f7df1e?style=flat-square&logo=javascript&logoColor=black" />
  <img src="https://img.shields.io/badge/MathJax-3-1f425f?style=flat-square" />
  <img src="https://img.shields.io/badge/Responsive-Desktop%20%26%20Mobile-4361ee?style=flat-square" />
</p>---

About

UVIS FIPU Solver je interaktivna web aplikacija razvijena kao pomoćni edukacijski alat za studente kolegija Uvod u vjerojatnost i statistiku na Fakultetu informatike u Puli.

Cilj aplikacije nije samo dobivanje konačnog numeričkog rezultata, već razumijevanje matematičkog postupka, odabira odgovarajuće formule i interpretacije dobivenih rezultata.

Svaki alat pruža detaljan prikaz rješavanja zadatka, uz matematičke izraze, međurezultate i dodatna objašnjenja.

| 
Nositelj kolegija| doc. mr. sc. Darko Brborović
Demonstrator| Antonio Labinjan, univ. bacc. inf.
Ustanova| Fakultet informatike u Puli (FIPU)
Kolegij| Uvod u vjerojatnost i statistiku
Akademska godina| 2026./2027.
Hosting| GitHub Pages

---

Features

01 · Step-by-step solutions

Rješavanje zadataka u stilu Photomatha, s detaljnim prikazom svakog koraka:

- Razrada matematičkog postupka korak po korak.
- Prikaz korištenih formula i međurezultata.
- Matematički izrazi renderirani pomoću MathJaxa (LaTeX).
- Jasno prikazani konačni rezultati.

02 · Dual explanations

Svaka sekcija sadrži kontekstualni gumb "? Kako radi i kad se koristi" s dva načina objašnjavanja:

- Stručno objašnjenje — matematička pozadina, svrha i način primjene metode.
- Po domaći (zdravoseljački) — pojednostavljeno objašnjenje bez nepotrebnog matematičkog kompliciranja.
- Prepoznavanje zadatka — kako prepoznati odgovarajuću metodu na kolokviju.

03 · Integrated PDF viewer

Ugrađeni PDF.js preglednik službene kolegijske skripte ("skripta_UVIS_2025.pdf").

- Responzivni prikaz PDF dokumenta putem HTML "<canvas>" elementa.
- Navigacija po stranicama i kontrole zumiranja.
- Pretraživanje teksta kroz cijeli dokument.
- Vizualno označavanje pronađenih pojmova (highlight).
- Fallback opcija za otvaranje dokumenta u novoj kartici.
- Kontekstualni gumb Vidi u skripti unutar alata, koji automatski navigira do relevantnog pojma.

04 · Interactive visualizations

SVG grafovi za vizualno razumijevanje statističkih i probabilističkih koncepata:

- Vizualizacije distribucija.
- Stupčasti dijagrami.
- Regresijski pravci.
- Grafički prikaz površina.
- Dinamički tooltipovi s dodatnim informacijama na hover.

05 · Practice mode

Mod Vježbaj sam omogućuje aktivno rješavanje zadataka:

- Konačni rezultati inicijalno su zamućeni.
- Student samostalno pokušava riješiti zadatak.
- Rješenje se otkriva jednim klikom.

06 · R code verification

Svaki zadatak uključuje odgovarajući R kod za neovisnu provjeru rezultata:

- Sklopivi blokovi s izvornim kodom.
- Mogućnost kopiranja koda jednim klikom.
- Provjera matematičkih rezultata pomoću statističkog jezika R.

07 · Search & Wizard

Brza navigacija kroz velik broj dostupnih alata:

- Global search — pretraživanje svih dostupnih alata.
- Wizard — interaktivni vodič koji na temelju opisa zadatka predlaže odgovarajući alat.

08 · Kolokviji Hub

Centralizirano mjesto za ponavljanje gradiva kroz stvarne tipove zadataka s prethodnih kolokvija:

- Kolokvij 1a (2024./25.)
- Kolokvij 1b (2024./25.)
- Kolokvij 2a (2024./25.)
- Kolokvij 2b (2024./25.)

---

Available Tools

Aplikacija obuhvaća šest glavnih tematskih cjelina.

1. Descriptive Statistics

Kvantitativni podaci

- Aritmetička sredina, medijan i mod.
- Kvantili i percentili.
- Varijanca i standardna devijacija.
- IQR, ukošenost i rastegnutost.

Kvalitativni podaci

- Tablice frekvencija i relativnih frekvencija.
- Stupčasti dijagrami.

Transformacije

- Linearna transformacija podataka ((y = ax + b)).

2. Combinatorics & Probability

- Pravilo umnoška.
- Permutacije, varijacije i kombinacije (s ponavljanjem i bez ponavljanja).
- Događaji i operacije nad događajima:
  - Unija.
  - Presjek.
  - Razlika.
  - Komplement.
- Provjera nezavisnosti događaja.
- Formula potpune vjerojatnosti.
- Bayesov teorem.

3. Discrete Random Variables

- Opća diskretna slučajna varijabla:
  - (E(X)), (E(X^2)), (Var(X)).
  - (P(X \leq k)).
- Binomna razdioba.
- Poissonova razdioba.
- Geometrijska razdioba.
- Hipergeometrijska razdioba.
- Dvije diskretne slučajne varijable:
  - (E(X+Y)).
  - (Var(aX+bY)).
- Dvije kockice:
  - Razdioba minimuma.
  - Razdioba maksimuma.

4. Continuous Random Variables

- Opća neprekidna slučajna varijabla:
  - Normiranje konstante (C).
  - Izračun vjerojatnosti.
  - Očekivanje.
- Po dijelovima definirana funkcija gustoće.
- Normalna razdioba i standardizacija ((Z), (\Phi(z))).
- Eksponencijalna razdioba.
- Uniformna razdioba.
- Hi-kvadrat razdioba ((\chi^2)).
- Studentova t-razdioba.

5. Inferential Statistics & Regression

- Centralni granični teorem (CLT).
- Intervali pouzdanosti:
  - Za sredinu populacije ((\mu)).
  - Za proporciju populacije ((p)).
- Testiranje hipoteza:
  - Test za sredinu ((H_0: \mu = \mu_0)).
  - Test za proporciju ((H_0: p = p_0)).
- Jednostavna linearna regresija:
  - Izračun regresijskog pravca.
  - Predviđanje vrijednosti.

6. Learning Resources

- Interaktivni Wizard za odabir alata.
- Kolokviji Hub (1a, 1b, 2a i 2b).
- Ugrađeni PDF preglednik službene skripte.

---

Technology Stack

Aplikacija je izgrađena bez frontend frameworka i bez potrebe za procesom buildanja.

Technology| Purpose
HTML5| Struktura aplikacije
CSS3| Dizajn i responzivni layout
Vanilla JavaScript| Logika i interaktivnost
MathJax 3| Renderiranje matematičkih izraza
PDF.js| Prikaz i pretraživanje PDF dokumenta
SVG| Interaktivne grafičke vizualizacije
Inter| Primarna tipografija
JetBrains Mono| Monospace tipografija

---

Getting Started

Run locally

1. Kloniraj repozitorij:
   
   git clone https://github.com/antoniolabinjan/FIPU_UVIS_solver.git

2. Uđi u direktorij projekta:
   
   cd FIPU_UVIS_solver

3. Provjeri nalazi li se PDF skripta u istoj mapi kao i "index.html" te odgovara li naziv datoteke konstanti "SKRIPTA_FILE" u kodu.
   
   Zadani naziv:
   
   skripta_UVIS_2025.pdf

4. Pokreni aplikaciju putem lokalnog HTTP servera, primjerice koristeći Live Server ekstenziju u VS Codeu.
   
   Alternativno, aplikaciju možeš otvoriti putem GitHub Pages hostinga.

Deployment

Aplikacija je potpuno statična i može se hostati putem GitHub Pages servisa, bez konfiguracije backenda ili dodatne serverske infrastrukture.

Live application:

https://antoniolabinjan.github.io/FIPU_UVIS_solver/

---

Architecture

UVIS FIPU Solver koristi client-side arhitekturu.

- Nema backenda.
- Nema potrebe za bazom podataka.
- Nema serverskog izračunavanja.
- Matematički izračuni i interakcije izvršavaju se u pregledniku korisnika.
- Aplikacija se može posluživati kao statična web stranica.

Ovakav pristup omogućuje jednostavno postavljanje, održavanje i korištenje aplikacije na različitim uređajima.

---

<p align="center">
  <strong>UVIS FIPU Solver</strong>
  <br />
  Razvijeno za studente Fakulteta informatike u Puli.
  <br /><br />
  <a href="https://antoniolabinjan.github.io/FIPU_UVIS_solver/">Open Application</a>
  ·
  <a href="https://github.com/antoniolabinjan/FIPU_UVIS_solver">GitHub Repository</a>
</p><p align="center">
  <sub>Academic year 2026/2027 · Fakultet informatike u Puli</sub>
</p>
