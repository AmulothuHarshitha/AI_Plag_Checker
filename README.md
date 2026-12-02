# AI Plag Checker

**Intelligent AI-powered plagiarism, paraphrase, and authorship consistency checker built with Streamlit, Sentence Transformers, and FAISS.**

[![Live Demo](https://img.shields.io/badge/Live%20Demo-Streamlit%20Cloud-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white)](https://amulothuharshitha-ai-plag-checker-appapp-r6vnek.streamlit.app/)
[![GitHub Repository](https://img.shields.io/badge/GitHub-AI__Plag__Checker-181717?style=for-the-badge&logo=github)](https://github.com/AmulothuHarshitha/AI_Plag_Checker)
[![Python](https://img.shields.io/badge/Python-3.11%2B-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![Streamlit](https://img.shields.io/badge/Built%20With-Streamlit-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white)](https://streamlit.io/)

---

## Live Demo

Try the deployed application on Streamlit Community Cloud:

👉 **[Launch AI Plag Checker Live App](https://amulothuharshitha-ai-plag-checker-appapp-r6vnek.streamlit.app/)**

---

## Introduction

**AI Plag Checker** is an end-to-end plagiarism detection and academic integrity analysis platform built for students and educators. Unlike basic string-matching tools, it combines dense semantic embeddings (`FAISS` vector search), `TF-IDF` lexical matching, cross-encoder paraphrase classification, live web source verification, cross-student similarity checks, and stylometric writing-style fingerprinting inside an interactive Streamlit web application.

---

## Keywords

`AI Plagiarism Detection` · `Natural Language Processing (NLP)` · `Semantic Similarity` · `Sentence Transformers` · `FAISS` · `Paraphrase Detection` · `Cross-Encoder` · `Stylometry` · `Multilingual NLP` · `Streamlit`

---

## Project Workflow

The application routes authenticated users through a multi-stage analysis pipeline implemented in `app/app.py`, `model/`, and `utils/`:

```mermaid
flowchart LR
    A["Input Text / PDF"] --> B["Preprocess & Tokenize (NLTK)"]
    B --> C["Citation Filter (APA / Quotes / Refs)"]
    C --> D["FAISS + TF-IDF Engine"]
    D --> E["Cross-Encoder Paraphrase Check"]
    D --> F["Web Search (SerpAPI + Scraper)"]
    B --> G["Cross-Student FAISS Index"]
    B --> H["Style Fingerprint & Anomaly Check"]
    E & F & G & H --> I["Trust Score, Heatmaps & PDF Report"]
```

1. **Authentication (`utils/auth_manager.py`):** Users sign in or register as a `student` or `teacher` using SHA-256 password hashing.
2. **Text Extraction & Citation Filtering (`utils/pdf_parser.py`, `utils/text_processing.py`, `utils/citation_checker.py`):** Text from pasted input or uploaded PDFs (`PyMuPDF`) is normalized and sentence-tokenized (`NLTK`), and properly cited sentences (e.g., quoted text, APA `(Author, Year)` citations, `[1]` references, `et al.`) are excluded before scoring.
3. **Hybrid Similarity Search (`model/plagiarism_engine.py`, `model/embedding_model.py`):** Uncited sentences are encoded using `SentenceTransformer` embeddings and searched against a normalized `FAISS` inner-product index (`IndexFlatIP`) alongside `TF-IDF` cosine similarity (`scikit-learn`).
4. **Deep Verification (`model/paraphrase_classifier.py`, `model/internet_detector.py`, `model/cross_student_detector.py`):** Flagged sentences (`>= 0.65`) are evaluated by a `CrossEncoder` (`cross-encoder/stsb-roberta-base`) for paraphrasing, sentences (`>= 0.40`) are checked against Google search results via SerpAPI and `BeautifulSoup`, and submissions are compared against a persistent cross-student FAISS index.
5. **Authorship & Reporting (`model/style_fingerprint.py`, `model/anomaly_detector.py`, `utils/trust_score.py`, `utils/section_heatmap.py`, `utils/report_generator.py`):** Stylometric features across Introduction, Body, and Conclusion are plotted on a Plotly radar chart, historical submission anomalies are flagged, a composite Trust Score is computed, and a downloadable PDF report is generated via `ReportLab`.

---

## Features

Implemented directly in the repository source code:

- **Role-Based Authentication & Persistence (`utils/auth_manager.py`, `utils/submission_tracker.py`):** Separate **Teacher** (`Dashboard`, `Batch Upload`, `Compare Students`, `Check Single`, `All Submissions`) and **Student** (`Check Assignment`, `My History`) interfaces with SHA-256 password hashing and JSON-backed user/submission storage.
- **Hybrid Semantic & Exact Plagiarism Detection (`model/plagiarism_engine.py`):** Combines FAISS vector similarity with TF-IDF cosine similarity to classify every sentence into *High Plagiarism* (`>= 0.90`), *Strong Similarity* (`>= 0.80`), *Possible Paraphrasing* (`>= 0.70`), or *Clean* (`< 0.70`).
- **English & Multilingual Detection (`model/embedding_model.py`):** Switchable in the sidebar between **English** (`all-MiniLM-L6-v2`) and **Multilingual** (`paraphrase-multilingual-MiniLM-L12-v2`, supporting Telugu, Tamil, Hindi, Kannada, and 50+ languages).
- **Citation Filtering (`utils/citation_checker.py`):** Automatically detects and excludes properly cited sentences (quoted strings `"..."`, APA `(Author, YYYY)`, numbered references `[1]`, `et al.`, `According to`, `As stated by`, etc.) and lists them in an expandable summary.
- **Cross-Encoder Paraphrase Analysis (`model/paraphrase_classifier.py`):** Uses `cross-encoder/stsb-roberta-base` to re-score flagged `(sentence, match)` pairs and distinguish direct copies from paraphrased rewrites.
- **Live Internet Source Matching (`model/internet_detector.py`, `utils/web_scraper.py`):** Searches Google via SerpAPI (`google-search-results`), fetches webpage paragraphs with `requests` + `BeautifulSoup`, and scores sentence similarity against live web pages.
- **Cross-Student & Batch Class Analysis (`model/cross_student_detector.py`, `utils/batch_processor.py`):**
  - Maintains a persistent cross-student FAISS index (`database/student_index.bin`) to flag matches against previous student submissions.
  - Allows teachers to upload multiple student PDFs at once, view per-student plagiarism metrics, inspect a Plotly student-to-student similarity matrix heatmap, and surface the top 3 most suspicious pairs.
- **Side-by-Side Student Diff Viewer (`utils/diff_viewer.py`):** Compares two uploaded student PDFs sentence-by-sentence (`>= 0.75` cosine similarity) and renders a color-coded HTML diff comparison.
- **Writing Style Fingerprint (`model/style_fingerprint.py`):** Analyzes stylometric features across Introduction, Body, and Conclusion (*average sentence length*, *vocabulary richness*, *average word length*, *punctuation density*, *stopword ratio*) and plots a Plotly radar chart to flag potential multiple-author shifts (`THRESHOLD = 0.35`).
- **Submission Anomaly Detection (`model/anomaly_detector.py`):** Compares the current submission against student history (when `>= 2` past submissions exist) to flag z-score plagiarism spikes (`z > 2.0`), trust score jumps, low sentence-length variance (`< 8.0`), unusually high vocabulary richness (`> 0.85`), and 3+ submissions in a single day.
- **Composite Trust Score, Visual Analytics & PDF Export (`utils/trust_score.py`, `utils/section_heatmap.py`, `utils/report_generator.py`):** Computes a composite Trust Score (*ORIGINAL*, *SUSPICIOUS*, *LIKELY COPIED*, *CONFIRMED PLAGIARISM*), displays a Plotly gauge, section-wise intensity bar chart, sentence-level timeline, highlighted document view, and generates a downloadable PDF report.

---

## Technologies Used

Verified from `requirements.txt` and project source files:

| Category | Technologies |
| :--- | :--- |
| **Web Framework & UI** | `streamlit`, custom HTML/CSS blocks |
| **NLP & Deep Learning** | `sentence-transformers` (`all-MiniLM-L6-v2`, `paraphrase-multilingual-MiniLM-L12-v2`, `cross-encoder/stsb-roberta-base`), `nltk` |
| **Vector Search & ML** | `faiss-cpu` (`IndexFlatIP`), `scikit-learn` (`TfidfVectorizer`, `cosine_similarity`), `numpy`, `pandas` |
| **Web Search & Scraping** | `google-search-results` / `serpapi`, `requests`, `beautifulsoup4` |
| **Visualization & Reporting** | `plotly`, `matplotlib`, `seaborn`, `reportlab`, `pymupdf` (`fitz`) |
| **Environment & Deployment** | `python-dotenv`, `anthropic` (used in `utils/ai_explainer.py`), `Dockerfile`, `packages.txt` |

---

## Project Architecture / Folder Structure

```text
AI_Plag_Checker/
├── app/
│   └── app.py                          # Main Streamlit application (auth wall, teacher & student views)
├── data/
│   └── dataset.txt                     # Reference text dataset
├── database/
│   ├── .streamlit/
│   │   ├── config.toml                 # Streamlit server configuration
│   │   └── faiss_index.bin             # Prebuilt FAISS vector index (384-dim, 107 sentences)
│   └── sentences.pkl                   # Serialized reference sentences for FAISS index
├── model/
│   ├── anomaly_detector.py             # Historical z-score & writing variance anomaly detector
│   ├── cross_student_detector.py       # Cross-student FAISS similarity index
│   ├── embedding_model.py              # English & multilingual SentenceTransformer wrapper
│   ├── internet_detector.py            # SerpAPI web search + similarity scoring
│   ├── paraphrase_classifier.py        # Cross-encoder paraphrase detection
│   ├── plagiarism_engine.py            # Hybrid FAISS + TF-IDF detection engine
│   └── style_fingerprint.py            # Section-wise stylometric fingerprinting
├── utils/
│   ├── ai_explainer.py                 # Standalone Anthropic sentence explanation helper
│   ├── auth_manager.py                 # User registration, login, and role management
│   ├── batch_processor.py              # Multi-PDF class batch analyzer
│   ├── citation_checker.py             # Regex citation detection and filtering
│   ├── dataset_cleaner.py              # English dataset cleaning script
│   ├── dataset_cleaner_multi.py        # Multilingual dataset preparation script
│   ├── diff_viewer.py                  # Side-by-side HTML diff builder
│   ├── pdf_parser.py                   # PyMuPDF PDF text extraction
│   ├── report_generator.py             # ReportLab PDF report generator
│   ├── section_heatmap.py              # Plotly section heatmap & sentence timeline
│   ├── submission_tracker.py           # Per-student submission logs & teacher dashboard stats
│   ├── text_processing.py              # Text normalization & NLTK sentence tokenization
│   ├── trust_score.py                  # Composite Trust Score & verdict calculator
│   └── web_scraper.py                  # Webpage paragraph extractor (BeautifulSoup)
├── build_index.py                      # Build base FAISS index from dataset
├── build_index_english.py              # Build large English FAISS index (Wikipedia + dataset.txt)
├── build_index_multilingual.py         # Build multilingual FAISS index
├── build_student_index.py              # Seed cross-student FAISS index
├── done.py                             # NLTK Punkt resource downloader
├── Dockerfile                          # Container configuration (runs app/app.py on port 8501)
├── packages.txt                        # System package dependencies (build-essential)
├── requirements.txt                    # Python package dependencies
├── final.png                           # Feature comparison graphic
├── .gitignore                          # Git exclusions for secrets, caches, & large files
├── .gitattributes                      # Git LFS attributes for large datasets
└── README.md                           # Project documentation
```

## Prerequisites

Before setting up the project locally, make sure you have:

- **Python 3.11 or higher** ([Download Python](https://www.python.org/downloads/))
- **Git for Windows** ([Download Git](https://git-scm.com/install/windows))
- **pip** (included with standard Python installations)
- **Windows PowerShell** (available by default on Windows)

---

## Installation and Setup

Open Windows PowerShell and clone the repository:

```powershell
git clone https://github.com/AmulothuHarshitha/AI_Plag_Checker.git
cd AI_Plag_Checker
```

---

## Virtual Environment Creation and Activation (Windows)

Create a virtual environment:

```powershell
py -m venv .venv
```

Activate the virtual environment:

```powershell
.\.venv\Scripts\Activate.ps1
```

If PowerShell blocks activation, run:

```powershell
Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass
```

Then activate again:

```powershell
.\.venv\Scripts\Activate.ps1
```

---

## Dependency Installation

Install all required dependencies from `requirements.txt`:

```powershell
python -m pip install -r requirements.txt
```

*Note: On first run, NLTK downloads `punkt`, `punkt_tab`, and `stopwords`, and Sentence Transformers downloads the required pretrained models automatically.*

---

## Run the Application

Start the Streamlit application from the project root directory:

```powershell
streamlit run app/app.py
```

The application will open in your browser at:

`http://localhost:8501`


## How to Use the Application

1. **Register or Log In:**
   - Open the **Register** tab to create an account and choose a role (`student` or `teacher`), then sign in from the **Login** tab.
2. **Select Language Mode:**
   - In the sidebar, select **English** or **Multilingual (Telugu, Tamil, 50+ languages)**.
3. **Student Mode:**
   - **Check Assignment:** Paste text or upload a PDF, optionally enable filters (*Exact copied text only*, *Paraphrased sentences only*, *Section-wise analysis*, *Highlight document*), and click **Check Plagiarism** to view your Trust Score banner, gauge, section heatmap, sentence timeline, paraphrase analysis, internet matches, cross-student checks, anomaly alerts, writing style radar chart, and download a PDF report.
   - **My History:** Review your plagiarism score and Trust Score trends over time.
4. **Teacher Mode:**
   - **Dashboard:** Monitor total submissions, average plagiarism score, top flagged students, trend charts, recent submissions, and registered users.
   - **Batch Upload:** Upload multiple student PDFs together to compute class-wide plagiarism summaries, a student-to-student similarity matrix heatmap, and top suspicious pairs.
   - **Compare Students:** Upload two student PDFs to calculate overall similarity and inspect a side-by-side color-coded HTML diff view.
   - **Check Single / All Submissions:** Analyze individual texts/PDFs or filter all student submission logs.

---
## Author

**Amulothu Harshitha**
- GitHub Profile: [https://github.com/AmulothuHarshitha](https://github.com/AmulothuHarshitha)
- Project Repository: [https://github.com/AmulothuHarshitha/AI_Plag_Checker](https://github.com/AmulothuHarshitha/AI_Plag_Checker)
- Live Application: [https://amulothuharshitha-ai-plag-checker-appapp-r6vnek.streamlit.app/](https://amulothuharshitha-ai-plag-checker-appapp-r6vnek.streamlit.app/)

---

## Acknowledgements

- [Streamlit](https://streamlit.io/) — Web application framework and Community Cloud hosting
- [Sentence-Transformers](https://www.sbert.net/) & [Hugging Face](https://huggingface.co/) — Pretrained semantic embedding and cross-encoder models
- [FAISS](https://github.com/facebookresearch/faiss) — Fast similarity search over dense embeddings
- [scikit-learn](https://scikit-learn.org/) & [NLTK](https://www.nltk.org/) — TF-IDF vectorization, cosine similarity, and sentence tokenization
- [PyMuPDF](https://pymupdf.readthedocs.io/), [Plotly](https://plotly.com/python/), and [ReportLab](https://www.reportlab.com/) — PDF parsing, interactive visualizations, and PDF report generation
- [BeautifulSoup](https://www.crummy.com/software/BeautifulSoup/) & [SerpAPI](https://serpapi.com/) — Web scraping and search integration
