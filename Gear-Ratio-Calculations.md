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

### Final Suggestion

For the best balance of off-road capability (low-range crawling) and the 80 mph cruise goal:
1.  **Axle Ratio:** 3.73 or 4.10.
2.  **Transmission:** Novak 5-speed (OD is mandatory for these targets).
3.  **Note:** 4.10 gears with a 0.75 OD would put you at ~2500 RPM at 80 mph, which is slightly above your target but offers superior performance for trails and acceleration.
