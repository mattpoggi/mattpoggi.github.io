---
layout: page
title: Learning optical flow from still images
other: (CVPR 2021)
year: 2021
description: F. Aleotti, M. Poggi and S. Mattoccia
img: /assets/img/depthstillation/aleotti2021cvpr.gif
---

[<a href="https://mattpoggi.github.io/assets/papers/aleotti2021cvpr.pdf">Paper</a>] [<a href="https://mattpoggi.github.io/assets/papers/aleotti2021cvpr_supp.pdf">Supplementary</a>] [<a href="https://github.com/mattpoggi/depthstillation">Code</a>]

<!-- [<a href="https://arxiv.org/abs/2005.06209">arXiv</a>] [<a href="https://mattpoggi.github.io/assets/papers/poggi2020cvpr_poster.pdf">Poster</a>] [<a href="https://github.com/mattpoggi/mono-uncertainty">Code</a>] [<a href="https://www.youtube.com/watch?v=bxVPXqf4zt4">Video</a>] -->

<div class="img">
    <img class="col three" src="{{ site.baseurl }}/assets/img/depthstillation/aleotti2021cvpr.gif" alt="" title="Depthstillation from still images"/>
</div>
<div class="col three caption">
    We distill optical flow labels from single, still images and an off-the-shelf monocular depth estimator.
</div>


<strong>Abstract.</strong> This paper deals with the scarcity of data for training optical flow networks, highlighting the limitations of existing sources such as labeled synthetic datasets or unlabeled real videos. Specifically, we introduce a framework to generate accurate ground-truth optical flow annotations quickly and in large amounts from any readily available single real picture. Given an image, we use an off-the-shelf monocular depth estimation network to build a plausible point cloud for the observed scene. Then, we virtually move the camera in the reconstructed environment with known motion vectors and rotation angles, allowing us to synthesize both a novel view and the corresponding optical flow field connecting each pixel in the input image to the one in the new frame. When trained with our data, state-of-the-art optical flow networks achieve superior generalization to unseen real data compared to the same models trained either on annotated synthetic datasets or unlabeled videos, and better specialization if combined with synthetic images.

<div class="img">
    <img class="col three" src="{{ site.baseurl }}/assets/img/depthstillation/depthstillation.png" alt="" title="Depthstillation pipeline"/>
</div>
<div class="col three caption">
     Given a single image I<sub>0</sub> and its estimated depth map D<sub>0</sub>, we place the camera in c<sub>0</sub> and <i>virtually</i> move it (red arrow) towards a new viewpoint c<sub>1</sub>. From the depth and virtual ego-motion, we obtain optical flow labels F<sub>0 &#8603; 1</sub> and a novel I<sub>1</sub> through forward warping.
</div>

<strong>Citation:</strong>

    @inproceedings{Aleotti_CVPR_2021,
        title={Learning optical flow from still images},
        author={Aleotti, Filippo and Poggi, Matteo 
                and Mattoccia, Stefano},
        booktitle={IEEE Conference on Computer Vision and Pattern Recognition},
        note={CVPR},
        year={2021}
    }
