# resume-automation-ats

AI-assisted resume automation and ATS relevance scoring workflow built using n8n and JavaScript.

## Overview
This project automates the process of evaluating resume relevance against job descriptions using a structured, explainable workflow. It is designed to reduce manual screening effort while maintaining accuracy, transparency, and control over how relevance is calculated.

The system ingests resumes and job descriptions in PDF format, extracts text, compares them using keyword-based logic, and produces a relevance score along with an explanation of matched skills. Results are logged automatically for review and tracking.

## Problem Statement
Manual resume screening is time-consuming, inconsistent, and difficult to scale. ATS systems often act as black boxes, making it hard to understand why a resume is shortlisted or rejected. This project focuses on:
- Automating repetitive screening tasks
- Keeping scoring logic transparent and interpretable
- Avoiding false skill or experience inflation

## Workflow Architecture
The automation is implemented as an end-to-end n8n workflow with the following steps:

1. Scheduled trigger to run the workflow automatically  
2. Fetch resume PDFs from a designated Google Drive folder  
3. Fetch job description PDFs from a separate Google Drive folder  
4. Extract text content from both resumes and JDs  
5. Normalize and preprocess extracted text  
6. Compare resume and JD content using keyword-based matching logic  
7. Compute a relevance score and generate an explainable summary  
8. Append results (candidate details, score, explanation, timestamp) to Google Sheets  

## Key Features
- End-to-end workflow automation using n8n  
- Scheduled, hands-free execution  
- Keyword-based relevance scoring with clear and auditable logic  
- Explainable output showing matched skills  
- Automated logging to Google Sheets for tracking and analysis  
- Designed with guardrails to preserve factual accuracy  

## Tech Stack
- n8n – workflow automation  
- JavaScript – custom scoring and comparison logic  
- Google Drive API – resume and JD ingestion  
- Google Sheets API – result storage and reporting  

## Use Cases
- Resume screening and shortlisting automation  
- ATS relevance checks for recruiters or hiring teams  
- Internal HR or operations tooling  
- Experimentation with AI-assisted decision support workflows  

## Design Philosophy
The scoring logic is intentionally simple and transparent. Instead of relying on black-box models, the workflow prioritizes interpretability, consistency, and control—making it suitable for operational decision-making where trust and explainability matter.

## Notes
This repository contains the exported n8n workflow (`.json`) and documentation for review. The project is intended as a practical automation prototype and can be extended with more advanced NLP or ML-based scoring if required.


