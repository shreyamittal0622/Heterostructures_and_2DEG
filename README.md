# GaAs/AlGaAs Heterostructure: Equations, Results and Plots

Everything here comes from my notebooks as they were run. Each plot has a short explanation of why it looks that way.

> **Read this first:** the self-consistent solver in notebooks 05, 06 and 07 did not converge, and notebook 04 has two variable mix-ups. Plots marked ⚠ show those problems and are not physical results.

## Constants and structure

| Symbol | Value |
|---|---|
| ħ | 1.0546×10⁻³⁴ J·s |
| e | 1.602×10⁻¹⁹ C |
| m₀ | 9.109×10⁻³¹ kg |
| k_B | 8.617×10⁻⁵ eV/K |
| m* (GaAs, AlGaAs) | 0.067 m₀, 0.092 m₀ |
| ε_r | 12.9 |
| ΔE_c | 0.22 eV |
| T | 4 K (k_BT = 0.345 meV) |

| Region | z (nm) |
|---|---|
| GaAs buffer | −280 to 0 |
| AlGaAs spacer | 0 to 40 |
| AlGaAs doped (10¹⁸ cm⁻³) | 40 to 80 |
| AlGaAs barrier | 80 to 110 |
| GaAs cap | 110 to 120 |

---

## 01. Fundamentals

$$E_{c0}(z)=\begin{cases}0.22\ \text{eV} & \text{AlGaAs}\\0 & \text{GaAs}\end{cases}\qquad N_{2D}=\sum_i N_D(z_i)\,\Delta z=4\times10^{12}\ \text{cm}^{-2}$$

![Bare band](plots/nb01_1.png)

**Why:** the offset is entered as an abrupt step, with no charge to bend it.

![Donors](plots/nb01_2.png)

**Why:** donors are set to 10¹⁸ cm⁻³ only between 40 and 80 nm, so the profile is a rectangle.

![Structure](plots/nb01_3.png)

**Why:** overlaying both shows the donors inside the barrier, 40 nm from the interface.

## 02. Poisson electrostatics

$$\rho=eN_D,\qquad\frac{d^2\phi}{dz^2}=-\frac{\rho}{\varepsilon_r\varepsilon_0}$$

$$-\phi_{i-1}+2\phi_i-\phi_{i+1}=\frac{\rho_i\Delta z^2}{\varepsilon},\qquad\phi(-280)=\phi(120)=0$$

$$F=\frac{d\phi}{dz}\ \text{(as coded)},\qquad E_c=E_{c0}-\phi$$

**Results:** peak charge density 1.6×10⁵ C/m³, peak potential 2.728 V.

![Charge density](plots/nb02_1.png)

**Why:** it is the donor profile multiplied by e.

![Potential](plots/nb02_2.png)

**Why:** straight where there is no charge, curved downward in the positively charged doped layer, and zero at both ends by the boundary condition.

![Field](plots/nb02_3.png)

**Why:** constant without charge and linear across uniform charge. The physical field is −dφ/dz, so its sign is opposite to this plot.

![Band bending](plots/nb02_4.png)

**Why:** E_c subtracts φ, so the potential peak appears as a deep dip. It is so deep because no electrons cancel the donor charge.

## 03. Quantum confinement

$$V(z)=\begin{cases}-Fz & z<0\\0.22\ \text{eV} & z\ge0\end{cases},\qquad F=10^6\ \text{V/m}$$

$$-\frac{\hbar^2}{2}\frac{d}{dz}\left(\frac{1}{m^*(z)}\frac{d\psi}{dz}\right)+V\psi=E\psi$$

$$H_{ii}=t(a_L+a_R)+V_i,\quad H_{i,i+1}=-ta_R,\quad t=\frac{\hbar^2}{2m_0\Delta z^2},\quad \sum|\psi|^2\Delta z=1$$

Here a_L and a_R are the averages of 1/m between neighbouring grid points.

| Level | 1 | 2 | 3 | 4 | 5 |
|---|---|---|---|---|---|
| Energy (meV) | 17.61 | 32.09 | 43.95 | 54.44 | 64.02 |

All five states have a normalisation of 1.000000.

![Mass](plots/nb03_1.png)

**Why:** each material has its own effective mass.

![Well](plots/nb03_2.png)

**Why:** a constant field gives a slope and the band offset gives a wall, forming a triangle.

![Wavefunctions](plots/nb03_3.png)

**Why:** level n has n peaks. Higher levels reach farther from the interface because the well is wider there.

## 04. Fermi level and density

$$f(E)=\frac{1}{1+e^{(E-E_F)/k_BT}},\qquad g_{2D}=\frac{m^*}{\pi\hbar^2}$$

$$n_i=g_{2D}k_BT\ln\left(1+e^{(E_F-E_i)/k_BT}\right),\qquad n(z)=\sum_i n_i|\psi_i|^2$$

**Results as printed:** subband densities 5.60, 5.43, 5.26, 5.09 and 4.92×10¹¹ cm⁻²; total 2.63×10¹² cm⁻².

⚠ The printed density of states (1.9×10⁶⁶ J⁻¹m⁻²) is wrong because `%run` changed `m_gaas` from kilograms to 0.067. The densities are wrong because `energy[i]` (a plotting array starting at −0.1 eV) was used instead of `energies[i]`.

![Fermi function](plots/nb04_1.png)

**Why:** a sharp step at 4 K that smooths out as thermal energy increases.

![Subbands](plots/nb04_2.png)

