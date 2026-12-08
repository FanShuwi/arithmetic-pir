# Subpolynomial communication for two-server arithmetic private information retrieval

Runsen WANG · School of Information Science and Technology, ShanghaiTech University

[Read the paper (PDF)](Arithmetic_PIR.pdf) · [LaTeX source](Arithmetic_PIR.tex)

A one-round protocol retrieves one of $N$ replicated field elements with perfect correctness and perfect privacy against either server. Both uploads and both downloads together cost $\exp(O(\sqrt{\log N \cdot \log\log N}))$ field elements in the worst case. The same polynomial-time uniform circuit family works over every finite field.

If the uploads contain $U$ coordinates in total and the downloads contain $V$, the arithmetic model counts $U+V$ field elements. With a fixed $b_F$-bit encoding of the database field, the same messages can be sent in $U+b_F V$ bits because every upload coordinate is a bit.

This improves the cube-root upper bound in the arithmetic model of [Applebaum, Ishai, and Shechter](https://eprint.iacr.org/2026/1224). [Dvir and Gopi](https://arxiv.org/abs/1407.6692) already achieved this asymptotic scale for standard bit PIR and described related constructions over selected rings and fields. The protocol builds on the shift, reply difference, and contraction used by [Alon, Beimel, and Lasri](https://eprint.iacr.org/2024/1599). Integer cancellation allows recovery in every database characteristic.

## Three-valued replies for growing primes (v0.1.5)

For distinct address primes $101 \le p < q$, each server returns one vector per branch. It weights each database contribution by the residue modulo three of the bucket label’s integer representative between $0$ and $t-1$ inclusive, for $t=p,q$. The resulting weights are $0,1,2$. Each vector coordinate is a sum in the database field.

The client uses fair bits to sample a slot representing a pair of branch addresses. For each target a perfect matching permutes the slots so that the two servers’ target weights differ in both branches, with an absolute difference of one in at least one branch. Each server sees the projection of a uniform slot under the same fixed map, so the distribution of its entire query is independent of the target. The two integer scales obtained after interpolation are coprime. Their signed Bézout combination recovers the target for every seed over every finite database field, including in characteristic two.

Let C(m, k) denote the number of k-element subsets of an m-element set. Write $F_e=\sum_{d=0}^e C(m,d)$ and $\ell_t=\lceil\log_2 t\rceil$. At the same growing parameters $p,q,m$ and with the same upload encoding, let $W$ be the width of one upload.

| Message (field elements) | Bit-position replies (v0.1.4) | Three-valued replies (v0.1.5) |
| --- | ---: | ---: |
| Each of two uploads | W | W |
| Each of two downloads | ℓ<sub>p</sub> F<sub>q−1</sub> + ℓ<sub>q</sub> F<sub>p−1</sub> | F<sub>q−1</sub> + F<sub>p−1</sub> |

Along the paper’s growing-prime sequence, the v0.1.5/v0.1.4 ratio for **two uploads plus two downloads, counted in field elements**, tends to $1/2$. The download-only ratio is asymptotic to $1/\ell_p$. The order of $\log C$ stays the same. If uploads are sent as bits and field elements are encoded in a fixed $b_F$ bits, the four-message bit ratio instead tends to $1/(1+b_F)$.

Both protocols can use either per-digit encoding or joint binary packing. With $t_p=C(m,p-1)$ and $t_q=C(m,q-1)$, their common upload width is $W=t_p\ell_p+t_q\ell_q$ with per-digit encoding, or $W=\lceil\log_2(p^{t_p}q^{t_q})\rceil$ with packing. Only the joint address is transmitted. The fair-bit slot number stays local to the client.

## Bit-position replies and the eleven-subset example

Runsen WANG (Shuwi) observed that the client knows both bucket labels of the target and can select a bit on which they differ. In the branch modulo $p$, each server sends $\lceil\log_2 p\rceil$ vectors, one per bit position. For a given position it sums the contributions from labels whose bit is one. The client takes the vector on the side where the target bit is one and subtracts the corresponding vector from the other side. Stationary columns cancel, and the interpolation polynomial vanishes on every moving off-target column. Each reply coordinate is a database-field element.

The fixed eleven-subset construction uses bit-position replies modulo $2$ and $3$. With per-digit uploads its four message lengths are as follows.

| Message | Bucket sums (v0.1.3) | Bit-position sums (v0.1.4) |
| --- | ---: | ---: |
| Client to either server, each of two uploads | C(m, 3) + 2C(m, 2) | C(m, 3) + 2C(m, 2) |
| Either server to client, each of two downloads | 2F<sub>2</sub> + 3F<sub>3</sub> | F<sub>2</sub> + 2F<sub>3</sub> |

The total field-element cost ratio tends to $3/4$, an asymptotic saving of 25%. The cost remains $O(N^{3/11})$. Under the fixed $b_F$-bit encoding above, the corresponding bit-cost ratio tends to $(1+2b_F)/(1+3b_F)$.

With the paper's growing primes $p<q=\Theta(p)$, the v0.1.3 four-message cost divided by the v0.1.4 bit-position cost is $\Theta(p/\log p)$ at the same parameters. Both versions have $\log C=\Theta(\sqrt{\log N \cdot \log\log N})$ for this parameter choice.

## Research contributions

Runsen WANG selected the question of Applebaum, Ishai, and Shechter and directed the investigation. ChatGPT (Work mode) found the initial $O(N^{3/11})$ construction on eleven-element subsets and devised its exact fair-bit sampler.

OpenAI Codex gave an independent proof of the subpolynomial bound using integer interpolation and Bézout's identity. It implemented the original bucket-sum circuits, checked selected lemmas of that version in Lean, and drafted the manuscript. ChatGPT (Work mode) independently rederived the general bound and checked the comparison with prior work. Section 2 proves Shuwi's bit-position refinement by an integer identity.

ChatGPT (Work mode) proposed the three-valued replies and joint sampler in Section 4.1. Codex checked the proof and tested the slot matching and decoding with exact integer arithmetic. The Lean work covers selected lemmas of the original protocol. The new matching, decoding and communication proofs have no end-to-end Lean verification.

Version 0.1.5 · 9 December 2026.
