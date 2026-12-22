---
layout: default
---

<section class="intro">
    <img class="avatar" src="/assets/images/paul-greenwood-headshot-192.jpg" alt="" width="72" height="72" fetchpriority="high">
    <h1>Paul Greenwood</h1>
    <p class="lede">Clinical ML evaluation. I test whether health data and models hold up before anyone depends on them.</p>
    <p>A model that scores well can still fail where it's used: at a new hospital, at its alert threshold, or because its features quietly read the future. I test for those failures first. I built the <a href="/projects#upstream">data leakage checks</a> now merged into PyHealth, a clinical ML library, and moved a <a href="/projects#sepsis-early-warning">sepsis model</a> from a medical to a surgical ICU, where its AUROC barely changed but its clinical utility at the same alert threshold fell from 0.47 to 0.09.</p>
    <p>The background is clinical data. At UNC Chapel Hill's School of Medicine I built LLM and clinical NLP tools on Epic, FHIR, and HL7, a readmission risk model, and genomics pipelines, evaluated AI vendors, and earned an MPS in Biomedical and Health Informatics. I'm now a data scientist on a USDA Forest Service contract, building ML pipelines and RAG systems for Hurricane Helene recovery.</p>
</section>

<section>
    <h2>Writing</h2>
    <ul class="list">
        {% for post in site.posts limit: 3 %}
        <li>
            <a href="{{ post.url | relative_url }}">{{ post.title }}</a>
            <time class="meta" datetime="{{ post.date | date_to_xmlschema }}">{{ post.date | date: "%b %Y" }}</time>
        </li>
        {% endfor %}
    </ul>
    <p><a href="/blog">All writing &rarr;</a></p>
</section>

<section>
    <h2>Projects</h2>
    <ul class="list">
        <li><a href="/projects#sepsis-early-warning">sepsis-early-warning</a> <span class="meta">Sepsis prediction on 40,336 ICU admissions from two hospital systems, built to measure its own failures.</span></li>
        <li><a href="/projects#nopeek">nopeek</a> <span class="meta">Checks that a data pipeline never reads the future, by hiding later data and rerunning your real code.</span></li>
        <li><a href="/projects#fhir-rag">fhir-rag</a> <span class="meta">Answers questions over FHIR patient records and cites the exact record behind each answer.</span></li>
    </ul>
    <p>Upstream, I've had changes merged into Firefox's JavaScript engine, PyHealth, the Hermit OS kernel, and uutils coreutils, with <a href="/projects#upstream">more pull requests open</a> there and in Glean.js.</p>
    <p><a href="/projects">All projects &rarr;</a></p>
</section>

<section>
    <h2>Experience</h2>
    <p>For the Forest Service I build Python pipelines that rank more than 1,900 damaged road segments in the Pisgah and Nantahala for recovery work, RAG systems and MCP integrations that let staff search agency records in plain language, and the OCR pipeline that feeds them scanned survey documents. I hold a Public Trust clearance.</p>
    <p>At UNC Chapel Hill's School of Medicine I moved from research program management to building. I ran the bioinformatics core and its budgets, built genomics pipelines for the NCGenes program on UNC's Longleaf cluster, built LLM and clinical NLP tools on Epic, FHIR, and HL7, and developed a hospital readmission risk model. I also evaluated AI vendors, led AI pilots, and wrote the data governance framework that covered them, including data classification, stewardship, and access controls. Before that I managed more than 20 concurrent research projects under IRB and HIPAA requirements.</p>
    <ul class="list">
        <li>Data Scientist <span class="meta">Leading Solutions, LLC, for the USDA Forest Service, National Forests in North Carolina &middot; Nov 2025&ndash;present</span></li>
        <li>Product Manager &amp; Developer <span class="meta">UNC Chapel Hill School of Medicine &middot; Jan 2023&ndash;Nov 2025</span></li>
        <li>Project Manager <span class="meta">UNC Chapel Hill School of Medicine &middot; Apr 2020&ndash;Jan 2023</span></li>
        <li>Program Coordinator <span class="meta">UNC Chapel Hill School of Medicine &middot; Jul 2019&ndash;Apr 2020</span></li>
    </ul>
</section>

<section>
    <h2>Education</h2>
    <ul class="list">
        <li>MPS, Biomedical and Health Informatics <span class="meta">UNC Chapel Hill &middot; 2025</span></li>
        <li>Post-Baccalaureate Certificate, Biochemistry <span class="meta">UNC Greensboro &middot; 2019</span></li>
        <li>BA, English <span class="meta">UNC Chapel Hill &middot; 2017</span></li>
    </ul>
</section>

<section>
    <h2>Publications</h2>
    <ul class="list">
        <li><a href="https://doi.org/10.1017/cts.2026.10696">Expanding access to genomic analysis and reporting in research studies: The GENYSIS research core</a> <span class="meta">Foss KS, et al. (coauthor, as Greenwood P) &middot; <em>Journal of Clinical and Translational Science</em>, 2026</span></li>
        <li><a href="https://doi.org/10.1038/s41586-021-03312-w">SARS-CoV-2 infection is effectively treated and prevented by EIDD-2801</a> <span class="meta">Wahl A, et al. (coauthor, as Grant P) &middot; <em>Nature</em>, 2021</span></li>
    </ul>
</section>
