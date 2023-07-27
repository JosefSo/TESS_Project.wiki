Here is a draft wiki overview for the TESS photometric analysis project:

# TESS Photometry Analysis Wiki

## Overview

This project performs aperture photometry on TESS images to generate light curves for exoplanet and stellar variability studies.

## Data

The main data used is:

- TESS Full Frame Images (FFIs) - 30 min cadence images from TESS mission. 
- TESS Input Catalog - Stellar properties like coordinates, magnitudes.

## Software

Key scripts and functions:

- `ExtractFromFFIs.py` - Processes FFIs, detects stars, calculates photometry.
- `PlotLightCurve.py` - Generates time series light curves.
- Aperture photometry and flux calculation modules.

Uses Python libraries like Astropy, Photutils, Pandas, Matplotlib.

## Analysis

Light curves can reveal:

- Exoplanet transits through periodic dips.
- Stellar rotations from modulations.  
- Flares and other variability.
- Eclipsing binary stars.

## Development 

GitHub for version control. Modular code for ease of maintenance. Logging and documentation.

## Resources

- [TESS mission](https://tess.mit.edu/)
- [Photometry guide](https://photutils.readthedocs.io/en/stable/photometry.html) 
- [FITS data format](https://fits.gsfc.nasa.gov/fits_documentation.html)

Let me know if you would like me to expand or modify this TESS photometry wiki overview!
