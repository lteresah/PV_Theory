# Capacitance-Voltage (C-V)

C-V profiling is the industry-standard method to non-destructively map **active carrier concentration ($N$)** as a physical function of **depth ($W$)** relative to the junction interface.

While doping profiling is a primary application, C-V sweeps are incredibly versatile. Because capacitance directly tracks charge modulation at interfaces, across dielectrics, and within depletion regions, it is used to diagnose a wide range of material, device, and process parameters.

## Use Cases

:::{card} **Primary Focus: Doping Profiling**
On this page, we focus on the theory behind using Capacitance-Voltage measurements to map **active carrier concentration ($N$)** as a physical function of **depth ($W$)** relative to the junction interface.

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

An [LCR meter](/Math_and_Physics/Electricity_and_Magnetism/LCRMeter.md) and Voltmeter are used to measure Capacitance $(C)$ and Bias Voltage $(V)$, respectively.  The circuit diagram for a solid-state C-V measurement is pictured below:
:::{figure} /_static/Images/Characterization/CV/CV_Circuit.png
:label: CV Circuit
:align: center
:width: 60%
The circuit diagram for a C-V measurement.
:::


(cv-osj-derivation)=
### Derivation: One-Sided Junction

In an asymmetric one-sided junction (such as a $p^+-n$ diode, an $n^+-p$ diode, or a metal-semiconductor Schottky barrier contact), one side of the interface is doped orders of magnitude higher than the other ($N_{heavy} \gg N_{light}$). As a result, the space-charge (depletion) region extends almost exclusively into the lightly doped semiconductor ($W \approx x_{light}$), allowing us to profile its local dopant concentration directly.

:::{note} Key Equations:
The relationship between **active carrier concentration ($N$)** and **depletion width ($W$)** is given by:
$$N(W) = -\frac{2}{q \varepsilon_s A^2 \left[ \frac{d(1/C_{meas}^2)}{dV} \right]}$$

And the relationship between **depletion width ($W$)** and **bias voltage ($V$)** is given by:
$$W(V) = \frac{\varepsilon_s A}{C_{meas}(V)}$$
:::

#### Steps

:::{table}
:class: custom-table c1-25 c2-25 c3-50 th-pv

| Step / Physical Action | Core Mathematical Expression | Physical Mechanism |
| :--- | :--- | :--- |
| **1. Apply DC Reverse Bias ($V$)** | $W(V) = \sqrt{\frac{2\varepsilon_s (V_{bi} - V)}{q N_D}}$ | Widens the space-charge depletion width ($W$) by pushing mobile majority carriers away from the interface. |
| **2. Superimpose AC Signal ($v_{ac}$)** | $C = \frac{dQ}{dV} = \frac{\varepsilon_s A}{W}$ | Dynamically modulates charge exclusively at the depletion boundaries, creating a measurable differential capacitance. |
| **3. Sweep the DC Reverse Voltage** | $\frac{d(1/C^2)}{dV} = -\frac{2}{q \varepsilon_s A^2 N(W)}$ | Shifts the probing boundary into the bulk; the rate of change of $1/C^2$ tracks the local dopant density. |
| **4. Map Concentration vs. Depth** | $N(W) \longleftrightarrow W(V) = \frac{\varepsilon_s A}{C(V)}$ | Pair each calculated active concentration point with its exact physical depth from the junction. |
:::

#### Walk-through

:::{dropdown} Step 1: Applying Reverse DC Voltage & Establishing the Depletion Width

**Physics of the Space-Charge Region**

Consider an abrupt $p^+-n$ junction. We define the following physical parameters:
*   **$x = 0$**: The metallurgical junction interface.
*   **$x_p$**: The physical penetration depth of the depletion region into the p-side.
*   **$x_n$**: The physical penetration depth of the depletion region into the n-side.
*   **$\rho_p$ and $\rho_n$**: The volumetric charge densities ($\text{C/cm}^3$) in the depleted regions.

In the depletion approximation, we assume the depletion region is completely swept of free mobile carriers, leaving only the fixed, ionized dopants:
*   On the p-side ($-x_p \le x < 0$): $\rho_p = -q N_A$
*   On the n-side ($0 < x \le x_n$): $\rho_n = +q N_D$

