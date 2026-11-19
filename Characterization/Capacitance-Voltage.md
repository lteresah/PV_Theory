# Capacitance-Voltage (C-V)

C-V profiling is the industry-standard method to non-destructively map **active carrier concentration ($N$)** as a physical function of **depth ($W$)** into a semiconductor wafer or epitaxial layer.

While doping profiling is a primary application, C-V sweeps are incredibly versatile. Because capacitance directly tracks charge modulation at interfaces, across dielectrics, and within depletion regions, it is used to diagnose a wide range of material, device, and process parameters.

## Use Cases

:::{card} **Primary Focus: Doping Profiling**
On this page, we focus on the theory behind using Capacitance-Voltage measurements to map **active carrier concentration ($N$)** as a physical function of **depth ($W$)** into a semiconductor wafer or epitaxial layer.

When we talk about the **"active"** concentration (often denoted as $N_A$ or $N_D$), we are referring to the ionized dopant atoms that are physically locked into the semiconductor's crystal lattice.

* These are substitutional impurities (like Phosphorus or Boron in Silicon) that have successfully contributed a carrier to the band structure.

* Because they are locked in the lattice, they are immobile fixed charges and cannot move to conduct electricity.

* C-V profiling measures these fixed, active dopant charges because it relies on mapping the edges of the space-charge depletion region where these ionized atoms are left exposed.
:::

:::{dropdown} Other Semiconductor C-V Use Cases (At a Glance)
| Use Case | Micro-Summary | Key Parameters |
| :--- | :--- | :--- |
| **Oxide & Interface Quality** | Evaluates gate oxide thickness and traps/charges at dielectric boundaries. | $t_{ox}$, $D_{it}$, $Q_{ox}$ |
| **Operating Voltages** | Identifies the voltage thresholds where transistors turn on or bands flatten. | $V_{fb}$, $V_{th}$ |
| **Junction Barriers** | Measures internal contact potentials and Schottky rectifying barrier heights. | $V_{bi}$, $\Phi_B$ |
| **Defect Spectroscopy (DLTS)** | Identifies deep-level impurity traps that degrade carrier lifetimes. | Trap Energy ($E_t$) |
:::


## Theory: Doping Profiling

### Methodology
At its heart, a Capacitance-Voltage (C-V) measurement works by treating the boundary of a semiconductor junction as a dynamic, voltage-controlled capacitor.

When two different materials meet in a semiconductor device (such as a p-n junction or a metal-semiconductor interface), free mobile charge carriers diffuse away from the boundary. This leaves behind a region of fixed, ionized dopant atoms called the depletion region. Because this region is stripped of free carriers, it acts as an electrical insulator, while the conductive semiconductor (or metal) bulk on either side acts like the conductive plates of a capacitor.

To measure this physical system, two voltage signals are applied simultaneously to the device:

* A DC Bias Voltage: This static voltage controls the physical width of the depletion region. Applying a reverse bias pushes free carriers further away from the interface, widening the depletion region.

* A Small AC Voltage: Superimposed on top of the DC bias is a tiny, high-frequency AC signal. This oscillating voltage rapidly injects and extracts a minute amount of free charge at the very outer edges of the depletion region, allowing the instrument to measure the _differential capacitance_.

As the DC bias is swept to widen the depletion region, the measured capacitance decreases (just like pulling the plates of a parallel-plate capacitor further apart). By tracking exactly how fast the capacitance changes as the voltage changes, we can map out how the charges are physically distributed inside the semiconductor, revealing the material's carrier and doping profile.

### Important Considerations

When analyzing Capacitance-Voltage (C-V) data to extract carrier concentration, the mathematical treatment depends entirely on the physical structure of your junction. There are several distinct theoretical approaches based on the junction symmetry and the doping transition profile.


::::::{dropdown} 1. Junction Architecture: One-Sided vs. Two-Sided

The first major distinction is whether the depletion region widens into one or both sides of the junction:

:::::{card}

::::{tab-set}
:::{tab-item} One-Sided Junction
Applies to: $p^+-n$, $n^+-p$ junctions or Schottky diodes
* *The Setup*: One side of the junction is doped orders of magnitude more heavily than the other, or a metal-semiconductor contact is used.
* *The Treatment*: The depletion region extends almost entirely into the lightly doped side. The C-V slope directly yields the **true doping concentration ($N$)** of that lighter side.
:::
:::{tab-item} Two-Sided Junction
Applies to: Symmetric or Moderately Asymmetric p-n junctions
* *The Setup*: Both sides of the junction have comparable doping levels.
* *The Treatment*: The depletion region widens into both sides simultaneously. The C-V slope yields an **effective concentration ($N^*$)**, which is the harmonic sum of both sides:
$$\frac{1}{N^*} = \frac{1}{N_D} + \frac{1}{N_A}$$
:::
::::
:::::
::::::


