# OCR Pipeline

Reading an Indian ID card from a phone photo is harder than it looks: laminated cards glare, passbooks are faint, and cheap sensors soften small print. The pipeline is built around that — a cheap first pass that usually succeeds, and progressively more aggressive passes that only run when it doesn't.

All of it runs on-device through **ML Kit Text Recognition**. The default recognizer is the **Latin** model; when a scan has no usable Latin-script name the pipeline runs a fallback pass with the **Devanagari** model (`play-services-mlkit-text-recognition-devanagari`) and merges the Hindi name facts. Nothing is uploaded.

---

## The adaptive pipeline

`Ocr.adaptiveBest(bitmap)` runs passes in order and stops as soon as the text is good enough.

| Pass | What it does | Why |
|---|---|---|
| 1. Plain | Full-resolution recognition, max side **3000 px** | Works for clean scans; also the fastest |
| 2. Contrast | Boosted contrast via a colour matrix | Faint grey print — old passbooks, worn Aadhaar |
| 3. Binarize | Otsu threshold to pure black and white | Laminated PAN with glare, washed-out scans |
| 4. Rotate | 90° / 180° / 270° variants | Photos taken sideways — ML Kit needs upright text |

### The quality gate

After each pass the text is scored. It is considered *good enough* — and the remaining passes are skipped — when any of these hold:

- a **valid Aadhaar number** (4-4-4 digits that pass the Verhoeff checksum),
- a **valid-looking PAN** (`AAAAA9999A`),
- several plausible dates, or
- a high alphanumeric character count (early-exit threshold is **60**).

In practice this is the biggest win in the whole pipeline: on a clean document pass 1 exits immediately, cutting inference time by roughly half to two thirds on the device, while difficult documents still get the full escalation chain.

Resolution matters too — the maximum side fed to ML Kit was raised from 2400 px to **3000 px** specifically to make small print readable.

---

## From text to facts

`Extractor.extract(text, today)` does the interpretation. It is deliberately a pile of regexes plus line-position heuristics, not a model: it is deterministic, testable, instant, and needs no download.

### Document type detection

Scores keyword evidence per type and picks the winner — "Government of India" + 12-digit groups leans Aadhaar, "Income Tax Department" + a PAN-shaped token leans PAN, and so on. Ambiguous results fall back to *Document* rather than guessing.

### Patterns it recognises

| Field | Pattern notes |
|---|---|
| Aadhaar | 4-4-4 digit groups, then validated by **Verhoeff checksum** — a random 12-digit number is rejected |
| PAN | `AAAAA9999A`, with look-alike repair (`0`↔`O`, `1`↔`I`, `5`↔`S`, `8`↔`B`, …) driven by which positions must be letters or digits |
| Voter ID | `AAA9999999` |
| Driving licence | `AA-99-9999-9999999` and the compact `AA9999999999999` form |
| Passport | `A9999999` |
| Vehicle registration | `AA 9 AAA 9999` |
| IFSC | `AAAA0XXXXXX`, with `O`→`0` correction at position 5 |
| Account number | 9–24 digits, allowing spaces and dashes |
| Phone | Indian mobiles, optional `+91` |
| Email, PIN code, blood group, gender | Standard patterns |

### Dates

OCR frequently drops a space into dates (`14/08/2 006`), so the date regex tolerates single spaces between digits and separators. Dates near words like *issue*, *as on*, *download*, *valid*, *expiry* are excluded from date-of-birth candidates, because those describe the card, not the person.

### Names

The hardest part, handled with position and shape rather than a model:

- header words ("Government", "India", "Income Tax", "Election Commission", …) are skipped,
- lines that are themselves labels ("Name of Mother", "Date of Birth", ending in `:`) are rejected,
- honorifics (Mr, Smt, Dr, …) are stripped,
- the remaining line with a plausible name shape nearest the expected position wins,
- IFSC prefixes recover the bank name when the logo isn't text (24 banks mapped).

Because every value is shown on a review screen before saving, a wrong guess costs a correction, not a wrong record. That is why heuristics are acceptable here where they would not be in a fully automatic system.

---

## What gets pulled per document

Matching the `expectedFacts` table in `Model.kt`:

| Type | Expected details |
|---|---|
| Aadhaar | Name, DOB, gender, Aadhaar number |
| PAN | Name, father's name, DOB, PAN |
| Voter ID | Name, father's name, gender, EPIC |
| Driving licence | Name, DOB, DL number, valid until |
| Passport | Name, DOB, gender, passport number, valid until |
| Bank passbook | Name, account number, IFSC, bank name |
| Marksheet | Name, roll number |

Anything missing is reported on the review screen as *not found* rather than left silently blank, so you know what to type.

---

## Related documents

A separate offline evaluation of OCR options (including a PaddleOCR comparison) lives in the repository:

- [`OCR_EVALUATION_README.md`](https://github.com/sanathpedapudi24/ai_form_vault/blob/main/OCR_EVALUATION_README.md)
- [`OCR_EVALUATION_REPORT.md`](https://github.com/sanathpedapudi24/ai_form_vault/blob/main/OCR_EVALUATION_REPORT.md)
- [`PADDLEOCR_ANDROID_INTEGRATION.md`](https://github.com/sanathpedapudi24/ai_form_vault/blob/main/PADDLEOCR_ANDROID_INTEGRATION.md)
- `evaluate_ocr.py` — the harness used for that comparison
