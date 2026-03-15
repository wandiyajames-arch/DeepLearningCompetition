<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&customColorList=2,4,8,12,20&height=200&section=header&text=CIFAR-10%20Competition%20Baseline&fontSize=42&fontColor=fff&animation=fadeIn&fontAlignY=38&desc=Image%20Classification%20%7C%20CNN%20%7C%20Transfer%20Learning%20%7C%20Automated%20Evaluation&descAlignY=55&descSize=15" width="100%"/>

<br/>

[![CI](https://github.com/Diamweli/DeepLearningCompetition/actions/workflows/ci-test-no-labels.yml/badge.svg)](https://github.com/Diamweli/DeepLearningCompetition/actions/workflows/ci-test-no-labels.yml)
[![Python](https://img.shields.io/badge/Python-3.9-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://python.org)
[![PyTorch](https://img.shields.io/badge/PyTorch-2.x-EE4C2C?style=for-the-badge&logo=pytorch&logoColor=white)](https://pytorch.org)
[![Kaggle](https://img.shields.io/badge/Competition-Kaggle-20BEFF?style=for-the-badge&logo=kaggle&logoColor=white)](https://www.kaggle.com/competitions/deep-learning-spring-2025-project-1/data)
[![License](https://img.shields.io/badge/License-MIT-22c55e?style=for-the-badge)](LICENSE)

<br/>

> A complete baseline, submission pipeline, and automated evaluation workflow for a CIFAR-10 image classification competition — with encrypted submissions and CI/CD leaderboard updates.

</div>

---

## 📁 Repository Structure

```
DeepLearningCompetition/
│
├── 🐍 baseline/
│   ├── train.py              # Train baseline CNN
│   ├── train_transfer.py     # Train with transfer learning
│   ├── predyct.py            # Generate predictions
│   ├── predict_transfer.py   # Predictions (transfer model)
│   ├── test_no_labels.py     # CI test — no label leakage
│   └── requirements.txt
│
├── 📊 evaluation/
│   ├── score.py              # Compute accuracy
│   └── leaderboard.py        # Update leaderboard
│
├── 🔐 encryption/
│   ├── encrypt.py            # Encrypt predictions
│   └── public_key.pem        # RSA public key
│
├── 🏆 leaderboard/
│   └── leaderboard.csv       # Auto-updated rankings
│
├── 📤 submissions/           # Place your .enc files here
└── .github/workflows/        # CI/CD automated evaluation
```

---

## 🚀 Getting Started

### 1. Install dependencies

```bash
pip install -r baseline/requirements.txt
pip install cryptography
```

### 2. Train the model

```bash
# Baseline CNN
python baseline/train.py

# Transfer learning
TMPDIR=.tmp TORCH_HOME=.tmp/torch-home EPOCHS=10 MAX_BATCHES=0 MAX_EVAL_BATCHES=0 \
python3 baseline/train_transfer.py
```

### 3. Generate predictions

```bash
# Baseline
python baseline/predyct.py

# Transfer learning
TMPDIR=.tmp TORCH_HOME=.tmp/torch-home \
python3 baseline/predict_transfer.py
```

> ⚠️ Test images are expected in `../data/test` with filenames like `0.png`, `1.png`, ...  
> Update the path in `predyct.py` if needed.

---

## 📤 Submission Format & Process

Predictions must be a `.txt` file with **one integer class ID per line**:

```
3
0
7
...
```

### Step-by-step submission

**1. Encrypt your predictions:**
```bash
python encryption/encrypt.py \
  --input predictions.txt \
  --output submissions/TEAM_NAME.enc \
  --public-key encryption/public_key.pem
```

**2. Create a branch and push:**
```bash
git checkout -b submit/TEAM_NAME
git add submissions/TEAM_NAME.enc
git commit -m "Add encrypted submission"
git push origin submit/TEAM_NAME
```

**3. Open a Pull Request to `main`** and wait for automated evaluation ✅

---

## 📊 Evaluation & Leaderboard

```bash
# Score your predictions locally
TEAM_NAME="$(git config user.name | tr ' ' '_')" \
TEST_LABELS_PATH=.tmp/transfer_test_labels.npy \
python3 evaluation/score.py \
  --predictions .tmp/transfer_predictions.txt \
  --submission "" \
  --output .tmp/transfer_results.json

# Update leaderboard
python3 leaderboard/update_leaderboard.py .tmp/transfer_results.json
```

Ranking is based on **Accuracy** — results are written to `leaderboard/leaderboard.csv`.

---

## 🔐 Encryption Details

<details>
<summary><b>RSA Key Generation (competition setup)</b></summary>

Parameters used:
- **Algorithm:** RSA — 3072 bits
- **Padding:** RSA-OAEP with SHA-256
- **Public key:** `encryption/public_key.pem`
- **Private key:** stored in GitHub Secrets as `PRIVATE_KEY`

Generate a key pair:
```bash
openssl genpkey -algorithm RSA -pkeyopt rsa_keygen_bits:3072 -out private_key.pem
openssl rsa -pubout -in private_key.pem -out public_key.pem
```

Encode for GitHub Secrets:
```bash
base64 -i private_key.pem > private_key.base64
```

</details>

<details>
<summary><b>Security best practices</b></summary>

- Never commit the private key to the repository
- Restrict file permissions: `chmod 600 private_key.pem`
- Store private keys in GitHub Secrets for CI/CD
- Rotate keys if compromise is suspected

Add sensitive files to `.gitignore` and untrack them:
```bash
git rm --cached competition_private_key.pem competition_public_key.pem \
  test_predictions.txt test_team.enc test_predictions.dec
```

</details>

---

## 🧪 CI / Automated Testing

The CI workflow runs on every push and pull request to `main`:

- Executes `baseline/test_no_labels.py` — verifies no label leakage during inference
- Generates `coverage.xml` (visible in GitHub Actions artifacts)
- Automatically evaluates submitted `.enc` files and updates the leaderboard

Run tests locally:
```bash
python baseline/test_no_labels.py
```

---

## ⚙️ Label Protection

During inference, the prediction script automatically:
- Detects any label files (`.npy`, `.npz`, `.csv`, `.txt` containing "label")
- Masks them by copying to `/tmp/masked_labels` and replacing with NaN
- Filters only image files (`.png`, `.jpg`, `.jpeg`, `.bmp`)

---

## 🔧 Useful Config

Change your Git username for leaderboard display:
```bash
git config user.name "wandiyajames-arch"
```

---

<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&customColorList=2,4,8,12,20&height=100&section=footer" width="100%"/>

*Built for the Deep Learning Spring 2025 Competition — CIFAR-10 image classification with automated encrypted evaluation.*

</div>