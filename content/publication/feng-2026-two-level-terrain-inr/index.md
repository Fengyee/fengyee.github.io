---
title: 'Amortized Two-Level Implicit Neural Representations for Terrain Storage and Analysis'
authors:
- Haoan Feng
- Xin Xu
- Leila De Floriani

highlight_name: true

date: '2026-12-12'
publishDate: '2026-12-12'
publication_types:
- article-journal
publication: 'Under review at *ACM Transactions on Spatial Algorithms and Systems* (TSAS)'
publication_short: 'Under review at *ACM TSAS*'

abstract: 'Gridded digital elevation models (DEMs) are distributed as tiles, which are stored and transmitted as files and analyzed, for instance for slope and critical points, on a surface smoothed to a coarser scale. Implicit neural representations (INRs) represent a tile by a continuous surface with analytic derivatives, and amortized INRs obtain this surface for a new tile from a shared network, in a single forward pass or a few gradient steps, instead of fitting a network to each tile. As we show in this paper, however, the best amortized INRs are not consistently more accurate than a raster codec once their latents are written into entropy-coded files. Their files also lack a separately decodable part, so that even an analysis at a coarse scale must read and decode the whole file and then smooth the result. We propose an amortized two-level INR, in which a feed-forward pass of a shared model converts a tile into a smoothed shape field with analytic derivatives and a geometry field that restores the remaining detail, more than two orders of magnitude faster than fitting a network to the tile to the same accuracy. Both fields are entropy-coded into one file whose first part can be decoded separately into the shape field. On a DEM dataset curated from 13 public sources of various ground sampling distances, our files are more accurate than those of the raster codecs SZ3 and LERC and of prior amortized INRs of the same size, from 2.8 to 6.5 KB per tile, with a peak signal-to-noise ratio 3.5–6.0 dB above that of SZ3. A topological terrain analysis shows that the shape field decoded from the first part alone recovers the significant critical points of the smoothed tile with an F1 score of 0.96, and the shape fields of adjoining tiles can be decoded jointly into one surface that is continuous across tile boundaries.'

tags:
  - INR
  - Terrain
  - Geospatial
  - Neural Representation
  - Amortized Representation
  - Compression
  - Topology

featured: true

summary: 'An amortized two-level INR that converts a DEM tile, in a feed-forward pass of a shared model, into a smoothed shape field and a geometry field, entropy-coded into one file whose first part can be decoded separately into the shape field; at 2.8 to 6.5 KB per tile, these files are more accurate than those of SZ3, LERC and prior amortized INRs of the same size.'

url_pdf: 'https://arxiv.org/pdf/2612.20351'
url_project: 'https://fengyee.github.io/two-level-terrain-inr/'
links:
  - name: arXiv
    url: 'https://arxiv.org/abs/2612.20351'
---

{{% callout note %}}
**Under review at *ACM Transactions on Spatial Algorithms and Systems* (TSAS).** This is the journal extension of our ACM SIGSPATIAL 2026 poster paper <a href="/publication/feng-2026-amortized-terrain/">Rethinking Amortized Neural Representations for High-Resolution Terrain Elevation Data</a>.
{{% /callout %}}
