<div align="center">

<img src="assets/img/logo-indoml.webp" height="52" alt="IndoML">
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
<img src="assets/img/logo-iiser.webp" height="48" alt="IISER Thiruvananthapuram">

<br><br>

# SF-GateNet

### A Spatial-Frequency Fusion Network for Facial Deepfake Detection

*RGB, DCT and FFT views, fused through a frequency-conditioned channel gate.*

<br>

[![Project page](https://img.shields.io/badge/Project%20page-open-164f35?style=for-the-badge)](https://7girish7.github.io/Sf-Gate-webpage-repo-/)
[![Author](https://img.shields.io/badge/Author-Girish%20GH-1f6f4a?style=for-the-badge)](https://girishgh7.github.io/personal-Website/)
[![Lab](https://img.shields.io/badge/Lab-Deep%20Intelligence%20Lab-b9711f?style=for-the-badge)](https://sites.google.com/iisertvm.ac.in/dil-lab/home)

![IndoML](https://img.shields.io/badge/Poster-IndoML-7a2e55)
![Status](https://img.shields.io/badge/Manuscript-under%20peer%20review-6f7d75)
![Task](https://img.shields.io/badge/Task-Deepfake%20forensics-1f6f4a)
![Framework](https://img.shields.io/badge/PyTorch%20Lightning-2.1-792ee5)

</div>

---

## About

**SF-GateNet** is a compact network for detecting AI-generated faces in still images. Modern GAN and diffusion models produce faces that look right to the eye, but they leave subtle traces in the *frequency* content of an image that ordinary pixel-space models can overlook.

SF-GateNet looks at each face in **three synchronized views** and lets the frequency views decide which pixel-space features to trust. It classifies a face as **real**, **GAN-generated** or **diffusion-generated**, and also supports a binary real-versus-fake decision for forensic screening.


---

## The idea in one picture

<p align="center">
  <img src="assets/img/fig3-architecture.webp" width="520" alt="SF-GateNet architecture diagram">
</p>

1. **Three views** of the same face are built: RGB, a log-scaled DCT map and a centered log-FFT spectrum.
2. **Three encoders**, one per view, each built from residual squeeze-and-excitation (RSE) blocks.
3. **A frequency-conditioned gate** is computed from the DCT and FFT embeddings and applied to the RGB embedding, so frequency evidence can suppress RGB features that do not agree with it.
4. **Fusion and two heads** combine the gated RGB features with the frequency embeddings for a three-class and a binary prediction.

---

## What the model sees

Every face is turned into three aligned representations. The frequency views are recomputed after augmentation, so all three always stay spatially synchronized.

<p align="center">
  <img src="assets/img/fig2-rgb-dct-fft.webp" width="560" alt="RGB, DCT and FFT views of real, GAN and diffusion faces">
</p>

<p align="center"><sub>RGB image, log-DCT coefficient map and centered log-FFT spectrum for real, GAN-generated and diffusion-generated faces.</sub></p>

---

## Building block: the RSE encoder

<table>
<tr>
<td width="42%" align="center">
  <img src="assets/img/fig3b-rse-block.webp" width="230" alt="RSE encoder block">
</td>
<td>

Each encoder is a small convolutional stem followed by four **residual squeeze-and-excitation** stages:

- depthwise-separable 3×3 convolutions with batch norm and SiLU
- an SE channel-attention block
- a residual shortcut

The same design is used for the RGB, DCT and FFT branches. Only the first layer differs, because the frequency maps have one channel instead of three.

</td>
</tr>
</table>

---

## Data

The study uses **six publicly available face datasets** covering authentic photography, several GAN families and Stable Diffusion sources, merged into three classes: *real*, *GAN* and *diffusion*.

<p align="center">
  <img src="assets/img/fig1-dataset-samples.webp" width="640" alt="Sample faces for real, GAN, diffusion and photoshopped control images">
</p>

<p align="center"><sub>Rows: real, GAN, diffusion, and retouched control faces.</sub></p>

To keep the evaluation honest, the data pipeline removes byte-identical duplicates (MD5) and near-duplicates (perceptual hashing) before splitting. Train, validation and test partitions are mutually exclusive. Source details and licences are listed on the project page under *Declarations*.

---

## Explore the project

| | |
|---|---|
| 🌐 **Project page** | Full method, figures, tables and references: <https://7girish7.github.io/Sf-Gate-webpage-repo-/> |
| 👤 **Author website** | Girish GH: <https://girishgh7.github.io/personal-Website/> |
| 🧪 **Deep Intelligence Lab** | Research group at IISER Thiruvananthapuram: <https://sites.google.com/iisertvm.ac.in/dil-lab/home> |
| 📚 **References** | [`assets/references.bib`](assets/references.bib) |
| ✉️ **Contact** | [girishgh22@iisertvm.ac.in](mailto:girishgh22@iisertvm.ac.in) |

---

## Repository layout

```text
.
├── index.html            the project page (single static page)
├── assets/
│   ├── css/style.css     all styling
│   ├── img/              figures, logos and favicon (WebP)
│   └── references.bib    bibliography
└── README.md
```

<details>
<summary><b>Run or update the page locally</b></summary>

<br>

No build step is needed. From the repository root:

```bash
python3 -m http.server 8000
```

Then open <http://localhost:8000>. Edit `index.html` or `assets/css/style.css` and refresh.

To publish, push to `main` and enable **Settings → Pages → Deploy from a branch → `main` / root**.

</details>

---

## Authors

<table>
<tr>
<td align="center" width="50%">
  <b>Girish GH</b><br>
  <sub>Integrated BS-MS, Data Science<br>Deep Intelligence Lab, IISER Thiruvananthapuram</sub><br>
  <a href="https://girishgh7.github.io/personal-Website/">Website</a> · <a href="mailto:girishgh22@iisertvm.ac.in">Email</a>
</td>
<td align="center" width="50%">
  <b>Alwin Poulose</b><br>
  <sub>Supervisor<br>Deep Intelligence Lab, School of Data Science, IISER Thiruvananthapuram</sub><br>
  <a href="https://sites.google.com/iisertvm.ac.in/dil-lab/home">Lab website</a>
</td>
</tr>
</table>

---

## Citation

If you refer to this work, please cite:

```bibtex
@misc{gh2026sfgatenet,
  title       = {Spatial-Frequency Fusion for Facial Deepfake Image Detection},
  author      = {Girish GH and Alwin Poulose},
  year        = {2026},
  note        = {Poster presented at IndoML (Indian Symposium on Machine Learning); manuscript submitted for peer review},
  institution = {School of Data Science, IISER Thiruvananthapuram}
}
```

---

## Acknowledgements

We thank **IISER Thiruvananthapuram** for facilities and institutional support, and the **IndoML** organizing committee for the opportunity to present this work.

<div align="center">
<sub>Built at the Deep Intelligence Lab · IISER Thiruvananthapuram</sub>
</div>