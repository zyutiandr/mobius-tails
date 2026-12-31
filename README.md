# Absolute tails of smoothed Möbius divisor sums and logarithmic regularity

**Yutian Zhang** · Linearism Ltd  
Research draft v0.1 · 31 December 2026 · 24 pages

[Read the paper (PDF)](Zhang-Mobius-Tails-v0.1.pdf) · [LaTeX source](main.tex) · [Citation](CITATION.cff)

## How much can a fixed smoothing reduce the tail?

Truncating a Möbius divisor sum by the number of prime factors leaves a tail. Taking absolute values removes any benefit from cancellation. This paper asks how small that tail can be when a single smoothing measure is used at every truncation level.

For a symmetric probability measure supported on $[-\sigma,\sigma]$ with $0<\sigma<1/2$, let $I_K$ denote the limiting absolute mass in layers with at least $K$ prime factors. Theorem 1.1 gives

$$
\limsup_{\substack{K\to\infty \\ 2\mid K}}
\frac{(K! I_K)^{1/K}}{\log\log K} = \frac{4a_\nu}{\pi}.
$$

The index $a_\nu$ measures Fourier decay. Proposition 1.2 characterizes it by the growth of the derivatives of the smoothing density. The smallest possible constant is $4/\pi$.

Theorem 1.3 gives the same constant for normalized absolute correlations on $n+r=N$ after taking a supremum or an upper limit over even $N$ at each fixed $K$. The argument gives no positive lower bound for a prescribed even $N$ and leaves cancellation in the signed sum open.

## Status and use of AI

This research draft has not been peer reviewed. Under the author's direction, OpenAI's ChatGPT developed the mathematical arguments, searched the literature and drafted the full manuscript. AI checks included separate derivations and searches for counterexamples. This draft makes no claim of independent human verification of the proofs.

## Build the paper

With a full TeX Live installation, run the following command three times in the repository directory to resolve cross-references.

```sh
pdflatex -no-shell-escape -halt-on-error main.tex
```

The result is `main.pdf`. The bibliography is included in [references.tex](references.tex).

## Citation and feedback

Zhang, Yutian. *Absolute tails of smoothed Möbius divisor sums and logarithmic regularity*. Research draft v0.1, 31 December 2026.

For corrections, please identify the version and the relevant theorem or equation. Contact [Yutian Zhang](mailto:yutianzhang@linearism.co.uk).

## License

The paper and its LaTeX source are available under [CC BY-NC-ND 4.0](https://creativecommons.org/licenses/by-nc-nd/4.0/). See the [license notice](LICENSE.md).
