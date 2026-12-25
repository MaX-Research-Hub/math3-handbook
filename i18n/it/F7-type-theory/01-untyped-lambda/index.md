---
title: "Il λ-calcolo non tipato"
source: content/F7-type-theory/01-untyped-lambda/index.md
source_hash: "372a2a3d"
translator: agent
reviewed_by: ""
---

In F4 ogni funzione era scritta con `fun` e Lean calcolava con essa: `(fun x => x ^ 2 + 1) 3` dava `10`. Quali sono le regole di quel calcolo, una volta tolti i numeri, i tipi e ogni altra struttura? Questo capitolo risponde con il λ-calcolo non tipato di Church. I suoi termini sono variabili, applicazioni $M N$ e funzioni $\lambda x.M$, e ha una sola regola di calcolo: $(\lambda x.M) N$ diventa $M$ con $N$ al posto di $x$. La @fig:ulc-opening mostra questa regola in azione sul termine $(\lambda x.xx)((\lambda y.y)z)$. Il termine contiene due punti in cui la regola si applica, e quindi può calcolare in due modi; ma tutti i modi conducono allo stesso termine $zz$.

::: figure fig:ulc-opening {fig=f7-ulc-opening width=1.0}
Il grafo di riduzione di $(\lambda x.xx)((\lambda y.y)z)$. Ogni casella è un termine raggiungibile dal termine in alto, e ogni freccia è un passo della regola. Alcuni cammini richiedono due passi e altri tre, ma ogni cammino termina in $zz$, l'unico termine senza passi in uscita.
:::

Il capitolo definisce i termini, le loro variabili libere e legate, e l'α-equivalenza. Definisce la sostituzione con la rinominazione che impedisce a una variabile libera di essere catturata, e scrive i termini con gli indici di de Bruijn, come li memorizzano Lean e ogni programma di questo volume. Definisce la β-riduzione, la η-riduzione e le forme normali. Il teorema principale è il teorema di Church-Rosser: due riduzioni di un termine si possono sempre ricongiungere, quindi un termine ha al massimo una forma normale. La dimostrazione usa lo sviluppo completo $M^*$ di un termine, che contrae tutti i suoi redex contemporaneamente. Le ultime sezioni confrontano l'ordine in cui i redex vengono contratti e spiegano perché un calcolo in cui ogni termine può essere applicato a sé stesso non può servire come logica. Il pacchetto Go `examples/F7/ulc` permette di verificare al calcolatore ogni riduzione nel testo.

## Obiettivi

Dopo questo capitolo sei in grado di:

- leggere e scrivere λ-termini puri, disegnarli come alberi e trovare le loro variabili libere;
- decidere se due termini sono α-equivalenti e sostituire un termine a una variabile con la rinominazione che evita la cattura;
- tradurre un termine negli indici di de Bruijn e viceversa, e spostare e sostituire sugli indici;
- ridurre un termine con β e con η, trovare la sua forma normale quando esiste, e dare termini che sono debolmente ma non fortemente normalizzanti;
- dimostrare il teorema di Church-Rosser con la riduzione parallela e gli sviluppi completi, e concludere che le forme normali sono uniche;
- eseguire l'ordine normale e l'ordine applicativo su un termine, e spiegare perché l'ordine normale trova una forma normale quando l'ordine applicativo non la trova.

## Prerequisiti

Da F1 servono le variabili legate (@sec:for-all-there-exists), le funzioni (@def:function), le relazioni e la dimostrazione per induzione. Da F2 servono le occorrenze libere di una variabile e la sostituzione di un termine a una variabile in una formula, con la condizione che il termine sia sostituibile (@def:fol-term-substitution, @def:fol-substitutable, @fig:fol-capture). Da F4 servono le funzioni in Lean scritte con `fun` e i loro tipi (@sec:typ-functions), l'uguaglianza definizionale (@def:typ-definitional-equality) e il kernel di Lean (@def:tac-proof-kernel). F5 non è necessario: il capitolo di quel volume sul λ-calcolo usa il calcolo come modello di calcolo, e la sezione di collegamento in fondo a questo capitolo spiega come i due capitoli si collegano.