Where $q$ is the elementary charge ($1.602 \times 10^{-19}\text{ C}$). Global charge neutrality per unit area across the junction requires that the total negative charge balances the total positive charge:

$$\rho_p x_p + \rho_n x_n = 0 \implies q N_A x_p = q N_D x_n$$

Because the p-side is heavily doped compared to the n-side ($N_A \gg N_D$), the depletion region extends much deeper into the n-side:

$$x_p = \left( \frac{N_D}{N_A} \right) x_n \ll x_n$$

Therefore, the total physical depletion width $W$ is approximately equal to the penetration depth into the lightly doped n-type material:

$$W = x_n + x_p \approx x_n$$

**Poisson's Equation under Reverse DC Bias**

Under thermal equilibrium, an internal built-in potential barrier ($V_{bi}$) opposes carrier diffusion. When we apply an external reverse bias voltage $V$ (defined as negative, making the total potential barrier $V_{bi} - V$), the electric field increases, pushing mobile majority carriers further away from the interface and widening $W$.

We solve the 1D Poisson equation across the space-charge layer on the lightly doped n-side ($0 \le x \le W$):

$$\frac{d^2 \phi(x)}{dx^2} = -\frac{\rho_n}{\varepsilon_s} = -\frac{q N_D}{\varepsilon_s}$$

* $\phi(x)$ is the electrostatic potential (voltage) at a physical position $x$
* $\varepsilon_s$ is the semiconductor permittivity ($\varepsilon_s = \varepsilon_r \varepsilon_0$).

Integrating once with the boundary condition that the electric field ($\mathcal{E} = -d\phi/dx$) must vanish at the edge of the neutral bulk ($\mathcal{E}(W) = 0$):

$$\frac{d\phi(x)}{dx} = -\frac{q N_D}{\varepsilon_s}(x - W)$$

Integrating a second time across the potential boundary conditions ($\phi(0) = 0$ and $\phi(W) = V_{bi} - V$):

$$\int_0^{V_{bi} - V} d\phi = -\frac{q N_D}{\varepsilon_s} \int_0^W (x - W) \, dx$$

$$V_{bi} - V = \frac{q N_D}{2\varepsilon_s} W^2$$

Rearranging this expression yields the depletion width $W$ as a function of the applied DC voltage:

$$W(V) = \sqrt{\frac{2\varepsilon_s(V_{bi} - V)}{q N_D}}$$
:::

::::{dropdown} Step 2: Applying a Small-Signal AC Voltage & Differential Capacitance

**The Need for an AC Signal**

A static DC reverse bias creates a stable depletion width $W$, but because the depletion region acts as an insulator, no steady conduction current flows. To measure the capacitance, we must dynamically modulate the charge boundary.

:::{dropdown} Details:

**Why No Current Flow Prevents a DC Capacitance Measurement**

By definition, capacitance is the ability of a system to store electrical charge per unit voltage:

$$C = \frac{Q}{V}$$

In an ideal reverse-biased junction:
* The space-charge depletion region is stripped of mobile charge carriers; it acts like an **electrical insulator** (a dielectric barrier).
* If you apply only a steady DC voltage ($V_{DC}$), a fixed depletion width $W$ forms, storing a fixed total ionized charge $Q$.
* Once this equilibrium width forms, **no continuous conduction current flows** (aside from a tiny, negligible thermal leakage current, $I_{leak} \approx 0$).

**The Hardware Problem**

Electrical instruments **cannot directly count or read static charge ($Q$)**. An LCR meter or parameter analyzer does not have an "electrostatic charge counter" probe; it only has voltmeters and ammeters that measure:
1. Voltage drops ($\Delta V$)
2. Electric current ($I(t) = \frac{dQ}{dt}$)

If you keep the DC voltage constant:

$$I_{DC} = \frac{dQ}{dt} = 0$$

Because the current is zero, the instrument sees an infinite DC resistance ($R_{DC} = \infty$). There is no electrical signal flowing into or out of the terminals for the instrument to detect. **Without moving charge, there is no current, and without current, no instrument can measure $Q$ or $C$.**

