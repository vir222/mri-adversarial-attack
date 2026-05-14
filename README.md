# MRI Adversarial Attack on Reconstructed Images 🧠⚠️
### Black-Box Adversarial Attacks on Deep MRI Reconstruction Pipelines

This project investigates the vulnerability of deep learning-based MRI reconstruction models to adversarial attacks. Using a **black-box transfer attack** framework, adversarial perturbations are generated on a substitute model (VarNet) and applied to a target model (U-Net) — with no access to the target's parameters or gradients.

> **Key Result:** PGD attack achieved a **70% success rate** with an average PSNR drop of 4.1 dB and SSIM drop of 0.18 — demonstrating significant vulnerability in medical AI reconstruction pipelines.

---

## 🔍 Why This Matters

MRI reconstruction models are increasingly deployed in clinical settings to accelerate scan processing. A successful adversarial attack could cause:
- **False negatives** — critical features blurred or lost entirely
- **False positives** — noisy structures appearing as abnormalities
- **Loss of clinical trust** in AI-assisted imaging tools

This project is among the first to apply black-box adversarial transferability to inverse problems in medical imaging.

---

## ⚙️ How It Works

```
Clean k-space input (y)
        │
        ▼
 VarNet (Substitute Model)
  ├── FGSM: δ = ε · sign(∇L)
  └── PGD:  δ updated over 10 iterations
        │
        ▼
 Adversarial input (y + δ)
        │
        ▼
 U-Net (Black-Box Target)
        │
        ▼
 Degraded MRI Reconstruction
```

---

## 📊 Results

### Overall Reconstruction Quality

| Metric | Clean Input | Adversarial Input |
|---|---|---|
| PSNR (dB) | 32.1 | 27.6 |
| SSIM | 0.90 | 0.68 |

### FGSM vs PGD Attack Comparison (50 test cases)

| Method | PSNR Drop (avg) | SSIM Drop (avg) | Success Rate |
|---|---|---|---|
| FGSM | 2.9 dB | 0.12 | 41% |
| PGD (10 steps) | 4.1 dB | 0.18 | 70% |

> Attack success defined as PSNR drop exceeding 3 dB.

---

## 🛠️ Tech Stack

| Component | Technology |
|---|---|
| Framework | PyTorch |
| Substitute Model | VarNet (physics-informed, pretrained on fastMRI) |
| Target Model | U-Net (encoder-decoder, black-box) |
| Dataset | fastMRI single-coil knee dataset |
| Attacks | FGSM, PGD |
| Evaluation | PSNR, SSIM |

---

## 🗃️ Dataset & Preprocessing

- **Dataset:** fastMRI single-coil knee (Facebook AI Research + NYU Langone Health)
- Center cropped to 320×320, downsampled to 128×128
- 25% undersampling with variable density random mask
- Intensity normalization to [0, 1]

---

## 🚀 Getting Started

### Prerequisites
- Python 3.9+
- PyTorch
- fastMRI dataset (download from [fastmri.org](https://fastmri.org))

### Installation

```bash
git clone https://github.com/vir222/mri-adversarial-attack.git
cd mri-adversarial-attack
pip install -r requirements.txt
```

### Running Attacks

```bash
# Run FGSM attack
python attack.py --method fgsm --epsilon 0.05

# Run PGD attack
python attack.py --method pgd --epsilon 0.05 --alpha 0.01 --steps 10
```

---

## 📓 Notebook

Full experiment notebook available here: [Project Notebook](https://tinyurl.com/4e7mkbu8)

---

## 📄 References

- Szegedy et al. — "Intriguing properties of neural networks" (2014)
- Goodfellow et al. — "Explaining and harnessing adversarial examples" (2015)
- Papernot et al. — "Practical black-box attacks against machine learning" (2017)
- Muckley et al. — "The fastMRI dataset and benchmarks" (2021)

---

## 👤 Author

**Vir Vaidya** — vv275@rutgers.edu  
M.S. Computer Engineering, Rutgers University  
Course: Adversarial Machine Learning, ECE Dept.
