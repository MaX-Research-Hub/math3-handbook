---
title: Insiemi definibili, teorie e interpretazioni
source: content/F2-logic/09-definability-theories/index.md
source_hash: "f690b8eb"
translator: agent
reviewed_by: ""
---

Il Capitolo 8 ha mostrato che gli enunciati del primo ordine non possono determinare una struttura infinita a meno di isomorfismo. Questo capitolo si chiede che cosa possono fare. Le domande sono tre. Quali insiemi può definire una formula all'interno di una struttura? Quando un insieme di assiomi decide ogni enunciato, in modo che gli assiomi dicano tutto ciò che si può dire? E come si può costruire una struttura dentro un'altra per mezzo di formule, in modo che i fatti sulla seconda diventino fatti sulla prima?

I numeri razionali con il loro ordine danno il primo esempio. Due ordini numerabili, densi e senza minimo né massimo sono sempre isomorfi. La dimostrazione costruisce l'isomorfismo una coppia di punti alla volta. Ai passi pari prende il punto successivo a sinistra e trova un compagno a destra, e ai passi dispari fa lo stesso da destra. La @fig:dfn-opening mostra i primi passi. Da questo fatto ricaveremo che gli assiomi degli ordini densi senza estremi decidono ogni enunciato sull'ordine.

::: figure fig:dfn-opening {fig=f2-dfn-opening width=0.95}
La costruzione avanti e indietro tra due ordini densi numerabili $A$ e $B$. Ogni passo aggiunge una coppia di punti abbinati, numerati nell'ordine in cui vengono aggiunti. I passi 1 e 3 prendono un nuovo punto di $A$ e trovano un punto di $B$ nella stessa posizione rispetto ai punti già abbinati. I passi 2 e 4 fanno il contrario. Le linee dell'accoppiamento non si incrociano mai, così l'applicazione conserva l'ordine.
:::

La @sec:dfn-definable definisce gli insiemi che una formula definisce, e mostra che un automorfismo li lascia fissi. La @sec:dfn-theories introduce le teorie deduttivamente chiuse e le teorie complete. La @sec:dfn-categoricity dimostra il teorema di Cantor con l'avanti e indietro, e il criterio di Vaught, che trasforma l'unicità dei modelli di una data cardinalità in completezza. La @sec:dfn-ef-games confronta due strutture mediante un gioco, e dimostra che nessun enunciato afferma che un ordine finito ha un numero pari di elementi. La @sec:dfn-quantifier-elimination elimina i quantificatori da ogni formula su un ordine denso, mediante un algoritmo. La @sec:dfn-interpretations costruisce gli interi nei naturali e i numeri complessi nei reali per mezzo di formule. La @sec:dfn-ax-grothendieck usa la compattezza e la completezza per dimostrare un teorema sulle applicazioni polinomiali dei numeri complessi.

## Obiettivi

Dopo questo capitolo saprai:

- trovare formule che definiscono insiemi in una struttura, e usare gli automorfismi per mostrare che un insieme non è definibile;
- decidere se una teoria è completa, con il criterio di Vaught o con l'eliminazione dei quantificatori;
- dimostrare il teorema di Cantor sugli ordini densi numerabili con l'avanti e indietro;
- giocare il gioco di Ehrenfeucht-Fraïssé, e usarlo per mostrare che una proprietà non è del primo ordine;
- eliminare i quantificatori dalle formule sugli ordini densi, a mano e con un programma;
- leggere le costruzioni degli interi e dei razionali come interpretazioni;
- dimostrare il teorema di Ax-Grothendieck a partire da fatti sui campi finiti.

## Prerequisiti

Ti servono il Capitolo 8: l'equivalenza elementare (@def:lsk-elementary-equivalence), la compattezza (@thm:lsk-compactness, @cor:lsk-compactness-consequence), i campi di caratteristica $p$ (@prop:lsk-char-p) e i modelli di ogni cardinalità infinita (@cor:lsk-no-fixed-size). Dal Capitolo 5 ti servono le formule, la profondità dei quantificatori, la soddisfazione e gli isomorfismi (@def:fol-formula, @def:fol-satisfaction, @thm:fol-isomorphism-invariance, @prop:fol-renaming). Dal Capitolo 2 ti servono le forme normali (@thm:bool-normal-form). Da F1 ti servono [[countable-set|insiemi numerabili]], gli interi e i razionali come classi di coppie (@def:int-pair, @def:rat-pair) e l'insieme più che numerabile $\mathcal{P}(\mathbb{N})$ (@cor:card-power-nat-uncountable).
