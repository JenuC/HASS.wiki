Welcome to the HASS wiki!

## Introduction
The goal is to develop harmonic analysis for sparse signal collection and increase the sensitivity for time-lapse experiments

## Phase 1 ( Feb 2024- )
* Look at spectral information for XYST dataset and determine compression parameters vs spare-algorithm performance
  * Wavelet filters : test compression parameter efficiency vs a range of sparseness in the data 
    * achieved by controlling the wavelet features in pywt module and 
  * Fourier filters: 
    * Fourier coefficients (Phasor coordinates shown for exponential and gaussian curves) fftw
  * Test against different filters within pywt framework [wavelet types](https://pywavelets.readthedocs.io/en/latest/ref/wavelets.html)

* Evaluation metric using plots on image correlations between the original and recovered images [sewar](https://pypi.org/project/sewar/)

## Appendix Notes 
- Haar (haar)
- Daubechies (db)
- Symlets (sym)
- Coiflets (coif)
- Biorthogonal (bior)
- Reverse biorthogonal (rbio)
- “Discrete” FIR approximation of Meyer wavelet (dmey)
- Gaussian wavelets (gaus)
- Mexican hat wavelet (mexh)
- Morlet wavelet (morl)
- Complex Gaussian wavelets (cgau)
- Shannon wavelets (shan)
- Frequency B-Spline wavelets (fbsp)
- Complex Morlet wavelets (cmor)

## Additional notes
Data collection in a sparse domain is often Poissonian in nature. 
 - The error (robustness) and sensitivity (SNR) of the collection are two main interests that we could improve.
 - 


## References

1. Basics of Compressed Sensing Techniques : 
[Candes Tao 2006 IEEE](https://ieeexplore.ieee.org/abstract/document/4016283)
2. Compressed Sensing in Poissonian [Willet UIC](https://doi.org/10.1109/TSP.2010.2049997)