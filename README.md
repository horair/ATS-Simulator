# ATS-Simulator

I created an ATS simulator which enhances a resume using the job description provided. The system analyzes the similarity between the resume and the job description, identifies missing keywords, and generates an improved version of the resume that is more aligned with the job requirements.

The goal of this project is to simulate how Applicant Tracking Systems evaluate resumes and help candidates optimize their resumes for better ATS compatibility.

---

## Features

- Calculates ATS compatibility score between resume and job description
- Extracts important keywords from the job description
- Identifies missing keywords in the resume
- Enhances the resume by naturally integrating missing keywords using AI
- Provides an improved ATS score after enhancement

---

## Technologies Used

### Backend
- FastAPI
- Uvicorn

### Natural Language Processing
- spaCy
- Sentence Transformers
- scikit-learn

### AI Integration
- OpenAI API

### Frontend
- HTML
- CSS
- Jinja Templates

---

## How It Works

1. The user provides a resume and a job description.
2. The text is preprocessed and analyzed using NLP techniques.
3. Keywords are extracted from the job description using TF-IDF and linguistic analysis.
4. Sentence embeddings are generated to compute semantic similarity.
5. Cosine similarity is used to calculate an ATS score.
6. Missing keywords are identified.
7. AI generates an enhanced version of the resume incorporating those keywords.

---

## Project Structure

```
ATS-Simulator
│
├── app.py
├── requirements.txt
│
├── templates
│   ├── index.html
│   ├── enhance_resume.html
│   └── extract_keywords.html
│
└── static
    ├── style.css
    └── script.js
```

---

## Running the Project Locally

Clone the repository

```bash
git clone https://github.com/yourusername/ATS-Simulator.git
cd ATS-Simulator
```

Install dependencies

```bash
pip install -r requirements.txt
```

Download spaCy model

```bash
python -m spacy download en_core_web_sm
```

Run the application

```bash
uvicorn app:app --reload
```

Open in your browser

```
http://127.0.0.1:8000
```

---

## Deployment

This project can be deployed using services like Render.

Start command:

```bash
uvicorn app:app --host 0.0.0.0 --port 10000
```

Build command:

```bash
pip install -r requirements.txt
python -m spacy download en_core_web_sm
```

---

## Future Improvements

- Upload resume files (PDF / DOCX)
- Visual comparison between original and enhanced resume
- Skill extraction and ranking
- Support multiple job descriptions

---

## License

This project is open source and available under the MIT License.