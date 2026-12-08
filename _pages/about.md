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

# 👋 About Me

I received my B.Eng. degree in Data Science and Big Data Technology from **Nanjing University of Science and Technology (NJUST)** in June 2026 (GPA: 89.11/100, Top 5%). Currently, I am working as a Part-time Research Assistant at the **China-Singapore International Joint Research Institute (CSIJRI)** in Prof. Yang Liu's group, and conducting remote research on AI safety as an Independent Researcher supervised by [Dr. Xiaojun Jia](https://jiaxiaojunqaq.github.io/).

My research focuses on **AI Safety and Security**, with particular interests in:
- **LLM & MLLM Safety:** Adversarial robustness, jailbreak attacks and defenses, and visual/semantic reliability in multimodal large language models.
- **Autonomous Agent Security:** Indirect prompt injection (IPI) defenses, safety evaluation, and reliable multi-step tool execution.
- **Network & System Security:** Lightweight semantic packet-level intrusion detection systems (IDS).

I am actively seeking **Ph.D. opportunities** in AI Safety, Trustworthy Machine Learning, and LLM/Agent Security. You can find my latest CV [here](assets/CV_Xun_Huang.pdf). Please feel free to reach out via email if you are interested in potential research collaborations or Ph.D. openings!

---

<span class='anchor' id='-news'></span>

# 🔥 News
- *2026.07*: Joined the **China-Singapore International Joint Research Institute (CSIJRI)** as a Part-time Research Assistant (Prof. Yang Liu's Group).
- *2026.06*: Graduated from **Nanjing University of Science and Technology (NJUST)** with a B.Eng. degree!
- *2026.01*: One first-author paper (**CC-BOS**) has been accepted to **ICLR 2026**!
- *2025.08*: Released our preprint **BERTector** on arXiv.

---

<span class='anchor' id='-publications'></span>

# 📝 Publications

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">ICLR 2026</div><img src='images/ccbos.png' alt="CC-BOS Framework" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

**Obscure but Effective: Classical Chinese Jailbreak Prompt Optimization via Bio-Inspired Search**  
**Xun Huang**, Simeng Qin, Xiaoshuang Jia, Ranjie Duan, Huanqian Yan, Zhitao Zeng, Fei Yang, Yang Liu, Xiaojun Jia  
*The Fourteenth International Conference on Learning Representations (**ICLR 2026**)*  
[[Paper]](https://openreview.net/forum?id=O7fxz7D6vf) [[Code]](https://github.com/xunhuang123/CC-BOS)

- Investigated linguistic-cultural vulnerabilities in LLMs by formulating Classical Chinese jailbreak prompt optimization as a bio-inspired search problem.
- Demonstrated significant attack transferability across state-of-the-art aligned LLMs, highlighting the need for culturally and linguistically inclusive safety alignment.
</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">arXiv 2025</div><img src='images/bertector.png' alt="BERTector Framework" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

**BERTector: An Intrusion Detection Framework Constructed via Joint-dataset Learning Based on Language Model**  
Haoyang Hu, **Xun Huang**, Chenyu Wu, Shiwen Liu, Zhichao Lian, Shuangquan Zhang  
*arXiv preprint arXiv:2508.10327, 2025*  
[[Paper]](https://arxiv.org/abs/2508.10327) [[Code]](https://github.com/xunhuang123)

- Proposed a joint-dataset learning intrusion detection framework based on BERT, integrating **NSS-Tokenizer** for traffic-aware semantic tokenization and hybrid dataset supervised fine-tuning.
- Leveraged Low-Rank Adaptation (**LoRA**) to improve fine-tuning efficiency and model generalizability across heterogeneous network traffic environments.
</div>
</div>


---

<span class='anchor' id='-experiences'></span>

# 🔬 Research Experiences

- **China-Singapore International Joint Research Institute (CSIJRI)**, *Jul. 2026 – Present*  
  *Part-time Research Assistant (Prof. Yang Liu's Group)*  
  - Contributing to AI safety research through the design of comprehensive LLM red teaming strategies and robust adversarial defense mechanisms.

- **Remote Research Collaboration with NTU**, *Jun. 2025 – Present*  
  *Independent Researcher (Remote, supervised by [Dr. Xiaojun Jia](https://jiaxiaojunqaq.github.io/))*  
  - Conducting remote research on AI safety, focusing on adversarial robustness, jailbreak attacks, and defense mechanisms across LLMs and MLLMs.
  - Investigating autonomous agent security, focusing on indirect prompt injection defenses, safety evaluation, and reliable tool execution.

---

<span class='anchor' id='-educations'></span>

# 🎓 Educations

- **Nanjing University of Science and Technology (NJUST)**, *Sep. 2022 – Jun. 2026*  
  - B.Eng. in Data Science and Big Data Technology  
  - **GPA:** 89.11 / 100 (Top 5%)

---

<span class='anchor' id='-honors-and-awards'></span>

# 🏅 Honors and Awards

- **Second Prize**, National University Mathematics Competition, Jiangsu Province (*Jan. 2024*)
- **Second Prize**, "TIPDM CUP" Data Mining Challenge, Jiangsu Province (*Jun. 2023*)
- **Second-Class Excellent Student Scholarship**, NJUST (Top 10%)
- **Third Prize, Outstanding Student Scholarship**, NJUST (Top 15%)
- **Merit Student**, NJUST

---

<div align="center" style="font-size: 0.9em; color: gray;">
  Last updated: December 2026
</div>
