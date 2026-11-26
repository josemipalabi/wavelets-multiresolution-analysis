# Introduction to Orthonormal Wavelets and Multiresolution Analysis

Bachelor's thesis in Mathematics, **University of Valencia** (Universitat de València), 2024.

**Author:** José Miguel Palazón Caballero
**Supervisor:** Manuel Maestre Vera

📄 [Read the thesis (PDF)](./tfg-wavelets-multiresolution.pdf)

---

## Summary

This thesis is a self-contained introduction to the theory of orthonormal wavelets in L²(ℝ). It uses multiresolution analysis (MRA) as the natural framework for constructing them.

**Contents:**

1. **Mathematical preliminaries:** Hilbert spaces, orthonormal bases and the Fourier transform.
2. **Orthonormal wavelets in L²(ℝ):**
   - The Haar wavelet.
   - Smooth projections and the Coifman–Meyer local sine and cosine bases.
   - The construction of the smooth Lemarié–Meyer wavelet.
3. **Multiresolution analysis:**
   - Riesz sequences and bases.
   - Building an MRA from a scaling function.
   - Constructing orthonormal wavelets from an MRA, with classical examples.

## Why it matters for satellite imagery

Wavelets and multiresolution analysis are core tools in Earth observation and remote sensing:

- **Denoising:** removing noise while keeping edges sharp, including *speckle* reduction in SAR imagery.
- **Image fusion:** *pansharpening*, which combines high-resolution panchromatic data with lower-resolution multispectral bands.
- **Compression:** wavelet-based codecs such as JPEG 2000, which are widely used for large satellite products.
- **Feature and change detection:** finding edges, textures and changes at several scales at once.

This thesis covers the mathematical foundations underneath all of these methods.

## About me

I'm a Data Scientist and Data Engineer with a BSc in Mathematics and an MSc in Data Science (University of Valencia). I have professional experience building data pipelines and ML/LLM-based systems.
