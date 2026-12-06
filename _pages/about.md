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

<div class="profile-float-right">
  <img src="{{ site.author.avatar | prepend: '/images/' | prepend: base_path }}" alt="{{ site.author.name }}">
  <ul class="social-links">
    {% if site.author.email %}
      <li><a href="mailto:{{ site.author.email }}" title="Email"><i class="fas fa-fw fa-envelope" aria-hidden="true"></i></a></li>
    {% endif %}
    {% if site.author.github %}
      <li><a href="https://github.com/{{ site.author.github }}" title="GitHub"><i class="fab fa-fw fa-github" aria-hidden="true"></i></a></li>
    {% endif %}
    <li><a href="https://scholar.google.com/citations?user=Q1SWsloAAAAJ" title="Google Scholar"><i class="ai ai-fw ai-google-scholar" aria-hidden="true"></i></a></li>
    <li><a href="https://x.com/zijian42chen" title="Twitter"><i class="fab fa-fw fa-twitter" aria-hidden="true"></i></a></li>
  </ul>
</div>

Hello! I am Zijian ("Steven"), an undergraduate student at the [University of Waterloo](https://cs.uwaterloo.ca/), where I work with Prof. [Victor Zhong](https://www.victorzhong.com/) and Prof. [Jimmy Lin](https://cs.uwaterloo.ca/~jimmylin/) in their labs. I am also a research intern at the [Allen Institute for AI](https://allenai.org/), advised by Prof. [Akari Asai](https://akariasai.github.io/) and [Pradeep Dasigi](https://pdasigi.github.io/).

My research spans Information Retrieval (IR) and Natural Language Processing (NLP): I work to jointly advance retrieval systems specialized for agents, and agents that make more effective use of retrieval systems.

</div>
# Publications

<div class="publication-box" markdown="1">

### [DR Tulu 2: Scaling Simulated Environments for Deep Research Agents](https://allenai.org/blog/dr-tulu2)

<div class="publication-content" markdown="1">
<u>Zijian Chen</u>, Gonçalo Faria, Jingming Zhuo, Rulin Shao, Shashank Gupta, Dongfu Jiang, Luke Zettlemoyer, Pang Wei Koh, Noah A. Smith, Faeze Brahman, Pradeep Dasigi, Akari Asai
</div>
<div class="publication-bottom">
<span class="publication-metadata">Preprint, 2026.</span>
<div class="publication-links">
<a href="https://allenai.org/papers/dr-tulu2" class="btn-pub">Paper</a>
<a href="https://github.com/allenai/dr-tulu2" class="btn-pub">Code</a>
<a href="https://huggingface.co/allenai/DR-Tulu2-4B" class="btn-pub">Model</a>
<a href="https://allenai.org/blog/dr-tulu2" class="btn-pub">Ai2 Blog</a>
</div>
</div>

</div>

<div class="publication-box" markdown="1">

### [AgentIR: Reasoning-Aware Retrieval for Deep Research Agents](https://texttron.github.io/AgentIR/)
 
<div class="publication-content" markdown="1">
<u>Zijian Chen</u>, Xueguang Ma, Shengyao Zhuang, Jimmy Lin, Akari Asai, Victor Zhong  
</div>
<div class="publication-bottom">
<span class="publication-metadata">COLM 2026.</span>
<div class="publication-links">
<a href="https://arxiv.org/abs/2603.04384" class="btn-pub">Paper</a> <a href="https://github.com/texttron/AgentIR/" class="btn-pub">Code</a> <a href="https://texttron.github.io/AgentIR/" class="btn-pub">Home Page</a> <a href="https://youtu.be/y9YUcr0cVtk?si=0A1zdHidcp6EVgkk" class="btn-pub"><span class="weaviate-icon"></span>Featured In Weaviate Podcast</a>
</div>
</div>

</div>

<div class="publication-box" markdown="1">

### [BrowseComp-Plus: A More Fair and Transparent Evaluation Benchmark of Deep-Research Agent](https://texttron.github.io/BrowseComp-Plus/)
 
<div class="publication-content" markdown="1">
<u>Zijian Chen*</u>, Xueguang Ma\*, Shengyao Zhuang\*, Ping Nie, Kai Zou, Andrew Liu,  
Joshua Green, Kshama Patel, Ruoxi Meng, Mingyi Su, Sahel Sharifymoghaddam,  
Yanxi Li, Haoran Hong, Xinyu Shi, Xuye Liu, Nandan Thakur, Crystina Zhang,  Luyu Gao,  
Wenhu Chen, Jimmy&nbsp;Lin  
</div>
<div class="publication-bottom">
<span class="publication-metadata">ACL 2026 (<b>Oral</b>); MTI-LLM @ NeurIPS 2025 (<b>Spotlight</b>).</span>
<div class="publication-links">
<a href="https://arxiv.org/pdf/2508.06600" class="btn-pub">Paper</a> <a href="https://github.com/texttron/BrowseComp-Plus" class="btn-pub">Code <span class="github-star-count" data-repo="texttron/BrowseComp-Plus"></span></a> <a href="https://www.anthropic.com/news/claude-opus-4-5" class="btn-pub"><span class="anthropic-icon"></span>Used In Opus 4.5 Release</a> <a href="https://huggingface.co/spaces/Tevatron/BrowseComp-Plus" class="btn-pub">Leaderboard</a>
</div>
</div>

</div>

<div class="publication-box" markdown="1">

### [QuackIR: Retrieval in DuckDB and Other Relational Database Management Systems](https://aclanthology.org/2025.emnlp-industry.33/)
 
<div class="publication-content" markdown="1">
Yijun Ge, <u>Zijian Chen</u>, Jimmy Lin  
</div>
<div class="publication-bottom">
<span class="publication-metadata">EMNLP 2025 Industry.</span>
<div class="publication-links">
<a href="https://aclanthology.org/2025.emnlp-industry.33/" class="btn-pub">Paper</a> <a href="https://github.com/castorini/quackir" class="btn-pub">Code</a> <a href="https://duckdb.org/library/quackir-retrieval-in-duckdb/" class="btn-pub"><span class="duckdb-icon"></span>Featured By DuckDB</a>
</div>
</div>

</div>

<div class="publication-box" markdown="1">

### [Accelerating Listwise Reranking: Reproducing and Enhancing FIRST](https://dl.acm.org/doi/10.1145/3726302.3730287)
 
<div class="publication-content" markdown="1">
<u>Zijian Chen</u>, Ronak Pradeep, Jimmy Lin  
</div>
<div class="publication-bottom">
<span class="publication-metadata">SIGIR 2025.</span>
<div class="publication-links">
<a href="https://dl.acm.org/doi/10.1145/3726302.3730287" class="btn-pub">Paper</a>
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
<a href="https://dl.acm.org/doi/10.1145/3726302.3730331" class="btn-pub">Paper</a> <a href="https://github.com/castorini/rank_llm" class="btn-pub">Code <span class="github-star-count" data-repo="castorini/rank_llm"></span></a>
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
