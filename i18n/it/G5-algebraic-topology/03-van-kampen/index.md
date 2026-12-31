---
title: Il teorema di Seifert-van Kampen
source: content/G5-algebraic-topology/03-van-kampen/index.md
source_hash: "9859165c"
translator: agent
reviewed_by: ""
---

Il Capitolo 2 ha calcolato il gruppo fondamentale della circonferenza, delle sfere e dei prodotti. La maggior parte degli spazi di questo volume non è tra questi. La figura a otto è due circonferenze incollate in un punto, il toro è un quadrato con i lati identificati (@fig:svk-opening), e il complementare di un nodo è lo spazio con una curva rimossa. Ognuno si ottiene incollando pezzi di cui conosciamo i gruppi. Questo capitolo dimostra il teorema di Seifert-van Kampen, che calcola il gruppo di un'unione a partire dai gruppi dei suoi pezzi. Poi trova i gruppi dei sei spazi ricorrenti, di tutti i grafi finiti, delle superfici chiuse e del nodo trifoglio.

::: figure fig:svk-opening {fig=g5-svk-opening width=0.9}
La figura a otto $S^1 \vee S^1$ con i lacci $a$ e $b$ nel punto $x_0$. (a) Il laccio $a \cdot b$ percorre prima la circonferenza sinistra e poi quella destra. (b) Il laccio $b \cdot a$ percorre le due circonferenze nell'altro ordine. (c) Il toro è il quadrato con la parola $a b a^{-1} b^{-1}$. Nel toro i due lacci sono omotopi, attraverso il quadrato.
:::

Le risposte sono gruppi dati da generatori e relazioni, le presentazioni di A3. Due lacci sulla figura a otto non commutano, e il gruppo della figura a otto è il gruppo libero su due lettere. Attaccare un disco a uno spazio aggiunge una relazione, e ogni gruppo è il gruppo fondamentale di uno spazio di dimensione 2.

La Sezione 3.1 si chiede se i due lacci della figura a otto commutano, e richiama i gruppi liberi e le presentazioni. La Sezione 3.2 costruisce il prodotto libero e il prodotto libero amalgamato di gruppi. La Sezione 3.3 enuncia e dimostra il teorema. La Sezione 3.4 lo applica ai grafi: il gruppo di un grafo connesso è libero, di rango $E - V + 1$. La Sezione 3.5 attacca celle. La Sezione 3.6 trova i gruppi delle superfici dalle loro parole, li distingue con le loro abelianizzazioni, e calcola il gruppo del nodo trifoglio. La Sezione 3.7 enuncia il teorema come pushout, nel linguaggio di F6.

## Obiettivi

Dopo questo capitolo potrai:

- calcolare in prodotti liberi e prodotti liberi amalgamati, con parole ridotte e presentazioni;
- enunciare il teorema di Seifert-van Kampen per un ricoprimento con insiemi aperti, e verificare le sue ipotesi;
- trovare il gruppo fondamentale di un grafo connesso a partire da un albero massimale;
- trovare il gruppo di uno spazio costruito da un grafo attaccando dischi, e in particolare di ogni superficie data da una parola;
- distinguere i gruppi con le loro abelianizzazioni, a mano e con il pacchetto Go `freegroup`;
- calcolare il gruppo del complementare di una circonferenza e del trifoglio in $\mathbb{R}^3$.

## Prerequisiti

Dal Capitolo 2 servono il gruppo fondamentale e i suoi omomorfismi indotti (@def:fgrp-fundamental-group, @def:fgrp-induced), il cambio di punto base (@thm:fgrp-basepoint) e l'invarianza per omotopia (@thm:fgrp-homotopy-invariance). Servono inoltre il gruppo della circonferenza (@thm:fgrp-circle), di un prodotto (@prop:fgrp-product) e delle sfere (@prop:fgrp-sphere). Dal Capitolo 1 servono le retrazioni per deformazione (@lem:htpy-deformation-equivalence), le omotopie sui quozienti (@cor:htpy-quotient-homotopy) e la contrazione di un sottospazio contraibile (@thm:htpy-collapse). Da A3 servono i [[free-group|gruppi liberi]] e le [[group-presentation|presentazioni]] (@def:pres-free-group, @def:pres-presentation, @thm:pres-dyck, @prop:pres-every-group), l'abelianizzazione (@prop:hom-abelianization), e la forma di Smith con la struttura dei gruppi abeliani finitamente generati (@thm:fab-smith, @thm:fab-structure). Da G1 servono gli [[quotient-topology|spazi quoziente]] (@thm:spq-quotient-universal), i wedge e gli spazi di aggiunzione (@def:spq-wedge, @def:spq-adjunction) e l'incollaggio di poligoni (@fig:spq-gluing-words). Da N3 serve il lemma del numero di Lebesgue (@thm:cpt-lebesgue-number), e da F3 il lemma di Zorn (@thm:cho-zorn).
