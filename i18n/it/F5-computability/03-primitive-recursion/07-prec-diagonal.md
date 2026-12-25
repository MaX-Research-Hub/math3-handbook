---
title: "Un ragionamento diagonale"
source: content/F5-computability/03-primitive-recursion/07-prec-diagonal.md
source_hash: "b86c5528"
translator: agent
reviewed_by: ""
---

La funzione di Ackermann-Péter sfugge alle funzioni ricorsive primitive per crescita. C'è un secondo modo di uscire, che non ha bisogno di disuguaglianze: si numerano i termini e si cambia la diagonale. Questo ragionamento è breve e ritorna in ogni capitolo successivo del volume.

## Numerazione dei termini

Un termine è un albero finito, quindi può essere codificato con un numero mediante i codici delle sequenze della @prop:prec-coding. Sia $[t]$ il codice del termine $t$:

- $[\operatorname{zero}] = \operatorname{code}(0)$ e $[\operatorname{succ}] = \operatorname{code}(1)$;
- $[\operatorname{proj}^k_i] = \operatorname{code}(2, k, i)$;
- $[g \circ (f_1, \dots, f_l)] = \operatorname{code}(3, [g], [f_1], \dots, [f_l])$;
- $[\operatorname{Rec}(f, g)] = \operatorname{code}(4, [f], [g])$ e $[\operatorname{Rec}(a, g)] = \operatorname{code}(5, a, [g])$.

Termini diversi ricevono codici diversi, poiché un codice determina le sue voci. Non ogni numero è il codice di un termine: $0$ codifica la sequenza vuota, $\operatorname{code}(2, 1, 3)$ sarebbe una proiezione $\operatorname{proj}^1_3$ che non esiste e $\operatorname{code}(4, [\operatorname{zero}], [\operatorname{zero}])$ ha un passo con l'arità sbagliata. Se un numero $e$ codifica un termine, e quale sia l'arità di quel termine, si può decidere decodificando $e$ e controllandone le parti, come fa la funzione Go `Decode`. Ogni voce di un codice è minore del codice, quindi il controllo chiama sé stesso solo su numeri minori e termina. I primi codici dei termini di arità $1$ sono
$$ [\operatorname{zero}] = 1, \quad [\operatorname{succ}] = 2, \quad [\operatorname{proj}^1_1] = 76, \quad [\operatorname{zero} \circ \operatorname{zero}] = 88, $$
seguiti da $150$, $297$ e $462$ per $\operatorname{succ} \circ \operatorname{zero}$, $\operatorname{zero} \circ \operatorname{succ}$ e $\operatorname{succ} \circ \operatorname{succ}$. L'ottavo è $\operatorname{proj}^1_1 \circ \operatorname{zero}$, con codice $4\,769\,413$. I codici crescono rapidamente con la profondità di un termine: il termine $\operatorname{add}$ della @prop:prec-arithmetic ha un codice di $196$ cifre.

Siano $f_0, f_1, f_2, \dots$ i termini di arità $1$ nell'ordine dei loro codici, e indichiamo con $f_e$ anche la funzione del termine. Ogni funzione ricorsiva primitiva unaria è $f_e$ per un certo $e$, anzi per infiniti $e$. Esiste infatti un termine $t$ di arità $1$ per la @def:prec-primitive-recursive, e $\operatorname{proj}^1_1 \circ t$, $\operatorname{proj}^1_1 \circ (\operatorname{proj}^1_1 \circ t)$, $\dots$ sono altri termini per la stessa funzione.

::: theorem thm:prec-diagonal (Funzione diagonale) {lean="none: the statement uses a numbering of the primitive recursive definitions, which Mathlib does not have"}
La funzione $d(e) = f_e(e) + 1$ è totale e calcolabile, ma non è ricorsiva primitiva.
:::

::: proof
*Non ricorsiva primitiva.* Se $d$ fosse ricorsiva primitiva, allora $d = f_e$ per un certo $e$. Nell'argomento $e$ si otterrebbe $f_e(e) + 1 = d(e) = f_e(e)$, che è falso.

