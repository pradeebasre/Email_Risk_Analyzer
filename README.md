# Email Risk Analyzer

## VirtualWorks Cyber Security Internship – Task 3

### Project Overview
Email Risk Analyzer is a Python-based cybersecurity project that identifies suspicious emails using rule-based phishing detection techniques.

It analyzes email content, attachments, sender information and URLs to identify potential phishing warning signs.

### Features
- Detects urgent words and threatening messages.
- Identifies requests for sensitive information.
- Detects risky email attachments.
- Extracts URLs from email content.
- Identifies shortened URLs.
- Detects raw IP address links.
- Identifies lookalike domains.
- Detects brand impersonation.
- Calculates email risk scores.
- Classifies emails as Low, Medium or High risk.
- Generates CSV reports.

### Technologies Used
- Python
- CSV
- Regular Expressions
- URL Parsing
- Difflib
- IP Address Validation

### Project Files

| File | Description |
|---|---|
| email_analyzer.py | Main phishing detection program |
| sample_emails.csv | 10 fictional sample emails |
| practice_emails.csv | 30 fictional practice emails |
| brands_and_shorteners.txt | Brand domains and URL shorteners |
| warning_signs.md | Official phishing detection guide |
| evaluate.py | Evaluation helper |
| README.txt | Original VirtualWorks instructions |
| README.md | Project documentation |
| sample_results.csv | Results for 10 sample emails |
| practice_results.csv | Results for 30 practice emails |

### How to Run

**1. Analyze sample emails**

```bash
python email_analyzer.py sample_emails.csv sample_results.csv
```

**2. Analyze practice emails**

```bash
python email_analyzer.py practice_emails.csv practice_results.csv
```

**3. Evaluate practice results**

```bash
python evaluate.py practice_results.csv
```

### Output Format

The generated CSV files contain exactly two columns:

```csv
id,label
```

Risk labels:
- Low
- Medium
- High

### Evaluation and Observations

Evaluation is performed using the supplied `evaluate.py` helper.

**False Alarm:** To be documented after reviewing the actual evaluation output.

**Miss:** To be documented after reviewing the actual evaluation output.

### Safety and Ethics

- Uses fictional email datasets.
- Does not open or visit suspicious links.
- Uses fictional brand domains supplied for practice.
- Intended for educational cybersecurity purposes.

### Internship

**Organization:** VirtualWorks  
**Domain:** Cyber Security  
**Task:** Task 3 – Email Risk Analyzer

### Author

Pradeebasre.R