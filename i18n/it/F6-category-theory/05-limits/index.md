---
title: Limiti e colimiti
source: content/F6-category-theory/05-limits/index.md
source_hash: "ac18b062"
translator: agent
reviewed_by: ""
---

I volumi precedenti hanno costruito molti oggetti con un'unica ricetta. Il prodotto di due gruppi, il prodotto di due spazi e l'intersezione di due sottoinsiemi sono ciascuno l'oggetto migliore con morfismi verso le parti. L'unione disgiunta di insiemi, il quoziente di un gruppo per un sottogruppo normale e la somma wedge di due circonferenze sono ciascuno l'oggetto migliore con morfismi dalle parti. La @fig:lim-pushout disegna quest'ultima: due circonferenze e un punto, incollati in una figura a otto.

::: figure fig:lim-pushout {fig=f6-lim-pushout width=0.7}
La somma wedge di due circonferenze come pushout di spazi. Un punto va al punto base di ogni circonferenza, e il pushout incolla le due circonferenze in quel punto, il che dà la figura a otto $S^1 \vee S^1$. Il programma modella ogni circonferenza come un grafo ciclico con $n$ vertici e $n$ archi. Incolla gli insiemi dei vertici con union-find. Per $n = 3, \dots, 12$ verifica che ci sono $2n - 1$ vertici, che il vertice incollato ha grado $4$ e che il numero dei vertici meno il numero degli archi è $-1$.
:::

Questo capitolo dà un nome alla ricetta. Un diagramma in una categoria è un funtore da una categoria piccola, la sua forma. Un limite del diagramma è l'oggetto universale con una famiglia compatibile di morfismi verso di esso, e un colimite è l'oggetto universale con una famiglia compatibile di morfismi da esso. Con la forma di due oggetti e nessuna freccia, il limite è il prodotto e il colimite è il coprodotto. Con due frecce parallele, sono l'equalizzatore e il coequalizzatore. Con due frecce verso un oggetto, il limite è il pullback, e con due frecce da un oggetto, il colimite è il pushout.

Per il Capitolo 4, un limite è una rappresentazione del funtore dei coni, quindi è unico esattamente a meno di un isomorfismo che rispetta le proiezioni. Ogni limite è un equalizzatore di due applicazioni tra prodotti, quindi una categoria con prodotti ed equalizzatori ha tutti i limiti. Insiemi, gruppi, anelli, moduli e spazi hanno tutti i limiti e tutti i colimiti. I campi e molte altre categorie no.

Le ultime sezioni chiedono quali funtori conservano i limiti. Il funtore $\operatorname{Hom}(X, -)$ li conserva tutti, e il funtore dimenticante dai gruppi agli insiemi conserva i limiti ma non i coprodotti. I colimiti su forme filtranti, come l'unione di una catena, si comportano bene negli insiemi: commutano con i limiti finiti. Un pacchetto Go `finlim` calcola limiti e colimiti di diagrammi finiti di insiemi finiti, e verifica le proprietà universali testando tutti i coni.

## Obiettivi

Dopo questo capitolo sei in grado di:

- trovare gli oggetti terminali e iniziali, i prodotti e i coprodotti negli insiemi, nei gruppi, nei gruppi abeliani, negli anelli, negli spazi vettoriali, negli spazi e negli insiemi parzialmente ordinati;
- calcolare equalizzatori, coequalizzatori, pullback e pushout, e usare il lemma di incollamento per i pullback;
- definire un limite e un colimite di un diagramma, dimostrare che un limite è unico a meno di un isomorfismo unico, e calcolare limiti di insiemi come famiglie compatibili;
- costruire ogni limite a partire da prodotti ed equalizzatori, e decidere se una categoria è completa;
- decidere se un funtore conserva, riflette o crea un limite, e calcolare limiti in una categoria di funtori in ogni oggetto;
- calcolare colimiti filtranti di insiemi, e dimostrare che negli insiemi commutano con i limiti finiti;
- calcolare limiti e colimiti di diagrammi finiti di insiemi finiti con un programma, e testare un cono per la proprietà universale.

## Prerequisiti

Dal Capitolo 1 servono [[category|categorie]], [[monomorphism|monomorfismi]], la categoria di un [[preorder|preordine]], la [[opposite-category|categoria opposta]], il principio di dualità e le [[discrete-category|categorie discrete]]. Dal Capitolo 2 servono [[functor|funtori]], [[forgetful-functor|funtori dimenticanti]], [[hom-functor|funtori Hom]], [[natural-transformation|trasformazioni naturali]] e la [[functor-category|categoria di funtori]]. Dal Capitolo 4 servono [[representable-functor|funtori rappresentabili]], [[universal-element|elementi universali]] e l'unicità di una rappresentazione. Da A3 servono [[direct-product|prodotti diretti]] (A3, Capitolo 7), [[quotient-group|gruppi quoziente]] (A3, Capitolo 3) e [[group-presentation|presentazioni]] (A3, Capitolo 11). Da A4 serve il [[product-ring|prodotto di anelli]] (A4, Capitolo 7). Da G1 servono le topologie [[subspace-topology|sottospazio]], [[product-topology|prodotto]] e [[quotient-topology|quoziente]], la [[wedge-sum|somma wedge]] e lo [[adjunction-space|spazio di aggiunzione]] (G1, Capitolo 3), e le topologie [[initial-topology|iniziale]] e [[final-topology|finale]] (G1, Capitolo 2). Da F1 servono [[quotient-set|insiemi quoziente]] e [[least-upper-bound|estremo superiore]] (F1, Capitolo 6).
