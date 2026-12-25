---
title: Il lemma di Yoneda
source: content/F6-category-theory/04-yoneda/index.md
source_hash: "4cdbb39b"
translator: agent
reviewed_by: ""
---

Un oggetto di una categoria non ha interno. Un insieme ha elementi e un gruppo ha una tabella moltiplicativa, ma un oggetto $X$ di una categoria astratta è solo un punto in cui le frecce entrano e da cui escono. Questo capitolo mostra che le frecce bastano. Un oggetto è determinato, a meno di isomorfismo, dai morfismi verso di esso da tutti gli oggetti, sé stesso incluso. La @fig:yon-cayley disegna l'idea per un gruppo, dove si tratta del teorema di Cayley.

::: figure fig:yon-cayley {fig=f6-yon-cayley width=0.85}
Il gruppo $S_3$, con $s = (1\,2)$ e $t = (1\,2\,3)$, agisce su sé stesso per moltiplicazione a sinistra. A sinistra: la permutazione $h \mapsto s h$. A destra: la permutazione $h \mapsto t h$. Ogni elemento è una permutazione dei sei elementi, come nel teorema di Cayley. Il programma calcola tutte e sei le permutazioni e verifica che $g \mapsto (h \mapsto g h)$ è un omomorfismo iniettivo $S_3 \to S_6$ e che ogni moltiplicazione a sinistra commuta con ogni moltiplicazione a destra.
:::

I morfismi verso $X$ formano un funtore $\operatorname{Hom}(-, X)$ dalla categoria opposta a $\mathsf{Set}$, un prefascio. Il lemma di Yoneda dice che una trasformazione naturale da $\operatorname{Hom}(-, X)$ a un prefascio qualsiasi $F$ è determinata da un elemento di $F(X)$, e che ogni elemento ne determina una. Come prima conseguenza, $X \mapsto \operatorname{Hom}(-, X)$ è un funtore pienamente fedele da una categoria piccola a una categoria di prefasci, l'immersione di Yoneda. Per un gruppo è il teorema di Cayley. Per un insieme parzialmente ordinato è l'immersione nei suoi insiemi discendenti.

La seconda conseguenza è un linguaggio per le proprietà universali. I volumi precedenti ne hanno dimostrate diverse: il gruppo libero, l'anello dei polinomi, il campo delle frazioni, l'anello quoziente, il prodotto tensoriale, il prodotto e il quoziente di spazi. Ognuna afferma che un certo funtore verso $\mathsf{Set}$ è isomorfo a un funtore Hom. Il lemma di Yoneda dimostra allora una volta per tutte che l'oggetto con la proprietà è unico, a meno di un unico isomorfismo.

Le ultime sezioni trasformano il lemma in un criterio e in un calcolo. Un prefascio è rappresentabile esattamente quando la sua categoria degli elementi ha un oggetto terminale. Su una categoria finita un prefascio è una tabella finita, e un pacchetto Go `yoneda` elenca le trasformazioni naturali con una ricerca e confronta il loro numero con quello previsto dal lemma.

## Obiettivi

Dopo questo capitolo saprai:

- definire i prefasci e i funtori rappresentabili, e dimostrare che l'insieme delle parti, gli insiemi aperti, le unità di un anello e l'insieme sottostante di un gruppo sono rappresentabili;
- enunciare e dimostrare il lemma di Yoneda, e dire in che senso la biiezione è naturale;
- dimostrare che l'immersione di Yoneda è pienamente fedele, e leggere il teorema di Cayley e l'immersione di un insieme parzialmente ordinato nei suoi insiemi discendenti come due casi di essa;
- scrivere una proprietà universale come rappresentazione, e dimostrare che un oggetto rappresentante è unico a meno di un unico isomorfismo;
- costruire la categoria degli elementi di un prefascio e usarla per decidere se il prefascio è rappresentabile;
- calcolare le trasformazioni naturali tra prefasci su una categoria finita, e verificare il conteggio previsto dal lemma.

## Prerequisiti

Dal Capitolo 1 servono le [[category|categorie]], gli [[hom-set|insiemi Hom]], la categoria di un [[preorder|preordine]], la [[opposite-category|categoria opposta]] e le [[small-category|categorie piccole]]. Dal Capitolo 2 servono i [[contravariant-functor|funtori contravarianti]], gli [[hom-functor|funtori Hom]], i [[fully-faithful-functor|funtori pienamente fedeli]], le [[natural-transformation|trasformazioni naturali]], gli [[natural-isomorphism|isomorfismi naturali]] e la [[functor-category|categoria di funtori]]. Dal Capitolo 3 servono le [[equivalence-of-categories|equivalenze di categorie]]. Da A3 servono le [[group-action|azioni di gruppo]] e il teorema di Cayley (A3, Capitolo 4), e i [[free-group|gruppi liberi]] (A3, Capitolo 11). Da A4 servono le [[ring-unit|unità di un anello]] (A4, Capitolo 1), gli [[quotient-ring|anelli quoziente]] (A4, Capitolo 2), il [[field-of-fractions|campo delle frazioni]] (A4, Capitolo 3) e gli [[polynomial-ring|anelli dei polinomi]] (A4, Capitolo 5). Da A2 serve lo [[dual-space|spazio duale]] (A2, Capitolo 3) e il [[tensor-product|prodotto tensoriale]] (A2, Capitolo 11). Da G1 servono le [[topology|topologie]], lo [[sierpinski-space|spazio di Sierpiński]] (G1, Capitolo 1), e le topologie [[product-topology|prodotto]] e [[quotient-topology|quoziente]] (G1, Capitolo 3).
