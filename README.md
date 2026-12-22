Solver za demonstrature na kolegiju "Uvod u vjerojatnost i statistiku" na Fakultetu Informatike u Puli

- Nositelj: doc. mr. sc. Darko Brborović

- Demonstrator: Antonio Labinjan, univ. bacc. inf.

- Ustanova: Fakultet Informatike u Puli

- Kolegij: Uvod u vjerojatnost i statistiku

- Ak. godina: 2026./27

- Hosted on: https://antoniolabinjan.github.io/FIPU_UVIS_solver/

# UVIS FIPU — Interaktivni solver

Web aplikacija za učenje, provjeru i korak-po-korak rješavanje zadataka iz kolegija **Uvod u vjerojatnost i statistiku (UVIS)** na Fakultetu informatike u Puli (FIPU).

Aplikacija radi **100% client-side** (bez backenda), optimizirana je za **desktop i mobitele**, a može se jednostavno hostati na **GitHub Pages** kao statična stranica.

---

## Ključne funkcionalnosti

- **Korak-po-korak rješenja (Photomath stil)** — Svaki alat detaljno ispisuje postupak, korištene formule i međurezultate pomoću **MathJax** (LaTeX/SVG) prikaza.
- **Dvojna objašnjenja (Tooltip vodič)** — Svaka sekcija uz naslov ima gumb `? Kako radi i kad se koristi` koji nudi:
  - stručno objašnjenje (zašto nam treba i kako se računa),
  - *„Po domaći (zdravoseljački)“* objašnjenje za brže razumijevanje,
  - kako prepoznati taj tip zadatka na kolokviju.
- **Ugrađeni PDF.js preglednik skripte** — Direktno učitavanje i pregled službene skripte (`skripta_UVIS_2025.pdf`) unutar aplikacije uz:
  - responzivan prikaz na `<canvas>` elementu (radi i na mobitelima),
  - navigaciju po stranicama, zoom kontrole i fallback gumb za otvaranje u novom tabu,
  - asinkronu pretragu teksta kroz cijeli PDF s vizualnim označavanjem (*highlight*) pojmova,
  - kontekstualni gumb **`Vidi u skripti`** unutar svakog alata koji automatski preskače sadržaj i skače na traženi pojam.
- **Interaktivni SVG grafovi** — Vizualizacija razdioba, stupčastih dijagrama, regresijskih pravaca i površina s dinamičkim *tooltipovima* na hover.
- **„Vježbaj sam“ mod** — Zamućuje krajnje rezultate kako bi student prvo sam pokušao riješiti zadatak, a zatim jednim klikom otkrio rješenje.
- **R kod za provjeru** — Svaki zadatak uključuje sklopivi blok s odgovarajućim **R** kodom i gumbom za kopiranje.
- **Brza pretraga i Čarobnjak (Wizard)** — Bočna tražilica po svim alatima te interaktivni vodič koji prema opisu teksta zadatka predlaže pravi alat.
- **Kolokviji Hub** — Centar za ponavljanje sa stvarnim tipovima zadataka iz kolokvija **1a, 1b, 2a i 2b (2024./25.)**.

---

## Popis uključenih alata

### 1. Opisna statistika
- Kvantitativni podaci (aritmetička sredina, medijan, mod, kvantili/percentili, varijanca, std. devijacija, IQR, ukošenost, rastegnutost)
- Kvalitativni podaci (tablica frekvencija i relativnih frekvencija, stupčasti dijagram)
- Linearna transformacija podataka ($y = ax + b$)

### 2. Kombinatorika i osnove vjerojatnosti
- Pravilo umnoška
- Permutacije, varijacije i kombinacije (s i bez ponavljanja)
- Događaji, operacije (unija, presjek, razlika, komplement) i provjera nezavisnosti
- Potpuna vjerojatnost i Bayesov teorem

### 3. Diskretne slučajne varijable
- Opća diskretna slučajna varijabla ($E(X)$, $E(X^2)$, $Var(X)$, $P(X \le k)$)
- Binomna razdioba
- Poissonova razdioba
- Geometrijska razdioba
- Hipergeometrijska razdioba
- Dvije diskretne varijable ($E(X+Y)$, $Var(aX+bY)$)
- Dvije kockice ($\min$ / $\max$ razdioba)

### 4. Neprekidne slučajne varijable
- Opća neprekidna varijabla (normiranje konstante $C$, vjerojatnosti, očekivanje)
- Po dijelovima definirana gustoća
- Normalna razdioba i standardizacija ($Z$, $\Phi(z)$)
- Eksponencijalna razdioba
- Uniformna razdioba
- Hi-kvadrat ($\chi^2$) razdioba
- Studentova $t$-razdioba

### 5. Inferencijalna statistika i regresija
- Centralni granični teorem (CLT)
- Interval pouzdanosti za sredinu ($\mu$) i proporciju ($p$)
- Testiranje hipoteza za sredinu ($H_0: \mu = \mu_0$) i proporciju ($H_0: p = p_0$)
- Jednostavna linearna regresija (regresijski pravac i predviđanje)

### 6. Literatura i vježba
- Čarobnjak za odabir alata (`wizard`)
- Kolokviji Hub (1a, 1b, 2a, 2b)
- Ugrađena PDF skripta (`skripta_pdf`)

---

## Pokretanje i hosting (GitHub Pages)

1. Kloniraj ili preuzmi repozitorij.
2. Provjeri da se PDF skripte nalazi u istoj mapi kao i HTML datoteka te da se ime podudara s konstantom `SKRIPTA_FILE` u kodu (zadano: `skripta_UVIS_2025.pdf`).
3. Otvori `index.html` (preko lokalnog servera poput **Live Server** ekstenzije u VS Codeu ili direktno putem **GitHub Pages** kako bi `PDF.js` ispravno učitavao PDF bez CORS ograničenja).

---

## Korištene tehnologije

- **HTML5 / CSS3 / Vanilla JavaScript** (bez build procesa i bez ovisnosti o frameworku)
- **[MathJax 3](https://www.mathjax.org/)** — prikaz matematičkih formula
- **[PDF.js](https://mozilla.github.io/pdf.js/)** — client-side prikaz i pretraživanje PDF skripte
- **Inter & JetBrains Mono** — tipografija
