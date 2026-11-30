# Insurance Claim Amounts: Best-Fit Distribution

**Student:** Hemlata Raut | **Reg. ID:** INGF202512989
**Course:** Statistics for Data Science (B.Tech, Shoolini University)
**Question:** S5, Probability Distributions

## Problem Statement
A general insurer must set aside reserves for large claims. Using 1,500
simulated claim amounts (lognormal, seed 8), find which distribution
(Normal, Lognormal or Gamma) fits best, and compute the 99th-percentile claim.

## What the code does
1. Plots a histogram and prints summary statistics
2. Fits Normal, Lognormal and Gamma by maximum likelihood
3. Compares them using log-likelihood, AIC and the Kolmogorov-Smirnov test
4. Draws Q-Q plots for each fit
5. Computes the 99th-percentile claim for each fit and from the data

## Results
| Distribution | AIC | KS statistic | KS p-value | 99th percentile (Rs) |
|---|---|---|---|---|
| Normal | 38,658 | 0.194 | 5.8e-50 | 308,356 |
| Lognormal | 36,841 | 0.0126 | 0.969 | 473,492 |
| Gamma | 37,025 | 0.075 | 9.4e-08 | 341,986 |

The 99th percentile of the data itself is Rs 459,250.

## Follow-up Answers
1. **Best fit: Lognormal.** It has the lowest AIC, the smallest KS statistic
   with a high p-value, and its Q-Q plot follows the straight line.
2. **Under-reserving with Normal:** about Rs 165,137 (34.9%) too little.
   This is dangerous because real claims have a long right tail, so the
   Normal fit misses the huge claims that matter most for solvency.

## LLM Prompt Used
I used Claude (an AI assistant) for help with this assignment.
My prompt was: "I have attached my practical exam PDF. Please read it properly and help me complete Question S5 (Insurance Claim Amounts: Best-Fit Distribution).

I want you to solve the complete practical in Python using Jupyter Notebook.

Please follow all the questions and instructions given in my PDF. Don't skip anything or change the dataset and random seed given in the question.

Include:
- All required Python code.
- Histogram and summary statistics.
- Fitting Normal, Lognormal and Gamma distributions.
- Log-likelihood, AIC and KS test comparison.
- All three Q-Q plots.
- 99th percentile calculations.
- Answers to both follow-up questions.

Also, please add simple explanations before or after each code section. Explain what we are doing, why we are doing it, what the code means and how to understand the output. I don't want only code because I also need to understand the practical and explain it to my teacher if they ask questions.

For the follow-up answers, use the actual values obtained from the Python output. Explain everything in simple student language, not too complicated or overly technical.

Make the notebook look like a student's properly completed practical:
- Simple and neat formatting.
- Separate markdown and code cells.
- Comments wherever needed.
- Proper graph titles and axis labels.
- Tables for numerical results.
- Clear explanations and final conclusion.

Please don't make it unnecessarily complicated or add unrelated things. Keep it according to my syllabus and the attached question paper.

Finally, run the complete notebook, check that there are no errors, and give me the downloadable .ipynb file with all outputs and graphs visible, ready for submission." .

## Files
- `INGF202512989_Hemlata_Raut_S5.ipynb`: notebook with code and outputs
- `INGF202512989_Hemlata_Raut_S5.pdf`: PDF copy of the notebook
