---
title: 'La categoria di Baire al lavoro: limitatezza uniforme, applicazione aperta e grafico chiuso'
source: content/N7-functional-analysis/05-baire-at-work/index.md
source_hash: "c3e1ccfd"
translator: agent
reviewed_by: ""
---

Sia $T_k f = k \big( f(1/k) - f(0) \big)$, la pendenza della secante di $f$ su $[0, 1/k]$. Per un polinomio $p$, $T_k p$ tende a $p'(0)$, quindi i numeri $T_k p$ restano limitati. Per $f(x) = \sqrt{x}$ non è così: $T_k f = \sqrt{k}$. La @fig:omap-opening mostra entrambi i casi. Sui polinomi con la norma del sup, ogni $T_k$ è limitato e la famiglia è limitata in ogni punto, ma le norme crescono. Nello spazio completo $C[0, 1]$ questo non può accadere, e una funzione come $\sqrt{x}$ deve esistere.

::: figure fig:omap-opening {fig=n7-omap-opening width=0.95}
A sinistra: $\sqrt{x}$ e le sue secanti su $[0, 1]$, $[0, \frac14]$ e $[0, \frac1{16}]$, con pendenze $1$, $2$ e $4$. A destra: le pendenze $T_k \sqrt{x} = \sqrt{k}$ crescono, mentre $T_k p = 1 - 1/k$ per $p(x) = x - x^2$ tende a $p'(0) = 1$.
:::

In N3 abbiamo dimostrato il teorema di Baire e il principio di limitatezza uniforme. Questo capitolo li applica agli spazi di Banach, dove danno tre teoremi sugli operatori limitati. Il teorema di Banach-Steinhaus stabilisce quando gli operatori convergono in ogni punto. Il teorema dell'applicazione aperta mostra che un operatore limitato su uno spazio di Banach trasforma insiemi aperti in insiemi aperti, e quindi una biiezione limitata ha inversa limitata. Il teorema del grafico chiuso permette di dimostrare che un operatore è limitato a partire da una condizione più debole sul suo grafico.

## Obiettivi

Dopo questo capitolo potrai:

- stabilire dalle norme se una successione di operatori converge in ogni punto, come per le formule di quadratura e le somme parziali di Fourier;
- dimostrare il teorema dell'applicazione aperta con il teorema di Baire e le approssimazioni successive;
- usare il teorema dell'inverso limitato per confrontare norme complete e per mostrare che un'applicazione non è suriettiva;
- dimostrare che un operatore è limitato con il teorema del grafico chiuso, e riconoscere operatori chiusi non limitati;
- trovare una proiezione limitata su un sottospazio complementato;
- risolvere un'equazione integrale non lineare con il metodo di Newton, sapendo della derivata solo che è una biiezione.

## Prerequisiti

Da N3 ti servono il teorema di Baire (@thm:baire-category, @cor:baire-category) e il principio di limitatezza uniforme (@thm:baire-uniform-boundedness). Ti servono anche il teorema di Weierstrass (@thm:sw-weierstrass), il teorema della funzione inversa e il metodo di Newton negli spazi di Banach (@thm:bder-inverse-function, @thm:bder-newton). Dal Capitolo 1 ti servono i quozienti e i sottospazi complementati (@def:bsp-quotient-norm, @def:bsp-complemented). Dal Capitolo 2 ti servono le proiezioni ortogonali (@prop:hilb-projection-operator). Dal Capitolo 3 ti servono lo spazio duale e l'operatore di Volterra (@def:bop-dual, @def:bop-volterra), e dal Capitolo 4 il biduale (@def:hahn-bidual).

Gli scalari sono reali. Tutti gli operatori sono lineari, e un operatore su uno spazio normato è limitato, tranne dove il testo gli assegna un dominio.
