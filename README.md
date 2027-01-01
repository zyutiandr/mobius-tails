# Absolute tails of smoothed Möbius divisor sums and logarithmic regularity

**Yutian Zhang** · Linearism Ltd  
Revised preprint v0.2 · 1 January 2027 · 26 pages

[Read the paper (PDF)](Zhang-Mobius-Tails-v0.2.pdf) · [LaTeX source](main.tex) · [Citation](CITATION.cff) · [Zenodo DOI 10.5281/zenodo.25864520](https://doi.org/10.5281/zenodo.25864520)

## How much can a fixed smoothing reduce the tail?

Truncating a Möbius divisor sum by the number of prime factors leaves a tail. Taking absolute values removes any benefit from cancellation. This paper asks how small that tail can be when a single smoothing measure is used at every truncation level.

For a symmetric probability measure supported on $[-\sigma,\sigma]$ with $0<\sigma<1/2$, let $I_K$ denote the limiting absolute mass in layers with at least $K$ prime factors. Theorem 1.1 gives

$$
\limsup_{\substack{K\to\infty \\ 2\mid K}}
\frac{(K! I_K)^{1/K}}{\log\log K} = \frac{4a_\nu}{\pi}.
$$

The index $a_\nu$ measures Fourier decay. Proposition 1.2 characterizes it by the growth of the derivatives of the smoothing density. The smallest possible constant is $4/\pi$.

Theorem 1.3 gives the same constant for normalized absolute correlations on $n+r=N$ after taking a supremum or an upper limit over even $N$ at each fixed $K$. The argument gives no positive lower bound for a prescribed even $N$ and leaves cancellation in the signed sum open.

## What changes in v0.2?

The sharp constant gives a uniform truncation criterion. For either absolute correlation in Theorem 1.3, the bound

$$
Q_K^g(N) \le \frac{(D\log\log K)^K}{K!}
$$

holds for every sufficiently large even $K$ and all even $N\ge 12$ if $D>4a_\nu/\pi$. If $D<4a_\nu/\pi$, the bound fails for arbitrarily large even $N$ at infinitely many even orders $K$. The theorem leaves the equality case open.

Two examples distinguish convergence from oscillation at the minimum. Both measures have positive, strictly decreasing Fourier transforms on the positive half-line. Along even orders, all six normalized quantities converge to $4/\pi$ for one measure and have lower limit zero for the other.

## Status and use of AI

This preprint has not been peer reviewed. Under the author's direction, OpenAI's ChatGPT developed the mathematical arguments, searched the literature, and wrote and revised the manuscript. AI-assisted checks included separate derivations and attempts to find counterexamples. The proofs have not been formally verified, and no independent human review is claimed.

## Build the paper

With a full TeX Live installation, run the following command three times in the repository directory to resolve cross-references.

```sh
pdflatex -no-shell-escape -halt-on-error main.tex
```

The result is `main.pdf`. The bibliography is included in [references.tex](references.tex).

## Citation and feedback

Zhang, Yutian. *Absolute tails of smoothed Möbius divisor sums and logarithmic regularity*. Revised preprint v0.2, 1 January 2027. Zenodo. [https://doi.org/10.5281/zenodo.25864520](https://doi.org/10.5281/zenodo.25864520)

[Paper page and BibTeX](https://zyutiandr.github.io/mobius-tails.html) · [Earlier version, v0.1 (Zenodo)](https://doi.org/10.5281/zenodo.25824426)

For corrections, please identify the version and the relevant theorem or equation. Contact [Yutian Zhang](mailto:yutianzhang@linearism.co.uk).

## License

The paper and its LaTeX source are available under [CC BY-NC-ND 4.0](https://creativecommons.org/licenses/by-nc-nd/4.0/). See the [license notice](LICENSE.md).