::::::{dropdown} 2. Doping Profile Type: Abrupt vs. Graded

The second distinction is how the transition from p-type to n-type doping behaves at the metallurgical boundary:
:::::{card}
::::{tab-set}

:::{tab-item} Abrupt (Step) Junctions
* *The Setup*: The doping transitions instantly at the interface (common in molecular beam epitaxy or sharp ion implants).
* *The Treatment*: The depletion width varies with the square root of voltage. The doping profile is extracted from the local slope of a **$1/C^2$ vs. $V$** plot.
:::
:::{tab-item} Linearly Graded Junctions
* *The Setup*: The doping profile transitions smoothly and linearly across the interface (common in deep thermal diffusion).
* *The Treatment*: The depletion width varies with the cube root of voltage. The transition rate (grade constant $a$) must be extracted using a **$1/C^3$ vs. $V$** plot.
:::
::::
:::::
::::::

:::{dropdown} 3. Other Considerations

Beyond the basic junction types, there are three critical factors to keep in mind when setting up a C-V profile:

*   **Measurement Frequency:** C-V is typically run at a high frequency ($1\text{ MHz}$). If your semiconductor has high defect densities (traps), these traps cannot respond at $1\text{ MHz}$, meaning you only measure the shallow dopants. If you run at low frequency (quasi-static), both traps and dopants respond, altering the apparent concentration profile.
*   **Deep-Level Transient Spectroscopy (DLTS):** If you want to characterize those defect traps, you can pulse the voltage and monitor how the capacitance recovers over time at different temperatures. This transient variation of C-V is used to map deep-level trap states.
*   **The MOS Capacitor (MOSCAP) Exception:** If you are profiling a MOS structure rather than a p-n diode, you must ensure the device stays strictly in the **depletion regime** during the sweep. If the voltage sweeps too far and forces the surface into accumulation or inversion, the simple depletion approximation math breaks down.

:::
---
### Theory: One-Sided Junction

In a one-sided junction—such as a heavily asymmetric $p^+-n$ diode, an $n^+-p$ diode, or a metal-semiconductor Schottky barrier contact—one side of the interface has a carrier concentration orders of magnitude higher than the other. 

This asymmetry allows us to treat the lighter-doped semiconductor as the sole region undergoing physical modulation, making it the ideal structure to extract local dopant concentration profiles non-destructively.

**Summary of Extraction Steps:**

```{list-table}
:widths: 35 35 30
:header-rows: 1

* - Step
  - Mathematical Relation
  - Physical Meaning
* - **1. Measure Capacitance**
  - $C_{meas}(V)$
  - High-frequency small-signal capacitance response under DC reverse bias.
* - **2. Calculate Depth**
  - $W = \frac{\varepsilon_s A}{C_{meas}}$
  - Maps the instantaneous position of the depletion edge into the wafer bulk.
* - **3. Compute Slope**
  - $\frac{d(1/C_{meas}^2)}{dV}$
  - Tracks how rapidly the space-charge boundary expands per unit potential.
* - **4. Extract Doping**
  - $N(W) = -\frac{2}{q \varepsilon_s A^2 [\text{Slope}]}$
  - Resolves the active uncompensated carrier density at depth $W$.
```

:::{dropdown} Depletion Region & Charge Neutrality

Consider a one-dimensional, abrupt $p^+-n$ junction where the acceptor concentration on the p-side ($N_A$) is vastly larger than the donor concentration on the n-side ($N_D$), such that:

$$N_A \gg N_D$$

Across the metallurgical junction ($x = 0$), mobile carriers diffuse across the interface until an equilibrium electric field is established. This leaves behind uncompensated, ionized dopants within a space-charge depletion region:
*   Negatively ionized acceptors on the p-side: $\rho = -q N_A$ for $-x_p \le x \le 0$
*   Positively ionized donors on the n-side: $\rho = +q N_D$ for $0 \le x \le x_n$

Global charge neutrality mandates that the total negative charge per unit area balances the total positive charge per unit area:

$$q N_A x_p = q N_D x_n$$

Because $N_A \gg N_D$, the penetration depth into the heavily doped side is negligible compared to the lightly doped side:

$$x_p = \left( \frac{N_D}{N_A} \right) x_n \ll x_n$$

Thus, the total depletion width $W = x_n + x_p$ extends almost entirely into the lightly doped n-type material:

$$W \approx x_n$$
:::

:::{dropdown} Applying Reverse Bias: Potential & Poisson's Equation

Under thermal equilibrium, an internal built-in potential barrier ($V_{bi}$) opposes further carrier diffusion. When an external voltage $V$ is applied across the junction (where $V$ is defined as negative for reverse bias, i.e., $V = -V_R$):
*   The total electrostatic potential drop across the depletion region increases to $(V_{bi} - V)$.
*   This stronger field pushes mobile electrons further back into the bulk of the n-type semiconductor, widening the depletion region $W$.

