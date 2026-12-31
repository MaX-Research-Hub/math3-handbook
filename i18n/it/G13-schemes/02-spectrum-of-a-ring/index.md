---
title: Lo spettro di un anello
source: content/G13-schemes/02-spectrum-of-a-ring/index.md
source_hash: "819ec849"
translator: agent
reviewed_by: ""
---

Il polinomio $t^2(t - 1)$ è una funzione su una retta. È zero in $1$, è zero due volte in $0$, e in $2$ ha valore $4$. Il numero $90 = 2 \cdot 3^2 \cdot 5$ si comporta allo stesso modo, se si considerano i numeri primi come punti. È zero in $2$ e in $5$, è zero due volte in $3$, e in $7$ ha valore $6$, il suo resto (@fig:aff-opening). Allora su quale spazio il numero $90$ è una funzione?

::: figure fig:aff-opening {fig=g13-aff-opening width=0.95}
Il numero $90$ come funzione sui numeri primi. Il valore in $p$ è la classe di $90$ modulo $p$, e l'ordine dello zero in $p$ è l'esponente di $p$ in $90$. Tra i primi non ci sono punti, quindi la curva è solo un disegno. Interseca la retta in $2$ e $5$, e la tocca in $3$.
:::

Lo spazio è $\operatorname{Spec}\mathbb{Z}$, e la stessa costruzione funziona per ogni anello commutativo $A$. In A7 lo spettro $\operatorname{Spec} A$ era uno spazio topologico. Ora aggiungiamo le sue funzioni. Sull'insieme $D(f)$ dove $f$ non ha zeri, le funzioni sono le frazioni $a/f^n$. Queste frazioni si incollano. Ciò rende $\operatorname{Spec} A$ uno spazio localmente anellato, e gli spazi di questa forma sono gli schemi affini.

Non si perde nulla. L'anello si può ritrovare come anello delle funzioni sullo spazio, e le applicazioni tra schemi affini sono gli omomorfismi di anelli in direzione opposta. Questo è il dizionario di G7 tra varietà affini e i loro anelli, ma ora per tutti gli anelli commutativi.

## Obiettivi

Dopo questo capitolo potrai:

- elencare i punti di $\operatorname{Spec}$ di $\mathbb{Z}$, $\mathbb{R}[x]$, $\mathbb{Z}[x]$ e $\mathbb{Z}/n$, con i loro campi residui;
- dimostrare che le frazioni che coincidono sulle intersezioni si incollano, e calcolare l'elemento incollato;
- descrivere tutti i morfismi da uno spazio localmente anellato a uno schema affine mediante omomorfismi di anelli;
- distinguere due sottoschemi chiusi con gli stessi punti, e calcolare un'intersezione con la somma di due ideali;
- trovare la fibra di un'applicazione tra spettri, con il suo anello;
- dimostrare che il piano privato dell'origine non è uno schema affine.

## Prerequisiti

Ti serve il Capitolo 1 di questo libro. Da A7 ti servono i Capitoli 1 e 2: lo spettro con la sua topologia, e [[ring-localization|localizzazione]]. Da A6 ti serve il [[tensor-product-algebras|prodotto tensoriale]] di algebre, e da F6 l'[[equivalence-of-categories|equivalenza tra categorie]]. La @sec:g13-recall elenca questi fatti con le loro etichette. La @sec:aff-fibres usa il fatto che un'algebra di dimensione finita su un campo è un prodotto di [[local-ring|anelli locali]].
