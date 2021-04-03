---
layout: page
title: Distilled semantics for comprehensive scene understanding from videos
other: (CVPR 2020)
year: 2020
description: F. Tosi, F. Aleotti, P. Zama Ramirez, M. Poggi, S. Salti, L. Di Stefano, and S. Mattoccia
img: /assets/img/omeganet/tosi2020cvpr.gif
---

<div class="img">
    <img class="col three" src="{{ site.baseurl }}/assets/img/omeganet/tosi2020cvpr.gif" alt="" title="ΩNet in action"/>
</div>
<div class="col three caption">
    Our network jointly estimates depth, optical flow, semantic and motion segmentation on monocular sequences.
</div>

<strong>Abstract.</strong> Whole understanding of the surroundings is paramount to autonomous systems. Recent works have shown that deep neural networks can learn geometry (depth) and motion (optical flow) from a monocular video without any explicit supervision from ground truth annotations, particularly hard to source for these two tasks. In this paper, we take an additional step toward holistic scene understanding with monocular cameras by learning depth and motion alongside with semantics, with supervision for the latter provided by a pre-trained network distilling proxy ground truth images. We address the three tasks jointly by a) a novel training protocol based on knowledge distillation and self-supervision and b) a compact network architecture which enables efficient scene understanding on both power hungry GPUs and low-power embedded platforms. We thoroughly assess the performance of our framework and show that it yields state-of-the-art results for monocular depth estimation, optical flow and motion segmentation.

<div class="img">
    <img class="col three" src="{{ site.baseurl }}/assets/img/omeganet/architecture.png" alt="" title="ΩNet architecture"/>
</div>
<div class="col three caption">
     Overall framework for training ΩNet to predict depth, camera pose, camera intrinsics, semantic labels and optical flow. In red architectures composing ΩNet.
</div>

<strong>Citation:</strong>

    @inproceedings{tosi2020distilled,
        title={Distilled semantics for comprehensive scene understanding from videos},
        author={Tosi, Fabio and Aleotti, Filippo and Zama Ramirez, Pierluigi 
                and Poggi, Matteo and Salti, Samuele 
                and Di Stefano, Luigi and Mattoccia, Stefano},
        booktitle={IEEE Conference on Computer Vision and Pattern Recognition},
        note={CVPR},
        year={2020}
    }
