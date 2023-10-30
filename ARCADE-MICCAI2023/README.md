# ARCADE-MICCAI2023

In 2023 I took part in **[ARCADE](https://arcade.grand-challenge.org/)** (Automatic Region-based Coronary Artery Disease diagnostics using X-ray angiography imagEs), a MICCAI 2023 challenge, as part of TeamZERO. It had two tasks: segmenting the coronary arteries in X-ray angiograms, and locating stenosis (narrowed sections).

The team was made up of individuals from the UK, Portugal, Singapore, Qatar and Pakistan, so we worked across time zones, cultures and languages. The project took about five months, from the release of the training images in May 2023 to the paper in October.

The images are noisy, some artery segments are very rare in the data, and even specialists often disagree when reading them. We tried many approaches during the challenge, including synthetic images made with CycleGAN, other loss functions, geometric augmentations and conditional GANs to correct the predictions. Not all of them worked.

The final models were trained in five stages:

1. Pretraining on a simpler task: artery or background
2. Segmenting the individual artery segments
3. Fine-tuning with rare segments shown more often
4. Curriculum learning based on the F1 score, from easier to harder images
5. Fine-tuning together with a classifier that recognises the angle of the X-ray

The final solution was a weighted ensemble of six of these models, followed by a clean-up step that removed small false segments and filled gaps.

| Task | Mean F1 score | Final rank |
| :--- | ---: | ---: |
| Coronary artery segmentation | 37.69% | 5th |
| Stenosis localisation | 39.41% | 6th |

The paper, written with my teammates, describes the full method. It reports 5th place on both leaderboards; the ranks above are from the organisers' final list.

**[● Arxiv Paper](https://arxiv.org/abs/2310.17954)**

```bibtex
@misc{bilal2023multivessel,
      title={Multivessel Coronary Artery Segmentation and Stenosis Localisation using Ensemble Learning}, 
      author={Muhammad Bilal and Dinis Martinho and Reiner Sim and Adnan Qayyum and Hunaid Vohra and Massimo Caputo and Taofeek Akinosho and Sofiat Abioye and Zaheer Khan and Waleed Niaz and Junaid Qadir},
      year={2023},
      eprint={2310.17954},
      archivePrefix={arXiv},
      primaryClass={eess.IV}
}
```
