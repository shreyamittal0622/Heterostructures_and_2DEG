# Results in Simple Words

**The question:** can we trap a thin sheet of electrons where GaAs meets AlGaAs, and what controls how many we get?

**The short answer:** yes. A sheet forms just inside the GaAs, but it holds only about 9% of the electrons. The rest stay in the doped AlGaAs layer.

---

## 1. What we built

![Structure](figures/01_3.png)

**Look for:** the blue step is the AlGaAs barrier. The red block is where donor atoms are added.

**Meaning:** the donors supply electrons, and they sit 40 nm away from the GaAs.

## 2. Donors alone, with no electrons

![Band without electrons](figures/02_4.png)

**Look for:** the band bends down by about 2.5 eV.

**Meaning:** this is unrealistically large. The negative charge of the electrons has to be included.

## 3. Electrons in a narrow well

![Wavefunctions](figures/03_3.png)

**Look for:** each curve shows where an electron in that energy level is likely to be. All are pressed against the interface, on the GaAs side.

**Meaning:** motion across the interface is quantised into separate levels: 17.6, 32.1 and 44.0 meV. This uses a simplified triangular well.

## 4. Which levels are filled

![Level filling](figures/04_2.png)

**Look for:** level 1 holds most electrons, level 2 some, the others almost none.

**Meaning:** at 4 K, only levels below the Fermi energy are filled.

## 5. The realistic answer: electrons and potential solved together

![Self-consistent band](figures/05_6.png)

**Look for:** where the orange line drops below the dotted Fermi level. Electrons collect there.

![Electron density](figures/05_7.png)

**Look for:** two peaks. The small one near z = 0 is the sheet we want. The large one is in the doped layer.

| Where | Electrons per cm² |
|---|---|
| Total | 3.49×10¹² |
| Wanted sheet in GaAs | 3.21×10¹¹ |

## 6. Changing the design

![Spacer sweep](figures/06_1.png)

**Wider spacer → fewer electrons in the sheet**, because the donors are farther away.

![Doping sweep](figures/06_2.png)

**More donors → only a small gain.** Ten times the doping raises the sheet density by about 30%.

## 7. Applying a gate voltage

![Gate response](figures/07_3.png)

**Look for:** the total (blue) falls slightly, while the sheet (orange) stays flat.

**Meaning:** the electrons in the doped layer shield the sheet from the gate.

## 8. How far an electron travels before scattering

![Mean free path](figures/08_2.png)

**Look for:** the path gets longer as density rises.

**Meaning:** about 1.65 µm at 10¹² cm⁻². This assumes a fixed mobility and is a separate estimate, not taken from the simulation above.

---

## Three things to remember

1. A 2D electron sheet forms at the interface.
2. The spacer thickness affects its density much more than extra doping does.
3. This design has a second conducting layer, so less doping or a thinner doped layer is worth testing.
