---
title: "Normalizzazione forte del Sistema F"
source: content/F7-type-theory/06-girard-normalization/index.md
source_hash: "29a56d6c"
translator: agent
reviewed_by: ""
---

Il Capitolo 2 ha dimostrato con il metodo di Tait che ogni riduzione di un termine con tipi semplici termina. Il Capitolo 5 ha lasciato aperta la stessa domanda per il Sistema F, e da essa dipendono tre suoi risultati: i termini chiusi di $\mathrm{Bool}$ sono $\mathrm{true}$ e $\mathrm{false}$, il tipo $\forall X.X$ non ha termini chiusi, e quindi la logica proposizionale del secondo ordine è coerente. Questo capitolo dimostra il teorema di Girard: ogni termine del Sistema F è fortemente normalizzante. La dimostrazione segue il piano di Tait, con una modifica. Un tipo si legge come un insieme di termini con tre proprietà di chiusura, un candidato di riducibilità, e il tipo $\forall X.A$ si legge come l'intersezione su tutti i candidati (@fig:girsn-opening).

::: figure fig:girsn-opening {fig=f7-girsn-opening width=1.0}
Il piano del capitolo in cinque riquadri. I candidati di riducibilità (@sec:girsn-candidates) danno l'interpretazione dei tipi (@sec:girsn-interpretation). L'adeguatezza mette ogni termine tipato nell'interpretazione del suo tipo, quindi il termine è fortemente normalizzante (@sec:girsn-girard). La coerenza ne segue (@sec:girsn-consistency). L'ultimo riquadro è il prezzo: la dimostrazione quantifica su tutti gli insiemi di termini, quindi non si può fare nell'aritmetica del secondo ordine.
:::

La modifica ha un costo. La definizione quantifica su tutti gli insiemi di termini, quindi la dimostrazione usa più matematica di quanta ne dia l'aritmetica del secondo ordine, e per il secondo teorema di incompletezza di Gödel non può usarne meno. La stessa forza si vede in ciò che il Sistema F calcola: tutte le funzioni che l'aritmetica del secondo ordine dimostra totali, tra cui la funzione di Ackermann-Péter. Il pacchetto Go `examples/F7/girsn` calcola la lunghezza della riduzione più lunga di un termine con una tabella di memoizzazione, e verifica le condizioni di candidato su insiemi finiti di termini. Lean enuncia le condizioni come predicati di tipo `Prop`, la cui impredicatività fa funzionare la dimostrazione.

## Obiettivi

Dopo questo capitolo sei in grado di:

- dire perché la definizione di riducibilità di Tait non ha un caso per $\forall X.A$;
- enunciare le condizioni CR1, CR2 e CR3, verificarle su un insieme di termini e trovare il candidato minimo;
- definire l'interpretazione di un tipo tramite candidati e dimostrarne la proprietà di sostituzione;
- dimostrare che ogni termine del Sistema F è fortemente normalizzante e dedurne la coerenza della logica proposizionale del secondo ordine;
- spiegare perché la dimostrazione non può essere fatta nell'aritmetica del secondo ordine e definire la funzione di Ackermann-Péter nel Sistema F;
- scrivere le condizioni su un candidato in Lean e indicare dove `Prop` è impredicativo in esse.

## Prerequisiti

Dal Capitolo 2 ti serve il metodo di Tait (@sec:stlc-tait): gli insiemi $\mathrm{Red}_A$, le condizioni da CR1 a CR3 (@prop:stlc-reducible-sn) e il lemma sulle astrazioni (@lem:stlc-abstraction). Dal Capitolo 5 ti servono le regole del Sistema F negli stili di Church e di Curry (@def:sysf-typing), la cancellazione dei tipi e i termini chiusi in forma normale delle codifiche (@prop:sysf-booleans). Dal Capitolo 1 ti servono i termini fortemente normalizzanti e $\nu(M)$ (@def:ulc-normalizing). Da F2 ti serve il secondo teorema di incompletezza (@thm:inc-second), e da F5 la funzione di Ackermann-Péter (@def:prec-ackermann).
