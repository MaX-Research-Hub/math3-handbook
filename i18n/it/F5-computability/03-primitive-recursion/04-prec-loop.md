---
title: "I programmi LOOP"
source: content/F5-computability/03-primitive-recursion/04-prec-loop.md
source_hash: "d8eb6570"
translator: agent
reviewed_by: ""
---

Il ciclo dell'@alg:prec-eval esegue i suoi passi in un numero fissato prima di iniziare. Un linguaggio di programmazione con soli cicli di questo tipo rende chiaro il concetto. I suoi programmi non possono girare all'infinito e calcolano esattamente le funzioni ricorsive primitive.

::: definition def:prec-loop-program (Programma LOOP)
Un **programma LOOP** è una lista finita di istruzioni sui registri $R_0, R_1, R_2, \dots$, ciascuna di uno di quattro tipi:

1. $R_i \leftarrow 0$;
2. $R_i \leftarrow R_i + 1$;
3. $R_i \leftarrow R_j$;
4. $\mathrm{LOOP}\ R_i\ \mathrm{DO}\ Q\ \mathrm{END}$, dove $Q$ è un programma LOOP, il *corpo* del ciclo.

Il programma esegue le istruzioni in ordine. Un ciclo legge il numero $n$ in $R_i$ quando inizia ed esegue il suo corpo $n$ volte. Una modifica a $R_i$ dentro il corpo non cambia $n$. Il programma *calcola* $f \colon \mathbb{N}^k \to \mathbb{N}$ quando, avviato con $x_1, \dots, x_k$ in $R_1, \dots, R_k$ e $0$ in ogni altro registro, termina con $f(x)$ in $R_0$, per ogni $x \in \mathbb{N}^k$.
:::

::: lean def:prec-loop-program
:::

La *profondità* di un programma è il numero massimo di cicli annidati l'uno nell'altro, $0$ per un programma senza cicli. Ogni programma LOOP termina, per induzione sul programma: un'istruzione senza un ciclo è un passo, e un ciclo esegue un programma che termina un numero fisso di volte. Quindi un programma LOOP calcola una funzione totale di un qualsiasi numero $k \ge 1$ di argomenti.

::: algorithm alg:prec-loop (Eseguire un programma LOOP)
Ingressi: un programma LOOP $p$ e i registri $r$. Uscita: i registri al termine e il numero di istruzioni eseguite.

1. $s \leftarrow 0$
2. per ogni istruzione $I$ di $p$ in ordine: $s \leftarrow s + 1$, e
   - se $I$ è $R_i \leftarrow 0$, $R_i \leftarrow R_i + 1$ o $R_i \leftarrow R_j$, modificare $r$ come indicato;
   - se $I$ è $\mathrm{LOOP}\ R_i\ \mathrm{DO}\ Q\ \mathrm{END}$, sia $n \leftarrow r_i$, ed eseguire $Q$ su $r$ $n$ volte con questo algoritmo, aggiungendo il suo conteggio a $s$
3. restituire $r$ e $s$
:::

La funzione `RunLoop` del pacchetto fa questo. Un ciclo conta come una singola istruzione quando inizia:

```go file=examples/F5/prec/loop.go region=loop
// RunLoop runs a LOOP program on the registers r and returns the number of
// instructions it executes, counting a loop once on entry. The number of
// passes of a loop is read once, when the loop starts, so changes to its
// register inside the body do not change it.
func RunLoop(p []LInstr, r []int) int {
    steps := 0
    for _, in := range p {
        steps++
        switch in.Op {
        case LZero:
            r[in.R] = 0
        case LInc:
            r[in.R]++
        case LCopy:
            r[in.R] = r[in.S]
        case LLoop:
            for n := r[in.R]; n > 0; n-- {
                steps += RunLoop(in.Body, r)
            }
        }
    }
    return steps
}
```

