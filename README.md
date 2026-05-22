# Grid Stability AI Simulator  
  
Interactive single-area power system frequency dynamics simulator based on the classical swing equation.  
  
Live version:  
https://drackj99.github.io/grid-stability-ai-simulator/  
  
---  
  
## 1. Purpose  
  
This simulator models bulk power system frequency response following a disturbance (e.g., generator outage or load step). It illustrates:  
  
- Rate of Change of Frequency (RoCoF)  
- Impact of system inertia  
- Primary frequency control (droop)  
- Damping effects  
- Frequency nadir behavior  
  
The model corresponds to the standard single-area aggregated swing equation used in power system stability theory.  
  
---  
  
## 2. Governing Equations  
  
We model the bulk system as a single equivalent synchronous machine with inertia constant H.  
  
### 2.1 Swing Equation (Angular Frequency Form)  
  
2H dω/dt = Pm − Pe − D(ω − ω₀)  
  
Where:  
  
H — inertia constant [s]    
ω — electrical angular frequency [rad/s]    
ω₀ — nominal angular frequency    
Pm — mechanical input power [p.u.]    
Pe — electrical output power [p.u.]    
D — load damping coefficient    
  
---  
  
### 2.2 Frequency Form  
  
Using f = ω / (2π), the equation becomes:  
  
(2H / f₀) df/dt = ΔP − D Δf  
  
Where:  
  
f₀ — nominal system frequency (50 Hz or 60 Hz)    
Δf = f − f₀    
ΔP = Pm − Pe    
  
---  
  
### 2.3 Initial RoCoF  
  
Immediately after a disturbance (neglecting damping):  
  
df/dt |(t=0) = (f₀ / 2H) ΔP  
  
This shows:  
  
- RoCoF is proportional to disturbance size    
- RoCoF is inversely proportional to inertia    
  
---  
  
## 3. Primary Frequency Control (Droop)  
  
Primary control is modeled via linear droop:  
  
ΔPm = −(1/R) Δf  
  
Where:  
  
R — droop coefficient  
  
This provides stabilizing feedback that limits steady-state frequency deviation.  
  
---  
  
## 4. Assumptions  
  
This is a reduced-order aggregated model with:  
  
- Single-area approximation    
- Lumped inertia    
- Linear damping    
- Linear droop control    
- No network dynamics    
- No voltage dynamics    
- No governor delay    
- No secondary (AGC) control    
  
The simulator captures primary frequency response on a seconds timescale.  
  
---  
  
## 5. Typical Parameter Ranges  
  
H: 2–6 s (lower in renewable-dominated systems)    
D: 0–2 (load-frequency sensitivity)    
R: 2–5% droop    
f₀: 50 Hz (EU) or 60 Hz (US)  
  
---  
  
## 6. Physical Interpretation  
  
- High inertia → slower RoCoF → improved short-term stability    
- Low inertia → steep RoCoF → higher risk of protection trips    
- Strong droop → reduced steady-state frequency deviation    
- Damping reduces oscillatory behavior    
  
Low-inertia grids with high inverter penetration are particularly sensitive to large disturbances.  
  
---  
  
## 7. Scientific Context  
  
Declining synchronous generation reduces rotational inertia, increasing:  
  
- RoCoF    
- Risk of under-frequency load shedding    
- Protection maloperation    
  
Synthetic inertia and grid-forming inverters attempt to replicate the stabilizing term:  
  
2H dω/dt  
  
without physical rotating mass.  
  
---  
  
## 8. References  
  
1. Kundur, P.    
   Power System Stability and Control. McGraw-Hill, 1994.  
  
2. Machowski, J., Bialek, J., Bumby, J.    
   Power System Dynamics: Stability and Control, 3rd ed., Wiley, 2020.  
  
3. Ulbig, A., Borsche, T., Andersson, G.    
   “Impact of Low Rotational Inertia on Power System Stability and Operation.”    
   IEEE Transactions on Power Systems, 29(2), 2014.    
   https://doi.org/10.1109/TPWRS.2013.2266377  
  
4. ENTSO-E    
   Frequency Stability Evaluation Criteria for the Synchronous Zone of Continental Europe, 2016–2023 technical reports.  
  
---  
  
## 9. Limitations  
  
This simulator does not include:  
  
- Multi-area oscillations    
- Detailed turbine-governor dynamics    
- Voltage stability    
- Protection system modeling    
- Converter-interfaced generation control laws    
- Stochastic disturbances    
  
It is intended as an educational and conceptual physics tool.  
