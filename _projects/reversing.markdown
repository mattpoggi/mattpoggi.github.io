---
layout: page
title: "Reversing the cycle: self-supervised deep stereo through enhanced monocular distillation"
other: (ECCV 2020)
description: F. Aleotti, F. Tosi, L. Zhang, M. Poggi and S. Mattoccia
img: /assets/img/reversing/consensus.gif
---

[<a href="https://mattpoggi.github.io/assets/papers/poggi2020eccv.pdf">Paper</a>] [<a href="https://arxiv.org/abs/2008.06447">arXiv</a>] [<a href="https://github.com/mattpoggi/self-adapting-confidence">Code</a>]

<div class="img">
    <img class="col three" src="{{ site.baseurl }}/assets/img/confidence/poggi2020eccv.gif" alt="" title="Self-adapting confidence estimation"/>
</div>
<div class="col three caption">
    From a stereo pair and its corresponding disparity map, we learn online and in self-supervised manner a confidence measure
</div>

<strong>Abstract:</strong> Estimating the confidence of disparity maps inferred by a stereo algorithm has become a very relevant task in the years, due to the increasing number of applications leveraging such cue. Although self-supervised learning has recently spread across many computer vision tasks, it has been barely considered in the field of confidence estimation. In this paper, we propose a flexible and lightweight solution enabling self-adapting confidence estimation agnostic to the stereo algorithm or network. Our approach relies on the minimum information available in any stereo setup (i.e., the input stereo pair and the output disparity map) to learn an effective confidence measure. This strategy allows us not only a seamless integration with any stereo system, including consumer and industrial devices equipped with undisclosed stereo perception methods, but also, due to its self-adapting capability, for its out-of-the-box deployment in the field. Exhaustive experimental results with different standard datasets support our claims, showing how our solution is the first-ever enabling online learning of accurate confidence estimation for any stereo system and without any requirement for the end-user.

<div class="img">
    <img class="col three" src="{{ site.baseurl }}/assets/img/confidence/cues.png" alt="" title="Self-supervised cues"/>
</div>
<div class="col three caption">
     We source supervision from three simple cues: a) image reprojection, b) disparity agreement and c) uniqueness constraint. Combining them d), e) allows to effectively learn a confidence measure online
</div>

<strong>Citation:</strong>

    @inproceedings{Poggi_ECCV_2020,
      title     = {Self-adapting confidence estimation for stereo},
      author    = {Poggi, Matteo and
               Aleotti, Filippo and
               Tosi, Fabio and
               Zaccaroni, Giulio and
               Mattoccia, Stefano},
      booktitle = {European Conference on Computer Vision (ECCV)},
      year = {2020}
    }
