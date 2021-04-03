---
layout: page
title: On the uncertainty of self-supervised monocular depth estimation
other: (CVPR 2020)
year: 2020
description: M. Poggi, F. Aleotti, F. Tosi and S. Mattoccia
img: /assets/img/uncertainty/poggi2020cvpr.gif
---

[<a href="https://mattpoggi.github.io/assets/papers/poggi2020cvpr.pdf">Paper</a>] [<a href="https://arxiv.org/abs/2005.06209">arXiv</a>] [<a href="https://mattpoggi.github.io/assets/papers/poggi2020cvpr_poster.pdf">Poster</a>] [<a href="https://github.com/mattpoggi/mono-uncertainty">Code</a>] [<a href="https://www.youtube.com/watch?v=bxVPXqf4zt4">Video</a>]

<div class="img">
    <img class="col three" src="{{ site.baseurl }}/assets/img/uncertainty/poggi2020cvpr.gif" alt="" title="Joint depth and uncertainty estimation"/>
</div>
<div class="col three caption">
    How much can we trust self-supervised monocular depth estimation? From a single input image, we estimate depth and uncertainty maps.
</div>

<strong>Abstract.</strong> Self-supervised paradigms for monocular depth estimation are very appealing since they do not require ground truth annotations at all. Despite the astonishing results yielded by such methodologies, learning to reason about the uncertainty of the estimated depth maps is of paramount importance for practical applications, yet uncharted in the literature. Purposely, we explore for the first time how to estimate the uncertainty for this task and how this affects depth accuracy, proposing a novel peculiar technique specifically designed for self-supervised approaches. On the standard KITTI dataset, we exhaustively assess the performance of each method with different self-supervised paradigms. Such evaluation highlights that our proposal i) always improves depth accuracy significantly and ii) yields state-of-the-art results concerning uncertainty estimation when training on sequences and competitive results uniquely deploying stereo pairs.

<div class="img">
    <img class="col three" src="{{ site.baseurl }}/assets/img/uncertainty/architecture.png" alt="" title="Self-teaching scheme"/>
</div>
<div class="col three caption">
     A network T is trained in self-supervised fashion, e.g. on monocular sequences [t-1, t, t+1]. A new instance S of the same is trained on supervised by T.
</div>

<strong>Citation:</strong>

    @inproceedings{Poggi_CVPR_2020,
        title={On the uncertainty of self-supervised monocular depth estimation},
        author={Poggi, Matteo and Aleotti, Filippo and Tosi, Fabio 
                and Mattoccia, Stefano},
        booktitle={IEEE Conference on Computer Vision and Pattern Recognition},
        note={CVPR},
        year={2020}
    }
