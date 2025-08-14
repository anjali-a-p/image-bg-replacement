# AI Image Generation & Background Replacement (Work in Progress)
Upload a subject image → remove background → generate a **contextually fitting** background (Stable Diffusion / ControlNet) → composite.

## Pipeline
1) Foreground extraction with **OpenCV** + `rembg` (U2Net)  
2) Background generation via **Stable Diffusion** (diffusers)  
3) Clean compositing (mask refinement, alignment)

## Quickstart
```bash
python -m venv venv
source venv/bin/activate
pip install Pillow numpy rembg opencv-python torch diffusers transformers safetensors
python generate.py --subject path/to/subject.png --prompt "modern studio backdrop, soft light" --out result.png
```

## Notes
- First run downloads models (can take a few minutes)
- Works on CPU; `--device mps` for Apple Silicon
- Planned: ControlNet conditioning, style presets, simple web UI
