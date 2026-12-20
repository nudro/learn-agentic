# Performance Work Statement — Keystone Edge Autonomy — Group 3 UAS Edge AI Program

- **Contract Number:** FA8650-26-C-0042
- **Period of Performance:** 2026-10-01 to 2027-09-30

## 1. General
This Performance Work Statement (PWS) defines the tasks for Keystone Edge Autonomy — Group 3 UAS Edge AI Program.

5. Specific Tasks

5.1.1 Integrated Program Management and EVM
The Contractor shall maintain the Integrated Master Schedule, monthly EVM reporting, and Group 3 UAS milestone tracking.
STD: Monthly status and EVM reports delivered by the 5th business day with zero arithmetic errors.
CDRL A001 Monthly Status Report
CDRL A002 Integrated Master Schedule

5.1.2 OMS and UCI MOSA Architecture Compliance
The Contractor shall design and verify Open Mission Systems and Universal Command and Control Interface compliance across mission modules.
STD: 100% of autonomy service interfaces pass automated UCI schema validation at PDR and CDR.
CDRL A003 MOSA Interface Control Document

5.1.3 Systems Configuration and Model Version Management
The Contractor shall maintain deterministic baselines for airframe avionics firmware, autonomy software, and quantized edge AI weights.
STD: All flight-released artifacts carry reproducible SHA-256 manifests prior to flight readiness review.
CDRL A004 Configuration Management Plan

5.1.4 MIL-HDBK-516C Airworthiness Certification Package
The Contractor shall compile airworthiness compliance artifacts for Group 3 UAS autonomous mission computer integration.
STD: Airworthiness certification basis and compliance matrix accepted with zero unresolved safety-critical findings.
CDRL A005 Airworthiness Certification Package

5.1.5 System Safety and Hazard Analysis
The Contractor shall execute MIL-STD-882E functional hazard assessments for onboard autonomous decision-making and runtime assurance.
STD: All catastrophic and critical autonomy hazards mitigated to acceptable residual risk prior to range flight.
CDRL A006 System Safety Assessment Report

5.1.6 Flight Readiness Review Governance
The Contractor shall conduct formal Technical Interchange Meetings, Test Readiness Reviews, and Flight Readiness Reviews with the COR.
STD: FRR briefing packages submitted 10 business days ahead of each Group 3 flight campaign.
CDRL A007 Flight Readiness Review Package

5.2.1 Multi-Modal EO/IR and SAR Automatic Target Recognition
The Contractor shall train and validate onboard deep learning ATR models across electro-optical, thermal infrared, and SAR imagery.
STD: ATR models achieve >= 0.92 mAP at < 2% false-alarm rate across day, night, and degraded-weather test sets.
CDRL A008 Edge ATR Model Evaluation Report

5.2.2 INT8 and FP8 TensorRT Edge Quantization
The Contractor shall quantize and compile perception and tracking networks for airborne low-SWaP-C Jetson Orin mission computers.
STD: End-to-end onboard perception latency <= 35 ms at 30 Hz with <= 1.0% accuracy delta versus FP16 baseline.
CDRL A009 Edge Quantization Benchmark Report

5.2.3 Multi-Sensor Fusion and Track Association
The Contractor shall fuse EO/IR detections, SAR returns, and IMU kinematics into a unified onboard tactical track picture.
STD: Track association maintains < 3.0 m CEP geolocation error at 5 km slant range.
CDRL A010 Sensor Fusion Architecture Specification

5.2.4 GPS-Denied Visual-Inertial Odometry
The Contractor shall develop optical terrain-relative navigation and visual-inertial odometry for sustained GNSS-denied operations.
STD: Navigation drift remains <= 0.5% of distance traveled over 45-minute GPS-denied sorties.
CDRL A011 GPS-Denied Navigation Test Report

5.2.5 Sense-and-Avoid and Obstacle Perception
The Contractor shall implement onboard non-cooperative aircraft detection, terrain avoidance, and dynamic obstacle avoidance.
STD: Detect-and-avoid maintains >= 500 ft horizontal and 100 ft vertical well-clear separation in 99.9% of encounters.
CDRL A012 Detect-and-Avoid Verification Report

