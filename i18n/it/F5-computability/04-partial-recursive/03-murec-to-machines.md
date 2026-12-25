---
title: "Le funzioni ricorsive sono calcolabili"
source: content/F5-computability/04-partial-recursive/03-murec-to-machines.md
source_hash: "653fbcdd"
translator: agent
reviewed_by: ""
---

Ogni regola della @def:murec-partial-recursive è un modo di costruire un programma a partire da programmi. La composizione è una sequenza di chiamate, la ricorsione primitiva è un ciclo che viene eseguito $y$ volte, e la minimizzazione è un ciclo che viene eseguito finché un valore è $0$. Un compilatore che segue il termine fa il resto.

::: algorithm alg:murec-compile (Compilare un termine in un programma a registri)
Ingressi: un termine ricorsivo parziale $t$ di $k$ argomenti. Uscita: un programma a registri che calcola la funzione di $t$.

1. costruisci un programma con macro $M$ per $t$, con gli argomenti in $R_1, \dots, R_k$ e il valore in $R_0$, per casi sull'ultima regola di $t$:
   - $\operatorname{zero}$: $\mathrm{halt}$; $\operatorname{succ}$: $\mathrm{copy}(1, 0)$, $\mathrm{inc}(0)$, $\mathrm{halt}$; $\operatorname{proj}^k_i$: $\mathrm{copy}(i, 0)$, $\mathrm{halt}$;
   - $g \circ (f_1, \dots, f_l)$: le chiamate $R_{k + j} \leftarrow F_j(R_1, \dots, R_k)$ per $j = 1, \dots, l$, poi $R_0 \leftarrow G(R_{k + 1}, \dots, R_{k + l})$ e $\mathrm{halt}$, dove $F_j$ e $G$ sono i programmi compilati da $f_j$ e $g$;
   - $\operatorname{Rec}(f, g)$, con $y$ in $R_k$, un contatore $c = k + 1$ e il valore $h = k + 2$:
     1. $R_h \leftarrow F(R_1, \dots, R_{k - 1})$
     2. $\mathrm{dec}(k, 6)$
     3. $R_h \leftarrow G(R_1, \dots, R_{k - 1}, R_c, R_h)$
     4. $\mathrm{inc}(c)$
     5. vai al punto 2
     6. $\mathrm{copy}(h, 0)$
     7. $\mathrm{halt}$
   - $\operatorname{Mu}(f)$, con il candidato $y = k + 1$ e il valore $v = k + 2$:
     1. $R_v \leftarrow F(R_1, \dots, R_k, R_y)$
     2. $\mathrm{dec}(v, 5)$
     3. $\mathrm{inc}(y)$
     4. vai al punto 1
     5. $\mathrm{copy}(y, 0)$
     6. $\mathrm{halt}$
2. restituisci l'espansione di $M$ mediante l'@alg:rgm-expand, con i registri nuovi numerati dopo $R_k$ e dopo ogni registro che $M$ nomina
:::

