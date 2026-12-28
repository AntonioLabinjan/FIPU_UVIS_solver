<div align="center">

# 📊 UVIS FIPU Solver

**Interaktivni alat za učenje, provjeru i korak-po-korak rješavanje zadataka**<br>
iz kolegija *Uvod u vjerojatnost i statistiku* na Fakultetu informatike u Puli

<a href="https://antoniolabinjan.github.io/FIPU_UVIS_solver/">
  <img src="https://img.shields.io/badge/🚀_OTVORI_SOLVER-4361EE?style=for-the-badge&logo=githubpages&logoColor=white" alt="Otvori solver">
</a>

<br><br>

<img src="https://img.shields.io/badge/JavaScript-Vanilla-F7DF1E?style=flat-square&logo=javascript&logoColor=black" alt="JavaScript">
<img src="https://img.shields.io/badge/MathJax-3-1F425F?style=flat-square" alt="MathJax">
<img src="https://img.shields.io/badge/PDF.js-Viewer-FF0000?style=flat-square" alt="PDF.js">
<img src="https://img.shields.io/badge/Arhitektura-Client--Side-2EA44F?style=flat-square" alt="Client-side">
<img src="https://img.shields.io/badge/Hosting-GitHub%20Pages-222222?style=flat-square&logo=github" alt="GitHub Pages">

</div>

---

## 📑 Sadržaj

