---
title: Il teorema di Maschke
source: content/A8-representations-of-finite-groups/02-maschke/index.md
source_hash: "9a60127a"
translator: agent
reviewed_by: ""
---

Lo scambio $s(x, y) = (y, x)$ di $\mathbb{R}^2$ lascia fissa la retta diagonale $y = x$ e lascia fissa anche la retta $y = -x$. Quindi il piano si spezza in due rette che lo scambio lascia fisse. Lo scorrimento $A = \begin{pmatrix} 1 & 1 \\ 0 & 1 \end{pmatrix}$ della @sec:rgal-small, su $\mathbb{F}_2$, lascia fissa la retta di $e_1$ e sposta le altre due rette (@fig:msk-opening). Entrambe le applicazioni danno rappresentazioni del gruppo $C_2$ di ordine $2$ su un piano. Perché nel primo caso il piano si spezza in due rette e nel secondo no?

::: figure fig:msk-opening {fig=a8-msk-opening width=0.95}
A sinistra: lo scorrimento $A$ sui quattro punti di $\mathbb{F}_2^2$. Lascia fissa la retta $\{00, 10\}$ e scambia le rette $\{00, 01\}$ e $\{00, 11\}$, quindi la retta invariante non ha un complemento invariante. A destra: lo scambio $s$ di $\mathbb{R}^2$ lascia fisse le rette $y = x$ e $y = -x$. Il punto $\bar{\pi}v$ è il punto medio di $v$ e $sv$ e giace sulla diagonale.
:::

Questo capitolo risponde con il teorema di Maschke. Se la caratteristica di $k$ non divide $|G|$, allora ogni sottorappresentazione ha un complemento invariante e ogni rappresentazione è una somma diretta di irriducibili. La dimostrazione prende una qualsiasi proiezione sulla sottorappresentazione e ne fa la media sul gruppo. La stessa media fornisce i vettori che il gruppo fissa. Su $\mathbb{C}$ essa fornisce un prodotto scalare che il gruppo lascia invariante, per cui ogni rappresentazione è unitaria. Poi spezziamo una rappresentazione nelle sue componenti isotipiche, mostriamo che la rappresentazione regolare contiene ogni rappresentazione irriducibile tante volte quanto il suo grado e vediamo come cambiano le risposte al variare del campo.

## Obiettivi

Dopo questo capitolo saprai:

- fare la media di una proiezione su un gruppo finito per trovare un complemento invariante, e spiegare perché il metodo non funziona quando la caratteristica divide $|G|$;
- dimostrare il teorema di Maschke e il suo viceversa, e dedurre che $k[G]$ è un anello semisemplice;
- calcolare $\dim V^G$ dalle tracce con l'elemento di media;
- costruire un prodotto scalare invariante, rendere unitaria una rappresentazione e dimostrare che ogni $\rho(g)$ è diagonalizzabile su $\mathbb{C}$;
- trovare le componenti isotipiche e le loro molteplicità come dimensioni di spazi di applicazioni equivarianti;
- dimostrare che $\mathbb{C}[G]$ contiene ogni rappresentazione irriducibile $W$ esattamente $\dim W$ volte, e scrivere la trasformata di Fourier di $C_n$ e di $S_3$;
- dire per quali campi $k[S_3]$ è semisemplice.

## Prerequisiti

Dal Capitolo 1 servono [[subrepresentation|sottorappresentazioni]], [[intertwining-map|applicazioni equivarianti]], [[invariant-vectors|vettori invarianti]] e la [[regular-representation|rappresentazione regolare]], con il dizionario tra rappresentazioni e moduli. Da A6 servono [[semisimple-module|moduli semisemplici]], [[isotypic-component|componenti isotipiche]] e il [[schur-lemma|lemma di Schur]] (Capitolo 10), e il [[artin-wedderburn-theorem|teorema di Artin-Wedderburn]] per le algebre di gruppo (Capitolo 11). Da A2 servono [[hermitian-inner-product|prodotti scalari hermitiani]], [[unitary-operator|matrici unitarie]] e la [[discrete-fourier-transform|trasformata di Fourier discreta]] (Capitolo 8), e il [[minimal-polynomial|polinomio minimo]] (Capitolo 5). Da A3 serve il [[burnside-lemma|lemma di Burnside]] (Capitolo 4), e da A4 servono [[idempotent-element|idempotenti]] e il [[module-of-operator|modulo di un operatore]].
