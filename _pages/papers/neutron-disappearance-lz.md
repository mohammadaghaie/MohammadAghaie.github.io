---
layout: page
title: "Neutron disappearance and the LZ nuclear recoil event"
description: "M. Aghaie, A. Strumia · preprint, 2026"
permalink: /publications/neutron-disappearance-lz/
nav: false
giscus_comments: true
---

<div class="publications">
{% bibliography --group_by none --query @*[key=Aghaie:2026neutron] %}
</div>

<p class="paper-media"><i class="fa-regular fa-newspaper"></i> <strong>In the media:</strong> <a href="https://www.scientificamerican.com/article/was-2026-the-year-we-finally-found-dark-matter/" target="_blank" rel="noopener"><em>Scientific American</em>, “Was 2026 the year we finally found dark matter?”</a> (28 December 2026)</p>

<h4 class="paper-abstract-title">Abstract</h4>

<p class="paper-abstract">The LZ experiment reported a nuclear recoil with anomalous energy ER=248 keV, around the typical neutron motion in xenon. This motivates interpreting the event as the disappearance of a bound neutron, either through spontaneous decay or a dark-matter-induced reaction. If the energy released is large, the predicted recoil spectrum is broad around the observed value; only ∼10% of xenon events avoid extra nuclear activity; the disappearance rate is target-independent and mildly constrained by oxygen experiments. In the special case of near-threshold DM-induced neutron disappearance, it can be open in xenon and closed in oxygen, the quiet fraction rises to ∼30%, the recoil spectrum turns into lines.</p>

<h4 class="paper-abstract-title" id="notes">The story behind the paper</h4>

Last week, while reading papers about the new LZ result, I kept seeing the same number: **248 keV**.

At some point on Thursday, I thought: this number looks very familiar.

I remembered a paper I had read some time ago pointing out that bound neutrons in heavy nuclei typically carry momenta of order 250 MeV. If such a neutron suddenly disappears, that momentum is inherited by the residual xenon nucleus. A quick back-of-the-envelope estimate gives a nuclear recoil of about 250 keV, remarkably close to the 248 keV event reported by LZ.

On Saturday night I emailed Alessandro Strumia with the idea and my calculations. We started exchanging calculations and drafts, and by Monday evening we had most of a paper. 🙂

<div style="max-width: 520px; margin: 1.5rem auto;">
{% include figure.liquid loading="lazy" path="assets/img/publication_preview/lz_event.png" class="img-fluid rounded z-depth-1" zoomable=true caption="A bound neutron disappears inside a xenon nucleus; the daughter nucleus recoils and produces a scintillation signal." %}
</div>

We explore whether the 248 keV LZ nuclear recoil event could originate from the disappearance of a bound neutron, either through spontaneous neutron decay or through a dark-matter-induced reaction.

A particularly interesting possibility occurs for near-threshold, DM-induced neutron disappearance: the process can be kinematically open in xenon while remaining closed in oxygen, and the nuclear recoil spectrum turns from a broad distribution into characteristic lines.

Whether or not this event ultimately has anything to do with neutron disappearance, this was a fun reminder of why unexpected experimental events are worth staring at carefully, and why sometimes recognizing a familiar number is enough to start a new calculation.

<p class="paper-discuss-note">
  Questions, comments or ideas about this paper? Leave a reaction or a comment below. You need a free
  <a href="https://github.com/signup">GitHub account</a> to take part. <a href="{{ '/publications/' | relative_url }}">← All publications</a>
</p>

<script src="{{ '/assets/js/paper-links.js' | relative_url }}"></script>
