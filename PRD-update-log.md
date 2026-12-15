# PRD Update Log

## Version 0.3 - Option C (Hybrid Approach) - December 9, 2026

### Strategic Decision
Shifted to **Option C: Core First, Advanced Later** to make the project manageable for independent development while still delivering value.

---

## Key Changes

### 1. FR-07 (Duplicate Detection): Must → Should
- **v1:** Manual duplicate review (user flags, user merges)
- **v2:** Automated detection (fuzzy matching, ML)
- **Why:** Auto-detection is complex; manual works fine for v1

### 2. Topic Normalization: Must → Could
- **v1:** Store titles as-is
- **v2:** Unified topic names across years
- **Why:** Nice-to-have, not critical for speaker lookup

### 3. FR-12 (Analytics): Should → Could
- **v1:** Basic grouping by program/year only
- **v2:** Complex reporting after client specifies needs
- **Why:** Don't over-build features client may not use

### 4. Layout Families Scope Clarified
- **v1:** Handle most common layouts first (EEC grids, Summit grids)
- **v2:** Additional formats as capacity allows
- **Why:** 5+ layouts too ambitious for one person

---

## v1 Scope (This Semester)

**Will Build:**
- ✅ Import historical data (common layouts)
- ✅ Speaker search and lookup
- ✅ Basic CRUD on records
- ✅ Manual duplicate review
- ✅ Export to one format
- ✅ Backup/restore
- ✅ Privacy filtering
- ✅ Basic program/year grouping

**Deferred:**
- ⏳ Automated duplicate detection
- ⏳ Topic normalization
- ⏳ Complex analytics
- ⏳ All layout families
- ⏳ Multiple export formats

---

## Version 0.2 Changes (Data Analysis Integration)

### 1. FR-08 (Cancellations): Should → Could
- No cancellations in 10 years of data
- Kept for future events
- Simple boolean flag

### 2. New Constraint C4: Data Privacy
- Filter phone numbers, Wi-Fi passwords
- These appear in source files but aren't public

### 3. New Section 5.1: Data Complexity Notes
- Documents 5+ layout families
- 39 .docx + 2 PDF files
- Name variants, time format variations
- Shared sessions, source typos, missing years

### 4. Enhanced FR-02
- Removed question marks
- Added name aliases support
- Specified session type field

---

## Priority Summary (v0.3)

**Must (M):** FR-01, FR-02, FR-05, FR-06, FR-09, FR-11, FR-13, FR-14, FR-15, FR-16

**Should (S):** FR-03, FR-04, FR-07 (manual), FR-10, FR-17

**Could (C):** FR-08, FR-12

---

## Why Option C?

1. Working alone (not a team of 3)
2. 1-credit class (not full semester project)
3. Client doesn't know they need analytics yet
4. Duplicate detection is HARD
5. Better to deliver simple, working tool
6. Can always add features later

---

## Files Modified
- PRD.md (v0.3)
- README.md
- PRD-update-log.md (this file)