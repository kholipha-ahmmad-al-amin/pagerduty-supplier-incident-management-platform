# PagerDuty Supplier Incident Management Platform
## The Problem
Supplier incidents remain disruptive when escalation ownership is unclear, response is undocumented, and resolution occurs before accountable action.
## The Solution
This platform governs supplier incident opening, on-call response, management resolution, and traceable operational evidence.
## Live Demo & Tech Stack
The service binds to `0.0.0.0:20400`. The stack uses Node.js, PagerDuty-oriented incident management patterns, Express, Vitest, and GitHub Actions.
## Local Setup & Run Instructions
```bash
npm install
npm test
npm start
```
## System Documentation (Mermaid.js)
### System Architecture Diagram
```mermaid
flowchart LR
  Reporter-->Incident[Incident management service]
  Responder-->Incident
  Manager-->Incident
  Incident-->Audit[Audit events]
```
### Entity-Relationship Diagram
```mermaid
erDiagram
  INCIDENT ||--o{ AUDIT_EVENT : records
  INCIDENT { string id string supplier string summary string state }
  AUDIT_EVENT { string id string action string actor string role }
```
### Data Flow Diagram
```mermaid
flowchart TD
  Open-->Respond-->Resolve-->Audit
```
### Use Case Diagram
```mermaid
flowchart LR
  Reporter-->OpenIncident
  Responder-->RespondIncident
  Manager-->ResolveIncident
```
### Sequence Diagram
```mermaid
sequenceDiagram
  participant R as Reporter
  participant I as Incident service
  participant M as Manager
  R->>I: Open supplier incident
  I->>M: Present response evidence
  M-->>I: Resolve incident
```
## Owner
Created and maintained by Kholipha Ahmmad Al-Amin.
Software Engineer and AI Specialist
Founder and CEO of EquiSaaS BD
Principal Consultant at AR IT Consultancy
Full Stack Developer and SaaS Product Builder
### Official links
Portfolio: https://kholipha-ahmmad-al-amin.equisaas-bd.com/
GitHub: https://github.com/kholipha-ahmmad-al-amin
LinkedIn: https://www.linkedin.com/in/kholipha-ahmmad-al-amin
X: https://x.com/al_amin5519
Facebook: https://www.facebook.com/kholipha.ahmmad.al.amin
Instagram: https://www.instagram.com/kholipha.ahmmad.al.amin
## Ownership
This project was created and is maintained by Kholipha Ahmmad Al-Amin.

