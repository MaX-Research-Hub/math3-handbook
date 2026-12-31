---
title: Una dimostrazione formale del teorema dei quattro colori
source: content/D3-graph-theory/12-kuratowski/08-kur-formal-proof.md
source_hash: "f55e3d0a"
translator: agent
reviewed_by: ""
---

Le dimostrazioni della Sezione 6 lasciano una domanda: come facciamo a sapere che i programmi sono corretti? Nel 2005 G. Gonthier, con B. Werner, rispose con una dimostrazione che un assistente alla dimostrazione verifica dall'inizio alla fine [@gonthier2008]. Questa sezione descrive le parti di quella dimostrazione che si collegano a questo capitolo.

::: theorem thm:kur-gonthier (Il teorema dei quattro colori, verificato con Coq) {lean="none: a statement about a proof in Coq, so it has no mathematical content to state in Lean"}
Il teorema dei quattro colori per le carte del piano con un numero finito di regioni ha una dimostrazione nella logica dell'assistente alla dimostrazione Coq, e Coq verifica questa dimostrazione.
:::

La dimostrazione segue il piano di N. Robertson, D. Sanders, P. Seymour e R. Thomas (@thm:kur-rsst).

## Carte senza topologia

Un assistente alla dimostrazione ha bisogno di definizioni, e la topologia del piano è difficile da formalizzare. Così la dimostrazione lavora con un oggetto combinatorio, un'[ipermappa]{.idx}, vicina ai sistemi di rotazione della Sezione 7. Un'ipermappa è un insieme finito $D$ di frecce con tre permutazioni $\alpha$, $\nu$ e $\varphi$ tali che il prodotto $\alpha \circ \nu \circ \varphi$ sia l'identità. Per un sistema di rotazione, $\alpha$ inverte una freccia, $\nu$ fa andare indietro di un posto una freccia nell'ordine ciclico del suo primo vertice, e $\varphi$ è il passo alla freccia successiva di un giro di faccia.

I cicli di $\alpha$, $\nu$ e $\varphi$ sono gli archi, i vertici e le facce. Un'ipermappa è planare se
$$ E + N + F = |D| + 2C , $$
dove $E$, $N$, $F$ e $C$ contano i cicli di $\alpha$, $\nu$, $\varphi$ e le componenti. Per un sistema di rotazione di un grafo connesso si ha $|D| = 2m$, $E = m$ e $C = 1$, e l'equazione diventa $n - m + f = 2$, che corrisponde a genere 0 nella @def:kur-genus. Così la dimostrazione formale usa la formula di Eulero come definizione di planarità, e la disuguaglianza del @thm:kur-genus-integer diventa un teorema sulle permutazioni. Gonthier dimostra che questa definizione è coerente con una forma combinatoria del teorema della curva di Jordan, e alla fine ricava l'enunciato per carte nel piano reale.

## Calcolo dentro la dimostrazione

La riducibilità di 633 configurazioni richiede calcoli lunghi. Nella dimostrazione formale ogni verifica è un programma scritto nel linguaggio di Coq, insieme a una dimostrazione che il programma è corretto. Coq esegue il programma all'interno del proprio verificatore, e il risultato «vero» diventa un passo della dimostrazione. Questo metodo è la [dimostrazione per riflessione]{.idx}.

La fiducia si sposta dai programmi del 1976 e del 1997 al verificatore di Coq. Il verificatore è un programma piccolo, ed è lo stesso per ogni dimostrazione in Coq. Chi si fida del teorema dei quattro colori si fida ora di questo verificatore, del computer che lo esegue e dell'enunciato: le definizioni di carte, colorazioni e piano devono dire ciò che intendiamo. La dimostrazione in sé non richiede alcuna fiducia.

## In Lean

Come abbiamo visto in D1, Mathlib non ha ancora grafi planari, e nemmeno una dimostrazione del teorema dei quattro colori. Una versione formale richiederebbe le definizioni di questo capitolo: carte del piano, facce, oppure sistemi di rotazione con il loro genere. Mathlib contiene già le parti sulle colorazioni e sui grafi finiti. F1, Capitolo 12, mostra come leggere e scrivere dimostrazioni in Lean, e F4 mostra come cresce una libreria di questo tipo.

::: check chk:kur-formal-proof
1. Per un sistema di rotazione di un grafo connesso con $m$ archi, quante frecce ha l'ipermappa, e quanto è lungo ogni ciclo di $\alpha$?
2. Di che cosa bisogna fidarsi per fidarsi della dimostrazione formale del teorema dei quattro colori?
:::
