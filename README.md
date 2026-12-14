# StudyFlow AI - Data Mining Project

### Learning Data Mining Through Real Experiments

**Course:** CMPE 255 - Data Mining  
**Semester:** Fall 2026  
**Group:** EliteSquad

**Recorded project demonstration, Youtube video link:** https://youtu.be/WgaMGrNItvw 

**Group members**
- Praneeth Kalangi
- Andrew Byi
- Navya Illa
- Arti Ramesh Nalawade

## 1. Project overview

Imagine a student preparing for a Data Mining exam. The student understands definitions from lecture slides, but still wants to know what actually happens when we change the number of clusters, clean a dataset, or adjust an association-rule threshold.

We built **StudyFlow AI** to bring learning tools and hands-on data experiments together. It is a local, desktop-oriented full-stack web application with a Dashboard, quizzes, study tracking, document-based learning support, and an **Interactive Algorithm Lab**. Our CMPE 255 work focuses on exploring data, preparing features, running Data Mining algorithms, comparing results, and explaining what the metrics mean.

**Our main question:** How can we make Data Mining easier to learn by allowing students to run reproducible experiments and interpret real outputs?

This is a working local full-stack learning application. The lab's trained models are separate from the main student's progress and recommendations; they are not automatically used to make predictions about live StudyFlow accounts.

## 2. What we built

| Part of StudyFlow | What it does in simple words |
|---|---|
| Dashboard | Shows the latest quiz, study time, topics practiced, suggested study time and next actions. |
| My Subjects and Learning Journey | Organizes course topics and displays saved progress and quiz trends. |
| Smart Quiz | Lets a student practice and check answers. |
| Interactive Algorithm Lab | Runs Data Mining experiments with controls for datasets and model parameters. |
| Algorithm Tutor | Explains the current algorithm and computed result in plain English; local fallback works without an online model. |
| Study Planner | Organizes study tasks and time spent. |
| Ask StudyFlow | Answers from authorized uploaded learning materials and provides citation and original-file access when available. |

For CMPE 255, the **Algorithm Lab and evaluation results are the technical focus**. Other screens provide the educational setting for the project.

## 3. System architecture and design diagrams

The browser sends requests to the Python API. The backend stores the student's account data in SQLite and sends separate, labeled datasets to the Algorithm Lab for experiments. The results come back as metrics, tables and charts.

![StudyFlow AI architecture](docs/cmpe255/figures/architecture.png)

- [Detailed data-flow diagram](docs/cmpe255/figures/data_flow.png) - shows where experiment data comes from and how the result reaches the screen.
- [Sequence diagram](docs/cmpe255/figures/sequence_diagram.png) - shows the order of actions when a student runs an experiment.
- [Conceptual class diagram](docs/cmpe255/figures/class_diagram.png) - describes the main application entities and their relationships.
- [Full Data Mining project report](docs/cmpe255/EliteSquad_CMPE255_Data_Mining_Final_Project_Report.docx) - explains all four diagrams in detail.

**Technology stack**
- Frontend - React 19, Vite 7, JavaScript, CSS and SVG visualizations.
- Backend - Python, FastAPI, Uvicorn and Pydantic.
- Database - SQLite for local student accounts, tasks, quizzes and document information.
- Data Science - pandas, NumPy, SciPy and scikit-learn.
- Optional contextual explanation - local Ollama, with a deterministic offline fallback.

The application runs on a standard CPU laptop. Paid APIs and a GPU are not required for the core demonstration.

## 4. Data sources and how we use them

We do not mix the following datasets or pretend they represent the same students.

