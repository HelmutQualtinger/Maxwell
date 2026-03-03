# Maxwell's Equations — Handout

## James Clerk Maxwell (1831–1879)

Scottish physicist who unified electricity, magnetism, and optics into a single coherent theory.

- **1855** — *On Faraday's Lines of Force*
- **1861** — Introduces the displacement current
- **1865** — Predicts EM waves travel at the speed of light
- **1873** — *A Treatise on Electricity and Magnetism*

> *"The most significant event of the 19th century will be judged as Maxwell's discovery of the laws of electrodynamics."* — Richard Feynman

## The Four Maxwell Equations

### I. Gauss's Law (Electricity)

$$\nabla \cdot \mathbf{E} = \frac{\rho}{\varepsilon_0} \qquad \oint_S \mathbf{E} \cdot d\mathbf{A} = \frac{Q_{\text{enc}}}{\varepsilon_0}$$

- Electric charges are sources of the E field
- Field lines originate on positive charges and terminate on negative charges
- Coulomb's law follows for a point charge: $E = \frac{q}{4\pi\varepsilon_0 r^2}$

### II. Gauss's Law (Magnetism)

$$\nabla \cdot \mathbf{B} = 0 \qquad \oint_S \mathbf{B} \cdot d\mathbf{A} = 0$$

- **No magnetic monopoles** — no isolated north or south poles
- Magnetic field lines always form **closed loops**
- Cut a magnet in half — two smaller magnets, not isolated poles

### III. Faraday's Law of Induction

$$\nabla \times \mathbf{E} = -\frac{\partial \mathbf{B}}{\partial t} \qquad \oint_C \mathbf{E} \cdot d\mathbf{l} = -\frac{d\Phi_B}{dt}$$

- A **time-varying B field** induces a circulating E field
- The minus sign is **Lenz's law**: the induced E opposes the change
- Foundation of generators, transformers, induction cooktops

### IV. Ampere–Maxwell Law

$$\nabla \times \mathbf{B} = \mu_0 \mathbf{J} + \mu_0 \varepsilon_0 \frac{\partial \mathbf{E}}{\partial t} \qquad \oint_C \mathbf{B} \cdot d\mathbf{l} = \mu_0 I_{\text{enc}} + \mu_0 \varepsilon_0 \frac{d\Phi_E}{dt}$$

- **$\mu_0 \mathbf{J}$** — Currents produce magnetic fields (original Ampere's law)
- **$\mu_0 \varepsilon_0 \frac{\partial \mathbf{E}}{\partial t}$** — Maxwell's addition: changing E fields also produce B fields

## Mathematical Foundations

**Divergence** $\nabla \cdot \mathbf{F}$: Measures how much a field **spreads out** from a point (source/sink).

**Curl** $\nabla \times \mathbf{F}$: Measures how much a field **circulates** around a point (vortex).

## Displacement Current — Maxwell's Key Insight

When charging a capacitor, current flows in the wire but stops at the plates. Without Maxwell's correction, Ampere's law gives contradictory results:

$$J_d = \varepsilon_0 \frac{\partial \mathbf{E}}{\partial t}$$

This "virtual current" between the plates produces the same B field as a real current — continuity is restored.

## Electromagnetic Waves

In free space ($\rho = 0$, $\mathbf{J} = 0$), combining the equations yields the **wave equation**:

$$\nabla^2 \mathbf{E} = \mu_0 \varepsilon_0 \frac{\partial^2 \mathbf{E}}{\partial t^2}$$

With propagation speed:

$$\boxed{c = \frac{1}{\sqrt{\mu_0 \varepsilon_0}} \approx 3 \times 10^8 \; \text{m/s}}$$

E and B oscillate perpendicular to each other and to the direction of propagation: $\mathbf{E} = E_0 \sin(kz - \omega t)\,\hat{x}$, $\mathbf{B} = B_0 \sin(kz - \omega t)\,\hat{y}$, with $E_0 / B_0 = c$.

## The Electromagnetic Spectrum

All EM waves obey Maxwell's equations — they differ only in wavelength and frequency: $c = \lambda f$

- **Radio waves** (> 1 m) — Communication, broadcasting
- **Microwaves** (1 mm – 1 m) — Cooking, radar, WiFi
- **Infrared** (700 nm – 1 mm) — Thermal imaging
- **Visible light** (400 – 700 nm) — Human vision
- **Ultraviolet** (10 – 400 nm) — Sterilization
- **X-rays** (0.01 – 10 nm) — Medical imaging
- **Gamma rays** (< 0.01 nm) — Nuclear processes

## Constants

- $\mu_0 = 4\pi \times 10^{-7}$ T m/A — Force between wires
- $\varepsilon_0 = 8.854 \times 10^{-12}$ F/m — Capacitor experiments
- $c = 299{,}792{,}458$ m/s — Computed from $\mu_0 \varepsilon_0$

## Applications

- **Telecommunications** — Radio, cell phones, satellite
- **Power generation** — Generators, transformers, the electric grid
- **Computing** — Signal propagation, chip design
- **Medicine** — MRI, X-ray, CT scans
- **Photonics** — Lasers, fiber optics, microscopy
- **Space & GPS** — EM wave timing, antenna design

---

*Four equations. Two fields. One unified theory of electromagnetism.*
**Light is an electromagnetic wave.**
