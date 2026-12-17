---
permalink: /
title: ""
excerpt: ""
author_profile: true
redirect_from: 
  - /about/
  - /about.html
---

{% if site.google_scholar_stats_use_cdn %}
{% assign gsDataBaseUrl = "https://cdn.jsdelivr.net/gh/" | append: site.repository | append: "@" %}
{% else %}
{% assign gsDataBaseUrl = "https://raw.githubusercontent.com/" | append: site.repository | append: "/" %}
{% endif %}
{% assign url = gsDataBaseUrl | append: "google-scholar-stats/gs_data_shieldsio.json" %}

<span class='anchor' id='about-me'></span>

I am a PhD student in the Department of Computer Science and Engineering at The Chinese University of Hong Kong, advised by Prof. [Jiaya Jia](https://scholar.google.com/citations?user=XPAkzTEAAAAJ). I received my master's degree from Tsinghua University in 2023 under the supervision of Prof. Wenming Yang. At Tsinghua, I also worked with [Yapeng Tian](https://scholar.google.com/citations?user=lxCqdpoAAAAJ), [Yulun Zhang](https://scholar.google.com/citations?user=ORmLjWoAAAAJ), [Radu Timofte](https://scholar.google.com/citations?user=u3MwH5kAAAAJ), and [Luc Van Gool](https://scholar.google.com/citations?user=TwMib_QAAAAJ). I received my B.E. from Xidian University in 2020.

My research focuses on generative models and large language models, particularly image and video generation and editing. My earlier work focused on low-level vision and model compression.

<span class='anchor' id='-news'></span>

# News
- **2026.12** I will serve as an **Area Chair** for [CVPR 2027](https://cvpr.thecvf.com/Conferences/2027).
- **2026.12** The [DesignX project page](https://zj-binxia.github.io/designx-project-page/) is live with design examples and editable PowerPoint templates.
- **2026.12** Our NeurIPS paper [Fast-RL](https://neurips.cc/virtual/2026/poster/148369) speeds up reinforcement learning for reasoning models.
- **2026.09** Our ECCV papers cover [personalized speech](https://arxiv.org/abs/2509.25131), [long video understanding](https://arxiv.org/abs/2606.27922), and [multimodal world models](https://arxiv.org/abs/2605.01896).
- **2026.08** We released the [DreamOmni3 project page](https://zj-binxia.github.io/DreamOmni3-projectpage/) and [benchmark](https://huggingface.co/datasets/xiabs/DreamOmni3Bench) for scribble-based image editing and generation.
- **2026.07** Our papers on [self-reflection](https://proceedings.mlr.press/v306/wu26az.html) and [token rewards](https://aclanthology.org/2026.acl-long.2210/) appeared at ICML and ACL, respectively.
- **2026.06** Four papers appeared at CVPR 2026. [DreamOmni2](https://pbihao.github.io/projects/DreamOmni2/index.html) and [DreamShot](https://arxiv.org/abs/2604.17195) were selected as **Highlights**.

<details class="earlier-news" markdown="1">
<summary>Earlier news</summary>

- **2026.04** [FastMix](https://proceedings.iclr.cc/paper_files/paper/2026/hash/01d845baaa31b1043e5f280592d57dc4-Abstract-Conference.html) appeared at ICLR 2026.
- **2025.12** We introduced [DreamOmni3](https://arxiv.org/abs/2512.22525). [Wan-Move](https://wan-move.github.io/) and [Jenga](https://julianjuaner.github.io/projects/jenga/index.html) appeared at NeurIPS 2025.
- **2025.10** We released [DreamOmni2](https://github.com/JIA-Lab-research/DreamOmni2). [MagicMirror](https://julianjuaner.github.io/projects/MagicMirror/index.html) appeared at ICCV 2025.
- **2025.08** We introduced [DreamVE](https://arxiv.org/abs/2508.06080) for instruction-based image and video editing.
- **2025.07** [GRADEO](https://proceedings.mlr.press/v267/mou25a.html) appeared at ICML 2025.
- **2025.03** [DreamOmni](https://zj-binxia.github.io/DreamOmni-ProjectPage/) was accepted at CVPR 2025.
- **2024.12** We released [DreamOmni](https://zj-binxia.github.io/DreamOmni-ProjectPage/), a unified image generation and editing model.
- **2024.11** [DiffI2I](https://arxiv.org/pdf/2308.13767) was accepted by TPAMI.
- **2024.07** [LLMGA](https://github.com/dvlab-research/LLMGA) was selected for an oral presentation at ECCV 2024.
- **2023.11** We released [LLMGA](https://github.com/dvlab-research/LLMGA), a multimodal large language model for image generation.
- **2023.10** We released [DiffI2I](https://arxiv.org/pdf/2308.13767).
- **2023.09** One paper was accepted at NeurIPS 2023 (Spotlight).
- **2023.07** One paper was accepted at ICCV 2023.
- **2023.06** One paper was accepted by TIP.
- **2023.02** One paper was accepted at CVPR 2023.
- **2023.01** Two papers were accepted at ICLR 2023.
- **2021.12** Two papers were accepted at AAAI 2022.

</details>

<span class='anchor' id='-publications'></span>

# Publications

[More papers from 2025–2026](#more-papers) · [Google Scholar](https://scholar.google.com/citations?user=rh2fID8AAAAJ&sortby=pubdate)

{% include recent-papers.html %}

## Earlier work

<!-- DiffI2I -->
<div class='paper-box'><div class='paper-box-image'><div><div class="badge">TPAMI 2025</div><img src='images/diffi2i-arxiv2023.png' alt="sym" width="70%"></div></div>
<div class='paper-box-text' markdown="1">

[DiffI2I: Efficient Diffusion Model for Image-to-Image Translation](https://arxiv.org/pdf/2308.13767)

**Bin Xia**, Yulun Zhang, Shiyin Wang, Yitong Wang, Xinglong Wu, Yapeng Tian, Wenming Yang, Radu Timofte, Luc Van Gool

[**[Paper]**](https://arxiv.org/pdf/2308.13767)&nbsp;
[**[Code]**](https://github.com/Zj-BinXia/DiffIR)
<!-- - Lorem ipsum dolor sit amet, consectetur adipiscing elit. Vivamus ornare aliquet ipsum, ac tempus justo dapibus sit amet.  -->
</div>
</div>

<!-- LLMGA -->
<div class='paper-box'><div class='paper-box-image'><div><div class="badge">ECCV2024 Oral</div><img src='images/llmga-arxiv2023.png' alt="sym" width="70%"></div></div>
<div class='paper-box-text' markdown="1">

[LLMGA: Multimodal Large Language Model based Generation Assistant](https://arxiv.org/pdf/2311.16500)

**Bin Xia**,  Shiyin Wang, Yingfan Tao, Yitong Wang, Jiaya Jia

[**[Paper]**](https://arxiv.org/pdf/2311.16500)&nbsp;
[**[Code]**](https://github.com/dvlab-research/LLMGA)
<!-- - Lorem ipsum dolor sit amet, consectetur adipiscing elit. Vivamus ornare aliquet ipsum, ac tempus justo dapibus sit amet.  -->
</div>
</div>


<!-- Hi-Diff -->
<div class='paper-box'><div class='paper-box-image'><div><div class="badge">NeurIPS2023</div><img src='images/hidiff-nips2023.png' alt="sym" width="70%"></div></div>
<div class='paper-box-text' markdown="1">

[Hierarchical Integration Diffusion Model for Realistic Image Deblurring](https://arxiv.org/pdf/2305.12966.pdf)

Zheng Chen, Yulun Zhang, Ding Liu, **Bin Xia**, Jinjin Gu, Linghe Kong, and Xin Yuan

[**[Paper]**](https://arxiv.org/pdf/2305.12966.pdf)&nbsp;
[**[Code]**](https://github.com/zhengchen1999/HI-Diff)
<!-- - Lorem ipsum dolor sit amet, consectetur adipiscing elit. Vivamus ornare aliquet ipsum, ac tempus justo dapibus sit amet.  -->
</div>
</div>


<!-- DiffIR -->
<div class='paper-box'><div class='paper-box-image'><div><div class="badge">ICCV2023</div><img src='images/diffir-iccv2023.png' alt="sym" width="70%"></div></div>
<div class='paper-box-text' markdown="1">

[DiffIR: Efficient diffusion model for image restoration](https://arxiv.org/pdf/2303.09472.pdf)

**Bin Xia**, Yulun Zhang, Shiyin Wang, Yitong Wang, Xinglong Wu, Yapeng Tian, Wenming Yang, Luc Van Gool

[**[Paper]**](https://arxiv.org/pdf/2303.09472.pdf)&nbsp;
[**[Code]**](https://github.com/Zj-BinXia/DiffIR)
<!-- - Lorem ipsum dolor sit amet, consectetur adipiscing elit. Vivamus ornare aliquet ipsum, ac tempus justo dapibus sit amet.  -->
</div>
</div>



<!-- SSL -->
<div class='paper-box'><div class='paper-box-image'><div><div class="badge">CVPR2023</div><img src='images/ssl-cvpr2023.png' alt="sym" width="70%"></div></div>
<div class='paper-box-text' markdown="1">

[Structured Sparsity Learning for Efficient Video Super-Resolution](https://arxiv.org/pdf/2206.07687.pdf)

**Bin Xia**, Jingwen He, Yulun Zhang, Yitong Wang, Yapeng Tian, Wenming Yang, Luc Van Gool

[**[Paper]**](https://arxiv.org/pdf/2206.07687.pdf)&nbsp;
[**[Code]**](https://github.com/Zj-BinXia/SSL)
<!-- - Lorem ipsum dolor sit amet, consectetur adipiscing elit. Vivamus ornare aliquet ipsum, ac tempus justo dapibus sit amet.  -->
</div>
</div>

<!-- BBCU -->
<div class='paper-box'><div class='paper-box-image'><div><div class="badge">ICLR2023</div><img src='images/bbcu-iclr2023.png' alt="sym" width="70%"></div></div>
<div class='paper-box-text' markdown="1">

[Basic Binary Convolution Unit for Binarized Image Restoration Network](https://arxiv.org/pdf/2210.00405.pdf)

**Bin Xia**, Yulun Zhang, Yitong Wang, Yapeng Tian, Wenming Yang, Radu Timofte, Luc Van Gool

[**[Paper]**](https://arxiv.org/pdf/2210.00405.pdf)&nbsp;
[**[Code]**](https://github.com/Zj-BinXia/BBCU)
<!-- - Lorem ipsum dolor sit amet, consectetur adipiscing elit. Vivamus ornare aliquet ipsum, ac tempus justo dapibus sit amet.  -->
</div>
</div>

<!-- KDSR -->
<div class='paper-box'><div class='paper-box-image'><div><div class="badge">ICLR2023</div><img src='images/kdsr-iclr2023.png' alt="sym" width="70%"></div></div>
<div class='paper-box-text' markdown="1">

[Knowledge Distillation based Degradation Estimation for Blind Super-Resolution](https://arxiv.org/pdf/2211.16928.pdf)

**Bin Xia**, Yulun Zhang, Yitong Wang, Yapeng Tian, Wenming Yang, Radu Timofte, Luc Van Gool

[**[Paper]**](https://arxiv.org/pdf/2211.16928.pdf)&nbsp;
[**[Code]**](https://github.com/Zj-BinXia/KDSR)
<!-- - Lorem ipsum dolor sit amet, consectetur adipiscing elit. Vivamus ornare aliquet ipsum, ac tempus justo dapibus sit amet.  -->
</div>
</div>



<!-- MRDA -->
<div class='paper-box'><div class='paper-box-image'><div><div class="badge">TIP2022</div><img src='images/MRDA-tip2022.png' alt="sym" width="70%"></div></div>
<div class='paper-box-text' markdown="1">

[Meta-learning based degradation representation for blind super-resolution](https://arxiv.org/pdf/2207.13963.pdf)

**Bin Xia**, Yapeng Tian, Yulun Zhang, Yucheng Hang, Wenming Yang, Qingmin Liao

[**[Paper]**](https://arxiv.org/pdf/2207.13963.pdf)&nbsp;
[**[Code]**](https://github.com/Zj-BinXia/MRDA)
<!-- - Lorem ipsum dolor sit amet, consectetur adipiscing elit. Vivamus ornare aliquet ipsum, ac tempus justo dapibus sit amet.  -->
</div>
</div>

<!-- AMSA -->
<div class='paper-box'><div class='paper-box-image'><div><div class="badge">AAAI2022</div><img src='images/amsa-aaai2022.png' alt="sym" width="70%"></div></div>
<div class='paper-box-text' markdown="1">

[Coarse-to-Fine Embedded PatchMatch and Multi-Scale Dynamic Aggregation for Reference-based Super-Resolution](https://arxiv.org/abs/2201.04358)

**Bin Xia**, Yucheng Hang, Yapeng Tian, Wenming Yang, Qingmin Liao, Jie Zhou

[**[Paper]**](https://arxiv.org/abs/2201.04358)&nbsp;
[**[Code]**](https://github.com/Zj-BinXia/AMSA)
<!-- - Lorem ipsum dolor sit amet, consectetur adipiscing elit. Vivamus ornare aliquet ipsum, ac tempus justo dapibus sit amet.  -->
</div>
</div>

<!-- ENLCA -->
<div class='paper-box'><div class='paper-box-image'><div><div class="badge">AAAI2022</div><img src='images/enlca-aaai2022.png' alt="sym" width="70%"></div></div>
<div class='paper-box-text' markdown="1">

[Efficient Non-Local Contrastive Attention for Image Super-Resolution](https://arxiv.org/pdf/2201.03794)

**Bin Xia**, Yucheng Hang, Yapeng Tian, Wenming Yang, Qingmin Liao, Jie Zhou

[**[Paper]**](https://arxiv.org/pdf/2201.03794.pdf)&nbsp;
[**[Code]**](https://github.com/Zj-BinXia/ENLCA)
<!-- - Lorem ipsum dolor sit amet, consectetur adipiscing elit. Vivamus ornare aliquet ipsum, ac tempus justo dapibus sit amet.  -->
</div>
</div>

<span class='anchor' id='-honors-and-awards'></span>

# Honors and Awards
- **2023.07**,  Excellent Graduate of Tsinghua University
- **2023.07**,  Excellent Master Thesis Award, Tsinghua University
- **2023.05**,  Outstanding Reviewer Award at CVPR
- **2023.05**,  First Prize in Internship Award of Tsinghua University
- **2022.10**,  National Scholarship, Tsinghua University
- **2020.07**,  Excellent Graduate of Xidian University
- **2018.10**,  National Scholarship, Xidian University

<span class='anchor' id='-services'></span>

# Services

**Area Chair**: [CVPR 2027](https://cvpr.thecvf.com/Conferences/2027)

**Conference Reviewer**: CVPR, ICLR, ICCV, NeurIPS, AAAI, WACV

**Journal Reviewer**: TIP, IJCV, TNNLS, TMM, TCSVT




