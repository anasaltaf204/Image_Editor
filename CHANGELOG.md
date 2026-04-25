# Changelog

All notable changes to AI Studio Pro are documented here.  
Format follows [Keep a Changelog](https://keepachangelog.com/en/1.0.0/).

---

## [4.0.0] — 2025

### Added
- Full Streamlit web UI with dark editorial design (amber/gold accent)
- Tab 1: Background removal via rembg U2Net ONNX
- Tab 2: Background replacement via SD 1.5 Inpainting + Gaussian mask feathering + subject paste-back
- Tab 3: Text-guided image editing via InstructPix2Pix (no mask required)
- Tab 4: Text-to-image generation via SD 1.5 + DPM++ 2M Karras scheduler
- Tab 5: 4× HD upscaling via Real-ESRGAN ONNX (tiled inference for any input size)
- Sidebar with live generation settings (steps, guidance, seed)
- Sidebar model cache display (shows which models are loaded)
- Download button for every output image
- ngrok tunnel with Colab Secrets integration for token management

### Fixed
- Switched Real-ESRGAN from basicsr (broken in Colab 2024/2025) to pure ONNX via HuggingFace
- Replaced bare `streamlit` subprocess call with `sys.executable -m streamlit` to fix silent crashes
- Added port health-check loop before ngrok connect to eliminate ERR_NGROK_8012
- Added Streamlit stdout/stderr logging to `/content/streamlit.log` for crash debugging
- Fixed upscaler tile-paste index slicing bug in enhance_to_hd()
- Fixed LOADED/LOAD_ERR variable initialization order in app.py
- Replaced emoji/unicode in f-strings with HTML entities for encoding safety

### Technical
- CPU offloading + attention slicing + VAE slicing for VRAM management on T4 (16 GB)
- DPM++ 2M Karras scheduler for SD 1.5 (sharper outputs vs default DDIM)
- EulerAncestral scheduler for InstructPix2Pix
- Gaussian mask feathering (radius 8) + MinFilter erosion for seamless BG compositing
- Robust model loader with 3-attempt retry and exponential backoff
- Shared MODEL_CACHE dict to avoid reloading models between Streamlit reruns
- `@st.cache_resource` for ai_functions import across reruns

---

## [3.x] — Previous versions

Earlier iterations used basicsr for Real-ESRGAN (broken),
direct `streamlit` binary calls (fragile), and had no health checking.
Superseded entirely by v4.0.
