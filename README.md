# Vector–Scalar Portal Model for Hazma

This repository contains a Python notebook implementing the class of vector–scalar portal models described in 
Dutra, Siqueira & Venters (2025), Constraining light dark matter in vector-scalar portals with COSI and AMEGO-X ([arXiv:2508.15891](https://arxiv.org/abs/2508.15891)).

It extends the functionality of the Hazma toolkit for the indirect detection of sub-GeV dark matter:
https://github.com/LoganAMorrison/Hazma

The notebook can be used with any Python environment where Hazma is installed. It provides a ready-to-use model class and examples of how to perform indirect detection analyses within Hazma.
As a concrete example, this repository also includes input files for the COSI 2016 balloon-flight constraints used in the paper. Adapt the model class for your own portal models or custom indirect detection analyses.

## Repository Contents

> **VectorScalarPortalModel_hazma.ipynb**

* Full implementation of the vector–scalar portal model class, as described in Appendix A of ([arXiv:2508.15891](https://arxiv.org/abs/2508.15891))
* Examples of how to compute spectra, fluxes and indirect detection limits

> **cosi_2016.dat**

Energy-resolution file for the COSI 2016 balloon flight.
This file should be placed in your local Hazma installation at:
.../hazma/gamma_ray_data/energy_res/cosi_2016.dat

> **cosi2016_diffuse.dat**

Diffuse gamma-ray flux measurements for the COSI 2016 balloon flight.
This file should be placed in your local Hazma installation at:
.../hazma/gamma_ray_data/obs/cosi2016_diffuse.dat


## Inputs for indirect detection

To enable Hazma to load the COSI 2016 energy resolution and diffuse flux, add the following to
**hazma/gamma_ray_parameters.py** in your local Hazma installation:

```python
# Target information

cosi2016_diffuse_target_einasto = TargetParams(J=4.365e28, D=1.914e25, dOmega=3.209)
```

```python
# Energy resolution

_e_res_cosi_interp = _generate_interp(
    "energy_res",
    "cosi_2016.dat",
    fill_value="extrapolate", 
    bounds_error=False,
)


def energy_res_cosi(energy):
    r"""Compute the energy resolution of the Compton Spectrometer and Imager (COSI) [1]_.

    Parameters
    ----------
    energy: array-like
        Energy where the energy resoltuon should be evaluated.

    Returns
    -------
    e_res: array-like
        Energy resoluton delta_e(e) / e.

    References
    ----------
    .. [1] Beechert et al. "Calibrations of the Compton Spectrometer and Imager" 
    arXiv preprint arXiv:2203.00695 (2022).
    """
    return _e_res_cosi_interp(energy)
```

```python
# Flux measurements

# COSI observations in the search region |l| < 65, |b| < 45. 
# From Tab. 2 of Karwin+23 https://arxiv.org/pdf/2310.12206

cosi2016_diffuse_einasto = _generate_flux_measurement(
    "obs", "cosi2016_diffuse.dat", energy_res_cosi, cosi2016_diffuse_target_einasto
)
```

After adding this, Hazma will be able to load and use the COSI 2016 flux and energy–resolution data in the same way as its other built-in telescopes.

If you have any feedback about this implementation or need help using the notebook, feel free to open an issue or write to mdutrava@mail.nasa.gov

## Citing

If you use this notebook, the model implementation, or the COSI 2016 processing scripts in academic work, please cite:

```
@article{Dutra:2025cwn,
    author = "Dutra, Ma{\'\i}ra and Siqueira, Clarissa and Venters, Tonia M.",
    title = "{Constraining light dark matter in vector-scalar portals with COSI and AMEGO-X}",
    eprint = "2508.15891",
    archivePrefix = "arXiv",
    primaryClass = "hep-ph",
    month = "8",
    year = "2025"
}
```
