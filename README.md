# 🚀 AI-Powered LinkedIn Job Tracker (n8n Automation)

An end-to-end automation workflow built using **n8n**, **Google Gemini AI**, and **Google Sheets** to track LinkedIn job postings, analyze job descriptions, extract skills, and generate personalized cover letters automatically.

---

## 📌 Overview

This project automates the entire job tracking process:

* Fetches latest LinkedIn job postings via RSS
* Uses AI to analyze job descriptions
* Extracts relevant technical skills
* Generates personalized cover letters
* Stores structured data in Google Sheets

---

## ⚙️ Workflow Architecture

```
Schedule Trigger → RSS Feed → AI Processing (Gemini) → Structured Output → Google Sheets
```

---

## 🧠 Features

* ⏰ Automated daily execution using n8n scheduler
* 🔍 Real-time job data extraction via RSS feed
* 🤖 AI-powered job analysis using Google Gemini
* 🧾 Structured JSON output for consistency
* ✍️ Personalized cover letter generation
* 📊 Automatic storage in Google Sheets

---

## 🛠️ Tech Stack

* **n8n** – Workflow automation
* **Google Gemini API** – AI processing
* **Google Sheets API (OAuth2)** – Data storage
* **FetchRSS** – LinkedIn job feed

---

## 🔑 Credentials Required

* Google Gemini API Key
* Google Sheets OAuth2 Credentials
* LinkedIn RSS Feed URL

---

## 📂 Google Sheet Structure

Create a sheet with the following columns:

* Title
* Link
* Published Date
* About Company and Job Description
* Skills
* Cover Letter

---

## 🧩 Core AI Prompt

The workflow uses AI to:

* Analyze job descriptions
* Extract technical skills
* Generate a 250–300 word personalized cover letter

---

## 📦 Output Format (Structured JSON)

```json
{
  "Title": "Job Title",
  "Link": "Job URL",
  "Published Date": "Timestamp",
  "About Company and job description": "Job content",
  "skills": ["Skill1", "Skill2"],
  "cover letter": "Generated cover letter"
}
```

---

## ▶️ How to Run

1. Import the workflow JSON into n8n
2. Configure credentials (Gemini + Google Sheets)
3. Add your RSS feed URL
4. Set up schedule trigger
5. Execute workflow

---

## 📈 Use Cases

* Job tracking automation
* AI-powered resume preparation
* Skill gap analysis
* Automated application support

---

## 🧠 Key Learnings

* Difference between API Key vs OAuth2
* End-to-end automation pipeline design
* Structured AI outputs for real-world systems
* Integration of multiple services (AI + Sheets + RSS)

---

## 🔥 Future Improvements

* Email notifications for new jobs
* Auto-apply integration
* Dashboard visualization
* Multi-role tracking

---

## 📎 Notes

* Uses structured JSON output for reliable data mapping
* Designed for scalability and easy customization
* Works with any RSS-based job feed

---

## ⭐ If you found this useful

Give it a star and feel free to fork!
