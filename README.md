# 🎛️ Amplificator de Audiofrecvență cu Reglaj de Volum

![KiCad](https://img.shields.io/badge/KiCad-PCB_Design-314CB0?style=flat-square&logo=kicad&logoColor=white)
![PSpice](https://img.shields.io/badge/OrCAD_PSpice-Simulation-orange?style=flat-square)

> Proiect realizat în cadrul disciplinei **Circuite Electronice Fundamentale 2 (CEF 2)**  
> **Universitatea Națională de Știință și Tehnologie POLITEHNICA București** — Facultatea E.T.T.I. (2026–2027)

---

## 📖 Despre proiect

Acest proiect prezintă proiectarea analitică, simularea SPICE și realizarea unui modul electronic PCB în tehnologie **SMT** pentru un **amplificator de audiofrecvență discret în 3 etaje**, cu reglaj liniar al volumului prin buclă globală de reacție negativă.

### Arhitectura circuitului
| Etaj | Topologie | Componente cheie | Rol |
| :--- | :--- | :--- | :--- |
| **1. Intrare** | Amplificator diferențial | `Q1, Q2` — BC846B (NPN) | Preluare `Vin` și comparare cu reacția negativă |
| **2. Amplificare (VAS)** | Emitor comun cu degenerare | `Q3` — BC856B (PNP), `C1` (10 pF) | Câștig principal în tensiune & compensare Miller |
| **3. Ieșire** | Repetor pe emitor (Clasa A) | `Q4` — BC817-25 (NPN) | Impedanță redusă de ieșire pentru sarcina de `800 Ω` |
| **Reacție & Indicator** | Buclă negativă + LED | `RV1` (10 kΩ), `D1` (LED albastru) | Reglaj volum (`A = 1 ... ~38`) & semnalizare alimentare |

---

## ⚙️ Specificații tehnice

| Parametru | Cerință temă | Valoare realizată / simulată |
| :--- | :--- | :--- |
| **Alimentare** | Unipolară `13 V` sau Bipolară `±13 V` | Bipolară `±13 V` (stabilă în `12 V – 14 V`) |
| **Tensiune de intrare (`Vin`)** | `10 mV` sinusoidal | `10 mV` (amplitudine fixă) |
| **Tensiune de ieșire (`Vout`)** | Reglabilă `10 mV – 300 mV` | `10 mV – 323 mV` (în banda medie) |
| **Bandă de frecvență** | `30 Hz – 30 kHz` | `~27 Hz – 36 kHz` (la `-3 dB`) |
| **Câștig maxim (`Av,max`)** | `≥ 30` | `30.89 dB` (`Av ≈ 35` în banda medie) |
| **Rezistență de sarcină** | `800 Ω` | `820 Ω` (standard E24 pe PCB) |

---

## 🧪 Simulări OrCAD PSpice

Circuitul a fost validat prin următoarele analize:
- **Bias Point (PSF):** verificare curenți, tensiuni și puteri disipate sub limitele de catalog (`Vout(DC) ≈ 38.77 mV`).
- **Time Domain:** forme de undă la `30 Hz`, `15 kHz` și `30 kHz` pentru volum minim (`set = 0`) și maxim (`set = 1`).
- **Parameter Sweep:** variația liniară a amplitudinii de ieșire în funcție de poziția potențiometrului `Rpot7`.
- **AC Sweep (`1 Hz – 1 MHz`):** confirmarea benzii de trecere `27 Hz – 36 kHz`.
- **Stabilitate & Alimentare:** răspuns amortizat rapid la semnal dreptunghiular (fără oscilații) și funcționare liniară la variația alimentării în intervalul `12 V – 14 V`.

---

## 🛠️ Proiectare PCB (KiCad)

- **Dimensiuni:** `40 mm × 40 mm`, material **FR4** dublu strat (`1.5 mm`, cupru `18 μm`).
- **Plasare:** exclusiv pe fața **TOP** (`0805` pentru pasive/LED, `SOT-23` pentru tranzistoare, `3314G` pentru potențiometru), cu plan de masă pe **BOTTOM**.
- **Design for Manufacturing (DFM):**
  - Origine `(0, 0)` în colțul stânga-jos, gardare `1.2 mm` față de margini.
  - 2 markeri fiduciali globali (`Ø1 mm` în zonă liberă `Ø2 mm`).
  - 2 puncte de test pătrate SMD (`J5`, `J7`) pentru verificarea PSF și a etajului VAS.
  - Layer mecanic dedicat (`FAB`) cu cote, tabel de găurire și *layer stack-up*.
- **Output fabricație:** fișiere **Gerber (RS-274X)** și **Excellon (NC Drill)**.

---

## 👤 Autor

**Nastase Luca** — Grupa `432B`  
Coordonatori științifici: *Prof. dr. ing. Dragoș Dobrescu*, *Ș.l. dr. ing. Mădălin Moise*
