---
title: La quadratura del cerchio
source: content/A5-galois-theory/03-ruler-compass/05-rcc-circle.md
source_hash: "7570d5bb"
translator: agent
reviewed_by: ""
---

Un cerchio di raggio 1 ha area $\pi$. Un quadrato con la stessa area ha lato $\sqrt\pi$. Quindi il cerchio è quadrabile esattamente quando $\sqrt\pi$ è costruibile.

## Teorema di Lindemann

Se $\sqrt\pi$ fosse costruibile, lo sarebbe anche il suo quadrato $\pi$, per la @prop:rcc-field. Per il @thm:rcc-wantzel, $\pi$ sarebbe allora algebrico su $\mathbb{Q}$. Nel 1882 Ferdinand von Lindemann dimostrò che non lo è [@lindemann1882].

::: proposition prop:rcc-squaring (Il cerchio non è quadrabile) {lean="none: the proof rests on the link between the steps of ruler and compass and quadratic extensions, which is long and left to a later pass"}
Il numero $\pi$ è trascendente su $\mathbb{Q}$ (Lindemann, @thm:cns-lindemann). Quindi $\sqrt\pi$ non è costruibile e il cerchio non è quadrabile con riga e compasso.
:::

::: proof
La seconda frase segue dalla prima per il ragionamento qui sopra. La prima è il teorema di Lindemann, che non dimostriamo: la sua dimostrazione usa l'analisi.
:::

Il metodo di Wantzel riduce il problema a un enunciato sul numero $\pi$, e l'algebra non può dimostrare quell'enunciato. La dimostrazione di Lindemann mostra di più: $e^\alpha$ è trascendente per ogni $\alpha \neq 0$ algebrico. Poiché $e^{i\pi} = -1$ è algebrico, $i\pi$ non è algebrico, e nemmeno $\pi$ lo è.

## La maggior parte dei numeri non è costruibile

È più facile vedere che la maggior parte dei numeri reali non è costruibile che trovarne uno esplicitamente. Una costruzione è un elenco finito di passi, e ogni passo sceglie tra un numero finito di rette, circonferenze e punti d'incontro. Quindi le costruzioni sono numerabili, e i numeri costruibili sono numerabili. I numeri reali non sono numerabili. Il Capitolo 11 usa lo stesso ragionamento per mostrare che esistono numeri trascendenti, senza nominarne uno. Entrambi i ragionamenti non dicono nulla su $\pi$, il che è proprio il motivo per cui serve il teorema di Lindemann.

::: example ex:rcc-355-113 (Una buona approssimazione)
La frazione $\frac{355}{113} = 3.14159292\ldots$ differisce da $\pi = 3.14159265\ldots$ per meno di $3 \cdot 10^{-7}$. Un quadrato di lato $\sqrt{355/113}$ è costruibile, e la sua area differisce da quella del cerchio di raggio 1 per meno di una parte su dieci milioni. Nel senso del @pit:rcc-approximate, questa non è una quadratura del cerchio.
:::

::: check chk:rcc-circle
1. Dimostra che se il cerchio fosse quadrabile, allora si potrebbe costruire un segmento di lunghezza $\pi$.
2. Il numero $\pi + \sqrt 2$ è costruibile? E $\pi^2$?
3. I numeri costruibili sono numerabili. I numeri algebrici di grado 2 su $\mathbb{Q}$ sono numerabili?
:::
