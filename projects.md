---
title: Projects
permalink: /projects
description: Open-source work by Paul Greenwood, including upstream contributions to Firefox, PyHealth, and Hermit OS, clinical model evaluation, data leakage testing, FHIR retrieval, and Rust dependency auditing.
---

<header class="page-header">
    <h1>Projects</h1>
    <p class="lede">Open-source work on clinical model evaluation, data leakage, retrieval over health records, and auditing third-party code, plus contributions upstream.</p>
</header>

<section id="upstream">
    <h2>Upstream contributions</h2>
    <ul class="list">
        <li><a href="https://bugzilla.mozilla.org/show_bug.cgi?id=2097547">Mozilla Firefox</a> <time class="meta" datetime="2026-12">Dec 2026</time> <span class="meta">Landed. A C++ code cleanup in SpiderMonkey, Firefox's JavaScript engine, shipping in Firefox 164.</span></li>
        <li><a href="https://github.com/sunlabuiuc/PyHealth/pull/1885">PyHealth</a> <time class="meta" datetime="2026-12">Dec 2026</time> <span class="meta">Pull request open. Automated data leakage checks for the clinical ML library's benchmark tasks, run on all five MIMIC-IV leaderboard tasks using the 100-patient demo data.</span></li>
        <li><a href="https://github.com/hermit-os/uhyve/pull/1531">Hermit OS</a> <time class="meta" datetime="2026-12">Dec 2026</time> <span class="meta">Pull requests open. A fix for an ARM64 boot crash in the Uhyve hypervisor, and <a href="https://github.com/hermit-os/kernel/pull/2889">TCP keepalive support</a> for the Rust unikernel.</span></li>
        <li><a href="https://github.com/mozilla/glean.js/pull/2124">Mozilla Glean.js</a> <time class="meta" datetime="2026-11">Nov 2026</time> <span class="meta">Pull request open. Moves browser tests to W3C capabilities so the project can drop a patched dependency.</span></li>
    </ul>
</section>

<article class="project" id="sepsis-early-warning">
    <h2>sepsis-early-warning</h2>
    <p class="meta">Python &middot; Research</p>
    <p>Early sepsis prediction from 40,336 ICU admissions at two hospital systems (PhysioNet/CinC 2019), built to measure the failures instead of asserting their absence. AUROC is 0.82 in testing and 0.80 at the second hospital, but moving the model from medical to surgical ICU costs almost no AUROC and 91% of its clinical value. Discrimination and the operating point fail independently, and a single external AUROC column hides both. The pipeline enforces admission-level splits and strictly causal features, commits the leakage mistake deliberately to measure what it would have bought, and pins every published number to a regression check.</p>
    <p class="links"><a href="https://github.com/poglesbyg/sepsis-early-warning">Code</a> <a href="/blog/2026/08/28/your-model-transferred-your-alerts-didnt/">Write-up</a></p>
</article>

<article class="project" id="nopeek">
    <h2>nopeek</h2>
    <p class="meta">Python &middot; PyPI</p>
    <p>Tests whether a data pipeline leaks future information into model features, so "no leakage" is a test result instead of an assertion.</p>
    <p class="links"><a href="https://github.com/poglesbyg/nopeek">Code</a></p>
</article>

<article class="project" id="fhir-rag">
    <h2>fhir-rag</h2>
    <p class="meta">Python &middot; Research</p>
    <p>Answers questions over FHIR patient records and cites the exact source record behind each answer, so a reader can check the claim instead of trusting it. Built and tested on synthetic data.</p>
    <p class="links"><a href="https://github.com/poglesbyg/fhir-rag">Code</a></p>
</article>

<article class="project" id="lab-submission-rag">
    <h2>lab_submission_rag</h2>
    <p class="meta">Python &middot; Pipeline</p>
    <p>Extracts lab submission forms, PDFs and Word files, into seven structured categories, with confidence scoring on the extractions.</p>
    <p class="links"><a href="https://github.com/poglesbyg/lab_submission_rag">Code</a></p>
</article>

<article class="project" id="capscan">
    <h2>capscan</h2>
    <p class="meta">Rust &middot; crates.io</p>
    <p><code>cargo update</code> can silently hand a dependency new abilities: a build script, a new <code>unsafe fn</code>, a socket. capscan does a structural pass over a crate's source and reports what capabilities changed between two versions, so you know before you approve the update. Ships as a cargo subcommand, plus an MCP server (<a href="https://github.com/poglesbyg/capscan-mcp">capscan-mcp</a>) for agent-driven audits and a scheduled <a href="https://poglesbyg.github.io/capscan-leaderboard/">public tracker</a> of capability drift across the top 100 Rust crates.</p>
    <p class="links"><a href="https://github.com/poglesbyg/capscan">Code</a> <a href="/blog/2026/07/31/whats-actually-in-the-top-100-rust-crates/">Write-up</a></p>
</article>

<article class="project" id="decidex">
    <h2>decidex</h2>
    <p class="meta">TypeScript &middot; npm</p>
    <p>AI coding tools forget everything between sessions. decidex extracts engineering decisions from git history and surfaces them in <code>CLAUDE.md</code>, Cursor rules, and GitHub Copilot instructions, so agents know what's already been decided, what's been rejected, and why.</p>
    <p class="links"><a href="https://github.com/poglesbyg/decidex">Code</a></p>
</article>

<article class="project" id="tracelet">
    <h2>tracelet</h2>
    <p class="meta">Rust &middot; crates.io</p>
    <p>A minimal, embeddable Rust tracer built on the <code>#[tracing::instrument]</code> spans you already use, without pulling in the OpenTelemetry dependency tree: 42 dependencies against 97 for the OpenTelemetry setup.</p>
    <p class="links"><a href="https://github.com/poglesbyg/tracelet">Code</a></p>
</article>

<article class="project" id="stillpoint">
    <h2>Stillpoint</h2>
    <p class="meta">Swift &middot; macOS app</p>
    <p>A meditation timer and mindfulness bell that lives in the Mac menu bar. Timed sits with interval bells, a history of streaks and minutes sat, and an optional bell through the day at irregular intervals so it doesn't fade into background noise. Free and open source, and installable with Homebrew.</p>
    <p class="links"><a href="https://github.com/poglesbyg/MindfulBell">Code</a> <a href="/stillpoint/">Download &amp; support</a></p>
</article>
