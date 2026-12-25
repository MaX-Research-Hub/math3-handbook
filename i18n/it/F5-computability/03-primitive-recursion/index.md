---
title: "Funzioni ricorsive primitive e la funzione di Ackermann"
source: content/F5-computability/03-primitive-recursion/index.md
source_hash: "11f36974"
translator: agent
reviewed_by: ""
---

I Capitoli 1 e 2 hanno descritto un algoritmo come una macchina che esegue. Questo capitolo descrive una classe ampia di algoritmi senza alcuna macchina. Si parte da tre tipi di funzioni che non richiedono alcun calcolo: la costante $0$, il successore $x + 1$ e le proiezioni che selezionano un argomento. Poi si chiude la classe rispetto a due regole: si inseriscono funzioni dentro funzioni e si definisce una funzione per ricorsione sull'ultimo argomento. Le funzioni così ottenute sono le funzioni ricorsive primitive. L'addizione, la moltiplicazione, le potenze, i numeri primi e i codici delle sequenze del Capitolo 1 sono tra queste, così come quasi ogni funzione della teoria dei numeri che si incontra nella pratica. Sono tutte totali e calcolabili, e ciascuna è accompagnata da un limite sul tempo di esecuzione che si può leggere dalla sua definizione.

Sono tutte le funzioni totali calcolabili? No. La @fig:prec-opening mostra la funzione che Ackermann e Péter usarono per dimostrarlo. Le sue prime righe sono $n + 1$, $n + 2$ e $2n + 3$, lente e innocue. La riga $m = 3$ è $2^{n + 3} - 3$, e la riga $m = 4$ è una torre di potenze di $2$. Un programma con uno stack calcola ogni valore, ma nessuna funzione ricorsiva primitiva cresce così velocemente come $n \mapsto A(n, n)$.

::: figure fig:prec-opening {fig=f5-prec-opening width=1.0}
I valori $A(m, n)$ della funzione di Ackermann-Péter della @def:prec-ackermann per $m, n \le 4$. Ogni riga è la riga precedente iterata: $A(m + 1, n + 1) = A(m, A(m + 1, n))$. Le righe $m = 0, 1, 2, 3$ sono $n + 1$, $n + 2$, $2n + 3$ e $2^{n + 3} - 3$. Nella riga $m = 4$, il valore $A(4, n)$ è una torre di $n + 3$ due, meno $3$: $A(4, 0) = 2^{2^{2}} - 3 = 13$, $A(4, 1) = 2^{2^{2^{2}}} - 3 = 65\,533$, e $A(4, 2) = 2^{65\,536} - 3$ ha $19\,729$ cifre decimali.
:::

La prima sezione stabilisce le funzioni iniziali e la composizione, e la seconda aggiunge la ricorsione primitiva e dimostra che ogni funzione così definita è calcolabile. La terza sezione costruisce i predicati e la ricerca limitata, e mostra che i codici del Capitolo 1 sono ricorsivi primitivi. La quarta fornisce un linguaggio di programmazione, LOOP, in cui il numero di passi di ogni ciclo è fissato all'ingresso, e dimostra che calcola esattamente le funzioni ricorsive primitive. La quinta permette a una ricorsione di esaminare tutti i valori precedenti. La sesta studia la funzione di Ackermann-Péter: è calcolabile e cresce più velocemente di ogni funzione ricorsiva primitiva. La settima dimostra lo stesso tipo di risultato con un ragionamento diagonale e trae la lezione che porta alle funzioni parziali del Capitolo 4. Il pacchetto Go `examples/F5/prec` valuta termini ricorsivi primitivi e conta le chiamate, esegue programmi LOOP e calcola la funzione di Ackermann-Péter con uno stack. Con esso puoi verificare ogni numero nel testo per conto tuo.

## Obiettivi

Dopo questo capitolo sei in grado di:

- costruire funzioni a partire dalle funzioni iniziali mediante composizione e ricorsione primitiva, e disegnare l'albero di derivazione di una funzione;
- dimostrare che una funzione o un predicato è ricorsivo primitivo con le regole di chiusura: somme e prodotti limitati, quantificatori limitati, definizione per casi e minimizzazione limitata;
- dimostrare che i primi, l'$n$-esimo primo e i codici delle sequenze del Capitolo 1 sono ricorsivi primitivi;
- scrivere programmi LOOP, e tradurre nei due sensi tra programmi LOOP e definizioni per ricorsione primitiva;
- definire una funzione per ricorsione sul decorso dei valori, e ridurla alla ricorsione primitiva mediante i codici delle sequenze;
- calcolare a mano e con uno stack i valori della funzione di Ackermann-Péter, dimostrarne la monotonicità, e dimostrare che cresce più rapidamente di ogni funzione ricorsiva primitiva;
- spiegare perché nessuna lista calcolabile di funzioni totali contiene ogni funzione totale calcolabile.

## Prerequisiti

Dal Capitolo 1 servono i programmi a registri e le funzioni calcolabili (@def:rgm-program, @def:rgm-computable), le macro della @prop:rgm-macro, gli insiemi decidibili (@def:rgm-decidable), l'accoppiamento $\pi$ e i codici delle sequenze (@eq:rgm-pairing, @thm:rgm-sequence-coding). Da F1 servono l'induzione e le definizioni per ricorsione (@prop:recursion-unique). La funzione di Ackermann di D12 (@def:dsu-ackermann) e la codifica delle formule in F2 (@def:inc-godel-number) compaiono accanto alle funzioni di questo capitolo, e il capitolo richiama ciò che usa da esse.
