---
layout: page
title: Research
permalink: /research/
nav: true
nav_order: 1
---

My research interests lie in **human-computer interaction (HCI)**, particularly in using **extended reality (XR)** and **physical/robotic interfaces** to support **learning, self-regulation, and well-being**.

{% comment %}
Optional: add 2–3 concrete questions you want to pursue in a PhD, then delete this
comment line and the matching endcomment line.
{% endcomment %}

<!-- ## Publications

- Yu, Y. A., Li, W. J., Zhan, Y., Huang, Y., Lui, M., **Guo, Y.**, & Jin, Q. (2026). [Chameleon: Exploring Risk Interpretation through Scene-Matched Textures in Virtual Reality]({{ '/projects/chameleon/' | relative_url }}). _arXiv preprint arXiv:2611.29376._ [[arXiv]](https://arxiv.org/abs/2611.29376)
- **Guo, Y.**, Patki, S., & Jin, Q. (2026). [HanziScape: Connecting Chinese Character Evolution and Writing Practice in VR]({{ '/projects/hanziscape/' | relative_url }}). _Poster submitted to IEEE VR 2027, under review._ -->

## Research experience

<style>
  .rx-list { display: flex; flex-direction: column; gap: 1rem; margin: 1rem 0 2rem; }
  .rx-card {
    background: var(--global-card-bg-color);
    border: 1px solid var(--global-divider-color);
    border-left: 4px solid var(--global-theme-color);
    border-radius: 8px;
    padding: 1rem 1.25rem;
    transition: transform 0.15s ease, box-shadow 0.15s ease;
  }
  .rx-card:hover { transform: translateY(-2px); box-shadow: 0 6px 18px rgba(0, 0, 0, 0.08); }
  .rx-head { display: flex; flex-wrap: wrap; justify-content: space-between; align-items: baseline; gap: 0.25rem 1rem; }
  .rx-title { font-weight: 600; font-size: 1.05rem; line-height: 1.35; }
  .rx-date { color: var(--global-text-color-light); font-size: 0.9rem; white-space: nowrap; }
  .rx-role { color: var(--global-text-color-light); font-size: 0.92rem; margin-top: 0.25rem; }
  .rx-desc { margin: 0.5rem 0 0; }
  .rx-status {
    display: inline-block;
    margin-top: 0.6rem;
    padding: 0.1rem 0.6rem;
    border: 1px solid var(--global-theme-color);
    border-radius: 999px;
    color: var(--global-theme-color);
    font-size: 0.8rem;
    font-style: italic;
  }
</style>

<div class="rx-list">
  <div class="rx-card">
    <div class="rx-head">
      <a class="rx-title" href="{{ '/projects/vovive/' | relative_url }}">VoVive: Volumetric Video Interaction in VR Space</a>
      <span class="rx-date">Sep. 2025 – present</span>
    </div>
    <div class="rx-role">Research Assistant · Advisor: <a href="https://georgiejin.com/">Dr. Qiao Jin</a>, NC State University</div>
    <p class="rx-desc">VR authoring and playback system for volumetric video with embedded content, branching interactions, and LLM and speech integration; designed study protocols and IRB materials.</p>
  </div>
  <div class="rx-card">
    <div class="rx-head">
      <a class="rx-title" href="{{ '/projects/hanziscape/' | relative_url }}">HanziScape: Connecting Chinese Character Evolution and Writing Practice in VR</a>
      <span class="rx-date">Nov. 2026</span>
    </div>
    <div class="rx-role">Lead Researcher · Advisor: <a href="https://georgiejin.com/">Dr. Qiao Jin</a>, NC State University</div>
    <p class="rx-desc">Immersive VR system connecting character evolution with handwriting practice, with geometry-based stroke assessment and real-time feedback.</p>
    <span class="rx-status">Poster submitted to IEEE VR 2027, under review</span>
  </div>
  <div class="rx-card">
    <div class="rx-head">
      <a class="rx-title" href="{{ '/projects/robotic_dog_ar/' | relative_url }}">Robotic Dog and Projection-Based AR for Children's Learning</a>
      <span class="rx-date">Sep. 2026 – present</span>
    </div>
    <div class="rx-role">Research Assistant · Advisor: <a href="https://georgiejin.com/">Dr. Qiao Jin</a>, NC State University</div>
    <p class="rx-desc">Built the robot's 3-DOF neck (servos, Arduino); designing interaction flow and game content for children in museums. <a href="https://github.com/Yiqi-Guo/RobotNeck">Robot neck controller on GitHub →</a></p>
  </div>
  <div class="rx-card">
    <div class="rx-head">
      <a class="rx-title" href="{{ '/projects/battery_anomaly_detection/' | relative_url }}">Battery Data Analytics and Anomaly Detection</a>
      <span class="rx-date">Feb. 2026 – present</span>
    </div>
    <div class="rx-role">Research Assistant · Advisor: <a href="https://textiles.ncsu.edu/people/mzhu7/">Dr. Mengmeng Zhu</a>, NC State University · Co-supervisor: <a href="https://jeongsubc.github.io/">Dr. Jeongsub Choi</a>, West Virginia University</div>
    <p class="rx-desc">Defined the research questions and paper structure; anomaly detection on NASA lithium-ion battery data.</p>
    <!-- <span class="rx-status">Manuscript in preparation</span> -->
  </div>
  <div class="rx-card">
    <div class="rx-head">
      <a class="rx-title" href="{{ '/projects/chameleon/' | relative_url }}">Chameleon: Exploring Risk Interpretation through Scene-Matched Textures in Virtual Reality</a>
      <span class="rx-date">Aug. 2026</span>
    </div>
    <div class="rx-role">Research Collaborator · Advisor: <a href="https://georgiejin.com/">Dr. Qiao Jin</a>, NC State University</div>
    <p class="rx-desc">Refined study design and ran VR user study sessions.</p>
    <span class="rx-status"><a href="https://arxiv.org/abs/2611.29376">arXiv preprint, 2026</a></span>
  </div>
</div>

## Other Projects

- **[NoteAssist]({{ '/projects/noteassist/' | relative_url }})** (Feb. – Apr. 2026): frontend of a Markdown note editor backed by REST APIs.
- **[VR Immersive Ideation System]({{ '/projects/vr_ideation/' | relative_url }})** (Sep. – Nov. 2025): independently proposed AI-powered VR mind-mapping prototype, with a 3-person pilot study.
- **[Multi-Class Sentiment Analysis & Clustering]({{ '/projects/sentiment_analysis/' | relative_url }})** (Feb. – Apr. 2025): BERT classification and clustering of 50,000 YouTube comments; 88.7% accuracy vs. 83% for SVM. [GitHub](https://github.com/Yiqi-Guo/Multi-Class-Sentiment-Analysis-and-Clustering)
- **[Kaggle Feedback Prize – Automated Essay Scoring]({{ '/projects/kaggle_essay_scoring/' | relative_url }})** (Dec. 2022): silver medal, 73rd of 2,654 (top 3%).
- **[Deep Reinforcement Learning for Atari Alien]({{ '/projects/atari_drl/' | relative_url }})** (Sep. – Nov. 2024): Double DQN agent that outperformed the Stable-Baselines3 baseline.
- **[Laboratory Intelligent Management System]({{ '/projects/lab_management_system/' | relative_url }})** (Dec. 2021 – Mar. 2022): WeChat Mini Program; third prize, Shanghai Collegiate Computer Application Competition. [GitHub](https://github.com/Yiqi-Guo/iLab-Intelligent-Lab-Management-System)
- **[Online Learning Platform]({{ '/projects/online_learning_platform/' | relative_url }})** (Nov. – Dec. 2021): tutoring forum with Java Servlets, JSP, and MySQL.

<!-- ## Relevant coursework

Human-Computer Interaction · Extended Reality and 3D Interaction · Programmer Centered Design and Research · Automated Learning and Data Analysis · Design and Analysis of Algorithms -->

<!-- ## Academic CV

[Download academic CV (PDF)]({{ '/assets/pdf/Yiqi_Guo_Academic_CV.pdf' | relative_url }}) -->
