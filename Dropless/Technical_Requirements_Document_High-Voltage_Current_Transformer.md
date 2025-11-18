Technical Requirements Document: High-Voltage Current Transformer
Application: Electrostatic particle repulsion system
Function: Current-to-voltage transformation with energy transfer to capacitive load
Date: 2025-11-18
________________________________________
1. ELECTRICAL SPECIFICATIONS
1.1 Primary Side
•	Turns: N1 = 1-2 turns (to be optimized)
•	Current waveform: Piecewise triangular pulse 
o	Rise time: t_rise = 800 µs to peak
o	Peak current: I_pk = 1750 A
o	Decay time: t_decay ≈ 2000 µs (total pulse width 2.4-2.8 ms)
•	Source: 2 mF capacitor bank, V_initial = 200 V (40 J stored energy)
•	Series inductance: L_primary = 3-5 µH
•	Circuit resistance: R_total ≤ 1 Ω
•	Repetition rate: f_rep = 125 Hz (8 ms period)
•	Primary voltage during pulse: ~30 V (capacitor discharge under load)
1.2 Secondary Side
•	Turns: N2 ≥ 50 turns (to be optimized for 3-3.5 kV output)
•	Output voltage: V_out = 3.0-3.5 kV DC
•	Output polarity: Positive
•	Load: Bridge rectifier → capacitive load 
o	C_load = 0.11 µF (three 12 kV capacitors in series: 0.33 µF total / 3 = 0.11 µF)
o	Discharge resistor: R_discharge = 200 kΩ (in series with load)
o	Continuous drain current: I_drain ≈ 15 µA @ 3 kV
•	Charging requirement: Capacitor charged to 3-3.5 kV within single pulse
•	Energy per pulse: E_secondary = 0.5 × 0.11 µF × (3.5 kV)² = 0.67 J
1.3 Protection
•	Overvoltage protection: Varistor 4-6 kV across secondary output
•	Rectifier: Full-wave bridge (4 diodes, V_rrm ≥ 6 kV, I_F ≥ 100 mA peak)
1.4 Waveforms of primary voltage and current
 
________________________________________
2. MAGNETIC DESIGN REQUIREMENTS
2.1 Core Selection Criteria
•	Volt-second capability: Must handle primary V×t without saturation 
o	Estimated V×t ≈ 20-30 mV·s (based on L_primary × di/dt during rise time)
o	Core requirement: N1 × A_e × B_max ≥ 30 mV·s
o	With B_max = 0.3 T (safe operating point): A_e × N₁ ≥ 100 mm²·turns
•	Coupling coefficient: k ≥ 0.95 (minimize leakage for voltage transformation)
•	Core loss: Secondary consideration (low duty cycle: 2.8ms/8ms = 35%) 
o	Average flux swing frequency ≈ 125 Hz (fundamental)
o	Core loss evaluation required for ferrite vs. laminated comparison
•	Saturation margin: B_peak < 0.8 × B_sat (at operating temperature)
2.2 Winding Requirements
•	Primary winding: 
o	N1 = 1 or 2 turns (optimization parameter)
o	Wire gauge: Must handle I_pk = 1750 A
o	Current density: J ≤ 5 A/mm² for pulsed operation
o	Required copper area: A_cu,primary ≥ 350 mm² per turn
o	Practical: Copper busbar or multiple parallel conductors
•	Secondary winding: 
o	N2 ≥ 50 turns (to be calculated for exact voltage)
o	Wire gauge: I_peak,secondary = I_pk × (N1/N2) 
	Example: N₁=2, N₂=50 → I_sec,pk = 1750 × (2/50) = 70 A peak
