# UPI Fraud Shield

An explainable system that scores UPI-style payments for fraud risk in real time.
**Educational demo. All data is synthetic. It is not connected to UPI, NPCI or any bank.**

## What it does
- Scores each payment and returns `ALLOW`, `REVIEW` or `BLOCK` with reasons
- Compares a rule, a from-scratch logistic regression and a random forest
- REST API protected by API keys, and an analyst dashboard with login
- Stores transactions, predictions, alerts and an audit log in PostgreSQL
- Optional Telegram message for blocked payments

`BLOCK` is only an answer returned by this API. No money is moved or stopped.

## Files
| Path | Purpose |
|---|---|
| `ml/generate_data.py` | Synthetic data and 4 fraud scenarios |
| `ml/features.py` | 14 features, shared by training and the API |
| `ml/logistic_scratch.py` | Logistic regression written with NumPy |
| `ml/train.py` | Time-based split, comparison, thresholds, saved model |
| `app/main.py` | API routes |
| `app/service.py` | History, features, score, save |
| `app/model_service.py` | Model loading and explanations |
| `app/security.py` | Passwords, login tokens, API keys, rate limits |
| `app/models.py`, `app/database.py` | Database |
| `app/schemas.py` | Input validation |
| `app/config.py`, `app/notify.py`, `app/timeutil.py` | Settings, Telegram, India time |
| `static/` | Dashboard |
| `scripts/` | Demo history and payment simulator |
| `tests/` | Automated tests |
| `render.yaml`, `.devcontainer/`, `.github/` | Cloud deploy, Codespaces, CI |
| `docs/` | Setup, architecture, database, API, synopsis, report and viva |

## Run (in GitHub Codespaces)
```bash
pip install -r requirements-dev.txt
python -m ml.train
python -m pytest -q
export ADMIN_PASSWORD='choose-a-long-password'
python -m scripts.seed_demo
uvicorn app.main:app --port 8000
```
Deployment: see [docs/CLOUD_SETUP.md](docs/CLOUD_SETUP.md).

## Built with
Written for this project: data generator, features, logistic regression, API,
security logic, database design and dashboard.
Libraries: FastAPI, SQLAlchemy, Pydantic, PyJWT, scikit-learn (random forest and
metrics), NumPy.

## Known limitations
- Synthetic data. The same project defines both the fraud patterns and the features,
  so results are optimistic and say nothing about real fraud.
- The API trusts the caller's device ID, city and timestamp.
- Risk scores are not calibrated probabilities.
- Explanations are approximate (one feature changed at a time).
- Detection of many payers sending to one account is weak for the first payments.
- Flagged payments are left out of "familiar" history when live, but training uses
  all history. This small training/serving difference should be studied.
- Analyst labels are stored but the model does not retrain from them.
- Rate limits are in memory (one server only). Behind a proxy, the login limit may
  be shared by several visitors.
- Payments from the same payer arriving at the same moment may not see each other.
- No database migrations: changing a table needs a migration tool such as Alembic.
- Test and dashboard payments share one history, so repeated demos change scores.
