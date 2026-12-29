# CreditWise Loan System

An intelligent, Machine Learning–based loan approval system designed for **SecureTrust Bank** to automate and improve personal and home loan evaluation across urban and rural regions of India[cite: 2].

## Problem Statement
SecureTrust Bank currently relies on a manual verification process where loan officers review income proofs, employment details, credit history, and supporting documents[cite: 2]. This workflow is slow, inconsistent, and prone to bias, resulting in two key challenges:
1. **Good customers are sometimes rejected**, leading to lost business[cite: 2].
2. **High-risk customers are sometimes approved**, leading to financial losses[cite: 2].

## Objective
Using historical loan application data (`loan_approval_data.csv`), this project builds an ML workflow to uncover hidden patterns in applicant records and predict whether a loan should be **Approved** or **Rejected** prior to final human verification—enabling faster, more accurate, and unbiased lending decisions[cite: 2, 3].

## Tech Stack
- **Language:** Python[cite: 3]
- **Environment:** JupyterLab[cite: 3]
- **Libraries:** `pandas`, `numpy`, `matplotlib`, `seaborn`, `scikit-learn`[cite: 3]

## Project Structure
```text
CreditWise-Loan-System/
├── creditWise.ipynb   # Main EDA, preprocessing, and ML workflow notebook
├── .gitignore         # Excludes dataset and local Jupyter/Anaconda files
└── README.md          # Project documentation
```[cite: 3, 5, 8]

## Dataset Note
The dataset (`loan_approval_data.csv` — 1,000 entries, 20 columns covering applicant/coapplicant income, employment status, credit score, existing loans, DTI ratio, savings, collateral value, and loan amount) is excluded from this repository via `.gitignore`[cite: 3, 5].

## How to Run Locally
1. Clone the repository:
   ```bash
   git clone [https://github.com/jaya1313/CreditWise-Loan-System.git](https://github.com/jaya1313/CreditWise-Loan-System.git)
   cd CreditWise-Loan-System
   ```
2. Place `loan_approval_data.csv` in the project root folder (alongside `creditWise.ipynb`)[cite: 3].
3. Open JupyterLab or VS Code and run `creditWise.ipynb`[cite: 3, 5].
