# 🌡️ Thermal Properties of Sand — Conductivity & Diffusivity  
*Heat Transfer Lab – ENSEEIHT (2nd Year)*

This project focuses on experimentally determining the **thermal conductivity** and **thermal diffusivity** of a granular medium (sand), through two complementary heating methods:

- A **line-source heating experiment** (embedded resistor)  
- A **periodic surface heating experiment** (radiative flux & Fourier analysis)

The aim is to compare measurements at various radii and depths, identify asymptotic regimes, and validate analytical models of heat transfer in semi-infinite media.

---

# I — 🎯 Objectives & Experimental Setup

This lab aims to illustrate the course *Heat Transfer* through two distinct experiments:

1. **Thermal conductivity**  
   → Heating via a linear resistor embedded in sand  
   → Measuring temperature rise over time at various radii  

2. **Thermal diffusivity**  
   → Applying a **periodic radiative flux** on the surface  
   → Measuring amplitude/phase attenuation with depth  
   → Using Fourier decomposition of the thermal wave

The experiments were carried out at the ENSEEIHT laboratory across two sessions.

---

# II — 🧵 Part 1: Measuring Thermal Conductivity

## II-A — Experimental Setup

The setup consists of a cylindrical container filled with sand, with a **vertical heating resistor** embedded along its axis.

Seven thermocouples (C0–C6) measure temperature at different radii:

| Thermocouple | z (mm) | r (mm) |
|--------------|--------|--------|
| C0 | 0 | 0 |
| C1 | 0 | 5 |
| C2 | 0 | 9.5 |
| C3 | 0 | 25 |
| C4 | 0 | 49.5 |
| C5 | 0 | R |
| C6 | +50 | 0 |
| C7 | −50 | 0 |

Thermocouples C6 and C7 were not used due to sensor malfunction.

A constant power is delivered to the resistor, and the temperature evolution \(T(t)\) is recorded for each radius.

![Experimental Setup](https://github.com/user-attachments/assets/cd1b91de-2c93-459f-892a-bd450992ee4f)

---

## II-B — Theoretical Background

Assumptions:

- Cylindrical symmetry  
- Infinite medium approximation  
- Line-source heat injection  
- Negligible contact resistance  

Heat equation:

$$
D\,\frac{\partial T}{\partial t} =
\frac{1}{r} \frac{\partial}{\partial r} \left( r\,\frac{\partial T}{\partial r} \right) + \frac{p_v}{\rho\,c_v}
$$

Asymptotic solution for a line-source of power \(P_0'\):

$$
T(r,t) = T_0 - \frac{P_0'}{4\pi k} \left[ \gamma + \ln\!\left( \frac{r^2}{4\alpha t} \right) \right] + \mathcal{O}\!\left(\frac{1}{t}\right)
$$

Near the resistor surface (\(\eta \ll 1\)):

$$
T(t) \sim A + B \ln t
$$

Thus:

$$
B = \frac{P_0'}{4\pi k}
$$

---

## II-C — Data Processing & Results

Each thermocouple signal was fitted in the form:

$$
T(t) = \alpha \ln t + C
$$

with:

$$
\alpha = \frac{P_0'}{4\pi k}
$$

| Radius r (mm) | Slope α (mK) | Conductivity k (W·m⁻¹·K⁻¹) |
|---------------|--------------|------------------------------|
| 5  | 4.00  | 0.109 |
| 9.5 | 3.33 | 0.131 |
| 25  | 2.01 | 0.220 |

![T vs ln(t) at different positions](https://github.com/user-attachments/assets/69d36d2b-37fa-4890-989d-42e3ad427879)

### 🔎 Interpretation

- Results are consistent with expected values for **granular silica**, typically well below pure glass (1–1.4 W·m⁻¹·K⁻¹).  
- Conductivity remains much higher than **air** (0.026 W·m⁻¹·K⁻¹).  
- Moisture generally decreases \(k\), as water (0.6 W·m⁻¹·K⁻¹) forms insulating pockets in the pores.

---

# III — 🔁 Part 2: Measuring Thermal Diffusivity

## III-A — Experimental Setup

A high-intensity lamp imposes a **square-wave radiative flux**.

Period:

$$
T \approx 10\ \text{min}
$$

Surface flux:

$$
\Psi(t) =
\begin{cases}
\Psi_0, & 0 < t < T/2 \\
0, & T/2 < t < T
\end{cases}
$$

14 thermocouples measure the temperature at depths spaced by **3 mm**.

Sampling frequency: **1 Hz** (averaged from 100 Hz raw data).

![Thermal Diffusion Setup](https://github.com/user-attachments/assets/0f5cd67e-55b2-4677-8b37-ae0fbee93203)

---

## III-B — Fourier Analysis of the Thermal Wave

Square-wave decomposition:

$$
\Psi(t) = \Phi_0 + \sum_{p=1}^{\infty} \Phi_p
$$

By linearity:

$$
T(z,t) = \sum_{p=0}^{\infty} T_p(z,t)
$$

Each harmonic:

$$
T_p(z,t) = A_p(z) \cos\!\left( \omega_p t + \varphi_p(z) \right)
$$

Amplitude decay:

$$
A_p(z) \propto \exp\!\left(-\frac{z}{e_p}\right)
$$

with characteristic depth:

$$
e_p = \sqrt{\frac{2\alpha}{\omega_p}}
$$

Phase shift:

$$
\varphi_p(z) = -\frac{z}{e_p} - \frac{3\pi}{4}
$$

Thus, from amplitude attenuation:

$$
\ln A_p(z) = -\frac{z}{e_p} + C
$$

Fitting \(\ln A_p\) vs \(z\) gives \(e_p\), then:

$$
\alpha = \frac{\omega_p e_p^2}{2}
$$

---

# IV — 🧩 Conclusion

- The **thermal conductivity** was determined through logarithmic fitting of a line-source heating model.  
- The **thermal diffusivity** was extracted from amplitude and phase attenuation of a thermal wave using Fourier decomposition.  
- The experimental values match known properties of **granular silica**.  
- This lab illustrates the complementarity between **steady logarithmic heating** and **periodic harmonic heating** for characterizing thermal properties.

---

# 📚 References

1. F. Moisy — *Techniques Expérimentales en Mécanique des Fluides*, Université Paris-Saclay, 2020.
