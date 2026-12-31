---
title: Ricorrenze
source: content/D1-discrete-mathematics/06-recurrence-relations/index.md
source_hash: "6d748528"
translator: agent
reviewed_by: ""
---

Tre dischi di dimensioni diverse sono infilati in un piolo, il più grande in basso. Devi trasferirli su un secondo piolo, un disco alla volta, e non puoi mai appoggiare un disco su uno più piccolo. Un terzo piolo è libero e puoi usarlo. Quante mosse ti servono? E quante con 64 dischi? Non devi provare tutti i modi di muovere i dischi. Con $n$ dischi devi prima togliere gli $n - 1$ dischi superiori da sopra il più grande, poi muovere il più grande, poi riportare sopra di esso gli $n - 1$ dischi. Così il conteggio per $n$ dischi si ricava da quello per $n - 1$ dischi.

::: figure fig:rec-hanoi {fig=d1-hanoi width=0.9}
Le torri di Hanoi con tre dischi. Le prime tre mosse portano i due dischi superiori sul piolo 2, la mossa 4 porta il disco più grande sul piolo 3 e le ultime tre mosse portano i due dischi sopra di esso.
:::

Una regola che dà ogni termine di una successione a partire dai termini che lo precedono è una ricorrenza. Hai incontrato le ricorrenze in F1, Capitolo 7, come [[recursive-definition|definizioni ricorsive]], con i [[fibonacci-number|numeri di Fibonacci]] come esempio principale. Lì l'induzione dimostrava fatti su una successione quando avevi già una congettura. Questo capitolo trova le formule senza partire da una congettura, per la vasta classe delle ricorrenze lineari a coefficienti costanti. Il metodo trasforma una domanda sulle successioni in una domanda sulle radici di un polinomio. Spiega perché i numeri di Fibonacci crescono come potenze del rapporto aureo $(1 + \sqrt{5})/2$ e fornisce un modo rapido per calcolarli.

## Obiettivi

Dopo questo capitolo potrai:

- impostare una ricorrenza per un problema di conteggio spezzando gli oggetti di dimensione $n$ in oggetti più piccoli;
- risolvere una ricorrenza lineare a coefficienti costanti dalle radici del suo polinomio caratteristico, sia quando le radici sono distinte sia quando alcune sono ripetute;
- risolvere una ricorrenza lineare con un termine aggiuntivo, come una soluzione particolare più le soluzioni della ricorrenza senza quel termine;
- dimostrare la formula di Binet per i numeri di Fibonacci e usarla per stimarne la grandezza e i quozienti $F_{n+1}/F_n$;
- calcolare $F_n$ per $n$ grande con circa $\log_2 n$ passi con il raddoppio veloce, e indicare dove l'aritmetica in virgola mobile sbaglia;
- trasformare alcune ricorrenze non lineari in ricorrenze lineari con una sostituzione.

## Prerequisiti

Ti servono le [[recursive-definition|definizioni ricorsive]], l'[[strong-induction|induzione forte]] e i [[fibonacci-number|numeri di Fibonacci]] di F1, Capitolo 7, con gli esercizi sulle identità di Fibonacci lì contenuti. Ti servono il conteggio dei Capitoli 1 e 2: la [[sum-rule|regola della somma]], le [[word|parole]] e i [[binomial-coefficient|coefficienti binomiali]]. Dall'algebra della scuola ti servono i polinomi, le loro radici e la formula risolutiva delle equazioni di secondo grado. La Sezione 2 incontra le radici complesse una volta sola, in un esempio, e il resto del capitolo usa numeri reali.
