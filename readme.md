> [!CAUTION]
> **RESEARCH PROTOTYPE — FOR EDUCATIONAL & RESEARCH USE ONLY (NOT FOR CLINICAL USE!)**
>
> This interactive web application is an early-stage academic research prototype intended solely for demonstration, education, and methodological exploration. It has not been approved as a medical device or clinical decision support tool and must not be used to diagnose, treat, screen, or make clinical management decisions for real patients.
>
> **Do not enter confidential, sensitive, or identifiable information.** Do not input patient names, dates of birth, PESEL/medical record numbers, hospital IDs, or any protected/confidential data into this tool. Use only hypothetical or fully de-identified research test values (you can't do this anyway because there are no boxes for this, but still - remain vigilant).

# 0–15 Bedside ATTR Amyloidosis Screening Score (Research Prototype)

An interactive single-page web prototype implementing a **0–15 integer bedside screening score** for transthyretin amyloid cardiomyopathy (ATTR-CM) research exploration, developed in connection with work at the Medical University of Gdańsk (*Gdański Uniwersytet Medyczny*).

---

## How To Use

1. Open the App: Open `index.html` in a modern web browser, or visit the published GitHub Pages link at https://warcha-cmyk.github.io/attr-calculator/
2. **Enter Clinical & Echocardiographic Parameters:** Toggle the eight model features directly or enter raw measurements where supported so the tool can evaluate thresholds automatically:
   * **Age ≥ 70 years:** `+3` points
   * **Male sex:** `+2` points
   * **Carpal tunnel syndrome:** `+2` points
   * **Apical sparing strain pattern:** `+2` points
   * **Interatrial septal (IAS) thickening:** `+2` points
   * **Reduced RA reservoir strain (RA-PALS < 15%):** `+2` points
   * **Interventricular septal thickness (IVS) ≥ 14 mm:** `+2` points
   * **Low QRS voltage:** `+1` point
3. **Review Score Zones & Screening Guidance:**
   * **0–6 points:** Low-suspicion / rule-out zone in the reference cohort.
   * **7 points:** Borderline / watchful zone where clinical context and borderline/imputed inputs warrant care.
   * **≥ 8 points:** Higher-suspicion zone (Youden's *J* optimal cutoff) associated with referral toward nuclear medicine bone scintigraphy ($^{99\text{m}}\text{Tc}$-DPD/PYP/HMDP) alongside monoclonal protein evaluation in research workflows.
4. **Explore Prevalence & Summary Tools:** Use the prevalence slider to see how Positive Predictive Value (PPV) and Negative Predictive Value (NPV) shift across hypothetical baseline ATTR prevalences, or copy a de-identified summary snippet for notes/discussion.

---

## Statistical Validation

The point weights and threshold framing come from a retrospective research cohort of **156 patients** (30 ATTR-positive, 19.2%; 126 non-ATTR, 80.8%):

* **Model Selection & Internal Validation:** Eight clinical and echocardiographic features were selected and converted into an integer point scale (0–15) informed by regularized logistic regression with 5-fold cross-validation. Internal discrimination was evaluated using 50-split repeated stratified cross-validation and 500-resample bootstrap optimism correction (both yielding **ROC-AUC ~0.944** for the bedside score, compared with **0.943** overall).
* **Primary Cutoff Performance (≥ 8 points):**
  * **ROC-AUC:** `0.943` (Bootstrap 95% CI: `0.895 – 0.978`)
  * **Sensitivity:** `90.0%` (`27/30`; Exact 95% CI: `73.5% – 97.9%`; Wilson: `74.4% – 96.5%`)
  * **Specificity:** `82.5%` (`104/126`; Exact 95% CI: `74.8% – 88.7%`; Wilson: `75.0% – 88.2%`)
  * **PPV:** `55.1%` (`27/49`; Exact 95% CI: `40.2% – 69.3%`; Wilson: `41.3% – 68.1%`)
  * **NPV:** `97.2%` (`104/107`; Exact 95% CI: `92.0% – 99.4%`; Wilson: `92.1% – 99.0%`)
  * **Youden's *J*:** `0.725` (Bootstrap 95% CI: `0.584 – 0.841`)
* **Key Limitations:** Moderate sample size (where $n = 30$ ATTR events) produced wide confidence intervals on sensitivity and PPV, PPV depends heavily on baseline population prevalence, and **prospective external validation** in independent cardiology cohorts is required before any clinical adoption could be considered.

---

## Project Structure & Local Preview

* `index.html` — Self-contained interactive prototype interface and scoring logic.
* `PL_chromatyczny_negatyw_RGB.png` — Medical University of Gdańsk logo asset displayed in the header.
* `README.md` — Project overview, usage instructions, validation summary, and disclaimers.

To preview locally, double-click `index.html` or run a simple local web server from the repository folder (for example, `python -m http.server 8000`).

---

## Limitations, Privacy & Roadmap

* **Privacy:** All calculations run locally in the user's browser with no backend server or telemetry collection—still, never enter confidential or identifiable data.
* **Future Work:** External multi-center validation, calibration assessment, and refinement of borderline/high-specificity tiers.

---

## License & Acknowledgments

* **Acknowledgments:** Developed for academic cardiology research at the Medical University of Gdańsk (*Gdański Uniwersytet Medyczny*).
* **License:** This tool is for academic research or educational use only.
