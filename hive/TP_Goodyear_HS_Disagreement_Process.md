# TalkingParents Transcript Screenshot Process
## Goodyear High School Disagreement Excerpts

**Date:** 2026-11-16  
**Source:** TalkingParents Complete Message Record (YXCQW7HK332452GT.pdf)  
**Output:** Goodyear_HS_Disagreement_Screenshots.pdf

## Steps to Reproduce

1. Identify relevant pages via search:
   - Page 61 (Jan 15 & Jan 16, 2026)
   - Page 72 (March 31, 2026)
   - Page 73 (March 31, 2026)
   - Page 30 (June 25, 2026)

2. Extract pages as PNG:
```bash
pdftoppm -png -r 150 -f 30 -l 30 transcript.pdf /tmp/tp_pages/p30
pdftoppm -png -r 150 -f 61 -l 61 transcript.pdf /tmp/tp_pages/p61
pdftoppm -png -r 150 -f 72 -l 72 transcript.pdf /tmp/tp_pages/p72
pdftoppm -png -r 150 -f 73 -l 73 transcript.pdf /tmp/tp_pages/p73
```

3. Crop relevant message blocks (coordinates approximate for 1275x1650 pages):
   - Jan 15: (50, 200, 1225, 700)
   - Jan 16: (50, 1100, 1225, 1450)
   - March 31 (p72): (50, 150, 1225, 550)
   - March 31 (p73): (50, 650, 1225, 1000)
   - June 25: (50, 650, 1225, 1100)

4. Compile into multi-image PDF (2-3 per page) using reportlab.

## Key Statements Captured
- "I did not agree to Trysten attending Goodyear High School..."
- "I DID NOT agree to Goodyear High School..."
- "You are well aware I did not agree to Goodyear High School..."
- "Again, I never agreed to Goodyear HS..."
- "NOWHERE does it say GOODYEAR HIGH SCHOOL."
