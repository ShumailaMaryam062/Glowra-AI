---
title: GLOWRA-AI Skin Advisor
emoji: 🌸
colorFrom: pink
colorTo: purple
sdk: gradio
sdk_version: 6.33.0
python_version: "3.11"
app_file: app.py
pinned: false
---

# GLOWRA-AI — AI Skin & Post-Procedure Recovery Advisor

**GLOWRA-AI** is a multi-screen Gradio web application for AI-assisted facial skin assessment, post-procedure recovery tracking, product compatibility checking, and Pakistani skincare recommendations with verified PKR (`₨`) pricing and direct store links.

> **Medical Disclaimer:** GLOWRA-AI is an educational tool, **not** a medical diagnosis or a substitute for a qualified dermatologist. The EfficientNet-B0 classifier was validated on a small dataset (~82% accuracy on 111 validation images) and can be wrong. Photos are processed in-session and sent to Google's Gemini API for visual verification and recommendations.

---

## Application Screens

1. **🏠 Home** — Overview of Standard Skin Assessment and Post-Procedure Skin Assessment workflows.
2. **🔬 Assessment** — Standard facial skin intake with drag-and-drop/webcam photo upload, live image preview, live OpenCV quality check, skin type, symptoms, additional preferences, and pain/red-flag safety check.
3. **🌸 Post-Procedure** — Separate recovery-support workflow for laser treatment, chemical peel, microneedling, microdermabrasion, and other dermatological procedures using a **Universal Baseline vs. Current Comparison** across 10 skin indicators.
4. **✨ AI Scan** — Live 6-stage pipeline progress view.
5. **📊 Results** — 4-class EfficientNet-B0 confidence breakdown, 3-state Gemini Visual Cross-Check (`Consistent`, `Inconsistent`, `Unable to Verify` with visual alternative callouts), AM/PM routines, referral guidance, and JSON/PDF downloads.
6. **🧴 Products** — Category-filtered Pakistani skincare recommendations (`All Picks`, `Cleansers`, `Moisturizers`, `Sunscreens`, `Serums & Treatments`) with verified PKR prices, stock availability, and direct `Buy Now →` links.
7. **🛡️ Product Check** — Evaluates any skincare product (photo or name/ingredients) against your facial skin context (`Suitable`, `Use with Caution`, `Not Recommended`) with safer Pakistani alternatives.
8. **📈 Progress** — Compares previous assessments and tracks skin changes over time.

---

## How It Works

### 1. Standard Skin Assessment (`run_pipeline`)
1. **Safety Short-Circuit**: Urgent red-flag symptoms (e.g., trouble breathing, swelling near eyes/lips) immediately halt cosmetic recommendations and advise urgent medical care.
2. **OpenCV Quality & Face Gate (`quality_gate.py`)**: Checks minimum resolution (`≥ 96×96px`), brightness (`45–225`), and sharpness (`BLUR_THRESHOLD = 8.0`), then detects and crops the facial region.
3. **Gemini Scope Gate (`gemini_advisor.py`)**: Verifies the image shows facial skin and maps it into `supported_category` (**Acne, Eczema, Pigmentation, Normal**), `uncertain_unable_to_verify`, or `outside_supported_scope`.
4. **EfficientNet-B0 Inference (`inference.py`)**: Computes 4-class probabilities (`acne`, `eczema`, `normal`, `pigmentation`) and renders the confidence chart.
5. **Gemini Visual Cross-Check & Pakistani Catalog (`gemini_advisor.py`, `catalog_loader.py`, `ecommerce_catalog.py`)**: Cross-checks the CNN prediction against visual findings, pulls ingredient-filtered candidates from `products.csv` and live Pakistani Shopify stores (`jenpharm.com`, `accufixcosmetics.com`, `conaturalintl.com`, `organictraveller.store`), and attaches verified PKR prices and purchase URLs.
6. **Reports (`pdf_report.py`)**: Exports a structured JSON report and a downloadable PDF report with AM/PM routines.

### 2. Post-Procedure Skin Assessment (`run_post_procedure_pipeline`)
- Kept **strictly separate** from permanent 4-class skin-type classification; never claims to identify a procedure from a photo alone.
- Evaluates 10 recovery indicators (*Redness, Pigmentation, Dryness, Peeling, Irritation, Uneven Texture, Acne, Swelling, Scarring, Other*) against optional baseline history and baseline photo (`Existing Before Procedure`, `Possibly New`, `Improved`, `Worsened`, `Unchanged`, `Cannot Determine`).
- Enforces **independent Python safety rules** (red-flag suppression and 24-hour post-procedure product hold) and exports dedicated Post-Procedure JSON and PDF reports.

---

## Project Structure

| File | Purpose |
|---|---|
| `app.py` | Gradio UI, 8-screen navigation, and Standard / Post-Procedure / Product Check pipelines |
| `config.py` | Model paths, thresholds, category synonyms, Gemini model config, and UI option lists |
| `quality_gate.py` | OpenCV blur/exposure checks and Haar-cascade facial region cropping |
| `inference.py` | EfficientNet-B0 loading, preprocessing (`224×224`), prediction, and Plotly chart |
| `gemini_advisor.py` | Gemini Vision scope gate, 3-state cross-check, product compatibility, and post-procedure comparison |
| `catalog_loader.py` | `products.csv` loading and ingredient/safety-aware candidate filtering |
| `ecommerce_catalog.py` | Live Pakistani store matching, PKR currency formatting, and purchase URL validation |
| `pdf_report.py` | ReportLab PDF generation for Standard and Post-Procedure reports |
| `ui_components.py` | HTML/SVG renderers for all 8 screens and interactive dashboards |
| `ui_theme.py` | Custom CSS design system (rose/mauve/ivory theme, Light & Dark modes, responsive layout) |
| `products.csv` | Curated skincare product catalog |
| `models/best_skin_model.pth` | Fine-tuned EfficientNet-B0 weights (tracked via Git LFS) |
| `tests/test_skin_advisor.py` | Automated pytest suite covering quality gate, safety rules, cross-check, e-commerce, and PDF |

---

## Run Locally

```bash
cd skin_advisor
pip install -r requirements.txt
```

Create a `.env` file in `skin_advisor/` with your Google Gemini API key:

```env
GEMINI_API_KEY=your_gemini_api_key_here
```

Start the Gradio application:

```bash
python app.py
```

Open `http://127.0.0.1:7860/` in your browser.

---

## Run Tests

```bash
cd skin_advisor
python -m pytest tests/test_skin_advisor.py -v
```

---

## Deploy to Hugging Face Spaces

1. Create a Space (`SDK: Gradio`) and push this folder (`.gitattributes` tracks `*.pth` via Git LFS).
2. Add `GEMINI_API_KEY` under **Space → Settings → Variables and secrets → New secret**. Never commit `.env` (already excluded in `.gitignore`).
