# Subpolynomial communication for two-server arithmetic private information retrieval

Runsen WANG · School of Information Science and Technology, ShanghaiTech University

[Read the paper (PDF)](Arithmetic_PIR.pdf) · [LaTeX source](Arithmetic_PIR.tex)

A one-round protocol retrieves one of $N$ replicated field elements with perfect correctness and perfect privacy against either server. Both uploads and both downloads together cost $\exp(O(\sqrt{\log N \cdot \log\log N}))$ field elements in the worst case. The same polynomial-time uniform circuit family works over every finite field.

If the uploads contain $U$ coordinates in total and the downloads contain $V$, the arithmetic model counts $U+V$ field elements. With a fixed $b_F$-bit encoding of the database field, the same messages can be sent in $U+b_F V$ bits because every upload coordinate is a bit.

This improves the cube-root upper bound in the arithmetic model of [Applebaum, Ishai, and Shechter](https://eprint.iacr.org/2026/1224). [Dvir and Gopi](https://arxiv.org/abs/1407.6692) already achieved this asymptotic scale for standard bit PIR and described related constructions over selected rings and fields. The protocol builds on the shift, reply difference, and contraction used by [Alon, Beimel, and Lasri](https://eprint.iacr.org/2024/1599). Integer cancellation allows recovery in every database characteristic.

## Replies by bit position

Shuwi observed that the client knows both bucket labels of the target and can select a bit on which they differ. In the branch modulo $p$, each server sends $\lceil\log_2 p\rceil$ vectors, one per bit position. For a given position it sums the contributions from labels whose bit is one. The client takes the vector on the side where the target bit is one and subtracts the corresponding vector from the other side. Stationary columns cancel, and the interpolation polynomial vanishes on every moving off-target column. Each reply coordinate is a database-field element.

For the fixed eleven-subset construction, write $F_e=\sum_{d=0}^e\binom{m}{d}$. The four message lengths, counted in field elements, follow directly from the two branches.

| Message | Bucket sums (v0.1.3) | Bit-position sums (v0.1.4) |
| --- | ---: | ---: |
| Client to either server, each of two uploads | $\binom{m}{3}+2\binom{m}{2}$ | $\binom{m}{3}+2\binom{m}{2}$ |
| Either server to client, each of two downloads | $2F_2+3F_3$ | $F_2+2F_3$ |

The total field-element cost ratio tends to $3/4$, an asymptotic saving of 25%. The cost remains $O(N^{3/11})$. Under the fixed $b_F$-bit encoding above, the corresponding bit-cost ratio tends to $(1+2b_F)/(1+3b_F)$.

With the paper's growing primes $p<q=\Theta(p)$, the original four-message cost divided by the revised cost is $\Theta(p/\log p)$ at the same parameters. Both versions have $\log C=\Theta(\sqrt{\log N \cdot \log\log N})$ for this parameter choice.

## Research contributions

Runsen WANG selected the question of Applebaum, Ishai, and Shechter and directed the investigation. ChatGPT (Work mode) found the initial $O(N^{3/11})$ construction on eleven-element subsets and devised its exact fair-bit sampler.

OpenAI Codex gave an independent proof of the subpolynomial bound using integer interpolation and Bézout's identity. It implemented the original bucket-sum circuits, checked selected lemmas of that version in Lean, and drafted the manuscript. ChatGPT (Work mode) independently rederived the general bound and checked the comparison with prior work. Section 2 proves Shuwi's bit-position refinement by an integer identity.

Version 0.1.4 · 9 December 2026.
