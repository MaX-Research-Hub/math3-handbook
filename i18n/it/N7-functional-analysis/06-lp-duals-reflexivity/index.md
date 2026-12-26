---
title: 'I duali degli spazi $L^p$ e la riflessività'
source: content/N7-functional-analysis/06-lp-duals-reflexivity/index.md
source_hash: "e23e5098"
translator: agent
reviewed_by: ""
---

Sia $f(t) = 1 - 2t$ su $[0, 1]$, come vettore di $L^3[0, 1]$. Tra le funzioni $g$ con $\lVert g \rVert_{3/2} \le 1$, quale rende $\int_0^1 f g$ il più grande possibile? Per la disuguaglianza di Hölder l'integrale è al più $\lVert f \rVert_3 = 4^{-1/3} \approx 0.630$. Il segno $g = \operatorname{sgn} f$ dà $\int |f| = \frac12$, e $g = (\frac52)^{2/3} f$ dà circa $0.614$. La funzione $g = 4^{2/3} (1 - 2t) |1 - 2t|$ raggiunge questo valore. La @fig:refl-opening lo mostra.

::: figure fig:refl-opening {fig=n7-refl-opening width=0.95}
A sinistra: la funzione $f(t) = 1 - 2t$, la funzione $g = 4^{2/3} f |f|$ per cui la disuguaglianza di Hölder è un'uguaglianza, e il segno di $f$, tratteggiato. A destra: i prodotti $f g$ e $f \operatorname{sgn} f = |f|$. I loro integrali sono $4^{-1/3} \approx 0.630$ e $\frac12$.
:::

Quindi ogni $f \ne 0$ in $L^3$ ha un funzionale $h \mapsto \int h g$ di norma $1$ che raggiunge la sua norma in $f / \lVert f \rVert_3$. Questo capitolo dimostra il viceversa: ogni funzionale limitato su $L^p$ con $1 < p < \infty$ è della forma $h \mapsto \int h g$ per un $g \in L^q$. Lo stesso vale per $p = 1$ e una misura σ-finita, ma non per $p = \infty$. Gli spazi $L^p$ con $1 < p < \infty$ sono allora riflessivi: l'immersione canonica nel biduale è suriettiva. La seconda metà del capitolo studia gli spazi riflessivi. La convessità uniforme implica la riflessività, e in uno spazio riflessivo ogni funzionale raggiunge la sua norma.

## Obiettivi

Dopo questo capitolo potrai:

- trovare la funzione di $L^q$ che raggiunge la norma di un vettore di $L^p$ e calcolare la norma di un funzionale su $L^p$;
- dimostrare che il duale di $L^p$ è $L^q$ per $1 < p < \infty$, con il teorema di Radon-Nikodym, e che il duale di $L^1$ è $L^\infty$ per una misura σ-finita;
- dimostrare che il duale di $L^\infty[0, 1]$ è più grande di $L^1[0, 1]$;
- stabilire quali spazi classici sono riflessivi e dimostrare che $\ell^1$, $c_0$, $\ell^\infty$, $L^1[0, 1]$ e $C[0, 1]$ non lo sono;
- dimostrare che uno spazio uniformemente convesso è riflessivo e calcolare il modulo di convessità di $\ell^p$ nel piano;
- estendere la riflessività a sottospazi chiusi, quozienti, duali e spazi isomorfi;
- trovare funzionali che non raggiungono la loro norma e un sottospazio chiuso senza punto più vicino.

## Prerequisiti

Da N6 ti servono gli spazi $L^p(\mu)$ (@def:lsp-space), la disuguaglianza di Hölder con il caso di uguaglianza (@thm:lsp-holder), le classi dense del @thm:lsp-dense e il teorema di Radon-Nikodym (@thm:radn-radon-nikodym). Dal Capitolo 1 ti servono la convessità uniforme e il teorema di Clarkson (@def:bsp-uniformly-convex, @prop:bsp-clarkson), i quozienti (@def:bsp-quotient-norm) e gli isomorfismi (@def:bsp-isomorphism). Dal Capitolo 3 ti servono lo spazio duale e i duali di $c_0$, $\ell^1$ e $\ell^p$ (@def:bop-dual, @thm:bop-dual-ell1, @thm:bop-dual-ellp). Dal Capitolo 4 ti servono i funzionali normanti (@thm:hahn-norming), il biduale (@def:hahn-bidual) e i limiti di Banach (@def:hahn-banach-limit).

Gli scalari sono reali. Una misura $\mu$ è data su uno spazio misurabile $(\Omega, \mathcal{A})$, e $p$ e $q$ sono esponenti coniugati, $\frac1p + \frac1q = 1$, con $q = \infty$ per $p = 1$.
