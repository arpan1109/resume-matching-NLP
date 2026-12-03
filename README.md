# NLP Resume Matcher

An interactive NLP-powered application that analyzes resume–job description alignment using classical Natural Language Processing techniques. It extracts technical skills, calculates text similarity and skill coverage, identifies potential skill gaps, and generates a downloadable analysis report.

## Live Demo

[Try the Resume Matcher](https://nlp-resume-matcher.streamlit.app)

## Features

### 1. Flexible Document Input
- Upload resumes in PDF, DOCX, or TXT format.
- Paste resume text directly into the application.
- Upload job descriptions as PDF, DOCX, or TXT files, or paste the text directly.
- Includes sample resume and job description text for testing without uploading personal documents.

### 2. NLP-Based Text Matching
- Extracts text from resumes and job descriptions.
- Applies text normalization and preprocessing.
- Converts both documents into TF-IDF vectors.
- Calculates cosine similarity to measure textual alignment.

### 3. Technical Skill Matching
- Uses a transparent, rule-based technical keyword dictionary.
- Identifies technical skills present in the resume and job description.
- Displays matched skills and skills not detected in the resume.
- Calculates job-description skill coverage based on recognized skills.

### 4. Important Job-Description Terms
- Identifies important terms using TF-IDF.
- Displays whether each term was found in the resume.
- Helps users identify relevant keywords that may be missing from their resume.

### 5. Analysis Report
- Displays text similarity, matched skills, and skill coverage.
- Shows the number of matched skills and skills not detected.
- Provides a downloadable analysis report for further review.

## How It Works

1. Upload a resume or paste its text.
2. Upload a job description or paste its text.
3. The application extracts and preprocesses the document text.
4. TF-IDF vectors and cosine similarity are used to measure textual alignment.
5. A technical keyword dictionary identifies matched and missing skills.
6. The application displays the results and generates a downloadable report.

## Tech Stack

- Python
- Streamlit
- Scikit-learn
- TF-IDF Vectorization
- Cosine Similarity
- PDFPlumber
- NLP Text Preprocessing
- Rule-Based Skill Extraction

## Run Locally

Clone the repository:

```bash
git clone https://github.com/arpan1109/resume-matching-NLP.git
cd resume-matching-NLP
```

Install the dependencies:

```bash
pip install -r requirements.txt
```

Run the application:

```bash
streamlit run app.py
```

## Limitations

The application measures text similarity and recognized skill coverage. These scores are not hiring probabilities or guarantees of job suitability.

A skill marked as missing may still be present in the resume but not detected by the application's keyword matching rules. Users should review the results and tailor their resumes truthfully.

## Author

Arpan Pal

[GitHub](https://github.com/arpan1109) | [LinkedIn](https://www.linkedin.com/in/arpan-pal-2k04/)