| Dataset | What it contains | Where it is used |
|---|---|---|
| Historical OULAD sample | 1,500 **course enrolments** sampled from `studentInfo.csv`, not necessarily 1,500 unique people | EDA, preprocessing, clustering, PCA, anomaly detection and supervised classification in the Interactive Lab |
| Synthetic StudyFlow data | Fictional academic activities generated for reproducible examples | Apriori transactions and other academic demonstration experiments |
| Current application database | Saved records belonging to a local StudyFlow account | Dashboard, quizzes, study tracking and learning journey |
| Coursera metadata | Course titles, descriptions and skills; no student interaction histories | Separate content-search/recommendation examples, not OULAD classification |

The included historical sample is located at:

`academic/data/OULAD_studentInfo_1500_sample.csv`

The original OULAD data is larger and is **not** included in full. The sample intentionally excludes direct student identifiers and selected demographic fields. See [DATASET_GUIDE.md](DATASET_GUIDE.md) for provenance and limitations. We should review the dataset's redistribution conditions before publishing its sampled CSV in a public repository.

**For supervised classification**, our example target is whether the historical final result was **Fail/Withdrawn** (positive class) versus **Pass/Distinction**. The target is never used as an input feature. This label belongs to historical records; it is not a risk score for any current StudyFlow student.

**For Apriori**, the baseline fictional dataset has **48 fictional students** producing **461 student-week activity baskets**. A student may contribute multiple weeks, so support is calculated using baskets, not unique students.

## 5. Methodology - CRISP-DM

We organized the project around **CRISP-DM (Cross-Industry Standard Process for Data Mining)**. It is a six-step approach for moving from a real problem to a tested solution.

| Phase | What we did | Evidence |
|---|---|---|
| 1. Business understanding | Defined the problem: students need practical ways to learn algorithms and interpret learning-data patterns. | Project overview and Introduction in the report |
| 2. Data understanding | Examined OULAD fields, result classes, numeric distributions, and the fictional transaction data. | EDA tab, report Data section |
| 3. Data preparation | Selected suitable input fields, converted numeric data, handled missing values, and standardized features where appropriate. | Preprocessing experiment and feature list |
| 4. Modeling | Compared clustering algorithms and classifiers; explored PCA, anomaly detection, and Apriori. | Interactive Algorithm Lab and Python evidence runner |
| 5. Evaluation | Checked silhouette, accuracy, precision, recall, F1, confusion matrices, parameter tuning and feature-removal experiments. | Report charts and saved JSON results |
| 6. Deployment | Made experiments available through the local React/FastAPI application. | Startup scripts and live demonstration |

CRISP-DM deployment is demonstrated through the local React and FastAPI application.

## 6. Algorithms, inputs, outputs and metrics

| Method | Input / user setting | Output | What we check |
|---|---|---|---|
| EDA | OULAD records and selected feature | Counts, distributions, missing values | Data quality and class balance |
| Preprocessing | Numeric feature values, imputation and standardization options | Cleaned/scaled features | Missing counts and transformed values |
| K-Means | Numeric data, number of groups `k` | Cluster assignments | Inertia and silhouette score |
| DBSCAN | Numeric data, `eps` and `min_samples` | Dense groups and noise points | Number of clusters, noise, silhouette when defined |
| PCA | Numeric data, `n_components` | Lower-dimensional representation | Explained variance |
| Isolation Forest | Numeric data, contamination rate | Unusual records | Number of flagged records |
| Random Forest | Historical academic features, number and depth of trees | Holdout class predictions | Accuracy, precision, recall, F1 and confusion matrix |
| Logistic Regression | Historical academic features, regularization `C` | Holdout class predictions | Accuracy, precision, recall and F1 |
| Apriori | Fictional student-week activity baskets, support/confidence/lift thresholds | Frequent patterns and association rules | Support, confidence, lift and number of rules |

**Why we chose these parameters:**

- **`k` in K-Means** - asks the model to create a specific number of groups; we compare different choices rather than assuming more groups are better.
- **`eps` and `min_samples` in DBSCAN** - control how close points must be to form a dense group.
- **`n_components` in PCA** - controls how much information is kept after reducing the feature count.
- **`n_estimators` and `max_depth` in Random Forest** - influence model complexity and how many decision trees vote.
- **`C` in Logistic Regression** - adjusts the strength of regularization, which helps control overfitting.
- **Minimum support/confidence/lift in Apriori** - control how common and meaningful a rule must be to appear.