5.2.6 Low-SWaP-C Thermal and Power Budgeting
The Contractor shall engineer conduction-cooled edge-GPU payload enclosures and dynamic power governors for Group 3 endurance.
STD: Mission computer operates continuously at <= 45 W peak draw from -40 C to +70 C without thermal throttling.
CDRL A013 SWaP-C Thermal and Power Report

5.3.1 Onboard Autonomy Core and Mission Executive
The Contractor shall implement deterministic behavior-tree mission executive coordinating perception, routing, and payload tasking.
STD: Mission executive executes state transitions in <= 10 ms with 100% deterministic replay from flight logs.
CDRL A014 Autonomy Core Software Design Document

5.3.2 Dynamic Threat-Aware Path Planning
The Contractor shall develop real-time 3D trajectory replanning around pop-up RF/EW threat rings, weather cells, and no-fly zones.
STD: Onboard replanner computes kinematically feasible Group 3 avoidance routes in <= 250 ms.
CDRL A015 Dynamic Path Planning Validation Report

5.3.3 Autonomous Runway-Independent Launch and Recovery
The Contractor shall automate pneumatic catapult launch, autonomous pattern entry, and net/deep-stall recovery under crosswinds.
STD: Autonomous recovery achieves >= 99% capture success in crosswinds up to 25 knots.
CDRL A016 Autonomous Launch and Recovery Report

5.3.4 Multi-Ship Manned-Unmanned Teaming Coordination
The Contractor shall enable collaborative task allocation and deconflicted routing across up to 8 Group 3 UAS in MUM-T formations.
STD: Distributed task reallocation converges within 2.0 seconds after simulated wingman attrition.
CDRL A017 MUM-T Collaborative Autonomy Specification

5.3.5 Deterministic Runtime Assurance and Safety Geofencing
The Contractor shall deploy an independent hardware-isolated runtime assurance monitor enforcing flight envelope and geofence bounds.
STD: Zero geofence or flight-envelope violations across 10,000 Monte Carlo SIL runs and all live range sorties.
CDRL A018 Runtime Assurance Verification Package

5.3.6 Lost-Link and Degraded-Comms Contingency Autonomy
The Contractor shall implement autonomous mission continuation, silent loiter, and safe return-to-base behaviors during link loss.
STD: 100% of lost-link transitions execute pre-briefed contingency behaviors within 5 seconds of link timeout.
CDRL A019 Contingency Autonomy Test Matrix

5.4.1 Anti-Jam Tactical Mesh Datalink Integration
The Contractor shall integrate low-probability-of-intercept MANET mesh radios for air-to-air and air-to-ground autonomy coordination.
STD: Mesh datalink sustains >= 2 Mbps aggregate throughput under benchmark jamming profiles at 80 km range.
CDRL A020 Tactical Datalink Integration Report

5.4.2 Encrypted Command and Control Telemetry
The Contractor shall implement NSA Type-1 and CSfC dual-layer encryption for C2 uplinks and target-track downlinks.
STD: Zero unencrypted C2 frames observed in packet inspection across all bench and flight tests.
CDRL A021 C2 Cryptographic Compliance Report

5.4.3 Onboard Mission Computer RMF and ATO Artifacts
The Contractor shall maintain NIST SP 800-53 RMF security controls, STIG hardening, and continuous monitoring for tactical avionics.
STD: Zero open CAT-I findings and all CAT-II findings remediated within 14 calendar days.
CDRL A022 Tactical Mission Computer ATO Package

5.4.4 Edge AI Model Signing and Supply-Chain Integrity
The Contractor shall enforce cryptographic signing, SBOM attestation, and secure boot verification for all onboard AI model weights.
STD: Mission computer rejects 100% of unsigned or tampered model artifacts at boot and OTA load.
CDRL A023 AI Supply-Chain Integrity Report

5.4.5 Electronic Protection and RF Emission Control
The Contractor shall implement autonomous EMCON scheduling and passive-only sensor modes when operating in contested RF environments.
STD: EMCON mode switches complete within 500 ms of EW threat cueing with zero stray RF transmissions.
CDRL A024 EMCON and EP Verification Report

5.4.6 Low-Bandwidth Edge Track and Chip Compression
The Contractor shall compress onboard ATR target chips and track metadata for dissemination over constrained SATCOM/BLOS links.
STD: Target-chip transmission consumes <= 64 kbps while preserving operator-verified identification fidelity.
CDRL A025 Low-Bandwidth Dissemination Specification

