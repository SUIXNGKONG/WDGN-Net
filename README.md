# WDGN-Net

**Paper:** Hard-sample construction and structure-aware learning for UAV-based wheat head detection and counting  
**Authors:** YuSheng Chen, Fang Wang, and Haifeng Lin

WDGN-Net is designed for UAV-based wheat head detection and image-level counting in complex field scenes. The work addresses insufficient hard-sample coverage and inadequate structural representation. Spike-Diff constructs pseudo-target, hard-target, and target-enhancement samples from local differences between similar field images. WD-SRS combines geometry-adaptive spatial sampling with wavelet-based detail preservation during downsampling, while AHSF strengthens contextual and directional representations during cross-scale feature fusion.

The manuscript reports **95.4% mAP@0.5**, **96.2% precision**, **92.5% recall**, and **82 FPS**, with approximately **6.0 M parameters** and **10.1 GFLOPs**. Cross-regional zero-shot tests on independent datasets in Henan and Shaanxi, China, yield a mean **94.5% mAP@0.5**. Image-level counting achieves **MAE = 1.30**, **RMSE = 1.76**, and **R² = 0.990**.

## Project Status

This repository is currently under preparation. The results above are reported in the manuscript; runnable implementation and reproduction materials have not yet been released here. Planned materials include:

- [ ] Training and evaluation code with configuration files
- [ ] Model weights
- [ ] Dataset preprocessing and Spike-Diff sample-construction scripts
- [ ] Environment setup and reproduction instructions

No release date has been confirmed.

## Citation

The manuscript has been submitted to *Information Processing in Agriculture*. Publication details and a DOI are not yet available. Please cite the final publication record when available.

```bibtex
@unpublished{chen2026wdgnet,
  title  = {Hard-sample construction and structure-aware learning for UAV-based wheat head detection and counting},
  author = {Chen, YuSheng and Wang, Fang and Lin, Haifeng},
  year   = {2026},
  note   = {Manuscript submitted to Information Processing in Agriculture}
}
```