For numeric classifiers, scaling and missing-value handling are fitted using the **training portion only** in our report's reproducible pipeline. The project does not use neural networks, so neural-network activation functions are not applicable. We did not claim to use data augmentation when no justified augmentation was performed. Logistic Regression internally optimizes logistic loss; K-Means minimizes within-cluster squared distances (inertia).

## 7. Experiments and results

We used the bundled 1,500-enrolment historical OULAD sample and saved our extra report experiments in:

- [CMPE255_Report_Experiment_Evidence.py](CMPE255_Report_Experiment_Evidence.py) - script to reproduce calculations.
- [CMPE255_Report_Experiment_Evidence.json](CMPE255_Report_Experiment_Evidence.json) - the measured outputs from the December 5, 2026 run.
- [Final project report](docs/cmpe255/EliteSquad_CMPE255_Data_Mining_Final_Project_Report.docx) - charts, interpretation and limitations.

### 7.1 K-Means parameter comparison

We changed `k` from 2 to 8 on the same sample. Silhouette is one way to check whether points are relatively close to their own group and apart from other groups. A higher score is not automatically proof that the groups are educationally meaningful.

| Number of clusters `k` | Silhouette | Inertia |
|---:|---:|---:|
| 2 | 0.1895 | 13025.944 |
| 3 | 0.2676 | 11060.552 |
| 5 | 0.4420 | 7372.721 |
| 8 | 0.5747 | 3425.606 |

![K-Means silhouette comparison](docs/cmpe255/figures/kmeans_silhouette.png)

The inertia plot also shows the expected tendency for within-group error to decrease as more groups are added:

![K-Means inertia comparison](docs/cmpe255/figures/kmeans_inertia.png)


**Screenshots from the interactive K-Means demonstration (historical OULAD sample):**

![Real K-Means setup, K equals 3 and the OULAD sample](docs/cmpe255/screenshots/kmeans_setup.png)

![Actual K-Means metrics and PCA projection](docs/cmpe255/screenshots/kmeans_metrics_and_plot.png)

![K-Means dataset preview and tutor explanation](docs/cmpe255/screenshots/kmeans_tutor_and_preview.png)

The screenshots show the live **K=3** run: **1,500 historical enrolments, silhouette 0.2676, inertia 11060.552**. The PCA scatter plot is a visualization of clustering, not proof of real-world learner types.

### 7.2 Classification baseline and tuned models

We made a **75% training / 25% holdout split**, stratified by the result label, with random seed 42. That gave **1,125 training enrolments** and **375 holdout enrolments**. We tuned Logistic Regression and Random Forest using **five-fold cross-validation on the training portion**, then checked the selected model on the holdout portion.

| Model | Holdout accuracy | Holdout F1 |
|---|---:|---:|
| Majority-class baseline | 0.552 | **0.711** |
| Logistic Regression after tuning | 0.539 | 0.626 |
| Random Forest after tuning | 0.555 | 0.694 |

![Classifier evaluation](docs/cmpe255/figures/classifier_comparison.png)

**What we learned:** In this limited metadata sample, the simple majority-class baseline scored higher on F1 than either tuned classifier. A model with more moving parts is not always more useful. The positive class is common, and F1 alone is not sufficient to choose a real student-risk model. We need better features, validation and error analysis before making any real-world claims.


**Screenshots from a different, interactive Random Forest run:**

![Random Forest interactive settings 80 trees and depth 5](docs/cmpe255/screenshots/random_forest_setup.png)

![Random Forest interactive holdout metrics and computed predictions](docs/cmpe255/screenshots/random_forest_metrics.png)