**The Solution: Displacement Current via AC Small-Signal**

To measure the capacitance without breaking down the junction, we must force charge to flow back and forth across the external leads *without* conducting electrons across the insulating depletion barrier. 

We do this by superimposing a small, high-frequency sinusoidal AC signal ($v_{ac}$) on top of the static DC bias:

$$V(t) = V_{DC} + v_{ac} \sin(\omega t)$$

Where:
* $V_{DC}$ is the reverse bias (e.g., $-2\text{ V}$) setting the probing depth $W$.
* $v_{ac}$ is the small AC amplitude (typically $10\text{–}30\text{ mV}$).
* $\omega = 2\pi f$ is the angular frequency (typically $1\text{ MHz}$).

**What Happens Physically at the Junction Boundary**

As the applied voltage oscillates slightly around $V_{DC}$:
* **When voltage becomes slightly more negative ($V_{DC} - v_{ac}$):** The depletion width expands by a tiny amount $\Delta W$. A slice of majority electrons is pushed out of the depletion edge, leaving behind exposed donor ions. A tiny puff of negative charge flows out of the terminal.
* **When voltage becomes slightly less negative ($V_{DC} + v_{ac}$):** The depletion width contracts by $\Delta W$. Electrons rush back in to neutralize the exposed ions at the edge. A tiny puff of charge flows back in.

This back-and-forth sloshing of electrons at the depletion edge ($x = W$) produces an alternating **displacement current** ($i_{ac}(t)$) in the external circuit:

$$i_{ac}(t) = \frac{dQ}{dt} = \frac{dQ}{dV} \cdot \frac{dV(t)}{dt} = C_{diff} \cdot \frac{d}{dt}\left[ v_{ac} \sin(\omega t) \right]$$

Taking the time derivative of the AC voltage:

$$i_{ac}(t) = C_{diff} \cdot \omega v_{ac} \cos(\omega t)$$


**Where Did $v_{ac}$ Go in the Final Formula?**

The answer is: **It cancels out in the definition of impedance ($Z$)!**

When the instrument measures the device, it measures two physical signals simultaneously:
1. The applied AC voltage: $v_{ac}(t) = v_{ac} \sin(\omega t)$
2. The resulting AC displacement current: $i_{ac}(t) = i_{ac} \cos(\omega t) = i_{ac} \sin(\omega t + 90^\circ)$

Notice that the current leads the voltage by a **$90^\circ$ phase shift ($\pi/2$)**, which is the universal hallmark of a pure capacitor! 

The instrument calculates the magnitude of the capacitive impedance ($|Z_C|$):

$$|Z_C| = \frac{\text{Measured AC Voltage Amplitude}}{\text{Measured AC Current Amplitude}} = \frac{v_{ac}}{i_{ac}}$$

Substituting our equation for the current amplitude ($i_{ac} = C_{diff} \cdot \omega v_{ac}$):

$$|Z_C| = \frac{v_{ac}}{\omega C_{diff} v_{ac}} = \frac{1}{\omega C_{diff}}$$

Notice what happened: **$v_{ac}$ canceled out completely!**

Solving for the differential capacitance $C_{diff}$:

$$C_{diff} = \frac{1}{\omega |Z_C|} = \frac{i_{ac}}{\omega v_{ac}}$$

* In the physical hardware, the instrument measures the peak current $i_{ac}$ generated by the known $v_{ac}$ at frequency $\omega$ to calculate $C_{diff}$.
* In the theoretical physics derivations, we take the small-signal limit where the AC amplitude approaches zero ($v_{ac} \to 0$ or $\Delta V \to 0$):
  $$C_{diff} = \lim_{\Delta V \to 0} \frac{\Delta Q}{\Delta V} = \frac{dQ}{dV} = \frac{\varepsilon_s A}{W}$$
* The above is derived in the next subsection, **Small-Signal-Modulation**.


**Why It Must Be a "Small-Signal" ($v_{ac} \ll V_{bi} - V_{DC}$)**

The relationship between depletion width and voltage is nonlinear ($W \propto \sqrt{V}$). 

