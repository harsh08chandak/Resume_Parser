# AI-Powered Resume Parser & Job Matcher

An intelligent, automation-focused talent screening system that extracts content from candidate resumes (supporting PDF and DOCX formats), analyzes skills, and compares them against target Job Descriptions using advanced Natural Language Processing (NLP). The application computes a semantic match score and delivers a final evaluation verdict to streamline the hiring process.

## Key Features

- **Multi-Format Extraction**: Flawlessly parses text out of `.pdf` and `.docx` resumes.
- **Skill Extraction**: Identifies and extracts technical skills and domain expertise from both the resume and the Job Description.
- **Semantic Analysis**: Computes a dynamic match score using NLP and semantic similarity instead of simple keyword matching.
- **Structured Hiring Verdict**: Returns a structured assessment (e.g., Excellent Fit, Strong Match, Gap Identified) along with actionable feedback on missing skills.

## Technologies Used

- **Language**: Python 3.9+
- **File Parsing**: PyPDF2, python-docx
- **NLP / AI Engine**: Groq API (Llama-3-70b) / spaCy
- **API Framework**: FastAPI (optional, if deployed)

## System Workflow

1. **Upload**: User uploads a resume (PDF/DOCX) and inputs a Job Description.
2. **Extraction**: Text is extracted and structured using localized document parsers.
3. **Skill Analysis**: The AI engine maps explicit skills and implicit concepts.
4. **Evaluation**: Matches extracted credentials to the JD requirements.
5. **Output**: Renders a match percentage, list of matching skills, list of missing skills, and a final fit verdict.

## Installation & Setup

### 1. Clone the Repository
```bash
git clone https://github.com/harsh08chandak/Resume-Parser.git
cd Resume-Parser
