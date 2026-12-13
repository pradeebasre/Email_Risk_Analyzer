VirtualWorks Cyber Security internship
Task 3: Email Risk Analyzer
============================================================

30 fictional practice emails with answers, a brand and shortener list, a warning-signs guide
and an evaluation helper.

WHAT IS INSIDE
--------------
- brands_and_shorteners.txt
    The fictional brands with their official domains, and a list of link-shortener domains,
    for your link checks.
- evaluate.py
    A helper that compares your labels with the expected answers and lists false alarms and
    misses (python evaluate.py your_results.csv).
- practice_emails.csv
    30 fictional emails (15 safe, 15 suspicious) with the expected answer and the reason: an
    EXTRA test set for your rules. Write your own 10 for the submission.
- warning_signs.md
    The warning signs explained, a link-extraction regex, how to find the real domain, and
    how to detect lookalike domains.

USEFUL LINKS
------------
- Python documentation: https://docs.python.org/3/

HOW TO USE THESE FILES
----------------------
1. Write your own 10 sample emails (5 safe, 5 suspicious) for the submission: no real people
   or real emails.
2. Build your rules with warning_signs.md and brands_and_shorteners.txt.
3. Run your analyzer on your 10 emails and on practice_emails.csv.
4. Save your results (id, label) as a CSV and run evaluate.py to see false alarms and
   misses; explain one of each in your README.

GOOD TO KNOW
------------
- Every domain in the practice emails ends in .example (reserved for examples) and every IP
  address is from a documentation range, so no link can lead anywhere real. Still, never
  open links from real suspicious emails.

These files were made by VirtualWorks for internship practice. You may use them in this
task and show your finished work in your portfolio.
