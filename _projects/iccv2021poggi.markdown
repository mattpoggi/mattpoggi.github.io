---
layout: page
title: Sensor-Guided Optical Flow
other: (ICCV 2021)
year: 2021
description: M. Poggi, F. Aleotti and S. Mattoccia
img: /assets/img/depthstillation/aleotti2021cvpr.gif
---

[<a href="https://mattpoggi.github.io/assets/papers/poggi2021iccv.pdf">Paper</a>] [<a href="https://mattpoggi.github.io/assets/papers/poggi2021iccv_supp.pdf">Supplementary</a>] [<a href="https://github.com/mattpoggi/sensor-guided-flow">Code</a>]

<!-- [<a href="https://arxiv.org/abs/2005.06209">arXiv</a>] [<a href="https://mattpoggi.github.io/assets/papers/poggi2020cvpr_poster.pdf">Poster</a>] [<a href="https://github.com/mattpoggi/mono-uncertainty">Code</a>] [<a href="https://www.youtube.com/watch?v=bxVPXqf4zt4">Video</a>] -->

<div class="img">
    <img class="col three" src="{{ site.baseurl }}/assets/img/sensorguidedflow/poggi2021iccv.gif" alt="" title="Guided optical flow estimation"/>
</div>
<div class="col three caption">
    We guide a deep optical flow network with external hints, in order to increase its accuracy.
</div>


<strong>Abstract.</strong> This paper proposes a framework to guide an optical flow network with external cues to achieve superior accuracy either on known or unseen domains.
Given the availability of sparse yet accurate optical flow hints from an external source, these are injected to modulate the correlation scores computed by a state-of-the-art optical flow network and guide it towards more accurate predictions.
Although no real sensor can provide sparse flow hints, we show how these can be obtained by combining depth measurements from active sensors with geometry and hand-crafted optical flow algorithms, leading to accurate enough hints for our purpose.
Experimental results with a state-of-the-art flow network on standard benchmarks support the effectiveness of our framework, both in simulated and real conditions.

<div class="img">
    <img class="col three" src="{{ site.baseurl }}/assets/img/sensorguidedflow/sensorguidedflow.png" alt="" title="Flow hints computation"/>
</div>
<div class="col three caption">
     Given a depth sensor (e.g., a LiDAR), we obtain accurate flow hints used to guide a deep optical flow network. Hints are obtained by combining the ego-motion flow (consequence of depth and estimated camera poses) and flow values estimated by a hand-crafted method (RICFlow). 
</div>

<strong>Citation:</strong>

    @inproceedings{Poggi_ICCV_2021,
    title     = {Sensor-Guided Optical Flow},
    author    = {Poggi, Matteo and
                Aleotti, Filippo and
                Mattoccia, Stefano},
    booktitle = {IEEE/CVF International Conference on Computer Vision (ICCV)},
    year = {2021}
    }