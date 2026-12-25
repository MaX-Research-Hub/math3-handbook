---
title: "Il calcolo delle costruzioni induttive"
source: content/F7-type-theory/09-inductive-constructions/index.md
source_hash: "3219258e"
translator: agent
reviewed_by: ""
---

Il Capitolo 7 è finito con il calcolo delle costruzioni, e il Capitolo 8 ha aggiunto i tipi induttivi di Lean, una dichiarazione alla volta. Questo capitolo unisce i due in un unico sistema di regole, la teoria che i kernel di Coq e Lean verificano. La @fig:cic-opening mostra ogni regola insieme al capitolo in cui è comparsa per la prima volta.

::: figure fig:cic-opening {fig=f7-cic-opening width=1.0}
Le regole del calcolo delle costruzioni induttive. Le regole per le variabili, λ e l'applicazione provengono dal calcolo con tipi semplici del Capitolo 2, e la regola per Π e la regola di conversione dal Capitolo 7. I sort con i loro livelli provengono da F4, e le regole per i tipi induttivi e i loro ricursori dal Capitolo 8. Le costanti e i passi δ sono nuovi in questo capitolo.
:::

Il capitolo espone le regole, elenca le condizioni che il kernel verifica su una dichiarazione, confronta i ricursori con i punti fissi con guardia di Coq ed espone la metateoria. Il pacchetto Go `examples/F7/cic` è un piccolo kernel che verifica i termini e stampa ogni giudizio e ogni passo di conversione, e Lean 4.36.0 verifica gli stessi esempi. L'ultima sezione mostra che cosa le regole lasciano aperto in Lean.

## Obiettivi

Dopo questo capitolo sei in grado di:

- esporre le regole di tipizzazione del calcolo, con i suoi sort, le sue costanti e la regola di conversione;
- verificare le condizioni su una dichiarazione induttiva e ridurre un tipo mutuo o annidato a uno ordinario;
- confrontare un ricursore con un punto fisso con guardia;
- esporre la conservazione del tipo, la confluenza, la normalizzazione e la decidibilità, e dire che cosa richiede ciascuna;
- seguire la traccia di un kernel attraverso β, δ, ι ed η;
- dire dove l'uguaglianza definizionale in Lean smette di essere transitiva.

## Prerequisiti

Dal Capitolo 7 servono i sistemi di tipi puri (@def:dept-pts), la conversione (@def:dept-conversion) e il calcolo delle costruzioni con la sua normalizzazione (@thm:dept-coc-sn). Dal Capitolo 8 servono le dichiarazioni induttive (@def:indt-declaration), la positività stretta (@def:indt-positive), i ricursori e le regole ι (@def:indt-recursor) e la compilazione delle definizioni ricorsive (@prop:indt-compile). Da F4 servono gli universi di Lean (@sec:typ-universes).
