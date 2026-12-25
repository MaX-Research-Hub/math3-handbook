---
title: Esercizi
source: content/F5-computability/03-primitive-recursion/exercises.md
source_hash: "c85b1460"
translator: agent
reviewed_by: ""
---

::: exercise exr:prec-pred {level=1}
1. Dimostra che $\operatorname{pred}$ non è una composizione di sole funzioni iniziali. (Usa ciò che la @sec:prec-initial dice di tali composizioni.)
2. Valuta il termine $\operatorname{pred} = \operatorname{Rec}(0, \operatorname{proj}^2_1)$ in $3$ svolgendo la ricorsione, e conta le chiamate nel senso dell'@alg:prec-eval.
:::

::: exercise exr:prec-ackermann-hand {level=1}
Calcola $A(1, 3)$ e $A(2, 2)$ dall'@eq:prec-ackermann, scrivendo ogni uso di un'equazione. Verifica i risultati con $A(1, n) = n + 2$ e $A(2, n) = 2n + 3$.
:::

::: exercise exr:prec-loop-monus {level=1}
Scrivi programmi LOOP per $\operatorname{sg}(x)$, di profondità $1$, e per $x \mathbin{\dot -} y$, di profondità $2$. Esegui il secondo su $5, 2$ e su $2, 5$.
:::

::: exercise exr:prec-divides {level=2}
Mostra in due modi che il predicato $x \mid y$, «$x$ divide $y$», è ricorsivo primitivo: con un quantificatore esistenziale limitato, e con $\operatorname{rem}$. Considera il caso $x = 0$, dove $0 \mid y$ esattamente quando $y = 0$, e verifica che i due modi coincidano in quel caso.
:::

::: exercise exr:prec-prime-bound {level=2}
1. Dimostra che $p_{n + 1} \le p_0 p_1 \cdots p_n + 1$, e concludi che $p_n \le 2^{2^n}$.
2. Usa la parte 1 per definire $p_n$ con una singola minimizzazione limitata, senza la ricorsione della @prop:prec-nth-prime. (Suggerimento: $p_n$ è il primo tale che esistano esattamente $n$ primi inferiori a esso.)
:::

::: exercise exr:prec-row-three {level=2}
Dimostra che $A(3, n) = 2^{n + 3} - 3$ per ogni $n$.
:::

::: exercise exr:prec-ackermann-rows {level=2}
Sia $2 \uparrow\uparrow k$ la torre di $k$ due, $2 \uparrow\uparrow 1 = 2$ e $2 \uparrow\uparrow (k + 1) = 2^{2 \uparrow\uparrow k}$.

1. Dimostra che $A(4, n) = 2 \uparrow\uparrow (n + 3) - 3$.
2. Quante cifre decimali ha $A(4, 2)$?
:::

::: exercise exr:prec-fibonacci {level=2}
Definisci i numeri di Fibonacci con la ricorsione sul decorso dei valori: dai il passo $g$ dell'@eq:prec-course-of-values, e calcola $\overline{F}(4)$ come lista. Confronta con la coppia $a, b$ della @sec:prec-course-of-values: quale delle due definizioni trasporta più informazioni da un passo al successivo?
:::

::: exercise exr:prec-rows-pr {level=2}
1. Dimostra che per ogni $m$ fissato la riga $n \mapsto A(m, n)$ è ricorsiva primitiva, per induzione su $m$ con l'@eq:prec-ackermann-iterate.
2. La dimostrazione fornisce un termine $t_m$ per ogni riga. Perché ciò non dimostra che $A$ è ricorsiva primitiva?
:::

::: exercise exr:prec-ackermann-steps {level=2}
Sia $N(m, n)$ il numero di passi dell'@alg:prec-ackermann, con la ricorsione della @sec:prec-ackermann. Dimostra che $N(1, n) = 2n + 2$ e $N(2, n) = 2n^2 + 7n + 5$, e verifica il secondo con la tabella data in quella sezione.
:::

::: exercise exr:prec-diagonal-max {level=2}
Siano $f_0, f_1, \dots$ la lista del @thm:prec-diagonal e $D(x) = \max_{e \le x} f_e(x) + 1$.

1. Mostra che $D$ è totale e calcolabile, e che per ogni funzione ricorsiva primitiva unaria $f$ esiste un $e$ tale che $D(x) > f(x)$ per ogni $x \ge e$.
2. Concludi che $D$ non è ricorsiva primitiva. A quale delle due dimostrazioni di questo capitolo, quella per crescita o quella diagonale, si avvicina questo ragionamento?
:::

