---
title: Projects
nav:
  order: 2
  tooltip: Software, datasets, and more
---

# {% include icon.html icon="fa-solid fa-wrench" %}Projects

Many biological systems involve the interaction of large numbers of different components, and many of biology’s most pressing questions involve understanding properties that emerge out of this complexity. These questions include, “How do combinations of different microbial species result in community stability?”, “How do different genetic variants combine to give resistance or susceptibility to disease?”, and “How do RNA expression levels give rise to different cell types?”. Answering questions like these will require numbers of experiments commensurate with the complexity of the systems being studied. The Cira lab is developing technologies to enable new scales of experimental throughput and using them to untangle complex biological systems. 


{% include section.html %}

## Featured

{% include list.html component="card" data="projects" filter="group == 'featured'" %}

{% include section.html %}

## More

{% include list.html component="card" data="projects" filter="!group" style="small" %}
