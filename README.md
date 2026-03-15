# SecureQuiz — AI-Powered Security Awareness Training Quiz Generator

A browser-based security awareness training tool that uses Claude AI to generate custom quizzes for employees — covering phishing, passwords, ransomware, data privacy, remote work, and more. Interactive, scored, and fully educational.

## Features

- **9 security topics** — Phishing, Passwords, Ransomware, Data Privacy, Safe Browsing, Insider Threats, Incident Response, Remote Work, Cloud & Mobile
- **Configurable** — Choose audience level, difficulty, and number of questions
- **Scenario-based questions** — Realistic workplace situations, not textbook theory
- **Instant feedback** — Click an answer to see if you're right with a full explanation
- **Progress tracker** — Visual progress bar through the quiz
- **Score card** — Final score, grade, and personalized feedback
- **Retake option** — Randomized regeneration on retake
- **Zero dependencies** — Single HTML file, runs in any browser

## Topics Covered

| Topic | What It Tests |
|-------|--------------|
| Phishing & Social Engineering | Identifying phishing emails, pretexting, vishing |
| Password Security | Strong passwords, MFA, password managers |
| Ransomware & Malware | Infection vectors, response steps, prevention |
| Data Privacy & Handling | PII classification, sharing, compliance (GDPR/HIPAA) |
| Safe Browsing & Email | Suspicious links, email attachments, safe habits |
| Insider Threats | Recognizing malicious insiders, physical security |
| Incident Reporting | How and when to report, escalation paths |
| Remote Work Security | VPN, home network, device security |
| Cloud & Mobile Security | Shadow IT, BYOD, cloud data handling |

## Getting Started

### 1. Clone the repo
```bash
git clone https://github.com/YOUR_USERNAME/security-quiz-generator.git
cd security-quiz-generator
```

### 2. Get an Anthropic API key
Sign up at [console.anthropic.com](https://console.anthropic.com) and create a free API key.

### 3. Open in browser
```bash
open security-quiz.html
```
Or just double-click the file — no server required.

### 4. Generate a quiz
1. Enter your API key
2. Select a security topic
3. Choose audience, difficulty, and question count
4. Click **Generate Quiz**
5. Answer questions — get instant feedback and explanations
6. See your final score and grade

## Example Questions

**Topic: Phishing — Intermediate — General Employees**

> You receive an email from "IT Support" saying your password expires today and you must click a link to reset it immediately or lose access. The link goes to your-company-portal.securelogin.net. What should you do?
>
> A) Click the link and reset your password — it looks official
> B) Forward the email to a colleague to see what they think
> **C) Report the email to your security team — this is a phishing attempt**
> D) Reply to the sender asking for verification
>
> Explanation: Urgency + suspicious domain are classic phishing indicators. Legitimate IT teams never ask you to click email links to reset passwords. Always verify through official channels.

## Audience Levels

- **General Employees** — Everyday workplace scenarios, non-technical
- **IT Staff** — Technical depth, tool-specific scenarios
- **Executives / Management** — BEC, wire fraud, strategic risk
- **New Hires / Onboarding** — Foundational security habits
- **Developers** — Code security, API keys, secure development

## How It Works

1. User selects topic, audience, difficulty, and question count
2. The app sends configuration to Claude AI via the Anthropic API
3. Claude generates scenario-based questions with 4 plausible options and explanations
4. Questions are rendered interactively — click to answer, see instant feedback
5. Final score and grade shown at completion

## Real-World Application

Security awareness training is required by compliance frameworks including PCI DSS, HIPAA, SOC 2, and ISO 27001. This tool demonstrates knowledge of security training program design, human-centered security, and compliance awareness — all relevant to cybersecurity analyst roles.

## Technologies

- Vanilla HTML / CSS / JavaScript (zero dependencies)
- [Anthropic Claude API](https://docs.anthropic.com) — `claude-sonnet-4-20250514`
- Nunito + JetBrains Mono fonts (Google Fonts)

## Learning Concepts

This project demonstrates practical knowledge of:
- Security awareness program design
- Phishing, social engineering, and human factors
- Password policy and authentication best practices
- Ransomware prevention and response
- Data classification and privacy compliance
- Compliance frameworks (PCI DSS, HIPAA, SOC 2, ISO 27001)
- Security training and employee education methodologies

## License

MIT
