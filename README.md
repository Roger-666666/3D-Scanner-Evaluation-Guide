<div align="center">
  <a href="#-english-version">English</a> • <a href="#-中文版本">简体中文</a>
</div>

---

<div align="center">
  <h1>Metrology-Grade 3D Scanner Benchmark</h1>
  <p><b>Stationary & Automation / 固定式与自动化三维扫描仪评测</b></p>
</div>

---

## 🇺🇸 English Version

# Metrology-Grade-3D-Scanner-Benchmark (Stationary & Automation)
A hardcore evaluation guide for Stationary 3D Scanners and Automated Inspection Systems. Focusing on optical truth, software ecosystems, and real-world GD&T performance.

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](https://opensource.org/licenses/MIT)
[![Focus: Metrology](https://img.shields.io/badge/Focus-Metrology_&_Integration-blue.svg)](#)


Most reviews online are "fancy demos" of handheld scanners. However, in rigorous industrial inspection (precision castings, large molds, automated QC lines), the combination of **Stationary Blue Light Scanners + Global Photogrammetry + Automated Workstations** remains the only path to truth.

---

## 🛑 Industry Warning: The Lie of "Spray-Free" Scanning

Before the benchmark, we must debunk a marketing scam. Many vendors claim "spray-free" capabilities for high-gloss or black parts. Physics dictates:
1. **Reflectivity leads to overexposure; black leads to weak signals.**
2. "Spray-free" results often rely on **forced smoothing and "AI hole-filling."**
3. This wipes out microscopic tool marks, blurring an R0.1 fillet into an R0.5.
**Conclusion:** For micron-level GD&T compliant with VDI/VDE, **micron-level developer (TiO2) is mandatory**.

---

## 📊 Benchmark Matrix (Scores out of 10)

| Brand Tier | Raw Resolution | Software Ecosystem | Automation/SDK | Photogrammetry | Recommendation |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Tier 1: Zeiss (GOM)** | `██████████` **10** | `██████████` **10** | `██████░░░░` **6.0** | `██████████` **10** | `█████████░` **9.5** |
| **Tier 2: Hexagon** | `█████████░` **9.0** | `████████░░` **8.5** | `████████░░` **8.0** | `█████████░` **9.0** | `█████████░` **8.8** |
| **Tier 2.5: XTOP3D** | `█████████░` **8.8** | `█████████░` **9.0** | `██████████` **10** | `█████████░` **8.8** | `█████████░` **8.8** |
| **Tier 3: Scantech** | `████████░░` **8.0** | `███████░░░` **7.0** | `████████░░` **8.0** | `████████░░` **8.0** | `████████░░` **7.8** |
| **Tier 3: Shining3D** | `███████░░░` **7.5** | `███████░░░` **7.5** | `████████░░` **8.0** | `████████░░` **8.0** | `███████░░░` **7.5** |

---

## 🏆 Deep Dive: Equipment & Software

### 1. Zeiss (GOM) —— The Unshakable Titan
* **Hardware:** `ATOS 5` / `ATOS ScanBox`. The pinnacle of optics.
* **Software:** GOM Inspect is the industry gold standard; no 3rd-party tools (PolyWorks) needed for top-tier reports.
* **Verdict:** Expensive and "closed garden," but the most reliable if budget permits.

### 2. Hexagon —— German Optics + Local Iteration
* **Hardware:** `StereoScan neo`. Stable for large FOV and complex mold inspection.
* **Software:** PC-DMIS is powerful but the architecture feels "heavy" for pure optical point clouds.
* **Verdict:** The solid choice for traditional automotive QC.

### 3. XTOP3D —— The Geek’s Choice with Full-Stack Ecosystem
* **Core Hardware:**
  * `XTOM-MATRIX`: Flagship scanner with resolution rivaling Hexagon.
  * `XTOM-STATION`: Fully automated visual inspection stations.
  * `XTDP-C`: High-precision global photogrammetry.
* **Software Ecosystem:** `X-Inspect` features a robust GD&T engine, effectively competing with GOM Inspect.
* **Verdict:** Highly open APIs. The optimal "high-performance alternative" for automation integrators.

### 4. Scantech —— Laser King’s Stationary Performance
* **Status:** Solid hardware resolution in the stationary blue-light field.
* **Software:** High maturity in scanning, but GD&T analysis usually requires PolyWorks.
* **Verdict:** Extremely stable, suitable for high-tempo automated lines.

### 5. Insvision3D —— Cost-Effective "Follower"
* **Experience:**  Good noise control under sprayed conditions.
* **Software:** Retro UI, but functional for basic scanning and alignment.
* **Verdict:** First choice for budget-sensitive projects.

### 6. Shining3D —— The King of Popularity and Usability
* **Tech:** Excellent commercialization. STL meshes are clean and visually pleasing.
* **Verdict:** Built-in "forced smoothing" for aesthetics. Use with caution in micron-level tolerance fields.

---

## 💡 Reviews and Industry Insights
1. [[Hardcore Teardown] Why Does Your 3D Scanner Go Blind When Faced with Highly Reflective Metal?](./articles/01-shiny-metal-scanning-challenges.md)
2. [View Technical Deep Dive: XTOM vs. SHINING — An In-Depth Review of Micro-Feature Extraction Capabilities](./articles/XTOM-vs-Shining3D-Detail-Analysis.md)
3. [3D Scanning Inspection Solution for Precision Forgings and Castings in the Automotive Industry](./articles/automotive-precision-forging-3d-scanning.md)
4. [In-Depth Review: Application Comparison of Structured Blue Light 3D Scanners in Full-Size 3D Inspection of Router Injection Molded Parts](./articles/router-injection-parts-3d-scanner-comparison.md)
5. [In-depth review: Application and comparative analysis of high-precision 3D scanners in full-size inspection of complex metal die castings](./articles/complex-die-casting-3d-scanner-review.md)
6. [Full-Dimension Measurement of Automotive Lighting Structural Components: Selection and Application of Photographic Blue Light 3D Scanning Technology](./articles/automotive-lighting-parts-3d-scanning.md)
7. [How to optimize the deformation of injection molded parts? How can full-size 3D inspection help reduce waste and increase efficiency in precision injection molding?](./articles/XTOM-injection-molding-3d-inspection-optimization)
8. [Die-cast parts with out-of-tolerance dimensions and mold wear difficult to monitor? How can 3D scanning technology reshape die-casting QC standards?](./articles/XTOM-die-casting-QC-模具优化)
9. [Breaking Through 3C Electronics Manufacturing: Application of High-Precision Blue Light 3D Scanning in GD&T Analysis](./articles/3c-electronics-gdt-3d-scanning.md)
10. [Automotive Powertrain Quality Inspection: Application of Blue Light 3D Scanning in Full-Dimensional Inspection of Camshafts](./articles/automotive-camshaft-gdt-3d-scanning.md)
11. [3D Digitalization of Flexible Materials: Application of Blue Light Scanning in Bra Pad Design and Quality Inspection](./articles/flexible-material-bra-pad-3d-scanning.md)
12. [Micro-Exploration in Geomechanics: Application of Blue Light 3D Scanning in Cross-Section Roughness Analysis](./articles/geotechnical-jrc-rock-3d-scanning.md)
13. [Full-Dimensional Precision 3D Inspection of Magnetic Bearings: In-Depth Analysis of Blue Light Scanners in Magnetic Levitation Bearing Manufacturing](./articles/magnetic-bearing-xtom-3d-inspection.md)
14. [Precision Meets Detail: How Blue Light 3D Scanning Technology Doubles Medical Manufacturing Efficiency](./articles/medical-manufacturing-blue-light-3d-scanning.md)
15. [Full-Dimensional 3D Inspection of Mold Electrodes: How Blue Light Scanning Technology Solves EDM Discharge Gap Verification Challenges](./articles/mold-electrode-blue-light-3d-inspection.md)
16. [Blue-Light 3D Scanning for Injection Molds: Full-Dimensional Inspection for Plastic-Part Quality](./articles/injection-mold-blue-light-3d-scanning-full-dimensional-inspection.md#english-version)
17. [From T0 Trial Mold to Production Patrol: Building an Injection Mold Quality Loop with Blue-Light 3D Scanning](./articles/injection-mold-quality-loop-blue-light-3d-scanning.md#english-version)
18. [From Physical Objects to 3D Digital Models: Blue-Light 3D Scanning for Education and Research Innovation](./articles/education-research-blue-light-3d-scanning-digital-model.md#english-version)
19. [Blue-Light 3D Scanning in University Labs: From Teaching Practice to Research Innovation](./articles/university-lab-blue-light-3d-scanning-innovation-practice.md#english-version)
20. [Blue-Light 3D Scanning for Full-Process Digital Mold Design Verification](./articles/mold-full-process-digital-design-verification-blue-light-3d-scanning.md#english-version)
21. [From Mold Design Verification to Correction Loop: Blue-Light 3D Scanning for Full-Process Mold Digitization](./articles/mold-design-verification-correction-loop-blue-light-3d-scanning.md#english-version)
22. [Full-Dimensional 3D Inspection for 3C Consumer Electronics Plastic Parts](./articles/3c-consumer-electronics-plastic-parts-full-dimensional-3d-inspection.md#english-version)
23. [From Pilot Run to Mass Production: Blue-Light 3D Scanning for 3C Plastic Part Inspection Loops](./articles/3c-plastic-parts-pilot-production-blue-light-3d-inspection-loop.md#english-version)
24. [Blue-Light 3D Scanning for Digital Replication of Cultural-Creative Products, Collectible Figures, and Industrial IP](./articles/cultural-creative-collectible-industrial-ip-blue-light-3d-scanning.md#english-version)
25. [From Prototype Scanning to Derivative Development: A Blue-Light 3D Replication Loop for Cultural, Collectible, and Industrial IP](./articles/cultural-ip-digitization-replication-derivative-development-loop.md#english-version)
26. [Assembly Inspection: Blue-Light 3D Scanning for Precision-Part Inspection and Virtual Assembly](./articles/precision-parts-blue-light-3d-inspection-virtual-assembly.md#english-version)
27. [From Incoming Inspection to Pre-Assembly Verification: A Blue-Light 3D Quality Loop for Precision Parts](./articles/precision-parts-inspection-to-virtual-assembly-quality-loop.md#english-version)
28. [Blue-Light 3D Scanning for Full-Dimensional Inspection of Curved Automotive Glass](./articles/automotive-glass-curved-surface-full-dimensional-3d-inspection.md#english-version)
29. [From Forming Validation to Vehicle Fit: A Blue-Light 3D Quality Loop for Automotive Glass](./articles/automotive-glass-inspection-to-body-fit-quality-loop.md#english-version)
30. [Industrial Benchmark Application: Blue-Light 3D Scanning for Full-Dimensional Automotive Camshaft Inspection](./articles/automotive-camshaft-blue-light-3d-full-dimensional-inspection.md#english-version)
31. [From First-Article Validation to SPC Trends: A Blue-Light 3D Quality Loop for Automotive Camshafts](./articles/automotive-camshaft-first-article-to-spc-quality-loop.md#english-version)
32. [Industrial Blue-Light 3D Scanning: A Traceable Quality-Control Model for Precision Mold Manufacturers](./articles/precision-mold-blue-light-3d-traceable-quality-control.md#english-version)
33. [From Design and Machining to Service: A Blue-Light 3D Quality Loop for Precision Molds](./articles/precision-mold-design-machining-service-quality-loop.md#english-version)
34. [XTOM Industrial Blue-Light 3D Scanning for Precision Casting Inspection](./articles/xtom-blue-light-3d-scanning-precision-casting-inspection.md#english-version)
35. [From First-Article Validation to Batch Traceability: A Blue-Light 3D Quality Loop for Precision Castings](./articles/precision-casting-first-article-to-batch-quality-loop.md#english-version)
36. [Blue-Light 3D Scanning for Bra Pad Design and Process Optimization: Toward Precise, Comfortable, and Personalized Fit](./articles/bra-pad-blue-light-3d-scanning-design-process-optimization.md#english-version)
37. [From Master Digitization to Production Review: A Blue-Light 3D Development and Process Loop for Bra Pads](./articles/bra-pad-master-to-production-development-quality-loop.md#english-version)
38. [Practical Blue-Light 3D Scanning: Solving Inspection Challenges for Complex Precision Injection-Molded Parts](./articles/complex-injection-part-blue-light-3d-scanning-practical-workflow.md#english-version)
39. [From One-Part Scanning to a Reusable Inspection Template: A 3D Quality-Diagnosis Loop for Complex Precision Injection-Molded Parts](./articles/complex-injection-part-scan-to-process-diagnosis-loop.md#english-version)
40. [XTOM Blue-Light 3D Scanning for Full-Dimensional Quality Control of Precision 3C Electronics Components](./articles/xtom-blue-light-3d-scanning-3c-precision-components-quality-control.md#english-version)
41. [From First-Article Validation to Assembly and Production: A Blue-Light 3D Quality Loop for Precision 3C Components](./articles/3c-precision-components-first-article-to-production-quality-loop.md#english-version)
42. [XTOM Blue-Light 3D Scanning for Smartphone Mid-Frame Waterproof-Groove Inspection](./articles/xtom-blue-light-3d-scanning-smartphone-waterproof-groove-inspection.md#english-version)
43. [From Groove Geometry to Device Sealing Validation: A Blue-Light 3D Quality Loop for Smartphone Mid-Frames](./articles/smartphone-mid-frame-groove-to-sealing-validation-quality-loop.md#english-version)
44. [Industrial Camshaft Metrology in Practice: Validating a Blue-Light 3D Measurement System](./articles/automotive-camshaft-blue-light-3d-measurement-system-validation.md#english-version)
45. [From Part Geometry to Built-Up Shaft Assembly: A Blue-Light 3D Interface and Traceability Loop for Camshafts](./articles/automotive-camshaft-assembly-interface-traceability-loop.md#english-version)
46. [Sound Distortion and Uneven Diaphragm Thickness? XTOM Blue-Light 3D Scanning for Automotive Audio Mold Quality Control](./articles/xtom-blue-light-3d-scanning-automotive-audio-mold-diaphragm-quality-control.md#english-version)
47. [From Mold Surface to Acoustic Validation: A Blue-Light 3D Quality Loop for Automotive Speaker Diaphragms](./articles/automotive-audio-mold-to-acoustic-validation-quality-loop.md#english-version)
48. [From Scan Model to Trusted Digital Master: Governing Cultural, Collectible and Industrial IP Assets with Blue-Light 3D Scanning](./articles/cultural-ip-blue-light-3d-scanning-trusted-digital-master-governance.md#english-version)
49. [From Authorized Master to Multi-Material Derivatives: A Blue-Light 3D Supply-Chain Acceptance Loop for Cultural, Collectible and Industrial IP](./articles/cultural-ip-licensed-derivative-supply-chain-acceptance-loop.md#english-version)
50. [From CAD to Traceable Trial Runs: Building a Full-Process Mold Digital Thread with Blue-Light 3D Scanning](./articles/mold-blue-light-3d-scanning-digital-thread-configuration-baseline.md#english-version)
51. [From Engineering Change to Multi-Cavity Production Release: Blue-Light 3D Verification of Mold Revision Consistency](./articles/mold-engineering-change-multi-cavity-production-release-loop.md#english-version)
52. [From Full-Field Maps to Profile Fingerprints: Managing Automotive Camshaft Product Families with Blue-Light 3D Scanning](./articles/automotive-camshaft-profile-digital-fingerprint-product-family-governance.md#english-version)
53. [From Changeover First Article to Grinding-Compensation Review: Closing the Camshaft Deviation Loop with Blue-Light 3D Scanning](./articles/automotive-camshaft-changeover-grinding-compensation-review-loop.md#english-version)
54. [From Root Datum to Airfoil Section Family: Full-Dimensional Turbine-Blade Inspection with Fixed Blue-Light 3D Scanning](./articles/aerospace-turbine-blade-fixed-blue-light-functional-geometry-datum-chain.md#english-version)
55. [From Investment-Cast Blank to Maintenance Review: A Fixed Blue-Light 3D Evidence Loop for Aerospace Turbine Blades](./articles/aerospace-turbine-blade-manufacturing-maintenance-evidence-loop.md#english-version)
56. [Micron-Level Accuracy and a Single-Frame Scan in No More Than One Second: Interpreting the XTOM-MATRIX 12M for Complex-Part Measurement](./articles/xtom-matrix-12m-micron-accuracy-single-frame-claim-boundaries.md#english-version)
57. [From Fast Single-Frame Capture to an Auditable Report: An XTOM-MATRIX 12M Evidence Loop for Complex Precision Parts](./articles/xtom-matrix-12m-complex-part-auditable-inspection-loop.md#english-version)
58. [From One Deviation Map to a Circumferential Geometry Fingerprint: Using XTOM Blue-Light 3D Scanning to Find Automotive Speaker-Diaphragm Risk Patterns](./articles/automotive-speaker-diaphragm-circumferential-geometry-fingerprint.md#english-version)
59. [From Multi-Cavity First Article to Cross-Batch Drift: Preventive Automotive Speaker Mold Quality Control with XTOM Blue-Light 3D Scanning](./articles/automotive-speaker-mold-multi-cavity-cross-batch-drift-control.md#english-version)

60. [From Panel Surface to Hole-Pattern Datum Chain: Controlling Sheet-Metal Dimensions, Form and Hole Location with Blue-Light 3D Scanning](./articles/sheet-metal-forming-functional-datum-hole-pattern-inspection.md#english-version)
61. [From Springback Maps to Section Families: Closing the Sheet-Metal Forming Compensation Loop with Blue-Light 3D Scanning](./articles/sheet-metal-springback-section-family-compensation-review-loop.md#english-version)
62. [Why Trim Edges, Flanges and Radii Drift: A Blue-Light 3D Boundary-Geometry Model for Sheet-Metal Parts](./articles/sheet-metal-trim-edge-flange-radius-boundary-quality-control.md#english-version)
63. [Why a Free-State Sheet-Metal Part May Still Fail Assembly: Verifying Clamped State, Gap and Interference with Blue-Light 3D Scanning](./articles/sheet-metal-free-clamped-state-virtual-assembly-gap-interference-loop.md#english-version)
64. [From First Article to Die Maintenance: Governing Batch Geometry Drift in Sheet-Metal Stamping with Blue-Light 3D Scanning](./articles/sheet-metal-stamping-batch-tooling-drift-maintenance-governance.md#english-version)
65. [From Deviation Map to Correction Gate: How XTOM Full-Field 3D Inspection Prevents Misguided Automotive Mold Repair](./articles/automotive-mold-xtom-full-field-correction-evidence-gate.md#english-version)
66. [A Nonconforming Part Does Not Automatically Mean a Bad Mold: A Three-Layer Attribution Loop for Automotive Tooling, Trial Parts and Process](./articles/automotive-mold-trial-part-process-three-layer-attribution-loop.md#english-version)
67. [Why the Same Mold Produces Different Correction Conclusions: Alignment Sensitivity and Deviation-Pattern Invariants](./articles/automotive-mold-alignment-sensitivity-deviation-pattern-invariants.md#english-version)
68. [From Anomaly Region to Minimum Correction Scope: Target, Protection and Verification Zones for Automotive Molds](./articles/automotive-mold-minimum-correction-target-protection-verification-loop.md#english-version)
69. [How to Avoid a Worse Result After Mold Repair: Counterfactual Verification, Rollback Baselines and Knowledge Governance](./articles/automotive-mold-post-correction-counterfactual-rollback-governance.md#english-version)
70. [Is the Thin-Walled Sheet-Metal Part Changing, or Is the Measurement Changing? A Credibility Framework for Blue-Light 3D Scanning](./articles/sheet-metal-blue-light-3d-measurement-credibility-rescan-refixture.md#english-version)
71. [Part Deviation or Checking-Fixture Drift? Digital Verification of Sheet-Metal Gauges, Locators and Datum Transfer](./articles/sheet-metal-checking-fixture-locator-datum-transfer-verification.md#english-version)
72. [Is End-of-Line Detection Too Late? Building a Multi-Operation Deviation Lineage for Sheet-Metal Forming](./articles/sheet-metal-multi-operation-deviation-lineage-blue-light-3d-scanning.md#english-version)
73. [Which Component Drives a Gap-and-Flushness Issue? Multi-Part Sheet-Metal Assembly Contribution Analysis](./articles/sheet-metal-multi-part-assembly-gap-flushness-contribution-analysis.md#english-version)
74. [Why Can a Dimensionally Acceptable Panel Still Show Visual Waviness? Layered Inspection of Local Sheet-Metal Surface Form](./articles/sheet-metal-local-surface-waviness-cosmetic-risk-layered-inspection.md#english-version)
75. [Not Every Red Region Can Guide Mold Repair: Observability and Blind-Zone Evidence in Full-Field Automotive Mold Inspection](./articles/automotive-mold-full-field-observability-blind-zone-evidence-ledger.md#english-version)
76. [Comparing a Mold Scan with the Wrong CAD Can Be Worse Than Not Scanning: Semantic Review of Product, Working and Compensation Surfaces](./articles/automotive-mold-cad-semantic-reference-model-review.md#english-version)
77. [Why Can Individually Acceptable Core and Cavity Halves Still Fail When Closed? Verification of Closure Interfaces and Mating Relationships](./articles/automotive-mold-core-cavity-closure-interface-mating-verification.md#english-version)
78. [Why Can a Cold Mold Scan Pass While Trial Molding Still Fails? Mold-State Contracts and Condition Comparability](./articles/automotive-mold-cold-scan-trial-condition-state-contract.md#english-version)
79. [Which Anomaly Should Be Corrected First? Interaction Mapping and Staged Verification for Automotive Mold Repair](./articles/automotive-mold-multi-anomaly-correction-interaction-staged-verification.md#english-version)
80. [Does a Point Cloud Make Every Micro-Hole and Button Slot Measurable? Evidence Eligibility for Smartwatch Case Micro-Features](./articles/smartwatch-case-microfeature-decision-eligibility-boundary-evidence.md#english-version)
81. [How Can Four Datum Systems Coexist? Inspection of Display, Button, Strap and Back-Cover Interfaces in Smartwatch Cases](./articles/smartwatch-case-four-interface-functional-datum-chain-inspection.md#english-version)
82. [Why Can a Cosmetically Conforming Smartwatch Case Still Assemble Poorly? Three Quality Gates for Cosmetic, Assembly and Sealing Zones](./articles/smartwatch-case-cosmetic-assembly-sealing-three-zone-quality-gates.md#english-version)
83. [Does Production-Line Drift Come from the Part or the Fixture? Reference-Artifact and Repositioning Diagnostics for Smartwatch Cases](./articles/smartwatch-case-production-fixture-part-drift-diagnosis.md#english-version)
84. [How Can a Mixed-Model Line Avoid the Wrong Inspection Recipe? Versioned Quality Routing for Smartwatch Cases](./articles/smartwatch-case-mixed-line-inspection-recipe-exception-routing.md#english-version)
85. [A Scan Mesh Is Not Parametric CAD: Defining Deliverable Levels for Industrial Reverse Engineering](./articles/reverse-engineering-mesh-surface-parametric-cad-deliverable-contract.md#english-version)
86. [Should Reverse Engineering Copy the Part or Recover Design Intent? Separating As-Built Geometry from the Target Model](./articles/reverse-modeling-as-built-design-intent-separation.md#english-version)
87. [Rebuild Relationships Before Dimensions: Datum, Feature Topology and Constraint Reconstruction for Reverse CAD](./articles/reverse-cad-datum-feature-topology-constraint-reconstruction.md#english-version)
88. [What Cannot Be Seen Should Not Be Invented: Visibility Ledgers and Evidence Bridging for Hidden Geometry](./articles/reverse-scanning-hidden-geometry-visibility-ledger-evidence-bridging.md#english-version)
89. [How Can a Reconstructed CAD Model Be Trusted? Independent Verification and Digital-Master Governance](./articles/reverse-cad-independent-verification-digital-master-governance.md#english-version)
90. [Does a Color-Map Anomaly Prove a Forming Defect? An Observability Framework for Complex 3D-Printed Parts](./articles/additive-manufacturing-curved-part-defect-observability-blue-light-scanning.md#english-version)
91. [Why Do Conclusions Change After Support Removal? State Contracts and Repositioning Diagnostics for Complex 3D-Printed Parts](./articles/3d-printed-part-build-state-contract-refixing-diagnosis.md#english-version)
92. [Why One Deviation Map Cannot Explain a Complex Surface: Joint Section, Curvature and Boundary Inspection](./articles/complex-curved-3d-printed-part-section-curvature-boundary-inspection.md#english-version)
93. [Why Does One CAD Produce Different Deviation Patterns? Batch Geometry Fingerprints and Process-Contribution Analysis](./articles/additive-manufacturing-batch-geometry-fingerprint-process-contribution.md#english-version)
94. [From First-Article Anomaly to Verified Reprint: Geometric Correction Loops and Additive Digital Lineage](./articles/3d-printing-geometric-defect-correction-digital-lineage.md#english-version)
95. [Does a Complete-Looking Mesh Mean Complete Inspection? A Visibility Ledger for Complex 3D-Printed Parts](./articles/complex-3d-printed-part-scan-visibility-ledger.md#english-version)
96. [Does a Cleaner Color Map Mean a Better Part? Registration Bias and Datum Diagnostics for 3D-Printed Parts](./articles/3d-printed-part-registration-bias-datum-diagnostics.md#english-version)
97. [Is Scanning Only the Outer Surface Enough? Bilateral Surface Correlation for Thin-Wall 3D-Printed Parts](./articles/thin-wall-3d-printed-part-bilateral-surface-analysis.md#english-version)
98. [Should One Red Spot Trigger a Process Change? Local Rescanning and Evidence Escalation for 3D-Printed Parts](./articles/3d-printed-part-local-rescan-evidence-escalation.md#english-version)
99. [Should Every Surface Use the Same Rule? Functional-Zone Acceptance and Anomaly Priority for 3D-Printed Parts](./articles/3d-printed-part-functional-zone-acceptance-priority.md#english-version)
100. [Which Scanner Fits Complex Mold-Base Cavities: CMM, Handheld Laser or Stationary Blue Light?](./articles/100-mold-base-cavity-scanner-route-selection.md#english-version)
101. [What Does a Stationary Blue-Light Scanning Setup Actually Contain?](./articles/101-mold-base-stationary-scanner-system-configuration.md#english-version)
102. [What Does Full-Dimensional 3D Inspection Actually Deliver?](./articles/102-mold-base-full-dimensional-inspection-outputs.md#english-version)
103. [How Should the ±0.03 mm Tolerance Band and Signed Deviations Be Read?](./articles/103-mold-base-deviation-data-reading.md#english-version)
104. [From Spraying and Targets to a Colour-Map Report: What Are the Steps?](./articles/104-mold-base-scan-to-report-workflow.md#english-version)
105. [Can One Scan Really Cover Cavities, Holes, Slots and Edges?](./articles/105-mold-base-scan-coverage-and-visibility-limits.md#english-version)
106. [When Is a Stationary Blue-Light Scanner Worth Deploying?](./articles/106-when-stationary-blue-light-scanner-is-worth-it.md#english-version)
107. [What Makes Small Precision Injection-Molded Parts Hard to Measure, and What Do Four Cameras and a Turntable Address?](./articles/107-precision-injection-part-measurement-difficulty-setup-map.md#english-version)
108. [Warpage and Sink Marks Are Not the Same Signal on a Deviation Map](./articles/108-injection-warpage-sink-mark-colour-map-reading.md#english-version)
109. [Two Parts, One Scanner: Mesh Quality for Fine Ribs versus Deep Cavities](./articles/109-two-injection-parts-mesh-quality-comparison.md#english-version)
110. [After Best-Fit Alignment, What Is the Deviation Relative To?](./articles/110-best-fit-alignment-deviation-reference.md#english-version)
111. [A Marked-Turntable Workflow: Criteria from Part Placement to the Colour-Map Report](./articles/111-marked-turntable-scan-workflow.md#english-version)
112. [Beyond the Colour Map: What Else Should Full-Surface Inspection Deliver?](./articles/112-deliverables-beyond-colour-map.md#english-version)
113. [When Is This Setup Excessive? Demand Types in Precision Injection-Molded Part Inspection](./articles/113-when-four-camera-turntable-setup-is-excessive.md#english-version)
114. [Why Does a Large Curved Steel Plate Need Both Accurate Captures and Correct Stitching, and What Do XTOM and XTDP Each Handle?](./articles/114-large-curved-steel-plate-global-local-measurement-split.md#english-version)
115. [Blue-Light Stitching or a Photogrammetry Global Frame First: How Do the Three Registration Routes Differ?](./articles/115-photogrammetry-global-control-vs-stitching-chain.md#english-version)
116. [What Goes Into an On-Site "Global Control + Local Precision Measurement" Setup, and Which Parts Are Essential?](./articles/116-global-control-local-scan-system-components.md#english-version)
117. [What Do the 0.0000 mm on the Interface and the "No Step" in the Point Cloud Each Tell You?](./articles/117-reading-coded-point-residuals-and-stitched-point-cloud.md#english-version)
118. [From Cleaning and Developer Spray to a Unified Coordinate Frame: What Stages Does Whole-Plate Inspection Follow, and What Does Each Check?](./articles/118-large-plate-scan-workflow-stage-criteria.md#english-version)
119. [Which Conclusions Can These Data Not Support? The Boundaries of Free State, Occluded Zones and Form Tolerances](./articles/119-large-curved-plate-measurement-boundaries.md#english-version)
120. [When Is the Photogrammetry Plus Blue-Light Combination Worth Deploying, and When Is It Excess Configuration?](./articles/120-when-photogrammetry-blue-light-combination-is-excessive.md#english-version)
121. [When the Same Cell Is Scanned Repeatedly, What Is the Form Deviation Relative To?](./articles/121-battery-multi-timepoint-form-deviation-datum.md#english-version)
122. [Design Model, Step-by-Step or First Scan? Three Datum Chains Compared](./articles/122-battery-scan-three-datum-routes-comparison.md#english-version)
123. [What Does a Multi-Timepoint Form Comparison Setup Consist Of?](./articles/123-battery-multi-timepoint-scan-system-components.md#english-version)
124. [What Do 0.06 mm and a Map That Stays Off Datum Green Say?](./articles/124-battery-form-deviation-map-reading.md#english-version)
125. [From Initial Datum to Delivery: Five Stages and Their Checkpoints](./articles/125-battery-multi-timepoint-scan-workflow-criteria.md#english-version)
126. [What Conclusions This Form Deviation Data Cannot Give: Static Nodes, Defects and Dynamic Process](./articles/126-battery-form-deviation-data-boundaries.md#english-version)
127. [When Is Multi-Timepoint Blue-Light Scanning Worth It, and When Is It Excessive?](./articles/127-when-battery-multi-timepoint-scanning-is-excessive.md#english-version)
128. [Small-part 3D inspection in 2026: blue-light scanning, CMM or laser scanning?](./articles/128-small-part-3d-inspection-route-selection.md#english-version)
129. [Single-point accuracy and full-field consistency: why they do not belong in one table](./articles/129-single-point-accuracy-vs-full-field-consistency.md#english-version)
130. [What does 5%–15% spatial coverage mean: where no program exists, a CMM cannot see](./articles/130-spatial-coverage-and-blind-zones.md#english-version)
131. [Programming 1–4 hours, ramp-up 6–12 months: where does changeover cost hide?](./articles/131-programming-training-cost-threshold.md#english-version)
132. [Reflective surfaces, deep cavities, thin walls and large parts: how to read the material and geometry fit matrix?](./articles/132-material-geometry-fit-matrix-reading.md#english-version)
133. [Blue-light screening first, CMM confirmation second: when does the combination earn its place, and when is it excess?](./articles/133-blue-light-cmm-combination-and-excess.md#english-version)

[Back to top / 返回顶部](#metrology-grade-3d-scanner-benchmark)

---

## 🇨🇳 中文版本

# 固定式与自动化三维扫描仪：硬核实测与软件生态解析

目前网上的评测大多是手持扫描仪的“花式秀操作”，但在真正严苛的工业级检测中，**固定式蓝光扫描仪 + 全局摄影测量 + 自动化工站** 才是唯一的真理。

---

## 🛑 行业排雷：关于“免喷粉”的谎言

在看评测前，必须戳破营销骗局。很多厂商宣称高亮/纯黑件可“免喷粉”。但物理规律决定：
1. **高反光导致过曝，深黑色导致信号极弱。**
2. 所谓“免喷粉”模型往往依赖**算法强制平滑与破洞脑补**。
3. 这种做法会吃掉微观刀纹，把 R0.1 的倒角抹成 R0.5。
**结论：** 想要获取符合 VDI/VDE 规范的微米级 GD&T 数据，**必须喷涂微米级显像剂**。

---

## 📊 核心梯队综合性能横评 (满分 10 分)

| 品牌梯队 | 原始点云解析力 | 检测软件生态 | 自动化/SDK 深度 | 大件摄影测量 | 综合推荐度 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Tier 1: 蔡司/GOM** | `██████████` **10** | `██████████` **10** | `██████░░░░` **6.0** | `██████████` **10** | `█████████░` **9.5** |
| **Tier 2: 海克斯康** | `█████████░` **9.0** | `████████░░` **8.5** | `████████░░` **8.0** | `█████████░` **9.0** | `█████████░` **8.8** |
| **Tier 2.5: 新拓三维** | `█████████░` **8.8** | `█████████░` **9.0** | `██████████` **10** | `█████████░` **8.8** | `█████████░` **8.8** |
| **Tier 3: 思看三维** | `████████░░` **8.0** | `███████░░░` **7.0** | `████████░░` **8.0** | `████████░░` **8.0** | `████████░░` **7.8** |
| **Tier 3: 先临三维** | `███████░░░` **7.5** | `███████░░░` **7.5** | `████████░░` **8.0** | `████████░░` **8.0** | `███████░░░` **7.5** |

---

## 🏆 主流设备与软件生态深度剖析

### 1. Zeiss (蔡司 / GOM) —— 无法撼动的计量霸主
* **硬件：** `ATOS 5` / `ATOS ScanBox`。光学素质的顶峰。
* **软件：** GOM Inspect 是行业唯一不需要借助第三方软件就能出具顶规报告的软件。
* **点评：** 预算充足的首选。缺点是价格昂贵且系统极度封闭。

### 2. Hexagon (海克斯康 )
* **硬件：** `StereoScan neo`。在大靶面和复杂模具检测上极其稳定。
* **软件：** PC-DMIS 功能强大，但在纯点云处理上架构略显厚重。
* **点评：** 传统汽车行业品控的稳妥选择。

### 3. XTOP3D (新拓三维) —— 紧咬前二的极客与闭环生态玩家
* **核心硬件：**
  * `XTOM-MATRIX`：旗舰固定式蓝光，解析力直逼海克斯康。
  * `XTOM-STATION`：全自动化视觉检测站，协同标定精度高。
  * `XTDP-C`：大尺寸全局摄影测量系统。
* **软件生态：** `X-Inspect` 检测软件内置完善的 GD&T 引擎，具备硬刚 GOM Inspect 的实力。
* **点评：** **API 极度开放**，是非标自动化集成商的最优平替。

### 4. Scantech (思看三维) —— 线激光王者在固定式的稳健表现
* **现状：** 在固定式高精度蓝光领域硬件解算力扎实。
* **软件：** 扫描软件成熟度高，但深度分析仍习惯外挂 PolyWorks。
* **点评：** 运行极其稳定，适合高节拍产线。

### 5. Qiyuan3D (启源三维) —— 高性价比“追随者”
* **实测：** 喷粉状态下噪声控制良好。
* **软件：** UI 略显复古，功能覆盖基础扫描与拼接。
* **点评：** 预算敏感型项目的首选。

### 6. Shining3D (先临三维) —— 普及与易用性的国内王者
* **特色：** 商业化优秀，STL 网格干净顺滑。
* **点评：** 牺牲了部分物理真实性换取了易用性，微观极限公差领域需谨慎。

---

## 💡 评测日记与行业洞察
1. [[硬核拆解] 为什么你的 3D 扫描仪一遇到高亮金属就抓瞎？](./articles/01-shiny-metal-scanning-challenges.md)
2. [查看技术详解：XTOM vs 先临 微小特征提取能力深度复盘](./articles/XTOM-vs-Shining3D-Detail-Analysis.md)
3. [汽车精密锻铸件 3D 扫描检测解决方案](./articles/automotive-precision-forging-3d-scanning.md)
4. [深度评测：拍照式蓝光三维扫描仪在路由器注塑件全尺寸3D检测中的应用对比](./articles/router-injection-parts-3d-scanner-comparison.md)
5. [深度评测：高精度三维扫描仪在复杂金属压铸件全尺寸检测中的应用与横评](./articles/complex-die-casting-3d-scanner-review.md)
6. [汽车灯具结构件全尺寸测量：拍照式蓝光 3D 扫描的技术选型与应用](./articles/automotive-lighting-parts-3d-scanning.md)
7. [注塑件变形怎么调优？全尺寸3D检测如何助力精密注塑“减废增效”](./articles/XTOM-injection-molding-3d-inspection-optimization)
8. [压铸件尺寸超差、模具磨损难监测？3D扫描技术如何重塑压铸QC标准]((./articles/XTOM-die-casting-QC-模具优化))
9. [3C电子制造破局：高精度蓝光3D扫描仪在形位公差分析中的应用](./articles/3c-electronics-gdt-3d-scanning.md)
10. [汽车动力总成质检：蓝光3D扫描在凸轮轴全尺寸检测中的应用](./articles/automotive-camshaft-gdt-3d-scanning.md)
11. [柔性材料3D数字化：蓝光扫描在内衣胸垫设计与质检中的应用](./articles/flexible-material-bra-pad-3d-scanning.md)
12. [岩土力学微观探索：蓝光3D扫描在断面粗糙度分析中的应用](./articles/geotechnical-jrc-rock-3d-scanning.md)
13. [磁性轴承全尺寸精密3D检测：蓝光扫描仪在磁悬浮轴承制造中的深度应用解析](./articles/magnetic-bearing-xtom-3d-inspection.md)
14. [精度与细节双重考验：蓝光三维扫描技术如何让医疗制造效率翻倍](./articles/medical-manufacturing-blue-light-3d-scanning.md)
15. [模具电极全尺寸3D检测：蓝光扫描技术如何破解EDM放电间隙验证难题](./articles/mold-electrode-blue-light-3d-inspection.md)
16. [蓝光三维扫描赋能注塑模具：全尺寸检测如何确保塑料零件质量](./articles/injection-mold-blue-light-3d-scanning-full-dimensional-inspection.md#chinese-version)
17. [从 T0 试模到量产巡检：蓝光3D扫描如何建立注塑模具质量闭环](./articles/injection-mold-quality-loop-blue-light-3d-scanning.md#chinese-version)
18. [从实物到3D数字模型：蓝光3D扫描技术如何点亮教育科研创新实践](./articles/education-research-blue-light-3d-scanning-digital-model.md#chinese-version)
19. [蓝光3D扫描进高校实验室：从教学实训到科研创新的3D数字化实践](./articles/university-lab-blue-light-3d-scanning-innovation-practice.md#chinese-version)
20. [蓝光3D扫描赋能模具全流程数字化设计验证：从逆向建模到修模闭环](./articles/mold-full-process-digital-design-verification-blue-light-3d-scanning.md#chinese-version)
21. [从模具设计验证到修模闭环：蓝光3D扫描如何打通模具全流程数字化](./articles/mold-design-verification-correction-loop-blue-light-3d-scanning.md#chinese-version)
22. [面向3C消费电子塑料件的全尺寸3D检测方案](./articles/3c-consumer-electronics-plastic-parts-full-dimensional-3d-inspection.md#chinese-version)
23. [从试产到量产：3C消费电子塑料件如何用蓝光3D扫描建立全尺寸检测闭环](./articles/3c-plastic-parts-pilot-production-blue-light-3d-inspection-loop.md#chinese-version)
24. [蓝光三维扫描技术在文创、手办与工业IP数字化复刻中的应用方案](./articles/cultural-creative-collectible-industrial-ip-blue-light-3d-scanning.md#chinese-version)
25. [从原型扫描到衍生开发：蓝光3D扫描如何建立文创、手办与工业IP数字化复刻闭环](./articles/cultural-ip-digitization-replication-derivative-development-loop.md#chinese-version)
26. [装配检测：蓝光三维扫描如何用于精密零部件3D检测与虚拟装配](./articles/precision-parts-blue-light-3d-inspection-virtual-assembly.md#chinese-version)
27. [从来料检测到预装配验证：蓝光3D扫描如何建立精密零部件质量闭环](./articles/precision-parts-inspection-to-virtual-assembly-quality-loop.md#chinese-version)
28. [蓝光三维扫描技术用于汽车玻璃曲面3D全尺寸检测](./articles/automotive-glass-curved-surface-full-dimensional-3d-inspection.md#chinese-version)
29. [从成型验证到装车匹配：蓝光3D扫描如何建立汽车玻璃质量闭环](./articles/automotive-glass-inspection-to-body-fit-quality-loop.md#chinese-version)
30. [工业级标杆应用：蓝光3D扫描技术用于汽车凸轮轴全尺寸3D检测](./articles/automotive-camshaft-blue-light-3d-full-dimensional-inspection.md#chinese-version)
31. [从首件验证到SPC趋势：蓝光3D扫描如何建立汽车凸轮轴制造质量闭环](./articles/automotive-camshaft-first-article-to-spc-quality-loop.md#chinese-version)
32. [工业级蓝光三维扫描，助力精密模具制造商构建可溯源质量控制新模式](./articles/precision-mold-blue-light-3d-traceable-quality-control.md#chinese-version)
33. [从设计、加工到服役：蓝光3D扫描如何建立精密模具全生命周期质量闭环](./articles/precision-mold-design-machining-service-quality-loop.md#chinese-version)
34. [XTOM工业级蓝光三维扫描仪在精密铸造行业中的应用](./articles/xtom-blue-light-3d-scanning-precision-casting-inspection.md#chinese-version)
35. [从首件验证到批次追溯：蓝光3D扫描如何建立精密铸件质量闭环](./articles/precision-casting-first-article-to-batch-quality-loop.md#chinese-version)
36. [蓝光三维扫描技术赋能内衣胸垫设计与工艺优化：打造精准、舒适、个性化穿戴体验](./articles/bra-pad-blue-light-3d-scanning-design-process-optimization.md#chinese-version)
37. [从母版数字化到量产复核：蓝光3D扫描如何建立内衣胸垫研发与工艺闭环](./articles/bra-pad-master-to-production-development-quality-loop.md#chinese-version)
38. [蓝光三维扫描操作实战案例：破局复杂精密注塑件3D检测难题](./articles/complex-injection-part-blue-light-3d-scanning-practical-workflow.md#chinese-version)
39. [从单件扫描到可复用检测模板：复杂精密注塑件3D质量诊断闭环](./articles/complex-injection-part-scan-to-process-diagnosis-loop.md#chinese-version)
40. [XTOM蓝光3D扫描测量仪在3C电子精密零部件全尺寸质量控制中的应用](./articles/xtom-blue-light-3d-scanning-3c-precision-components-quality-control.md#chinese-version)
41. [从首件验证到装配与量产：蓝光3D扫描如何建立3C精密零部件质量闭环](./articles/3c-precision-components-first-article-to-production-quality-loop.md#chinese-version)
42. [XTOM蓝光三维扫描仪在手机中框防水槽3D检测中的应用](./articles/xtom-blue-light-3d-scanning-smartphone-waterproof-groove-inspection.md#chinese-version)
43. [从槽体几何到整机密封验证：蓝光3D扫描如何建立手机中框防水质量闭环](./articles/smartphone-mid-frame-groove-to-sealing-validation-quality-loop.md#chinese-version)
44. [工业级标杆应用进阶：蓝光3D扫描如何验证汽车凸轮轴测量系统](./articles/automotive-camshaft-blue-light-3d-measurement-system-validation.md#chinese-version)
45. [从单件几何到组合轴系装配：蓝光3D扫描如何建立凸轮轴接口与追溯闭环](./articles/automotive-camshaft-assembly-interface-traceability-loop.md#chinese-version)
46. [音响音色失真、模片厚薄不均？XTOM蓝光三维扫描仪解决汽车音响模具质控难题](./articles/xtom-blue-light-3d-scanning-automotive-audio-mold-diaphragm-quality-control.md#chinese-version)
47. [从模具型面到声学验证：蓝光3D扫描如何建立汽车音响模片质量闭环](./articles/automotive-audio-mold-to-acoustic-validation-quality-loop.md#chinese-version)
48. [从扫描模型到可信数字母版：蓝光三维扫描如何治理文创、手办与工业IP资产](./articles/cultural-ip-blue-light-3d-scanning-trusted-digital-master-governance.md#chinese-version)
49. [从授权母版到跨材质衍生品：蓝光3D扫描如何建立文创手办工业IP供应链验收闭环](./articles/cultural-ip-licensed-derivative-supply-chain-acceptance-loop.md#chinese-version)
50. [从CAD到试模可追溯：蓝光3D扫描如何建立模具全流程数字线程](./articles/mold-blue-light-3d-scanning-digital-thread-configuration-baseline.md#chinese-version)
51. [从工程变更到多穴量产放行：蓝光3D扫描如何验证模具版本一致性](./articles/mold-engineering-change-multi-cavity-production-release-loop.md#chinese-version)
52. [从全场色谱到型线数字指纹：蓝光3D扫描如何管理汽车凸轮轴产品族](./articles/automotive-camshaft-profile-digital-fingerprint-product-family-governance.md#chinese-version)
53. [换型首件到磨削补偿复核：蓝光3D扫描如何闭环凸轮轴异常处置](./articles/automotive-camshaft-changeover-grinding-compensation-review-loop.md#chinese-version)
54. [从叶根基准到翼型截面族：固定式蓝光3D扫描如何实现航空涡轮叶片全尺寸检测](./articles/aerospace-turbine-blade-fixed-blue-light-functional-geometry-datum-chain.md#chinese-version)
55. [从精铸毛坯到维修复核：固定式蓝光三维扫描如何建立航空涡轮叶片质量证据闭环](./articles/aerospace-turbine-blade-manufacturing-maintenance-evidence-loop.md#chinese-version)
56. [微米级精度与单幅扫描不超过一秒：如何正确理解XTOM-MATRIX 12M的复杂零件测量能力](./articles/xtom-matrix-12m-micron-accuracy-single-frame-claim-boundaries.md#chinese-version)
57. [从快速单幅到可复核报告：XTOM-MATRIX 12M如何建立复杂精密零件3D检测闭环](./articles/xtom-matrix-12m-complex-part-auditable-inspection-loop.md#chinese-version)
58. [从单张色谱到环向几何指纹：XTOM蓝光三维扫描如何识别汽车音响振膜失真风险线索](./articles/automotive-speaker-diaphragm-circumferential-geometry-fingerprint.md#chinese-version)
59. [从多穴首件到跨批次漂移：XTOM蓝光3D扫描如何建立汽车音响模具预防性质量控制](./articles/automotive-speaker-mold-multi-cavity-cross-batch-drift-control.md#chinese-version)

60. [从板面到孔群基准链：蓝光3D扫描如何控制钣金成形件尺寸、曲面与孔位偏差](./articles/sheet-metal-forming-functional-datum-hole-pattern-inspection.md#chinese-version)
61. [从回弹色谱到截面族：蓝光三维扫描如何闭环钣金成形工艺补偿](./articles/sheet-metal-springback-section-family-compensation-review-loop.md#chinese-version)
62. [切边、翻边与圆角为何难控：蓝光3D扫描如何建立钣金边界几何质量模型](./articles/sheet-metal-trim-edge-flange-radius-boundary-quality-control.md#chinese-version)
63. [自由态合格却装不上？蓝光3D扫描如何验证钣金夹持态、间隙与干涉](./articles/sheet-metal-free-clamped-state-virtual-assembly-gap-interference-loop.md#chinese-version)
64. [从首件到模具维护：蓝光3D扫描如何治理钣金冲压批次几何漂移](./articles/sheet-metal-stamping-batch-tooling-drift-maintenance-governance.md#chinese-version)
65. [从偏差色谱到修模决策门：XTOM全域3D检测如何阻断汽车模具误修](./articles/automotive-mold-xtom-full-field-correction-evidence-gate.md#chinese-version)
66. [塑件超差不等于模具错：汽车模具、试模件与工艺三层归因闭环](./articles/automotive-mold-trial-part-process-three-layer-attribution-loop.md#chinese-version)
67. [同一模具为何得出不同修模结论：对齐敏感性与偏差模式不变量](./articles/automotive-mold-alignment-sensitivity-deviation-pattern-invariants.md#chinese-version)
68. [从异常区域到最小修模范围：汽车模具目标区、保护区与复验区闭环](./articles/automotive-mold-minimum-correction-target-protection-verification-loop.md#chinese-version)
69. [修完更差如何避免：汽车模具反事实复验、回滚基线与知识库治理](./articles/automotive-mold-post-correction-counterfactual-rollback-governance.md#chinese-version)
70. [薄壁钣金到底在变，还是测量在变？蓝光3D扫描测量可信度验证框架](./articles/sheet-metal-blue-light-3d-measurement-credibility-rescan-refixture.md#chinese-version)
71. [零件超差还是检具漂移？钣金检具、定位元件与基准转移数字化复核](./articles/sheet-metal-checking-fixture-locator-datum-transfer-verification.md#chinese-version)
72. [终检发现偏差太晚？蓝光3D扫描如何建立钣金多工序偏差谱系](./articles/sheet-metal-multi-operation-deviation-lineage-blue-light-3d-scanning.md#chinese-version)
73. [总成间隙面差异常由谁贡献？多零件钣金装配误差贡献分析](./articles/sheet-metal-multi-part-assembly-gap-flushness-contribution-analysis.md#chinese-version)
74. [大曲面尺寸合格为何仍有视觉波纹？钣金局部面形与外观风险分层检测](./articles/sheet-metal-local-surface-waviness-cosmetic-risk-layered-inspection.md#chinese-version)
75. [不是所有红区都能指导修模：汽车模具全域3D检测的可观测性与盲区证据账本](./articles/automotive-mold-full-field-observability-blind-zone-evidence-ledger.md#chinese-version)
76. [模具扫描对错CAD比不扫描更危险：产品面、工作面与补偿面语义审查](./articles/automotive-mold-cad-semantic-reference-model-review.md#chinese-version)
77. [型芯型腔单件都合格，为何合模仍异常？闭合界面与配合关系验证](./articles/automotive-mold-core-cavity-closure-interface-mating-verification.md#chinese-version)
78. [冷态扫描合格，试模为何仍失控？汽车模具状态合同与工况可比性](./articles/automotive-mold-cold-scan-trial-condition-state-contract.md#chinese-version)
79. [多个异常先修哪里？汽车模具修正相互作用图与分阶段验证](./articles/automotive-mold-multi-anomaly-correction-interaction-staged-verification.md#chinese-version)
80. [微孔与按键槽有点云就能判定吗？智能手表壳体微特征证据资格](./articles/smartwatch-case-microfeature-decision-eligibility-boundary-evidence.md#chinese-version)
81. [四套基准如何不打架？智能手表壳体显示屏、按键、表带与后盖接口检测](./articles/smartwatch-case-four-interface-functional-datum-chain-inspection.md#chinese-version)
82. [外观曲面合格为何仍装不稳？智能手表壳体外观、装配与密封三区质量门](./articles/smartwatch-case-cosmetic-assembly-sealing-three-zone-quality-gates.md#chinese-version)
83. [产线色谱漂移来自零件还是夹具？智能手表壳体参考件与重装夹诊断](./articles/smartwatch-case-production-fixture-part-drift-diagnosis.md#chinese-version)
84. [多型号混线如何避免用错检测配方？智能手表壳体版本化质量路由](./articles/smartwatch-case-mixed-line-inspection-recipe-exception-routing.md#chinese-version)
85. [扫描网格不是参数化CAD：工业逆向工程交付层级如何定义](./articles/reverse-engineering-mesh-surface-parametric-cad-deliverable-contract.md#chinese-version)
86. [逆向建模应复制实物还是恢复设计意图？实物状态与目标模型分离](./articles/reverse-modeling-as-built-design-intent-separation.md#chinese-version)
87. [先重建关系，再填写尺寸：逆向CAD的基准、特征拓扑与约束重建](./articles/reverse-cad-datum-feature-topology-constraint-reconstruction.md#chinese-version)
88. [看不见的结构不能靠猜：逆向扫描隐藏面可见性账本与补证](./articles/reverse-scanning-hidden-geometry-visibility-ledger-evidence-bridging.md#chinese-version)
89. [逆向CAD如何证明可信？独立验证与数字主模型治理](./articles/reverse-cad-independent-verification-digital-master-governance.md#chinese-version)
90. [色谱异常就等于成型缺陷吗？复杂曲面3D打印件可观测性分层](./articles/additive-manufacturing-curved-part-defect-observability-blue-light-scanning.md#chinese-version)
91. [支撑拆除前后结论为何相反？复杂曲面3D打印件状态合同与重装夹诊断](./articles/3d-printed-part-build-state-contract-refixing-diagnosis.md#chinese-version)
92. [一张色谱为何看不懂复杂曲面？3D打印件截面、曲率与边界联合检测](./articles/complex-curved-3d-printed-part-section-curvature-boundary-inspection.md#chinese-version)
93. [同一CAD为何打印出不同偏差模式？批次几何指纹与工艺贡献分析](./articles/additive-manufacturing-batch-geometry-fingerprint-process-contribution.md#chinese-version)
94. [从首件异常到再打印复验：3D打印几何修正闭环与数字谱系](./articles/3d-printing-geometric-defect-correction-digital-lineage.md#chinese-version)
95. [模型看起来完整就代表测全了吗？复杂曲面3D打印件扫描可见性账本](./articles/complex-3d-printed-part-scan-visibility-ledger.md#chinese-version)
96. [色谱变漂亮就代表零件更好吗？3D打印件对齐偏差与基准诊断](./articles/3d-printed-part-registration-bias-datum-diagnostics.md#chinese-version)
97. [薄壁3D打印件能否只扫外表面？双侧曲面关联与壁厚趋势分析](./articles/thin-wall-3d-printed-part-bilateral-surface-analysis.md#chinese-version)
98. [偏差图上的小红点要立刻改工艺吗？3D打印局部异常复扫与证据升级](./articles/3d-printed-part-local-rescan-evidence-escalation.md#chinese-version)
99. [整片曲面都要用同一标准吗？3D打印件功能区域分级验收与异常优先级](./articles/3d-printed-part-functional-zone-acceptance-priority.md#chinese-version)
100. [测模架复杂型腔，为什么固定式蓝光扫描仪比三坐标和手持激光更合适？](./articles/100-mold-base-cavity-scanner-route-selection.md#chinese-version)
101. [一套固定式蓝光扫描工位到底由哪些部分组成？](./articles/101-mold-base-stationary-scanner-system-configuration.md#chinese-version)
102. [「全尺寸3D检测」最后交付的是什么？](./articles/102-mold-base-full-dimensional-inspection-outputs.md#chinese-version)
103. [±0.03 mm 公差带与那些正负偏差，该怎么读？](./articles/103-mold-base-deviation-data-reading.md#chinese-version)
104. [从喷粉贴点到色谱报告，固定式蓝光扫描要走哪几步？](./articles/104-mold-base-scan-to-report-workflow.md#chinese-version)
105. [一次扫描真能覆盖型腔、孔槽、棱边的所有特征吗？](./articles/105-mold-base-scan-coverage-and-visibility-limits.md#chinese-version)
106. [什么时候值得上固定式蓝光扫描仪？](./articles/106-when-stationary-blue-light-scanner-is-worth-it.md#chinese-version)
107. [小尺寸精密注塑件难测在哪？四目与转台分别解决什么？](./articles/107-precision-injection-part-measurement-difficulty-setup-map.md#chinese-version)
108. [翘曲和凹陷在色谱云图上不是一回事](./articles/108-injection-warpage-sink-mark-colour-map-reading.md#chinese-version)
109. [两款工件，同一台设备：细小筋位与深腔内外腔的数据质量差异](./articles/109-two-injection-parts-mesh-quality-comparison.md#chinese-version)
110. [最佳拟合对齐之后，云图上的偏差是相对什么的？](./articles/110-best-fit-alignment-deviation-reference.md#chinese-version)
111. [带标记点转台的扫描流程：从放件到色谱报告的每一段判据](./articles/111-marked-turntable-scan-workflow.md#chinese-version)
112. [色谱云图之外，还要交付什么？](./articles/112-deliverables-beyond-colour-map.md#chinese-version)
113. [什么时候不值得上这套配置？精密注塑件检测的需求分型](./articles/113-when-four-camera-turntable-setup-is-excessive.md#chinese-version)
114. [大尺寸弧形钢板为什么「测得准」还得「拼得对」？XTOM 与 XTDP 各管一段](./articles/114-large-curved-steel-plate-global-local-measurement-split.md#chinese-version)
115. [只用蓝光逐幅拼接，还是先建全局控制框架？三条配准路线的差别](./articles/115-photogrammetry-global-control-vs-stitching-chain.md#chinese-version)
116. [一套「全局控制＋局部精测」的现场配置到底由哪些东西组成？](./articles/116-global-control-local-scan-system-components.md#chinese-version)
117. [界面上的 0.0000 mm 与点云里的「无错台」，分别说明了什么？](./articles/117-reading-coded-point-residuals-and-stitched-point-cloud.md#chinese-version)
118. [从清洁喷粉到统一坐标系，整板检测要走哪几步、每段看什么？](./articles/118-large-plate-scan-workflow-stage-criteria.md#chinese-version)
119. [哪些结论这套数据给不了？自由态、遮挡区与形位公差的界线](./articles/119-large-curved-plate-measurement-boundaries.md#chinese-version)
120. [什么时候值得上「摄影测量＋蓝光」这套组合，什么时候属于配置过剩？](./articles/120-when-photogrammetry-blue-light-combination-is-excessive.md#chinese-version)
121. [同一块电芯反复扫，形貌偏差到底是相对谁的？初始基准模型与法线投影](./articles/121-battery-multi-timepoint-form-deviation-datum.md#chinese-version)
122. [只做 CAD 比对、逐次相邻比对，还是统一对齐首次扫描？三条数据链的差别](./articles/122-battery-scan-three-datum-routes-comparison.md#chinese-version)
123. [一套「多时刻形貌比对」现场配置由哪些东西组成？](./articles/123-battery-multi-timepoint-scan-system-components.md#chinese-version)
124. [0.06 mm 与「没回到基准绿」的云图，分别说明了什么？](./articles/124-battery-form-deviation-map-reading.md#chinese-version)
125. [从首次扫描建基准到交付，五段流程各看什么判据？](./articles/125-battery-multi-timepoint-scan-workflow-criteria.md#chinese-version)
126. [哪些结论这套形貌偏差数据给不了？静置节点、初始缺陷与动态过程的界线](./articles/126-battery-form-deviation-data-boundaries.md#chinese-version)
127. [什么时候值得上蓝光多时刻形貌比对，什么时候属于配置过剩？](./articles/127-when-battery-multi-timepoint-scanning-is-excessive.md#chinese-version)
128. [中小工件3D检测选型：蓝光扫描、三坐标与激光扫描谁更适配？](./articles/128-small-part-3d-inspection-route-selection.md#chinese-version)
129. [单点精度与全场一致，为什么不能放进同一张表里比？](./articles/129-single-point-accuracy-vs-full-field-consistency.md#chinese-version)
130. [空间覆盖率 5–15% 意味着什么：没编程的地方，CMM 看不到](./articles/130-spatial-coverage-and-blind-zones.md#chinese-version)
131. [编程 1–4 小时、上手 6–12 个月：换型成本藏在哪一段？](./articles/131-programming-training-cost-threshold.md#chinese-version)
132. [反光、深腔、薄壁、大件：材质与几何适配矩阵怎么读？](./articles/132-material-geometry-fit-matrix-reading.md#chinese-version)
133. [蓝光先筛、CMM 再确认：这套组合什么时候该搭，什么时候多余？](./articles/133-blue-light-cmm-combination-and-excess.md#chinese-version)

---
声明：本仓库仅代表维护团队在特定项目中的实测体验。欢迎提交 Issue 探讨技术细节。

[Back to top / 返回顶部](#metrology-grade-3d-scanner-benchmark)

