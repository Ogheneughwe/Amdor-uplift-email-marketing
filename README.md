<div align="center">

<img src="assets/amdor_logo.png" alt="AMDOR Analytics" width="230">

# Uplift Modelling for Email Marketing

### Finding the customers an email actually changes, so marketing spends a 30% budget well

![Python](https://img.shields.io/badge/Python-3-3776AB?style=for-the-badge&logo=python&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-pipelines-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white)
![scikit-uplift](https://img.shields.io/badge/scikit--uplift-cross--check-63A537?style=for-the-badge)
![Google Colab](https://img.shields.io/badge/Google%20Colab-Run%20all-F9AB00?style=for-the-badge&logo=googlecolab&logoColor=white)

**AMDOR Analytics Intermediate Data Science Internship 2026**

</div>

## The question

A retailer emailed two thirds of its customers and held back the other third at random. Next time, marketing can email only 30% of the base. **Which customers does the email actually change?**

A usual model predicts who will visit. Many of those customers would have visited anyway. Uplift modelling predicts the **change** the email makes.

## Key results

| Question | Answer |
|---|---|
| Was the experiment fair? | Yes. The largest difference between the groups before the email was 0.015 standard deviations (warning level 0.1). |
| Does the email work on average? | Visits rose from 10.6% to 16.7%, **+6.1 points** (95% CI 5.5 to 6.6). Spend rose by $0.60 per customer emailed (CI $0.38 to $0.82). |
| Does it work equally for everyone? | No. Only past women's and men's purchases separate customers clearly. |
| Does targeting beat a random 30%? | Yes, on visits. The model gains **20 more visits per 1,000 emails** than a random list (CI 4 to 36). |
| Is the model better than a simple rule? | No. The rule gains 21 (CI 5 to 37). The two cannot be told apart, so **I recommend the rule**. |
| Does targeting raise revenue? | Not shown. The model's gain in spend over random runs from −$817 to $555 per 1,000 emails. |

**Recommendation.** Email everyone who bought both men's and women's items, then fill the list from customers who bought women's items only. Keep a random control group. The full page for marketing is in [`report/Marketing_Report.pdf`](report/Marketing_Report.pdf).

Hold-out uplift by group, in extra visits per 1,000 emails:

| Customer group | Extra visits | 95% CI | Share of customers |
|---|---:|---:|---:|
| Bought both men's and women's items | 127 | 90 to 164 | 10% |
| Bought women's items only | 74 | 59 to 88 | 45% |
| Bought men's items only | 35 | 21 to 50 | 45% |

## The evidence

| | |
|---|---|
| ![Uplift by segment](outputs/figures/03_uplift_by_segment.png) | ![Deciles](outputs/figures/06_deciles.png) |
| **Effect by group, all customers.** Women's buyers gain 7.8 points and non-buyers 4.0. Grey features show no clear difference. | **Real uplift by decile, hold-out.** The top three deciles gain 4.9 points more than the bottom three (CI 2.2 to 7.6). Neighbouring deciles are not in perfect order. |
| ![Qini curve](outputs/figures/07_qini.png) | ![Decision](outputs/figures/08_top30_decision.png) |
| **Qini curve, hold-out.** The model and the rule both stay above the random line and almost overlap. | **The 30% decision.** Both lists beat random on visits. The spend intervals are too wide to separate them. |

All charts, each with a written interpretation, are in the notebook.

## Method

```mermaid
flowchart LR
  A[64,000 customers<br>clean and validate] --> B[Describe the effect<br>overall and by group]
  B --> C[Keep 30% aside<br>hold-out]
  C --> D[Segment rule]
  C --> E[Two-model approach<br>chosen by cross-validation]
  D --> F[Evaluate once<br>deciles, Qini, top 30%]
  E --> F
  F --> G[One-page report]
```

- **Treatment:** any email against none. **Outcome:** `visit`. **Spend** only puts money on the decision.
- **6,562 identical rows are kept.** There is no customer ID, so two different customers can have the same values.
- **Two models:** Model 1 learns from emailed customers and Model 2 from control customers. Both score every hold-out customer with `predict_proba`, and uplift is the Model 1 probability minus the Model 2 probability. The average predicted uplift is 6.0 points, against a measured 6.1.
- **Features:** recency, history, mens, womens, newbie, zip_code, channel. An `assert` stops the code if an outcome or the experiment arm gets in.
- **Base model:** logistic regression had the best cross-validated Qini area (0.0041), against 0.0028 for a random forest and 0.0022 for gradient boosting.
- **Qini curve built by hand** and matched to scikit-uplift (coefficient 0.0515 from both).
- **No accuracy or confusion matrix.** Nobody is both emailed and not emailed, so there is no correct answer per customer to compare with.

## Run it

**Google Colab:** upload `notebooks/Uplift_Email_Marketing.ipynb`, choose *Runtime > Run all* and upload the CSV from `data/` when asked. Results download as a zip.

**On your computer:**
```bash
pip install -r requirements.txt
jupyter notebook notebooks/Uplift_Email_Marketing.ipynb
```

`random_state=42` is used everywhere. The notebook was run with the versions in `requirements.txt`, and again with pandas 2.2 and scikit-learn 1.6, with the same conclusions and headline numbers.

## Files

| Path | Contents |
|---|---|
| `notebooks/Uplift_Email_Marketing.ipynb` | Main notebook, Day 1 to Day 5, executed |
| `notebooks/Extension_Optional.ipynb` | Optional: where the model is wrong, and what moves its score (training customers only) |
| `report/Marketing_Report` (.docx, .pdf, .md) | One-page report to marketing |
| `report/Uplift_Email_Marketing_Report` (.docx, .pdf) | Academic report |
| `report/Uplift_Email_Marketing_Summary` (.docx, .pdf) | Three-page project summary |
| `presentation/Uplift_Email_Marketing_Presentation.pptx` | Slides with speaker notes |
| `outputs/campaign_list_rule_top30.csv` | Recommended list of 19,200 customers |
| `outputs/campaign_list_model_top30.csv` | The model's own list, for comparison |
| `outputs/confidence_intervals.csv`, `metrics.json` | Headline numbers with 95% intervals |
| `outputs/decile_table.csv`, `balance_table.csv`, `uplift_by_segment.csv` | Main tables |
| `outputs/models/two_model_uplift.joblib` | The two fitted pipelines (see `MODEL_CARD.md`) |

## Limits

- One campaign from 2008 with a two-week window. The result may not hold for today's customers.
- The gain over random is uncertain. Its interval starts at 4 visits per 1,000 emails.
- Scores rank customers. They do not predict any one person.
- Group patterns are associations, not causes.
- Day 2 described all customers before the split. The rule was worked out again on training customers only.
- In the optional notebook, a usual response model did as well as the uplift model on five splits of the training customers, so I do not claim that the uplift model is clearly superior.
- Spend is revenue, not profit, and the $0.10 cost per email is an assumption.

## References

The full list is in the academic report.

- Hillstrom, K. (2008). *The MineThatData e-mail analytics and data mining challenge* [Data set]. MineThatData.
- Radcliffe, N. J. (2007). Using control groups to target on predicted lift: Building and assessing uplift models. *Direct Marketing Analytics Journal*, 14–21.

## Author

**Ogheneughwe Godwin AKISE**, Data Science Intern, AMDOR Analytics

[LinkedIn](https://www.linkedin.com/in/ogheneughwe-akise) · [GitHub](https://github.com/Ogheneughwe) · [X](https://x.com/ogheneughwe)
