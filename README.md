# EmberSat — Autonomous Wildfire Observation CubeSat

> Working title | Ground-based 1U-class engineering prototype | Planning stage

## Mission

Demonstrate autonomous wildfire observation using onboard computer vision, resource-aware mission scheduling, and reliable telemetry under simulated orbital conditions.

The prototype is not flight-qualified, will not be launched, and is not an operational wildfire warning service.

## Concept of operations

1. Ground station uploads an observation task.
2. Orbit simulator provides target visibility, illumination and communication windows.
3. Flight controller checks power and system health and requests target pointing.
4. Payload captures a test scene or ingests recorded satellite imagery.
5. Onboard AI estimates wildfire likelihood and stores the image, confidence, timestamp and simulated location.
6. High-priority observations enter a persistent transmission queue.
7. Ground station receives alerts and imagery during an available communication window.
8. Faults trigger safe mode and controlled recovery.

## System architecture

| Subsystem | Proposed implementation |
|---|---|
| Flight computer | ESP32 or STM32; C/C++; FreeRTOS |
| AI payload | Raspberry Pi Zero 2 W or suitable compact SBC; Python; lightweight model |
| Power | Protected battery, regulated rails, current/voltage sensing; simulated solar input initially |
| Attitude control | IMU, single-axis reaction wheel and low-friction test rig |
| Imaging | RGB camera and recorded satellite imagery; thermal sensing as a later experiment |
| Communications | USB serial initially; compliant low-power radio later |
| Ground station | Ubuntu, Python API, telemetry database and dashboard |
| Simulation | Python orbit/environment simulator with hardware-in-the-loop interface |
| Structure | FreeCAD enclosure, custom PCB after breadboard validation |

The final processor, radio, battery and enclosure dimensions depend on measured power, memory, thermal and volume budgets. A 1U-class form factor is a target, not a confirmed fit.

## Proposed requirements and acceptance tests

| ID | Requirement | Verification |
|---|---|---|
| SYS-01 | Operate autonomously for 24 hours under a defined bench power profile | Endurance test with logs |
| COM-01 | Recover from a simulated 10-minute link outage | Confirm queued alerts survive and transmit after reconnection |
| AI-01 | Evaluate wildfire detection on unseen imagery | Report precision, recall, F1, false alarms and inference latency; establish thresholds after baseline |
| EPS-01 | Enter safe mode below a configurable battery threshold | Inject low-voltage telemetry; verify payload shutdown |
| ADCS-01 | Demonstrate single-axis pointing within a provisional ±5° tolerance | Measure against an independent reference on a test rig |
| FSW-01 | Recover from a simulated payload process crash | Watchdog/restart test; verify logs and safe behavior |
| DATA-01 | Preserve observation metadata across restart | Power-cycle test and queue integrity check |

## Development roadmap

| Phase | Target | Deliverable |
|---|---|---|
| 0 | Weeks 1–2 | Mission requirements, architecture, interfaces, preliminary budgets |
| 1 | Months 1–2 | Flight controller, sensor telemetry, serial ground station |
| 2 | Months 3–4 | Image dataset, AI baseline, onboard inference, persistent alert queue |
| 3 | Months 5–6 | Power monitoring, safe mode, radio link and simulated contact windows |
| 4 | Months 7–8 | Single-axis attitude control, enclosure CAD, integration |
| 5 | Months 9–10 | Hardware-in-the-loop mission simulator, fault injection |
| 6 | Months 11–12 | Endurance testing, final demonstration, documentation and optional PCB revision |

## Software design

Flight modes: BOOT, STANDBY, OBSERVE, DOWNLINK, SAFE.

Keep safety-critical power monitoring and watchdog behavior independent of the AI payload. Use a versioned message protocol with sequence numbers, timestamps, checksums and acknowledgments. Store observations persistently and deduplicate received messages.

The AI baseline should distinguish smoke/fire from confusing scenes such as clouds, haze and bright terrain. Split datasets by event or geography to avoid leakage. Start with RGB imagery; operational orbital detection would require suitable spectral bands, optics, resolution and validated performance. Do not treat model output as a confirmed emergency.

## Proposed repository layout

```text
embersat/
  README.md
  docs/
    requirements.md
    architecture.md
    interfaces.md
    budgets.md
    test-plan.md
  firmware/
  payload/
  ground_station/
  simulator/
  hardware/
    cad/
    pcb/
  tests/
  data/
    README.md
```

## First sprint

- [x] Create Git repository and directory structure.
- [ ] Write mission requirements and interface definitions.
- [ ] Select flight-controller development board from available hardware.
- [ ] Define a telemetry packet containing timestamp, sequence, temperature, voltage and operating mode.
- [ ] Implement a Python ground-station receiver and local logging.
- [ ] Demonstrate a 30-minute telemetry run and a disconnect/reconnect test.
- [ ] Record results and open issues before purchasing additional hardware.

## Budget and constraints

Initial planning estimate: $200–$400 for a basic bench prototype, assuming access to a development computer and basic tools. A compact integrated build with reaction wheels, radio, custom boards or thermal imaging may exceed $1,000. These are estimates, not verified supplier quotes.

Use protected batteries and current-limited bench supplies. Follow applicable radio rules and use wired or simulated links until compliant transmission is established. Do not expose the prototype to vacuum, extreme temperatures or launch loads without appropriate facilities.

## Definition of success

A repeatable ground demonstration in which the prototype receives a mission, processes wildfire test imagery, prioritizes an alert, survives a simulated communications outage, delivers the queued observation, and responds safely to injected power or software faults.

## Status

Planning only. No hardware, model accuracy, flight readiness or test results have been verified. Component selections, project name, schedule and numeric acceptance targets are provisional.
