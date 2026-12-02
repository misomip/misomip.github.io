---
layout: misomip2
title: MISOMIP2
permalink: /misomip2/
redirect_from:
  - /misomip2
---

<div>
<img src="{{ site.baseurl }}/img/baniere_MISOMIP2.png" width="100%" height="100%"/>
</div>

<br>

MISOMIP2 (initiated in 2019) compares ocean and coupled ice-sheet&ndash;ocean models against observations in two Antarctic regions, the Amundsen Sea (_A_) and the Weddell Sea (_W_), and tests their sensitivity to a very warm atmospheric perturbation and to changes in ice-shelf geometry. Models are welcome as they are, with standardised output variables and grids. An observational [MIPkit](/misomip2/mipkit) is provided to evaluate them.

<details class="m2-more" markdown="1">
<summary>Read the full overview</summary>

The second stage of MISOMIP activities (MISOMIP2, initiated in 2019) proposes standalone ocean experiments, as well as coupled ice-sheet--ocean experiments. Previous acronyms MISMIP+ and ISOMIP+ are discontinued, and all experiments are collectively referred to as MISOMIP2. In contrast to MISOMIP1, the new experiments use realistic geometries and forcing. The main objective of MISOMIP2 is to investigate the performance of existing ocean and coupled ice-sheet--ocean models in a range of Antarctic environments, through comparisons to observational data. We will assess the status of ice-sheet--ocean modelling as a community and identify common characteristics of models that are best able to capture observed features. As models are highly tuned based on present-day data, we will also compare their sensitivity to prescribed abrupt atmospheric perturbations leading to either very warm or slightly warmer ocean conditions compared to present-day. The approach of MISOMIP2 is to welcome contributions of models as they are, including global and regional configurations, but we request standardised variables and common grids for the outputs. We target the analysis on two specific regions, the Amundsen Sea and the Weddell Sea, since they describe two different ocean environments and have been relatively well observed compared to other areas of Antarctica. An observational MIPkit synthesizing existing ocean and ice sheet observations for a common period is provided to evaluate ocean and ice sheet models in these two regions.

The protocol paper has been published: [doi:10.5194/gmd-17-7105-2024](https://doi.org/10.5194/gmd-17-7105-2024)

</details>

## Phases and calls for contributions

MISOMIP2 runs in three phases. Each phase has its own call for contributions.

{% include misomip2_phases_table.html deadline=true %}

## Latest MISOMIP2 news

{% assign m2_posts = site.tags.misomip2 | slice: 0, 3 %}
{% for post in m2_posts %}
- {{ post.date | date_to_string }} &raquo; [{{ post.title }}]({{ site.baseurl }}{{ post.url }})
{% endfor %}

All MISOMIP news is on the [main page](/).

## Stay in touch

To register to the MISOMIP2 mailing list, send an email with "subscribe misomip2" as subject to [the registration address](mailto:sympa@services.cnrs.fr). To unsubscribe, send an email with "unsubscribe misomip2" as subject to [the registration address](mailto:sympa@services.cnrs.fr). To send an email to all registered users of the mailing list, write to [the mailing list address](mailto:misomip2@services.cnrs.fr).

**Co-chairs:** Jan De Rydt, Nicolas Jourdain, Mathias van Caspel, Yoshihiro Nakayama, Ralph Timmermann
