---
title: Da ℕ a ℚ
source: content/F1-proofs/11-n-to-q/index.md
source_hash: "791786d7"
translator: agent
reviewed_by: ""
---

Che cos'è il numero $-3$? Puoi usarlo: sai che $5 + (-3) = 2$ e che $(-3) \cdot (-3) = 9$. Ma da dove viene e perché meno per meno fa più? Le stesse domande valgono per $\frac23$ e per il numero 2 stesso. A scuola i sistemi numerici arrivano uno dopo l'altro, ciascuno con le proprie regole, e le regole si imparano, non si dimostrano. Questo capitolo costruisce i sistemi in ordine a partire da un unico punto di partenza. Il punto di partenza è una breve lista di assiomi per i numeri naturali, dovuti a Dedekind e Peano. Da essi definiamo addizione, moltiplicazione e ordine su $\mathbb{N}$ e dimostriamo le loro regole. Poi due insiemi quoziente, come nel Capitolo 6, danno i numeri interi e i numeri razionali, ciascuno con le proprie regole dimostrate a partire dalle regole del sistema precedente.

::: figure fig:number-towers {fig=f1-number-towers width=0.8}
I sistemi numerici di questo capitolo, uno dentro l'altro. Ogni passo aggiunge nuovi numeri e con essi un'operazione che il sistema precedente non sempre consente: $\mathbb{Z}$ ammette ogni sottrazione e $\mathbb{Q}$ ammette ogni divisione per un numero diverso da 0. L'ultimo passo, verso $\mathbb{R}$, aggiunge gli estremi superiori. Questo capitolo mostra perché quel passo è necessario, e N1 lo rende possibile.
:::

La @fig:number-towers mostra il programma. A ogni passo il nuovo sistema contiene quello vecchio, con le stesse operazioni sui numeri vecchi. Alla fine incontriamo il limite del metodo. I numeri razionali hanno lacune: l'insieme dei razionali il cui quadrato è minore di 2 è limitato superiormente ma non ha estremo superiore in $\mathbb{Q}$. I numeri reali colmano le lacune, e le ultime sezioni dicono che cosa devono fare e mostrano i primi passi della costruzione in Lean.

Il capitolo è un lungo esercizio sugli strumenti dei capitoli precedenti. Ogni dimostrazione è breve e la maggior parte è per induzione o per verifica su rappresentanti. Il punto non è che le regole siano sorprendenti. Il punto è che pochi assiomi bastano per dimostrarle tutte e che puoi vedere le dimostrazioni. Svolgi i calcoli con un amico: una persona scrive la regola e l'altra verifica che ogni passo usi una regola già dimostrata.

## Obiettivi

Dopo questo capitolo saprai:

- enunciare gli assiomi di Peano e verificare se un insieme dotato di un punto di partenza e di un passo è un sistema di Peano;
- enunciare il teorema di ricorsione e spiegare perché la sua dimostrazione costruisce un insieme di coppie;
- definire addizione, moltiplicazione e ordine su $\mathbb{N}$ per ricorsione e dimostrarne le regole per induzione;
- definire i numeri interi come classi di coppie di numeri naturali, con la moltiplicazione e l'ordine, e verificare che ogni operazione sia ben definita;
- definire i numeri razionali come classi di coppie di interi, dimostrare che le operazioni del campo sono ben definite e calcolare sviluppi decimali;
- dimostrare che l'insieme dei razionali il cui quadrato è minore di 2 non ha estremo superiore in $\mathbb{Q}$;
- elencare le proprietà che i numeri reali devono avere;
- leggere una definizione Lean dei numeri naturali e brevi dimostrazioni Lean su di essa.

## Prerequisiti

Ti servono i numeri naturali e l'induzione del Capitolo 7 (@def:natural-numbers, @thm:induction) e le definizioni per ricorsione (@prop:recursion-unique). Dal Capitolo 6 ti servono le relazioni di equivalenza, gli insiemi quoziente e le funzioni ben definite (@def:quotient-set, @prop:well-defined-quotient-map), i numeri interi come classi di coppie (@def:int-pair, @prop:int-from-pairs), gli ordini totali (@def:total-order) e gli estremi superiori (@def:least-upper-bound). Dal Capitolo 3 ti serve la dimostrazione che nessun numero razionale ha quadrato 2 (@thm:no-rational-square-two). La sezione sui decimali usa il principio dei cassetti del Capitolo 10 (@cor:card-pigeonhole) e la dimostrazione sui minimi termini usa il massimo comun divisore e l'identità di Bézout del Capitolo 8.