*Totale e calcolabile.* Per calcolare $d(e)$, prima si trova il codice di $f_e$: si decodificano $c = 0, 1, 2, \dots$ a turno e si contano quelli che codificano termini di arità $1$, finché il conteggio raggiunge $e + 1$. La ricerca termina, poiché $\operatorname{succ}, \operatorname{succ} \circ \operatorname{succ}, \dots$ sono infiniti termini di arità $1$. Poi si valuta il termine in $e$ mediante l'@alg:prec-eval e si aggiunge $1$. Ogni passo è calcolabile: la decodifica usa le funzioni della @prop:prec-coding, e la valutazione di un termine codificato su una lista codificata di argomenti è una ricorsione sui sottotermini. Come nella dimostrazione della @prop:prec-ackermann-computable, un programma con macro può eseguire questa ricorsione con uno stack di attività in sospeso conservata in un registro come codice. Ogni attività è un codice di un sottotermine con i suoi argomenti, e la valutazione termina perché ogni termine è un albero finito e ogni ricorsione conta $y$ fino a un limite fissato. Quindi $d$ è calcolabile ed è definita per ogni $e$.
:::

La @fig:prec-diagonal mostra le prime sette righe. I valori in ogni riga sono quelli di una funzione della lista, e $d$ non concorda con la riga $e$ nella colonna $e$.

::: figure fig:prec-diagonal {fig=f5-prec-diagonal width=1.0}
La tabella $f_e(x)$ per i primi sette termini di arità $1$ nell'ordine dei loro codici, con $x = 0, \dots, 6$. Le celle diagonali sono colorate, con i valori $0, 2, 2, 0, 1, 0, 8$. L'ultima riga è $d(x) = f_x(x) + 1$, cioè $1, 3, 3, 1, 2, 1, 9$, e differisce da ogni riga $e$ nella colonna $e$. La tabella completa ha una riga per ogni funzione ricorsiva primitiva unaria, e $d$ non è nessuna di esse.
:::

Il test `TestDiagonal` del pacchetto Go decodifica i numeri in ordine, verifica che $d(e) \ne f_e(e)$ e registra i valori per $x \le 3$; il programma della figura calcola le colonne $x = 4, 5, 6$.

## Che cosa dimostra il ragionamento

La dimostrazione ha usato due proprietà della lista $f_0, f_1, \dots$: ogni $f_e$ è totale e la funzione $(e, x) \mapsto f_e(x)$ è calcolabile. Qualsiasi lista con queste due proprietà si può diagonalizzare nello stesso modo. Quindi:

1. *Nessuna lista calcolabile di funzioni totali contiene tutte le funzioni totali calcolabili.* Se $(e, x) \mapsto g_e(x)$ è totale e calcolabile, allora $x \mapsto g_x(x) + 1$ è totale, calcolabile e differisce da ogni $g_e$.
2. *Il valutatore non è ricorsivo primitivo.* La funzione $E(e, x) = f_e(x)$ è totale e calcolabile. Se fosse ricorsiva primitiva, lo sarebbe anche $d(x) = \operatorname{succ}(E(x, x))$.

Il punto 2 è una seconda dimostrazione che le funzioni ricorsive primitive non sono tutte le funzioni totali calcolabili. La dimostrazione del @thm:prec-ackermann-not-pr dice di più su dove si trova il divario: è una questione di crescita, e una singola ricorsione annidata lo colma per $A$. Il punto 1 dice che nessun riempimento di divari metterà fine al problema. Si aggiunga $A$ alle funzioni iniziali, e il ragionamento diagonale si applica alla classe più grande. Si aggiunga qualsiasi lista calcolabile di funzioni totali, e si applica di nuovo.

La via d'uscita è rinunciare alla totalità. I programmi a registri si possono elencare tramite i codici, e un programma universale può eseguire l'$e$-esimo programma su $x$. Per quella lista il ragionamento diagonale non produce contraddizione. Il programma che sull'ingresso $x$ esegue l'$x$-esimo programma su $x$ e aggiunge $1$ è esso stesso nella lista, diciamo come numero $e$. Sull'ingresso $e$ esegue sé stesso su $e$, e l'unica via d'uscita è che giri per sempre: allora nessuno dei due membri dell'equazione è definito, e non c'è nulla da confrontare. Il Capitolo 4 aggiunge una ricerca illimitata $\mu$ alle regole, e le funzioni che ne derivano sono parziali. Il Capitolo 6 mostra che se un programma termina non si può decidere, ed è il prezzo dell'essere la lista completa.

::: check chk:prec-diagonal
1. Verifica che $[\operatorname{proj}^1_1] = \operatorname{code}(2, 1, 1) = 76$, con $\operatorname{cons}(a, z) = 1 + \pi(a, z)$ e l'@eq:rgm-pairing.
2. Calcola $d(7)$, con $f_7 = \operatorname{proj}^1_1 \circ \operatorname{zero}$.
3. La funzione $A(n, n)$ è totale e calcolabile. Perché il ragionamento del @thm:prec-diagonal non mostra che differisce da ogni funzione totale calcolabile?
:::
