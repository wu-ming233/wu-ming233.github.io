---
permalink: /
title: "Zijian Chen"
excerpt: "Zijian Chen"
author_profile: false
redirect_from: 
  - /about/
  - /about.html
---

<div id="about-me-section" markdown="1">

<div class="profile-portrait">
  <img class="profile-photo" src="{{ site.author.avatar | prepend: '/images/' | relative_url }}" alt="{{ site.author.name }}" width="3339" height="4174">
</div>

Hello! I am Zijian ("Steven"), an undergraduate student at the [University of Waterloo](https://cs.uwaterloo.ca/), and a research intern at the [Allen Institute for AI](https://allenai.org/). I am lucky to be advised by Prof. [Victor Zhong](https://www.victorzhong.com/), Prof. [Akari&nbsp;Asai](https://akariasai.github.io/) and [Pradeep Dasigi](https://pdasigi.github.io/).

My research spans Information Retrieval (IR) and Natural Language Processing (NLP): I work to jointly advance retrieval systems specialized for agents, and agents that make more effective use of retrieval systems.

<ul class="social-links" aria-label="Contact and profiles">
  {% if site.author.email %}
    <li><a href="mailto:{{ site.author.email }}"><i class="fas fa-fw fa-envelope" aria-hidden="true"></i> Email</a></li>
  {% endif %}
  {% if site.author.github %}
    <li><a href="https://github.com/{{ site.author.github }}"><i class="fab fa-fw fa-github" aria-hidden="true"></i> GitHub</a></li>
  {% endif %}
  <li><a href="https://scholar.google.com/citations?user=Q1SWsloAAAAJ"><i class="ai ai-fw ai-google-scholar" aria-hidden="true"></i> Google Scholar</a></li>
  <li><a href="https://x.com/zijian42chen"><i class="fab fa-fw fa-twitter" aria-hidden="true"></i> Twitter</a></li>
</ul>

</div>

# Research

<div class="publication-box" markdown="1">

### [BrowseComp-Plus: A Fair and Disentangled Evaluation Benchmark for Deep Search Agents](https://texttron.github.io/BrowseComp-Plus/)

<div class="publication-content" markdown="1">
<u>Zijian Chen*</u>, Xueguang Ma\*, Shengyao Zhuang\*, Ping Nie, Kai Zou, Sahel Sharifymoghaddam,
Andrew Liu, Joshua Green, Kshama Patel, Ruoxi Meng, Mingyi Su, Yanxi Li, Haoran Hong, Xinyu Shi,
Xuye Liu, Hosna Oyarhoseini, Nandan Thakur, Crystina Zhang, Luyu Gao, Wenhu Chen, Jimmy&nbsp;Lin
</div>
<div class="publication-bottom">
<span class="publication-metadata">ACL 2026 (<b>Oral</b>); MTI-LLM @ NeurIPS 2025 (<b>Spotlight</b>).</span>
<div class="publication-links">
<a href="https://aclanthology.org/2026.acl-long.1023/" class="btn-pub btn-pub--paper">Paper</a>
<a href="https://github.com/texttron/BrowseComp-Plus" class="btn-pub">Code <span class="github-star-count" data-repo="texttron/BrowseComp-Plus"></span></a>
<a href="https://huggingface.co/spaces/Tevatron/BrowseComp-Plus" class="btn-pub">Leaderboard</a>
</div>
</div>
<ul class="publication-impact">
  <li>Adopted by <a href="https://www.anthropic.com/news/claude-opus-4-5">Anthropic (Opus 4.5)</a>,
  <a href="https://research.google/blog/towards-a-science-of-scaling-agent-systems-when-and-why-agent-systems-work/">Google</a>,
  <a href="https://arxiv.org/pdf/2609.37725">Meta</a>,
  <a href="https://techcommunity.microsoft.com/blog/azure-ai-foundry-blog/foundry-iq-improve-recall-by-up-to-54-with-knowledge-bases/4524852">Microsoft</a>,
  <a href="https://huggingface.co/blog/nvidia/nemotron-3-embed-wins-rteb">NVIDIA</a>,
  <a href="https://www.databricks.com/fr/sites/default/files/2026-03/karl.pdf">Databricks</a>, and
  <a href="https://www.perplexity.ai/en-GB/hub/blog/multimodal-embeddings-beyond-a-single-vector">Perplexity</a>.</li>
</ul>

</div>

<div class="publication-box" markdown="1">

### [DR Tulu 2: Scaling Simulated Environments for Deep Research Agents](https://allenai.org/blog/dr-tulu2)

<div class="publication-content" markdown="1">
<u>Zijian Chen</u>, Gonçalo Faria, Jingming Zhuo, Rulin Shao, Shashank Gupta, Dongfu Jiang, Luke Zettlemoyer, Pang Wei Koh, Noah A. Smith, Faeze Brahman, Pradeep Dasigi, Akari&nbsp;Asai
</div>
<div class="publication-bottom">
<span class="publication-metadata">Preprint 2026.</span>
<div class="publication-links">
<a href="https://allenai.org/papers/dr-tulu2" class="btn-pub btn-pub--paper">Paper</a>
<a href="https://github.com/allenai/dr-tulu2" class="btn-pub">Code <span class="github-star-count" data-repo="allenai/dr-tulu2"></span></a>
<a href="https://huggingface.co/allenai/DR-Tulu2-4B" class="btn-pub">Model</a>
</div>
</div>
<ul class="publication-impact">
  <li>Major release in <a href="https://allenai.org/blog/beyond-the-model">Ai2’s Beyond the Model week</a>.</li>
</ul>

</div>

<div class="publication-box" markdown="1">

### [AgentIR: Reasoning-Aware Retrieval for Deep Research Agents](https://texttron.github.io/AgentIR/)
 
<div class="publication-content" markdown="1">
<u>Zijian Chen</u>, Xueguang Ma, Shengyao Zhuang, Jimmy Lin, Akari&nbsp;Asai, Victor Zhong
</div>
<div class="publication-bottom">
<span class="publication-metadata">COLM 2026.</span>
<div class="publication-links">
<a href="https://arxiv.org/abs/2603.04384" class="btn-pub btn-pub--paper">Paper</a>
<a href="https://github.com/texttron/AgentIR/" class="btn-pub">Code</a>
<a href="https://huggingface.co/Tevatron/AgentIR-4B" class="btn-pub">Model</a>
</div>
</div>
<ul class="publication-impact">
  <li>Adopted by LightOn as <a href="https://huggingface.co/lightonai/Agent-ModernColBERT">Agent-ModernColBERT</a> (50k+ downloads).</li>
  <li>Featured on the <a href="https://www.youtube.com/watch?v=y9YUcr0cVtk">Weaviate Podcast</a>.</li>
</ul>

</div>

<div class="publication-box" markdown="1">

### [QuackIR: Retrieval in DuckDB and Other Relational Database Management Systems](https://aclanthology.org/2025.emnlp-industry.33/)
 
<div class="publication-content" markdown="1">
Yijun Ge, <u>Zijian Chen</u>, Jimmy Lin  
</div>
<div class="publication-bottom">
<span class="publication-metadata">EMNLP 2025 Industry.</span>
<div class="publication-links">
<a href="https://aclanthology.org/2025.emnlp-industry.33/" class="btn-pub btn-pub--paper">Paper</a>
<a href="https://github.com/castorini/quackir" class="btn-pub">Code</a>
</div>
</div>
<ul class="publication-impact">
  <li>Featured in <a href="https://duckdb.org/library/quackir-retrieval-in-duckdb/">DuckDB Science</a>.</li>
</ul>

</div>

<div class="publication-box" markdown="1">

### [Accelerating Listwise Reranking: Reproducing and Enhancing FIRST](https://dl.acm.org/doi/10.1145/3726302.3730287)
 
<div class="publication-content" markdown="1">
<u>Zijian Chen</u>, Ronak Pradeep, Jimmy Lin  
</div>
<div class="publication-bottom">
<span class="publication-metadata">SIGIR 2025.</span>
<div class="publication-links">
<a href="https://dl.acm.org/doi/10.1145/3726302.3730287" class="btn-pub btn-pub--paper">Paper</a>
</div>
</div>

</div>

<div class="publication-box" markdown="1">

### [RankLLM: A Python Package for Reranking with LLMs](https://dl.acm.org/doi/10.1145/3726302.3730331)
 
<div class="publication-content" markdown="1">
Sahel Sharifymoghaddam, Ronak Pradeep, Andre Slavescu, Ryan Nguyen, Andrew Xu,
<u>Zijian&nbsp;Chen</u>, Yilin Zhang, Yidi Chen, Jasper Xian, Jimmy Lin  
</div>
<div class="publication-bottom">
<span class="publication-metadata">SIGIR 2025.</span>
<div class="publication-links">
<a href="https://dl.acm.org/doi/10.1145/3726302.3730331" class="btn-pub btn-pub--paper">Paper</a> <a href="https://github.com/castorini/rank_llm" class="btn-pub">Code <span class="github-star-count" data-repo="castorini/rank_llm"></span></a>
</div>
</div>

</div>

<!-- <div class="publication-box" markdown="1">

### [Zero-Shot ATC Coding with Large Language Models for Clinical Assessments](https://aclanthology.org/2025.naacl-industry.19/)
 
<div class="publication-content" markdown="1">
<u>Zijian Chen</u>, John-Michael Gamble, Micaela Jantzi, John P. Hirdes, Jimmy Lin  
</div>
<div class="publication-bottom">
<span class="publication-metadata">NAACL 2025 Industry.</span>
<div class="publication-links">
<a href="https://aclanthology.org/2025.naacl-industry.19/" class="btn-pub">Paper</a> <a href="/publications/atc_NAACL2025_poster.pdf" class="btn-pub">Poster</a>
</div>
</div>

</div> -->

# Miscellaneous

<p style="margin-bottom: 0;">I enjoy pop music history and motion pictures, to a point where I write about them:</p>
<ul style="margin-top: 5px; margin-left: 30px; padding-left: 0;">
<li style="margin-bottom: 5px;"><a href="/posts/pop-music-history/">A Radio-Edit of Pop Music History</a></li>
<li style="margin-bottom: 5px;"><a href="/posts/movies-and-soundtracks/">Why Should You Watch Movies With Sound?</a></li>
</ul>
