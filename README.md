Campus Training & Placement Automation Using n8n
1. Project Overview
The Campus Training & Placement Automation System is an AI-powered automation solution designed to simplify and streamline the college placement process.

The system integrates n8n, Google Sheets, Gmail, Google Gemini, and Telegram Bot to automate job description processing, student eligibility evaluation, TPO approvals, student notifications, deadline reminders, and placement reporting.
2. Project Objectives
- Automate job description collection and processing.
- Extract job details using AI.
- Evaluate student eligibility based on predefined criteria.
- Generate eligible student shortlists.
- Enable TPO approval and rejection through Telegram.
- Send placement notifications through email and Telegram.
- Automate application deadline reminders.
- Maintain organized placement records and reports.
3. Technologies Used
- n8n: Workflow automation platform.
- Google Sheets: Database for student and placement information.
- Gmail: Recruiter email detection and student notifications.
- Google Gemini: AI-based job description extraction.
- Telegram Bot: TPO approval and placement announcements.
- JavaScript: Data processing and workflow logic.
4. System Workflows
Workflow 1: JD Intake and Processing
- Detects incoming recruiter emails through Gmail.
- Extracts job details using Google Gemini.
- Identifies company name, job role, CTC, location, required skills, eligibility criteria, and application deadline.
- Validates extracted information.
- Stores placement-drive details in Google Sheets.
Workflow 2: Student Eligibility and Shortlisting
- Retrieves student records from Google Sheets.
- Checks branch, batch, CGPA, backlogs, and academic requirements.
- Compares student skills with job requirements.
- Calculates eligibility and skill-match scores.
- Generates eligible student lists with rejection reasons.
Workflow 3: TPO Approval and Rejection
- Sends shortlisted student details to the TPO through Telegram.
- Allows the TPO to approve or reject the shortlist.
- Captures the decision through Telegram.
- Updates the approval status in Google Sheets.
- Ensures that student notifications follow the approval process.
Workflow 4: Student Notification and Announcement
- Retrieves TPO-approved placement drives.
- Identifies eligible students.
- Sends placement opportunity details through Gmail.
- Publishes approved placement announcements through the Telegram channel.
- Includes important information such as company, role, eligibility, and application deadline.
Workflow 5: Deadline Reminders and Analytics
- Monitors upcoming placement application deadlines.
- Identifies drives approaching their deadlines.
- Sends automated reminders to students.
- Maintains placement activity records.
- Generates weekly and monthly placement summaries.
5. System Architecture
The system follows an automated sequence:
1. Recruiter sends a job description through Gmail.
2. n8n detects the incoming email.
3. Google Gemini extracts structured job information.
4. Job details are stored in Google Sheets.
5. Student eligibility is evaluated against placement criteria.
6. Eligible student details are sent to the TPO through Telegram.
7. The TPO approves or rejects the shortlist.
8. Approved students receive email notifications.
9. Placement announcements are published through Telegram.
10. Deadline reminders and placement reports are generated.
6. Database Structure
Google Sheets is used to maintain structured project information.

The main datasets include:
- Student Details
- Placement Drive Details
- Student Eligibility Evaluation
- TPO Approval Records
- Student Notification Records
- Placement Reports
7. Key Features
- AI-powered job description extraction.
- Automated student eligibility checking.
- Rule-based shortlisting.
- Skill matching between students and job requirements.
- Telegram-based TPO approval.
- Automated student email notifications.
- Telegram placement announcements.
- Application deadline monitoring.
- Placement analytics and reporting.
- Centralized Google Sheets database.
8. Expected Outcomes
- Reduced manual workload for the Training and Placement Department.
- Faster job description processing.
- Consistent student eligibility evaluation.
- Improved communication between TPOs and students.
- Timely placement opportunity notifications.
- Automated deadline tracking.
- Organized placement records and reports.
9. Challenges and Limitations
- Job descriptions may have different formats and structures.
- Missing or unclear information can affect AI extraction.
- Incorrect or outdated student records may affect eligibility results.
- Scanned PDF documents may require OCR processing.
- TPO approval is still required for final shortlist decisions.
- API connectivity and workflow execution failures require error handling.
10. Future Enhancements
- AI-based resume screening.
- Automated resume-to-job matching.
- Student self-service Telegram chatbot.
- Live placement analytics dashboard.
- Multi-college and multi-department support.
- OCR integration for scanned job descriptions.
- Advanced placement statistics and predictive analytics.
11. Conclusion
The Campus Training & Placement Automation System integrates AI and workflow automation to simplify major placement activities. By combining n8n, Google Gemini, Gmail, Google Sheets, and Telegram, the project provides a structured approach to job description processing, student eligibility evaluation, TPO approval, student communication, deadline reminders, and placement reporting.

The system aims to improve operational efficiency, reduce repetitive manual tasks, and make the campus placement process more organized and transparent.
