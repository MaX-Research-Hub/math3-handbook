---
title: 'Spazi normati e spazi di Banach'
source: content/N7-functional-analysis/01-banach-spaces/index.md
source_hash: "11ca0f04"
translator: agent
reviewed_by: ""
---

Quanto distano le funzioni $f(x) = x^2$ e $g(x) = x$ su $[0, 1]$? La distanza massima è $\frac14$, in $x = \frac12$. L'area tra i grafici è $\int_0^1 (x - x^2) \, dx = \frac16$. Lo scarto quadratico medio è $\big( \int_0^1 (x - x^2)^2 \, dx \big)^{1/2} = \sqrt{1/30} \approx 0.183$. Ciascuno di questi numeri è una norma di $f - g$, e ogni norma definisce uno spazio di funzioni diverso. La @fig:bsp-opening mostra il primo: $f$ resta nella striscia di semiampiezza $\frac14$ attorno a $g$, e tocca il bordo della striscia in $x = \frac12$.

::: figure fig:bsp-opening {fig=n7-bsp-opening width=0.7}
La retta $g(x) = x$ e la parabola $f(x) = x^2$ su $[0, 1]$, con la striscia di semiampiezza $\varepsilon = \frac14$ attorno a $g$. La parabola resta nella striscia, e il segmento verticale in $x = \frac12$ è la distanza massima $\lVert f - g \rVert_\infty = \frac14$.
:::

Questo capitolo raccoglie gli spazi normati che il resto del libro usa e si chiede quali sono completi. Poi aggiunge quattro strumenti che N3 non aveva: quozienti, la forma della palla unitaria, basi e isomorfismi. In dimensione finita tutti e quattro sono semplici. In dimensione infinita ciascuno ha bisogno di un teorema o ha un controesempio.

## Obiettivi

Dopo questo capitolo potrai:

- calcolare le norme in $\ell^p$, $c_0$, $C[0, 1]$ e $L^p$, e confrontare gli spazi per inclusione;
- dimostrare che $\ell^p$ è completo, e costruire il completamento di uno spazio normato;
- calcolare una norma quoziente, e trovare una proiezione limitata su un sottospazio chiuso di codimensione finita;
- stabilire se uno spazio è strettamente convesso o uniformemente convesso, e trovare il punto più vicino di un insieme chiuso e convesso;
- stabilire se uno spazio è separabile, e sviluppare una funzione continua nella base di Faber-Schauder;
- costruire un isomorfismo tra due spazi normati, e usare i punti estremi di una palla unitaria per dimostrare che due spazi non sono isometrici.

## Prerequisiti

Da N3 ti servono gli spazi normati e gli spazi di Banach (@def:nsp-normed-space, @def:nsp-banach-space), il criterio di convergenza assoluta delle serie (@thm:nsp-absolute-series) e le applicazioni lineari limitate (@thm:nsp-bounded-continuous). Ti servono anche i risultati in dimensione finita (@cor:nsp-finite-dim, @thm:nsp-riesz-lemma), gli spazi separabili (@def:mtop-separable) e il completamento di uno spazio metrico (@thm:cmpl-completion-exists). Da N6 ti servono gli spazi $L^p$ con le disuguaglianze di Hölder e Minkowski, e il teorema di Riesz-Fischer (@thm:lsp-riesz-fischer). Da A2 ti serve lo spazio quoziente $V/W$ (@def:quo-quotient-space).

Tutti gli spazi di questo capitolo hanno scalari reali, come in N3 e in N6. La maggior parte delle definizioni e dei teoremi vale anche per scalari complessi, con piccole modifiche.
