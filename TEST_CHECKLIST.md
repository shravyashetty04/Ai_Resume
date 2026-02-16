# AI Resume Builder — Test Checklist

## Verification Steps

### 1. All form sections save to localStorage
1. Go to `/builder`
2. Fill in Personal Info, Summary, Education, Experience, Projects, Skills, Links
3. Refresh the page (F5)
4. ✓ All fields should be pre-filled from localStorage
5. Check DevTools → Application → Local Storage → `resumeBuilderData`

### 2. Live preview updates in real-time
1. On `/builder`, type in any form field
2. ✓ The right-side preview should update immediately as you type
3. Add/remove education, experience, projects, skills
4. ✓ All sections appear/disappear in preview as expected

### 3. Template switching preserves data
1. Fill in form data
2. Switch between Classic, Modern, Minimal templates
3. ✓ Content stays the same; only layout and typography change
4. ✓ No data loss on template switch

### 4. Color theme persists after refresh
1. On `/builder` or `/preview`, click a color (Navy, Burgundy, etc.)
2. Refresh the page
3. ✓ Selected color should still be active
4. Check DevTools → Local Storage → `resumeBuilderColor`

### 5. ATS score calculates correctly
1. Empty form → Score 0, "Needs Work" (red)
2. Add name → +10
3. Add email → +10
4. Add summary > 50 chars → +10
5. Add 1 experience with bullets → +15
6. Add 1 education → +10
7. Add 5+ skills → +10
8. Add 1 project → +10
9. Add phone → +5
10. Add LinkedIn → +5
11. Add GitHub → +5
12. Summary with "led", "built", etc. → +10
13. ✓ Max score 100, "Strong Resume" (green)

### 6. Score updates live on edit
1. On `/builder` or `/preview`, watch the ATS score
2. Add name, email, etc.
3. ✓ Score updates immediately without refresh
4. ✓ Circular progress animates as score changes
5. ✓ Zone color changes: Red (0–40) → Amber (41–70) → Green (71–100)

### 7. Export buttons work (copy/download)
1. On `/preview`, click "Copy Resume as Text"
2. ✓ Paste in notepad — plain text resume
3. Click "Print / Save as PDF"
4. ✓ Print dialog opens
5. ✓ Toast: "PDF export ready! Check your downloads."

### 8. Empty states handled gracefully
1. Open `/builder` with no data
2. ✓ Preview shows: "Live preview will appear here as you fill the form."
3. ✓ No console errors
4. Empty sections (e.g., no projects) should not show in preview

### 9. Mobile responsive layout works
1. Resize browser to ~375px width or use DevTools device mode
2. ✓ Builder: form and preview stack vertically
3. ✓ Template thumbnails wrap
4. ✓ Preview controls stack
5. ✓ Modern template: sidebar moves above main content

### 10. No console errors on any page
1. Open `/` — no errors
2. Open `/builder` — no errors
3. Open `/preview` — no errors
4. Open `/proof` — no errors
5. ✓ Check DevTools Console — no red errors

---

## Quick ATS Score Reference

| Rule | Points |
|------|--------|
| Name provided | +10 |
| Email provided | +10 |
| Summary > 50 chars | +10 |
| 1+ experience with bullets | +15 |
| 1+ education entry | +10 |
| 5+ skills | +10 |
| 1+ project | +10 |
| Phone provided | +5 |
| LinkedIn provided | +5 |
| GitHub provided | +5 |
| Summary has action verbs | +10 |
| **Max** | **100** |
