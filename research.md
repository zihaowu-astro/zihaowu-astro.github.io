---
title: "Research"
permalink: /research/
layout: splash
---

<h1>Research</h1>

I study the formation of the first galaxies, their connection to dark matter halos, and observational techniques that extend the reach of JWST.

## 1. High-Redshift Galaxies at Cosmic Dawn

We identified a candidate galaxy overdensity at *z* ≈ 10.5, 500 Myr after the Big Bang, in JADES GOODS-S ([Wu et al. 2026a](https://iopscience.iop.org/article/10.3847/1538-4357/ae7723)). The structure accounts for half of the star formation at *z* = 10–12 in the field, suggesting that a substantial fraction of early galaxies assembled in overdense environments. Our JWST/NIRSpec (Cycle 5) and ALMA (Cycle 13) programs will confirm the structure spectroscopically and characterize its ionized bubble, halo mass, gas content, and metal enrichment.

We also led the analysis of ultra-deep JWST observations of JADES-GS-z14-1 (*z* = 13.86), one of the most distant galaxies known ([Wu et al. 2025](https://iopscience.iop.org/article/10.3847/1538-4357/ae01a1)). The data combine a 70-hour MIRI exposure with NIRCam imaging and NIRSpec spectroscopy. The galaxy shows only weak metal lines, unlike the luminous population at *z* > 10.

## 2. Dynamical Halo Masses in the Early Universe

Linking early galaxies to their dark matter halos provides a direct test of galaxy formation models. We developed a dynamical estimator of halo mass based on galaxy pairs: for pairs separated by roughly a virial radius, the relative velocity traces the total halo mass ([Wu et al. 2026b](https://arxiv.org/abs/2609.17756)). Applying it to JADES [O III] spectroscopy at *z* = 6–8, we constrain the stellar-to-halo mass relation and find high stellar-to-halo mass ratios, suggesting enhanced star formation efficiency at high redshift.

## 3. JWST Observing Techniques

Dense-shutter spectroscopy with JWST/NIRSpec increases the multiplexing by up to a factor of ten over standard MSA configurations. It deliberately allows spectra to overlap on the detector; each emission line is then assigned to its source using observations in four gratings, whose different spectral resolutions shift the line positions on the detector. Our source–line association pipeline recovers the correct assignment for nearly all sources in simulated observations ([Wu et al. 2026c](https://arxiv.org/abs/2609.35423)).

In imaging, wisps are severe scattered-light artifacts in JWST/NIRCam data. Because their morphology varies between exposures, subtraction with the STScI single template may leave significant residuals. We model each wisp as a combination of components learned from the data with non-negative matrix factorization ([Wu et al. 2026d](https://iopscience.iop.org/article/10.3847/1538-3881/ae8254)). The method is part of the JADES reduction pipeline and is publicly available as [`NMFwisp`](/code/).
