---
title: Riepilogo
source: content/F5-computability/03-primitive-recursion/summary.md
source_hash: "12f29e6e"
translator: agent
reviewed_by: ""
---

- Le funzioni iniziali sono $\operatorname{zero}$, $\operatorname{succ}$ e le proiezioni $\operatorname{proj}^k_i$. La sola composizione dà solo costanti e le funzioni $x_i + c$ (@def:prec-initial, @sec:prec-initial).
- La ricorsione primitiva definisce $h(x, 0) = f(x)$ e $h(x, y + 1) = g(x, y, h(x, y))$, un ciclo che viene eseguito $y$ volte (@def:prec-primitive-recursion, @eq:prec-schema, @fig:prec-schema). Le funzioni ricorsive primitive sono quelle che un termine costruito con composizione e ricorsione denota (@def:prec-primitive-recursive, @fig:prec-tree). Esse comprendono l'addizione, la moltiplicazione, le potenze, il fattoriale e la sottrazione troncata (@prop:prec-arithmetic); sono totali e calcolabili (@alg:prec-eval, @thm:prec-computable).
- I predicati ricorsivi primitivi sono chiusi rispetto ai connettivi, ai quantificatori limitati, alla definizione per casi e alla minimizzazione limitata (@def:prec-bounded-minimization, @thm:prec-closure, @fig:prec-bounded). I primi, $p_n$, gli esponenti e i codici delle sequenze del Capitolo 1 sono ricorsivi primitivi (@prop:prec-nth-prime, @prop:prec-coding).
- I programmi LOOP, nei quali il numero di passate di ogni ciclo è fissato all'ingresso, calcolano esattamente le funzioni ricorsive primitive (@def:prec-loop-program, @alg:prec-loop, @thm:prec-loop, @fig:prec-loop). La profondità dei cicli limita la crescita.
- La ricorsione simultanea e la ricorsione sul decorso dei valori, che usa tutti i valori precedenti, restano nella classe (@prop:prec-course-of-values).
- La funzione di Ackermann-Péter $A$ è definita mediante una ricorsione annidata (@def:prec-ackermann). Le sue righe sono $n + 1$, $n + 2$, $2n + 3$, $2^{n + 3} - 3$ e torri (@fig:prec-growth). Un programma con uno stack la calcola (@alg:prec-ackermann, @prop:prec-ackermann-computable, @fig:prec-ackermann-stack). Ogni funzione ricorsiva primitiva è sotto qualche riga (@prop:prec-ackermann-monotone, @thm:prec-ackermann-dominates, @fig:prec-domination), quindi $n \mapsto A(n, n)$ è totale e calcolabile ma non ricorsiva primitiva (@thm:prec-ackermann-not-pr).
- Numerando i termini e cambiando la diagonale si ottiene una seconda funzione di questo tipo (@thm:prec-diagonal, @fig:prec-diagonal). Nessuna lista calcolabile di funzioni totali contiene tutte le funzioni totali calcolabili, il che porta alle funzioni parziali del Capitolo 4.

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $\operatorname{zero}$, $\operatorname{succ}$ | la funzione zero e il successore | @sec:prec-initial |
| $\operatorname{proj}^k_i$ | la proiezione sull'$i$-esimo di $k$ argomenti | @sec:prec-initial |
| $g \circ (f_1, \dots, f_l)$ | la composizione di $g$ con $f_1, \dots, f_l$ | @sec:prec-initial |
| $\operatorname{Rec}(f, g)$, $\operatorname{Rec}(a, g)$ | la funzione data per ricorsione primitiva da $f$ o dal numero $a$, con il passo $g$ | @sec:prec-recursion |
| $x \mathbin{\dot -} y$ | sottrazione troncata, $x - y$ se $x \ge y$ e $0$ altrimenti | @sec:prec-recursion |
| $\operatorname{sg}$, $\overline{\operatorname{sg}}$ | il segno, $0$ in $0$ e $1$ altrove, e $1 \mathbin{\dot -} \operatorname{sg}$ | @sec:prec-recursion |
| $\chi_P$ | la funzione indicatrice di un predicato $P$ | @sec:prec-predicates |
| $\mu y \le z \, [P(x, y)]$ | il più piccolo $y \le z$ tale che $P(x, y)$, oppure $z + 1$ se non ce n'è nessuno | @sec:prec-predicates |
| $p_n$ | l'$n$-esimo primo, con $p_0 = 2$ | @sec:prec-predicates |
| $\operatorname{ex}(p, x)$ | l'esponente di $p$ in $x$ | @sec:prec-predicates |
| $\operatorname{cons}$, $\operatorname{hd}$, $\operatorname{tl}$ | anteporre un numero a un codice, e il primo elemento e il resto | @sec:prec-predicates |
| $\overline{h}(x, y)$ | la storia, il codice di $h(x, y - 1), \dots, h(x, 0)$ | @sec:prec-course-of-values |
| $A(m, n)$ | la funzione di Ackermann-Péter | @sec:prec-ackermann |
| $[t]$ | il codice del termine $t$ | @sec:prec-diagonal |
| $f_e$ | l'$e$-esimo termine di arità $1$ nell'ordine dei codici | @sec:prec-diagonal |
| $d(e)$ | la funzione diagonale $f_e(e) + 1$ | @sec:prec-diagonal |