![Random Forest dataset preview and contextual explanation](docs/cmpe255/screenshots/random_forest_tutor.png)

**Do not confuse these values with the tuned report table above.** The shown interactive run uses **80 estimators, maximum depth 5**, and displays **0.523 holdout accuracy, 0.583 F1, 375 test records** on a synthetic academic-risk proxy. The report's tuned comparison is a **different experimental setting** and reports Random Forest F1 **0.694**.

### 7.3 Ablation - removing features

An **ablation study** asks: "What changes if we remove one part of our model?" We removed feature groups from a fixed Logistic Regression experiment and repeated evaluation on the same split.

| Feature selection | Holdout F1 |
|---|---:|
| All 10 input features | 0.626 |
| Remove `studied_credits` | 0.645 |
| Remove previous attempts | 0.619 |
| Remove module indicators | 0.701 |

![Feature ablation comparison](docs/cmpe255/figures/ablation.png)

The ablation results show that adding more metadata does not automatically make a model better. This is an **exploratory comparison**, not evidence that any feature causes student success or failure.

### 7.4 Other experiment outputs

From the same OULAD interactive experiment settings used in the report evidence:

- PCA with two components retained **30.81%** of the represented variance.
- DBSCAN with `eps = 0.7` and `min_samples = 4` identified **49 clusters** and **109 noise records** in this sample.
- Isolation Forest with contamination 0.10 flagged **149 unusual enrolment records**.
- Apriori is demonstrated on separate, fictional weekly activity baskets rather than on OULAD `studentInfo.csv`.

**Evaluation limitation:** The sampled OULAD file does not retain student IDs. One original person could have multiple enrolments, so our enrolment-level random split cannot enforce person-level grouping. These reported scores are for an educational experiment and must not be interpreted as deployment-ready student predictions.


**Separate fictional-data experiment:**

![K-Means synthetic Model Experiments tab with 48 fictional students](docs/cmpe255/screenshots/synthetic_model_experiments.png)

This screenshot is from the **Model Experiments** tab using **48 fictional students**, not the 1,500-enrolment historical OULAD experiment.

## 8. Installation and setup

### Requirements

For the primary tested setup, use:

- Windows 11 with Python **3.13** (or the compatible Python 3 version chosen by the launcher).
- Node.js **22** and npm.
- Chrome, Edge or another modern browser.
- Internet access for the first installation of free Python and npm packages.
- Free local ports **8000** for the API and **5173** for the web interface.

The repository contains `backend/`, `frontend/`, `academic/`, `requirements.txt` and startup scripts. Run all commands below from the **repository root**, the folder containing those files.

### Option A - Windows automatic startup (recommended)

1. Open a Command Prompt and check Python, Node.js and npm versions.
2. Download and extract the repository, or clone it using:

   ```bat
   git clone <YOUR_PUBLIC_GITHUB_REPOSITORY_URL>
   cd <YOUR_REPOSITORY_FOLDER>
   ```

   Use your GitHub repository URL and folder name in these commands.

3. Double-click **`run_windows.bat`** in the repository root.
4. On the first run, the launcher creates `.venv`, installs Python dependencies and React/Vite packages, checks ports, backs up any existing local database, and starts both servers.
5. Open **http://127.0.0.1:5173/** if the browser does not open automatically. Keep both Command Prompt server windows running.
6. Check API health at **http://127.0.0.1:8000/api/health**. A successful response contains `"status": "ok"`.

To stop the app, close the Backend and Frontend terminal windows or press `Ctrl+C` in each.

### Option B - Manual Windows setup

Open **Command Prompt 1** in the repository root:

```bat
py -3.13 -m venv .venv
.venv\Scripts\python.exe -m pip install -r requirements.txt
.venv\Scripts\python.exe -m uvicorn backend.main:app --host 127.0.0.1 --port 8000
```

Open **Command Prompt 2**, from the same repository root:

```bat
cd frontend
npm install
npm run dev
```

Open **http://127.0.0.1:5173/**.

### Option C - macOS or Linux

From the repository root:

```bash
bash run_mac_linux.sh
```

This script starts both services and stops the API when the script exits. Windows is the primary project demonstration environment; browser and platform differences should be checked locally.

## 9. User guide - how to explore StudyFlow

1. **Sign in** - click **Open StudyFlow demo** for a fictional sample account. You can also create a separate local account. Do not upload real private information to a shared demo account.
2. **Dashboard** - choose **Data Mining** and review the four top metrics: Latest Quiz, Study Time This Week, Topics Practiced and Suggested Study Time Today. Look at the attention and next-action sections below.
3. **Learning Journey** - review saved topic practice and quiz performance. These are descriptive records from the selected account, not a trained prediction.
4. **Algorithm Lab** - open **Interactive Lab**, choose **Data Mining**, and select a dataset and algorithm. Click the control(s), then run the experiment.
5. **EDA** - select **OULAD - 1500 historical enrolments**. Run the analysis and read the distribution and missing-value output.
6. **Preprocessing** - change the imputation or standardization option. Inspect the resulting features and missing-value counts.
7. **K-Means** - keep OULAD selected, run `k = 2`, change to `k = 5`, and compare silhouette and inertia.
8. **DBSCAN** - keep OULAD selected, try `eps = 0.7` and `min_samples = 4`, and examine clusters and noise points.
9. **Apriori** - switch to **Synthetic Data**. Change minimum support (for example 0.075, then 0.30). This experiment requires transaction baskets, which the bundled OULAD sample does not contain.
10. **Algorithm Tutor** - ask something like "What does confidence mean in Apriori?" Review the contextual explanation; treat any AI-generated text as unverified unless checked against course materials.
11. **Smart Quiz or Study Planner** - return to the wider learning application to practice or plan the next study session.

**Important:** The Algorithm Lab returns model metrics based on the selected experiment dataset. It does not use a current student's private quiz records as the input to the OULAD classifier.


### 9.1 Real screenshots - complete student journey

The following screenshots were taken from the real local StudyFlow demonstration. The account is a **fictional demo workspace**. The purpose is to show working screens, not to claim that the app has improved grades or to confuse demo records with research data.

**My Subjects - syllabus topics, materials and assignments**

![My Subjects overview and coverage](docs/cmpe255/screenshots/my_subjects_overview.png)

![My Subjects upload and assignment panels](docs/cmpe255/screenshots/my_subjects_materials.png)

**Smart Quiz and Learning Journey - practice and saved progress**

![Smart Quiz setup and saved results](docs/cmpe255/screenshots/smart_quiz.png)

![Learning Journey progress and personalized study resource](docs/cmpe255/screenshots/learning_journey_overview.png)

![Learning Journey roadmap and next step](docs/cmpe255/screenshots/learning_journey_roadmap.png)

**Study Planner - work priorities, actual time and availability**

![Study Planner study recommendations and timer](docs/cmpe255/screenshots/study_planner_today.png)

![Study Planner calendar and study time analytics](docs/cmpe255/screenshots/study_planner_analytics.png)

**Ask StudyFlow and the learning-focused Algorithm Lab**

![Ask StudyFlow DBSCAN response grounded in Data Mining demo notes](docs/cmpe255/screenshots/ask_studyflow.png)

![Algorithm Lab Learn and Practice algorithm list and concept check](docs/cmpe255/screenshots/algorithm_lab_learn_and_practice.png)

![Second Learn and Practice view with algorithm topics and concept check](docs/cmpe255/screenshots/interactive_kmeans_tutor.png)

**Screenshot quality note:** The uploaded file `AlgorithmLab2(1).PNG` is an exact duplicate of `AlgorithmLab_K_Means1.PNG`. We keep it in the screenshot folder as a source alias, but show it only once in the report and README.

