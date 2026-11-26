# 📄 Resume Review Agent – AI-Powered ATS Resume Analyzer

An AI-powered Resume Review Agent built using **n8n workflow automation, OpenRouter API, and Gmail integration**. The application automates resume analysis by accepting PDF uploads, extracting resume content, evaluating ATS compatibility, and delivering personalized feedback through email.

## 🚀 Project Overview

The Resume Review Agent simplifies the resume evaluation process through an automated AI workflow. Users upload their resumes in PDF format, and the system processes the document, analyzes its content using an AI model, and sends the generated ATS review report directly to their email.

## ✨ Key Features

- **Resume Upload:** Accept PDF resumes through an upload form.
- **PDF Resume Parsing:** Extract text and information from PDF documents.
- **AI-Based ATS Analysis:** Analyze resume content using an AI-powered agent.
- **Resume Evaluation:** Evaluate resume quality and ATS compatibility.
- **Improvement Suggestions:** Generate recommendations to improve resume content and keyword optimization.
- **Automated Email Reports:** Send resume analysis results through Gmail.
- **Workflow Automation:** Automate the entire process using n8n.

## 🛠️ Tech Stack

| Technology | Purpose |
|---|---|
| Python | Supporting programming and processing |
| n8n | Workflow automation |
| OpenRouter API | AI model integration |
| PDF Parser | Resume text extraction |
| Gmail API/Integration | Email report delivery |
| APIs | Connecting workflow components |

## 🏗️ Workflow Architecture

The project follows this automated workflow:

```text
Resume Upload Form
        |
        v
PDF Resume Parser
        |
        v
AI ATS Analyzer
        |
        |---- OpenRouter Chat Model
        |
        v
Gmail ATS Report Sender
        |
        v
Email with ATS Analysis
```

## 📸 n8n Workflow Screenshot

The following screenshot shows the complete automation workflow.
<img width="2048" height="753" alt="image" src="https://github.com/user-attachments/assets/81b770d1-2f28-4923-86eb-c68db6eb41a1" />



## 🔄 How It Works

1. Resume Upload:** The user uploads their resume through the n8n form.
2. **PDF Parsing:** The PDF Resume Parser extracts the resume content.
3. **AI Analysis:** The AI ATS Analyzer processes the extracted information.
4. **AI Model Integration:** OpenRouter Chat Model provides AI-powered resume evaluation.
5. **Feedback Generation:** The agent generates ATS analysis and resume improvement suggestions.
6. **Email Delivery:** The Gmail integration sends the final ATS report to the user.

## 🎯 Project Benefits

- Automates manual resume evaluation.
- Saves time in reviewing resumes.
- Identifies potential resume improvement areas.
- Helps optimize resume keywords.
- Provides automated feedback through email.
- Demonstrates practical AI agent and workflow automation implementation.

## 🔮 Future Enhancements

- Job Description and Resume Matching.
- Detailed Skill Gap Analysis.
- Section-Wise Resume Scoring.
- Resume Comparison for Multiple Job Roles.
- Downloadable PDF Analysis Reports.
- Integration with Job Application Platforms.

## 👨‍💻 Author

**Ram Mohan Sai**




⭐ If you find this project useful, consider giving the repository a star!
