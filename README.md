# Subpolynomial communication for two-server arithmetic private information retrieval

[Read the paper (PDF)](Arithmetic_PIR.pdf) · [LaTeX source](Arithmetic_PIR.tex)

A one-round protocol retrieves one of $N$ replicated field elements with perfect correctness and perfect privacy against either server. Both uploads and both downloads together cost $\exp(O(\sqrt{\log N \cdot \log\log N}))$ field elements in the worst case. The same polynomial-time uniform circuit family works over every finite field.

This improves the cube-root upper bound in the arithmetic model of [Applebaum, Ishai, and Shechter](https://eprint.iacr.org/2026/1224). [Dvir and Gopi](https://arxiv.org/abs/1407.6692) already achieved this asymptotic scale for standard bit PIR and described related constructions over selected rings and fields. The protocol builds on the shift, reply difference, and contraction used by [Alon, Beimel, and Lasri](https://eprint.iacr.org/2024/1599). Integer cancellation allows recovery in every database characteristic.

Version 0.1.1.
