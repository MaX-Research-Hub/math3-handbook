---
title: Sottospazi, prodotti e quozienti
source: content/G1-topology/03-subspaces-products-quotients/index.md
source_hash: "8c01b675"
translator: agent
reviewed_by: ""
---

Prendi un quadrato di carta e incolla il lato superiore al lato inferiore: ottieni un tubo. Poi piega il tubo e incolla le due circonferenze alle estremità: ottieni la superficie di un anello, il toro. La topologia rende tutto questo esatto. Il quadrato incollato è un insieme di classi di punti, con la topologia più fine per cui l'applicazione che manda ogni punto nella sua classe è continua. La @fig:spq-opening mostra il quadrato e il toro.

::: figure fig:spq-opening {fig=g1-spq-opening width=1}
(a) Un quadrato con i lati segnati: i due lati $a$ si incollano in modo che le frecce coincidano, e così i due lati $b$. (b) Il risultato è il toro. Il lato $a$ diventa una circonferenza attorno al foro, e il lato $b$ una circonferenza attorno al tubo.
:::

In questo capitolo costruiamo spazi nuovi a partire da spazi vecchi in tre modi. Un sottoinsieme di uno spazio è uno spazio, con le tracce degli insiemi aperti. Un prodotto di spazi è uno spazio, con la topologia meno fine che rende continue le proiezioni. Un quoziente di uno spazio rispetto a una relazione di equivalenza è uno spazio, con la topologia più fine che rende continua l'applicazione quoziente. Queste sono le topologie iniziale e finale del Capitolo 2, e ognuna ha una proprietà universale che dice quali applicazioni verso il nuovo spazio, o in partenza da questo, sono continue.

Con i quozienti incolliamo spazi. Il toro, il nastro di Möbius, la bottiglia di Klein e il piano proiettivo vengono tutti da un quadrato. Un disco con il bordo ridotto a un punto è una sfera, e due circonferenze unite in un punto formano una figura a otto. Il capitolo si conclude con i gruppi topologici, che agiscono sugli spazi, e con gli spazi delle orbite di queste azioni.

## Obiettivi

Dopo questo capitolo saprai:

- determinare gli insiemi aperti e chiusi di un sottospazio e usare la proprietà universale della topologia di sottospazio;
- descrivere la topologia prodotto e la topologia box con le loro basi e stabilire quando un'applicazione in un prodotto è continua;
- descrivere la topologia quoziente, dimostrare che un'applicazione è un'applicazione quoziente e usare la proprietà universale dei quozienti;
- costruire il toro, il nastro di Möbius, la bottiglia di Klein, il piano proiettivo, le somme wedge, i coni e le sospensioni per incollamento;
- fare esempi di gruppi topologici e di spazi delle orbite.

## Prerequisiti

Dal Capitolo 1 servono le topologie, gli insiemi chiusi, la chiusura, gli intorni, la convergenza e le basi (@def:tsp-topology, @def:tsp-closed, @def:tsp-closure, @def:tsp-neighbourhood, @def:tsp-convergence, @def:tsp-basis, @thm:tsp-basis-criterion). Dal Capitolo 2 servono le applicazioni continue, gli omeomorfismi, le immersioni, le applicazioni aperte e chiuse, e le topologie iniziale e finale (@def:tmap-continuous, @def:tmap-homeomorphism, @def:tmap-embedding, @def:tmap-open-map, @thm:tmap-initial-universal, @thm:tmap-final-universal). Da F1 servono le relazioni di equivalenza e gli insiemi quoziente (@def:quotient-set). Da N3 servono gli insiemi aperti di un sottospazio metrico, le metriche prodotto e gli insiemi compatti di $\mathbb{R}^n$ (@prop:mtop-relatively-open, @def:ms-product-metric, @thm:cpt-heine-borel).
