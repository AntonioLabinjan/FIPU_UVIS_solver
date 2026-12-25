UVIS FIPU — Interactive Solver

<p align="center">
  <a href="https://antoniolabinjan.github.io/FIPU_UVIS_solver/">
    <img src="https://img.shields.io/badge/OPEN%20SOLVER-4361EE?style=for-the-badge&logo=githubpages&logoColor=white" alt="Open Solver">
  </a>
</p><p align="center">
  <img src="https://img.shields.io/badge/JavaScript-Vanilla-F7DF1E?style=flat-square&logo=javascript&logoColor=black" alt="JavaScript">
  <img src="https://img.shields.io/badge/MathJax-3-1F425F?style=flat-square" alt="MathJax">
  <img src="https://img.shields.io/badge/PDF.js-Viewer-FF0000?style=flat-square" alt="PDF.js">
  <img src="https://img.shields.io/badge/Architecture-Client--Side-2EA44F?style=flat-square" alt="Client-side">
  <img src="https://img.shields.io/badge/Hosting-GitHub%20Pages-222222?style=flat-square&logo=github" alt="GitHub Pages">
</p>Interaktivni alat za učenje, provjeru i korak-po-korak rješavanje zadataka iz kolegija Uvod u vjerojatnost i statistiku na Fakultetu informatike u Puli.

---

Informacije o projektu

