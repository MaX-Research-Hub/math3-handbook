---
title: "Gruppi amenabili"
source: content/G17-geometric-group-theory/07-amenability/index.md
source_hash: "438b5685"
translator: agent
reviewed_by: ""
---

Prendi un quadrato di $100$ punti nella griglia del piano. Ne escono solo $40$ lati, e per quadrati più grandi il bordo diventa piccolo rispetto all'area. Ora prendi un pezzo finito dell'albero di $F_2$. Comunque tu lo scelga, ne escono più di due lati per ogni punto (@fig:amen-opening).

::: figure fig:amen-opening {fig=g17-amen-opening width=1.0}
A sinistra: un quadrato di $25$ punti in $\mathbb{Z}^2$, e i $20$ lati che ne escono. A destra: la palla di raggio $2$ nell'albero di $F_2$ con $17$ punti, e i $36$ lati che ne escono.
:::

Un gruppo il cui grafo di Cayley ha insiemi finiti con un bordo relativamente piccolo si dice *amenabile*. Dimostreremo che in tal caso il gruppo ha una misura invariante per tutti i suoi sottoinsiemi, e che altrimenti ha un paradosso come quello di Banach e Tarski. La stessa distinzione tra due classi compare nella norma di un operatore e nelle probabilità di ritorno di una passeggiata aleatoria.

## Obiettivi

Dopo questo capitolo potrai:

- trovare insiemi finiti con bordo piccolo nelle griglie, nel gruppo del lampionaio e nel gruppo di Heisenberg;
- passare da insiemi finiti a una misura invariante e viceversa;
- costruire una decomposizione paradossale a partire da un'applicazione che assume ogni valore due volte;
- decidere se un gruppo è amenabile dai suoi sottogruppi, quozienti ed estensioni;
- confrontare la costante isoperimetrica con la norma dell'operatore di media e con le probabilità di ritorno.

## Prerequisiti

Ti servono i grafi di Cayley e la metrica delle parole (@def:wmet-word-metric), gli esempi della @sec:wmet-gallery, le quasi-isometrie (@def:qiso-quasi-isometry) e la crescita (@def:grow-exponential). Dall'analisi ti servono i prodotti compatti (@thm:tych-tychonoff), la separazione di insiemi convessi (@cor:hahn-closed-convex) e gli operatori autoaggiunti (@thm:sptr-self-adjoint).

Come nei capitoli precedenti, un gruppo agisce sul suo grafo di Cayley a sinistra, e i lati vanno da $x$ a $xs$. La lunghezza di $x$ è $|x|$, e $B(n)$ è la palla di raggio $n$ attorno a $1$. Il gruppo libero $F_2$ ha la base $a, b$, e $F$ senza indice è un insieme finito.
