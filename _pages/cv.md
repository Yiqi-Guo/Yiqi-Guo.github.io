---
layout: page
permalink: /cv/
title: CV
nav: true
nav_order: 3
# description: Two versions, depending on what you're looking for.
---

{% assign resume = '/assets/pdf/Yiqi_Guo_Industry_Resume.pdf' | relative_url %}
{% assign academic_cv = '/assets/pdf/Yiqi_Guo_Academic_CV.pdf' | relative_url %}

<!-- <div class="row">
  <div class="col-sm-6 mt-3">
    <h4><a href="{{ academic_cv }}" target="_blank" rel="noopener"><i class="fa-solid fa-file-pdf"></i> Academic CV</a></h4>
    <p>Full record for research and PhD applications.</p>
  </div>
  <div class="col-sm-6 mt-3">
    <h4><a href="{{ resume }}" target="_blank" rel="noopener"><i class="fa-solid fa-file-pdf"></i> Resume</a></h4>
    <p>One page, for industry roles.</p>
  </div> 
</div> -->

<div style="width: 100%; aspect-ratio: 8.5 / 11; margin-top: 1.5rem;">
  <iframe src="{{ academic_cv }}" title="Academic CV of Yiqi Guo" style="width: 100%; height: 100%; border: 1px solid var(--global-divider-color); border-radius: 4px;"></iframe>
</div>

<p class="text-muted" style="margin-top: 0.75rem; font-size: 0.9rem;">
  The preview shows the academic CV. If it does not load on your device, use the links above.
</p>
