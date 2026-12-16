---
title: 'ImplicitTerrain: a Continuous Surface Model for Terrain Data Analysis'
authors:
- Haoan Feng
- Xin Xu
- Leila De Floriani
date: '2024-06-18'
publishDate: '2024-06-18'
venue_label: 'CVPR 2024 Workshop (INRV) · Oral'
publication_types:
- paper-conference
publication: '*Proceedings of the IEEE/CVF Conference on Computer Vision and Pattern
  Recognition (CVPR) Workshops*. **(Oral Presentation @ INRV Workshop)**'

abstract: 'Digital terrain models (DTMs) are pivotal in remote sensing, cartography, and landscape management, requiring accurate surface representation and topological information restoration. While topology analysis traditionally relies on smooth manifolds, the absence of an easy-to-use continuous surface model for a large terrain results in a preference for discrete meshes. Structural representation based on topology provides a succinct surface description, laying the foundation for many terrain analysis applications. However, on discrete meshes, numerical issues emerge, and complex algorithms are designed to handle them. This paper brings the context of terrain data analysis back to the continuous world and introduces ImplicitTerrain (Project homepage available at this https URL), an implicit neural representation (INR) approach for modeling high-resolution terrain continuously and differentiably. Our comprehensive experiments demonstrate superior surface fitting accuracy, effective topological feature retrieval, and various topographical feature extraction that are implemented over this compact representation in parallel. To our knowledge, ImplicitTerrain pioneers a feasible continuous terrain surface modeling pipeline that provides a new research avenue for our community.'

tags:
  - INR
  - Terrain
  - Topology
  - Geospatial
  - Neural Representation

featured: true

summary: 'ImplicitTerrain models high-resolution digital terrain continuously and differentiably with an implicit neural representation, enabling accurate surface fitting and parallel topological feature extraction directly from the compact learned model.'

url_pdf: 'https://arxiv.org/pdf/2406.00227'

links:
 - name: Blog
   url: /post/implicit-terrain-speedup/
 - name: arXiv
   url: 'https://arxiv.org/abs/2406.00227'

url_poster: 'ImplicitTerrain_poster.pdf'
url_project: 'https://fengyee.github.io/implicit-terrain/'
url_slides: 'ImplicitTerrain_slides.pdf'
---
{{% callout note %}}
Please find the project page at [https://fengyee.github.io/implicit-terrain/](https://fengyee.github.io/implicit-terrain/).
{{% /callout %}}