| 
Nositelj kolegija| doc. mr. sc. Darko Brborović
Demonstrator| Antonio Labinjan, univ. bacc. inf.
Ustanova| Fakultet informatike u Puli
Kolegij| Uvod u vjerojatnost i statistiku
Akademska godina| 2026./27.
Aplikacija| "antoniolabinjan.github.io/FIPU_UVIS_solver" (https://antoniolabinjan.github.io/FIPU_UVIS_solver/)

O aplikaciji

UVIS FIPU Solver je interaktivna web aplikacija razvijena kao pomoćni edukacijski alat za studente kolegija Uvod u vjerojatnost i statistiku.

Aplikacija omogućuje detaljno rješavanje matematičkih i statističkih zadataka, uz prikaz korištenih formula, međurezultata i postupaka. Cilj je olakšati razumijevanje gradiva, samostalno vježbanje i pripremu za kolokvije.

Aplikacija radi 100 % client-side, bez backenda i potrebe za bazom podataka. Optimizirana je za desktop i mobilne uređaje te se može hostati putem GitHub Pages servisa.

---

Ključne funkcionalnosti

1. Korak-po-korak rješavanje

- Detaljan prikaz postupka rješavanja u Photomath stilu.
- Prikaz korištenih formula i međurezultata.
- Matematički izrazi renderirani pomoću MathJaxa (LaTeX).
- Jasno istaknuti konačni rezultati.

2. Dvojna objašnjenja

Svaka sekcija sadrži gumb "? Kako radi i kad se koristi" koji pruža:

- Stručno objašnjenje — matematička pozadina, svrha i način primjene metode.
- Po domaći (zdravoseljački) — jednostavnije objašnjenje koncepta.
- Prepoznavanje zadatka — kako prepoznati odgovarajući tip zadatka na kolokviju.

3. Ugrađeni PDF.js preglednik

Integrirani preglednik službene kolegijske skripte ("skripta_UVIS_2025.pdf").

- Responzivni prikaz putem HTML Canvas elementa.
- Navigacija po stranicama i kontrole zumiranja.
- Pretraživanje teksta kroz cijeli PDF dokument.
- Vizualno označavanje pronađenih pojmova (highlight).
- Mogućnost otvaranja PDF-a u novoj kartici.
- Gumb Vidi u skripti unutar alata za izravnu navigaciju do relevantnog pojma.

4. Interaktivne vizualizacije

SVG grafovi za lakše razumijevanje statističkih i probabilističkih koncepata:

- Vizualizacije razdioba.
- Stupčasti dijagrami.
- Regresijski pravci.
- Grafički prikaz površina.
- Dinamički tooltipovi na hover.

5. Mod Vježbaj sam

- Zamućivanje konačnih rezultata.
- Samostalno rješavanje prije otkrivanja odgovora.
- Otkrivanje rješenja jednim klikom.

6. R kod za provjeru

- Svaki zadatak uključuje odgovarajući R kod.
- Sklopivi blokovi izvornog koda.
- Kopiranje koda jednim klikom.
- Neovisna provjera dobivenih rezultata.

7. Pretraga i Wizard

- Globalna tražilica za brzo pronalaženje alata.
- Interaktivni Wizard koji na temelju opisa zadatka predlaže odgovarajuću metodu i alat.

8. Kolokviji Hub

Centralizirano mjesto za ponavljanje kroz stvarne tipove zadataka s prethodnih kolokvija:

- Kolokvij 1a (2024./25.)
- Kolokvij 1b (2024./25.)
- Kolokvij 2a (2024./25.)
- Kolokvij 2b (2024./25.)

---

Dostupni alati

Aplikacija obuhvaća šest glavnih tematskih cjelina.

1. Opisna statistika

Kvantitativni podaci

- Aritmetička sredina, medijan i mod.
- Kvantili i percentili.
- Varijanca i standardna devijacija.
- IQR, ukošenost i rastegnutost.

Kvalitativni podaci

- Tablice frekvencija i relativnih frekvencija.
- Stupčasti dijagrami.

Transformacije

- Linearna transformacija podataka (y = ax + b).

2. Kombinatorika i osnove vjerojatnosti

- Pravilo umnoška.
- Permutacije, varijacije i kombinacije (s ponavljanjem i bez ponavljanja).
- Događaji i operacije nad događajima:
  - Unija.
  - Presjek.
  - Razlika.
  - Komplement.
- Provjera nezavisnosti događaja.
- Potpuna vjerojatnost.
- Bayesov teorem.

3. Diskretne slučajne varijable

- Opća diskretna slučajna varijabla:
  - E(X), E(X²), Var(X).
  - P(X ≤ k).
- Binomna razdioba.
- Poissonova razdioba.
- Geometrijska razdioba.
- Hipergeometrijska razdioba.
- Dvije diskretne slučajne varijable:
  - E(X + Y).
  - Var(aX + bY).
- Dvije kockice:
  - Razdioba minimuma.
  - Razdioba maksimuma.

4. Neprekidne slučajne varijable

- Opća neprekidna slučajna varijabla:
  - Normiranje konstante C.
  - Izračun vjerojatnosti.
  - Očekivanje.
- Po dijelovima definirana funkcija gustoće.
- Normalna razdioba i standardizacija (Z, Φ(z)).
- Eksponencijalna razdioba.
- Uniformna razdioba.
- Hi-kvadrat razdioba (χ²).
- Studentova t-razdioba.

5. Inferencijalna statistika i regresija

- Centralni granični teorem (CLT).
- Intervali pouzdanosti:
  - Za sredinu populacije (μ).
  - Za proporciju populacije (p).
- Testiranje hipoteza:
  - Za sredinu (H₀: μ = μ₀).
  - Za proporciju (H₀: p = p₀).
- Jednostavna linearna regresija:
  - Izračun regresijskog pravca.
  - Predviđanje vrijednosti.

6. Literatura i vježba

- Interaktivni Wizard za odabir alata.
- Kolokviji Hub (1a, 1b, 2a i 2b).
- Ugrađeni PDF preglednik službene skripte.

---

Tehnologije

Tehnologija| Namjena
HTML5| Struktura aplikacije
CSS3| Dizajn i responzivni prikaz
Vanilla JavaScript| Logika i interaktivnost
MathJax 3| Renderiranje matematičkih izraza
PDF.js| Prikaz i pretraživanje PDF dokumenta
SVG| Interaktivne grafičke vizualizacije
Inter| Primarna tipografija
JetBrains Mono| Monospace tipografija

Aplikacija ne koristi frontend framework niti zahtijeva build proces.

---

Pokretanje aplikacije

Lokalno pokretanje

1. Kloniraj repozitorij:
   
   git clone https://github.com/antoniolabinjan/FIPU_UVIS_solver.git

2. Uđi u direktorij projekta:
   
   cd FIPU_UVIS_solver

3. Provjeri nalazi li se PDF skripta u istoj mapi kao i "index.html".
   
   Zadani naziv datoteke:
   
   skripta_UVIS_2025.pdf
   
   Naziv mora odgovarati konstanti "SKRIPTA_FILE" u kodu.

4. Pokreni aplikaciju putem lokalnog HTTP servera, primjerice koristeći Live Server ekstenziju u VS Codeu.

Hosting

Aplikacija je dostupna putem GitHub Pages servisa:

"Pokreni UVIS FIPU Solver" (https://antoniolabinjan.github.io/FIPU_UVIS_solver/)

Nije potrebna konfiguracija backenda, baze podataka ni dodatne serverske infrastrukture.

---

Arhitektura

Aplikacija koristi potpuno client-side arhitekturu:

- Bez backenda.
- Bez baze podataka.
- Bez serverskog izračunavanja.
- Svi izračuni i interakcije izvršavaju se u pregledniku korisnika.
- Statično hostanje putem GitHub Pages servisa.

Ovakav pristup omogućuje jednostavno postavljanje, održavanje i korištenje aplikacije na desktop i mobilnim uređajima.

---

<p align="center">
  <strong>UVIS FIPU Solver</strong><br>
  Fakultet informatike u Puli · Akademska godina 2026./27.
</p>
