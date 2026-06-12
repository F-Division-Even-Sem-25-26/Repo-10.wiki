# Web Portal Controlled Comb Cleaning Machine

---

## Problem Definition

**Version 1 — Core Function**
Design and develop a semi-automatic comb cleaning machine that removes hair, dust, and oil from combs. The machine should be user-friendly and suitable for household or small-scale use.

**Version 2 — Functions**
The machine shall clean combs by removing hair, dust, oil, and other dirt. It shall include a dry-cleaning process to remove loose particles after cleaning. An indicator system shall show when the cleaning process starts and ends. The machine shall be easy to use and require less manual effort from the user.

**Version 3 — Constraints**
The machine should be able to clean combs with lengths ranging from 9 cm to 20 cm and widths ranging from 2.5 cm to 5 cm. The overall dimensions of the machine should not exceed 1.5 ft × 1.5 ft × 1.5 ft. The total fabrication cost should be limited to ₹2500.

**Final Statement**
Design and develop a semi-automatic comb cleaning machine that removes hair, dust, and oil from combs. The machine shall include a dry-cleaning process and an indicator system for the start and end of the cleaning cycle. It should clean combs of 9–20 cm length and 2.5–5 cm width, fit within 1.5 ft × 1.5 ft × 1.5 ft, and have a fabrication cost of less than ₹2500.

---

## Need Statement

There is a need for a comb cleaning system that removes hair, dust, and oil with minimal user effort. The system should be compact, low-cost, operable via a web portal, and provide clear status feedback through an LED indicator system.

---

## Customer Requirements

- Easy operation
- Remote control via web portal
- Effective hair, dust, and oil removal
- LED-based status indicators
- Compact design (within 1.5 ft cube)
- Low maintenance
- Fabrication cost under ₹2500
- Handles combs of 9–20 cm length and 2.5–5 cm width
- Low power consumption

---

## Engineering Characteristics

| Customer Requirement | Engineering Characteristic |
|---|---|
| Remote operation | ESP32 Wi-Fi web portal control |
| Effective cleaning | Dual counter-rotating brush mechanism |
| Comb traversal | Lead screw driven clamp mechanism |
| Status feedback | RGB LED indicator system (Red / Blue / Green) |
| Size constraint | Compact frame ≤ 1.5 ft × 1.5 ft × 1.5 ft |
| Comb compatibility | Adjustable clamp for 9–20 cm × 2.5–5 cm combs |
| Low power consumption | Efficient DC motor and stepper motor selection |
| Cost constraint | Component selection within ₹2500 budget |

---

## Functions of the Product

1. Hold the comb securely using an adjustable clamp compatible with combs of 9–20 cm length and 2.5–5 cm width.
2. Move the clamp (with comb) linearly forward and backward through the brush zone using a lead screw mechanism.
3. Rotate two counter-rotating cleaning brushes using DC motors to remove hair, dust, and oil from comb teeth.
4. Perform a dry-cleaning pass to remove loose particles remaining on the comb after the brushing stage.
5. Indicate machine status via LEDs — Red for power ON, blinking Blue for cleaning in progress, Green for cleaning complete.
6. Allow remote start, stop, and monitoring of the cleaning cycle through a web portal interface.

---

## Concept Generation & Selection

**Concept 1 — ManualScrub Basic System**
A fully manual comb cleaning device using fixed bristle brushes. The user drags the comb through the brush channel by hand. Simple and low-cost but requires full manual effort and provides no automation or feedback.

**Concept 2 — HydroBrush Wet-Clean System**
A semi-automatic system combining rotating brushes with a water-assisted mechanism. Effective against oil and sticky dirt but adds complexity due to waterproofing requirements, drainage design, and drying steps.

**Concept 3 — UltraClean Sonic System**
An ultrasonic cleaning machine that uses high-frequency vibrations in a liquid medium to dislodge dirt from comb teeth. Highly effective but significantly more expensive and complex to fabricate within the budget.

**Concept 4 — RackDrive Brush System**
A semi-automatic system using a rack and pinion mechanism to move the comb clamp linearly through rotating brushes. Functional but offers less precise and smooth traversal control compared to a lead screw.

**Concept 5 — LeadScrew Web-Portal Cleaning System (Selected)**
A semi-automatic comb cleaning machine featuring an adjustable clamp driven by a lead screw for smooth, controlled linear traversal through dual counter-rotating DC-motor brushes. An ESP32 microcontroller enables web portal-based remote operation. An RGB LED system provides real-time status feedback.

**Why this concept was selected:** The LeadScrew Web-Portal Cleaning System was selected because it provides precise comb traversal, effective dual-brush cleaning, clear LED status feedback, and remote operability — all achievable within the ₹2500 budget and size constraints.

---

## Constraints

- Budget: Total fabrication cost limited to ₹2500
- Machine size: Overall dimensions must not exceed 1.5 ft × 1.5 ft × 1.5 ft
- Comb length: 9 cm to 20 cm
- Comb width: 2.5 cm to 5 cm
- Timeline: 3 months available for fabrication
- Components: Limited to locally available, off-the-shelf parts

---

## Expected Outcome

A Web Portal Controlled Comb Cleaning Machine that enables users to clean combs remotely through a web interface. The machine uses an adjustable clamp driven by a lead screw to pass the comb through dual counter-rotating brushes, removing hair, dust, and oil effectively. An LED indicator system communicates real-time machine status. The system is designed to reduce manual cleaning effort, provide reliable performance within the specified comb size range, and be fabricated within a ₹2500 budget.