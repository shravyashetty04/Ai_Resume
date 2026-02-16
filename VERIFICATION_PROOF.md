# Proof + Submission System — Verification Steps

## Shipped Status Logic

Status badge shows **"Shipped"** ONLY when all three conditions are met:

1. **All 8 steps completed**
   - Personal Info (name + email)
   - Summary (>50 chars)
   - Education (≥1 entry)
   - Experience (≥1 with bullets)
   - Projects (≥1)
   - Skills (≥5 total)
   - Links (GitHub or LinkedIn)
   - Preview & Export (ATS score > 0)

2. **All 10 checklist tests passed**
   - Name, Email, Summary, Education, Experience, Projects, Skills, Links, ATS score, Proof links valid

3. **All 3 proof links provided (valid URLs)**
   - Lovable Project Link
   - GitHub Repository Link
   - Deployed URL

Otherwise status shows **"In Progress"**.

---

## Verification Steps

### 1. Shipped logic works
1. Go to `/builder`, click "Load Sample Data"
2. Go to `/proof` — Status badge: **In Progress**
3. Fill all 3 proof links with valid URLs:
   - Lovable: `https://lovable.dev/example`
   - GitHub: `https://github.com/user/repo`
   - Deployed: `https://example.com`
4. Status badge should change to **Shipped**
5. "Project 3 Shipped Successfully." message should appear

### 2. Proof validation works
1. Leave Lovable link empty, click "Copy Final Submission"
2. ✓ Error: "URL required"
3. Enter invalid URL `not-a-url`, click Copy
4. ✓ Error: "Invalid URL"
5. Enter valid URLs for all 3 — Copy should succeed and clipboard should contain final submission text

### 3. Step completion overview
1. With empty form — all 8 steps show ○ (incomplete)
2. Load Sample Data — all steps show ✓ (completed)
3. Remove name — Personal Info shows ○

### 4. Copy Final Submission format
1. With valid proof links, click Copy
2. Paste into notepad — should see:
```
------------------------------------------
AI Resume Builder — Final Submission

Lovable Project: https://...
GitHub Repository: https://...
Live Deployment: https://...

Core Capabilities:
- Structured resume builder
- Deterministic ATS scoring
- Template switching
- PDF export with clean formatting
- Persistence + validation checklist
------------------------------------------
```

### 5. localStorage persistence
1. Fill proof links, go to another page, refresh
2. Go back to `/proof` — links should still be present
3. Check DevTools → Application → Local Storage → `rb_final_submission`
