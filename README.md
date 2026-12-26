# GaAs/AlGaAs Heterostructure Simulation

A set of Python notebooks studying how electrons behave at a GaAs/AlGaAs boundary. All results below are the outputs of these notebooks as run.

> **Note:** the self-consistent solver (notebooks 05 to 07) has not converged yet, and notebook 04 has two variable errors. These are explained where they appear and should not be read as physics.

**Libraries:** NumPy, SciPy, Matplotlib

## 01. Heterostructure fundamentals

**Theory:** a heterostructure joins materials with different band gaps. At a GaAs/AlGaAs boundary the conduction band jumps, creating a barrier. Placing donors away from the boundary (modulation doping) separates electrons from the ions that would scatter them.

**Method:** build a 1D grid from −280 to 120 nm and assign each point a material, band edge and donor concentration.

| Region | z (nm) |
|---|---|
| GaAs buffer | −280 to 0 |
| AlGaAs spacer | 0 to 40 |
| AlGaAs doped, 10¹⁸ cm⁻³ | 40 to 80 |
| AlGaAs barrier | 80 to 110 |
| GaAs cap | 110 to 120 |

**Result:** donor sheet density 4×10¹² cm⁻², band offset 0.22 eV.

![Structure](plots/nb01_3.png)


## 02. Poisson electrostatics

**Theory:** Gauss's law links charge to the electric field. Ionised donors are positive, so they create a potential that attracts electrons and bends the band. The bent band decides where electrons can gather.

**Method:** finite differences turn the Poisson equation into a matrix system Aφ = b, solved with φ = 0 at both ends.

$$\frac{d^2\phi}{dz^2}=-\frac{eN_D}{\varepsilon},\qquad E_c=\Delta E_c-\phi$$

**Result:** maximum potential 2.728 V from donors alone.

![Potential](plots/nb02_2.png)

![Band bending](plots/nb02_4.png)


The band dips deeply because no electrons are included to cancel the donor charge.

![nb02_3](plots/nb02_3.png)

The field is constant where there is no charge and changes linearly across the doped layer. The code plots dφ/dz, so the physical field has the opposite sign.

## 03. Quantum confinement

**Theory:** when electrons are confined to a width comparable to their wavelength, their energy across that direction is quantised into subbands. They remain free to move in the other two directions, which is why the sheet is called two-dimensional.

**Method:** finite-difference Schrödinger equation with position-dependent mass in a triangular well (field 10⁶ V/m), solved with `eigh_tridiagonal`.

$$-\frac{\hbar^2}{2}\frac{d}{dz}\left(\frac{1}{m^*(z)}\frac{d\psi}{dz}\right)+V\psi=E\psi$$

| Level | 1 | 2 | 3 | 4 | 5 |
|---|---|---|---|---|---|
| Energy (meV) | 17.61 | 32.09 | 43.95 | 54.44 | 64.02 |

![Wavefunctions](plots/nb03_3.png)


Each higher level has one more peak and extends farther from the boundary.

![nb03_2](plots/nb03_2.png)

The constant field gives the slope and the band offset gives the wall.

## 04. Fermi level and electron density

**Theory:** electrons are fermions, so each state holds at most one. They fill states from the lowest energy upward, roughly up to the Fermi level. In two dimensions every subband has the same constant number of states per unit energy.

**Method:** Fermi-Dirac occupation combined with the constant 2D density of states.

$$f(E)=\frac{1}{1+e^{(E-E_F)/k_BT}},\qquad n_i=\frac{m^*}{\pi\hbar^2}k_BT\ln\left(1+e^{(E_F-E_i)/k_BT}\right)$$

![Fermi function](plots/nb04_1.png)


The step is sharp at 4 K and smooth at 300 K.

**Result:** total density 2.63×10¹² cm⁻².

![Subbands](plots/nb04_2.png)


The bars are nearly equal because a plotting array (`energy`) was used instead of the level energies (`energies`).

![nb04_4](plots/nb04_4.png)

The ripples come from the same variable error, which gives all five wavefunctions similar weight.

## 05. Self-consistent solver

**Theory:** the potential determines the wavefunctions, and the electrons in those wavefunctions change the potential. A self-consistent solution is one where both agree. This is called Schrödinger-Poisson coupling.

**Method:** repeat Schrödinger → electron density → Poisson, mixing old and new potentials, with E_F = −0.05 eV and 8 levels.

$$\phi\leftarrow(1-\lambda)\phi+\lambda\,\phi_{new}$$

**Result:** no convergence for λ = 1.0, 0.5 or 0.1 within 200 iterations.

![Convergence](plots/nb05_5.png)


At 4 K levels switch between full and empty, so the potential keeps overshooting.

![nb05_3](plots/nb05_3.png)

These first wavefunctions are standing waves, since the starting potential is zero and the buffer acts as a flat box.

## 06. Spacer thickness and doping

**Theory:** the spacer is the undoped layer between donors and electrons. A wider spacer is expected to reduce the electron density but improve mobility. More donors are expected to raise the density until it saturates.

**Method:** rebuild the structure for each spacer thickness and donor concentration, then run the solver (λ = 0.1).

**Result:** densities range from about 10⁻¹²⁵ to 5×10¹³ cm⁻², with no run converging.

![Spacer sweep](plots/nb06_1.png)


The zig-zag reflects where each run stopped, not the effect of the spacer.

![nb06_3](plots/nb06_3.png)

The curves differ by about 1 eV because each run stopped at a different stage of the oscillation.

## 07. Gate voltage control

**Theory:** a metal gate on the surface changes the potential there. In a transistor, a negative gate voltage pushes electrons away and can switch the channel off. This is the field effect used in HEMTs.

**Method:** apply the gate voltage as the right boundary condition, φ = V_g, and run the same loop for up to 300 iterations.

| V_g (V) | 0 | −0.05 | −0.10 | −0.20 |
|---|---|---|---|---|
| Density (cm⁻²) | 4.8×10⁻¹²¹ | 4.5×10⁻⁷⁰ | 3.5×10⁻⁹⁴ | 9.8×10¹² |

![Gate](plots/nb07_4.png)


A negative gate should lower the density, so this trend also comes from non-convergence.

![nb07_2](plots/nb07_2.png)

These band shapes are unfinished iterations, so their differences do not measure the gate effect.

## 08. Fermi energy and mean free path

**Theory:** at low temperature, only electrons near the Fermi level carry current. Their speed and the average time between collisions set the mean free path. A long path means a clean, high-mobility sample.

**Method:** analytical 2DEG formulas for an assumed density of 10¹² cm⁻² and mobility of 10⁵ cm²/(V·s).

$$k_F=\sqrt{2\pi n_s}$$

$$E_F=\frac{\pi\hbar^2 n_s}{m^*}$$

$$v_F=\frac{\hbar k_F}{m^*}$$

$$\tau=\frac{\mu m^*}{e}$$

$$\ell=v_F\,\tau$$

| k_F | E_F | v_F | τ | ℓ |
|---|---|---|---|---|
| 2.51×10⁸ m⁻¹ | 35.73 meV | 4.33×10⁵ m/s | 3.81 ps | 1.65 µm |

![Mean free path](plots/nb08_2.png)


The path grows as √n_s because faster electrons travel farther between collisions.

![nb08_1](plots/nb08_1.png)

The line is straight because the 2D density of states is constant.

## Next step

Improve the solver convergence, for example with a predictor-corrector (Newton) update, and fix the variable names in notebook 04.
