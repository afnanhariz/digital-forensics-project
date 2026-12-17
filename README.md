# CSCI 4332: Digital Evidence Forensics Report — "The Framed Hacker"

A group academic digital forensics case-study report prepared for **CSCI 4332 – Digital Evidence Forensics** (Semester II, 2024/2025, Kulliyyah of Information and Communication Technology, IIUM) by **Group Byte**.

> **Academic Case-Study Notice:** This repository contains an academic digital forensics report based on a simulated investigation scenario (*Case No. CF-2025-007 / Report No. FR-2025-007*), not a real-world criminal case or live forensic disk/evidence dump.

## Investigation Overview & Artifacts Analyzed
* **Chain of Custody & Acquisition:** Documented evidence handling for a simulated target laptop (`LAPTOP-001`) and write-blocked acquisition/hash verification workflow (`SHA-256`).
* **Tools & Techniques Referenced:** Autopsy, Wireshark, Hex Workshop, and forensic imaging/analysis concepts across NTFS artifacts, logs, network traffic, and email headers.
* **Key Evidentiary Areas Covered:**
  * **Webcam Activation Logs:** Reviewed chronological activation entries and script timestamps (`spycam.exe` / log records).
  * **Video File Recovery & Analysis:** Examined partial recovery and frame inspection notes (`office_night.mp4`).
  * **Network / VPN Log Correlation:** Analyzed logged tunnel drop/leak events and associated IP indicators (`10.0.0.5`).
  * **Email Header & Metadata Review:** Inspected sender headers, routing details, and account attribution clues.
* **Limitations & Recommendations:** Highlighted practical forensic constraints (such as deep file corruption, unseized devices, and encrypted/incomplete metadata) alongside follow-up investigation and security recommendations.

## Team & Course Context
* **Course:** CSCI 4332 – Digital Evidence Forensics (Semester II, 2024/2025), IIUM
* **Group:** Group Byte
* **Team Members:** Muhammad Izzmir Danish Bin Zulkifli, Muhammad Ridhwan Irfan Bin Nur Rashid, Muhammad Afnan Hariz Bin Abdul Kahar, Muhammad Uzair Bin Mohammad Zakir
* **Lecturer:** Asst. Prof. Dr. Andi Fitriah Binti Abdul Kadir

* 🎬 **[CSCI 4332 Digital Evidence Forensics — "The Framed Hacker" (Video Walkthrough)](http://www.youtube.com/watch?v=4oojsAsBtlw)** *(Group Byte, IIUM)* — Produced the case-study presentation video (with help from Uzair) illustrating the forensic timeline, logs, network traces, and digital evidence findings.
