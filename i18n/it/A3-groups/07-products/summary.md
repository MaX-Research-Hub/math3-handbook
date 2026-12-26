---
title: Riepilogo
source: content/A3-groups/07-products/summary.md
source_hash: "39e87495"
translator: agent
reviewed_by: ""
---

- Il prodotto diretto $G \times H$ moltiplica le coppie posto per posto, e $(g, h)$ ha ordine $\operatorname{lcm}(|g|, |h|)$ (@prop:sdp-order-lcm). Se $\gcd(m, n) = 1$, allora $\mathbb{Z}/mn \cong \mathbb{Z}/m \times \mathbb{Z}/n$ (@thm:sdp-crt) e $U(mn) \cong U(m) \times U(n)$ (@cor:sdp-units-crt).
- Un gruppo è il prodotto diretto interno di sottogruppi normali $H$ e $K$ con $H \cap K = \{e\}$ e $HK = G$, e allora $G \cong H \times K$ (@thm:sdp-internal-direct). Per esempio $D_6 \cong S_3 \times \mathbb{Z}/2$ (@prop:sdp-hexagon).
- Un'azione $\varphi \colon H \to \operatorname{Aut}(N)$ dà il prodotto semidiretto $N \rtimes_\varphi H$ con $(n_1, h_1)(n_2, h_2) = (n_1 \varphi_{h_1}(n_2), h_1 h_2)$ (@thm:sdp-semidirect-group). Un gruppo con un sottogruppo normale $N$ e un complemento $H$ è $N \rtimes H$ con $H$ che agisce per coniugio (@thm:sdp-internal-semidirect).
- Esempi: $D_n \cong \mathbb{Z}/n \rtimes \mathbb{Z}/2$ (@prop:sdp-dihedral), $S_n \cong A_n \rtimes \mathbb{Z}/2$, il gruppo affine $\mathbb{Z}/p \rtimes U(p)$, e le isometrie $\mathbb{R}^2 \rtimes \mathrm{O}(2)$ del piano.
- Le torsioni legate da automorfismi di $N$ e $H$ danno prodotti isomorfi (@prop:sdp-isomorphic-twists). Per primi $p < q$ esiste un solo gruppo di ordine $pq$ quando $p \nmid q - 1$, e due quando $p \mid q - 1$ (@prop:sdp-order-pq).
- Un'estensione di $N$ per $Q$ è un gruppo $G$ con $N \trianglelefteq G$ e $G/N \cong Q$. Si spezza quando $N$ ammette un complemento (@def:sdp-split). $\mathbb{Z}/4$ e $Q_8$ non si spezzano (@prop:sdp-q8-non-split). Un sottogruppo normale il cui ordine è primo con l'indice ha sempre un complemento (@thm:sdp-schur-zassenhaus).
- Il prodotto intrecciato $G \wr H = G^n \rtimes H$ permette a $H \leq S_n$ di mescolare $n$ copie di $G$ (@def:sdp-wreath). Le simmetrie dell'ipercubo $[-1, 1]^n$ formano $\mathbb{Z}/2 \wr S_n$, di ordine $2^n n!$ (@prop:sdp-hyperoctahedral-order). Il gruppo del cubo di Rubik è il sottogruppo di indice 12 in $(\mathbb{Z}/3 \wr S_8) \times (\mathbb{Z}/2 \wr S_{12})$ individuato dai tre invarianti.

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $N \rtimes_\varphi H$ | il prodotto semidiretto di $N$ e $H$ rispetto all'azione $\varphi$ | @sec:sdp-semidirect |
| $G \wr H$ | il prodotto intrecciato di $G$ per un gruppo $H$ di permutazioni | @sec:sdp-wreath |
