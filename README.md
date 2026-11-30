# Hydraulic Brake System Calculator

An interactive automotive braking system calculator that analyses hydraulic pressure, caliper force, braking torque, tyre grip, brake balance, and stopping distance. Includes adjustable vehicle parameters, sensitivity analysis, and CSV export.

**Live demo:** https://sau-sudo.github.io/Hydraulic-Brake-System-Calculator/

## Features
- Hydraulic pressure and caliper force
- Braking torque and tyre grip
- Brake balance (front/rear)
- Stopping distance
- Adjustable vehicle parameters
- Sensitivity analysis
- CSV export

## How to use
Open the live demo, enter your vehicle parameters, and read the results. No installation needed.

## Built with
HTML, CSS, JavaScript
<img width="1917" height="1078" alt="Screenshot 2026-12-01 001606" src="https://github.com/user-attachments/assets/f7b14439-a116-42a2-90d2-c10414b0b4ee" />

## Engineering Principles, Formulas & Assumptions

The calculator models the braking process through the following sequence:

**Driver Input → Pedal Mechanism → Master Cylinder → Hydraulic Pressure → Caliper Force → Braking Torque → Tyre-Road Interaction → Vehicle Deceleration**

### 1. Pedal Force and Master Cylinder Pressure

The force transmitted to the master cylinder is calculated as:

$$
F_{mc}=F_d \times i_p \times \eta_p \times G_b
$$

Where:
- $F_d$ = Driver pedal force (N)
- $i_p$ = Pedal ratio
- $\eta_p$ = Pedal efficiency
- $G_b$ = Brake booster gain

Master cylinder piston area:

$$
A_{mc}=\frac{\pi d_{mc}^2}{4}
$$

Hydraulic line pressure:

$$
P=\frac{F_{mc}-F_s}{A_{mc}}
$$

Where $F_s$ represents spring and seal drag.

Rear hydraulic pressure is determined using:

$$
P_r=P_f \times k_r
$$

### 2. Caliper Piston Force

Caliper piston area:

$$
A_p=\frac{\pi d_p^2}{4}
$$

Force per pad:

$$
N=n \times P \times A_p \times \eta_{cal}
$$

Where:
- $n$ = Number of pistons (total for floating calipers or per side for fixed calipers)
- $P$ = Hydraulic pressure
- $A_p$ = Piston area
- $\eta_{cal}$ = Caliper efficiency

For fixed calipers, the total piston force accounts for pistons on both sides.

### 3. Braking Torque and Wheel Force

Braking torque per wheel:

$$
T=2\mu_{pad}Nr_{eff}
$$

Where:
- $\mu_{pad}$ = Pad-to-disc friction coefficient
- $N$ = Normal force per pad
- $r_{eff}$ = Effective friction radius

Tangential braking force at the tyre:

$$
F_w=\frac{T}{r_{dyn}}
$$

Total axle braking capacity:

$$
F_{axle}=2F_w
$$

### 4. Dynamic Axle Load and Weight Transfer

Wheelbase:

$$
L=a+b
$$

Static front axle load:

$$
F_{zf,0}=\frac{mgb}{L}
$$

Static rear axle load:

$$
F_{zr,0}=\frac{mga}{L}
$$

Longitudinal load transfer during braking:

$$
\Delta F_z=\frac{mah}{L}
$$

Dynamic axle loads:

$$
F_{zf}=F_{zf,0}+\Delta F_z
$$

$$
F_{zr}=F_{zr,0}-\Delta F_z
$$

The calculator iteratively solves deceleration and axle loads because load transfer depends on deceleration itself.

### 5. Tyre-Road Grip Limitation

The maximum braking force available at each axle is limited by tyre-road adhesion:

$$
F_{grip}=\mu_t F_z
$$

Actual braking force:

$$
F_x=\min(F_{brake},\mu_t F_z)
$$

Vehicle deceleration:

$$
a_x=\frac{F_{xf}+F_{xr}}{m}
$$

Where $\mu_t$ is the tyre-road friction coefficient.

### 6. Brake Balance

Actual front brake contribution:

$$
\beta_f=\frac{F_{bf}}{F_{bf}+F_{br}}
$$

Ideal front brake contribution under the model:

$$
\beta_{ideal}=\frac{b+\mu_t h}{L}
$$

Comparing these values helps identify whether the front or rear axle is more likely to reach its grip limit first.

### 7. Stopping Distance

Initial velocity conversion:

$$
v_0=\frac{V}{3.6}
$$

Total stopping distance:

$$
S=v_0t_r+\frac{v_0^2}{2a_x}
+\frac{v_0t_b}{2}-\frac{a_xt_b^2}{24}
$$

Where:
- $t_r$ = Driver reaction time
- $t_b$ = Brake force build-up time
- $a_x$ = Calculated vehicle deceleration

The build-up correction assumes a linear increase in braking deceleration from zero to its final value.

### 8. Hydraulic Fluid Displacement and Pedal Travel

Master cylinder fluid displacement:

$$
V_f=A_{mc}\times s_{mc}
$$

Estimated pedal travel:

$$
S_p=s_{mc}\times i_p
$$

Where $s_{mc}$ is the master cylinder stroke.

### Engineering Assumptions and Limitations

The calculator uses the following assumptions:

- The vehicle travels on a level road.
- Tyre-road friction coefficient remains constant during braking.
- Brake pad friction coefficient is constant.
- Hydraulic fluid and caliper components are treated as rigid.
- Brake fade and temperature-dependent friction changes are neglected.
- Aerodynamic drag and rolling resistance are neglected.
- Suspension compliance and detailed vehicle pitch dynamics are not modelled.
- ABS intervention and individual wheel braking control are not included.
- Vehicle presets represent assumed typical values, not measured vehicle data.
- Brake build-up is approximated as a linear increase in deceleration.

**Model Validation:** The calculator includes built-in numerical self-tests for hydraulic pressure, braking torque, tyre grip limits, and stopping-distance calculations.

**Important:** Results are analytical estimates intended for educational and preliminary engineering analysis. They are not experimentally validated and should not be used as the sole basis for designing or certifying an actual vehicle braking system.

## License
MIT
