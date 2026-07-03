# Clinical Report AI Assistant

> An AI-powered clinical documentation review platform that analyzes uploaded clinical reports, generates structured patient summaries, extracts key medical entities, identifies potential documentation gaps, and assists healthcare professionals through an interactive dashboard.

---

## Overview

Clinical Report AI Assistant is a proof-of-concept healthcare AI application developed for the Cotiviti Intern Assessment.

The application demonstrates how generative AI can streamline clinical documentation review by automatically analyzing uploaded medical reports and presenting key findings in a structured, easy-to-read format.

Rather than manually reviewing lengthy clinical documents, healthcare professionals can quickly understand a patient's condition through AI-generated summaries, extracted clinical entities, medication and allergy identification, laboratory interpretation, and documentation quality checks.

The project combines modern AI with an intuitive Streamlit interface to simulate an intelligent clinical documentation assistant.

---

## Features

### AI Clinical Analysis

- AI-generated patient summaries
- Automatic extraction of clinical findings
- Context-aware document understanding using Google Gemini
- Intelligent processing of uploaded PDF clinical reports

### Clinical Information Extraction

- Chief complaint identification
- Medical history extraction
- Medication identification
- Allergy detection
- Laboratory result extraction
- Imaging result extraction
- Diagnoses and treatment plans

### Documentation Review

- Potential documentation gap detection
- Missing or incomplete clinical information
- Structured review dashboard
- Clinical documentation quality assistance

### Interactive Dashboard

- Modern Streamlit interface
- Upload and analyze PDF reports
- Organized clinical sections
- Color-coded findings
- Responsive user interface

---

## Screenshots

> Add screenshots after uploading the repository.

Suggested screenshots:

```
assets/dashboard.png
assets/upload.png
assets/clinical-summary.png
assets/documentation-review.png
```

---

## Tech Stack

### Frontend

- Streamlit

### Backend

- Python
- Google Gemini API
- PyPDF
- Pandas
- Regular Expressions (Regex)

### AI & NLP

- Google Gemini
- Prompt Engineering
- Clinical Information Extraction
- Natural Language Processing (NLP)

---

## Repository Structure

```text
Clinical-Report-AI-Assistant/
│
├── report/
│   ├── Final Report (.docx)
│   └── Final Report (.pdf)
│
├── presentation/
│   ├── PowerPoint (.pptx)
│   └── Presentation (.pdf)
│
├── poc/
│   ├── app.py
│   ├── requirements.txt
│   ├── assets/
│   └── sample_demo.pdf
│
├── video/
│   └── Demonstration.mp4
│
├── assets/
│
├── README.md
└── LICENSE
```

---

## Installation

### Clone the Repository

```bash
git clone https://github.com/YOUR_USERNAME/Clinical-Report-AI-Assistant.git

cd Clinical-Report-AI-Assistant
```

---

### Install Dependencies

```bash
pip install -r requirements.txt
```

---

### Launch the Application

```bash
streamlit run app.py
```

---

## Example Workflow

1. Upload a clinical report (PDF).
2. The application extracts readable text from the document.
3. Google Gemini analyzes the clinical information.
4. The system:
   - Generates a patient summary
   - Extracts medications and allergies
   - Identifies laboratory and imaging findings
   - Detects documentation issues
   - Organizes results into an interactive dashboard
5. Healthcare professionals review the generated clinical insights.

---

## Example Output

```
Patient Summary
------------------------------------------------
65-year-old patient presenting with worsening
shortness of breath and lower extremity edema.

Medical History
• Congestive Heart Failure
• Type 2 Diabetes Mellitus
• Hypertension

Medications
• Furosemide
• Metformin
• Lisinopril

Documentation Issues
• Missing follow-up recommendations
• Allergy section incomplete
```

---

## Future Improvements

- Multi-document patient review
- Electronic Health Record (EHR) integration
- FHIR compatibility
- Medical coding assistance (ICD-10/CPT)
- Physician note generation
- Clinical timeline visualization
- Risk scoring
- Secure cloud deployment

---

## What I Learned

Building this project strengthened my experience with:

- Healthcare AI workflows
- Large Language Model integration
- Prompt engineering
- Clinical document processing
- PDF parsing
- Streamlit application development
- Natural Language Processing
- Information extraction
- Human-centered interface design

---

## Disclaimer

This project was developed as part of the Cotiviti Intern Assessment and is intended for educational and demonstration purposes only.

All clinical documents included in this repository contain synthetic demonstration data. No protected health information (PHI), real patient records, or confidential medical information are included.

This application is not intended for clinical decision-making or production healthcare use.

---

## Author

**Shrihan Anikapati**

Electrical & Computer Engineering Honors  
Mathematics Major  
The University of Texas at Austin

GitHub: https://github.com/shri30a

LinkedIn: https://www.linkedin.com/in/shrihan-anikapati/

---

## License

This project is licensed under the MIT License.
