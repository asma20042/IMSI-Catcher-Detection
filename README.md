<div align="center">

# IMSI Catcher Detection

[![Research Paper](https://img.shields.io/badge/Read_Full_Research_Paper-PDF-B31B1B?style=for-the-badge&logo=adobeacrobatreader&logoColor=white)](./IMSI_Catcher_Report.pdf)

**What if the network ID looks familiar, but the connection behaves differently?**

![5G lab](https://img.shields.io/badge/5G-Virtual_Lab-087f8c?style=flat-square)
![Python detector](https://img.shields.io/badge/Python-Detector_V2-3564a1?style=flat-square)
![Method](https://img.shields.io/badge/Detection-8_explainable_rules-7254b3?style=flat-square)

[Lab results](#lab-results) · [Architecture](#architecture) · [Detection logic](#detection-logic) · [Research limits](#research-limits)

</div>

A simulated phone tries to join a 5G network. In one session, registration succeeds. In another, authentication fails. **How much can we learn from the phone’s side of the exchange?**

I built a virtual 5G lab to study that question. My Python detector reads device logs, checks eight indicators, and explains which events raised the score. The goal is to spot behavior worth investigating when looking for rogue base stations, including possible IMSI catchers.

## Lab results

| Session | Evidence | Score | Severity |
| :--- | :--- | ---: | :--- |
| Normal registration | Fresh lab run | **0 / 100** | 🟢 Low |
| Barred cell | Archived replay | **30 / 100** | 🟠 Medium · partial coverage |
| Controlled authentication mismatch | Archived replay | **100 / 100** | 🔴 High |

> [!IMPORTANT]
> The most revealing result was **30/100**. The barred-cell log left some checks unanswered. Reporting partial coverage lets the reader distinguish “the check passed” from “the log never gave us enough evidence to run it.”

The authentication mismatch produced 105 raw points. The detector caps the displayed score at 100. A score of 100 means the rules reached their ceiling. It does **not** mean a 100% probability of an IMSI catcher.

## Architecture

Three Ubuntu virtual machines on Proxmox separate the phone, the base station, and the core network.

```mermaid
flowchart TD
    UE["VM 3 · UERANSIM UE<br/>Simulated phone"] <-->|Simulated radio link| BS["VM 2 · UERANSIM gNB<br/>5G base station"]
    BS <-->|NGAP signaling| Core["VM 1 · Open5GS<br/>5G core"]
    UE -->|Device logs| D["Python detector V2"]
    D --> R["Severity · Triggered rules · Evidence coverage"]
    R --> UI["Dashboard"]
    R --> T["Optional Telegram alert"]
    style D fill:#103b46,color:#ffffff,stroke:#29c6b7
```

The core and base station make the experiment possible. The detector gets its evidence from the **user equipment (UE)**, the simulated phone. That choice defines what the detector can see and where it has blind spots.

## Detection logic

| Question | Indicators |
| :--- | :--- |
| Does the network match the expected environment? | Network identity · Tracking-area consistency |
| Does registration follow the expected pattern? | Registration sequence · Registration bursts |
| Did the connection reach the expected security steps? | Security-procedure consistency · Authentication failure |
| Could a familiar identity hide unusual behavior? | Possible identity mimicry · Cell-selection anomaly |

### Follow the score

In a synthetic test, a tracking-area mismatch contributed **45 points**. A burst of registration attempts contributed **15**. When both appeared together, the detector reported **60**. An analyst can trace each point back to a specific observation.

<details>
<summary><strong>Inspect all four synthetic tests and the rule checks</strong></summary>

| Synthetic input | Score |
| :--- | ---: |
| Registration burst | 15 |
| Unknown network identity | 30 |
| Tracking-area mismatch | 45 |
| Tracking-area mismatch + registration burst | 60 |

The detector also matched the expected outcomes in **5 of 5** registration-burst boundary cases and **6 of 6** cases combining registration and security rules. These checks test rule behavior. Measuring real-world detection accuracy would require independent, labeled observations.

</details>

## Research limits

An IMSI catcher targets a subscriber’s International Mobile Subscriber Identity. This project studies warning signs in a **software-only 5G environment**. It does not collect identities from nearby phones or establish that a physical transmitter is malicious.

A legitimate network can experience authentication failures, and a familiar network identifier alone cannot establish trust. The score helps decide which session deserves closer inspection.

### Next experiment

Can an anomaly model catch unusual combinations that fixed rules miss? I plan to compare the current rules with a hybrid approach using **Isolation Forest**, tracking false alarms and whether each alert remains explainable. This is future work.

---

**Asma’a Yahya Fathalla** · [@asma20042](https://github.com/asma20042)  
Networks and Information Security · An-Najah National University · Palestine

Built with [Open5GS](https://open5gs.org/) and [UERANSIM](https://github.com/aligungr/UERANSIM).  
Results from my research project *IMSI Catcher Detection Using Cellular Network Anomaly Analysis: A Virtualized 5G Proof-of-Concept*.
