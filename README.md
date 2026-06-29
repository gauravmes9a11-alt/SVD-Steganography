# SVD-Based Image Steganography

## Team Information
| Name | SRN |
|------|-----|
| Harshitha.B.T | PES1UG24AM118 |
| Gaurav Shivakumar | PES1UG24AM104 |


Hide a secret image inside a cover image using **Singular Value Decomposition (SVD)** — the cover looks completely unchanged to the eye, but the secret can be mathematically extracted from its singular values.

## How It Works

Every image (matrix) `A` can be factored as:

```
A = U · Σ · Vᵀ
```

- **U, V** — orthonormal basis vectors (the "shape" of the image)
- **Σ** — diagonal singular values (the "energy"/importance of each component — a handful of large singular values capture most of the visual information)

Because small changes to Σ are visually imperceptible, we can embed a secret image's singular values into the cover image's singular values, and reverse the operation later to recover the secret.

### Pipeline

1. **Decompose** both the cover image and the secret image with SVD:
   `A_cover = Uc Σc Vcᵀ` and `A_secret = Us Σs Vsᵀ`
2. **Embed** — blend the secret's singular values into the cover's:
   `Σ_stego = Σ_cover + α · Σ_secret` (α is the embedding strength, typically 0.01–0.05)
3. **Reconstruct** the stego image:
   `A_stego = Uc · Σ_stego · Vcᵀ`
4. **Extract** the secret back out on the receiving end:
   `Σ_recovered = (Σ'_stego − Σ_cover) / α` → `A_secret' = Us · Σ_recovered · Vsᵀ`

The stego image is visually indistinguishable from the original cover (high PSNR), while the secret survives mild compression and scaling since singular values are numerically stable.

![Pipeline diagram](pipeline.png)

## Files

| File | Description |
|---|---|
| `SVD_Steganography_Code.ipynb` | Jupyter/Colab notebook with the full working implementation — image loading, SVD embedding, extraction, and visualization |
| `SVD_Steganography_LinearAlgebra.pptx` | Slide deck explaining the underlying linear algebra (SVD, energy compaction, embedding math) and real-world applications |
| `cover.png` | Sample cover image (host image the secret gets hidden inside) |
| `secret.png` | Sample secret image (the hidden payload) |
| `pipeline.png` | Diagram of the full embed → transmit → extract pipeline |

## Sample Images

| Cover | Secret |
|---|---|
| ![Cover image](cover.png) | ![Secret image](secret.png) |

`cover.png` is the visible host image, and `secret.png` is the payload that gets hidden inside it using the SVD embedding process described below. Drop both into the same folder as the notebook to run the example as-is.

## Requirements

```bash
pip install numpy opencv-python matplotlib
```

## Usage

Open `SVD_Steganography_Code.ipynb` and run the cells in order:

1. **Load images** — provide your own `cover.png` and `secret.png`, or let the notebook generate sample test images (random noise cover + a simple "HI" text secret) if none are found.
2. **SVD decomposition** — both images are decomposed into `U`, `Σ`, `V`.
3. **Embed** — the secret's singular values are blended into the cover's using the `alpha` strength parameter (default `0.02`).
4. **Reconstruct** — the stego image is rebuilt and can be saved/transmitted like a normal image.
5. **Extract** — the secret is recovered from the stego image's singular values and visualized alongside the original cover and stego images.

## Notes on Parameters

- **`alpha` (embedding strength)** — higher values make extraction more robust but introduce more visible distortion in the stego image. `0.01–0.05` is a good range for keeping PSNR above ~30–40 dB.
- **Image sizes** — the secret image is resized to match the cover image's dimensions before embedding.
- **Extraction requires the cover's original singular values (`Σc`)** as a "key" — without it, the secret cannot be recovered, which is what makes this a usable steganographic scheme rather than a public watermark.

## Real-World Applications

- **Digital watermarking** — invisible copyright/ownership marks in images
- **Medical imaging (DICOM)** — embedding patient/audit metadata in scans without affecting diagnostic quality
- **Media forensic tracking** — per-viewer watermarking to trace leaked/pirated content
- **Secure communications** — hiding data inside innocuous-looking images

## Disclaimer

This project is for **educational purposes** — a demonstration of applied linear algebra (SVD) in image processing. It is not a production-grade or cryptographically secure steganography system.
