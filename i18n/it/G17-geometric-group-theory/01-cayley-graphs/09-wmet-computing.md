---
title: Calcolo delle palle
source: content/G17-geometric-group-theory/01-cayley-graphs/09-wmet-computing.md
source_hash: "360529ae"
translator: agent
reviewed_by: ""
---

Un calcolatore può elencare una palla se sa decidere quando due parole rappresentano lo stesso elemento. Conserviamo quindi ogni elemento in una forma normale, per i gruppi della @sec:wmet-gallery un breve elenco di interi.

::: algorithm alg:wmet-ball (La palla di raggio n)
In ingresso: un insieme finito $S$ di generatori, una forma normale per gli elementi, un programma per i prodotti $g s^{\pm 1}$ e $n$. In uscita: la lunghezza di ogni elemento di $B(n)$.

1. Assegna a $1$ la lunghezza $0$. Sia $S_0$ l'elenco che contiene solo $1$.
2. Per $k = 1, \dots, n$ inizia un elenco vuoto $S_k$. Per ogni $g$ in $S_{k-1}$ e ogni $s \in S$ calcola $h = gs$ e $h = gs^{-1}$. Se $h$ non ha ancora una lunghezza, assegnale la lunghezza $k$ e inseriscilo in $S_k$.
:::

Questa è una visita in ampiezza nel grafo di Cayley. Ogni elemento di lunghezza $k$ è $gs^{\pm 1}$ per qualche $g$ di lunghezza $k - 1$, quindi per induzione $S_k$ è la sfera di raggio $k$. Il numero di prodotti è al più $2|S| \, b(n - 1)$.

```go file=examples/G17/cayley/cayley.go region=ball
// Ball restituisce la lunghezza di ogni elemento di lunghezza al più n. Gli
// elementi sono forme normali, quindi elementi uguali sono valori uguali. La
// lista gens contiene i generatori e i loro inversi.
func Ball[E comparable](one E, gens []E, mul func(g, s E) E, n int) map[E]int {
    length := map[E]int{one: 0}
    sphere := []E{one}
    for k := 1; k <= n; k++ {
        var next []E
        for _, g := range sphere {
            for _, s := range gens {
                h := mul(g, s)
                if _, seen := length[h]; !seen {
                    length[h] = k
                    next = append(next, h)
                }
            }
        }
        sphere = next
    }
    return length
}
```

Per il gruppo di Heisenberg la forma normale è $(p, q, r)$. Per $BS(1, 2)$ è $(k, d)$, e il programma scrive $d = m/2^j$ con $j$ il più piccolo possibile. Per il gruppo del lampionaio è l'insieme $A$, conservato nei bit di una parola, insieme alla posizione $p$. La tabella mostra $b(n)$ per i generatori della @sec:wmet-gallery.

| $n$ | 0 | 1 | 2 | 3 | 4 | 5 | 6 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| $\mathbb{Z}^2$ | 1 | 5 | 13 | 25 | 41 | 61 | 85 |
| $F_2$ | 1 | 5 | 17 | 53 | 161 | 485 | 1457 |
| $H(\mathbb{Z})$ | 1 | 5 | 17 | 53 | 135 | 299 | 593 |
| $L_2$ | 1 | 4 | 10 | 22 | 44 | 84 | 155 |
| $BS(1, 2)$ | 1 | 5 | 17 | 43 | 93 | 191 | 375 |

Fino a $n = 3$ le palle di $H(\mathbb{Z})$ e $F_2$ hanno la stessa dimensione. Quindi nessuna parola ridotta di lunghezza da $1$ a $6$ è uguale a $1$ in $H(\mathbb{Z})$. La parola $yxyx^{-1}y^{-1}xy^{-1}x^{-1}$ con $8$ lettere è la forma ridotta di $[y, [x, y]]$, quindi è uguale a $1$. A $n = 4$ le palle differiscono.

Un elemento di $L_2$ con $20$ lampade accese è troppo lontano per una ricerca, ma la @prop:wmet-lamplighter-length ne dà la lunghezza subito. Il file `examples/G17/cayley/lamp.go` contiene questa formula, e il suo test la confronta con la ricerca per tutti gli elementi di lunghezza al più $11$.

::: algorithm alg:wmet-lamplighter (Lunghezza nel gruppo del lampionaio)
In ingresso: un insieme finito $A$ di lampade accese e la posizione $p$ dell'uomo. In uscita: $|(A, p)|$.

1. Calcola $l = \min(A \cup \{ 0, p \})$ e $r = \max(A \cup \{ 0, p \})$.
2. Restituisci $|A| + (r - l) + \min(r - l - p, \ r - l + p)$.
:::

::: check chk:wmet-computing
1. Quanti prodotti calcola l'@alg:wmet-ball per $F_2$ con $n = 3$?
2. Perché non basta conservare le parole al posto delle forme normali?
3. Usa l'@alg:wmet-lamplighter per $A = \{ -1, 0, 5 \}$ e $p = -2$.
:::
