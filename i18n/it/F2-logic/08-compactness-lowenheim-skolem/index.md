---
title: Compattezza e teoremi di Löwenheim-Skolem
source: content/F2-logic/08-compactness-lowenheim-skolem/index.md
source_hash: "2d986451"
translator: agent
reviewed_by: ""
---

Il Capitolo 7 ha dimostrato che ogni teoria coerente ha un modello. In questo capitolo ci chiediamo come siano i modelli di una teoria, e le risposte mostrano cosa la logica del primo ordine può dire e cosa non può dire. Due strumenti danno la maggior parte delle risposte. Il teorema di compattezza afferma che un insieme di enunciati ha un modello appena ogni parte finita ne ha uno. I teoremi di Löwenheim e Skolem affermano che una teoria con un modello infinito ha modelli di molte grandezze infinite.

Il primo esempio illustra il metodo. Prendi tutti gli enunciati veri nei numeri naturali, aggiungi una nuova costante $c$ e aggiungi gli enunciati $c > 0$, $c > 1$, $c > 2$ e così via. Ogni parte finita di questo insieme ha un modello: i numeri naturali, con $c$ un numero maggiore dei numeri, in quantità finita, che la parte nomina. Per la compattezza l'intero insieme ha un modello. In quel modello $c$ è maggiore di ciascuno dei numeri $0, 1, 2, \dots$, quindi il modello non è l'insieme dei numeri naturali. Soddisfa però ogni enunciato soddisfatto dai numeri naturali. La @fig:lsk-opening mostra lo schema.

::: figure fig:lsk-opening {fig=f2-lsk-opening width=0.95}
Un modello di tutti gli enunciati veri in $\mathbb{N}$, con un elemento in più. I valori dei numerali $\bar{0}, \bar{1}, \bar{2}, \dots$ formano una copia di $\mathbb{N}$ a sinistra. L'elemento $c$ sta sopra tutti loro. Ogni parte finita della teoria, come $\{\bar{0} < c, \bar{1} < c, \bar{2} < c\}$, ha un modello in $\mathbb{N}$ con $c = 3$, e la compattezza fornisce un modello di tutte le parti insieme.
:::

La @sec:lsk-compactness dimostra la compattezza a partire dal teorema di completezza, e la @sec:lsk-uses la applica. La @sec:lsk-ultraproducts dà una seconda dimostrazione, che non usa derivazioni: costruisce un modello dell'intero insieme a partire dai modelli delle sue parti finite, con un ultrafiltro del Capitolo 2 per decidere quali enunciati valgono. La @sec:lsk-elementary confronta due strutture in base alle formule che soddisfano. La @sec:lsk-downward e la @sec:lsk-upward dimostrano i due teoremi di Löwenheim e Skolem, e la @sec:lsk-limits elenca ciò che la logica del primo ordine non può dire.

## Obiettivi

Dopo questo capitolo saprai:

- enunciare il teorema di compattezza e dimostrarlo a partire dal teorema di completezza;
- usare la compattezza per costruire modelli infiniti, modelli di caratteristica $0$ a partire da modelli di caratteristica grande e modelli dell'aritmetica con un elemento infinito;
- definire un ultraprodotto, dimostrare il teorema di Łoś e usarlo per dimostrare di nuovo la compattezza;
- definire l'equivalenza elementare, le sottostrutture elementari e le immersioni elementari, e applicare il criterio di Tarski-Vaught;
- dimostrare il teorema di Löwenheim-Skolem discendente con le funzioni di Skolem, e spiegare il paradosso di Skolem;
- dimostrare il teorema di Löwenheim-Skolem ascendente con nuove costanti e con la compattezza;
- dimostrare che la finitezza, il buon ordinamento e la struttura dei numeri naturali non sono esprimibili con enunciati del primo ordine.

## Prerequisiti

Ti serve il Capitolo 7: il teorema di esistenza del modello e il teorema di completezza (@thm:henk-model-existence, @thm:henk-completeness, @cor:henk-countable-model), e per linguaggi di qualsiasi grandezza la @prop:henk-any-language. Dal Capitolo 6 ti serve il @cor:fnd-consistent-if-model. Dal Capitolo 5 ti servono strutture, soddisfazione e modelli (@def:fol-structure, @def:fol-satisfaction, @thm:fol-coincidence, @def:fol-model, @prop:fol-at-least-n), sottostrutture e isomorfismi (@def:fol-substructure, @prop:fol-substructure-qf, @def:fol-isomorphism, @thm:fol-isomorphism-invariance). Dal Capitolo 2 ti servono filtri e ultrafiltri (@def:bool-filter, @def:bool-ultrafilter, @prop:bool-ultrafilter-char) e il lemma sull'ultrafiltro (@thm:bool-ultrafilter-lemma). Da F1 ti servono gli [[countable-set|insiemi numerabili]] e le loro unioni (@prop:card-product-countable, @prop:card-countable-union) e il confronto tra grandezze (@def:card-at-most).
