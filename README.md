# editorial360 - end-to-end editorial & peer-review management system

An editorial workflow and peer-review tracking workspace designed to help resource-constrained Open Access journals manage the publishing lifecycle - from manuscript intake and technical pre-check triage through double-blind peer review, multi-round revisions, integrity checks, and archiving.

> **Open vs. Closed Boundary ("As open as possible, as closed as required"):**  
> Core application source code and live editorial records remain in a private repository to protect blind peer-review integrity and journal confidentiality. This public showcase documents the system architecture and synthetic sample outputs.

## Core Modules & Workflow

1. **Multi-Role Desks (`Triage → Under Review → Revisions → Decisions → Production`):** Role-isolated workspaces for Authors, Peer Reviewers, Handling Editors, Integrity Managers, and Managing Editors.
2. **Peer-Review Tracking & Outreach:** Reviewer invitation dispatch, 1-click accept/decline onboarding, multi-round revision & rebuttal version history, reminder anti-duplicate safeguards, and turnaround tracking.
3. **Integrity & Dossier Screening:** Structured dossier checks, COI/ethics validation, and audit logging prior to editorial assignment.

## Technology Stack

* **Frontend:** Next.js 16 (App Router), React 19, TypeScript, Tailwind CSS v4, Radix UI, Recharts
* **Backend & Storage:** Next.js Route Handlers (Node.js), PostgreSQL & Object Storage, Nodemailer SMTP

## Sample Output

* See [`sample-output/sample-dossier-report.json`](./sample-output/sample-dossier-report.json) for a synthetic, anonymized triage and revision-history dossier generated on a test manuscript.
