# TalkingParents Transcript Screenshot Extraction Process

**Purpose:** Extract and crop specific message blocks from any pages of the TalkingParents complete message record PDF and compile them into a clean multi-image PDF.

**Source file:** TalkingParents Complete Message Record (e.g. YXCQW7HK332452GT.pdf)

## Steps

### 1. Identify pages
Use `pdf_search` or manual review to find the page numbers containing the target messages.

### 2. Extract pages as high-resolution PNG
```bash
mkdir -p /tmp/tp_pages
pdftoppm -png -r 150 -f PAGE -l PAGE "transcript.pdf" /tmp/tp_pages/pPAGE
```
Repeat for each page number. Pages are 1275×1650 px at 150 dpi.

### 3. Crop the relevant message block
Open the PNG and crop to the message. Typical crop boxes (adjust as needed):
- Upper message: `(50, 150–250, 1225, 550–750)`
- Mid-page message: `(50, 600–800, 1225, 1000–1200)`
- Lower message: `(50, 1000–1100, 1225, 1400–1500)`

```python
from PIL import Image
img = Image.open("/tmp/tp_pages/pPAGE.png")
cropped = img.crop((left, top, right, bottom))
cropped.save("/tmp/tp_pages/pPAGE_crop.png")
```

### 4. Compile cropped images into a multi-image PDF
Fit 2–3 crops per page using reportlab:
```python
from reportlab.lib.pagesizes import letter
from reportlab.pdfgen import canvas
from reportlab.lib.utils import ImageReader

c = canvas.Canvas("output.pdf", pagesize=letter)
w, h = letter
# ... drawImage calls with scaled dimensions ...
c.save()
```

### 5. Verify
Open the output PDF and confirm each cropped block matches the original transcript page and contains only the intended message (no added text).

## Notes
- Keep crops tight around the message block only.
- Preserve the TalkingParents page footer if authenticity is required.
- For multiple pages, process in chronological order.
- Output should contain only the cropped screenshots — no labels or commentary.
