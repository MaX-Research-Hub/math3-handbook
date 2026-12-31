---
title: Ricerca delle rette
source: content/G7-algebraic-varieties/11-cubic-surfaces/09-cubs-computing.md
source_hash: "fccf5242"
translator: agent
reviewed_by: ""
---

## Rette su un campo finito

Sia $S = V(F)$ una superficie cubica liscia la cui equazione ha coefficienti in $\mathbb{F}_q$. Una retta generata da due punti di $\mathbb{F}_q$ è una *retta su $\mathbb{F}_q$*. Per il @thm:grsm-cells ci sono $(q^2 + 1)(q^2 + q + 1)$ rette così nello spazio, quindi per $q$ piccolo un programma può verificarle tutte.

::: algorithm alg:cubs-lines (Rette di una superficie cubica su $\mathbb{F}_q$)
*Input:* una forma $F$ di grado $3$ in quattro variabili su $\mathbb{F}_q$, con $q \ge 3$. *Output:* tutte le rette su $\mathbb{F}_q$ su cui $F$ vale $0$.

1. Per ogni scelta di due colonne di pivot, esamina le matrici a scalini ridotte con righe $u$ e $v$.
2. Calcola $F(u)$ e $F(su + v)$ per ogni $s \in \mathbb{F}_q$. Tieni la retta se tutti questi $q + 1$ valori sono $0$.
:::

Il test è corretto: sulla retta $F$ vale $0$ oppure è una forma di grado $3$ in due variabili, e una forma così ha al massimo $3 < q + 1$ zeri.

```go file=examples/G7/cubic/cubic.go region=lines
// Contains tells whether F is 0 on L. It looks at the points sU + V and U.
// These are at least four points if the field has three or more elements.
func (F Cubic) Contains(f Field, L Line) bool {
    if F.At(f, L.U) != 0 {
        return false
    }
    for s := range f.Q {
        v := L.V
        for i := range v {
            v[i] = f.Add[f.Mul[s][L.U[i]]][v[i]]
        }
        if F.At(f, v) != 0 {
            return false
        }
    }
    return true
}
```

| Superficie | Campo | Rette | Punti | Punti su tre rette su $\mathbb{F}_q$ |
| --- | --- | --- | --- | --- |
| Fermat | $\mathbb{F}_4$ | $27$ | $45$ | $45$ |
| Fermat | $\mathbb{F}_5$ | $3$ | $31$ | $0$ |
| Fermat | $\mathbb{F}_7$ | $27$ | $99$ | $18$ |
| Clebsch | $\mathbb{F}_7$ | $15$ | $85$ | $10$ |
| Clebsch | $\mathbb{F}_{11}$ | $27$ | $199$ | $10$ |
| Cayley | $\mathbb{F}_5$ | $9$ | $41$ | $4$ |
| Cayley | $\mathbb{F}_7$ | $9$ | $71$ | $4$ |

La tabella mostra come le rette dipendano dal campo. La superficie di Fermat richiede le radici cubiche di $1$. Stanno in $\mathbb{F}_4$ e $\mathbb{F}_7$, ma $\mathbb{F}_5$ contiene solo la radice $1$. La superficie di Clebsch richiede una radice di $\rho^2 + \rho = 1$. Sta in $\mathbb{F}_{11}$, dove $\rho = 3$, ma non in $\mathbb{F}_7$. Nelle righe con $27$ rette il numero di punti segue una regola.

::: proposition prop:cubs-points (Punti di una superficie con 27 rette sul campo) {lean="none: Mathlib has no lines over F_q on cubic surfaces and no count of the points of a blown-up plane, so this count has no statement there"}
Se tutte le $27$ rette di $S$ sono rette su $\mathbb{F}_q$, allora $S$ ha esattamente $q^2 + 7q + 1$ punti su $\mathbb{F}_q$.
:::

::: proof
Sia $l$ una delle rette. Ci sono $q + 1$ piani su $\mathbb{F}_q$ per $l$, e ogni punto fuori da $l$ appartiene a esattamente uno di questi. Un punto $p$ di $l$ sta sulla conica residua del piano $H$ esattamente quando $p$ è singolare sulla sezione per $H$, cioè per $H = \mathbb{T}_pS$. Quindi ogni punto di $S$ su $\mathbb{F}_q$ appartiene a esattamente una delle $q + 1$ coniche residue, e contiamo i punti delle coniche.

Per ipotesi i cinque piani tritangenti per $l$ e le loro rette sono definiti su $\mathbb{F}_q$. Ognuno di questi dà $2q + 1$ punti su due rette. Le altre $q - 4$ coniche sono irriducibili. Una conica così ha $q + 1$ punti. Per $q$ dispari questo segue dalla @prop:pvar-count-conic. Per $q$ pari usiamo il punto $N = [e : d : b]$ dalla dimostrazione del @lem:cubs-conic, dove le tre derivate valgono $0$. Non sta sulla conica. Su una retta per $N$ e un altro punto $[v]$ la forma $q_0$ della conica assume i valori $q_0(sN + tv) = s^2q_0(N) + t^2q_0(v)$. Ogni elemento di $\mathbb{F}_q$ ha esattamente una radice quadrata in $\mathbb{F}_q$, quindi c'è esattamente uno zero su ognuna delle $q + 1$ rette per $N$. La somma è
$$ 5(2q + 1) + (q - 4)(q + 1) = q^2 + 7q + 1 . $$ {#eq:cubs-points}
:::

La dimostrazione mostra anche che $q \ge 4$. Per $q = 4$ tutti i $45$ punti stanno sulle rette.

## Contare nella configurazione

::: algorithm alg:cubs-config (Numeri della configurazione)
*Input:* le $27$ classi dell'@eq:cubs-classes e i numeri $n$ e $d$. *Output:* il numero degli insiemi di $n$ rette tali che il prodotto di due qualsiasi sia $d$.

1. Se $n = 0$, restituisci $1$.
2. Per ogni retta $x$ dell'elenco, raccogli le rette successive $y$ con $x \cdot y = d$. Conta in questo modo gli insiemi di $n - 1$ rette in questo elenco più corto.
3. Restituisci la somma di questi numeri.
:::

```go file=examples/G7/cubic/config.go region=config
// Families counts the sets of n lines in which each two have the product d:
// triangles for n = 3 and d = 1, sixes for n = 6 and d = 0.
func Families(lines []Class, n, d int) int {
    if n == 0 {
        return 1
    }
    count := 0
    for i, x := range lines {
        var rest []Class
        for _, y := range lines[i+1:] {
            if Dot(x, y) == d {
                rest = append(rest, y)
            }
        }
        count += Families(rest, n-1, d)
    }
    return count
}
```

Per $n = 3$ e $d = 1$ il risultato è $45$, il numero dei piani tritangenti. Per $d = 0$ si ottengono $216$ coppie sghembe per $n = 2$ e $72$ sestuple per $n = 6$. Per $n = 7$ il risultato è $0$, quindi non ci sono sette rette a due a due sghembe. Il programma genera anche il gruppo del @thm:cubs-group a partire da tre permutazioni e trova $51840$ elementi.

::: check chk:cubs-computing
1. Perché il test con $q + 1$ punti fallisce per $q = 2$? Dai un esempio di forma.
2. La superficie di Fermat ha $27$ rette su $\mathbb{F}_{13}$. Quanti punti ha su $\mathbb{F}_{13}$?
3. La superficie di Clebsch ha $85$ punti su $\mathbb{F}_7$, ma la formula della @prop:cubs-points dà $99$. Perché non c'è contraddizione?
:::
