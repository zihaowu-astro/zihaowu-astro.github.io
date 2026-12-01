---
title: "Software"
permalink: /code/
layout: splash
classes:
  - wide-figures
---
## Dense-Shutter Spectroscopy

<div class="entry-row" markdown="1">
<div class="entry-text" markdown="1">

[Paper](https://arxiv.org/abs/2609.35423)

A Bayesian pipeline for source–line association in JWST/NIRSpec dense-shutter spectroscopy, an observing mode that allows spectra to overlap on the detector and increases the multiplexing by up to a factor of ten relative to standard MSA configurations. Emission lines are assigned to sources using redshift consistency, cross-dispersion position, and line shifts between gratings of different resolution. In JADES-based simulations with ~2000 sources per pointing, the pipeline recovers redshifts for ~1800 sources with 98% accuracy ([Wu et al. 2026](https://arxiv.org/abs/2609.35423)).

</div>
<div class="entry-fig" markdown="1">

{% include figure
   image_path="/assets/fig/DSS-MSA-WFSS.png"
   alt="Sources with detected spectra under NIRSpec dense-shutter spectroscopy, conventional NIRSpec MSA spectroscopy, and NIRCam WFSS"
   caption="Sources with detected spectra (green) in the same field for NIRSpec dense-shutter spectroscopy (left), conventional NIRSpec MSA spectroscopy (middle), and NIRCam WFSS (right). Gray points are sources not observed or not detected." %}

</div>
</div>

## [NMFwisp](https://zihaowu-astro.github.io/NMFwisp/)

<div class="entry-row" markdown="1">
<div class="entry-text" markdown="1">

[GitHub](https://github.com/zihaowu-astro/NMFwisp) · [Documentation](https://zihaowu-astro.github.io/NMFwisp/) · `pip install nmfwisp`

NMFwisp removes wisps, scattered-light artifacts in JWST/NIRCam imaging whose morphology varies between exposures and is therefore not fully captured by the single STScI template. Each wisp is modeled as a combination of components derived by non-negative matrix factorization. The package is part of the JADES reduction pipeline and can be applied to any NIRCam program ([Wu et al. 2026](https://iopscience.iop.org/article/10.3847/1538-3881/ae8254)).

</div>
<div class="entry-fig" markdown="1">

{% include figure
   image_path="/assets/fig/wisp_model.gif"
   alt="Wisp removal in a JWST/NIRCam image"
   caption="A NIRCam image affected by a wisp (top left), the NMF model (top right), and the residuals after subtracting the STScI template (bottom left) and the NMF model (bottom right)." %}

</div>
</div>

## [hMPT](https://github.com/zihaowu-astro/hMPT)

<div class="entry-row" markdown="1">
<div class="entry-text" markdown="1">

[GitHub](https://github.com/zihaowu-astro/hMPT)

hMPT optimizes target placement for the JWST/NIRSpec MSA by searching the pointing and position angle jointly and refining the best grid solutions off the grid, which increases the number of targets in open shutters. Faint sources can be prioritized toward shutter centers to preserve throughput. The sky-to-shutter projection follows [eMPT](https://github.com/esdc-esac-esa-int/eMPT_v1). Developed with Daniel Eisenstein and Samuel McCarty.

</div>
<div class="entry-fig" markdown="1">

{% include figure
   image_path="/assets/fig/software/hmpt.webp"
   alt="Optimized JWST/NIRSpec MSA configuration"
   caption="An optimized MSA configuration. Green points are targets in open shutters; gray points are candidates that could not be placed." %}

</div>
</div>

## [jwst-schedulability](https://wuzihao.site/jwst-schedulability/)

<div class="entry-row" markdown="1">
<div class="entry-text" markdown="1">

[Web app](https://wuzihao.site/jwst-schedulability/) · [GitHub](https://github.com/zihaowu-astro/jwst-schedulability)

A web application for JWST observation planning. For a given target, it computes the visibility windows together with the nominal V3 position angle, allowed roll, and NIRSpec aperture position angle, and displays the field of regard on a rotatable celestial sphere. It is intended for program scoping and MSA position-angle selection prior to APT. Developed with Claude Code.

</div>
<div class="entry-fig" markdown="1">

{% include figure
   image_path="/assets/fig/software/jwst-schedulability.webp"
   alt="JWST field of regard visualization"
   caption="The field of regard on 2027 September 9 for a target in GOODS-S, with position angles and visibility windows listed in the side panel." %}

</div>
</div>

## [cosmo-calc](https://wuzihao.site/cosmo-calc/)

<div class="entry-row" markdown="1">
<div class="entry-text" markdown="1">

[Web app](https://wuzihao.site/cosmo-calc/) · [GitHub](https://github.com/zihaowu-astro/cosmo-calc)

A web-based cosmology calculator for flat ΛCDM, designed for high-redshift applications and modeled on [Ned Wright's Cosmology Calculator](https://astro.ucla.edu/~wright/CosmoCalc.html). It computes ages, distances, volumes, and angular scales as functions of redshift, includes radiation, and agrees with Astropy to better than 0.01% for *z* ≤ 20. Developed with Claude Code.

</div>
</div>
