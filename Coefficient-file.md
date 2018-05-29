## Structure

The coefficient file is saved as a `dictionary`. The only `keys` relevant for reconstructing a beam from the coefficients are `XX XY YX YY` and `basei`. Please ignore the other keys.

If the coefficient file is read into the dictionary `C`, then `C['XX']` is a 2D array containing a the coefficients at all frequency channels for the `XX` correlation, and so on for the other correlations. But we also need to know which Zernike modes the coefficients correspond to. The Noll indices corresponding to the coefficients can be found in the list `C['basei']['XX']`, and so on for the other correlations.

Once we have the coefficients `C['XX']` and the corresponding Noll indices `C['basei']['XX']`, we can reconstruct the beam for any frequency channel, as shown in the `dict_recon` function in the `eidos/zernike.py` file.