5.5.1 High-Fidelity 6-DOF Physics and Sensor Simulator
The Contractor shall build and correlate a 6-DOF Group 3 aerodynamic and synthetic EO/IR-SAR sensor simulation environment.
STD: Simulated flight dynamics correlate within 5% of measured flight-test telemetry across the envelope.
CDRL A026 Simulation Correlation Report

5.5.2 Hardware-in-the-Loop Avionics and Edge-GPU Bench
The Contractor shall construct and operate a full-rate HIL test bench hosting flight-representative avionics and edge-AI payloads.
STD: HIL bench runs >= 500 automated mission hours per quarter with real-time sensor injection.
CDRL A027 HIL Test Bench Acceptance Report

5.5.3 Nightly Software-in-the-Loop Regression CI
The Contractor shall operate deterministic containerized SIL regression suites covering perception, path planning, and safety monitors.
STD: Nightly SIL suite completes >= 200 scenario runs with 100% pass gate prior to branch merge.
CDRL A028 SIL Regression Summary Report

5.5.4 Captive-Carry and Surrogate Flight Test Campaign
The Contractor shall execute surrogate aircraft captive-carry sorties to validate onboard ATR and GPS-denied navigation before Group 3 flight.
STD: Complete >= 20 captive-carry flight hours with full synchronized EO/IR, SAR, and IMU truth logs.
CDRL A029 Captive-Carry Test Report

5.5.5 Group 3 Range Flight Test Execution and Telemetry
The Contractor shall plan and execute live Group 3 UAS range flight tests demonstrating autonomous mission execution and MUM-T.
STD: Execute >= 30 Group 3 autonomous sorties with 100% telemetry capture and zero Class A/B mishaps.
CDRL A030 Group 3 Range Flight Test Report

5.5.6 Adversarial and Edge-Case Autonomy Stress Testing
The Contractor shall validate autonomy resilience against spoofed GNSS, sensor occlusion, adversarial clutter, and actuator faults.
STD: Runtime assurance recovers aircraft to safe state in 100% of injected fault and spoofing scenarios.
CDRL A031 Adversarial Resilience Test Report

5.6.1 Tactical Edge MLOps and OTA Model Pipeline
The Contractor shall deliver a disconnected-capable tactical MLOps pipeline for rapid field retraining, quantization, and signed OTA updates.
STD: Field model retraining-to-flight-ready signed bundle completes within 24 hours of sortie data ingest.
CDRL A032 Tactical Edge MLOps Operations Guide

5.6.2 Ground Control Station Operator UI and HMT
The Contractor shall deliver a supervisory-control GCS interface enabling one operator to task and monitor 4+ autonomous Group 3 UAS.
STD: Operator cognitive workload stays below NASA-TLX 45 during 4-ship multi-tasking evaluations.
CDRL A033 GCS Human-Machine Teaming Report

5.6.3 Flight-Line FSR and Depot Sustainment Support
The Contractor shall provide Field Service Representatives for launch/recovery operations, payload swaps, and LRU turnaround.
STD: Maintain >= 95% mission-capable aircraft availability across deployed test and exercise windows.
CDRL A034 Field Sustainment Availability Report

5.6.4 Airframe and Edge Payload Spares and Reliability Tracking
The Contractor shall track MTBF, LRU spares inventory, and environmental wear across airborne mission computers and gimbals.
STD: Critical LRU spare stock maintained at >= 98% fill rate with quarterly reliability growth tracking.
CDRL A035 Reliability and Spares Status Report

5.6.5 Operator and Maintainer Training Curriculum
The Contractor shall develop and deliver classroom, simulator, and flight-line training for military UAS operators and maintainers.
STD: 100% of initial cadre operators pass practical supervisory autonomy and contingency proficiency checks.
CDRL A036 Operator Training Curriculum

5.6.6 Government Technical Data Package and Phase-Out Transition
The Contractor shall deliver complete source code, model training recipes, CAD/wiring drawings, and transition plan to government depot.
STD: Government engineering team independently builds, signs, and flies a baseline autonomy release.
CDRL A037 Technical Data Package
CDRL A038 Transition Plan

6. Applicable Publications
Follow all cited DoD and program directives.
