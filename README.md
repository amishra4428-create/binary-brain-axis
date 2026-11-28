# AI Resume Analyzer — Full Project

A runnable full-stack student project. The frontend is connected to a Node.js/Express backend that accepts a resume, extracts PDF/DOCX/TXT text, compares it with a job description, calculates an ATS-style score, finds matched/missing skills, and recommends job roles.

## Requirements
- Node.js 18+ (recommended)
- VS Code

## Run
1. Open this folder in VS Code.
2. Open Terminal in the project folder.
3. Run:
   npm install
4. Then run:
   npm start
5. Open:
   http://localhost:3000

## Features
- PDF resume parsing
- DOCX resume parsing
- TXT support
- Job-description matching
- ATS-style score (0–100)
- Matched and missing skills
- Resume word count
- Improvement suggestions
- Recommended job roles
- Responsive UI
- No API key required

## Important
This version is an intelligent ATS/keyword analyzer, not a cloud LLM. It does not claim to understand resumes like ChatGPT. A real LLM integration can be added later through a secure backend API key stored in an environment variable, never directly in frontend JavaScript.
