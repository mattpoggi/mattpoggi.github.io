---
layout: page
title: "Reversing the cycle: self-supervised deep stereo through enhanced monocular distillation"
other: (ECCV 2020)
year: 2020
description: F. Aleotti, F. Tosi, L. Zhang, M. Poggi and S. Mattoccia
img: /assets/img/reversing/consensus.gif
---

[<a href="https://www.ecva.net/papers/eccv_2020/papers_ECCV/papers/123560596.pdf">Paper</a>] [<a href="https://arxiv.org/abs/2008.07130">arXiv</a>] [<a href="https://github.com/FilippoAleotti/Reversing">Code</a>] [<a href="https://drive.google.com/file/d/1V1vrMtEw6uy3TfAW0wXlc-zxxsuIlJY2/view">Video</a>]

<div class="img">
    <img class="col three" src="{{ site.baseurl }}/assets/img/reversing/framework.jpg" alt="" title="Reversing the cycle: pipeline"/>
</div>
<div class="col three caption">
    We distill proxy labels to train deep stereo networks leveraging a monocular completion scheme
</div>

<strong>Abstract:</strong> In many fields, self-supervised learning solutions are rapidly evolving and filling the gap with supervised approaches. This fact occurs for depth estimation based on either monocular or stereo, with the latter often providing a valid source of self-supervision for the former. In contrast, to soften typical stereo artefacts, we propose a novel self-supervised paradigm reversing the link between the two. Purposely, in order to train deep stereo networks, we distill knowledge through a monocular completion network. This architecture exploits single-image clues and few sparse points, sourced by traditional stereo algorithms, to estimate dense yet accurate disparity maps by means of a consensus mechanism over multiple estimations. We thoroughly evaluate with popular stereo datasets the impact of different supervisory signals showing how stereo networks trained with our paradigm outperform existing self-supervised frameworks. Finally, our proposal achieves notable generalization capabilities dealing with domain shift issues.

<div class="img">
    <img class="col three" src="{{ site.baseurl }}/assets/img/reversing/consensus.gif" alt="" title="Consensus mechanism"/>
</div>
<div class="col three caption">
     A consensus mechanism is implemented to make the proxy labels predicted by the monocular network more robust
</div>

<strong>Citation:</strong>

    @inproceedings{aleotti2020reversing,
      title={Reversing the cycle: self-supervised deep stereo through enhanced monocular distillation},
      author={Aleotti, Filippo and Tosi, Fabio and Zhang, Li and Poggi, Matteo and Mattoccia, Stefano},
      booktitle = {16th European Conference on Computer Vision (ECCV)},
      year={2020},
    } 