o	Insulation class: ≥ 5 kV (voltage working + test margin)
o	High-voltage construction: Layer insulation, creepage/clearance per IEC 61558
•	Insulation: 
o	Primary-to-secondary: ≥ 5 kV rating
o	Turn-to-turn (secondary): ≥ 500 V between layers
o	Bobbin material: High-voltage grade (PBT, nylon with barriers)
________________________________________
3. THERMAL REQUIREMENTS
3.1 Operating Conditions
•	Cooling method: Natural convection (no forced air)
•	Ambient temperature: T_amb = 25°C (assumed standard; specify if different)
•	Duty cycle: D = 2.8 ms / 8 ms = 35%
•	Average power dissipation: To be calculated from: 
o	Core losses: P_core,avg = P_core,pulse × duty_cycle
o	Copper losses: P_copper,avg = I_rms² × R_dc × duty_cycle_factor
o	Target: ΔT_rise < 60°C (T_core < 85°C, T_winding < 85°C)
3.2 Thermal Margin
•	Core temperature limit: T_max,core ≤ 100°C (ferrite grade dependent)
•	Winding temperature limit: T_max,winding ≤ 120°C (insulation class B minimum)
________________________________________
4. MECHANICAL / PHYSICAL CONSTRAINTS
4.1 Size and Mounting
•	Physical constraints: None specified (optimize for electrical performance)
•	Mounting: Standard through-hole or surface mount bobbin
•	Terminals: High-current primary (screw terminals or PCB pads for busbars), high-voltage secondary (flying leads or barrier terminals)
4.2 Environmental
•	Operating environment: Indoor, no vibration/shock specified
•	Humidity: Standard industrial (non-condensing)
________________________________________
5. PERFORMANCE TARGETS
5.1 Energy Transfer Efficiency
•	Primary energy available: E_cap = 40 J per pulse
•	Secondary energy required: E_load = 0.67 J per pulse
•	Theoretical efficiency floor: η_min = E_load / E_cap = 1.7%
•	Practical target: Minimize losses (core + copper + rectifier) to achieve reliable 3-3.5 kV output
5.2 Voltage Regulation
•	Output voltage tolerance: 3.0-3.5 kV (±8% acceptable)
•	Voltage droop during 8 ms period: 
o	V_droop = I_drain × Δt / C_load = 15 µA × 8 ms / 0.11 µF ≈ 1.1 V (negligible)
________________________________________
6. DESIGN OPTIMIZATION OBJECTIVES
6.1 Primary Objectives (ranked)
1.	Achieve 3-3.5 kV output voltage with single pulse charging
2.	Prevent core saturation (B_peak < B_sat with margin)
3.	Maintain high coupling (k > 0.95) for efficient voltage transformation
4.	Thermal stability under natural convection at 125 Hz repetition
6.2 Secondary Objectives
•	Minimize component cost (use commercially available cores)
•	Maximize reliability (derating, thermal margin)
•	Ease of manufacturing (standard bobbin, wire gauges)
________________________________________
7. DESIGN DELIVERABLES REQUIRED
1.	Core selection with justification: 
o	Compare ferrite vs. laminated steel cores
o	Calculate A_e, A_w, saturation margin, core loss
o	Recommend specific core part number (commercial availability)
2.	Turns ratio optimization: 
o	Calculate N1 and N2 for target V_out = 3-3.5 kV
o	Verify volt-second product: V_primary × t_pulse ≤ N₁ × A_e × B_max
3.	Winding design: 
o	Primary: Conductor type (busbar/Litz), cross-sectional area
o	Secondary: Wire gauge (AWG), number of layers, insulation scheme
4.	Loss budget: 
o	Core losses (Steinmetz equation for triangular flux waveform)
o	Copper losses (I_rms calculation for piecewise triangular current)
o	Rectifier losses (forward voltage drop)
o	Total dissipation vs. thermal limit
5.	Expected secondary voltage waveform: 
o	Peak voltage during pulse
o	Capacitor charging curve (V_cap vs. time)
o	Steady-state voltage with 200 kΩ discharge
6.	Validation: 
o	Saturation check: B_peak vs. B_sat at worst-case (high temp)
o	Thermal check: ΔT_rise vs. limits under natural convection
o	Insulation check: Creepage/clearance per IEC 61558
________________________________________
8. ASSUMPTIONS & NOTES
8.1 Stated Assumptions
•	Primary inductance: L_primary = 4 µH (midpoint of 3-5 µH range)
•	Ambient temperature: T_amb = 25°C
•	Primary voltage during pulse: V_primary,avg ≈ 30 V (per observation)
•	Current profile: Triangular approximation (800 µs rise, 2000 µs decay)
8.2 Design Notes
•	Current transformer classification: This operates as energy-transfer CT, not traditional current-sensing CT
•	Single-pulse charging: Unlike continuous operation, energy accumulates in C_load over pulse duration
•	Low average power: Despite 1750 A peak, 35% duty cycle and short pulse width result in manageable average losses
•	High-voltage insulation critical: Secondary winding construction must meet 5 kV+ working voltage requirements
________________________________________
9. SUCCESS CRITERIA
Design is acceptable if:
•	✓ Output voltage: 3.0 ≤ V_out ≤ 3.5 kV after single pulse
•	✓ Core saturation margin: B_peak ≤ 0.8 × B_sat
•	✓ Thermal margin: T_core, T_winding < limits with ≥15°C margin
•	✓ Coupling coefficient: k ≥ 0.95 (minimal leakage)
•	✓ Commercial availability: Core and wire obtainable from standard suppliers
•	✓ Manufacturing feasibility: Winding fits in available bobbin window
________________________________________
END OF TECHNICAL REQUIREMENTS