If $v_{ac}$ were large (e.g., $1\text{–}2\text{ V}$), the depletion width would swing wildly, causing the capacitance itself to change significantly over the course of a single AC cycle, creating severe harmonic distortion and invalidating the parallel-plate formula.

By keeping $v_{ac}$ small ($10\text{–}30\text{ mV}$):
1. The local curvature of the $C\text{-}V$ curve behaves as a nearly **linear tangent line**.
2. The depletion width only wiggles by a fraction of an atomic layer at $x = W$.
3. We measure the true instantaneous **differential capacitance** $\frac{dQ}{dV}$ localized exactly at depth $W(V_{DC})$.
:::

**Small-Signal Modulation**

We superimpose a tiny, high-frequency AC voltage ($v_{ac}$, typically $10\text{–}30\text{ mV}$ at $1\text{ MHz}$) on top of our DC reverse bias $V$. This fast oscillating voltage rapidly injects and extracts free majority carriers at the very edge of the depletion boundary ($x = W$).

The differential junction capacitance _per unit area_, or _specific_ Capacitance ($C'$), represents the change in charge per unit change in voltage:

$$C' = \frac{dQ}{dV} = q N_D \left| \frac{dW}{dV} \right|$$

Taking the derivative of our depletion width expression with respect to the voltage:

$$\frac{dW}{dV} = -\frac{1}{2} \sqrt{\frac{2\varepsilon_s}{q N_D (V_{bi} - V)}} \cdot \frac{1}{q N_D} = -\frac{\varepsilon_s}{q N_D W}$$

Substituting this back into the capacitance definition:

$$C' = q N_D \cdot \frac{\varepsilon_s}{q N_D W} = \frac{\varepsilon_s}{W}$$

For a device with a defined contact area $A$, the _total_ measured differential capacitance is:

$$C_{meas} = \frac{\varepsilon_s A}{W}$$

This demonstrates that the junction behaves physically as a parallel-plate capacitor whose plate spacing $W$ is dynamically controlled by the applied DC voltage.

::::

:::{dropdown} Step 3: Changing the DC Voltage & The Mott-Schottky Relationship

**Tracking the Capacitance Change**

As we step the DC voltage to a more negative reverse bias, the depletion width $W$ expands. Since capacitance is inversely proportional to $W$, the measured capacitance $C_{meas}$ decreases.

Expressing our parallel-plate capacitance equation in its inverse-squared form:

$$\frac{1}{C_{meas}^2} = \frac{W^2}{\varepsilon_s^2 A^2}$$

Substituting the expression for $W^2$ from Poisson's equation:

$$\frac{1}{C_{meas}^2} = \frac{2(V_{bi} - V)}{q \varepsilon_s A^2 N_D}$$

This is the **Mott-Schottky relationship**. It shows that for a uniformly doped semiconductor, a plot of $1/C_{meas}^2$ against the applied DC voltage $V$ yields a straight line where:
*   The **slope** of the line is inversely proportional to the doping density $N_D$.
*   The **$x$-intercept** ($1/C^2 = 0$) identifies the built-in potential $V_{bi}$.
:::

:::{dropdown} Step 4: Extracting the Local Doping Profile $N(W)$ vs. Depth $W$

**Handling Non-Uniform Doping Profiles**

In real-world devices, the active dopant concentration is not constant and varies as a function of depth: $N_D = N(W)$. 

When the DC bias is stepped by an infinitesimal increment $dV$, the depletion width expands by $dW$. The incremental charge uncovered in this newly depleted slice of thickness $dW$ is:

$$dQ = q A N(W) \, dW$$

Because the measured differential capacitance at that bias defines the instantaneous plate separation:

$$W(V) = \frac{\varepsilon_s A}{C_{meas}(V)}$$

Taking the differential of this relationship:

$$W = \frac{\varepsilon_s A}{C_{meas}} \implies dW = d\left(\frac{\varepsilon_s A}{C_{meas}}\right) = -\frac{\varepsilon_s A}{C_{meas}^2} \, dC_{meas}$$

**Deriving the Doping Profile Formula**

Substituting $dW$ into our incremental charge expression:

$$dQ = -q \varepsilon_s A^2 N(W) \frac{dC_{meas}}{C_{meas}^2}$$

Since $C_{meas} = \frac{dQ}{dV}$, we divide both sides of our equation by $dV$:

$$C_{meas} = -q \varepsilon_s A^2 N(W) \frac{1}{C_{meas}^2} \frac{dC_{meas}}{dV} \implies C_{meas}^3 = -q \varepsilon_s A^2 N(W) \frac{dC_{meas}}{dV}$$

Now, consider the mathematical derivative of $1/C_{meas}^2$ with respect to $V$:

$$\frac{d(1/C_{meas}^2)}{dV} = -\frac{2}{C_{meas}^3} \frac{dC_{meas}}{dV}$$

This means that:

$$\frac{1}{C_{meas}^3}\frac{dC_{meas}}{dV} = -\frac{1}{2}\frac{d(1/C_{meas}^2)}{dV}$$

Substituting this identity back into our expression:

$$1 = \frac{1}{2} q \varepsilon_s A^2 N(W) \frac{d(1/C_{meas}^2)}{dV}$$

Rearranging directly solves for the **local carrier concentration $N(W)$**:
$$N(W) = -\frac{2}{q \varepsilon_s A^2 \left[ \frac{d(1/C_{meas}^2)}{dV} \right]}$$

By numerically calculating the slope $\frac{d(1/C_{meas}^2)}{dV}$ at each DC voltage step, you obtain $N(W)$. Simultaneously, evaluating $W(V) = \frac{\varepsilon_s A}{C_{meas}(V)}$ at that same voltage provides the corresponding depth coordinate, yielding a continuous, non-destructive depth profile of the active dopants.
:::

---

### ! Important Considerations

#### Junction Symmetry and Doping Transition Profile

When analyzing Capacitance-Voltage (C-V) data to extract carrier concentration, the mathematical treatment depends entirely on the physical structure of your junction. There are several distinct theoretical approaches based on the **junction symmetry** and the **doping transition profile**.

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


#### Critical Instrumentation and Physical Factors (LCR Meter Fundamentals)
Beyond the basic junction types, there are critical instrumentation and physical factors that govern whether a C-V measurement is valid. In an idealized physics derivation, we assume a diode acts like a **pure, lossless, mathematical capacitor**. But when an [LCR meter](/Math_and_Physics/Electricity_and_Magnetism/LCRMeter.md) connects to a real semiconductor device, it must measure an **impedance vector ($\mathbf{Z}$)** containing both capacitive reactance and resistive loss. 

If leakage current is too high, or if parasitic resistances dominate, the instrument's mathematical model breaks down completely, returning corrupted capacitance values and false doping profiles.


:::{dropdown} 3. Ideal I-V Curve Region: Flat and Low Magnitude

To extract doping profiles, the device must remain strictly in the **reverse-bias regime where DC current is negligible ($I_{DC} \approx 0$)**. If the current rises (either by moving into forward bias or by reaching reverse breakdown), the C-V derivation collapses for three physical reasons:

*   **Diffusion Capacitance Swamping:** In forward bias, current is carried by minority carrier injection. This introduces a massive **diffusion capacitance** ($C_{diff} \propto I_{DC}$), which has nothing to do with the depletion width $W$. It completely drowns out the junction depletion capacitance.
*   **Phase Angle Collapse:** An LCR meter isolates capacitance by detecting an AC current that leads voltage by $90^\circ$ ($\theta \approx -90^\circ$). When significant DC conduction current flows, real resistive conduction dominates ($\theta \to 0^\circ$). The tiny $90^\circ$ capacitive component is lost in instrument phase noise.
*   **Internal Potential Droop:** If current flows, a significant fraction of your applied DC voltage drops across the neutral bulk and contact resistance ($I \cdot R_s$) rather than across the depletion zone. The true junction potential is no longer $(V_{bi} - V)$, invalidating Poisson's equation.

**Practical Rule:** Always run an **I-V sweep first**. The valid C-V profiling window is strictly restricted to the flat, low-current leakage plateau between forward turn-on and reverse breakdown.

:::

::::::{dropdown} 4. Series ($C_s\text{-}R_s$) vs. Parallel ($C_p\text{-}R_p$) Capacitance Models

An LCR meter only measures two raw electrical quantities: the **total impedance magnitude ($|Z|$)** and the **phase angle ($\theta$)**. 

Because a real semiconductor has both junction capacitance ($C_j$), junction leakage ($R_p$), and bulk/contact series resistance ($R_s$), the instrument cannot solve for all three unknowns simultaneously from a single AC frequency. Instead, the instrument forces you to choose between two simplified two-element equivalent circuit models:
:::::{card}
::::{tab-set}

:::{tab-item} Parallel Mode
$C_p\text{-}R_p$
*   *Condition:* The junction capacitance is small (high impedance, $1/\omega C \gg R_s$), and the reverse leakage resistance ($R_p$) is the primary source of loss.
*   *Typical Device:* Small-area diodes, reverse-biased Schottky contacts, MOS capacitors in depletion.
:::
:::{tab-item} Series Mode
$C_s\text{-}R_s$
*   *Condition:* The junction capacitance is large (low impedance, $1/\omega C \approx R_s$), or the substrate/contact resistance ($R_s$) is significant.
*   *Typical Device:* Large-area solar cells, thin-film devices with resistive transparent conductive oxides (TCOs).
:::
::::
:::::

**Mathematical Relationship Between $C_s$ and $C_p$**
The two values reported by the meter are mathematically coupled through the loss:

$$C_s = C_p (1 + D^2)$$

Notice that as long as the loss ($D$) is very small ($D \ll 1$), **$C_s \approx C_p$**, and the choice of model does not significantly skew your extracted doping profile. However, if $D > 0.1$, the two models diverge rapidly, and raw uncorrected data will give conflicting doping densities.

::::::

:::{dropdown} 5. What is Dissipation Factor ($D$) and Why Do We Want It Low?

The **Dissipation Factor ($D$)** (also called the loss tangent, $\tan \delta$) is the ratio of **real resistive power loss** to **reactive capacitive energy stored** during an AC cycle:

$$D = \tan \delta = \frac{\text{Energy Dissipated}}{\text{Energy Stored}} = \frac{1}{Q}$$

Where $\delta = 90^\circ - |\theta|$ is the loss angle (how far the current deviates from an ideal $90^\circ$ capacitive lead).

Depending on the measurement model selected:
*   In **Parallel Mode ($C_p\text{-}R_p$):** $D = \frac{1}{\omega R_p C_p}$
*   In **Series Mode ($C_s\text{-}R_s$):** $D = \omega R_s C_s$

**Why Must $D$ Be Low ($D < 0.1$)?**
1.  **Direct Indicator of Measurement Validity:** An ideal capacitor has $D = 0$ ($\theta = -90^\circ$). If $D$ is small ($D < 0.05\text{–}0.1$), more than 99% of the measured AC current is pure capacitive displacement current. 
2.  **Prevents Artifact "Doping Spikes":** When $D$ climbs above $0.1$ (for instance, as reverse breakdown approaches and $R_p$ drops, or if frequency is too high and $R_s$ dominates), the meter's extraction formulas begin mixing resistive phase errors into the calculated capacitance. 
3.  **The $1/C^2$ Derivative Distortion:** Because doping concentration depends on the derivative $\frac{d(1/C^2)}{dV}$, even a small, bias-dependent rise in $D$ will distort the slope of $1/C^2$, creating fictitious "peaks" or "depletion steps" in the calculated carrier profile that are purely instrumental artifacts.

:::


#### Fundamental Physical Limits

*   **The Debye Length Limit ($L_D$):** You cannot profile doping with infinite spatial resolution. Free carriers diffuse slightly into the depletion region, smearing the apparent doping profile over approximately 3 extrinsic Debye lengths:
    $$L_D = \sqrt{\frac{\varepsilon_s k_B T}{q^2 N}}$$
*   **Measurement Frequency:** C-V is typically run at a high frequency ($1\text{ MHz}$). If your semiconductor has deep defect states (traps), these traps cannot respond at $1\text{ MHz}$, meaning you only measure shallow active dopants. At low frequency (quasi-static), both traps and dopants respond, altering the apparent concentration profile.


