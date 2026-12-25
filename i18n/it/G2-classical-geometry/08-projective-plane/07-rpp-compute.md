---
title: Piani proiettivi al computer
source: content/G2-classical-geometry/08-projective-plane/07-rpp-compute.md
source_hash: "864c42f6"
translator: agent
reviewed_by: ""
---

Il prodotto vettoriale rende facile programmare il piano proiettivo. Un punto e una retta sono entrambi un vettore di tre numeri, e una sola funzione calcola sia la congiungente di due punti sia l'intersezione di due rette. Il pacchetto `examples/G2/projective` fa questo su $\mathbb{F}_p$ per un primo $p$, dove ogni calcolo è esatto.

## Congiungente e intersezione

Un punto $[x : y : z]$ ha $p - 1$ vettori su $\mathbb{F}_p$. Per confrontare due punti, il programma scala ogni vettore in modo che la sua ultima coordinata non nulla sia $1$. Due vettori danno lo stesso punto esattamente quando si scalano nello stesso vettore.

::: algorithm alg:rpp-join-meet (Congiungente e intersezione)
1. dati due vettori $u$ e $v$, calcola $w = u \times v$ con ogni coordinata modulo $p$
2. se $w = 0$, segnala che $u$ e $v$ sono lo stesso punto, oppure la stessa retta
3. altrimenti scala $w$ in modo che la sua ultima coordinata non nulla sia $1$, e restituiscilo
:::

Per il @thm:rpp-join-meet il risultato è la retta per due punti, oppure il punto comune di due rette. La scala usa l'inverso modulo $p$, che il programma calcola con il piccolo teorema di Fermat come $a^{p-2}$.

```go file=examples/G2/projective/projective.go region=join-meet
// Cross returns the cross product of u and v modulo P. For two distinct points
// it is the line through them; for two distinct lines it is their common
// point. It is the zero vector exactly when u and v are the same point.
func (pl Plane) Cross(u, v Vec) Vec {
    return Vec{
        pl.mod(u[1]*v[2] - u[2]*v[1]),
        pl.mod(u[2]*v[0] - u[0]*v[2]),
        pl.mod(u[0]*v[1] - u[1]*v[0]),
    }
}

// Dot returns u . v modulo P. A point x lies on a line l when Dot(l, x) = 0.
func (pl Plane) Dot(u, v Vec) int {
    return pl.mod(u[0]*v[0] + u[1]*v[1] + u[2]*v[2])
}

// Normalize scales v so that its last nonzero coordinate is 1. Two vectors
// give the same point exactly when they normalize to the same vector.
func (pl Plane) Normalize(v Vec) Vec {
    for i := 2; i >= 0; i-- {
        if pl.mod(v[i]) != 0 {
            s := pl.inv(v[i])
            return Vec{pl.mod(v[0] * s), pl.mod(v[1] * s), pl.mod(v[2] * s)}
        }
    }
    return Vec{}
}
```

Tre punti sono allineati quando il prodotto scalare della congiungente di due di essi con il terzo è $0$. Questo è il test del determinante del @thm:rpp-collinear-det.

## I punti di $\mathbf{P}^2(\mathbb{F}_p)$

Ogni punto ha esattamente un vettore normalizzato. Se $z \ne 0$ è $(x, y, 1)$. Se $z = 0$ e $y \ne 0$ è $(x, 1, 0)$. Altrimenti è $(1, 0, 0)$.

::: algorithm alg:rpp-enumerate (Punti e rette del piano su un campo primo)
1. elenca $(x, y, 1)$ per tutti gli $x, y$ in $\mathbb{F}_p$: i $p^2$ punti della carta $z \ne 0$
2. elenca $(x, 1, 0)$ per tutti gli $x$: i $p$ punti all'infinito diversi da $[1 : 0 : 0]$
3. elenca $(1, 0, 0)$
4. usa la stessa lista per le rette, e trova i punti su una retta $l$ come i punti $x$ con $l \cdot x = 0$
:::

La lista ha $p^2 + p + 1$ voci, come vuole il @thm:rpp-counts. Le funzioni `Points`, `Lines` e `LineOf` del pacchetto seguono questi passi. Le rette non richiedono una lista a parte, poiché per la @sec:rpp-duality una retta ha coordinate dello stesso tipo di un punto.

## Verifica dei teoremi

Una configurazione di Pappo è formata da due rette $\ell$ e $m$, tre punti di $\ell$ e tre punti di $m$, nessuno dei quali è il punto comune. Il programma calcola i tre punti $C_{ij}$ con quattro prodotti vettoriali ciascuno, e li verifica con il determinante.

```go file=examples/G2/projective/projective.go region=pappus
// Pappus checks Pappus's theorem for the points a1, a2, a3 on one line and
// b1, b2, b3 on another, all six different from the common point. It
// returns true when the three cross points ai bj . aj bi are collinear.
func (pl Plane) Pappus(a, b [3]Vec) bool {
    x := func(i, j int) Vec {
        return pl.Cross(pl.Cross(a[i], b[j]), pl.Cross(a[j], b[i]))
    }
    return pl.Collinear(x(0, 1), x(0, 2), x(1, 2))
}
```

Il test esamina tutte le coppie di rette di $\mathbf{P}^2(\mathbb{F}_3)$ e $\mathbf{P}^2(\mathbb{F}_5)$, con tutte le terne ordinate di punti su ciascuna. Sono $2808$ configurazioni su $\mathbb{F}_3$ e $1674000$ su $\mathbb{F}_5$. Su $\mathbb{F}_7$ si prendono le rette $z = 0$ e $y = 0$, con $44100$ configurazioni. Il teorema di Pappo vale in ogni caso. Un secondo test verifica il teorema di Desargues per tutte le coppie di triangoli in prospettiva dal punto $[0 : 0 : 1]$: $2160$ su $\mathbb{F}_3$ e $612000$ su $\mathbb{F}_5$.

Queste verifiche non dimostrano nulla di nuovo, poiché il @thm:rpp-desargues e il @thm:rpp-pappus coprono tutti i campi. Verificano il programma.

::: check chk:rpp-compute
1. Scala il vettore $(2, 4, 3)$ di $\mathbb{F}_5^3$ in modo che la sua ultima coordinata non nulla sia $1$.
2. Su $\mathbb{F}_5$, trova la retta per i punti $(1, 2, 1)$ e $(3, 0, 1)$ con l'@alg:rpp-join-meet.
3. Quante configurazioni di Pappo dà una coppia di rette di $\mathbf{P}^2(\mathbb{F}_5)$?
:::