```go file=examples/F5/mu/compile.go region=compile
// Macro returns the macro program of Chapter 1 that computes t, with the
// arguments in R1, ..., Rk and the value in R0 (alg:murec-compile). Each
// part of t is compiled first and called with a line R := f[...]; the
// registers past Rk hold the values of the parts, the counter of a
// recursion and the candidate y of a search.
func Macro(t *Term) regm.MacroProgram {
    k := t.Arity()
    L, H, I, D := regm.L, regm.H, regm.I, regm.D
    args := func(n int) []int { // the registers 1, ..., n
        a := make([]int, n)
        for i := range a {
            a[i] = i + 1
        }
        return a
    }
    switch t.Kind {
    case KZero: // R0 is 0 at the start
        return regm.MacroProgram{L(H())}
    case KSucc:
        return regm.MacroProgram{regm.CopyL(1, 0), L(I(0)), L(H())}
    case KProj:
        return regm.MacroProgram{regm.CopyL(t.I, 0), L(H())}
    case KComp: // R(k+j) := f_j(x), then R0 := g(R(k+1), ..., R(k+l))
        var m regm.MacroProgram
        var ys []int
        for j, f := range t.Sub[1:] {
            m = append(m, regm.CallL(k+1+j, Compile(f), args(k)...))
            ys = append(ys, k+1+j)
        }
        return append(m, regm.CallL(0, Compile(t.Sub[0]), ys...), L(H()))
    case KRec: // y in R(k), the counter c in R(k+1), h in R(k+2)
        c, h := k+1, k+2
        step := append(args(k-1), c, h)
        return regm.MacroProgram{
            regm.CallL(h, Compile(t.Sub[0]), args(k-1)...), // 1: h := f(x)
            L(D(k, 6)), // 2: if y = 0 go to 6, else y := y - 1
            regm.CallL(h, Compile(t.Sub[1]), step...), // 3: h := g(x, c, h)
            L(I(c)),          // 4: c := c + 1
            regm.GotoL(2),    // 5
            regm.CopyL(h, 0), // 6: R0 := h
            L(H()),           // 7
        }
    default: // KMu: the candidate y in R(k+1), the value v in R(k+2)
        y, v := k+1, k+2
        return regm.MacroProgram{
            regm.CallL(v, Compile(t.Sub[0]), append(args(k), y)...), // 1: v := f(x, y)
            L(D(v, 5)),       // 2: if v = 0 go to 5
            L(I(y)),          // 3: y := y + 1
            regm.GotoL(1),    // 4
            regm.CopyL(y, 0), // 5: R0 := y
            L(H()),           // 6
        }
    }
}

// Compile returns the register program of t: the expansion of Macro(t),
// with the fresh registers after the k arguments of t.
func Compile(t *Term) regm.Program {
    return regm.ExpandK(Macro(t), t.Arity())
}
```

I registri nuovi del passo 2 devono venire dopo $R_k$ anche quando $M$ nomina meno registri. Il programma $\mathrm{copy}(2, 0)$, $\mathrm{halt}$ per $\operatorname{proj}^3_2$ nomina solo $R_0$ e $R_2$. Se la sua espansione prendesse $z = R_3$ come registro che non viene mai incrementato, il terzo argomento finirebbe in $z$ e il «vai a» fallirebbe. La funzione `ExpandK` del pacchetto `regm` tiene conto del numero di argomenti.

::: theorem thm:murec-recursive-computable (Le funzioni ricorsive parziali sono calcolabili) {lean="none: the proof needs register programs for minimization and composition, which this library has not stated yet"}
Ogni funzione ricorsiva parziale è calcolabile nel senso della @def:rgm-computable. Il programma dell'@alg:murec-compile la calcola.
:::

::: proof
Per induzione sul termine $t$; sia $k$ il suo numero di argomenti. Mostriamo che il programma con macro $M$ del passo 1 calcola la funzione di $t$; la @prop:rgm-macro, con i registri nuovi dopo $R_k$, dà allora lo stesso per la sua espansione. L'ipotesi induttiva dice che i programmi $F$, $G$, $F_j$ compilati dalle parti calcolano le funzioni delle parti. Una chiamata $R_s \leftarrow F(\dots)$ viene eseguita per sempre quando $F$ non si ferma, e altrimenti pone $R_s$ sul valore e non cambia nessun altro registro di $M$.

Le funzioni iniziali: $R_0$ è $0$ all'inizio, $\mathrm{copy}(i, 0)$ mette $x_i$ in $R_0$, e $\mathrm{copy}(1, 0)$, $\mathrm{inc}(0)$ mette $x_1 + 1$. La composizione: è il programma con macro della @prop:rgm-macro, parte 2, che si ferma esattamente quando ogni $f_j(x)$ e poi $g$ è definita, come richiede la parte 1 della @prop:murec-composition-partial.

La ricorsione: sia $x = (x_1, \dots, x_{k - 1})$ e $y = x_k$. Se $f(x)$ non è definita, la riga 1 viene eseguita per sempre, e $h(x, y)$ non è definita per la parte 2 della @prop:murec-composition-partial. Altrimenti, dopo la riga 1 abbiamo $R_h = h(x, 0)$ e $R_c = 0$. Supponiamo che il ciclo delle righe da 2 a 5 abbia fatto $i < y$ passi, con $R_c = i$, $R_h = h(x, i)$ e $R_k = y - i$. La riga 2 sottrae $1$ da $R_k$, e la riga 3 termina con $R_h = g(x, i, h(x, i)) = h(x, i + 1)$ quando questa è definita, e viene eseguita per sempre quando non lo è. Quindi per induzione su $i$ il programma raggiunge la riga 2 con $R_k = 0$ e $R_h = h(x, y)$ quando $h(x, y)$ è definita, e viene eseguito per sempre altrimenti. Con $R_k = 0$, la riga 2 salta alla riga 6, che mette $h(x, y)$ in $R_0$.

