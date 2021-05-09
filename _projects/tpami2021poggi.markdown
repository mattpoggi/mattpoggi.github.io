---
layout: page
title: Continual Adaptation for Deep Stereo
other: (TPAMI 2021)
year: 2021
description: M. Poggi, A. Tonioni, F. Tosi, S. Mattoccia and L. Di Stefano
img: /assets/img/depthstillation/aleotti2021cvpr.gif
---

[<a href="https://arxiv.org/pdf/2007.05233.pdf">Paper</a>] [<a href="https://github.com/CVLAB-Unibo/Real-time-self-adaptive-deep-stereo">Code</a>]

<!-- [<a href="https://arxiv.org/abs/2005.06209">arXiv</a>] [<a href="https://mattpoggi.github.io/assets/papers/poggi2020cvpr_poster.pdf">Poster</a>] [<a href="https://github.com/mattpoggi/mono-uncertainty">Code</a>] [<a href="https://www.youtube.com/watch?v=bxVPXqf4zt4">Video</a>] -->

<div class="img">
    <img class="col three" src="{{ site.baseurl }}/assets/img/depthstillation/aleotti2021cvpr.gif" alt="" title="Depthstillation from still images"/>
</div>
<div class="col three caption">
    We continously adapt a lightweight stereo network via right-to-left image warping or using proxy labels obtained from traditional stereo algorithms
</div>


<strong>Abstract.</strong> Depth estimation from stereo images is carried out with unmatched results by convolutional neural networks trained end-to-end to regress dense disparities. Like for most tasks, this is possible if large amounts of labelled samples are available for training, possibly covering the whole data distribution encountered at deployment time. Being such an assumption systematically unmet in real applications, the capacity of adapting to any unseen setting becomes of paramount importance. Purposely, we propose a continual adaptation paradigm for deep stereo networks designed to deal with challenging and ever-changing environments. We design a lightweight and modular architecture, Modularly ADaptive Network (MADNet), and formulate Modular ADaptation algorithms (MAD, MAD++) which permit efficient optimization of independent sub-portions of the entire network. In our paradigm, the learning signals needed to continuously adapt models online can be sourced from self-supervision via right-to-left image warping or from traditional stereo algorithms. With both sources, no other data than the input images being gathered at deployment time are needed. Thus, our network architecture and adaptation algorithms realize the first real-time self-adaptive deep stereo system and pave the way for a new paradigm that can facilitate practical deployment of end-to-end architectures for dense disparity regression.

<div class="img">
    <img class="col three" src="{{ site.baseurl }}/assets/img/rtsa/rtsa.png" alt="" title="Depthstillation pipeline"/>
</div>
<div class="col three caption">
    <strong>Deployment of on-camera disparity computation within MAD++.</strong> During the forward pass (green arrows) the acquired frames are processed by MADNet to predict a disparity map as well as, in parallel, by a dedicated platform on-board the camera (e.g., an FPGA) to compute proxy disparity labels. During the backward pass (red arrows), the network is updated so as to minimize the loss given by the discrepancy between the predicted and proxy disparities
</div>

<strong>Citation:</strong>

    @inproceedings{Poggi2021continual,
        title={Continual Adaptation for Deep Stereo},
        author={Poggi, Matteo and Tonioni, Alessio and Tosi, Fabio
                and Mattoccia, Stefano and Di Stefano, Luigi},
        booktitle={IEEE Transaction on Pattern Analysis and Machine Intelligence},
        note={TPAMI},
        year={2021}
    }
