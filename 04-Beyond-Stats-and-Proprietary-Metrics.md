# 04. Beyond Stats 2.0 & Proprietary Fan Telemetry

> **Module:** Opportunity Area 3 — Data & Narrative Amplification  
> **Source:** Mediacoach Optical Telemetry & Microsoft Azure ML  
> **Proprietary Metrics:** Momentum Shift Index (MSI™), Pressure Cooker Rating, Crowd Tactical IQ (CTIQ™)  

---

## 1. Transforming Technical Telemetry into Fan Culture

LALIGA holds the most advanced spatial tracking system in world sports. However, raw coordinates and complex expected goals models can be intimidating to mainstream fans. LALIGA PULSE translates high-frequency tracking data into intuitive, debate-sparking metrics that elevate tactical understanding and drive social conversation.

---

### Diagram 16: Momentum Shift Index (MSI™) Algorithmic Logic
```mermaid
flowchart TD
    SpatialCoords["Mediacoach Tracking Data (60s Window)"] --> F1["Territory Control %<br/>(Ball & Player Centroid in Opponent Half)"]
    SpatialCoords --> F2["Pass Completion Velocity<br/>(Forward Passing Rate > 20 km/h)"]
    SpatialCoords --> F3["Defensive Line Regression<br/>(Opponent Backline Dropping > 5m)"]
    SpatialCoords --> F4["Turnovers in Zone 14<br/>(Dangerous Recoveries)"]

    F1 & F2 & F3 & F4 --> MLWeights["Azure ML Multi-Variate Weighting Matrix"]
    MLWeights --> MSIFormula["MSI = (0.35 * Territory) + (0.25 * Velocity) + (0.20 * LineDrop) + (0.20 * Zone14)"]
    MSIFormula --> DynamicGauge["Momentum Shift Index Output (0% to 100%)"]
    DynamicGauge --> Output["RMA Dominance 68% vs FCB Threat 32% (Displayed on Screen)"]
```

---

### Diagram 17: Pressure Cooker Rating Zone Map & Thresholds
```mermaid
flowchart LR
    Z1["Defensive Third<br/>(Zone 1 - 6)"] --> Z2["Midfield Engine<br/>(Zone 7 - 12)"]
    Z2 --> Z3["Zone 14 & Attacking Box<br/>(Zone 13 - 18)"]

    Z1 --> T1["Low Press (&lt;50%):<br/>Opposition maintaining shape"]
    Z2 --> T2["Medium Press (50% - 74%):<br/>Passing lane closure active"]
    Z3 --> T3["High Pressure Cooker (&gt;75%):<br/>Sustained 4+ player trap; high turnover risk"]
```

---

### Diagram 18: Crowd Tactical IQ (CTIQ™) Calibration Curve
```mermaid
xychart-beta
    title "Crowd Tactical IQ vs. Professional Commentator Accuracy"
    x-axis ["Matchday 20", "Matchday 23", "Matchday 26", "Matchday 29", "Matchday 32 (ElClásico)"]
    y-axis "Prediction Accuracy (%)" 40 --> 90
    bar [52, 61, 68, 74, 86]
    line [58, 64, 69, 71, 78]
```
*(Bars: LALIGA PULSE Global Crowd Consensus Accuracy; Line: Linear Broadcast Studio Commentator Prediction Average)*

---

### Diagram 19: Beyond Stats Explanatory AI Narrative Pipeline
```mermaid
flowchart LR
    OptEvent["Optical Event Ingested<br/>(e.g., Goal Scored)"] --> TelemetryDump["Extract Spatial Features<br/>(Passing Velocity, xG Chain, Gap Width)"]
    TelemetryDump --> LLMPrompt["Azure OpenAI GPT-4o Prompt:<br/>Generate 2-sentence tactical explainer for broadcast & mobile"]
    LLMPrompt --> NarrativeCard["AI Explanatory Narrative Card:<br/>'Madrid shifted 68% of attacks to the left half-space, pulling Koundé out of structure.'"]
    NarrativeCard --> Touchpoints["Rendered on LALIGA App & Delivered to Mediapro Commentator In-Ear Monitor"]
```

---

### Diagram 20: 2D Spatial Optical Mesh & Coordinate Processing
```mermaid
flowchart TD
    PitchGrid["Estadio Santiago Bernabéu (105m x 68m Pitch Grid)"]
    
    PitchGrid --> TrackingA["22 Player Coordinates (X, Y, Z at 25 fps)"]
    PitchGrid --> TrackingB["Ball 3D Vector (X, Y, Z, Velocity, Spin)"]

    TrackingA & TrackingB --> Normalizer["Coordinate Normalization Engine (0.0 to 100.0 Grid)"]
    Normalizer --> SvgRenderer["Vector Canvas Component (Pitch.jsx)"]
    SvgRenderer --> FanDisplay["Live Real-Time Player & Ball Movement on Fan Phones"]
```

---
*Next: [05. Extended Experience & Hybrid Stadium Sync](05-Extended-Experience-and-Stadium-Sync)*