La minimizzazione: prima del passo $i$ del ciclo delle righe da 1 a 4, $R_y = i$. La riga 1 viene eseguita per sempre se $f(x, i)$ non è definita, e altrimenti pone $R_v = f(x, i)$. La riga 2 salta alla riga 5 quando $f(x, i) = 0$, e altrimenti le righe 3 e 4 proseguono con $i + 1$. Quindi il programma si ferma esattamente quando esiste un $y$ con $f(x, y) = 0$ e $f(x, i)$ definita e non nulla per $i < y$, e allora con il più piccolo di tali $y$ in $R_0$. Questa è la @def:murec-minimization.
:::

La @fig:murec-compile mostra il programma per la moltiplicazione, $\operatorname{mult} = \operatorname{Rec}(\operatorname{zero}, \operatorname{add} \circ (\operatorname{proj}^3_1, \operatorname{proj}^3_3))$, blocco per blocco. I programmi compilati sono lunghi. Ogni chiamata azzera un blocco di registri e ne copia gli argomenti, e le chiamate si annidano fino in fondo al termine. La tabella elenca, per cinque termini, le righe del programma con macro e le istruzioni e i registri dell'espansione. Elenca anche i passi della sua esecuzione sugli argomenti dati, e le chiamate dell'@alg:murec-eval sugli stessi argomenti.

::: figure fig:murec-compile {fig=f5-murec-compile width=1.0}
Il programma a registri compilato dal termine per $x \cdot y$. Il programma con macro ha sette righe; ogni riga si espande in un blocco di istruzioni semplici. La riga 1, $R_4 \leftarrow \operatorname{zero}(R_1)$, occupa le istruzioni da $1$ a $23$. La riga 3, la chiamata $R_4 \leftarrow G(R_1, R_3, R_4)$ del passo $G = \operatorname{add}(\operatorname{proj}^3_1, \operatorname{proj}^3_3)$, occupa le istruzioni da $25$ a $571$. Il test $\mathrm{dec}(2, 6)$ è l'istruzione $24$, il contatore è $572$, il salto indietro è $573$, la copia finale è da $574$ a $582$, e $\mathrm{halt}$ è $583$.
:::

| termine | argomenti | valore | righe | istruzioni | registri | passi | chiamate |
| --- | --- | --- | --- | --- | --- | --- | --- |
| $\operatorname{add}$ | $3, 2$ | $5$ | $7$ | $215$ | $28$ | $846$ | $8$ |
| $\operatorname{mult}$ | $3, 2$ | $6$ | $7$ | $583$ | $57$ | $2\,440$ | $21$ |
| $\operatorname{pred}$ | $3$ | $2$ | $4$ | $224$ | $29$ | $509$ | $8$ |
| $\dot -$ | $3, 2$ | $1$ | $7$ | $528$ | $53$ | $1\,591$ | $21$ |
| $\lfloor \sqrt{\cdot} \rfloor$ | $10$ | $3$ | $6$ | $2\,406$ | $175$ | $126\,673$ | $604$ |

Il programma per $\operatorname{add}$ ha $215$ istruzioni mentre il programma Add del Capitolo 1 ne ha $7$, e richiede $846$ passi mentre Add ne richiede $3 \cdot 3 + 3 \cdot 2 + 2 = 17$ su $3, 2$ (@prop:rgm-add). Un compilatore che segue il termine è facile da dimostrare corretto e costoso da eseguire. Il teorema ha bisogno solo che esista qualche programma.

::: check chk:murec-compile
1. Scrivi il programma con macro dell'@alg:murec-compile per $\operatorname{Mu}(\operatorname{proj}^2_2)$. Che cosa calcola?
2. Nel programma per $\operatorname{Rec}(f, g)$, perché il contatore $R_c$ parte da $0$ senza un $\mathrm{clear}$?
3. Perché la riga 1 del programma per $\operatorname{Mu}(f)$ non ha bisogno che $R_v$ sia $0$?
:::
