# 🎨 AI Studio Pro

> A fully open-source AI image editing studio that runs **free** inside Google Colab on a T4 GPU.  
> No paid APIs. No local GPU required. Just open the notebook and go.

![Python](https://img.shields.io/badge/Python-3.10%2B-blue?style=flat-square&logo=python)
![Streamlit](https://img.shields.io/badge/Streamlit-1.35%2B-red?style=flat-square&logo=streamlit)
![License](https://img.shields.io/badge/License-MIT-green?style=flat-square)
![Platform](https://img.shields.io/badge/Platform-Google%20Colab-orange?style=flat-square&logo=googlecolab)
![Models](https://img.shields.io/badge/Models-SD%201.5%20%7C%20IP2P%20%7C%20ESRGAN-purple?style=flat-square)

---

## ✨ Features

| Feature | Model Used | VRAM | First-Run Download |
|---|---|---|---|
| 🖼️ Background Remove | rembg (U2Net ONNX) | ~1 GB | < 200 MB |
| 🎨 Background Replace | SD 1.5 Inpainting | ~4 GB | ~4 GB |
| ✏️ Text-Based Edit | InstructPix2Pix | ~3.5 GB | ~3.5 GB |
| ✨ Text → Image | Stable Diffusion 1.5 | ~4 GB | ~4 GB |
| 📈 HD Upscale (4×) | Real-ESRGAN ONNX | < 1 GB | < 70 MB |

---

## 🚀 Quick Start

### Step 1 — Open in Google Colab

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/YOUR_USERNAME/ai-studio-pro/blob/main/AI_Studio_Pro.ipynb)

> **Replace `YOUR_USERNAME`** with your actual GitHub username after uploading.

### Step 2 — Set Runtime to GPU

```
Runtime → Change runtime type → T4 GPU → Save
```

### Step 3 — Add your ngrok token *(one-time setup)*

1. Get a free token at [dashboard.ngrok.com](https://dashboard.ngrok.com/get-started/your-authtoken)
2. In Colab, click the 🔑 **Secrets** icon in the left sidebar
3. Add a secret: **Name** → `NGROK_AUTH_TOKEN` | **Value** → your token
4. Toggle **"Notebook access"** ON

### Step 4 — Run the cells in order

```
Cell 1 → Install & verify dependencies  (run once per session)
Cell 2 → Write ai_functions.py
Cell 3 → Write app.py + launch Streamlit + open ngrok tunnel
```

Cell 3 will print a live public URL like:
```
https://xxxx-xx-xxx-xxx-xx.ngrok-free.app
```
Open it in any browser — on any device.

---

## 🏗️ How It Works

```
Google Colab (T4 GPU)
│
├── Cell 1 — pip installs all dependencies
├── Cell 2 — writes ai_functions.py to /content/
│            (all model loading + inference logic)
└── Cell 3 — writes app.py to /content/
             launches Streamlit on port 8501
             health-checks the server
             opens ngrok public tunnel
                    │
                    └──► Your browser (anywhere)
```

**Key technical decisions:**
- **CPU offloading** + **attention slicing** + **VAE slicing** to fit multiple large models within 16 GB VRAM
- **Gaussian mask feathering** on inpainting edges + subject paste-back for seamless compositing
- **Real-ESRGAN via ONNX** (not basicsr) to avoid broken compilation in Colab 2024/2025 environments
- **Port health-check loop** before ngrok connects to eliminate ERR_NGROK_8012 errors
- **Streamlit log file** at `/content/streamlit.log` for silent crash debugging

---

## ⚠️ Known Limitations

These are real limitations — not fine print:

- **Session = lifetime.** When Colab disconnects, everything resets. Models re-download next session.
- **First run per feature is slow.** Downloading 3–4 GB models takes 60–90 seconds each.
- **Free Colab GPU is not guaranteed.** Peak hours may require waiting for a T4 slot.
- **SD 1.5 quality ceiling.** Results are good — not DALL-E 3 / Flux level.
- **InstructPix2Pix is not surgical.** Broad edits work well; hyper-specific edits (e.g. "only the left sleeve") often don't.
- **Output resolution is 512×512** for generation/editing (SD 1.5 native). Use the HD Upscale tab after.
- **Not suitable for production.** This is a Colab prototype, not a deployed web service.

---

## 🛠️ Troubleshooting

| Problem | Fix |
|---|---|
| `ERR_NGROK_8012` | Streamlit crashed. Re-run Cell 3. Check `/content/streamlit.log` for errors. |
| `CUDA out of memory` | Runtime → Restart session → re-run all 3 cells fresh |
| ngrok URL shows nothing | Wait 15–20s after Cell 3 finishes, then refresh |
| `ModuleNotFoundError` | Cell 1 didn't finish. Re-run it, restart runtime when prompted, re-run again |
| Models downloading every time | Expected — Colab storage resets each session |
| Streamlit process NOT RUNNING | Use `sys.executable -m streamlit` (already fixed in latest Cell 3) |

---

## 📦 Models & Licenses

| Model | Source | License |
|---|---|---|
| Stable Diffusion 1.5 | [runwayml/stable-diffusion-v1-5](https://huggingface.co/runwayml/stable-diffusion-v1-5) | CreativeML OpenRAIL-M |
| SD 1.5 Inpainting | [runwayml/stable-diffusion-inpainting](https://huggingface.co/runwayml/stable-diffusion-inpainting) | CreativeML OpenRAIL-M |
| InstructPix2Pix | [timbrooks/instruct-pix2pix](https://huggingface.co/timbrooks/instruct-pix2pix) | MIT |
| Real-ESRGAN ONNX | [onnx-community/Real-ESRGAN-x4-onnx](https://huggingface.co/onnx-community/Real-ESRGAN-x4-onnx) | BSD-3-Clause |
| rembg (U2Net) | [danielgatis/rembg](https://github.com/danielgatis/rembg) | MIT |

All models are downloaded automatically from HuggingFace on first use.

---

## 📁 Repository Structure

```
ai-studio-pro/
│
├── AI_Studio_Pro.ipynb     ← Main notebook (3 cells, run in order)
├── README.md               ← This file
├── LICENSE                 ← MIT License
├── DISCLAIMER.md           ← Important usage disclaimer
├── .gitignore              ← Ignores checkpoints, cache, outputs
└── requirements.txt        ← Python dependencies (for reference)
```

> `ai_functions.py` and `app.py` are **generated by the notebook** at runtime into `/content/`.  
> They do not need to be in this repo.

---

## 🤝 Contributing

PRs welcome. Ideas for improvement:

- [ ] SDXL / Flux model support
- [ ] Persistent storage via Google Drive mount
- [ ] Batch image processing
- [ ] ControlNet integration
- [ ] Better mobile UI

---

## 📄 License

This project is licensed under the **MIT License** — see [LICENSE](LICENSE) for details.

Each AI model used carries its own license (see table above). Please review them before commercial use.

---

## ❗ Disclaimer

See [DISCLAIMER.md](DISCLAIMER.md) for full usage terms.  
**TL;DR:** Use responsibly. Don't generate harmful content. Respect model licenses.
