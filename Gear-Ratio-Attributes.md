# Gear Ratio Calculation Attributes

To determine the ideal axle gear ratios for the 1986 Jeep CJ-7 build, the following variables from the [CJ7 Build Spec](CJ7-Build-Spec.md) are used:

### 1. Target Cruising Speed (V)
*   **Defined Value:** 80 mph.
*   **Impact:** This is the primary performance goal. The final drive ratio must allow the engine to sustain this speed without over-revving or "lugging" (running below the power band).

### 2. Target Engine RPM (N)
*   **Defined Value:** 2100–2200 RPM.
*   **Impact:** This is your "sweet spot" for the AMC 304 V8. 
    *   **Verification:** Technical analysis and enthusiast data confirm that 2100–2200 RPM is an optimal cruising range. Factory torque for the 304 typically peaks between **2000 and 2500 RPM** (e.g., 1976 models peak at 2200 RPM). Cruising near the torque peak ensures the engine has sufficient mechanical advantage to maintain speed on highway grades without downshifting.
    *   **EFI Stability:** Since you are using a **Holley Sniper EFI**, this RPM range provides high manifold vacuum and stable data signals for the ECU, which typically enables its "closed loop" learning and cruise timing maps most effectively above 2000 RPM.
    *   **Safety & Longevity:** The AMC 304 is mechanically capable of sustained 3000+ RPM. Running at 2100–2200 RPM significantly reduces friction, heat, and internal wear compared to stock gearing (which often ran 3000+ RPM at 65 mph), making it very safe for long-distance travel.

### 3. Tire Diameter (D)
*   **Defined Value:** 33 inches.
*   **Impact:** Larger tires act like a "taller" gear, increasing top speed but reducing mechanical advantage (torque). The axle gear ratio must "correct" for this 33-inch diameter.

### 4. Transmission Overdrive Ratio (R_t)
*   **Defined Values:** 
    *   **T18 4-speed:** 1:1 ratio in 4th gear (No overdrive).
    *   **Novak 5-speed:** Typically 0.70:1 to 0.80:1 (Overdrive).
*   **Impact:** This is the most critical variable. 
    *   With a **T18**, the engine RPM is tied directly to the axle ratio at highway speeds. 
    *   With a **5-speed**, the overdrive allows for "shorter" (numerically higher) axle gears for better off-road crawling while keeping highway RPMs low.

### 5. Transfer Case High-Range Ratio
*   **Defined Value:** Dana 300 (1:1 in High Range).
*   **Impact:** Since the vehicle will be in 2WD or 4WD High on the highway, this acts as a neutral multiplier (1.0).