- [O aplikaciji](#-o-aplikaciji)
- [Ključne funkcionalnosti](#-ključne-funkcionalnosti)
- [Dostupni alati](#-dostupni-alati)
- [Pokretanje](#-pokretanje)
- [Tehnologije i arhitektura](#-tehnologije-i-arhitektura)
- [O projektu](#-o-projektu)

---

## 🎯 O aplikaciji

UVIS FIPU Solver pomoćni je edukacijski alat za studente. Rješava matematičke i statističke zadatke uz prikaz **formula, međurezultata i postupaka**, kako bi olakšao razumijevanje gradiva, samostalno vježbanje i pripremu za kolokvije.

> Radi potpuno u pregledniku, bez backenda i baze podataka, na računalu i mobitelu.

---

## ✨ Ključne funkcionalnosti

| | Funkcionalnost | Što dobivate |
|:-:|---|---|
| 🪜 | **Korak-po-korak rješavanje** | Postupak u Photomath stilu, formule u LaTeXu i jasno istaknuti rezultati |
| 💬 | **Dvojna objašnjenja** | Stručno i „po domaći”, uz savjet kako prepoznati tip zadatka |
| 📈 | **Interaktivne vizualizacije** | SVG grafovi razdioba, stupčasti dijagrami, regresijski pravci, površine i tooltipovi |
| 🙈 | **Vježbaj sam** | Rješenje je zamućeno dok ga ne odlučite otkriti |
| 🧪 | **R kod za provjeru** | Sklopivi blokovi koda uz zadatke, s kopiranjem jednim klikom |
| 📖 | **Ugrađena skripta** | PDF.js preglednik s pretragom, označavanjem pojmova i zumiranjem |
| 🔎 | **Pretraga i Wizard** | Brzo pronalaženje alata i prijedlog metode prema opisu zadatka |
| 📝 | **Kolokviji Hub** | Stvarni tipovi zadataka iz kolokvija 1a, 1b, 2a i 2b (2024./25.) |
| 🎤 | **Priprema za usmeni** | Teorijska pitanja po cjelinama i nasumični odabir pitanja |
| 🌗 | **Svijetli i tamni način** | Odabrana tema pamti se u pregledniku |

<details>
<summary><b>💬 Što sadrži gumb „? Kako radi i kad se koristi”?</b></summary>
<br>

- **Stručno objašnjenje:** matematička pozadina, svrha i način primjene metode.
- **Po domaći (zdravoseljački):** jednostavnije objašnjenje koncepta.
- **Prepoznavanje zadatka:** kako prepoznati odgovarajući tip zadatka na kolokviju.

</details>

<details>
<summary><b>📖 Što sve može preglednik skripte?</b></summary>
<br>

- Responzivan prikaz putem HTML Canvas elementa.
- Navigacija po stranicama i kontrole zumiranja.
- Pretraživanje cijelog PDF dokumenta s označavanjem pronađenih pojmova.
- Otvaranje PDF-a u novoj kartici.
- Gumb **Vidi u skripti** unutar alata vodi izravno do relevantnog pojma.

</details>

---

## 🧰 Dostupni alati

Kliknite cjelinu za popis alata.

<details>
<summary><b>1️⃣ Opisna statistika</b></summary>
<br>

| Područje | Alati |
|---|---|
| Kvantitativni podaci | Aritmetička sredina, medijan, mod, kvantili i percentili, varijanca, standardna devijacija, IQR, ukošenost, rastegnutost |
| Kvalitativni podaci | Tablice frekvencija i relativnih frekvencija, stupčasti dijagrami |
| Transformacije | Linearna transformacija podataka (y = ax + b) |

</details>

<details>
<summary><b>2️⃣ Kombinatorika i osnove vjerojatnosti</b></summary>
<br>

- Pravilo umnoška
- Permutacije, varijacije i kombinacije (s ponavljanjem i bez njega)
- Operacije nad događajima: unija, presjek, razlika, komplement
- Provjera nezavisnosti događaja
- Potpuna vjerojatnost i Bayesov teorem

</details>

<details>
<summary><b>3️⃣ Diskretne slučajne varijable</b></summary>
<br>

| Područje | Alati |
|---|---|
| Opća diskretna varijabla | E(X), E(X²), Var(X), P(X ≤ k) |
| Razdiobe | Binomna, Poissonova, geometrijska, hipergeometrijska |
| Dvije varijable | E(X + Y), Var(aX + bY) |
| Dvije kockice | Razdiobe minimuma i maksimuma |

</details>

<details>
<summary><b>4️⃣ Neprekidne slučajne varijable</b></summary>
<br>

- Opća neprekidna varijabla: normiranje konstante C, vjerojatnost, očekivanje
- Po dijelovima definirana funkcija gustoće
- Normalna razdioba i standardizacija (Z, Φ(z))
- Eksponencijalna i uniformna razdioba
- Hi-kvadrat (χ²) i Studentova t-razdioba

</details>

<details>
<summary><b>5️⃣ Inferencijalna statistika i regresija</b></summary>
<br>

| Područje | Alati |
|---|---|
| Granični teoremi | Centralni granični teorem (CLT) |
| Intervali pouzdanosti | Za sredinu (μ) i proporciju (p) |
| Testiranje hipoteza | Za sredinu (H₀: μ = μ₀) i proporciju (H₀: p = p₀) |
| Linearna regresija | Regresijski pravac i predviđanje vrijednosti |

</details>

<details>
<summary><b>6️⃣ Literatura i vježba</b></summary>
<br>

- Interaktivni Wizard za odabir alata
- Kolokviji Hub (1a, 1b, 2a i 2b)
- Ugrađeni preglednik službene skripte
- Priprema za usmeni ispit

</details>

---

## 🚀 Pokretanje

### Online

Bez instalacije: **[pokrenite UVIS FIPU Solver](https://antoniolabinjan.github.io/FIPU_UVIS_solver/)**.

### Lokalno

```bash
git clone https://github.com/antoniolabinjan/FIPU_UVIS_solver.git
cd FIPU_UVIS_solver
python -m http.server 8000
```

Zatim otvorite <http://localhost:8000>. Umjesto Pythona možete koristiti i ekstenziju **Live Server** u VS Codeu.

> [!IMPORTANT]
> U istoj mapi kao `index.html` moraju biti:
> - `Udzbenik.pdf`: skripta (naziv mora odgovarati konstanti `SKRIPTA_FILE`)
> - `oral_exam.json`: pitanja za usmeni (konstanta `ORAL_FILE`)
>
> Stranicu otvarajte preko HTTP poslužitelja, a ne izravno s diska (`file://`).

---

## 🛠 Tehnologije i arhitektura

| Tehnologija | Namjena |
|---|---|
| HTML5 | Struktura aplikacije |
| CSS3 | Dizajn i responzivni prikaz |
| Vanilla JavaScript | Logika i interaktivnost |
| MathJax 3 | Prikaz matematičkih izraza |
| PDF.js | Prikaz i pretraživanje PDF dokumenta |
| SVG | Interaktivne grafičke vizualizacije |
| Inter · JetBrains Mono | Tipografija |

Arhitektura je potpuno **client-side**:

- ✅ Bez backenda, baze podataka i serverskih izračuna
- ✅ Svi izračuni izvršavaju se u pregledniku korisnika
- ✅ Bez frontend frameworka i build procesa
- ✅ Statični hosting na GitHub Pagesu

---

## 🎓 O projektu

| | |
|---|---|
| **Nositelj kolegija** | doc. mr. sc. Darko Brborović |
| **Demonstrator** | Antonio Labinjan, univ. bacc. inf. |
| **Ustanova** | Fakultet informatike u Puli |
| **Kolegij** | Uvod u vjerojatnost i statistiku |
| **Akademska godina** | 2026./27. |

---

<div align="center">

**UVIS FIPU Solver**<br>
Fakultet informatike u Puli · Akademska godina 2026./27.

</div>
