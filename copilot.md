# Copilot Instructions & Project Context

> **IMPORTANT**: This file must be updated after every conversation session to maintain continuity across conversations. AI assistants should read this file at the start of each session and update it at the end.

---

## Project Overview

| Field | Value |
|-------|-------|
| **Project Name** | IITMPravartak DFIR Platform |
| **Our Team** | Sanrove |
| **Client** | IITMPravartak |
| **Client Contact** | TBD |
| **Our Contact** | Sidharthan Rajendran (Sidharthan.CR@sanrove.com) |
| **Start Date** | 10 April 2026 |
| **Target Completion** | TBD |
| **Status** | Not Started |

### What This Project Is
Digital Forensics and Incident Response (DFIR) platform development — end-to-end tooling for forensic investigation, evidence management, incident triage, and response automation

### Key Business Problem
Need a comprehensive DFIR platform to streamline digital forensic investigations, automate incident response workflows, manage chain-of-custody for digital evidence, and accelerate threat containment and remediation

---

## Repository Structure

```
├── copilot.md                          # AI context & project state (THIS FILE — read first)
├── README.md                           # Project overview for repo visitors
├── .gitignore
│
├── CUSTOMER_INTERACTIONS.md            # Log of client Q&A, decisions, clarifications
├── TIMELINE.md                         # Project timeline with dates and client touchpoints
├── DATA_UNDERSTANDING.md               # Our understanding of requirements and data landscape
│
├── client_data/                        # Original client-provided documents (DO NOT MODIFY)
│
└── (additional directories as project grows)
```

---

## Key Documents

| Document | Purpose |
|----------|---------|
| `CUSTOMER_INTERACTIONS.md` | All client Q&A, decisions, and clarifications |
| `TIMELINE.md` | Project timeline with dates and client touchpoints |
| `DATA_UNDERSTANDING.md` | Our understanding of requirements and data landscape |
| `client_data/` | Folder containing all client-provided files (read-only) |

---

## Key Technical Details

### Core Requirements
- Forensic evidence collection and chain-of-custody tracking
- Incident triage and severity classification
- Automated incident response playbooks and workflows
- Disk, memory, and network forensic analysis capabilities
- Timeline reconstruction and artifact correlation
- Case management and reporting dashboard
- Integration with SIEM and threat intelligence feeds
- Role-based access control and audit logging

### Technology Stack
- **Frontend**: TBD
- **Backend**: TBD
- **Database**: TBD
- **AI/ML**: TBD
- **Hosting**: TBD

### Key Formulas / Business Logic
[Document any critical business logic, formulas, or rules here as they are discovered]

---

## Confirmed Decisions

| Date | Item | Decision |
|------|------|----------|
| 10 April 2026 | Project initialized | Repository created, initial structure set up |

---

## Open Questions

| # | Question | Asked On | Priority | Status |
|---|----------|----------|----------|--------|
| 1 | | | Critical / Important / Nice-to-have | Open |

---

## Communication

| Channel | Purpose |
|---------|---------|
| **TBD** | Primary communication |
| **Calls** | Milestone checkpoints only (not weekly unless required) |

### Key Contacts
- **IITMPravartak**: TBD
- **Sanrove**: Sidharthan Rajendran (Sidharthan.CR@sanrove.com)

---

## Repository

| Field | Value |
|-------|-------|
| **GitHub** | git@github.com-sidharthancr:sidharthancr/iitmpravartak-dfir-platform.git |
| **Account** | sidharthancr |
| **SSH Key** | ~/.ssh/id_rsa_sidharthancr (Host alias: github.com-sidharthancr) |

---

## Session History

### Session: 10 April 2026
**Topic**: Project initialization
**Summary**: Created project repository with standard structure. Ready for initial client data and requirements analysis.
**Decisions**: Repository structure established.
**Files Changed**: All files (initial scaffold)
**Next Steps**: 
- Add client-provided data to `client_data/`
- Analyze data and fill `DATA_UNDERSTANDING.md`
- Log first client interaction in `CUSTOMER_INTERACTIONS.md`
- Create timeline in `TIMELINE.md`

---

## Rules for AI Assistants

1. **Read this file first** at the start of every session
2. **Update this file last** at the end of every session
3. **Never use individual names** in client-facing documents — use team names only (Sanrove / IITMPravartak)
4. **Log all client interactions** in `CUSTOMER_INTERACTIONS.md`
5. **Keep documents Word/PDF-friendly** — no ASCII art, no complex markdown that won't render
6. **Be concise in client-facing docs** — clients don't want jargon or frameworks (e.g. no RACI)
7. **Use specific dates** in timelines, not "Week 1, Week 2"
8. **Track all open questions** — mark answered immediately when resolved
9. **Reference correct file paths** — documents are organized as shown in Repository Structure
10. **Client data is read-only** — never modify files in `client_data/`

---

**Last Updated**: 10 April 2026
