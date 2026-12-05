---
layout: profile
permalink: /
title: ""
excerpt: "Runjiu Chen studies the genetics of body size and the use of plasma proteins to predict stroke at the Johns Hopkins Bloomberg School of Public Health."
redirect_from:
  - /about/
  - /about.html
---

<section class="profile" id="about-me" aria-labelledby="profile-name">
  <div>
    <h1 id="profile-name">Runjiu “Clay” Chen</h1>
    <p class="position">ScM student in Epidemiology</p>
    <p class="intro">I study how genetic associations with body size differ across traits and between women and men, and whether measuring proteins in blood can help predict stroke.</p>
    <div class="contact" aria-label="Contact and profiles">
      <a href="mailto:{{ site.author.email }}">Email</a>
      <a href="{{ site.author.googlescholar | escape }}">Google Scholar</a>
      <a href="https://github.com/{{ site.author.github }}">GitHub</a>
    </div>
  </div>
  <aside class="profile-note" aria-label="Affiliation">
    <img class="portrait" src="{{ '/images/bloomberg-magnolias.jpg' | relative_url }}" alt="White magnolia blossoms in front of the Bloomberg School of Public Health" width="533" height="560" fetchpriority="high">
    <p>Johns Hopkins Bloomberg<br> School of Public Health (BSPH)<span>{{ site.author.location }}</span></p>
  </aside>
</section>

<section class="chapter" id="research-experience" aria-labelledby="research-heading">
  <div class="chapter-heading"><h2 id="research-heading">Research Experience</h2></div>
  {% for project in site.data.research %}
  <article class="study">
    <h3 class="study-title">{{ project.title | escape }}</h3>
    <div class="study-note">
      {% if project.dates %}<p class="record-label">{{ project.dates | escape }}</p>{% endif %}
      <p>Supervised by</p>
      <ul class="supervisors">
        {% for supervisor in project.supervisors %}
        <li>
          <em>{{ supervisor.name | escape }}</em>
          <span>{{ supervisor.affiliation | escape }}</span>
        </li>
        {% endfor %}
      </ul>
    </div>
    <ul class="project-points">
      {% for point in project.points %}
      <li>{{ point | escape }}</li>
      {% endfor %}
    </ul>
  </article>
  {% endfor %}
</section>

<section class="chapter" id="publications" aria-labelledby="publications-heading">
  <div class="chapter-heading"><h2 id="publications-heading">Publications</h2></div>
  <article class="publication">
    <figure class="publication-note">
      <span>2025</span><cite>Quantitative Biology</cite>
      <a class="figure-link" href="{{ '/images/cell-lineage-tracing-figure-1.jpg' | relative_url }}" aria-label="View the full-size cell lineage tracing workflow figure"><img loading="lazy" width="2128" height="1201" src="{{ '/images/cell-lineage-tracing-figure-1.jpg' | relative_url }}" alt="Workflow of computational cell lineage tracing: cell labeling, data collection, trajectory inference, and lineage reconstruction and visualization."></a>
      <figcaption>Cell lineage tracing workflow · Wiley</figcaption>
    </figure>
    <div>
      <h3><a href="https://doi.org/10.1002/qub2.70006">Cell lineage tracing: Methods, applications, and challenges</a></h3>
      <p class="authors">Shanjun Mao, Chenyang Zhang, <strong>Runjiu Chen</strong>, Shan Tang, Xiaodan Fan, Jie Hu.</p>
      <p class="citation">Review · 13(4), e70006</p>
    </div>
  </article>
  <article class="publication">
    <figure class="publication-note">
      <span>2024</span><cite>Briefings in Bioinformatics</cite>
      <a class="figure-link" href="{{ '/images/sample.jpg' | relative_url }}" aria-label="View the full-size STW-MD method figure"><img loading="lazy" width="624" height="408" src="{{ '/images/sample.jpg' | relative_url }}" alt="STW-MD weights gene expression by brain region and stage before applying multistep decision trees."></a>
      <figcaption>STW-MD method overview</figcaption>
    </figure>
    <div>
      <h3><a href="https://doi.org/10.1093/bib/bbae051">STW-MD: a novel spatio-temporal weighting and multi-step decision tree method for considering spatial heterogeneity in brain gene expression data</a></h3>
      <p class="authors">Shanjun Mao, Xiao Huang, <strong>Runjiu Chen</strong>, Chenyang Zhang, Yizhu Diao, Zongjin Li, Qingzhe Wang, Shan Tang, Shuixia Guo.</p>
      <p class="citation">25(2), bbae051 · <a href="https://pubmed.ncbi.nlm.nih.gov/38385881/">PubMed</a></p>
    </div>
  </article>
