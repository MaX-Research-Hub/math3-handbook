---
title: Calcolo dei valori critici
source: content/G9-differential-topology/01-sard-theorem/08-msrd-computing.md
source_hash: "c32d8bfd"
translator: agent
reviewed_by: ""
---

::: algorithm alg:msrd-cantor-map (La funzione che sale su un insieme di Cantor)
*Input:* $x \in [0, 1]$ e una profondità $D \geq 3$.

*Output:* $g(x)$ con un errore al più $3^{-D}$, e $g'(x)$ con un errore al più $2s_D$.

1. Parti con $I = [0, 1]$ per $C$ e $J = [0, 1]$ per $K$.
2. Per $n = 0, \dots, D - 1$ trova la lacuna di $I$. Se $x$ sta nella lacuna, sia $t \in (0, 1)$ la sua posizione lì dentro e $c$ il primo punto di $J$. Restituisci $c + 3^{-n-1}(1 + h(t))$ e $s_n h'(t)$. Se $x$ sta da un lato della lacuna, sostituisci $I$ e $J$ con le loro parti da quel lato.
3. Restituisci il primo punto di $J$, e $0$ come derivata.
:::

*Perché è corretto.* In ogni passo $g$ manda $I$ su $J$. Dopo $D$ passi $J$ ha lunghezza $3^{-D}$, e $g' \leq 2s_D$ su $I$ perché le pendenze non aumentano dal passo $3$ in poi.

Nel programma `a` e `c` sono i primi punti di $I$ e $J$, e `k` è la lunghezza di $J$. La funzione `step` restituisce $h(t)$ e $h'(t)$.

```go file=examples/G9/sard/cantor.go region=cantor
// Climb returns g(x) and g'(x) for 0 <= x <= 1. The error of g is at most 3^-depth.
func Climb(x float64, depth int) (g, slope float64) {
    a, c, k := 0.0, 0.0, 1.0 // at step n we have k = 3^-n
    for n := range depth {
        size := math.Ldexp(1, -n) / float64(n+1)
        child := math.Ldexp(1, -n-1) / float64(n+2)
        gap := size - 2*child
        t := (x - a - child) / gap
        switch {
        case t <= 0:
        case t < 1:
            h, dh := step(t)
            return c + k/3*(1+h), k / 3 / gap * dh
        default:
            a, c = a+child+gap, c+2*k/3
        }
        k /= 3
    }
    return c, 0
}
```

Il pacchetto `examples/G9/sard` contiene questo algoritmo e quello successivo. Con numeri razionali trova che $g$ manda tutti i $2048$ estremi degli intervalli del passo $10$ di $C$ in quelli di $K$.

Ora sia $f$ un polinomio trigonometrico con periodo $2\pi$ in $x$ e $y$, cioè una funzione sul toro.

::: algorithm alg:msrd-critical-values (Punti critici da molti punti di partenza)
*Input:* un polinomio trigonometrico $f$ e un numero $s$.

*Output:* un elenco di punti critici di $f$ con i rispettivi valori.

1. Da ogni punto di una griglia di $s \times s$ punti esegui il metodo di Newton per l'equazione $df = 0$.
2. Se arrivi a un punto con $|df| < 10^{-11}$, aggiungi questo punto all'elenco, se non c'è già.
3. Somma $1$ per ogni punto critico dove il determinante delle derivate seconde è positivo, e $-1$ dove è negativo.
:::

*Che cosa dimostra.* All'elenco può mancare un punto critico. Sul toro la somma del passo 3 su tutti i punti critici è $0$ se sono non degeneri, per il teorema di Poincaré-Hopf (Capitolo 4). Quindi un'altra somma mostra che manca un punto.

Per l'altezza $(2 + \cos y)\cos x$ sul toro con i raggi $2$ e $1$, il programma trova quattro punti con i valori $-3, -1, 1, 3$. Sono i punti con $x, y \in \{0, \pi\}$.

Una griglia può anche dare un insieme che contiene tutti i valori critici. Sia $B$ un limite per la norma della derivata seconda di $f$. Sia $h = \sqrt{2} \, \pi/s$, così che ogni punto del toro abbia un punto della griglia entro la distanza $h$. Se $p$ è critico e $z$ è un punto della griglia vicino a esso, allora
$$ |df_z| \leq Bh , \qquad |f(z) - f(p)| \leq \tfrac12 Bh^2 . $$ {#eq:msrd-blind}
Segna i punti della griglia con $|df_z| \leq Bh$. Tutti i valori critici stanno nell'unione $E_s$ degli intervalli di lunghezza $Bh^2$ attorno ai valori $f(z)$ nei punti segnati. Per l'altezza prendiamo $B = 4$:

| $s$ | $25$ | $50$ | $100$ | $200$ |
| --- | --- | --- | --- | --- |
| punti segnati | $79$ | $60$ | $60$ | $60$ |
| lunghezza di $E_s$ | $1.678$ | $0.315$ | $0.0789$ | $0.0197$ |

La lunghezza tende a $0$ per ogni $f$? Sia $V_\eta$ l'insieme di tutti i numeri $f(z) + t$ con $|df_z| \leq \eta$ e $|t| \leq \eta$. È compatto, e $E_s \subseteq V_\eta$ per $s$ abbastanza grande. L'intersezione di tutti i $V_\eta$ è l'insieme dei valori critici. Quindi la lunghezza di $V_\eta$ tende alla lunghezza di quest'insieme, e questa è $0$ per il @thm:msrd-morse-sard.

::: check chk:msrd-computing
1. Usa l'@alg:msrd-cantor-map a mano per $x = \frac12$. Quale valore e quale derivata ottieni?
2. Dimostra le due stime nell'@eq:msrd-blind.
3. Supponi che tutti i punti critici di $f$ siano non degeneri. Dimostra che la lunghezza di $E_s$ è al più una costante per $1/s^2$.
:::
