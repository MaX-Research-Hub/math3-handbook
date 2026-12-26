---
title: 'Algebre di Banach e teoria di Gelfand'
source: content/N7-functional-analysis/11-banach-algebras/index.md
source_hash: "b27ecb4f"
translator: agent
reviewed_by: ""
---

Sia $f(t) = \sum_{n \in \mathbb{Z}} c_n e^{i n t}$ con $\sum_n |c_n| < \infty$ e supponi che $f(t) \ne 0$ per ogni $t$ reale. Allora $1/f$ è continua e ha periodo $2 \pi$. Anche la sua serie di Fourier converge assolutamente? Per $f(t) = 2 + \cos t$ possiamo determinare la risposta. I coefficienti di $1/f$ decrescono come $(2 - \sqrt3)^{|n|}$ e la @fig:gelf-opening li mostra in scala logaritmica.

::: figure fig:gelf-opening {fig=n7-gelf-opening width=0.95}
A sinistra: la funzione $2 + \cos t$ su un periodo. È compresa tra $1$ e $3$, quindi non ha zeri. A destra: i moduli dei coefficienti di Fourier di $1 / (2 + \cos t)$ in scala logaritmica. Stanno su una retta, quindi decrescono geometricamente.
:::

Per una $f$ qualsiasi non c'è una formula. Wiener dimostrò nel 1932 che la risposta è sempre sì, con un lungo ragionamento basato su pezzi locali di $f$. Nel 1941 Gelfand diede una dimostrazione di poche righe. Le funzioni con serie di Fourier assolutamente convergente formano un'algebra di Banach. I suoi funzionali moltiplicativi sono le valutazioni nei punti $t$. Un elemento che nessuno di questi funzionali manda in $0$ è invertibile.

Questo capitolo costruisce questa teoria. Estende lo spettro del Capitolo 8 dagli operatori agli elementi di un'algebra di Banach e rappresenta ogni algebra di Banach commutativa come algebra di funzioni continue su uno spazio compatto. Per le algebre con un'involuzione e l'identità $\lVert a^* a \rVert = \lVert a \rVert^2$ la rappresentazione è esatta. Questo dà le funzioni continue di un operatore normale, la sua radice quadrata e la sua decomposizione polare.

## Obiettivi

Dopo questo capitolo potrai:

- calcolare nelle algebre di Banach $B(X)$, $C(K)$, $\ell^1(\mathbb{Z})$ e nell'algebra del disco, e trovare inversi con la serie di Neumann;
- trovare lo spettro e il raggio spettrale di un elemento di un'algebra di Banach;
- trovare i caratteri di un'algebra di Banach commutativa e identificare il suo spazio dei caratteri come spazio compatto;
- calcolare la trasformata di Gelfand di $\ell^1(\mathbb{Z})$ e dimostrare il lemma di Wiener;
- dimostrare che una C\*-algebra commutativa con unità è l'algebra di tutte le funzioni continue sul suo spazio dei caratteri;
- formare funzioni continue di un operatore normale e calcolare radici quadrate e decomposizioni polari.

## Prerequisiti

Da N3 ti serve la serie di Neumann (@prop:cmap-neumann). Da A2 ti servono le matrici positive e le loro radici quadrate (@thm:spec-square-root) e la decomposizione polare (@thm:spec-polar). Da G1 ti servono gli spazi compatti di Hausdorff e le loro funzioni continue (@thm:tcpt-homeomorphism). Da questo libro ti servono i quozienti di spazi di Banach (@thm:bsp-quotient-banach) e lo spettro del Capitolo 8 (@def:sptr-spectrum, @thm:sptr-nonempty, @thm:sptr-gelfand, @thm:sptr-self-adjoint). Ti servono anche la topologia debole\*, il teorema di Banach-Alaoglu e il teorema di Stone-Weierstrass del Capitolo 7 (@def:wtop-weak-star, @thm:wtop-alaoglu, @thm:wtop-de-branges).

Gli scalari sono complessi, come nel Capitolo 8. Un'algebra di Banach si indica con $A$, i suoi elementi con $a, b, c$ e la sua unità con $1$. Scriviamo $z - a$ per $z 1 - a$. La lettera $K$ è uno spazio compatto di Hausdorff, non l'operatore della corda. Le successioni $e_n$ hanno $1$ al posto $n$ e $0$ altrove, $\mathbb{T}$ è la circonferenza unitaria e $\mathbb{N} = \{0, 1, 2, \ldots\}$.
