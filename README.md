# Offline-First Multi-Tenant SHEQ & ISO Compliance Platform

![React](https://img.shields.io/badge/React-TypeScript-blue)
![Vite](https://img.shields.io/badge/Build-Vite-646CFF)
![Supabase](https://img.shields.io/badge/Backend-Supabase-3ECF8E)
![ISO Standards](https://img.shields.io/badge/Compliance-ISO%209001%20%7C%2014001%20%7C%2045001-success)

A multi-tenant Progressive Web Application (PWA) built to digitize construction and industrial Safety, Health, Environment, and Quality (SHEQ) workflows, enforce role-based governance, and generate audit-ready PDF documentation in low-connectivity environments.

🔗 **[Live Interactive Demo]([https://your-netlify-demo-link.netlify.app](https://musical-bombolone-69fce9.netlify.app//))** | 📄 **[Sample Generated Audit Pack](<img width="896" height="1200" alt="Inspection Report" src="https://github.com/user-attachments/assets/d77fba6e-f163-45c9-8c48-16743f5ed89d" />
)**

---

## 🎯 Problem Statement
Field operations frequently rely on paper checklists, static HIRA spreadsheets, and manual photo compilation—creating traceability gaps during ISO 9001, 14001, and 45001 audits and delaying Corrective and Preventive Action (CAPA) closures.

## ⚙️ Core Architecture & Features
* **8-Level Role-Based Access Control (RBAC):** Enforces tenant isolation and granular permissions across System Admins, Organization Owners, SHEQ Managers, Site Supervisors, Auditors, and Subcontractors via Supabase Row-Level Security (RLS).
* **Offline-First Field Execution:** 6 structured inspection checklists and 3 live registers (Chemical Safety, Fire Equipment, and Training/DSTI logs) with local caching and automatic background sync.
* **Dynamic HIRA Builder:** Standardized Hazard Identification and Risk Assessment module with automated risk-matrix scoring (pre- and post-control).
* **One-Click PDF Audit Engine:** Compiles timestamped inspection entries, digital signatures, and embedded site photographs into formatted client/auditor reports.

## 📸 Screenshots
| Executive Compliance Dashboard | Mobile Inspection & HIRA Workflow |
| :---: | :---: |
| ![Dashboard](<img width="1376" height="768" alt="App Dashboard" src="https://github.com/user-attachments/assets/b7785a15-ec2d-43a5-9260-8bcf6ad37795" />
) | ![Mobile Checklist](<img width="768" height="1376" alt="Mobile checklist" src="https://github.com/user-attachments/assets/951affdc-0780-4351-b78b-c5bbd37d9bb8" />
) |

## 🗂️ Repository Structure
```text
├── docs/                   # Sanitized sample PDF audit pack & RBAC matrix diagram
├── schema/                 # PostgreSQL / Supabase table definitions & RLS policies
├── src/                    # Frontend React + TypeScript components & offline sync hooks
└── assets/                 # UI screenshots
