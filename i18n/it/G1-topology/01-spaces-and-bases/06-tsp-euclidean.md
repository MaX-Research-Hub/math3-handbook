---
title: "Collegamento: insieme aperti di $\\mathbb{R}^n$"
source: content/G1-topology/01-spaces-and-bases/06-tsp-euclidean.md
source_hash: "a4c1a49e"
translator: agent
reviewed_by: ""
---

Questa sezione collega il capitolo agli insiemi aperti di $\mathbb{R}^n$ in N2. I capitoli successivi non la usano.

## Gli insiemi aperti di $\mathbb{R}^n$ {#sec:tsp-link-n2 link=N2}

N2 chiama un insieme $U \subseteq \mathbb{R}^n$ [[open-set|aperto]] quando ogni suo punto è il centro di una palla contenuta in $U$ (@def:open-set). Per la @prop:top-unions-intersections, le unioni e le intersezioni finite di questi insiemi sono aperti, e $\emptyset$ e $\mathbb{R}^n$ sono aperti. Formano quindi una topologia su $\mathbb{R}^n$, la topologia standard, e le palle ne sono una base.

Le altre nozioni di N2 coincidono con quelle di questo capitolo. Gli [[closed-set|insiemi chiusi]] della @def:closed-set sono i complementari degli insiemi aperti. L'[[interior|interno]] della @def:interior è l'unione degli insiemi aperti contenuti in un insieme, e la [[closure|chiusura]] della @def:closure è l'intersezione degli insiemi chiusi che lo contengono, come mostra la @prop:top-interior-closure. Quindi un teorema di questo capitolo su uno spazio topologico vale per $\mathbb{R}^n$ con i significati di N2.

N2 usa anche le palle rispetto alla norma del massimo, che sono cubi aperti. Ogni palla euclidea contiene un cubo con lo stesso centro, e ogni cubo contiene una palla. Per la @prop:tsp-finer-bases le due basi generano la stessa topologia. Per $n = 2$ i cubi sono i prodotti $(a, b) \times (c, d)$ di intervalli aperti.

::: check chk:tsp-link-n2
1. L'insieme $\{(x, y) : x > 0\}$ è aperto nella topologia standard di $\mathbb{R}^2$? Trova un insieme della base centrato in $(1, 5)$ e contenuto in questo insieme.
2. Le palle di raggio minore di $1$ formano anche loro una base della topologia standard di $\mathbb{R}^n$?
:::
