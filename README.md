# SpecKCast: Spectral Kalman Forecasting for Diffusion Acceleration (ICLR 2027)

[![ICLR](https://img.shields.io/badge/ICLR-2027-4b44ce.svg)](https://iclr.cc/)
[![arXiv](https://img.shields.io/badge/arXiv-2610.26837-b31b1b.svg)](https://arxiv.org/abs/2610.26837)
[![Project Page](https://img.shields.io/badge/Project-Page-blue)](https://rajabi2001.github.io/speckcast/)
[![Code](https://img.shields.io/badge/Code-coming%20soon-lightgrey.svg)](#release-status)
[![License: CC BY-NC-SA 4.0](https://img.shields.io/badge/License-CC%20BY--NC--SA%204.0-lightgrey.svg)](https://creativecommons.org/licenses/by-nc-sa/4.0/)

Official implementation of **"SpecKCast: Spectral Kalman Forecasting for Diffusion Acceleration"**.

## 📰 News
- 🎉 **SpecKCast** has been accepted to **ICLR 2027**!
- 📄 The paper is available on [arXiv](https://arxiv.org/abs/2610.26837) ([PDF](https://arxiv.org/pdf/2610.26837)).
- 🚧 Code is **coming soon**. Watch this repository for updates.

> **SpecKCast** is a **training-free** method that accelerates Diffusion Transformers by forecasting their output in the **frequency domain** with a lightweight **Kalman filter**. Each frequency band is forecast on its own clock, and the transformer runs only when the forecast becomes too uncertain. It reaches **up to 6× speedup** with **0.005–0.05 GiB** of extra memory on FLUX.1-dev, Qwen-Image, Wan2.1-14B, and HunyuanVideo.

<table align="center">
  <tr>
    <td align="center"><img src="https://rajabi2001.github.io/speckcast/static/images/t2i/fig3/r0_c0.webp" width="200" alt="Reference image: a rose on a checkerboard"/></td>
    <td align="center"><img src="https://rajabi2001.github.io/speckcast/static/images/t2i/fig3/r0_c6.webp" width="200" alt="SpecKCast image: a rose on a checkerboard"/></td>
    <td align="center"><img src="https://rajabi2001.github.io/speckcast/static/images/t2i/fig3/r0_c5.webp" width="200" alt="Spectrum image: a rose on a checkerboard"/></td>
    <td align="center"><img src="https://rajabi2001.github.io/speckcast/static/images/t2i/fig3/r0_c1.webp" width="200" alt="TaylorSeer image: a rose on a checkerboard"/></td>
  </tr>
  <tr>
    <td align="center">Reference<br>50 NFE · 1.00×</td>
    <td align="center"><b>SpecKCast (ours)</b><br>8 NFE · <b>6.20×</b></td>
    <td align="center">Spectrum<br>8 NFE · 6.04×</td>
    <td align="center">TaylorSeer<br>8 NFE · 4.49×</td>
  </tr>
</table>

<p align="center"><sub>FLUX.1-dev, "A rose on a checkerboard". More image and video comparisons are on the <a href="https://rajabi2001.github.io/speckcast/">project page</a>.</sub></p>

## Authors

[**Javad Rajabi**](https://www.cs.toronto.edu/~rajabi/)<sup>1,2,3,\*</sup>, [**Hakki Can Karaimer**](https://karaimer.github.io/)<sup>3</sup>, [**David B. Lindell**](https://davidlindell.com/)<sup>1,2</sup>, [**Babak Taati**](https://www.cs.toronto.edu/~taati/)<sup>1,2</sup>, [**Michael S. Brown**](https://www.eecs.yorku.ca/~mbrown/)<sup>3</sup>

<sup>1</sup> University of Toronto &nbsp;&nbsp; <sup>2</sup> Vector Institute &nbsp;&nbsp; <sup>3</sup> AI Center-Toronto, Samsung
<br><sup>\*</sup> Work done during an internship at Samsung

## How it works

Feature-caching methods approximate an intermediate activation and still run the remaining layers. SpecKCast instead forecasts the **model output itself**, the velocity used by the sampler, so a skipped step needs no transformer evaluation.

1. **Spatial-frequency decomposition.** A 2D DCT is applied to each output channel, and the coefficients are grouped into radial bands (seven by default).
2. **Band-specific denoising time.** Low frequencies change early in denoising and high frequencies change late, so each band gets its own time coordinate, warped from the log signal-to-noise ratio.
3. **Spectral Kalman forecasting.** A Kalman filter tracks the value and rate of change of every coefficient. Computed steps correct the state; skipped steps use the forecast.
4. **Uncertainty-aware scheduling.** The transformer is evaluated only when the predicted forecast uncertainty exceeds a threshold, so harder generations receive more evaluations.

## Results

SpecKCast at the highest acceleration setting (≈ 8 NFE, compared with 50 for the reference):

| Model | Task | Speedup ↑ | Extra memory (GiB) ↓ | PSNR ↑ | SSIM ↑ | LPIPS ↓ | Best baseline PSNR |
|---|---|---|---|---|---|---|---|
| FLUX.1-dev | Image | **5.54×** | 0.005 | 19.81 | 0.683 | 0.353 | 18.71 (Spectrum) |
| Qwen-Image | Image | **6.00×** | 0.01 | 20.44 | 0.740 | 0.267 | 18.41 (SeaCache) |
| Wan2.1-14B | Video | **5.67×** | 0.05 | 19.94 | 0.683 | 0.271 | 20.19 (FORA) |
| HunyuanVideo | Video | **5.12×** | 0.03 | 22.34 | 0.747 | 0.295 | 21.74 (Spectrum) |

PSNR, SSIM, and LPIPS are measured against the 50-step reference with the same prompt and seed, on NVIDIA H100 GPUs. Full comparisons at 14, 10, and 8 NFE are in the [paper](https://arxiv.org/abs/2610.26837) and on the [project page](https://rajabi2001.github.io/speckcast/).

## Release status

- [x] Paper (arXiv)
- [x] Project page
- [ ] Code

## Citation

If you find SpecKCast useful in your research, please cite our paper:

```bibtex
@inproceedings{rajabi2027speckcast,
  title={SpecKCast: Spectral Kalman Forecasting for Diffusion Acceleration},
  author={Rajabi, Javad and Karaimer, Hakki Can and Lindell, David B. and Taati, Babak and Brown, Michael S.},
  booktitle={International Conference on Learning Representations (ICLR)},
  year={2027},
  url={https://arxiv.org/abs/2610.26837}
}
```

## License

This project is released under the [Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International License](https://creativecommons.org/licenses/by-nc-sa/4.0/). See [LICENSE](LICENSE) for details.

## Contact

For questions, please open an issue in this repository or contact [@rajabi2001](https://github.com/rajabi2001) and [@karaimer](https://github.com/karaimer).