Il programma AddL è $R_0 \leftarrow R_1$ seguito da $\mathrm{LOOP}\ R_2\ \mathrm{DO}\ R_0 \leftarrow R_0 + 1\ \mathrm{END}$, di profondità $1$. MultL azzera $R_0$ e annida un ciclo su $R_1$ dentro un ciclo su $R_2$, di profondità $2$. La @fig:prec-loop presenta il programma FactL per il fattoriale accanto alla ricorsione della @prop:prec-arithmetic. Il suo ciclo esterno è la ricorsione su $y$, e i due cicli interni sono la moltiplicazione. Sull'ingresso $4$ esegue $63$ istruzioni: $4$ fuori dal ciclo esterno, e $4 + y\bigl(1 + (y - 1)!\bigr)$ nel passo $y$, che vale $6$, $8$, $13$ e $32$ per $y = 1, 2, 3, 4$.

::: figure fig:prec-loop {fig=f5-prec-loop width=1.0}
A sinistra, il programma LOOP FactL, di profondità $3$. Prima del passo $y$ del ciclo esterno, $R_0 = (y - 1)!$. Il passo aggiunge $1$ a $R_2$, quindi $R_2 = y$, salva $R_0$ in $R_3$, azzera $R_0$ e aggiunge $R_3$ a $R_0$ $R_2$ volte, quindi $R_0 = y \cdot (y - 1)! = y!$. A destra, la ricorsione che il programma segue, e i registri $R_2$ e $R_0$ dopo ogni passo sull'ingresso $4$. L'esecuzione compie $63$ istruzioni.
:::

## LOOP calcola le funzioni ricorsive primitive

::: theorem thm:prec-loop (Programmi LOOP e ricorsione primitiva) {lean="none: this library has no LOOP programs yet"}
Una funzione $f \colon \mathbb{N}^k \to \mathbb{N}$ è ricorsiva primitiva se e solo se qualche programma LOOP la calcola.
:::

::: proof
*Le funzioni ricorsive primitive hanno programmi LOOP.* Per induzione sui termini costruiamo, per ogni termine $t$ di arità $k$, un programma $P_t$ che calcola $t$ e che, inoltre, lascia $R_1, \dots, R_k$ invariati. Sia $P_t$ che nomina i registri $R_0, \dots, R_{m_t}$.

- $\operatorname{zero}$ è $R_0 \leftarrow 0$; $\operatorname{succ}$ è $R_0 \leftarrow R_1$, $R_0 \leftarrow R_0 + 1$; $\operatorname{proj}^k_i$ è $R_0 \leftarrow R_i$.
- Per eseguire un programma $P$ come sottoprocedura su registri dati, rinominare i suoi registri in nomi nuovi e azzerarli tutti. Copiare gli argomenti nei $R_1, \dots, R_k$ rinominati, eseguire il programma e copiare il suo $R_0$ rinominato dove si vuole il valore. L'azzeramento fa sì che la sottoprocedura inizi come un'esecuzione della @def:prec-loop-program, indipendentemente da quello che passi precedenti hanno lasciato nei suoi registri.
- Per $g \circ (f_1, \dots, f_l)$: eseguire $P_{f_1}, \dots, P_{f_l}$ come sottoprocedure su $R_1, \dots, R_k$ e memorizzare i loro valori in registri nuovi $S_1, \dots, S_l$; poi eseguire $P_g$ come sottoprocedura su $S_1, \dots, S_l$, con il valore che va in $R_0$.
- Per $\operatorname{Rec}(f, g)$ di arità $k + 1$: eseguire $P_f$ come sottoprocedura su $R_1, \dots, R_k$ con il valore che va in un registro nuovo $H$; impostare un registro nuovo $Y \leftarrow 0$; poi
$$ \mathrm{LOOP}\ R_{k + 1}\ \mathrm{DO}\ \ H \leftarrow P_g(R_1, \dots, R_k, Y, H);\ \ Y \leftarrow Y + 1\ \ \mathrm{END}, $$
dove la prima istruzione del corpo esegue $P_g$ come sottoprocedura; infine $R_0 \leftarrow H$. Il ciclo esegue $y = x_{k + 1}$ passi e dopo il passo $i$, per induzione, $H = h(x, i)$ e $Y = i$. La forma $\operatorname{Rec}(a, g)$ inizia con $H \leftarrow 0$ e $a$ istruzioni $H \leftarrow H + 1$.

