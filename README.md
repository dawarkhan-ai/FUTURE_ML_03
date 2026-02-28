# 📄 Resume Screening & Candidate Ranking System

A Machine Learning + NLP based Resume Screening System that automatically ranks candidates based on job description relevance.

---

## 🚀 Project Overview

This project simulates a real-world Applicant Tracking System (ATS).

It automatically:

- Cleans resume text
- Converts text into TF-IDF vectors
- Compares resumes with job description
- Calculates similarity score
- Ranks candidates
- Identifies missing skills
- Computes skill match percentage

---

## 🧠 Workflow

1. Resume Input  
2. Text Preprocessing  
3. TF-IDF Vectorization  
4. Job Description Comparison  
5. Cosine Similarity Calculation  
6. Candidate Ranking  
7. Skill Gap Analysis  

---

## 🛠 Technologies Used

- Python
- Pandas
- NumPy
- scikit-learn
- NLP (TF-IDF, Cosine Similarity)
- Regular Expressions

---

## 📊 How It Works

### 1️⃣ Text Cleaning
- Convert to lowercase  
- Remove special characters  
- Remove extra spaces  

### 2️⃣ TF-IDF Vectorization
Text is converted into numerical vectors using `TfidfVectorizer`.

### 3️⃣ Cosine Similarity
Similarity between resume and job description is calculated.

Score Range:
- 0 → No similarity  
- 1 → Perfect match  

### 4️⃣ Skill Match Percentage
Counts how many required skills appear in resume.

Formula:

Skill Match % =  
(Number of matched skills / Total required skills) × 100

---

## 📈 Output

For each candidate, the system provides:

- Similarity Score  
- Skill Match Percentage  
- Missing Skills  
- Ranked Position  

---

## 💼 Business Value

- Reduces recruiter workload  
- Speeds up shortlisting  
- Ensures consistent evaluation  
- Identifies skill gaps  
- Enables data-driven hiring  

---

## 📂 Project Structure
Resume-Screening-System/
│
├── Resume_Screening.ipynb
├── Resume.csv
├── README.md


---

## ▶️ How to Run

1. Open in Google Colab
2. Install required libraries
3. Upload resume dataset
4. Run all cells
5. View ranked candidates

---

## 🌟 Future Improvements

- Convert into Streamlit Web App  
- Add Named Entity Recognition (NER)  
- Add PDF resume parsing  
- Add Multiple Job Description support  
- Deploy as Web Application  

---

## 👨‍💻 Author

```
Dawar Khan  
B.Tech CSE (AI & ML)
Project during ML internship at FutureInterns

```


---
