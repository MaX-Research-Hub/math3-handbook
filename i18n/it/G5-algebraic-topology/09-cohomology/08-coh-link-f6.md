---
title: "Collegamento: funtori rappresentabili"
source: content/G5-algebraic-topology/09-cohomology/08-coh-link-f6.md
source_hash: "41ec988f"
translator: agent
reviewed_by: ""
---

F6 chiama un funtore rappresentabile quando è l'insieme delle applicazioni in un oggetto fissato. Questa sezione riformula la Sezione 9.7 in quel linguaggio. I capitoli successivi non la usano.

## La coomologia come applicazioni in uno spazio {#sec:coh-link-representable link=F6}

Sia $\mathcal{H}$ la categoria i cui oggetti sono i complessi CW connessi e i cui morfismi sono le classi di omotopia di applicazioni. Il funtore $H^1(\cdot; \mathbb{Z})$, composto con il funtore dimenticante verso gli insiemi, è un prefascio su $\mathcal{H}$ (@def:yon-presheaf). Per il @thm:coh-circle-maps le biiezioni $[X, S^1] \to H^1(X; \mathbb{Z})$, $[f] \mapsto f^* u$, sono naturali in $X$. Quindi questo prefascio è rappresentabile, con la circonferenza come oggetto rappresentante (@def:yon-representable) e $u$ come elemento universale (@def:yon-universal-element).

Per il lemma di Yoneda (@thm:yon-lemma), le applicazioni naturali da questo prefascio a se stesso corrispondono agli elementi di $H^1(S^1; \mathbb{Z}) \cong \mathbb{Z}$. Ognuna è quindi una moltiplicazione per un intero $k$ e, sulle applicazioni, è la composizione con l'applicazione $z \mapsto z^k$ della circonferenza.

Lo stesso vale in ogni grado. Per ogni gruppo abeliano $G$ e $n \ge 1$ esiste un complesso CW con $\pi_n \cong G$ e tutti gli altri gruppi di omotopia banali, lo spazio di Eilenberg-MacLane di $G$ in grado $n$. Allora $H^n(X; G)$ è l'insieme delle classi di omotopia delle applicazioni da $X$ a questo spazio, in modo naturale in $X$. Il teorema di rappresentabilità di Brown [@brown1962] è un inverso di questo fatto. Sia $F$ un funtore controvariante dalla categoria omotopica dei complessi CW connessi puntati agli insiemi puntati. Supponi che $F$ mandi somme wedge arbitrarie in prodotti. Supponi inoltre che valga la seguente proprietà di Mayer-Vietoris. Sia $X = A \cup B$ per sottocomplessi $A$ e $B$ tali che $A$, $B$ e $A \cap B$ siano connessi e contengano il punto base. Allora elementi qualsiasi di $F(A)$ e $F(B)$ che coincidono su $A \cap B$ sono restrizioni di un unico elemento di $F(X)$. Allora $F$ è rappresentabile.
