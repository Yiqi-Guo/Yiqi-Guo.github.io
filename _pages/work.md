---
layout: page
title: Work
permalink: /work/
description: Software engineering, applied AI, and interactive experiences. Explore my projects, skills, and resume.
nav: true
nav_order: 2
---

<style>
  .work-page { line-height: 1.65; }
  .work-page h2 { margin: 0 0 1rem; font-size: 1.65rem; }
  .work-page h3 { margin: 0 0 0.65rem; font-size: 1.15rem; line-height: 1.4; }
  .work-page p { margin: 0 0 1rem; }
  .work-page a { text-underline-offset: 0.2em; }
  .work-page a:focus-visible { outline: 2px solid var(--global-theme-color); outline-offset: 4px; }
  .work-hero {
    padding: 2rem;
    border: 1px solid var(--global-divider-color);
    border-top: 4px solid var(--global-theme-color);
    border-radius: 12px;
    background: var(--global-card-bg-color);
  }
  .work-page .work-eyebrow { margin-bottom: 0.75rem; color: var(--global-theme-color); font-size: 0.85rem; font-weight: 600; }
  .work-page .work-name { margin-bottom: 0.5rem; font-size: clamp(2rem, 5vw, 2.75rem); line-height: 1.2; }
  .work-page .work-headline { font-size: 1.2rem; font-weight: 500; }
  .work-actions { display: flex; flex-wrap: wrap; align-items: center; gap: 0.75rem 1.25rem; margin: 1.5rem 0 1rem; }
  .work-page .work-button {
    display: inline-flex;
    align-items: center;
    justify-content: center;
    min-height: 44px;
    padding: 0.55rem 1rem;
    border: 1px solid currentColor;
    border-radius: 6px;
    color: var(--global-theme-color);
    font-weight: 600;
  }
  .work-page .work-meta { margin-bottom: 0; font-size: 0.9rem; }
  .work-section { margin-top: 2.5rem; }
  .work-grid { display: grid; grid-template-columns: repeat(2, minmax(0, 1fr)); gap: 1rem; }
  .work-card {
    display: flex;
    flex-direction: column;
    padding: 1.5rem;
    border: 1px solid var(--global-divider-color);
    border-radius: 10px;
    background: var(--global-card-bg-color);
  }
  .work-page .work-category { margin-bottom: 0.5rem; color: var(--global-theme-color); font-size: 0.8rem; font-weight: 600; }
  .work-page .work-stack { margin-top: auto; margin-bottom: 0; padding-top: 0.25rem; font-size: 0.85rem; }
  .work-page .work-source { margin: 0.75rem 0 0; font-size: 0.9rem; }
  .work-skills { margin: 0; }
  .work-skills dt { margin-top: 1rem; font-weight: 600; }
  .work-skills dd { margin: 0.25rem 0 0; }
  .work-contact { padding-top: 1.5rem; border-top: 1px solid var(--global-divider-color); }
  @media (max-width: 640px) {
    .work-grid { grid-template-columns: 1fr; }
    .work-hero, .work-card { padding: 1.25rem; }
    .work-actions { gap: 0.75rem 1rem; }
  }
</style>

