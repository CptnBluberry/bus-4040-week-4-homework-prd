# bus-4040-week-4-homework-prd

Product Requirements Document for the CBE Speaker & Event Management System

## Quick Links
- [Main PRD](./PRD.md) - The complete product requirements
- [PRD Update Log](./PRD-update-log.md) - Changes made based on data analysis
- [Client Questions](./PRD-client-questions.md) - Questions for the client and responses

## What's New (December 16, 2026)

The PRD has been updated to **Version 0.4 - Week 5 Client Feedback Incorporated**:

### Key Changes from Client Interview
1. **FR-16 (Export Format)** - Confirmed: PDF only (not Word, not CSV)
2. **FR-07 (Duplicate Detection)** - Clarified: Same person with different titles = one person
3. **FR-09 (Search)** - Enhanced: Search by any combination of name, year, company, topic
4. **Assumptions A1, A4, A5, A6, A7** - All confirmed with client

### What We Learned in Week 5
- **Current workflow**: Client just manually searches through random files (no system)
- **User count**: One person (program coordinator)
- **Output format**: PDF for distribution
- **Search flexibility**: Could know name, year, company, or topic - any combination
- **One person rule**: Same speaker with different titles/organizations = one record
- **No integrations**: Standalone tool, no app connections needed
- **Pain point**: Time/friction from manual file-searching (no specific catastrophic failure)

### Still Option C (Hybrid)
The core strategy remains: build the useful Rolodex first, add automation later.

### What You'll Build in v1
✅ Import historical data (common layouts)  
✅ Speaker search by name, year, company, topic  
✅ View complete speaker history  
✅ Add/edit/delete records manually  
✅ Manual duplicate review (one person = one record)  
✅ Export schedules to PDF  
✅ Backup/restore  
✅ Privacy filtering  
✅ Basic program/year grouping  

### Deferred to v2
⏳ Automated duplicate detection  
⏳ Topic normalization  
⏳ Complex analytics  
⏳ All layout families  
⏳ Multiple export formats  

## Project Context

This is an **independent project** breaking off from the team's "Goshawk" project. The PRD leverages the team's data analysis work to create a more informed requirements document.

### Data Source
- 41 agenda files from CBE (39 .docx, 2 .pdf)
- Covers 2016-2026 across three programs:
  - Energy Executive Course (EEC)
  - Energy Executive Summit
  - Legislative Energy Horizon Institute (LEHI)

## Status

| Field | Value |
|-------|-------|
| Status | Updated - Week 5 Client Feedback Incorporated |
| Version | 0.4 |
| Last Updated | December 16, 2026 |
| Next Milestone | Week 6 - Begin Implementation |

## Week-by-Week Plan

### Week 4 (Current)
- ✅ Analyze historical data findings
- ✅ Update PRD with real-world complexity
- ✅ Shift to Option C (Hybrid: Core First, Advanced Later)
- ✅ Refine requirements for independent development
- ⏳ Prepare for client meeting

### Week 5 ✅ (Complete)
- ✅ Presented updated PRD to client
- ✅ Got answers to open questions (Q1, Q4, Q5, Q6, Q7)
- ✅ Confirmed: single user, PDF export, flexible search, one-person-one-record
- ✅ Finalized PRD based on client feedback

### Week 6 (Next)
- Begin implementation planning
- Set up database schema (with aliases, but no auto-detection)
- Build import service for 2-3 most common formats
- Implement manual duplicate review workflow
- Focus on core speaker lookup functionality

## Repository Structure

```
bus-4040-week-4-homework-prd/
├── PRD.md                    # Main product requirements document
├── PRD-client-questions.md   # Client questions and responses
├── PRD-update-log.md         # Detailed changelog for PRD updates
├── README.md                 # This file
└── .gitignore                # Git ignore rules
```

## Getting Started

1. Read the [PRD.md](./PRD.md) to understand the product
2. Review [PRD-update-log.md](./PRD-update-log.md) to see what changed and why
3. Check [PRD-client-questions.md](./PRD-client-questions.md) for client context
4. Prepare questions for Week 5 client meeting
