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

<div id="top" align="center">
  
<p align="center">
  <img src="../assets/teaser.png">
</p>

</div>

> A glimpse of Hermosa Beach, Los Angeles, California, where [La La Land](https://en.wikipedia.org/wiki/La_La_Land) was filmed.


Hi, I am a Research Scientist at the Shanghai Artificial Intelligence Laboratory, leading research on **dexterous manipulation and generative models**, advised by Prof. [Weinan Zhang](https://wnzhang.net/) and Prof. [Chunhua Shen](https://cshen.github.io/).
<a href="https://github.com/zhouyunsong/zhouyunsong.github.io/blob/main/docs/resume.pdf">
  <img src="https://img.shields.io/badge/📄%20Resume-white">
</a>


I received my Ph.D. in Computer Science from Shanghai Jiao Tong University in 2025, supervised by Prof. [Minyi Guo](https://cs.sjtu.edu.cn/~guo-my/) and Prof. [Hongzi Zhu](https://lion.sjtu.edu.cn/member/memberDetail?id=12).
Besides, I was a student in the Wu WenjunAI Honours Class (吴文俊班), advised by Prof. [Cewu Lu](https://www.mvig.org/).
I have also gained international and industrial research experience. I conducted research at UCLA under the supervision of Prof. [Bolei Zhou](https://boleizhou.github.io/), and previously worked as a research intern at OpenDriveLab, advised by Prof. [Hongyang Li](https://lihongyang.info), where I was involved in autonomous driving–related research.



My research interests include ***Robotics (Dextrous Manipulation), Gen AI, and Embodied AI***. <a href='https://scholar.google.com/citations?user=bTsmnwcAAAAJ'><img src="https://img.shields.io/endpoint?logo=Google%20Scholar&url=https%3A%2F%2Fraw.githubusercontent.com%2Fzhouyunsong%2Fzhouyunsong.github.io%2Fgoogle-scholar-stats%2Fgs_data_shieldsio.json&labelColor=f6f6f6&color=9cf&style=flat&label=citations"></a>


# 🔥 News
- *2026.12*: &nbsp;🎉 Four of our papers were accepted at **ICLR 2027** — [**EgoExplorer**](https://sage-physicalai.github.io/egoexplorer.github.io/), [**From Parts to Sim**](https://openreview.net/forum?id=DmH3HpzlV6), [**InternW0-Δ**](https://sage-physicalai.github.io/InternW0-Delta/), and [**R²-WAM**](https://kaipengfang.github.io/r2-wam/).
- *2026.10*: &nbsp;🏆 Our paper [**Modular Representation Steering for Multi-Attribute LLM Alignment**](https://aclanthology.org/2026.emnlp-main.1469/) was nominated to the <strong class="paper-award">Best Paper Committee</strong> and received the <strong class="paper-award">SAC Highlight Award</strong> at EMNLP 2026
- *2026.10*: &nbsp;🔥 [**EgoExplorer**](https://sage-physicalai.github.io/egoexplorer.github.io/) released [![](https://img.shields.io/github/stars/Sage-PhysicalAI/EgoExplorer?style=social&label=Code+Stars)](https://github.com/Sage-PhysicalAI/EgoExplorer)
- *2026.09*: &nbsp;🎉 Serve as an Area Chair for ICLR 2027 and ICML 2027
- *2026.06*: &nbsp;💻 Host the CVPR2026 workshop on [**From Lab Demos to Daily Tasks: Embodied Intelligence in the Wild**](https://opendrivelab.com/cvpr2026/workshop)
- *2026.04*: &nbsp;🔥 [**SIM1**](https://github.com/Sage-PhysicalAI/SIM1) released [![](https://img.shields.io/github/stars/Sage-PhysicalAI/SIM1?style=social&label=Code+Stars)](https://github.com/Sage-PhysicalAI/SIM1)
- *2026.01*: &nbsp;🔥 [**InternVLA-A1**](https://github.com/Sage-PhysicalAI/SageVLA-A-series) released [![](https://img.shields.io/github/stars/Sage-PhysicalAI/SageVLA-A-series?style=social&label=Code+Stars)](https://github.com/Sage-PhysicalAI/SageVLA-A-series)
- *2024.12*: &nbsp;🔥 [**SimGen**](https://metadriverse.github.io/simgen) released [![](https://img.shields.io/github/stars/MetaDriverse/SimGen?style=social&label=Code+Stars)](https://github.com/MetaDriverse/SimGen)
- *2024.06*: &nbsp;💻 Host the CVPR2024 workshop on [**Autonomous Grand Challenge**](https://opendrivelab.com/challenge2024/)
- *2024.03*: &nbsp;🔥 [**ELM**](https://github.com/OpenDriveLab/ELM) released [![](https://img.shields.io/github/stars/OpenDriveLab/ELM?style=social&label=Code+Stars)](https://github.com/OPenDriveLab/ELM)
- *2024.01*: &nbsp;🎉 Become a visiting scholar at the University of California, Los Angeles, go bruins!
- *2023.06*: &nbsp;💻 Host the CVPR2023 workshop on [**E2EAD**](https://opendrivelab.com/e2ead/cvpr23.html)





<!---
### Mobile Agent Perception@SenseTime

*2020.03 - 2020.12*, Supervisor: Prof. [Hongyang Li](https://lihongyang.info), Prof Jianping Shi.

- **Monocular 3D Vision** 
--->

<span id="-publications" class="anchor"></span>

# Selected Papers

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">Preprint 2026</div><img src='../assets/teaser_sage_dexman.gif' loading="lazy" decoding="async" alt="Dexterous manipulation with point flow and hand topology" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

Sage-DexMan: Grounding Dexterous World Action Models in Physical Representations \\
Chaojian Shi<sup>&#42;</sup>, Xulan Qiu<sup>&#42;</sup>, Hangxu Liu, Kaipeng Fang, Xuekun Jiang, Jinghao Yan, Jiafei Cao, Zhaoyang Lyu, Jiarong Xu<sup>†</sup>, <strong>Yunsong Zhou<sup>†</sup></strong> \\
<a href="https://arxiv.org/abs/2612.24998"><img src="https://img.shields.io/badge/arXiv-white" alt="arXiv"></a>
<a href="https://sage-physicalai.github.io/sage-dexman.github.io/"><img src="https://img.shields.io/badge/Project-white" alt="Project"></a>
<a href="https://github.com/Sage-PhysicalAI/Sage-DexMan"><img src="https://img.shields.io/badge/Code-white" alt="Code"></a>

</div>
</div>

<div class='paper-box'><div class='paper-box-image survey-stack'><div><div class="badge">Preprint 2026</div><img src='../assets/teaser_dexsurvey.gif' loading="lazy" decoding="async" alt="Three layers of dexterous manipulation: task decisions, motion generation and contact execution" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

Hierarchical Policy Learning for Dexterous Manipulation: Status and Future

<details class="paper-authors">
  <summary><span class="author-preview"><strong>Yunsong Zhou<sup>&#42;</sup></strong>, Kailin Li<sup>&#42;</sup>, Xiaosong Jia, …, Weinan Zhang<sup>†</sup></span><span class="author-count">27 authors</span></summary>
  <strong>Yunsong Zhou<sup>&#42;</sup></strong>, Kailin Li<sup>&#42;</sup>, Xiaosong Jia, Xuekun Jiang, Hangxu Liu, Chaojian Shi, Kaipeng Fang, Jinchuan Shi, Kaifeng Zhang, Yunzhe Pan, Guanqi He, Xinyu Chen, Letian Wang, Jianyu Chen, Lixin Xu, Hongyang Li, Dong Wang, Lue Fan, Lixin Yang, Hongzi Zhu, Minyi Guo, Cewu Lu, Junchi Yan, Yugang Jiang, Zhaoxiang Zhang, Bin Zhao<sup>†</sup>, Weinan Zhang<sup>†</sup>
</details>

<a href="https://arxiv.org/abs/2612.24999"><img src="https://img.shields.io/badge/arXiv-white" alt="arXiv"></a>
<a href="https://sage-physicalai.github.io/dexmanip_survey.github.io/"><img src="https://img.shields.io/badge/Project-white" alt="Project"></a>

</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">ICLR 2027</div><img src='../assets/teaser_egoexplorer.gif' loading="lazy" decoding="async" alt="EgoExplorer captures human movement and touch" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

EgoExplorer: A Vision-Motion-Touch Observatory for Human Loco-Manipulation In Situ

<details class="paper-authors">
  <summary><span class="author-preview"><strong>Yunsong Zhou<sup>&#42;†</sup></strong>, Xuekun Jiang<sup>&#42;</sup>, Haiqi Shen<sup>&#42;</sup>, …, Weinan Zhang<sup>†</sup></span><span class="author-count">14 authors</span></summary>
  <strong>Yunsong Zhou<sup>&#42;†</sup></strong>, Xuekun Jiang<sup>&#42;</sup>, Haiqi Shen<sup>&#42;</sup>, Hangxu Liu, Chaojian Shi, Yujie Liu, Jingyuan Li, Haoran Yang, Jiafei Cao, Dongzhan Zhou, Dong Wang, Yao Mu, Chunhua Shen, Weinan Zhang<sup>†</sup>
</details>

<a href="https://arxiv.org/abs/2610.18872"><img src="https://img.shields.io/badge/arXiv-white"></a>
<a href="https://sage-physicalai.github.io/egoexplorer.github.io/"><img src="https://img.shields.io/badge/Project-white"></a>
<a href="https://github.com/Sage-PhysicalAI/EgoExplorer"><img src="https://img.shields.io/badge/Code-white"></a>
<a href="https://huggingface.co/datasets/InternRobotics/EgoExplorer"><img src="https://img.shields.io/badge/Dataset-blue"></a>

</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">ICLR 2027</div><img src='../assets/teaser_internw0_delta.gif' loading="lazy" decoding="async" alt="InternW0-Δ robot manipulation demonstrations" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

InternW0-Δ: An Embodied World Model Bridging Predictive Dynamics and Actions

<details class="paper-authors">
  <summary><span class="author-preview">Xingyu Miao, Zizun Li, Baole Fang, …, <strong>Yunsong Zhou</strong>, …, Chunhua Shen</span><span class="author-count">48 authors</span></summary>
  Xingyu Miao, Zizun Li, Baole Fang, Kaiwen Song, Tenghui Wang, Hanxue Zhang, Yating Wang, Xudong Li, Yuping He, Xueyuan Wei, Chao Gao, Xijie Yang, Yingxiang Xu, Kerui Ren, Wenqi Guo, Jianjun Zhou, Xinzhe Wang, Weiguang Zhao, Ni Yang, Zetao Cai, Yufei Xue, Hengjie Li, Zeyu He, Yuanzhen Zhou, Rong Fu, Jianyang Zhang, Siwei Cui, Fuxian Huang, <strong>Yunsong Zhou</strong>, Xing Gao, Yifei Yao, Qiaojun Yu, Kailin Li, Ming Zhou, Mu Huang, Xinyue Li, Wenze Cui, Bingqi Jiang, Xueyue Zhu, Junting Dong, Haoyu Guo, Tao Lu, Mulin Yu, Bowen Zhou, Bin Zhao, Tianfan Xue, Weinan Zhang, Chunhua Shen
</details>

<a href="https://arxiv.org/abs/2609.31394"><img src="https://img.shields.io/badge/arXiv-white"></a>
<a href="https://sage-physicalai.github.io/InternW0-Delta/"><img src="https://img.shields.io/badge/Project-white"></a>
<a href="https://github.com/Sage-PhysicalAI/InternW0-Delta"><img src="https://img.shields.io/badge/Code-white" alt="Code"></a>

</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">ICLR 2027</div><img src='../assets/teaser_r2wam.gif' loading="lazy" decoding="async" alt="R²-WAM retains earlier manipulation skills" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

R²-WAM: Data-Free Continual Learning for World Action Model with Rectified Generative Replay \\
Kaipeng Fang, Hangxu Liu, Chaojian Shi, **Yunsong Zhou<sup>†</sup>**, Hongzi Zhu, Minyi Guo, Jingkuan Song, Lianli Gao<sup>†</sup> \\
<a href="https://arxiv.org/abs/2610.18038"><img src="https://img.shields.io/badge/arXiv-white"></a>
<a href="https://kaipengfang.github.io/r2-wam/"><img src="https://img.shields.io/badge/Project-white"></a>

</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">Preprint 2026</div><img src='../assets/teaser_bapl.gif' loading="lazy" decoding="async" alt="Policy handoff boundaries and real robot manipulation" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

BAPL: Boundary-Aware Policy Learning for Agent-Orchestrated Robot Manipulation \\
Kaipeng Fang<sup>&#42;</sup>, Yuhao Wang<sup>&#42;</sup>, Ji Zhang, <strong>Yunsong Zhou<sup>†</sup></strong>, Jingkuan Song, Lianli Gao<sup>†</sup> \\
<a href="https://arxiv.org/abs/2611.32238"><img src="https://img.shields.io/badge/arXiv-white" alt="arXiv"></a>
<a href="https://kaipengfang.github.io/bapl-agentic-manip/"><img src="https://img.shields.io/badge/Project-white" alt="Project"></a>

</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">Preprint 2026</div><img src='../assets/teaser_sagevla_a2.gif' loading="lazy" decoding="async" alt="SageVLA-A2 follows instructions across robot tasks" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

SageVLA-A2: Zero-Shot Instruction Following with Unified Autoregressive Reasoning

<details class="paper-authors">
  <summary><span class="author-preview">Haoxiang Ma, Jiahao Jiang, Liqun He, …, <strong>Yunsong Zhou</strong>, …, Weinan Zhang</span><span class="author-count">24 authors</span></summary>
  Haoxiang Ma, Jiahao Jiang, Liqun He, Xiaoxu Xu, Yuxiang Zhou, Ziyan He, Jiafei Cao, Jiaqi Peng, Hangxu Liu, Guosheng Li, Zhaxizhuoma, Hongtao Zhang, Yili Tang, <strong>Yunsong Zhou</strong>, Yang Tian, Junhao Cai, Yangkun Zhu, Yuan Gao, Xing Gao, Dongzhan Zhou, Ming Zhou, Chunhua Shen, Yao Mu, Weinan Zhang
</details>

<a href="https://arxiv.org/abs/2612.06090"><img src="https://img.shields.io/badge/arXiv-white" alt="arXiv"></a>
<a href="https://sage-physicalai.github.io/sagevla-a2/"><img src="https://img.shields.io/badge/Project-white" alt="Project"></a>
<a href="https://github.com/Sage-PhysicalAI/SageVLA-A-series"><img src="https://img.shields.io/badge/Code-white" alt="Code"></a>

</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">EMNLP 2026</div><img src='../assets/teaser_polar.png' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

Modular Representation Steering for Multi-Attribute LLM Alignment \\
Chaojian Shi, Renhong Huang, Xulan Qiu, Jiawei Zhou, **Yunsong Zhou** \\
<strong class="paper-award">SAC Highlight Award · Best Paper Committee Nominee</strong> \\
<a href="https://aclanthology.org/2026.emnlp-main.1469/"><img src="https://img.shields.io/badge/Paper-white"></a>
<a href="https://aclanthology.org/2026.emnlp-main.1469.pdf"><img src="https://img.shields.io/badge/PDF-white"></a>

</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">ECCV 2026</div><img src='../assets/teaser_sim1.gif' loading="lazy" decoding="async" alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

SIM1: Physics-Aligned Simulator as Zero-Shot Data Scaler in Deformable Worlds

<details class="paper-authors">
  <summary><span class="author-preview"><strong>Yunsong Zhou<sup>&#42;†</sup></strong>, Hangxu Liu<sup>&#42;</sup>, Xuekun Jiang<sup>&#42;</sup>, …, Jiangmiao Pang<sup>†</sup></span><span class="author-count">15 authors</span></summary>
  <strong>Yunsong Zhou<sup>&#42;†</sup></strong>, Hangxu Liu<sup>&#42;</sup>, Xuekun Jiang<sup>&#42;</sup>, Xing Shen<sup>&#42;</sup>, Yuanzhen Zhou, Hui Wang, Baole Fang, Yang Tian, Mulin Yu, Qiaojun Yu, Li Ma, Hengjie Li, Hanqing Wang, Jia Zeng, Jiangmiao Pang<sup>†</sup>
</details>

<a href="https://arxiv.org/abs/2604.08544"><img src="https://img.shields.io/badge/arXiv-white"></a>
<a href="https://sage-physicalai.github.io/sim1.github.io/"><img src="https://img.shields.io/badge/Project-white"></a>

</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">CVPR 2026</div><img src='../assets/teaser_forcevla2.gif' loading="lazy" decoding="async" alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

ForceVLA2: Unleashing Hybrid Force-Position Control with Force Awareness for Contact-Rich Manipulation

<details class="paper-authors">
  <summary><span class="author-preview">Yang Li, Hongru Jiang, Junjie Xia, …, <strong>Yunsong Zhou<sup>†</sup></strong>, …, Jiangmiao Pang</span><span class="author-count">13 authors</span></summary>
  Yang Li, Hongru Jiang, Junjie Xia, Hongquan Zhang, Jinda Du, <strong>Yunsong Zhou<sup>†</sup></strong>, Jia Zeng<sup>†</sup>, Ce Hao, Jieji Ren, Qiaojun Yu<sup>†</sup>, Cewu Lu<sup>†</sup>, Yu Qiao, Jiangmiao Pang
</details>

<a href="https://arxiv.org/pdf/2603.15169"><img src="https://img.shields.io/badge/arXiv-white"></a>
<a href="https://sites.google.com/view/force-vla2/home"><img src="https://img.shields.io/badge/Project-white"></a>

</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">Tech Report</div><img src='../assets/teaser_InternVLA-A1.gif' loading="lazy" decoding="async" alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

InternVLA-A1: Unifying Understanding, Generation and Action for Robotic Manipulation

<details class="paper-authors">
  <summary><span class="author-preview">Junhao Cai, Zetao Cai, Jiafei Cao, …, <strong>Yunsong Zhou</strong>, …, Yuchen Zhu</span><span class="author-count">42 authors</span></summary>
  Junhao Cai, Zetao Cai, Jiafei Cao, Yilun Chen, Zeyu He, Lei Jiang, Hang Li, Hengjie Li, Yang Li, Yufei Liu, Yanan Lu, Qi Lv, Haoxiang Ma, Jiangmiao Pang, Yu Qiao, Zherui Qiu, Yanqing Shen, Xu Shi, Yang Tian, Bolun Wang, Hanqing Wang, Jiaheng Wang, Tai Wang, Xueyuan Wei, Chao Wu, Yiman Xie, Boyang Xing, Yuqiang Yang, Yuyin Yang, Qiaojun Yu, Feng Yuan, Jia Zeng, Jingjing Zhang, Shenghan Zhang, Shi Zhang, Zhuoma Zhaxi, Bowen Zhou, Yuanzhen Zhou, <strong>Yunsong Zhou</strong>, Hongrui Zhu, Yangkun Zhu, Yuchen Zhu
</details>

<a href="https://arxiv.org/abs/2601.02456"><img src="https://img.shields.io/badge/arXiv-white"></a>
<a href="https://sage-physicalai.github.io/internvla-a1.github.io/"><img src="https://img.shields.io/badge/Project-white"></a>

</div>
</div>

<details class="paper-group other-papers" markdown="1">
<summary>Other Papers</summary>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">ICLR 2027</div><img src='../assets/teaser_from_parts_to_sim.gif' loading="lazy" decoding="async" alt="Fifteen input objects and their generated articulated assets" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

From Parts to Sim: Bottom-Up Autoregressive Generation of Sim-Ready 3D Assets

<details class="paper-authors">
  <summary><span class="author-preview">Xinyu Lian<sup>&#42;</sup>, Jian Mao<sup>&#42;</sup>, Wanshui Gan, …, <strong>Yunsong Zhou</strong>, …, Zhaoyang Lyu</span><span class="author-count">14 authors</span></summary>
  Xinyu Lian<sup>&#42;</sup>, Jian Mao<sup>&#42;</sup>, Wanshui Gan, Jinghao Yan, Kaixu Chen, Manwen Liao, Weipeng Zhong, Qiao Yu, <strong>Yunsong Zhou</strong>, Jiafei Cao, Chunhua Shen, Guang Chen, Bo Dai, Zhaoyang Lyu
</details>

<a href="https://openreview.net/forum?id=DmH3HpzlV6"><img src="https://img.shields.io/badge/OpenReview-white" alt="OpenReview"></a>

</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">Preprint 2026</div><img src='../assets/teaser_labbench.gif' loading="lazy" decoding="async" alt="Bimanual wet-lab tasks from SAGE-LabBench" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

SAGE-LabBench: A Hierarchical Benchmark for Bimanual Manipulation in Scientific Laboratory Workflows

<details class="paper-authors">
  <summary><span class="author-preview">Hongtao Zhang, Yili Tang, Jiarui Li, …, <strong>Yunsong Zhou</strong>, …, Bin Zhao</span><span class="author-count">30 authors</span></summary>
  Hongtao Zhang, Yili Tang, Jiarui Li, Zhangrui Zhao, Qing Hu, Yuan Gao, Haoxiang Ma, Haotong Luan, Chaojian Shi, Quanli Xuan, Jiankun Ren, Xinyi Ye, Jin Dai, <strong>Yunsong Zhou</strong>, Dongzhan Zhou, Dong Wang, Zhigang Wang, Xing Gao, Kailin Li, Yang Li, Zhaoyang Lyu, Xiaoxu Xu, Xinyu Zhan, Yuxiang Zhou, Liqun He, Ziyan He, Jiaqi Liu, Weinan Zhang, Jiafei Cao, Bin Zhao
</details>

<a href="https://arxiv.org/abs/2612.01851"><img src="https://img.shields.io/badge/arXiv-white" alt="arXiv"></a>

</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">Preprint 2026</div><img src='../assets/teaser_gauge.gif' loading="lazy" decoding="async" alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

GAUGE: A Measurement-Grounded Benchmark for Physical Fidelity in Simulation Engines and Video World Models

<details class="paper-authors">
  <summary><span class="author-preview">Shuai Wang, Yaxin Feng, Xuekun Jiang, …, <strong>Yunsong Zhou</strong>, …, Weinan Zhang</span><span class="author-count">15 authors</span></summary>
  Shuai Wang, Yaxin Feng, Xuekun Jiang, Shihan Tian, Ningyu Yan, Xing Shen, Chaoyang Lyu, Hui Wang, <strong>Yunsong Zhou</strong>, Hanqing Wang, Jiangmiao Pang, Yang Xiang, Xing Gao, Chunhua Shen, Weinan Zhang
</details>

<a href="https://arxiv.org/abs/2608.05948"><img src="https://img.shields.io/badge/arXiv-white"></a>
<a href="https://sage-physicalai.github.io/GAUGE/"><img src="https://img.shields.io/badge/Project-white"></a>
<a href="https://github.com/Sage-PhysicalAI/GAUGE"><img src="https://img.shields.io/badge/Code-white" alt="Code"></a>

</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">ICML 2026</div><img src='../assets/teaser_soma.gif' loading="lazy" decoding="async" alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

SoMA: A Real-to-Sim Neural Simulator for Robotic Soft-body Manipulation \\
Mu Huang, Hui Wang, Kerui Ren, Linning Xu, **Yunsong Zhou**, Mulin Yu, Bo Dai, Jiangmiao Pang \\
<a href="https://arxiv.org/pdf/2602.02402"><img src="https://img.shields.io/badge/arXiv-white"></a>
<a href="https://city-super.github.io/SoMA/"><img src="https://img.shields.io/badge/Project-white"></a>

</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">Preprint 2026</div><img src='../assets/teaser_physical_ai.gif' loading="lazy" decoding="async" alt="Physical AI concepts and system architecture" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

Physical AI: Concepts, Techniques, and Challenges

<details class="paper-authors">
  <summary><span class="author-preview">Weinan Zhang, Chunhua Shen, Tianfan Xue, …, <strong>Yunsong Zhou</strong>, …, Bowen Zhou</span><span class="author-count">52 authors</span></summary>
  Weinan Zhang, Chunhua Shen, Tianfan Xue, Bin Zhao, Bingqi Jiang, Zihan Guo, Zicai Cui, Yang Li, Ming Zhou, Xinyuan Chen, Lihe Ding, Xiao Chen, Yujin Wang, Shi Guo, Junting Dong, Tao Lu, Xing Shen, Haoyu Guo, Yao Mu, Haiyong Yu, Haoxiang Ma, Fuxian Huang, Qiaojun Yu, <strong>Yunsong Zhou</strong>, Kailin Li, Zirui Wang, Yufei Xue, Weishuai Zeng, Tao Huang, Zhigang Wang, Junli Liu, Pengyuan Wu, Pingrui Zhang, Haotian Wang, Dongzhan Zhou, Jiafei Cao, Feng Yuan, Xinyi Ye, Quanli Xuan, Mulin Yu, Shangding Gu, Kaiwen Song, Dong Wang, Jiarui Li, Kehui Liu, Zhongjie Jia, Dongjiang Li, Jiacheng Bao, Haoran Yang, Zhaoqing Chen, Yiming Sun, Bowen Zhou
</details>

<a href="https://arxiv.org/abs/2610.27045"><img src="https://img.shields.io/badge/arXiv-white" alt="arXiv"></a>

</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">Preprint 2026</div><img src='../assets/teaser_internlab.jpg' loading="lazy" decoding="async" alt="Closed-world automation and open-world scientific discovery" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

InternLab: A Governed Network of Physically Intelligent Autonomous Laboratories for Open-world Scientific Discovery

<details class="paper-authors">
  <summary><span class="author-preview">Yang Li, Ming Zhou, Dongzhan Zhou, …, <strong>Yunsong Zhou</strong>, …, Bowen Zhou</span><span class="author-count">54 authors</span></summary>
  Yang Li, Ming Zhou, Dongzhan Zhou, Ziyuan Ma, Hao Wang, Chenxi Zeng, Dong Wang, <strong>Yunsong Zhou</strong>, Qiaojun Yu, Bingqi Jiang, Zhe Cao, Zhengbang Zhu, Zihan Guo, Xinyao Li, Delin Feng, Xiqian Yu, Yang Tang, Jingyuan Li, Jiafei Cao, Zhigang Wang, Qi Zhang, Linna Yin, Xudong Xu, Zhaoyang Lv, Kailin Li, Miao Tao, Duo An, Tianqun Lang, Shuangjia Zheng, Luyi Tian, Xin Chen, Yanyan Xu, Yao Mu, Xiaokang Yang, Fengming Shi, Shiquan Wang, Cewu Lu, Rui Wang, Zhaosheng Wang, Maoqing Yao, Guijin Wang, Xueming Li, Shuyi Zhang, Hao Zhou, Yuan Shen, Jingjing Zhang, Xujun Fu, Jinyu Meng, Tianfan Xue, Bin Zhao, Chunhua Shen, Lei Bai, Weinan Zhang, Bowen Zhou
</details>

<a href="https://zenodo.org/records/21535807"><img src="https://img.shields.io/badge/Paper-white" alt="Paper"></a>

</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">ICCV 2025</div><img src='../assets/Nexus.gif' loading="lazy" decoding="async" alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

Decoupled Diffusion Sparks Adaptive Scene Generation \\
**Yunsong Zhou<sup>&#42;</sup>**, Naisheng Ye<sup>&#42;</sup>, William Ljungbergh, Tianyu Li, Jiazhi Yang, Zetong Yang, Hongzi Zhu, Christoffer Petersson, Hongyang Li \\
<a href="https://arxiv.org/abs/2504.10485"><img src="https://img.shields.io/badge/arXiv-white"></a>
<a href="https://opendrivelab.com/Nexus"><img src="https://img.shields.io/badge/Project-white"></a>

</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">NeurIPS 2024</div><img src='../assets/SimGen.gif' loading="lazy" decoding="async" alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

SimGen: Simulator-conditioned Driving Scene Generation \\
**Yunsong Zhou**, Michael Simon, Zhenghao Peng, Sicheng Mo, Hongzi Zhu, Minyi Guo, and Bolei Zhou \\
<a href="https://arxiv.org/abs/2406.09386"><img src="https://img.shields.io/badge/arXiv-white"></a>
<a href="https://metadriverse.github.io/simgen/"><img src="https://img.shields.io/badge/Project-white"></a>

</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">ECCV 2024</div><img src='../assets/ELM.gif' loading="lazy" decoding="async" alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

Embodied Understanding of Driving Scenarios \\
**Yunsong Zhou<sup>&#42;</sup>**, Linyan Huang<sup>&#42;</sup>, Qingwen Bu<sup>&#42;</sup>, Jia Zeng, Tianyu Li, Hang Qiu, Hongzi Zhu, Minyi Guo, Yu Qiao, and Hongyang Li \\
<a href="https://arxiv.org/abs/2403.04593"><img src="https://img.shields.io/badge/arXiv-white"></a>
<a href="https://opendrivelab.github.io/elm.github.io"><img src="https://img.shields.io/badge/Project-white"></a>
<a href="https://opendrivelab.com/challenge2024/"><img src="https://img.shields.io/badge/Challenge-blue"></a>

</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">TPAMI 2025</div><img src='../assets/GEM.png' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

Exploiting Grounding Depth Estimation for Mobile Monocular 3D Object Detection \\
**Yunsong Zhou**, Quan Liu, Hongzi Zhu, Yunzhe Li, Shan Chang, and Minyi Guo \\
<a href="https://ieeexplore.ieee.org/document/10842472"><img src="https://img.shields.io/badge/arXiv-white"></a>

</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">CVPR 2024</div><img src='../assets/EYOC.png' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

Extend Your Own Correspondences: Unsupervised Distant Point Cloud Registration by Progressive Distance Extension \\
Quan Liu, Hongzi Zhu, Zhenxi Wang, **Yunsong Zhou**, Shan Chang, and Minyi Guo \\
<a href="https://arxiv.org/abs/2403.03532"><img src="https://img.shields.io/badge/arXiv-white"></a>
<a href="https://github.com/liuQuan98/EYOC"><img src="https://img.shields.io/badge/Project-white"></a>

</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">ICCV 2023</div><img src='../assets/GCL.png' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

Density-invariant Features for Distant Point Cloud Registration \\
Quan Liu, Hongzi Zhu, **Yunsong Zhou**, Hongyang Li, Shan Chang, and Minyi Guo \\
<a href="https://arxiv.org/abs/2307.09788"><img src="https://img.shields.io/badge/arXiv-white"></a>
<a href="https://github.com/liuQuan98/GCL"><img src="https://img.shields.io/badge/Project-white"></a>

</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">IJCAI 2023</div><img src='../assets/APR.png' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

APR: Online Distant Point Cloud Registration Through Aggregated Point Cloud Reconstruction \\
Quan Liu, **Yunsong Zhou**, Hongzi Zhu, Shan Chang, and Minyi Guo \\
<a href="https://arxiv.org/abs/2305.02893"><img src="https://img.shields.io/badge/arXiv-white"></a>
<a href="https://github.com/liuQuan98/APR"><img src="https://img.shields.io/badge/Project-white"></a>

</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">CVPR 2023</div><img src='../assets/MonoATT.png' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

MonoATT: Online Monocular 3D Object Detection with Adaptive Token Transformer \\
**Yunsong Zhou**, Hongzi Zhu, Quan Liu, Shan Chang, and Minyi Guo \\
<a href="https://arxiv.org/abs/2303.13018"><img src="https://img.shields.io/badge/arXiv-white"></a>
<a href=""><img src="https://img.shields.io/badge/Project-white"></a>

</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">NeurIPS 2022</div><img src='../assets/MoGDE.png' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

MoGDE: Boosting Mobile Monocular 3D Object Detection with Ground Depth Estimation \\
**Yunsong Zhou**, Quan Liu, Hongzi Zhu, Yunzhe Li, Shan Chang, and Minyi Guo. **Spotlight.** \\
<a href="https://arxiv.org/abs/2303.13561"><img src="https://img.shields.io/badge/arXiv-white"></a>
<a href=""><img src="https://img.shields.io/badge/Project-white"></a>

</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">TPAMI 2021</div><img src='../assets/MonoEF_PAMI.png' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

MonoEF: Extrinsic Parameter Free Monocular 3D Object Detection \\
**Yunsong Zhou**, Yuan He, Hongzi Zhu, Cheng Wang, Hongyang Li, and Qinhong Jiang \\
<a href="https://ieeexplore.ieee.org/stamp/stamp.jsp?tp=&arnumber=9658214"><img src="https://img.shields.io/badge/arXiv-white"></a>
<a href="https://github.com/zhouyunsong/MonoEF"><img src="https://img.shields.io/badge/Project-white"></a>

</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">ICCV 2021</div><img src='../assets/TempNet.png' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

TempNet: Online Semantic Segmentation on Large-Scale Point Cloud Series \\
**Yunsong Zhou**, Hongzi Zhu, Chunqin Li, Tiankai Cui, Shan Chang, and Minyi Guo \\
<a href="https://openaccess.thecvf.com/content/ICCV2021/papers/Zhou_TempNet_Online_Semantic_Segmentation_on_Large-Scale_Point_Cloud_Series_ICCV_2021_paper.pdf"><img src="https://img.shields.io/badge/arXiv-white"></a>
<a href=""><img src="https://img.shields.io/badge/Project-white"></a>

</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">CVPR 2021</div><img src='../assets/MonoEF.png' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

Monocular 3D Object Detection: An Extrinsic Parameter Free Approach \\
**Yunsong Zhou**, Yuan He, Hongzi Zhu, Cheng Wang, Hongyang Li, and Qinhong Jiang \\
<a href="https://arxiv.org/abs/2106.15796"><img src="https://img.shields.io/badge/arXiv-white"></a>
<a href="https://github.com/zhouyunsong/MonoEF"><img src="https://img.shields.io/badge/Project-white"></a>

</div>
</div>

</details>

<details id="projects" class="paper-group" markdown="1">
<summary>Projects</summary>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">CVPR Challenge</div><img src='../assets/OpenScene.gif' loading="lazy" decoding="async" alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

OpenScene: The large-scale dataset used for the End-to-End Driving and Predictive World Model tracks for the CVPR 2024 Autonomous Grand Challenge. \\
<a href="https://github.com/OpenDriveLab/OpenScene"><img src="https://img.shields.io/badge/Project-white"></a>
<a href="https://opendrivelab.com/challenge2024/"><img src="https://img.shields.io/badge/Challenge-blue"></a>

</div>
</div>

</details>

<!-- # 📝 Publications 

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">CVPR 2016</div><img src="../assets/teaser.png" alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">
[Deep Residual Learning for Image Recognition](https://openaccess.thecvf.com/content_cvpr_2016/papers/He_Deep_Residual_Learning_CVPR_2016_paper.pdf)

**Kaiming He**, Xiangyu Zhang, Shaoqing Ren, Jian Sun

[**Project**](https://scholar.google.com/citations?view_op=view_citation&hl=zh-CN&user=DhtAFkwAAAAJ&citation_for_view=DhtAFkwAAAAJ:ALROH1vI_8AC) <strong><span class='show_paper_citations' data='DhtAFkwAAAAJ:ALROH1vI_8AC'></span></strong>
- Lorem ipsum dolor sit amet, consectetur adipiscing elit. Vivamus ornare aliquet ipsum, ac tempus justo dapibus sit amet. 
</div>
</div>

- [Lorem ipsum dolor sit amet, consectetur adipiscing elit. Vivamus ornare aliquet ipsum, ac tempus justo dapibus sit amet](https://github.com), A, B, C, **CVPR 2020** -->


# 📖 Educations
- *2020.09 - 2025.09*, Ph.D., Computer Science, SEIEE, Shanghai Jiao Tong University.
- *2024.01 - 2024.07*, Visiting Scholar, University of California, Los Angeles.
- *2016.09 - 2020.06*, Bachelor, Microelectronic Science and Technology, SEIEE, Shanghai Jiao Tong University.

# 💻 Research

### `InternRobotics | Shanghai AI Laboratory`

*2025.09 - (present)*, **Dexterous Manipulation for Embodied AI**. Supervisor: [Jiangmiao Pang](https://oceanpang.github.io/).

### `MetaDriverse | University of California, LA` 

*2024.01 - 2024.07*, **Video Diffusion Models and Driving Simulators**. Supervisor: [Bolei Zhou](https://boleizhou.github.io/).

### `OpenDriveLab | Shanghai AI Lab`

*2022.12 - 2025.06*, **End-to-end Autonomous Driving** and **Driving with Language**. Supervisor: [Hongyang Li](https://lihongyang.info).

### `LION | Shanghai Jiao Tong University`

*2020.09 - 2025.06*, **Perception in Autonomous Driving**. Supervisor: [Hongzi Zhu](https://lion.sjtu.edu.cn/member/memberDetail?id=12) and [Minyi Guo](https://cs.sjtu.edu.cn/~guo-my/).


<!-- # 🎖 Honors and Awards
- *2021.10* Lorem ipsum dolor sit amet, consectetur adipiscing elit. Vivamus ornare aliquet ipsum, ac tempus justo dapibus sit amet. 
- *2021.09* Lorem ipsum dolor sit amet, consectetur adipiscing elit. Vivamus ornare aliquet ipsum, ac tempus justo dapibus sit amet.  -->

# 💬 Invited Talks
- *2024.07* Invited by **SONY** to give a talk on `Generative Models in Autonomous Driving`
- *2023.08* Invited by [**Motional**](https://motional.com/) to give a talk on `End-to-end Autonomous Driving`

<p align="center"><sub>Updated on November 11, 2026</sub></p>
