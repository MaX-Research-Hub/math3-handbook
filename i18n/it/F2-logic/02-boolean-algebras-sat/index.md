---
title: Forme normali, algebre di Boole e problema della soddisfacibilità
source: content/F2-logic/02-boolean-algebras-sat/index.md
source_hash: "70508748"
translator: agent
reviewed_by: ""
---

Il Capitolo 1 si è concluso con un conteggio: ci sono $2^{2^n}$ funzioni di verità di $n$ variabili, e una tavola di verità con $2^n$ righe era l'unico test che avevamo. Questo capitolo compie due passi a partire da lì. Il primo passo porta ordine nelle formule. Ogni formula è equivalente a una di una forma standard, un «e» di «o» oppure un «o» di «e». Le formule modulo equivalenza formano un'algebra con le stesse leggi degli sottoinsiemi di un insieme. Il secondo passo guarda al costo. Decidere se una formula in forma standard può essere vera è il problema della soddisfacibilità, e buoni algoritmi per esso testano molto meno assegnazioni della tavola. La @fig:bool-opening mostra un algoritmo al lavoro su sei clausole in quattro variabili: fa un solo tentativo, e le regole dell'algoritmo fanno il resto.

::: figure fig:bool-opening {fig=f2-bool-opening width=0.95}
L'algoritmo DPLL sulle sei clausole in alto. Per prima cosa prova $p = 1$. La propagazione unitaria forza allora contemporaneamente $r = 1$ e $r = 0$, e il ramo si chiude. Sul ramo $p = 0$ la propagazione unitaria forza nell'ordine $q$, $s$ e $r$, e tutte e sei le clausole sono soddisfatte. L'algoritmo visita 3 nodi, mentre la tavola di verità ha 16 righe.
:::

L'algebra e l'algoritmo hanno la stessa origine. Un'algebra di Boole è l'algebra dei valori 0 e 1 e degli insiemi di assegnazioni, e il teorema di Stone afferma che ogni algebra di Boole è un'algebra di insiemi. La sua dimostrazione richiede gli ultrafiltri, che tornano nel Capitolo 8 per costruire gli ultraprodotti. La parte sull'algoritmo si conclude con il teorema di Cook, che afferma che il problema della soddisfacibilità è difficile quanto una vasta classe di problemi. C'è anche una famiglia di formule sulla quale l'algoritmo DPLL richiede tempo esponenziale.

## Obiettivi

Dopo questo capitolo saprai:

- portare una formula in forma normale disgiuntiva e congiuntiva, tramite la sua tavola di verità e tramite riscrittura, e dire perché il secondo metodo può essere lungo;
- decidere se un insieme di connettivi è funzionalmente completo;
- calcolare in un'algebra di Boole e dimostrare le sue leggi a partire dagli assiomi;
- trovare gli atomi di un'algebra di Boole finita e dimostrare che essa è isomorfa all'insieme delle parti del suo insieme di atomi;
- lavorare con filtri e ultrafiltri, e dimostrare il teorema di rappresentazione di Stone per un'algebra di Boole numerabile;
- decidere una formula di Horn in tempo lineare, e trasformare una formula in una CNF di dimensione lineare soddisfacibile esattamente quando lo è la formula;
- eseguire l'algoritmo DPLL a mano e in un programma, e spiegare perché le formule dei cassetti sono difficili per esso.

## Prerequisiti

Ti serve il Capitolo 1 di questo libro. Dal volume F1 ti servono il Capitolo 1 sui connettivi, le tavole di verità e l'equivalenza logica, con le leggi di De Morgan (@prop:de-morgan-logic) e le leggi della logica (@prop:stmt-laws), e gli esercizi sulle forme normali e sugli insiemi completi. Citiamo questi esercizi (@exr:stmt-dnf, @exr:stmt-complete-sets, @exr:stmt-nand) e non li ripetiamo. Dal volume F1 ti servono anche gli insiemi delle parti, gli ordini parziali (@def:partial-order), le classi di equivalenza e gli insiemi quoziente (@def:quotient-set), e gli insiemi numerabili (@def:countable).
