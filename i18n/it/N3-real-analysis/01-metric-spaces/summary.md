---
title: Riepilogo
source: content/N3-real-analysis/01-metric-spaces/summary.md
source_hash: "7a0f4c59"
translator: agent
reviewed_by: ""
---

- Una metrica su un insieme $X$ è una funzione $d$ con $d(x, y) \ge 0$, con uguaglianza solo per $x = y$, con $d(x, y) = d(y, x)$ e con la disuguaglianza triangolare $d(x, z) \le d(x, y) + d(y, z)$ (@def:ms-metric-space). Uno spazio metrico è un insieme dotato di una metrica. La disuguaglianza triangolare inversa $|d(x, z) - d(y, z)| \le d(x, y)$ ne consegue (@prop:ms-reverse-triangle).
- Un insieme ammette molte metriche. Il piano ha $d_1$, $d_2$ e $d_\infty$, con $d_\infty \le d_2 \le d_1 \le 2 d_\infty$. Ogni insieme ha la metrica discreta, ogni parte di uno spazio metrico è un sottospazio e la sfera ha la distanza geodetica.
- Gli spazi $\ell^1$, $\ell^2$ e $\ell^\infty$ di successioni, e lo spazio $B(X)$ delle funzioni limitate con la distanza uniforme, sono spazi metrici (@thm:ms-cauchy-schwarz-sequences, @thm:ms-uniform-distance). Su $C[a, b]$ l'area fra due grafici è anch'essa una metrica.
- La distanza di Hamming conta le posizioni in cui due parole differiscono, e la distanza di modifica conta le modifiche che trasformano una stringa nell'altra (@thm:ms-edit-distance). Una tabella calcola la distanza di modifica in tempo proporzionale a $mn$ (@alg:ms-edit-distance). Un codice con distanza minima $2e + 1$ corregge $e$ errori e il limite di impacchettamento ne limita la dimensione (@thm:ms-packing-bound).
- La distanza $p$-adica $|x - y|_p$ su $\mathbb{Q}$ è un'ultrametrica. In uno spazio ultrametrico ogni triangolo è isoscele, ogni punto di una palla è un suo centro e due palle sono disgiunte o incapsulate (@thm:ms-ultrametric-balls).
- Le palle aperte e chiuse $B(x, r)$ e $\overline{B}(x, r)$ prendono molte forme. Un insieme è limitato quando è contenuto in una palla, il che accade esattamente quando il suo diametro è finito. La distanza $d(x, A)$ da un punto a un insieme soddisfa $|d(x, A) - d(y, A)| \le d(x, y)$ (@prop:ms-distance-to-set-lipschitz).
- Un'isometria è un'applicazione suriettiva che conserva le distanze. Le isometrie di $\mathbb{R}$ sono $x \mapsto \pm x + c$. Le metriche prodotto su $X \times Y$ sono confrontabili a meno di fattori, e metriche confrontabili hanno gli stessi insiemi limitati (@prop:ms-product-metric).

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $d(x, y)$ | la distanza fra due punti di uno spazio metrico, il valore della sua metrica; $d(x, A)$ è la distanza da un punto $x$ a un insieme $A$, l'estremo inferiore delle distanze $d(x, a)$ al variare di $a$ in $A$ | @sec:ms-metric-spaces |
| $\ell^p$ | lo spazio delle successioni reali $x$ con $\sum_k \lvert x_k \rvert^p$ finita, dotato della $p$-norma; $\ell^\infty$ è lo spazio delle successioni limitate | @sec:ms-function-spaces |
| $d_H(u, v)$ | la distanza di Hamming fra due parole della stessa lunghezza, il numero delle posizioni in cui differiscono | @sec:ms-hamming |
| $d_E(s, t)$ | la distanza di modifica fra due stringhe, il minor numero di inserimenti, cancellazioni e sostituzioni che trasforma una nell'altra | @sec:ms-hamming |
| $v_p(x)$ | la valutazione $p$-adica di un numero razionale non nullo $x$, l'esponente di $p$ in $x$ | @sec:ms-p-adic |
| $\lvert x\rvert_p$ | il valore assoluto $p$-adico di un numero razionale $x$, pari a $p^{-v_p(x)}$ per $x \ne 0$ e a 0 per $x = 0$ | @sec:ms-p-adic |
| $B(x, r)$ | la palla aperta di raggio $r$ attorno a un punto $x$ di uno spazio metrico; $B(X)$ è lo spazio delle funzioni reali limitate su un insieme $X$, con la distanza uniforme | @sec:ms-balls |
| $\overline{B}(x, r)$ | la palla chiusa di raggio $r$ attorno a un punto $x$ di uno spazio metrico | @sec:ms-balls |
| $\operatorname{diam} A$ | il diametro di un insieme $A$ di uno spazio metrico, l'estremo superiore delle distanze fra due suoi punti | @sec:ms-balls |