::: exercise exr:prec-loop-depth-one {level=3}
Dimostra che per ogni programma LOOP $P$ di profondità al massimo $1$ esiste una costante $c$ tale che la funzione $f$ calcolata da $P$ soddisfa $f(x) \le c\,(\max x + 1)$ per ogni $x$. (Mostra che ogni registro rimane sotto un tale limite durante l'esecuzione.) Concludi che nessun programma di profondità $1$ calcola $x \cdot y$.
:::

::: exercise exr:prec-loop-while {level=3}
1. Aggiungi ai programmi LOOP le istruzioni $R_i \leftarrow R_i \mathbin{\dot -} 1$ e $\mathrm{IF}\ R_i = 0\ \mathrm{THEN}\ Q\ \mathrm{END}$. Mostra che i nuovi programmi non calcolano più funzioni, trasformando ogni nuova istruzione in un programma LOOP.
2. Aggiungi invece l'istruzione $\mathrm{WHILE}\ R_i \ne 0\ \mathrm{DO}\ Q\ \mathrm{END}$, che esegue $Q$ fintantoché $R_i \ne 0$, rileggendo $R_i$ prima di ogni passo. Mostra che un programma con un WHILE calcola $A$, e che un programma con un WHILE può non fermarsi.
:::

::: exercise exr:prec-ackermann-graph {level=3}
Il *grafo* di $A$ è il predicato $A(m, n) = v$ di $m, n, v$. Dimostra che è ricorsivo primitivo, benché $A$ non lo sia.

1. Per uno stack $a_1, \dots, a_j, b$ dell'@alg:prec-ackermann, con $b$ in cima, sia il suo *valore* $A(a_1, A(a_2, \dots A(a_j, b) \dots))$. Mostra che un passo non cambia il valore, e che il valore è almeno $b + j$.
2. Concludi che nell'esecuzione su $m, n$ con $A(m, n) = v$, ogni stack contiene al massimo $v + 1$ numeri, ciascuno al massimo $\max(m, v)$, e che l'esecuzione richiede al massimo $K(m, v) = (v + 1)^2 (m + 1)^{v}$ passi.
3. Mostra che la funzione che esegue $t$ passi dell'@alg:prec-ackermann su uno stack codificato è ricorsiva primitiva, e completa la dimostrazione.
4. Perché ciò non ti permette di calcolare $A(m, n)$ con una ricerca limitata su $v$?
:::

::: exercise exr:prec-ackermann1928 {level=4 source=ackermann1928}
Leggi l'articolo di Ackermann [@ackermann1928]. La sua funzione $\varphi(a, b, n)$ ha tre argomenti: $\varphi(a, b, 0) = a + b$, e ogni livello $n + 1$ itera il livello $n$.

1. Scrivi le sue equazioni, e verifica che i livelli $n = 1$ e $n = 2$ sono $a \cdot b$ e $a^b$. Qual è il livello $n = 3$?
2. Trova il punto in cui egli dimostra che $\varphi$ non può essere definita dalle ricorsioni di questo capitolo, e confronta il piano della sua dimostrazione con quello del @thm:prec-ackermann-dominates.
:::

::: exercise exr:prec-peter1935 {level=4 source=peter1935}
Leggi l'articolo di Péter [@peter1935] e quello di Robinson [@robinson1948].

1. La funzione di Péter a due argomenti non è esattamente l'$A$ della @def:prec-ackermann. Quali semplificazioni ha fatto Robinson?
2. Péter esce dalla classe anche con un ragionamento diagonale, oltre che con quello sulla crescita. Confronta il suo ragionamento diagonale con il @thm:prec-diagonal.
:::

::: exercise exr:prec-compute {level=2 compute=true}
Usa il pacchetto Go `examples/F5/prec`, con `go test ./F5/prec` da `examples`, oppure un tuo programma.

1. Per $m \le 3$ e $n \le 6$, verifica che `AckStack` restituisce $A(m, n)$ in $N(m, n)$ passi, e che per $m \ge 1$ lo stack più alto contiene $A(m, n)$ numeri. Qual è l'altezza per $m = 0$?
2. Esegui `AckStack(4, 1, nil)` e misura il tempo. Mostra che un passo aumenta al massimo di $1$ il numero più grande sullo stack, e concludi che l'esecuzione su $4, 2$ richiede almeno $2^{65\,536} - 7$ passi.
3. Valuta $\operatorname{mult}(3, 4)$ e $4!$ con `Eval`, e verifica i conteggi $2 + y(3x + 5)$ e $178$ della @sec:prec-recursion.
:::

::: exercise exr:prec-lean {level=2 lean=true}
Mathlib definisce la funzione di Ackermann-Péter come `ack`, con i lemmi `ack_one`, `ack_two` e `ack_three` per le prime righe, e dimostra `exists_lt_ack_of_nat_primrec`, la forma del @thm:prec-ackermann-dominates per funzioni unarie. Dimostra `ack 3 2 = 29` in Lean da `ack_three`. Leggi l'enunciato di `exists_lt_ack_of_nat_primrec` e confrontalo con il @thm:prec-ackermann-dominates.
:::

::: lean exr:prec-lean
:::
