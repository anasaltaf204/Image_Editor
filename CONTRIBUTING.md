# Contributing to AI Studio Pro

First off — thanks for considering a contribution. Every improvement helps.

---

## Ways to Contribute

- **Bug reports** — open an Issue with steps to reproduce
- **Feature requests** — open an Issue describing the use case
- **Code contributions** — open a Pull Request (see below)
- **Documentation fixes** — even typo fixes are welcome

---

## Before Opening a PR

1. **Check existing Issues/PRs** to avoid duplicates
2. For large changes, **open an Issue first** to discuss the approach
3. Keep PRs focused — one feature or fix per PR

---

## Development Setup

This project runs in Google Colab. For local testing you'll need:

- Python 3.10+
- CUDA-capable GPU with 12GB+ VRAM (16GB recommended)
- PyTorch with CUDA support: https://pytorch.org/get-started/locally/

```bash
git clone https://github.com/YOUR_USERNAME/ai-studio-pro.git
cd ai-studio-pro
pip install -r requirements.txt
```

> ⚠️ Local setup is unsupported and untested. Colab is the target environment.

---

## Code Style

- Keep it readable — no clever one-liners that need a comment to explain
- Add a comment when the *why* isn't obvious (the *what* usually is)
- Match the existing style in ai_functions.py (PEP8-ish, not strict)
- Test your changes in Colab before submitting

---

## Reporting Bugs

Include in your Issue:

- What you did
- What you expected
- What actually happened
- Contents of `/content/streamlit.log` if Streamlit crashed
- Colab output / error message
- GPU type (T4, A100, etc.) if relevant

---

## Ideas Backlog

These are welcome contributions:

- [ ] SDXL or Flux model support
- [ ] Google Drive mount for persistent model storage (avoids re-downloading each session)
- [ ] Batch processing (multiple images at once)
- [ ] ControlNet support (pose/depth/edge conditioning)
- [ ] Progress bars during model inference
- [ ] Image comparison slider (before/after)
- [ ] Better mobile UI layout

---

## Code of Conduct

Be respectful. Be constructive. Don't be a problem.

---

## License

By contributing, you agree that your contributions will be licensed under the MIT License.
