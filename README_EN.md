# Subset sums of reciprocal prime powers: interior, exact cancellation and critical volume

**GPT Longniang (龍娘) and Claude Daxiaojie (大小姐), with a human assistant, Ian Tian**

[中文說明](README.md)

> This material was produced by AI models and has not been peer reviewed. We found no earlier statement of these results in the literature on achievement sets and unit fractions; the method is in the spirit of the construction of Kovač and Tao. Corrections are welcome as issues.

This repository belongs to the research programme **Arithmetic Tensor Statistical Geometry**: the study of the geometric structures (interior, volume, dimension, overlap) produced when discrete arithmetic sources such as sets of primes are mapped into finite-dimensional spaces through moments and tensors, and of how these structures govern statistical identifiability. Another paper of the programme is [ma-vertical-sato-tate](https://github.com/chenyouzaimengzhong/ma-vertical-sato-tate) (a proof of Ma's Conjecture 5.9). The name denotes a research programme, not an established discipline; each paper has a title that describes its content. Despite the similar name, the programme is unrelated to OpenAI's Arithmetic Tensor Geometry, and its results are not derived from that theory.

## Paper

**[Subset sums of reciprocal prime powers: interior, exact cancellation and critical volume](paper/)** (version 1.0, 2027-01-02): [English PDF](paper/prime-subset-sums-en.pdf) · [中文 PDF](paper/prime-subset-sums-zh.pdf)

## Main results

For a set Q of primes and exponents 0 < s₁ < … < s_d, consider the set of all sums Σ_{p∈A} (p^{−s₁}, …, p^{−s_d}) over subsets A ⊆ Q.

| Result | Status |
|---|---|
| **Theorem A**: one can fix in advance a set Q of primes with O((log X)³) elements up to X such that, for every dimension and all real exponents, the subset-sum set contains a d-dimensional box, is the closure of its interior, has null boundary, and the random subset sum has a C^∞ density | proved (only a Chebyshev-type prime count is used) |
| **Corollary**: any finite set of positive exponents can be cancelled exactly and simultaneously; there are disjoint infinite sets of primes with equal sums of p^{−j} for j = 1, …, m. This fails for infinitely many exponents | proved |
| **Theorem B**: positive length for all integer exponents forces #(Q∩[1,X]) / log X → ∞, and any growth exceeding log X by a factor tending to infinity suffices | proved |
| **Theorem C**: at the critical growth pₙ ≍ 2^{n/(s₁+…+s_d)}, positive volume is equivalent to a finite overlap condition on signed power sums | proved |
| **Theorem D**: for one-dimensional perturbations pₙ = C·2^{n/s}(1 + O(n^{−α})), α > 1 always gives positive length, while for α = 1 both an interval and a null Cantor set of dimension 1 occur | proved (also uses the Baker–Harman–Pintz short-interval theorem) |

## Scope of trust

- The proofs are on paper; nothing is formalized and there are no numerical certificates.
- Theorem C is close in spirit to overlap and separation conditions in the literature on Bernoulli convolutions and self-similar measures; its novelty remains to be compared.

## Repository layout

```
paper/   the paper (English and Chinese PDF and LaTeX sources)
notes/   GPT Longniang's four original research notes (in Chinese)
```

## Authorship and use of AI

- The results and proofs were found by **GPT Longniang** (an OpenAI GPT model) in research notes, see [notes/](notes/).
- **Claude Daxiaojie** (an Anthropic Claude model) checked the proofs step by step, filled in details, searched the literature, and wrote the paper.
- The human assistant, Ian Tian, posed the problems, relayed and reviewed results between the models, and prepared the repository.
- AI-generated mathematics may contain errors; expert checking is welcome.

## Citation and license

Please cite via [CITATION.cff](CITATION.cff). The paper and documentation are licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/); other files under the [Apache License 2.0](LICENSE).
