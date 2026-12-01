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

I am now a master's student at School of Artificial Intelligence, Nanjing University, and a member of [NJU NLP Group](https://nlp.nju.edu.cn/index.html). Before that, I received my B.Eng. degree from Huazhong University of Science and Technology in 2024.

My research interests include **multimodal large language models** and **visual agents**.

# 🔥 News

- *2026.12*: [OpenVisTool](https://arxiv.org/abs/2608.08557) was accepted to **AAAI 2027**.
- *2026.08*: [MultiModal Code-Switching](https://arxiv.org/abs/2608.11167) was accepted to **EMNLP 2026 Main**.
- *2026.08*: Released [OpenVisTool](https://arxiv.org/abs/2608.08557), an open framework for synthesizing instructive visual tool-use trajectories.
- *2026.05*: [GePBench](https://arxiv.org/abs/2412.21036) was accepted to **ICML 2026**.

# 📑 Publications

<div class="paper-box">
  <div class="paper-box-image">
    <img src="/images/paper-openvistool.png" alt="OpenVisTool overview" loading="lazy" style="width: 100%; height: auto;">
  </div>
  <div class="paper-box-text" markdown="1">

### OpenVisTool: An Open Recipe for Synthesizing Instructive Visual Tool-Use Trajectories

**Changhao Xiang\***, Shilin Zhang\*, Zheng Ma, Kanzhi Cheng, Ruize Ma, Yi Feng, Jianbing Zhang, Zhi Wang, Zhen Wu, Xinyu Dai, Lewei Lu

*AAAI 2027*

[[Paper]](https://arxiv.org/abs/2608.08557) [[Code]](https://github.com/Changhao-Xiang/OpenVisTool)

  </div>
</div>

<div class="paper-box">
  <div class="paper-box-image">
    <img src="/images/paper-mmcs.png" alt="MultiModal Code-Switching overview" loading="lazy" style="width: 100%; height: auto;">
  </div>
  <div class="paper-box-text" markdown="1">

### MultiModal Code-Switching: Interleaving Visual Objects into Language for Explicit Object-Level Alignment

**Changhao Xiang**, Shangyu Xing, Zhen Wu, Jianbing Zhang, Xinyu Dai

*EMNLP 2026 Main*

[[Paper]](https://arxiv.org/abs/2608.11167) [[Code]](https://github.com/Changhao-Xiang/MM-CodeSwitch)

  </div>
</div>

<div class="paper-box">
  <div class="paper-box-image">
    <img src="/images/paper-gepbench.png" alt="GePBench construction pipeline" loading="lazy" style="width: 100%; height: auto;">
  </div>
  <div class="paper-box-text" markdown="1">

### GePBench: Evaluating Fundamental Geometric Perception for Multimodal Large Language Models

Shangyu Xing\*, **Changhao Xiang\***, Yuteng Han, Yifan Yue, Zhen Wu, Xinyu Liu, Zhangtai Wu, Fei Zhao, Xinyu Dai

*ICML 2026*

[[Paper]](https://arxiv.org/abs/2412.21036) [[Code]](https://github.com/Changhao-Xiang/GePBench)

  </div>
</div>

# 📖 Education

- *2024.09 - Present*, M.S. at School of Artificial Intelligence, Nanjing University.
- *2020.09 - 2024.06*, B.E. at School of Artificial Intelligence and Automation, Huazhong University of Science and Technology.

# 💻 Internships

- *2026.06 - Present*, **ByteDance**.
- *2025.11 - 2026.05*, **SenseTime Research**.