<div class="work-page">
  <section class="work-hero" aria-labelledby="work-intro">
    <p class="work-eyebrow">Open to full-time opportunities</p>
    <h2 id="work-intro" class="work-name">Yiqi Guo</h2>
    <p class="work-headline">Software engineering · Applied AI · XR</p>
    <p>I build web applications, AI-powered tools, and interactive experiences. My work spans JavaScript frontends, Java and Node.js applications, NLP pipelines, and Unity-based VR systems.</p>
    <p>I'm looking for new-grad and early-career roles in software engineering, frontend or full-stack development, applied AI, and machine learning. I'm especially interested in tools for learning, health and wellbeing, and everyday productivity.</p>
    <div class="work-actions">
      <a class="work-button" href="{{ '/assets/pdf/Yiqi_Guo_Industry_Resume.pdf' | relative_url }}">View resume (PDF)</a>
      <a class="work-button" href="mailto:yiqiguo27@gmail.com">Email me</a>
      <a href="https://github.com/{{ site.data.socials.github_username }}">GitHub</a>
      <a href="https://www.linkedin.com/in/{{ site.data.socials.linkedin_username }}/">LinkedIn</a>
    </div>
    <p class="work-meta">Raleigh, NC · Open to relocation within the US · M.S. in Computer Science, NC State University</p>
  </section>

  <section class="work-section" aria-labelledby="work-projects">
    <h2 id="work-projects">Selected engineering projects</h2>
    <div class="work-grid">
      <article class="work-card">
        <p class="work-category">Frontend development</p>
        <h3><a href="{{ '/projects/noteassist/' | relative_url }}">NoteAssist</a></h3>
        <p>A Markdown note editor with accounts, note management, and search.</p>
        <p>I built the frontend and connected it to REST APIs for authentication, creating and editing notes, and search. I tested API requests with Postman.</p>
        <p class="work-stack">JavaScript · HTML/CSS · REST APIs · Postman</p>
      </article>

      <article class="work-card">
        <p class="work-category">Application development</p>
        <h3><a href="{{ '/projects/lab_management_system/' | relative_url }}">Lab Equipment Management</a></h3>
        <p>A WeChat Mini Program for reporting and managing laboratory equipment repairs.</p>
        <p>I built the maintainer module with Node.js cloud functions, linked repair requests to equipment through QR codes, and implemented repair recommendations and status updates. The project won third prize in the Shanghai Collegiate Computer Application Competition.</p>
        <p class="work-stack">Node.js · WeChat Mini Program · WXML/WXSS · Vant Weapp</p>
        <p class="work-source"><a href="https://github.com/Yiqi-Guo/iLab-Intelligent-Lab-Management-System" aria-label="Lab Equipment Management source on GitHub">Source on GitHub →</a></p>
      </article>

      <article class="work-card">
        <p class="work-category">Full-stack development</p>
        <h3><a href="{{ '/projects/online_learning_platform/' | relative_url }}">Online Learning Platform</a></h3>
        <p>A tutoring forum where students can ask questions and help each other learn.</p>
        <p>I implemented sign-in, forum posts and replies, and profile management using Java Servlets, JSP, and JDBC, with a MySQL database and MVC architecture.</p>
        <p class="work-stack">Java · Tomcat · Servlet/JSP · MySQL · Bootstrap</p>
      </article>

      <article class="work-card">
        <p class="work-category">XR &amp; AI integration</p>
        <h3><a href="{{ '/projects/vovive/' | relative_url }}">VoVive</a></h3>
        <p>A VR authoring and playback system that turns volumetric video into interactive experiences.</p>
        <p>I developed branching interactions, timeline triggers, and JSON-based save and restore. I integrated an LLM and speech recognition, then debugged and tested the system on Meta Quest 3S.</p>
        <p class="work-stack">Unity · C# · XR Interaction Toolkit · LLM APIs · Speech-to-Text</p>
      </article>

      <article class="work-card">
        <p class="work-category">NLP &amp; data analysis</p>
        <h3><a href="{{ '/projects/sentiment_analysis/' | relative_url }}">Sentiment Analysis &amp; Clustering</a></h3>
        <p>A team NLP pipeline combining sentiment classification with clustering across 50,000 YouTube comments from 500 videos.</p>
        <p>I developed K-means++ clustering with hierarchical clustering for outliers, defined dataset features, and designed text preprocessing. The team's BERT classifier achieved 88.7% accuracy against an 83% SVM baseline.</p>
        <p class="work-stack">Python · BERT · scikit-learn · Pandas · K-means++</p>
        <p class="work-source"><a href="https://github.com/Yiqi-Guo/Multi-Class-Sentiment-Analysis-and-Clustering" aria-label="Sentiment Analysis and Clustering source on GitHub">Source on GitHub →</a></p>
      </article>

      <article class="work-card">
        <p class="work-category">Machine learning · Kaggle silver medal</p>
        <h3><a href="{{ '/projects/kaggle_essay_scoring/' | relative_url }}">Automated Essay Scoring</a></h3>
        <p>Language models that assess English language learners' essays across multiple writing dimensions.</p>
        <p>I fine-tuned pretrained NLP models and combined predictions with an ensemble including support vector regression. Competition result: silver medal, 73rd of 2,654 participants (top 3%).</p>
        <p class="work-stack">Python · Transfer learning · Language models · SVR · Ensembling</p>
      </article>
    </div>
  </section>

  <section class="work-section" aria-labelledby="work-skills">
    <h2 id="work-skills">Technical skills</h2>
    <dl class="work-skills">
      <dt>Software &amp; web</dt>
      <dd>JavaScript, HTML/CSS, Java, Node.js, REST APIs, SQL, MySQL, SQL Server</dd>
      <dt>AI &amp; data</dt>
      <dd>Python, PyTorch, scikit-learn, BERT, Pandas, NumPy, LLM integration</dd>
      <dt>Interactive systems &amp; tools</dt>
      <dd>C#, C/C++, Unity, Unreal Engine, XR Interaction Toolkit, Blender, Arduino, Git, Linux</dd>
    </dl>
  </section>

  <section class="work-section" aria-labelledby="work-education">
    <h2 id="work-education">Education</h2>
    <p><strong>North Carolina State University</strong><br>Master of Computer Science · Aug. 2024 – May 2026</p>
    <p><strong>University of Shanghai for Science and Technology</strong><br>B.Eng. in Computer Science and Technology · Sep. 2019 – Jun. 2023</p>
  </section>

  <section class="work-section work-contact" aria-labelledby="work-contact">
    <h2 id="work-contact">Let's connect</h2>
    <p>I'm available for full-time opportunities and open to internships with the potential to convert to full-time.</p>
    <p><strong>Work authorization:</strong> Authorized to work in the US on F-1 OPT through July 2027; I will need H-1B sponsorship in the future.</p>
    <p>For roles in software engineering, applied AI, or interactive products, reach me at <a href="mailto:yiqiguo27@gmail.com">yiqiguo27@gmail.com</a>.</p>
    <a href="{{ '/assets/pdf/Yiqi_Guo_Industry_Resume.pdf' | relative_url }}">View my resume (PDF) →</a>
  </section>
</div>
