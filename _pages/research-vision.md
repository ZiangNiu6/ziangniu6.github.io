---
layout: single
title: "Research Vision"
permalink: /research-vision/
author_profile: true
---

**Which effects can a large experiment reliably detect?** I work backward from the discoveries scientists hope to make. I study how much evidence each claim requires and how to design experiments that can provide it.

A single-cell CRISPR screen can measure hundreds of thousands of cells and still leave us with a small-sample problem. Few cells may carry a particular perturbation, and the gene of interest may be expressed only rarely. A single screen can involve thousands of tests for such effects.

In this setting, experimental design and statistical inference are closely linked. To decide how many cells to measure, we need to anticipate the threshold for discovery after accounting for multiple testing. To trust a finding near that threshold, we need to know how accurately our methods can assess very small tail probabilities from sparse data.

Three priorities guide how I approach these problems.

<figure class="research-vision-diagram">
  <img src="{{ '/images/research-vision-venn.svg' | relative_url }}?v={{ site.time | date: '%s' }}" width="600" height="540" alt="Impact and adoption at the intersection of statistical innovation, scientific importance, and practical utility.">
</figure>

**Statistical Innovation.** My work on resampling separates two sources of error. In [conditional independence testing](https://arxiv.org/abs/2211.14698), my collaborators and I studied when a test can control false positives if we estimate the resampling distribution from the same data we use for testing. A second challenge is computational. Estimating a very small p-value can require millions of draws. In [spaCRT](https://arxiv.org/abs/2407.08911), we replaced repeated sampling with a saddlepoint approximation and derived bounds on its relative error that quantify the role of sparsity.

**Scientific Importance.** I start by asking what a scientist would do differently with a better statistical answer. Should a lab with a fixed budget measure more cells or sequence each cell more deeply? To help scientists make that choice, my collaborators and I developed [PerturbPlan](https://katsevich-lab.github.io/perturbplanApp/), which uses pilot data to compare the power and cost of alternative designs.

**Practical Utility.** I treat software development as part of statistical research. In PerturbPlan, the speed of our analytical power calculation lets scientists vary the effect size they hope to detect and immediately see how the recommended design changes. As AI tools make sophisticated analyses easier to run, I want my [software]({{ '/software/' | relative_url }}) to make the assumptions behind a recommendation just as easy to examine.

My goal is to help scientists answer a practical question while they can still change the design. *With the budget we have and the statistical test we plan to use, how small an effect can we reliably detect?*
