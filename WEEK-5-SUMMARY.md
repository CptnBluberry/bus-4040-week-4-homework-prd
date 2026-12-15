# Week 5 Client Meeting Summary

## Date: December 16, 2026

---

## Client Answers Received

### Q1: Current System
**Question:** Before now, did you use any other software or system to keep track of these programs and speakers?

**Answer:** They just look through all their random files manually. No existing system at all.

**Impact:** Confirms we're building from scratch. No migration complexity.

---

### Q4: Duplicate Handling
**Question:** If someone spoke in 2018 as a utility VP and in 2024 as a consultant — in your files, is that one person or two? What made it look that way?

**Answer:** One person. You'd recognize them by name and context.

**Impact:** 
- FR-07 clarified: Same person with different titles = one record
- Database needs to support name aliases but treat as single entity
- Manual merge workflow should combine records with different titles/orgs

---

### Q5: Output Format
**Question:** When a schedule is finished, what do you hand out or send — and in what format do those documents actually end up?

**Answer:** PDF. That's the final distribution format.

**Impact:**
- FR-16 confirmed: PDF export only (not Word, not CSV, not multiple formats)
- Simplifies v1 scope - one export target
- PDF generation library needed (e.g., iTextSharp, QuestPDF, or similar)

---

### Q6: Search Flexibility
**Question:** When you look up a past speaker, what do you usually already know about them — just the name, or the company, the year, the topic?

**Answer:** Could be any of the above - sometimes just a partial name, sometimes name + year, sometimes company.

**Impact:**
- FR-09 enhanced: Search by ANY combination of fields
- Must support: name, year, company, topic, program
- Must handle partial matches (e.g., "Dick" finds "Richard")
- Search results return all matches regardless of which fields used

---

### Q7: Pain Points
**Question:** Tell me about the last time a planning task on these programs went wrong or took longer than it should have. What happened?

**Answer:** Didn't give a straight answer.

**Interpretation:** The current file-searching process is just frustrating and time-consuming, but no specific catastrophic failure was cited. The pain is cumulative friction, not a single breaking point.

**Impact:**
- Focus on speed and ease of use
- "Find speaker in under 60 seconds" is the success metric
- Don't over-engineer for edge cases that never happen

---

## Questions Still Unknown

- **Q2:** Specific analyses performed today (FR-12 remains "Could" - basic only)
- **Q3:** Multiple users/integrations (confirmed single user, no integrations)
- **Cancellation workflow:** How they handle cancellations (FR-08 remains "Could")

---

## Requirements Confirmed/Updated

| Requirement | Status | Change |
|---|---|---|
| FR-07 | Should | Clarified: same person = one record even with title changes |
| FR-09 | Must | Enhanced: search by any combination of name, year, company, topic |
| FR-16 | Must | Confirmed: PDF export only |
| A1 | Confirmed | Single user |
| A4 | Confirmed | Single-user-per-machine, no collaboration |
| A5 | Confirmed | PDF export, no external system compatibility |
| A6 | New | Same person with different titles = one person |
| A7 | New | No integrations required |

---

## What This Means for Week 6

### Database Schema
- `Speakers` table with unique ID
- `SpeakerAliases` table for name variants
- `SpeakerHistory` linking speakers to events (handles title/org changes)
- No complex ML tables needed for v1

### Search Implementation
- Full-text search across name, company, topic fields
- Support partial matches (LIKE queries or similar)
- Filter by year, program, company
- Return all matches regardless of search field used

### Export
- PDF generation library
- Template for schedule document
- One format to perfect (not multiple formats)

### Duplicate Workflow
- Manual review interface
- Show potential duplicates side-by-side
- Merge button combines records, preserves history
- Rule: same name = one person (user confirms)

---

## Risk Assessment

| Risk | Likelihood | Mitigation |
|---|---|---|
| Client wants Word export later | Low | PDF is confirmed, but can add Word in v2 |
| Search performance with 41 files | Low | Small dataset, simple queries will be fast |
| Duplicate merging is complex | Medium | Manual workflow in v1, keep it simple |
| Cancellation workflow undefined | Low | FR-08 is "Could" - defer if time runs short |

---

## Success Criteria for v1

1. ✅ Client can search for any speaker and get results in under 2 seconds
2. ✅ Client can export a schedule to PDF in under 30 seconds
3. ✅ Client can add/edit/delete records without technical support
4. ✅ Client can find a speaker's complete history (all events they spoke at)
5. ✅ Client can backup and restore the entire dataset

---

## Next Steps: Week 6

1. **Database Design** - Finalize schema with Speaker, Session, Event, Alias tables
2. **Tech Stack Selection** - Choose framework, database, PDF library
3. **Import Service** - Build parser for 2-3 most common layout families
4. **Search UI** - Implement flexible search with partial matching
5. **Duplicate Review** - Build manual merge workflow

---

*Last Updated: December 16, 2026*
