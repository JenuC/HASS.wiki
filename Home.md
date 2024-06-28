Welcome to the HASS wiki!


The goal is to develop harmonic analysis for sparse signal collection and increase the sensitivity for time-lapse experiments

Phase 1 ( Feb 2024- )
* Look at spectral information for XYST dataset and determine compression parameters vs spare-algorithm performance
  * Wavelet filters : test compression parameter efficiency vs a range of sparseness in the data 
    * achieved by controlling the wavelet features in pywt module and plotting image correlations between the original and recovered images.
  * Fourier filters: 
    * Fourier coefficients (Phasor coordinates shown for exponential and gaussian curves) fftw
  * others

References

1. Basics of Compressed Sensing Techniques : 
[Candes Tao 2006 IEEE](https://ieeexplore.ieee.org/abstract/document/4016283)
