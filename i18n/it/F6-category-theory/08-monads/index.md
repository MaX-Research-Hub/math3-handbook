---
title: Monadi e loro algebre
source: content/F6-category-theory/08-monads/index.md
source_hash: "0beb70ac"
translator: agent
reviewed_by: ""
---

Un'aggiunzione $F \dashv G$ da $\mathcal{C}$ a $\mathcal{D}$ dà il funtore $G \circ F$ su $\mathcal{C}$. Per il monoide libero su un insieme, $G(F(X))$ è l'insieme delle parole nelle lettere di $X$. Una parola di parole si può appiattire in una parola, e una lettera è una parola di lunghezza uno. Queste due applicazioni soddisfano le leggi di un monoide, un livello più in alto: l'appiattimento è associativo, e le lettere sono unità rispetto a esso. Un funtore con due applicazioni di questo tipo è una monade. La @fig:mnd-list mostra l'applicazione di appiattimento per le liste, e le liste di liste che questa manda in $[a, b, b]$.

::: figure fig:mnd-list {fig=f6-mnd-list width=0.9}
La moltiplicazione della monade delle liste appiattisce una lista di liste. A sinistra: $\mu$ manda la lista di liste $[[a, b], [\,], [b], [a, a, b]]$ nella lista $[a, b, b, a, a, b]$. Mantiene l'ordine degli elementi e dimentica le parentesi quadre, e la lunghezza $6$ del risultato è la somma $2 + 0 + 1 + 3$ delle lunghezze. A destra: le $4$ liste di liste non vuote che $\mu$ manda in $[a, b, b]$, una per ogni insieme di punti di taglio tra i $2$ spazi. Il programma appiattisce ogni lista di liste con al massimo $3$ elementi di lunghezza al massimo $3$ su $\{a, b\}$. Verifica che una parola di lunghezza $n$ ha $2^{n-1}$ controimmagini fatte di liste non vuote per $n$ da $1$ a $5$.
:::

Le monadi compaiono anche dove non si vede alcuna aggiunzione. Le liste, i sottoinsiemi, i valori che possono mancare e le azioni di un gruppo danno tutti monadi su $\mathsf{Set}$. La chiusura di uno spazio è una monade sull'insieme parzialmente ordinato dei suoi sottoinsiemi. Gli ultrafiltri su un insieme danno una monade, e le sue algebre sono gli spazi compatti di Hausdorff. Una monade ha algebre, e le algebre della monade delle liste sono i monoidi. Quindi una monade descrive una struttura algebrica senza nominarne le operazioni.

Ogni monade deriva da un'aggiunzione, in due modi estremi. La categoria di Kleisli conserva solo le algebre libere, e la categoria di Eilenberg-Moore le conserva tutte. Il teorema di Beck stabilisce quando la categoria $\mathcal{D}$ di un'aggiunzione è la categoria delle algebre della sua monade. Gruppi, anelli e moduli superano questo test, mentre gli spazi topologici non lo superano. In programmazione, Moggi ha usato le monadi per i programmi con effetti, e la composizione di Kleisli è la composizione di tali programmi.

Un pacchetto Go `monad` calcola con monadi su insiemi finiti date tramite tabelle. Verifica le leggi della monade, compone frecce di Kleisli, elenca le algebre di una monade su un insieme finito ed elenca gli ultrafiltri di un insieme finito.

## Obiettivi

Dopo questo capitolo sei in grado di:

- definire una monade e una comonade, e verificare le leggi per le monadi delle liste, Maybe, delle parti e delle azioni su insiemi piccoli;
- dimostrare che una monade su un insieme parzialmente ordinato è un operatore di chiusura, e che ogni aggiunzione dà una monade e una comonade;
- definire le algebre di una monade e identificarle per le monadi delle liste, delle parti, Maybe e delle azioni e per un operatore di chiusura;
- costruire le categorie di Kleisli e di Eilenberg-Moore, dimostrare che ogni monade deriva da un'aggiunzione e trovare i funtori di confronto;
- enunciare e dimostrare il teorema di monadicità di Beck, e decidere se i funtori dimenticanti di gruppi, anelli, moduli e spazi sono monadici;
- costruire la monade degli ultrafiltri ed enunciare il teorema di Manes sugli spazi compatti di Hausdorff;
- scrivere programmi con effetti tramite le monadi delle liste, Maybe e dello stato in Go e in Lean.

## Prerequisiti

Dal Capitolo 1 ti servono i [[monoid|monoidi]], i [[preorder|preordini]] e gli [[split-epimorphism|epimorfismi scissi]]. Dal Capitolo 2 ti servono i [[functor|funtori]] e le [[natural-transformation|trasformazioni naturali]]. Dal Capitolo 3 ti servono le [[equivalence-of-categories|equivalenze di categorie]] e il criterio del @thm:eqv-criterion. Dal Capitolo 5 ti servono i [[coequalizer|coequalizzatori]] e la [[creates-limits|creazione di limiti]]. Dal Capitolo 6 ti servono le [[adjunction|aggiunzioni]], le loro unità, counità e identità triangolari, e le [[galois-connection|connessioni di Galois]]. Da A3 ti servono le [[group-action|azioni di gruppo]] (A3, Capitolo 4). Da F3 ti servono i [[set-filter|filtri]] e gli ultrafiltri (@def:club-ultrafilter). Da G1 ti serve l'[[kuratowski-closure-operator|operatore di chiusura di Kuratowski]] (@thm:tsp-closure-axioms) e gli [[top-compact-space|spazi compatti]] [[hausdorff-space|di Hausdorff]] descritti tramite ultrafiltri (@thm:fil-compact-ultrafilters).
