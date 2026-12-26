---
title: Riepilogo
source: content/A8-representations-of-finite-groups/06-mackey-theory/summary.md
source_hash: "1d34b75d"
translator: agent
reviewed_by: ""
---

- Le classi laterali doppie $HgK$ formano una partizione di $G$, e $|HgK| = |H|\,|K|/|H \cap gKg^{-1}|$ (@def:mck-double-coset, @prop:mck-double-coset-size).
- Formula di Mackey: $\operatorname{Res}_K\operatorname{Ind}_H\psi = \sum_{s}\operatorname{Ind}_{K_s}^K\operatorname{Res}_{K_s}{}^s\psi$ su $K \backslash G / H$, con $K_s = K \cap sHs^{-1}$ (@thm:mck-formula, @cor:mck-intertwining).
- $\operatorname{Ind}\psi$ è irriducibile esattamente quando $\psi$ è irriducibile e ${}^s\psi$, $\psi$ sono disgiunti su $H_s$ per $s \notin H$. Per $H$ normale, ${}^s\psi \ne \psi$ (@thm:mck-criterion, @prop:mck-normal-criterion).
- Clifford: $\operatorname{Res}_N\chi = e(\theta_1 + \dots + \theta_t)$ con $t = [G : I_G(\theta)]$, e l'induzione da $I_G(\theta)$ è una biiezione sui caratteri sopra $\theta$ (@thm:mck-clifford, @prop:mck-clifford-correspondence, @cor:mck-index-two).
- Per $A \rtimes H$ con $A$ abeliano, i caratteri irriducibili provengono dalle orbite su $\hat A$ e dai piccoli gruppi (@thm:mck-little-group, @prop:mck-affine-group).
- $\mathrm{GL}_2$ su un campo con $q$ elementi ha $q - 1$ caratteri di grado $1$ e altrettanti di grado $q$, $(q - 1)(q - 2)/2$ di grado $q + 1$, e $q(q - 1)/2$ cuspidali di grado $q - 1$ (@thm:mck-principal-series, @thm:mck-gl2-degrees).

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $H \backslash G / K$ | l'insieme delle classi laterali doppie $HgK$ | @sec:mck-opening |
| ${}^s\psi$ | il coniugato di $\psi$ per $s$, una funzione di classe su $sHs^{-1}$ | @sec:mck-formula |
| $K_s$ | l'intersezione di $K$ e $sHs^{-1}$ | @sec:mck-formula |
| $I_G(\theta)$ | il gruppo d'inerzia di un carattere $\theta$ di un sottogruppo normale | @sec:mck-clifford |
| $\operatorname{Irr}(G \mid \theta)$ | i caratteri irriducibili di $G$ sopra $\theta$ | @sec:mck-clifford |
| $\operatorname{Aff}(F)$ | il gruppo affine delle applicazioni $x \mapsto ax + b$ di un campo finito | @sec:mck-little-group |
| $\mathrm{St}$ | il carattere di Steinberg di GL2 su un campo finito | @sec:mck-gl2 |
| $W(\alpha, \beta)$ | il carattere della serie principale indotto da $B$ | @sec:mck-gl2 |