In ogni caso il programma scrive solo in $R_0$ e in registri nuovi, quindi non modifica $R_1, \dots, R_k$.

*I programmi LOOP calcolano funzioni ricorsive primitive.* Sia $P$ un programma che calcola $f$ e che usa soltanto registri tra $R_0, \dots, R_m$, con $m \ge k$. Scriviamo un vettore di valori dei registri $r = (r_0, \dots, r_m)$ e sia $P(r)$ il vettore alla fine dell'esecuzione di $P$ a partire da $r$. Dimostriamo per induzione su $P$ che ogni componente $r \mapsto P(r)_j$, funzione di $m + 1$ argomenti, è ricorsiva primitiva.

- Le tre istruzioni semplici cambiano una componente, ponendola a $0$, a $r_i + 1$ o a $r_j$, e lasciano invariate le altre: ogni componente è una proiezione, una costante o un successore di una proiezione.
- Il programma vuoto mantiene ogni componente, quindi ogni componente è una proiezione.
- Una lista $I_1 \cdots I_n$ con $n \ge 2$ esegue $I_1$ e poi il resto, quindi ogni componente del risultato è una composizione delle componenti delle parti.
- Per $\mathrm{LOOP}\ R_i\ \mathrm{DO}\ Q\ \mathrm{END}$, sia $Q$ con le componenti ricorsive primitive $q_0, \dots, q_m$. Codificare un vettore come un singolo numero con la @prop:prec-coding, $c(r) = \operatorname{code}(r_0, \dots, r_m)$. L'iterazione $G(r, 0) = c(r)$ e
$$ G(r, t + 1) = \operatorname{code}\bigl(q_0(e_1, \dots, e_{m + 1}), \dots, q_m(e_1, \dots, e_{m + 1})\bigr), \quad e_j = \operatorname{entry}(G(r, t), j), $$
è una ricorsione primitiva e, per induzione su $t$, $G(r, t)$ è il codice di $Q$ eseguito $t$ volte da $r$. Il ciclo esegue $Q$ esattamente $r_i$ volte, quindi il suo risultato ha le componenti $\operatorname{entry}(G(r, r_i), j + 1)$, che sono ricorsive primitive.

Quindi $f(x) = P(0, x_1, \dots, x_k, 0, \dots, 0)_0$, una composizione di una componente di $P$ con proiezioni e la costante $0$.
:::

Le due direzioni sono traduzioni, e mantengono la struttura: una ricorsione diventa un ciclo, e un ciclo diventa una ricorsione. Un programma LOOP è più facile da scrivere di un termine, e un termine si presta meglio ai ragionamenti per induzione.

## Profondità

Un ciclo di profondità $1$ addiziona, come in AddL. La profondità $2$ moltiplica, come in MultL, e dà già $2^x$: il programma Pow2L imposta $R_0 \leftarrow 1$ e poi, $x$ volte, copia $R_0$ in $R_2$ e aggiunge $R_2$ a $R_0$ tramite un ciclo interno. La profondità $3$ dà torri di potenze. Meyer e Ritchie hanno classificato i programmi LOOP per profondità e hanno mostrato che la profondità di un programma limita la rapidità con cui le funzioni che calcola possono crescere, e quanto tempo richiedono le sue esecuzioni [@meyer1967]. Maggiore profondità dà strettamente più funzioni. La @sec:prec-ackermann incontra la stessa crescita dall'altro lato, con una funzione che supera ogni profondità fissata.

::: check chk:prec-loop
1. Che cosa calcola il programma $R_0 \leftarrow R_1$, $\mathrm{LOOP}\ R_1\ \mathrm{DO}\ R_0 \leftarrow R_0 + 1\ \mathrm{END}$? E se il corpo contenesse anche $R_1 \leftarrow R_1 + 1$?
2. Scrivi un programma LOOP di profondità $1$ per $\operatorname{pred}(x)$. (Suggerimento: mantieni gli ultimi due valori di un contatore.)
3. Conta le istruzioni di FactL sugli ingressi $0$, $1$ e $2$.
:::