To calculate the relationship between $W$ and the applied potential, we solve the one-dimensional Poisson's equation across the n-side depletion region ($0 \le x \le W$):

$$\frac{d^2 \phi(x)}{dx^2} = -\frac{\rho(x)}{\varepsilon_s} = -\frac{q N_D}{\varepsilon_s}$$

Where $\varepsilon_s = \varepsilon_r \varepsilon_0$ is the semiconductor permittivity. 

Integrating once with the electric field boundary condition ($\mathcal{E}(W) = -\left.\frac{d\phi}{dx}\right|_{x=W} = 0$, meaning the electric field vanishes at the edge of the neutral bulk):

$$\frac{d\phi(x)}{dx} = -\frac{q N_D}{\varepsilon_s} (x - W)$$

Integrating a second time with the potential boundary conditions ($\phi(0) = 0$ and $\phi(W) = V_{bi} - V$):

$$\int_0^{V_{bi} - V} d\phi = -\frac{q N_D}{\varepsilon_s} \int_0^W (x - W) \, dx$$

Evaluating this definite integral yields the total potential drop:

$$V_{bi} - V = \frac{q N_D}{2 \varepsilon_s} W^2$$

Solving for the depletion width $W$ gives the classic square-root dependence on applied reverse bias:

$$W(V) = \sqrt{\frac{2 \varepsilon_s (V_{bi} - V)}{q N_D}}$$

:::

:::{dropdown} Capacitance as a Function of Depletion Width

The depletion region behaves as a dielectric medium with thickness $W$. The conductive neutral bulk regions on either side act as the plates of a capacitor.

When a small-signal AC voltage ($v_{ac}$) is superimposed on top of the DC reverse bias ($V$), it does not modulate charge throughout the entire volume of the depletion zone. Instead, it dynamically injects and extracts free carriers **only at the outer edge of the depletion boundary** ($x = W$).

The differential junction capacitance per unit area ($C$) is defined by the incremental charge modulated per unit change in voltage:

$$C = \frac{dQ}{dV} = \frac{d(q N_D W)}{dV} = q N_D \frac{dW}{dV}$$

Taking the derivative of our depletion width expression with respect to $V$:

$$\frac{dW}{dV} = -\frac{1}{2} \sqrt{\frac{2 \varepsilon_s}{q N_D (V_{bi} - V)}} \cdot \frac{1}{q N_D} = -\frac{\varepsilon_s}{q N_D W}$$

Substituting $\frac{dW}{dV}$ back into the differential capacitance definition:

$$C = q N_D \left| \frac{dW}{dV} \right| = \frac{\varepsilon_s}{W}$$

For a device with contact area $A$, the total measured differential capacitance ($C_{meas} = C \cdot A$) is:

$$C_{meas} = \frac{\varepsilon_s A}{W}$$

This confirms that the depletion capacitance behaves identically to an ideal parallel-plate capacitor whose plate spacing $W$ is directly controlled by the DC bias.

:::

:::{dropdown} Extracting the Carrier Concentration Profile: $N(W)$ vs. $W$

To relate the measurable electrical quantities ($C$ and $V$) directly to the material properties ($N_D$ and $W$), we express the capacitance equation in its inverse-square form:

$$\frac{1}{C_{meas}^2} = \frac{W^2}{\varepsilon_s^2 A^2}$$

Substitute the expression for $W^2 = \frac{2 \varepsilon_s (V_{bi} - V)}{q N_D}$:

$$\frac{1}{C_{meas}^2} = \frac{2 (V_{bi} - V)}{q \varepsilon_s A^2 N_D}$$

This is the celebrated **Mott-Schottky relationship**. It demonstrates that for a uniformly doped semiconductor, plotting \$1/C_{meas}^2\$ against the applied voltage $V$ yields a straight line.

To extract the local carrier concentration when doping is non-uniform ($N_D = N(W)$), we differentiate \$1/C_{meas}^2\$ with respect to the applied DC voltage $V$:

$$\frac{d(1/C_{meas}^2)}{dV} = -\frac{2}{q \varepsilon_s A^2 N(W)}$$

Rearranging this derivative gives the fundamental profiling equation for the **carrier concentration at the depletion edge**:

$$N(W) = -\frac{2}{q \varepsilon_s A^2 \left[ \frac{d(1/C_{meas}^2)}{dV} \right]}$$

Simultaneously, the physical depth corresponding to that exact concentration point is extracted directly from the capacitance measured at that bias:

$$W(V) = \frac{\varepsilon_s A}{C_{meas}(V)}$$

:::