## 10. Running experiments again - training and inference

The Interactive Lab calls `POST /api/lab/interactive/run` in FastAPI. When a student clicks **Run**, the backend processes the selected dataset and fits the requested experiment model where applicable. For classifiers, it produces predictions on a held-out portion of the **experiment** dataset and returns the resulting metrics. This is **local experiment training/inference**, not an automatically deployed persistent model serving live student accounts.

### A. Reproduce the Data Mining report evidence

The companion submission files include `CMPE255_Report_Experiment_Evidence.py` and `CMPE255_Report_Experiment_Evidence.json`. Place the Python script in the repository root, **beside the `backend/` folder**. From that directory, after Python dependencies are installed:

**Windows**

```bat
.venv\Scripts\python.exe CMPE255_Report_Experiment_Evidence.py
```

**macOS/Linux**

```bash
.venv/bin/python CMPE255_Report_Experiment_Evidence.py
```

This reads the packaged OULAD sample, reruns the K-Means sweep, classification and feature-removal experiments, then performs five-fold model selection. It writes `CMPE255_Report_Experiment_Evidence.json` to the same folder. Results may vary slightly with dependency versions.

### B. Run the broader reproducible academic pipeline

From the repository root:

```bat
.venv\Scripts\python.exe academic/run_experiments.py --dataset synthetic
```

It writes metrics and CSV output files under `academic/results/synthetic/`. This research runner uses **fictional data**; do not relabel its results as historical OULAD performance.

To run the **full-data** OULAD research pipeline, separately obtain the original OULAD CSV archive and place its files into `academic/data/OULAD/`. Then run:

```bat
.venv\Scripts\python.exe academic/run_experiments.py --dataset oulad --oulad-dir academic/data/OULAD --max-students 400 --days 56
```

This full-data path requires files such as `studentInfo.csv`, `studentVle.csv`, `vle.csv`, `studentAssessment.csv` and `assessments.csv`. It is a **different pipeline** from the bundled 1,500-enrolment `studentInfo` sample. See [academic/README.md](academic/README.md) for details.

### C. Model deployment status

- **Implemented:** Local browser UI, FastAPI experiment endpoint, Python model execution, metric responses and experiment plots.
- **Implemented:** Reproducible local Python research scripts and test commands.

We prefer to show an honest local demonstration with real metrics instead of claim production capabilities that have not been tested.

## 11. Testing and troubleshooting

### Backend regression tests

From the repository root with the Python packages installed:

**Windows Command Prompt**

```bat
set STUDYFLOW_DB=%TEMP%\studyflow_cmpe255_test.sqlite3
.venv\Scripts\python.exe -m pytest tests -q --disable-warnings
```

**macOS/Linux**

```bash
STUDYFLOW_DB=/tmp/studyflow_cmpe255_test.sqlite3 PYTHONPATH=. .venv/bin/python -m pytest tests -q --disable-warnings
```

**Backend tests:** 56 tests passed. The team also completed the Windows application demonstration.

**Windows verification helper:** Run `VERIFY_PROJECT.bat` to check backend tests, API health and frontend build, then read `verification_results/latest_verification.txt` for the actual outcome.

**Frontend production build** (run after installing npm packages):

```bat
cd frontend
npm run build
```

Do not report the production build as passed until it succeeds on your machine.

### Common issues

| Problem | What to try |
|---|---|
| Frontend remains blank or cannot connect | Check that both backend and frontend terminals are still open. Try `/api/health` on port 8000. |
| Port already in use | Stop another application using ports 8000 or 5173, then restart. |
| Python dependency error | Run `.venv\Scripts\python.exe -m pip install -r requirements.txt` from the project root. |
| Vite module missing | In `frontend/`, run `npm install`, then `npm run dev`. |
| Algorithm Tutor has no internet/Ollama response | Use the built-in offline explanation mode; online and local-model options are optional. |
| Apriori cannot run on OULAD sample | Choose **Synthetic Data**; the bundled `studentInfo` sample does not contain weekly activity baskets. |

