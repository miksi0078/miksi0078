<!-- Muhammad Ilyas | Developer Portfolio -->

<div align="center">

<img src="./hero.svg" width="100%" alt="Muhammad Ilyas — Artificial Intelligence Undergraduate | Applied AI and Software Product Development" />

[**Explore Dewan**](https://dewan-lovat.vercel.app) · [**View repositories**](https://github.com/miksi0078?tab=repositories)

</div>

## About me

I am **Muhammad Ilyas**, a fifth-semester **BS Artificial Intelligence** student at the **University of Central Punjab (UCP), Lahore, Pakistan**.

My interests span applied AI, software product development, data analysis and digital preservation. I combine programming fundamentals with AI-assisted development, focusing on problem definition, product design, testing, documentation and iterative improvement.

I am interested in internship opportunities, research collaboration and projects that solve meaningful real-world problems.

## Flagship project

### Dewan — Multilingual Pashto Literature Platform

A web platform for discovering, reading and preserving Pashto poetry and literary heritage. It brings together poet collections, multilingual content, search, media and administrative content management.

**Status:** Deployed web application; ongoing improvement.

**Stack:** Next.js · TypeScript · React · Tailwind CSS · Supabase · Vercel

<a href="https://dewan-lovat.vercel.app"><img src="https://raw.githubusercontent.com/miksi0078/dewan/main/screenshots/dewan-desktop.png" width="100%" alt="Dewan desktop homepage" /></a>

[Live website](https://dewan-lovat.vercel.app) · [Repository and architecture](https://github.com/miksi0078/dewan)

## Product development & AI research

### MiksiPOS — Offline-First Point-of-Sale Software

**Status:** Active development and Windows acceptance testing · **Proprietary commercial project**

MiksiPOS is a locally installed Windows point-of-sale system designed for cafés, restaurants and small food businesses. Its goal is to support day-to-day operations even when internet connectivity is unavailable.

**Product scope**

- Counter and delivery ordering, with independent menus and pricing.
- Order management, payment processing and receipt printing.
- Sales records, inventory management and business reporting.
- Backup, recovery and offline business continuity.

**My role:** Product owner, requirements engineering, AI-assisted development coordination, functional testing and commercial acceptance planning.

**Current stage:** Pre-release development and validation. Commercial readiness and pilot deployment remain subject to acceptance testing.

#### Application preview — CP07

Actual screenshots from pre-release Windows testing, using test data. These previews demonstrate selected workflows, not final commercial acceptance.

<a href="./assets/miksipos-cp07-counter.webp"><img src="./assets/miksipos-cp07-counter.webp" width="100%" alt="MiksiPOS CP07 counter ordering and cashier workspace" /></a>

<p align="center"><em>Counter register — product browsing, order entry and checkout workflow.</em></p>

<table>
<tr>
<td width="50%" valign="top">
<a href="./assets/miksipos-cp07-delivery.webp"><img src="./assets/miksipos-cp07-delivery.webp" width="100%" alt="MiksiPOS delivery ordering workspace" /></a>
<br/><strong>Delivery ordering</strong><br/>Channel-specific pricing and delivery workflow.
</td>
<td width="50%" valign="top">
<a href="./assets/miksipos-cp07-menu.webp"><img src="./assets/miksipos-cp07-menu.webp" width="100%" alt="MiksiPOS menu management workspace" /></a>
<br/><strong>Menu administration</strong><br/>Product management, pricing and variations.
</td>
</tr>
</table>

<details>
<summary>View kitchen ticket preview</summary>

<a href="./assets/miksipos-cp07-kitchen-ticket.webp"><img src="./assets/miksipos-cp07-kitchen-ticket.webp" width="100%" alt="MiksiPOS kitchen ticket preview during testing" /></a>

Kitchen order information and preparation workflow.

</details>

*This is a closed-source commercial product. Its source code, internal licensing implementation and confidential business information are not publicly distributed.*

---

### Student Mail Triage — AI-Powered Email Automation

**Status:** Windows release candidate 1.0.1 · Functional prototype with live integration evidence · Private repository

A personal productivity assistant designed to help students identify important university emails, understand deadlines and reduce inbox noise. Incoming university messages can be redirected to Gmail, where a Windows worker processes new Inbox messages using a locally hosted Qwen model through Ollama.

**Implemented capabilities**

- HIGH/LOW email classification with action items, stated deadlines and concise summaries.
- Gmail sorting: important emails are starred; low-priority messages are moved without deletion.
- Windows desktop viewer with saved results and Start/Stop controls.
- Optional HIGH-priority WhatsApp alerts through the WhatsApp Cloud API.
- Persistent processing state and duplicate-prevention safeguards.

**Technology:** Python · Local Qwen / Ollama · Gmail IMAP · SQLite · Windows DPAPI · WhatsApp Cloud API

#### Email processing workflow

<img src="./assets/student-mail-triage-workflow.svg" width="100%" alt="Student Mail Triage email classification and notification workflow" />

**Documented validation:** 68 automated offline checks passed in the earlier build and Windows installation. The release candidate's follow-up summary guard passed 70 offline checks in the build environment. Gmail scanning and sorting, desktop display and the automatic HIGH-email-to-WhatsApp path have been observed live; follow-up live acceptance, LOW suppression and startup verification remain pending.

**Limitations:** Requires an awake Windows computer, internet connectivity and a running local model. AI-generated classifications require human review. WhatsApp integration remains a developer/test integration.

*The repository remains private. No mailbox contents, personal messages, account credentials or phone numbers are published.*

---

### Cervical Cytology AI Studio — Computer Vision & Medical Imaging Research

**Status:** Functional research prototype with documented experiments · Not clinically validated

An independent research project exploring cervical cytology image analysis, from convolutional neural networks and experimental cell detection to pretrained vision-transformer features and more rigorous grouped evaluation.

**Documented work (research snapshot: 1 November 2026)**

- ResNet50 and four ResNet18 model experiments; experimental six-class YOLO11n detection.
- Streamlit image-review studio with class probabilities, Grad-CAM, batch inspection and CSV export.
- APCData and RIVA dataset studies, duplicate audits, crop preparation and candidate-slide-group evaluation.
- Frozen DINOv2 ViT-S/14 feature extraction with balanced logistic regression, RBF SVM and multiscale comparisons.
- Prepared a 40-case blinded expert-review package; independent specialist review remains pending.

#### Working application preview

Actual Windows-hosted Streamlit application screenshots, captured on 8 December 2026.

<a href="./assets/cervical-studio-home.webp"><img src="./assets/cervical-studio-home.webp" width="100%" alt="Cytology Review Studio research workspace with model checkpoints and nonclinical-use warning" /></a>

<p align="center"><em>Research workspace — checkpoint selection, image review, experimental detection and dataset readiness.</em></p>

<details>
<summary>View historical model comparison across 600 images</summary>

<a href="./assets/cervical-batch-comparison.webp"><img src="./assets/cervical-batch-comparison.webp" width="100%" alt="Saved historical comparison of ResNet50 V2, V3 and V4 predictions" /></a>

The three checkpoints agreed on 296 of 600 historical image records (49.33%) and disagreed on 304 (50.67%). Filename-derived reference classes were not independently verified, and these data informed development. Agreement is not accuracy or clinical validation.

</details>

#### Experimental inference gallery

<details>
<summary>View model comparison, detection, Grad-CAM and cell inspection</summary>

<table>
<tr>
<td width="50%" valign="top">
<a href="./assets/cervical-model-comparison.webp"><img src="./assets/cervical-model-comparison.webp" width="100%" alt="ResNet50 V2, V3 and V4 model comparison" /></a>
<br/><strong>Checkpoint comparison</strong><br/>Inspect model scores and disagreements on a research image.
</td>
<td width="50%" valign="top">
<a href="./assets/cervical-yolo-nms.webp"><img src="./assets/cervical-yolo-nms.webp" width="100%" alt="Experimental YOLO cell detection with bounding boxes and NMS settings" /></a>
<br/><strong>Experimental cell detection</strong><br/>Inspect predicted boxes, raw scores and overlap suppression settings.
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="./assets/cervical-gradcam.webp"><img src="./assets/cervical-gradcam.webp" width="100%" alt="Illustrative Grad-CAM overlay alongside the model input" /></a>
<br/><strong>Grad-CAM visualization</strong><br/>Explore coarse model activation maps; these are not verified lesion locations.
</td>
<td width="50%" valign="top">
<a href="./assets/cervical-cell-inspector.webp"><img src="./assets/cervical-cell-inspector.webp" width="100%" alt="Zoomed cell-region inspection showing a predicted box and image coordinates" /></a>
<br/><strong>Cell-region inspector</strong><br/>Review individual predicted regions, coordinates and contextual crops.
</td>
</tr>
</table>

Screenshots demonstrate application functionality, not correct diagnoses or validated detection performance. Model-generated annotations and overlays were added by the research application.

**Image attribution:** The project owner reports that the displayed research images are from openly licensed datasets. A likely source is the Brown Multicellular ThinPrep (BMT) dataset, Welch et al. (2024), [dataset DOI](https://doi.org/10.7303/syn55259257), [Scientific Data publication](https://doi.org/10.1038/s41597-024-04328-3), released under CC BY according to the publication. Exact file-level provenance and applicable attribution terms for the displayed examples remain to be confirmed.

</details>

**Research evidence**

<img src="./assets/cervical-cytology-research-evidence.svg" width="100%" alt="Reported cervical cytology evaluation metrics and class-specific recall, including limitations" />

| Evaluation | Macro-F1 |
|:---|---:|
| DINOv2 180px, grouped development CV | 0.2909 |
| DINOv2 128px, grouped development CV | 0.3159 |
| Selected DINOv2 128px, one-time reserved-group evaluation | 0.3226 |

The reserved evaluation covered 779 selected annotated cell-centred crops from 217 image patches and 22 candidate slide groups. Reported accuracy was 73.43%, below the approximately 83.7% majority-class accuracy baseline. ASCUS and ASC-H recall were 10% and 0%, respectively. Patient independence was not fully established, and end-to-end detector/classifier performance has not been validated.

**Technology:** Python · PyTorch · ResNet · YOLO11n · DINOv2 · scikit-learn · Streamlit · Grad-CAM

**Research references:** [RIVA dataset](https://doi.org/10.5281/zenodo.17288879) · [DINOv2 implementation](https://github.com/facebookresearch/dinov2)

*Figures are taken from the supplied research report and experiment summary CSV, not independently reproduced. This is educational research, not a clinical diagnostic system; no patient-level diagnostic accuracy or clinical readiness is claimed. No standalone raw dataset or model weights are distributed here; selected application screenshots contain research microscopy image previews.*

---

### Dewan Engine — Pashto AI & NLP

**Status:** Research and development · **Not yet released**

An ongoing exploration of retrieval-augmented generation (RAG), Pashto dictionary retrieval and grounded multilingual literary explanations, intended to complement the Dewan literature platform.


## Teaching & technical mentorship

### Python for Engineers — One-to-One Tutoring

I teach Python programming to a mechanical engineering professional, using engineering-oriented examples, live code walkthroughs, dry runs, debugging exercises and practical projects.

The ongoing course has teaching materials prepared through six lectures, covering Python fundamentals, conditional statements, for loops, while loops, nested loops and a Smart Parking Management System capstone.

**My responsibilities:** Curriculum planning, preparation of slides and Jupyter notebooks, concept explanation, practice exercises and learner guidance.

[Explore Python for Engineers — complete lectures, slides, notebooks and practice materials](https://github.com/miksi0078/Python-for-Engineers)

## Selected academic & technical work

| Repository | Focus |
|:---|:---|
| [Mental Health Tracker](https://github.com/miksi0078/Mental-Health-Tracker-CPP) | C++ OOP, file handling, rule-based interaction and terminal analytics. Educational, not a clinical tool. |
| [Statistical Analysis & Hypothesis Testing](https://github.com/miksi0078/Statistical-Analysis-Hypothesis-Testing) | Descriptive statistics, probability distributions, confidence intervals and hypothesis testing in Excel. |
| [Python Data Science & AI Foundations](https://github.com/miksi0078/BSAI-Python-Track) | Python notebooks, exercises, introductory AI labs and projects. |
| [Student Information System](https://github.com/miksi0078/Student-Information-System) | C++ classes, encapsulation and object-oriented design. |
| [C++ String Toolkit](https://github.com/miksi0078/cpp-string-toolkit) | Collaborative introductory string manipulation project. |

[View all repositories](https://github.com/miksi0078?tab=repositories)

## Technical interests & toolkit

**Programming and data foundations**

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![C++](https://img.shields.io/badge/C++-00599C?style=flat-square&logo=cplusplus&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=flat-square&logo=pandas&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-11557C?style=flat-square)

**Tools and environments**

![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)
![GitHub](https://img.shields.io/badge/GitHub-181717?style=flat-square&logo=github&logoColor=white)
![VS Code](https://img.shields.io/badge/VS_Code-007ACC?style=flat-square)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=flat-square&logo=jupyter&logoColor=white)

**Project experience:** AI-assisted web development, requirements engineering, software acceptance testing and technical documentation.

**Currently exploring:** machine learning, NLP, retrieval-augmented generation, computer vision, SQL and distributed data processing.

## Education

**University of Central Punjab (UCP), Lahore**  
Bachelor of Science in Artificial Intelligence · Fifth semester

## GitHub Analytics

<div align="center">

### Activity Overview

<picture>
  <source media="(prefers-color-scheme: dark)"
    srcset="./assets/overview.dark.svg">
  <img src="./assets/overview.light.svg"
    width="100%" alt="GitHub Overview">
</picture>

### Programming Languages

<picture>
  <source media="(prefers-color-scheme: dark)"
    srcset="./assets/languages.dark.svg">
  <img src="./assets/languages.light.svg"
    width="100%" alt="Programming Languages">
</picture>

### Contribution History

<picture>
  <source media="(prefers-color-scheme: dark)"
    srcset="./assets/contributions.dark.svg">
  <img src="./assets/contributions.light.svg"
    width="100%" alt="GitHub Contributions">
</picture>

</div>


## Connect

Open to internships, learning opportunities and meaningful technical collaboration.

[GitHub profile](https://github.com/miksi0078) · [Dewan website](https://dewan-lovat.vercel.app)

---

<div align="center">
<sub>Muhammad Ilyas · Artificial Intelligence Undergraduate · Lahore, Pakistan</sub>
</div>
