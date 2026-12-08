# Model card: two-model email uplift

## Model
- **Type:** two logistic regression pipelines (scaling, one-hot encoding, classifier). One is trained on emailed customers, one on control customers. Predicted uplift is the first probability minus the second.
- **Inputs:** recency, history, mens, womens, newbie, zip_code, channel
- **Output:** predicted change in the chance of a visit within two weeks if the customer is emailed
- **Trained on:** 44,800 customers (70% of the experiment, `random_state=42`)
- **File:** `outputs/models/two_model_uplift.joblib`

## Intended use
- **For:** ranking customers for an email when the budget covers only part of the base.
- **Not for:** predicting one person's behaviour, proving why people respond, or choosing between the men's and the women's email.
- **Note:** a simple rule performed as well on the hold-out and is the recommended method. The model is kept as a comparison.

## Performance on the hold-out (19,200 customers, used once)
| Measure, per 1,000 emails | Estimate | 95% CI |
|---|---:|---:|
| Extra visits, model's top 30% | 81 | 60 to 101 |
| Extra visits, segment rule | 82 | 62 to 101 |
| Extra visits, random 30% | 61 | 51 to 71 |
| **Gain in visits, model over random** | **20** | **4 to 36** |
| Gain in visits, rule over random | 21 | 5 to 37 |
| Gain in spend, model over random | −$154 | −$817 to $555 |

Qini coefficient: 0.0515 (hand-built and scikit-uplift agree).

## Limits and risks
- One 2008 campaign. Retrain after each send, and always keep a random control group.
- The spend result is not distinguishable from random.
- The intervals cover hold-out sampling only, not retraining on different customers.
- The predicted size of the uplift is approximate. Use the order, not the exact value.
- The model uses past purchases of men's and women's items. Check that targeting on them fits company policy before use.

## Use it
```python
import joblib, pandas as pd
m = joblib.load("outputs/models/two_model_uplift.joblib")
customer = pd.DataFrame([{"recency": 2, "history": 250.0, "mens": 1, "womens": 1, "newbie": 0, "zip_code": "Urban", "channel": "Web"}])[m["features"]]
uplift = m["emailed_model"].predict_proba(customer)[0, 1] - m["control_model"].predict_proba(customer)[0, 1]
print(round(uplift, 3), "send" if uplift >= m["top30_cutoff"] else "do not send")
```
Load the file with the scikit-learn version in `requirements.txt`. Use the label `Suburban`, not the original misspelling.
