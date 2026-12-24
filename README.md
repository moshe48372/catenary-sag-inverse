# An explicit inverse catenary sag formula, accurate to 6e-10

**Author:** Moshe Barak (Independent) — ORCID [0009-0002-5772-2058](https://orcid.org/0009-0002-5772-2058)

**Preprint:** [doi:10.5281/zenodo.25612369](https://doi.org/10.5281/zenodo.25612369) (Zenodo, CC BY 4.0)

## Abstract

For a uniform cable hanging under its own weight between level supports, let L be the span, d the sag, a = H/w the catenary parameter, r = d/L, and u = L/(2a), so that r = (cosh u - 1)/(2u). Inverting this relation gives u, hence a, the horizontal tension H = wL/(2u), the cable length, and the support tension for a prescribed sag. The parabolic approximation u = 4r has relative error 0.33% at r = 0.05, 1.3% at r = 0.1, and 62% at r = 1; otherwise Newton iteration is normally used. This paper gives an explicit formula for 0 < r <= 1: u_hat = 4r exp((x+1) A(x)/Q(x)), where z = r^2/(r^2+0.8), x = 2z-1, and A and Q are Chebyshev polynomials of degrees 4 and 5 chosen to match the exact value and slope at r = 0. The maximum relative error is 6.35e-10 on a dense grid, with a grid-plus-Lipschitz bound of 3.7e-8 on the same compact interval; one Newton step then reaches machine precision. The formula takes about 60-90 ns in C, versus about 0.95 microseconds for Newton iteration. The literature search was web-based and not exhaustive, and the error analysis is numerical rather than interval-arithmetic. AI assistance (Muse, Meta) was substantial; the author directed the work and is responsible for it.

## Files

- `catenary-sag-inverse.pdf` — the preprint.
- `catenary-sag-inverse.zip` — code archive.
- `CITATION.cff` — citation metadata.

## Keywords

catenary; cable sag; sag-tension; overhead line; explicit formula; rational approximation

## License

CC BY 4.0.