For more help, see [TROUBLESHOOTING.md](TROUBLESHOOTING.md) and [KNOWN_LIMITATIONS.md](KNOWN_LIMITATIONS.md).

## 12. Project structure

```text
StudyFlow_AI_Zero_Cost/
|-- backend/                         # FastAPI, data access and Algorithm Lab execution
|-- frontend/                        # React/Vite application
|-- academic/
|   |-- data/                        # OULAD sample and Coursera metadata
|   |-- notebooks/                   # CMPE 255 and CMPE 256 experiments
|   |-- results/                     # Experiment metrics and CSV outputs
|   `-- run_experiments.py           # Reproducible academic pipeline
|-- synthetic/                       # Fictional test and demonstration data
|-- legacy_research/                 # Earlier research code and experiments
|-- tests/                           # Backend and frontend smoke tests
|-- docs/cmpe255/                    # Report, slides, diagrams and result figures
|-- CMPE255_Report_Experiment_Evidence.py
|-- CMPE255_Report_Experiment_Evidence.json
|-- requirements.txt
|-- run_windows.bat
|-- run_mac_linux.sh
|-- VERIFY_PROJECT.bat
|-- DATA_MINING_DEMO.md
`-- README.md
```

## 13. Project deliverables

| Required item | Location or status |
|---|---|
| Public source code and runnable full-stack application | **This GitHub repository**, once pushed publicly and tested from a fresh clone |
| README with setup, run and user directions | `README.md` |
| Project report with abstract, related work, data, methods, experiments and conclusion | [CMPE 255 report](docs/cmpe255/EliteSquad_CMPE255_Data_Mining_Final_Project_Report.docx) |
| Presentation slides | [CMPE 255 PowerPoint](docs/cmpe255/EliteSquad_CMPE255_Data_Mining_Presentation_FIXED.pptx) |
| Architecture, data-flow, sequence and class diagrams | `docs/cmpe255/figures/` |
| CRISP-DM artifacts | README Section 5, report Section 4 and experiment evidence files |
| Reproducible training, inference and evaluation evidence | Report evidence script/JSON and `academic/run_experiments.py` |
| 5-15 minute recorded demo video | **Project video:** [Watch on YouTube](https://youtu.be/WgaMGrNItvw) |
| Public GitHub URL accessible without sign-in | Add your public repository URL |
| Genuine application screenshots | **Complete:** actual screenshots from the local app added under `docs/cmpe255/screenshots/` |

**Project presentation video:** [Watch on YouTube](https://youtu.be/WgaMGrNItvw)

## 14. References and further reading

- **OULAD:** Open University Learning Analytics Dataset. See the dataset information in `academic/data/OULAD_SAMPLE_ATTRIBUTION.md` and [DATASET_GUIDE.md](DATASET_GUIDE.md).
- **CRISP-DM:** The methodology used to organize data understanding, preparation, modeling, evaluation and deployment. See our report for the detailed mapping.
- **scikit-learn:** Used for K-Means, DBSCAN, PCA, Isolation Forest, Random Forest, Logistic Regression and evaluation metrics.
- **Project documentation:** [ACADEMIC_CONCEPT_MAPPING.md](ACADEMIC_CONCEPT_MAPPING.md), [ALGORITHM_GUIDE.md](ALGORITHM_GUIDE.md), [DATA_MINING_DEMO.md](DATA_MINING_DEMO.md), [KNOWN_LIMITATIONS.md](KNOWN_LIMITATIONS.md).

---

**EliteSquad | CMPE 255 - Data Mining | Fall 2026**  
Our main learning: **Data Mining is not only about running an algorithm. We need to understand the input data, test different approaches, compare results and explain what the results actually mean.**

