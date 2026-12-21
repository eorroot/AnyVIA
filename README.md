# AnyVIA: A Universal Visible-Infrared Adapter for UAV Perception

**ICLR 2027** · [arXiv](https://arxiv.org/abs/2612.29882)

**He Yao, Yujie Lu, Yisong Liu, Lingzhu Deng, Shixi Yao, Junlong Cheng, Min Zhu**

Sichuan University · Nanjing University of Aeronautics and Astronautics

## Overview

AnyVIA is a **299K-parameter adapter** for visible and infrared imagery from unmanned aerial vehicles (UAVs). We pretrain it once and reuse the same frozen weights across vision encoders and downstream tasks.

![Overview of AnyVIA](./figure2%5B1%5D.png)

*[Figure 2](https://arxiv.org/pdf/2612.29882#page=4). We build UAVRGBT235K, pretrain AnyVIA on paired visible and infrared images, and train only the task heads for downstream perception.*

### Highlights

- **One adapter across encoders.** AnyVIA uses the input image to guide feature upsampling. Its learned weights are independent of the encoder's feature dimension.
- **UAVRGBT235K.** Our pretraining dataset contains 117,668 visible–infrared image pairs and 7.15 million automatically generated instance masks.
- **Eight benchmarks across five tasks.** We evaluate semantic segmentation, object detection, salient object detection, camouflaged object detection, and crowd counting.

## Release checklist

- [ ] Release **code** for training, inference and evaluation, along with setup instructions.
- [ ] Release **pretrained weights** and instructions for loading AnyVIA.
- [ ] Release **UAVRGBT235K annotations** and instructions for obtaining the source images under the original datasets’ terms.

## Acknowledgements

We thank the authors of [NAF](https://github.com/valeoai/NAF) and [AnyUp](https://github.com/wimmerth/anyup) for their work on feature upsampling and for making their code and pretrained models publicly available.

## Citation

If you use AnyVIA in your research, please cite our ICLR 2027 paper.

```bibtex
@inproceedings{yao2027anyvia,
  title         = {{AnyVIA}: A Universal Visible-Infrared Adapter for {UAV} Perception},
  author        = {Yao, He and Lu, Yujie and Liu, Yisong and Deng, Lingzhu and
                   Yao, Shixi and Cheng, Junlong and Zhu, Min},
  booktitle     = {The Fifteenth International Conference on Learning Representations},
  year          = {2027},
  url           = {https://openreview.net/forum?id=Yo57XNCOA2},
  eprint        = {2612.29882},
  archivePrefix = {arXiv},
  primaryClass  = {cs.CV}
}
```

