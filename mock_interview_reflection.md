# Mock Interview Reflection

## Session Details
- **Interviewer:** [Peer / Mentor Name & Role, e.g., PLP Cohort Peer / Technical Mentor]
- **Date & Duration:** December [DD], 2026 | 20 minutes (12 min technical & portfolio walk-through, 8 min behavioural STAR questions)
- **Repositories Reviewed:** `plp-capstone-A-swaleh-rama`, `plp-da-a7-pesapap-growth-analytics`, `plp-da-a4-student-eda-and-board-report`

## What Went Well
- **Structuring Answers with Numbers First:** Leading with concrete metrics (e.g., `108,633` cleaned records, `22,454` At-Risk Big Spenders worth `BRL 6.01M`, and exact $p$-values) kept my explanations anchored in business impact rather than code syntax.
- **Explaining Trade-Offs Clearly:** During the live code walk-through of `src/cleaning.py`, I clearly explained why `LEFT JOIN` prevents silent revenue loss and why salted SHA-256 hashing protects customer privacy without breaking cohort grouping.
- **STAR Behavioural Pacing:** Both STAR stories stayed under two minutes each, with a clear separation between my individual actions and the quantified outcome.

## What I Will Improve
- **Tightening the SQL Window Function Explanation:** When asked to explain `LAG(monthly_gmv) OVER (ORDER BY order_month)`, I spent too long describing syntax before stating its business purpose (isolating May 2018's peak and June's `-10.3%` MoM dip).
- **Anticipating Confounding Follow-Ups:** When presenting the statistical test on credit card vs. Boleto order values, I need to proactively state observational limitations (installment self-selection) before the interviewer asks about causation.

## Concrete Practice Plan (Next 14 Days)
1. **Timed 3-Minute Code Walk-Throughs (3× per week):** Practice explaining `src/cleaning.py`, `sql/queries.sql`, and `03_analysis.ipynb` with a stopwatch to keep technical walk-throughs crisp and jargon-free.
2. **Daily SQL Whiteboard Drills (Days 1–10):** Complete two timed SQL problems daily focusing on `LEFT JOIN` edge cases, `GROUP BY ... HAVING`, and window functions (`LAG`, `RANK`, rolling averages).
3. **Peer Mock Panel Swap (Next Week):** Conduct one additional 20-minute mock interview with a fellow PLP graduate focusing on unexpected "what if sales dropped 20%?" case questions.
