---
layout: page
permalink: /publications/
title: Publications
description: Publications, conference proceedings, and manuscripts under review or in preparation.
nav: true
nav_order: 2
---

<!-- _pages/publications.md -->

<p>Also available on <a href="https://scholar.google.com/citations?user=WpQc1IQAAAAJ&hl=en" target="_blank">Google Scholar</a>.</p>

{% include bib_search.liquid %}

<div class="publications">

<h2>Journals</h2>
{% bibliography --group_by none --query @article %}

<h2>Conference Proceedings</h2>
{% bibliography --group_by none --query @inproceedings %}

<h2>Under Review and In Preparation</h2>
{% bibliography --group_by none --query @unpublished %}

</div>