</section>

<section class="chapter" id="teaching" aria-labelledby="teaching-heading">
  <div class="chapter-heading"><h2 id="teaching-heading">Teaching</h2></div>
  <div class="record">
    <p class="record-label">Teaching assistant</p>
    <ul class="entries">
      <li><strong>Epidemiologic Methods 2</strong> (340.752)<small>Johns Hopkins Bloomberg School of Public Health · Nov – Dec 2026</small></li>
      <li><strong>Epidemiologic Inference in Public Health I</strong> (340.721)<small>Johns Hopkins Bloomberg School of Public Health · Sep – Nov 2026</small></li>
      <li><strong>Methods of Statistics</strong><small>Hunan University · Jun – Sep 2023</small></li>
    </ul>
  </div>
</section>

<section class="chapter" id="background" aria-labelledby="background-heading" markdown="1">
<div class="chapter-heading"><h2 id="background-heading">Background</h2></div>

<div class="record" id="education"><h3 class="record-label">Education</h3><div markdown="1">

I earned my B.S. in Statistics at Hunan University and studied statistics and computer science through the Berkeley International Student Program. My earlier work on brain gene expression and single-cell trajectories sparked my interest in using statistical methods to interpret molecular data.

- **Johns Hopkins University**, Bloomberg School of Public Health · ScM in Epidemiology, Genetic Epidemiology track. Aug 2025 – Jul 2027 (expected).
- **Hunan University**, School of Finance and Statistics · B.S. in Statistics. Sep 2021 – Jul 2025.
- **University of California, Berkeley** · Berkeley International Student Program in Statistics and Computer Science. Jan – Jul 2024.

</div></div>
<div class="record" id="presentations-and-thesis"><h3 class="record-label">Presentation &amp; thesis</h3><div markdown="1">

- **Conference presentation, 2026** · Runjiu Chen. *Genetic associations with body size and fat distribution in adults: shared patterns across traits and differences in adults aged 50 years or younger.* Johns Hopkins University Genetics Research Day.
- **Undergraduate thesis, 2025** · Runjiu Chen. *LASSO-augmented SEM-random forest modeling for interpretable depression risk stratification in patients with type 2 diabetes.* Hunan University.

</div></div>
<div class="record" id="honors-and-awards"><h3 class="record-label">Honors &amp; awards</h3><div markdown="1">

- *Oct 2024* · Undergraduate International Special Scholarship, Hunan University (top 0.5%).
- *Sep 2023* · Second Prize, Hunan Division, Chinese Mathematics Competitions for College Students.
- *Sep 2023* · School First Class Scholarship, Hunan University (top 3%).
- *Feb 2023* · Meritorious, American College Mathematical Modeling Contest.
- *Oct 2022* · National Third Prize, Contemporary Undergraduate Mathematical Contest in Modeling.
- *Sep 2022* · National Scholarship, Ministry of Education of China (top 1.5%).
- *Sep 2021* · MI Social Endowment Scholarship, Hunan University.

</div></div>
<div class="record" id="skills"><h3 class="record-label">Skills</h3><div markdown="1">

- **Programming:** R, Python, C++, SQL, Linux/Unix.
- **Statistical computing:** Convex optimization, numerical linear algebra, gradient-based optimization, coordinate descent, Monte Carlo simulation, bootstrap, regularization, and high-dimensional statistical modeling.
- **Machine learning:** PyTorch, TensorFlow/Keras, scikit-learn, neural networks, and representation learning.

</div></div>
<div class="record" id="internships"><h3 class="record-label">Internship</h3><div markdown="1">

**Data Analyst Intern, Sandalwood Advisors** · Feb – May 2025

I used Python and MySQL to clean and transform business data and maintained the workflows that supplied data for analysis and reporting.

</div></div>
</section>
