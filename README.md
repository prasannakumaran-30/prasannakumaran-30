<h1 align="center">Hi, I'm Prasanna</h1>

<p align="center">
  Final-year B.E. in Artificial Intelligence and Data Science at RNS Institute of Technology, Bengaluru.<br>
  I build machine learning projects, then measure how well they actually work.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Open%20to-Data%20Science%20Internships%20%26%20Roles-2ea44f?style=for-the-badge" alt="Open to data science internships and roles">
  <img src="https://img.shields.io/badge/Based%20in-Bengaluru-0366d6?style=for-the-badge" alt="Based in Bengaluru">
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/mprasanna30/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
</p>

---

## Projects

### [CreditLens](https://github.com/prasannakumaran-30/creditlens)

Lenders often turn away people with thin credit files, even when they would repay. CreditLens predicts default risk for them using 307,511 applicants from the Home Credit dataset.

LightGBM gets 0.774 ROC-AUC. That beats both a PyTorch network (0.758) and a logistic baseline, which is what you'd expect on tabular data. Class weighting had left the raw probabilities badly off, so I added isotonic calibration. It brought expected calibration error from 0.307 down to 0.0019, which means a predicted 30% now really means about 30%.

I also audited the model by gender. At the default threshold it missed more defaulters among women than men, a 5.6 point gap in false-negative rate. I tuned separate thresholds on one half of the test set and scored them on the other half, and the gap fell to 1.2 points. Every score also comes with its top SHAP reasons and the smallest change that would turn a decline into an approval.

`LightGBM` `PyTorch` `SHAP` `FastAPI` `GitHub Actions`

### [Smart Receipt Scanner](https://github.com/prasannakumaran-30/smart-receipt-scanner)

The obvious way to find a receipt's total is to take the last number on it. On most receipts that's the change. My parser looks for labelled total lines instead and skips subtotal, tax, cash and change.

On 626 real receipts from the SROIE benchmark it finds the right total 61.4% of the time, against 13.4% for the last-number approach. Most of the remaining misses happen before parsing: on about 15% of receipts, Tesseract never reads the true figure at all.

Two results surprised me. I'd picked a Tesseract page mode because it sounded right for receipts, and a benchmark showed a different mode was 6 points better. Later, a fine-tuned LayoutLMv3 beat my rule-based parser 96.0% to 86.5% on clean OCR text. I haven't shipped it, because that comparison used the dataset's corrected text rather than Tesseract's output.

`Tesseract` `Flask` `LayoutLMv3` `pytest`

### ISL-Kan Translate (with K V Ketan, private for now)

You sign words into an ordinary laptop webcam and confirm each one. The app then builds a Kannada sentence and reads it aloud. It uses MediaPipe hand landmarks, a Random Forest for recognition and Gemini to turn the signed words into a grammatical sentence.

In cross-validation it gets 95.6% on 42 words and 92.5% on letters and numbers. The clips came from two signers and were split at random, though, so accuracy on someone new will be lower. We haven't measured that properly yet.

`MediaPipe` `scikit-learn` `Flask` `Gemini`

### [OpenEnv Campus](https://github.com/prasannakumaran-30/openenv-campus-env)

A small simulated environment where an agent builds a college timetable while things go wrong: a lecturer becomes unavailable, a room's bookings disappear, a new class turns up. A greedy baseline solves 89.5% of the hard timetables but only 8% of the packed ones. I'm partway through benchmarking an LLM agent on it.

`Python` `Docker` `OpenAI-compatible APIs`

---

## Tech stack

**Languages**<br>
<img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python">
<img src="https://img.shields.io/badge/SQL-4479A1?style=flat-square&logo=postgresql&logoColor=white" alt="SQL">
<img src="https://img.shields.io/badge/C-A8B9CC?style=flat-square&logo=c&logoColor=black" alt="C">

**ML and data**<br>
<img src="https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white" alt="scikit-learn">
<img src="https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white" alt="PyTorch">
<img src="https://img.shields.io/badge/LightGBM-02569B?style=flat-square" alt="LightGBM">
<img src="https://img.shields.io/badge/pandas-150458?style=flat-square&logo=pandas&logoColor=white" alt="pandas">
<img src="https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white" alt="NumPy">
<img src="https://img.shields.io/badge/MediaPipe-0097A7?style=flat-square&logo=google&logoColor=white" alt="MediaPipe">

**Backend and tools**<br>
<img src="https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white" alt="FastAPI">
<img src="https://img.shields.io/badge/Flask-000000?style=flat-square&logo=flask&logoColor=white" alt="Flask">
<img src="https://img.shields.io/badge/MongoDB-47A248?style=flat-square&logo=mongodb&logoColor=white" alt="MongoDB">
<img src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white" alt="Docker">
<img src="https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white" alt="Git">
<img src="https://img.shields.io/badge/GitHub%20Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white" alt="GitHub Actions">

---

## Outside class

I'm Head of PR for the Cultural Activity Team and the RNSIT Sports Club.
