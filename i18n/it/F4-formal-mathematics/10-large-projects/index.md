---
title: Progetti di grandi dimensioni e blueprint
source: content/F4-formal-mathematics/10-large-projects/index.md
source_hash: "ffc6d085"
translator: agent
reviewed_by: ""
---

Il Capitolo 9 ha formalizzato un capitolo di un libro. Una persona può farlo in poche settimane. Un teorema la cui dimostrazione riempie un articolo lungo, o più articoli, richiede di più: molte persone, mesi o anni, e un piano che permetta loro di lavorare contemporaneamente senza ostacolarsi a vicenda. Questo capitolo riguarda progetti di questo tipo. La @fig:blue-opening mostra il piano di uno di essi in una giornata di lavoro: ogni punto è una definizione o un lemma, e il suo colore indica quanto è avanzato il lavoro su di esso.

::: figure fig:blue-opening {fig=f4-blue-opening width=1.0}
Il grafo delle dipendenze del progetto PFR della Sezione 10.4 la sera del 21 novembre 2023, nove giorni dopo l'inizio. Il grafo è quello finale, con 94 nodi; quel giorno il blueprint ne aveva 84. Una linea unisce ogni nodo a ogni nodo che lo utilizza, da sinistra a destra. I punti verde acqua sono dimostrati in Lean, i punti verde acqua vuoti sono enunciati in Lean, i punti blu sono pronti per essere iniziati e i punti grigi attendono altri nodi. I dati provengono dalla storia del progetto.
:::

La Sezione 10.1 racconta la storia delle grandi dimostrazioni formali, da Automath alla congettura di Keplero. La Sezione 10.2 definisce un blueprint e il suo grafo delle dipendenze, e dimostra che il lavoro su un blueprint può sempre procedere fino al completamento. Le Sezioni 10.3, 10.4 e 10.5 esaminano tre progetti in Lean: il Liquid Tensor Experiment, la dimostrazione della congettura PFR e il progetto sull'Ultimo Teorema di Fermat. La Sezione 10.6 mostra come puoi partecipare a un progetto di questo tipo.

## Obiettivi

Dopo questo capitolo sai:

- indicare le grandi dimostrazioni formali dal 1967 a oggi, con i loro sistemi e ciò che ciascuna ha insegnato;
- leggere un blueprint: i suoi nodi, il suo grafo delle dipendenze e i colori dei suoi nodi;
- scrivere un blueprint per un capitolo di matematica, e ordinare i suoi nodi in modo che ognuno venga dopo i nodi che utilizza;
- individuare i nodi pronti in questo momento, e pianificare il lavoro di più persone su un blueprint;
- descrivere come sono stati organizzati il Liquid Tensor Experiment, il progetto PFR e il progetto FLT, e che cosa hanno cambiato;
- prendere un nodo di un progetto, dimostrarlo su un ramo e portarlo attraverso la revisione.

## Prerequisiti

Ti servono i Capitoli da 1 a 9 di questo libro, in particolare `sorry` e `#print axioms` (la @def:ide-sorry) e il piano di una formalizzazione nella Sezione 9.1. Dalla matematica ti servono i grafi orientati (la @def:kcon-directed-graph) e gli ordini topologici (la @def:dig-topological-order), oppure ti basta il breve riassunto che trovi nella Sezione 10.2. Le Sezioni da 10.3 a 10.5 parlano di ricerca matematica. Non è necessario capirla: il capitolo spiega ciò che serve, e il punto è come è stato organizzato il lavoro.
