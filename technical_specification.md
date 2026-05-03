# Technical Specification: SIM-Medical ID & AI ER Orchestration System

## 1. Problem Overview
In emergency medicine, the "Golden Hour" is often lost due to:
*   **Identification Failure:** Unconscious patients cannot provide identity or history.
*   **Information Asymmetry:** Critical data (allergies, meds) is siloed in external EMRs.
*   **Operational Bottlenecks:** Manual triage and resource allocation lead to ER overcrowding and delays in life-saving scans/labs.

## 2. System Architecture
The system is divided into four integrated modules:

### A. Registration Module (Telecom Side)
*   **Input:** Citizen PII (Name, DOB, etc.) + Medical Metadata (Blood type, Allergies, Chronic conditions) + Biometric (Fingerprint).
*   **Storage:** Data is AES-256 encrypted and written to the **SIM Card's Secure Element (SE)**.
*   **Protocol:** Uses **NFC (Near Field Communication)** or **SIM Toolkit (STK)** for data writing.

### B. Emergency Access Module (Ambulance/ER Side)
*   **Trigger:** Doctor/Paramedic uses a "Medical Bypass" on the patient's phone.
*   **Authentication:** Patient's fingerprint + Doctor's authorized credentials.
*   **Data Retrieval:** 
    *   **Primary:** Local read from SIM via NFC (Offline capable).
    *   **Secondary:** QR Code generation for instant transfer to Hospital Information System (HIS).

### C. AI Triage & Orchestration Engine (The "Brain")
*   **Input Vector:** `[Patient_History] + [Emergency_Motif] + [RealTime_Hospital_Resources]`
*   **Logic:**
    *   **Specialty Paging:** NLP-based mapping of motif to medical specialties (e.g., "Chest Pain" + "History of CAD" -> Page Cardiology).
    *   **Diagnostic Suggestion:** Expert system suggests specific Labs (Bilan) and Scans (CT/MRI) based on clinical guidelines.
    *   **Priority Queueing:** Automatically flags demands as "URGENT" in the radiology/lab queue.

### D. Data Lifecycle & Privacy
*   **Temporary Record:** A "Central Box" (Virtual Dashboard) creates a temporary instance of the patient's record.
*   **Auto-Purge:** Triggered upon `Discharge`, `Transfer`, or `Death` status update.
*   **Encryption:** End-to-end encryption (E2EE) from SIM to Hospital Terminal.

## 3. Technical Stack (Suggested)
*   **Mobile App (Doctor/Ambulance):** React Native or Flutter (for NFC/Biometric API access).
*   **Backend/Central Box:** Node.js or Python (FastAPI) for high-concurrency handling.
*   **AI Engine:** 
    *   **NLP:** Small Language Model (SLM) like Llama-3-8B or a Rule-Based Expert System for deterministic medical logic.
    *   **Optimization:** Linear Programming for bed/resource allocation.
*   **Database:** Redis (for fast, temporary in-memory storage) + PostgreSQL (for audit logs, anonymized).
*   **Interoperability:** HL7 FHIR for data exchange with existing hospital systems.

## 4. Implementation Workflow (The "Happy Path")
1.  **Ambulance:** Paramedic enters "Motif" (e.g., Stroke symptoms) -> System checks hospital bed availability -> Hospital confirms.
2.  **Arrival:** ER Doctor taps phone -> Fingerprint scan -> Medical history appears + QR Code generated.
3.  **Triage:** Doctor scans QR -> AI suggests "Neurology Page" + "Head CT Scan" + "Blood Glucose Lab".
4.  **Execution:** Demand hits Radiology top-of-list -> Scan completed -> Result pushed to Central Box.
5.  **Conclusion:** Patient stabilized/transferred -> Data purged from Central Box.

## 5. Key API Endpoints (Draft)
*   `POST /api/v1/emergency/identify`: Receives encrypted SIM payload + Fingerprint hash.
*   `POST /api/v1/triage/suggest`: Takes motif + history; returns suggested specialties and diagnostics.
*   `PATCH /api/v1/resources/queue`: Updates priority of a scan/lab demand.
*   `DELETE /api/v1/patient/session`: Purges temporary data.

---
**Note for Developers:** Focus on the **NFC-to-QR** flow and the **AI Suggestion Logic** for the MVP. These are the most "demo-able" parts of the solution.
