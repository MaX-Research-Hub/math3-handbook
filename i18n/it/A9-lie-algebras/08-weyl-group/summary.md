---
title: Riepilogo
source: content/A9-lie-algebras/08-weyl-group/summary.md
source_hash: "70e7e7f6"
translator: agent
reviewed_by: ""
---

- Il gruppo di Weyl $W$ è generato dalle riflessioni $s_\alpha$. È un gruppo finito di permutazioni di $\Phi$, e $ws_\alpha w^{-1} = s_{w\alpha}$ (@prop:wgrp-finite).
- $W(A_n)$ è $S_{n+1}$. $W(B_n) = W(C_n)$ ha $2^nn!$ elementi, e $W(D_n)$ con $n \geq 2$ ha $2^{n-1}n!$ (@prop:wgrp-classical).
- $s_i$ permuta le radici positive diverse da $\alpha_i$ (@lem:wgrp-simple-permutes). Le riflessioni semplici generano $W$, e ogni radice è l'immagine di una radice semplice (@thm:wgrp-generated).
- La lunghezza $\ell(w)$ è il numero di radici positive che $w$ rende negative. $\ell(ws_i)$ è $\ell(w) + 1$ oppure $\ell(w) - 1$, secondo il segno di $w\alpha_i$ (@prop:wgrp-length-inversions). Una parola che non è minima può perdere due lettere (@lem:wgrp-deletion).
- Per due camere qualsiasi, esattamente un $w \in W$ manda la prima nella seconda. Lo stesso vale per le basi (@thm:wgrp-regular).
- Ogni orbita in $E$ ha un punto nella camera fondamentale chiusa (@prop:wgrp-fundamental-domain). Le riflessioni semplici che fissano questo punto generano il suo stabilizzatore (@prop:wgrp-stabilizer).
- L'elemento più lungo $w_0$ manda $\Phi^+$ in $\Phi^-$, ha lunghezza $N$, e $w_0^2 = e$ (@prop:wgrp-longest).
- Le relazioni $(s_is_j)^{m_{ij}} = e$ con $m_{ii} = 1$ e $m_{ij} \in \{2, 3, 4, 6\}$ presentano $W$ (@thm:wgrp-presentation).
- L'ordine di $W$ è un prodotto di $\ell$ dimensioni di orbita (@alg:wgrp-order). In ogni tipo irriducibile $2N = \ell h_W$ (@prop:wgrp-coxeter-table).

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $W$, $W(\Phi)$ | il gruppo di Weyl del sistema di radici $\Phi$ | @sec:wgrp-definition |
| $s_i$ | la riflessione semplice della radice semplice $\alpha_i$ | @sec:wgrp-simple |
| $a_{ij}$ | l'intero $2(\alpha_i, \alpha_j)/(\alpha_j, \alpha_j)$ di due radici semplici | @sec:wgrp-simple |
| $\ell(w)$ | la lunghezza di $w$, il numero minimo di riflessioni semplici il cui prodotto è $w$ | @sec:wgrp-length |
| $\operatorname{Inv}(w)$ | l'insieme delle radici positive che $w$ manda in radici negative | @sec:wgrp-length |
| $n(w)$ | il numero di elementi di $\operatorname{Inv}(w)$, uguale alla lunghezza di $w$ | @sec:wgrp-length |
| $C$, $\overline{C}$ | la camera fondamentale, e la camera fondamentale chiusa | @sec:wgrp-chambers |
| $w_0$ | l'elemento più lungo di $W$ | @sec:wgrp-longest |
| $N$ | il numero di radici positive | @sec:wgrp-longest |
| $m_{ij}$ | l'ordine del prodotto delle riflessioni semplici $s_i$ e $s_j$ | @sec:wgrp-presentation |
| $c$ | il prodotto di tutte le riflessioni semplici nell'ordine dei loro indici | @sec:wgrp-orders |
| $h_W$ | il numero di Coxeter, l'ordine di $c$ | @sec:wgrp-orders |
