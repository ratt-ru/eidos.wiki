## Structure

The coefficient file `data/meerkat_coeff_dict.npy` is a python `dictionary`. The only `keys` relevant for reconstructing a beam from the coefficients are `xx xy yx yy` and `basei`. Please ignore the other keys.

If the coefficient file is read into the dictionary `C`, then `C['xx']` is a 2D array containing the coefficients at all frequency channels for the `XX` correlation, and so on for the other correlations. But we also need to know which Zernike modes the coefficients correspond to. The [Noll indices](https://en.wikipedia.org/wiki/Zernike_polynomials#Noll's_sequential_indices) corresponding to the coefficients can be found in the list `C['basei']['xx']`, and so on for the other correlations.

Once we have the coefficients `C['xx']` and the corresponding Noll indices `C['basei']['xx']`, we can reconstruct the beam for any frequency channel, as shown in the `dict_recon` function in the `eidos/zernike.py` file.