⚠ **Why:** the five "energies" are only 0.6 meV apart, so the bars are nearly equal.

![Temperatures](plots/nb04_3.png)

⚠ **Why:** the same mix-up gives nearly straight, evenly spaced points.

![Spatial density](plots/nb04_4.png)

⚠ **Why:** five wavefunctions with almost equal weight add up to many ripples and a long tail.

## 05. Self-consistent solver

$$V=E_{c0}-\phi,\qquad E_F=-0.05\ \text{eV},\qquad n(z)=\sum_{i=1}^{8}n_i|\psi_i|^2$$

$$A\phi_{new}=\frac{e(N_D-n)\Delta z^2}{\varepsilon},\qquad\phi\leftarrow(1-\lambda)\phi+\lambda\phi_{new}$$

The loop stops when max|Δφ| < 10⁻⁵ V or after 200 iterations.

**Results:** first levels 0.07, 0.28, 0.64, 1.13 meV and so on. No run converged for λ = 1.0, 0.5 or 0.1.

![Initial band](plots/nb05_1.png)

**Why:** the starting guess is the bare step.

![Initial potential](plots/nb05_2.png)

**Why:** the loop starts at φ = 0.

![Wavefunctions](plots/nb05_3.png)

**Why:** with φ = 0 the 280 nm buffer is a flat box, giving standing waves.

![Initial density](plots/nb05_4.png)

**Why:** all levels lie above E_F, so the density is about 10⁻⁴⁹, effectively zero.

![Convergence](plots/nb05_5.png)

⚠ **Why:** at 4 K levels are almost fully full or empty. Empty levels let donors pull the band down, too many electrons then enter and push it back up. Mixing reduces the swing but not enough.

![Before and after](plots/nb05_6.png)

⚠ **Why:** the curves overlap because `phi` was never updated outside the solver function.

![Final density](plots/nb05_7.png)

⚠ **Why:** it repeats the initial density because `n_z_cm3` was never updated.

## 06. Spacer and doping sweeps

For spacer d: AlGaAs from 0 to d + 70 nm, donors from d to d + 40 nm. Solver settings are λ = 0.1, 200 iterations.

$$n_s=\sum_i n_i$$

| Spacer (nm) | 10 | 20 | 30 | 40 | 50 | 60 | 70 | 80 |
|---|---|---|---|---|---|---|---|---|
| n_s (cm⁻²) | 2.3×10⁻⁶¹ | 1.1×10⁻¹¹⁰ | 5.5×10⁻¹²⁵ | 3.4×10¹³ | 6.2×10¹² | 5.6×10⁻⁷⁶ | 3.7×10¹² | 3.5×10¹² |

| Doping (cm⁻³) | 2×10¹⁷ | 5×10¹⁷ | 10¹⁸ | 1.5×10¹⁸ | 2×10¹⁸ |
|---|---|---|---|---|---|
| n_s (cm⁻²) | 2.4×10⁻⁴⁵ | 4.7×10¹² | 3.4×10¹³ | 2.9×10⁻¹⁰⁰ | 5.3×10¹³ |

⚠ None of these runs converged. Some exceed the number of donors available, which is impossible.

![Spacer sweep](plots/nb06_1.png)

⚠ **Why:** each point is wherever the oscillation stood at iteration 200.

![Doping sweep](plots/nb06_2.png)

⚠ **Why:** same cause. The zig-zag is not a doping effect.

![Bands](plots/nb06_3.png)

⚠ **Why:** each curve is frozen at a different stage of the swing.

![Densities](plots/nb06_4.png)

⚠ **Why:** some runs stopped with filled levels and others with empty ones, so some curves look flat.

## 07. Gate voltage

Same equations as 05 with λ = 0.1 and 300 iterations. The gate sets the right boundary:

$$\phi(120\ \text{nm})=V_g,\qquad b_{last}\rightarrow b_{last}+V_g$$

| V_g (V) | 0 | −0.05 | −0.10 | −0.20 |
|---|---|---|---|---|
| n_s (cm⁻²) | 4.8×10⁻¹²¹ | 4.5×10⁻⁷⁰ | 3.5×10⁻⁹⁴ | 9.8×10¹² |
| Converged | No | No | No | No |

![Bare structure](plots/nb07_1.png)

**Why:** the same starting step as before.

![Gate bands](plots/nb07_2.png)

⚠ **Why:** differences of about 1 eV from at most 0.2 V of gate voltage come from non-convergence.

![Gate densities](plots/nb07_3.png)

⚠ **Why:** only one run stopped with electrons present.

![Density against gate](plots/nb07_4.png)

⚠ **Why:** the trend is backwards, since a negative gate should remove electrons. It is another effect of the random stopping point.

## 08. Transport

Inputs: n_s = 10¹² cm⁻², μ = 10⁵ cm²/(V·s).

| Equation | Result |
|---|---|
| $k_F=\sqrt{2\pi n_s}$ | 2.51×10⁸ m⁻¹ |
| $E_F=\pi\hbar^2n_s/m^*$ | 35.73 meV |
| $v_F=\hbar k_F/m^*$ | 4.33×10⁵ m/s |
| $\tau=\mu m^*/e$ | 3.81 ps |
| $\ell=v_F\tau$ | 1.65 µm |

![Fermi energy](plots/nb08_1.png)

**Why:** the 2D density of states is constant, so E_F is proportional to n_s.

![Mean free path](plots/nb08_2.png)

**Why:** τ is fixed and v_F grows as √n_s, so the curve is a square root.
