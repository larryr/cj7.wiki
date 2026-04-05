# Gear Ratio Calculations and Recommendations

To determine the ideal axle gear ratios for hitting the 80 mph cruising target at 2100-2200 RPM, we use the following calculations based on the variables in [Gear Ratio Attributes](Gear-Ratio-Attributes).

### The Calculation Formula

To find the required **Axle Gear Ratio (G)**, we use this formula:

`RPM = (MPH × Gear Ratio × 336) / Tire Diameter`

If we rearrange this to solve for the **Axle Gear Ratio (G)** while accounting for the **Transmission Ratio (R_t)**:

`G = (RPM × Tire Diameter) / (MPH × 336 × R_t)`

---

### Comparison of Transmission Setups

#### Option 1: T18 4-speed (1:1 Fourth Gear)

Using the targets:
- **RPM:** 2200
- **MPH:** 80
- **Tire Diameter:** 33 inches
- **Transmission Ratio:** 1.0

`G = (2200 × 33) / (80 × 336 × 1.0) ≈ 2.70`

*   **Analysis:** A 2.72 or 3.07 ratio would be required to hit this RPM target at 80 mph. However, these "highway gears" would severely limit off-road crawling and torque when starting from a stop with 33" tires. The T18 without overdrive makes an 80 mph cruise at low RPM very difficult to balance with off-road performance.

#### Option 2: Novak 5-speed (0.75:1 Overdrive Gear)

Using the targets:
- **RPM:** 2200
- **MPH:** 80
- **Tire Diameter:** 33 inches
- **Transmission Ratio:** 0.75

`G = (2200 × 33) / (80 × 336 × 0.75) ≈ 3.60`

*   **Recommendation:** 3.54 or 3.73 axle gears. 
*   **Analysis:** 3.73 gears are an excellent "middle-ground" for 33" tires. 
    - At 80 mph with a 0.75 OD, the RPM would be approximately **2275 RPM**. 
    - At 80 mph with a 0.73 OD (typical for AX15), the RPM would be approximately **2215 RPM**. 
    - This allows for much better low-end torque while easily achieving the highway cruising goal.

---

### Stock Transmission Evaluation (1986 CJ7)

#### Option 3: Stock 4-speed (T-176 / T-4)
- **Ratio (4th Gear):** 1:1
- **Evaluation:** Identical to the T18 for highway cruising. 
- **Impact:** To hit 2200 RPM at 80 mph, you would need **2.73 axle gears**. 
- **Verdict:** Highly discouraged for 33" tires. The Jeep would feel "sluggish" off the line and struggle on any highway incline. The T-4 is also too light-duty for a V8.

#### Option 4: Stock 5-speed (T-5)
- **Ratio (5th Gear):** 0.86:1
- **Evaluation:** 
  - `G = (2200 × 33) / (80 × 336 × 0.86) ≈ 3.14`
- **Impact:** With 3.31 or 3.54 axle gears, you could get close to the target RPM. 
- **Verdict:** A better option than the 4-speeds, but the T-5 is notorious for failing behind V8 torque. It is a "light-duty" unit and not recommended for this build.

### Final Suggestion

For the best balance of off-road capability (low-range crawling) and the 80 mph cruise goal:
1.  **Axle Ratio:** 3.73 or 4.10.
2.  **Transmission:** Novak 5-speed (OD is mandatory for these targets).
3.  **Note:** 4.10 gears with a 0.75 OD would put you at ~2500 RPM at 80 mph, which is slightly above your target but offers superior performance for trails and acceleration.
