---
title: La forma di Newton e le differenze divise
source: content/C1-numerical-analysis/03-interpolation/03-itp-newton.md
source_hash: "398b77cd"
translator: agent
reviewed_by: ""
---

Una tabella di misurazioni cresce di un valore alla volta. Quando arriva un valore $f_{n + 1}$ in un nuovo nodo $x_{n + 1}$, l'interpolante $p_{n + 1}$ differisce da $p_n$ di un polinomio che si annulla in $x_0, \dots, x_n$, quindi
$$ p_{n + 1}(x) = p_n(x) + c \, (x - x_0) \cdots (x - x_n) $$
per un numero $c$. La forma di Newton costruisce $p_n$ a partire da queste correzioni, e i numeri $c$ sono le differenze divise.

## Differenze divise

::: definition def:itp-divided-difference (Differenza divisa)
Siano $x_0, \dots, x_k$ distinti e $f$ una funzione definita in essi. La **differenza divisa** $f[x_0, \dots, x_k]$ è il coefficiente di $x^{k}$ nel polinomio $p \in \mathcal{P}_k$ che interpola $f$ in $x_0, \dots, x_k$.
:::

::: lean def:itp-divided-difference
:::

Quindi $f[x_0] = f(x_0)$, e $f[x_0, x_1] = (f(x_1) - f(x_0))/(x_1 - x_0)$ è la pendenza della corda. L'interpolante non dipende dall'ordine dei nodi, quindi nemmeno $f[x_0, \dots, x_k]$.

::: proposition prop:itp-divided-symmetric (Simmetria e ricorrenza)
La differenza divisa $f[x_0, \dots, x_k]$ è una funzione simmetrica di $x_0, \dots, x_k$, e per $k \ge 1$
$$ f[x_0, \dots, x_k] = \frac{f[x_1, \dots, x_k] - f[x_0, \dots, x_{k - 1}]}{x_k - x_0} . $$ {#eq:itp-divided-rec}
:::

::: proof
La simmetria è già stata osservata. Sia $q_0$ l'interpolante di $f$ in $x_0, \dots, x_{k - 1}$ e $q_1$ in $x_1, \dots, x_k$, entrambi in $\mathcal{P}_{k - 1}$. Il polinomio
$$ q(x) = \frac{(x - x_0) q_1(x) - (x - x_k) q_0(x)}{x_k - x_0} $$
appartiene a $\mathcal{P}_k$. Assume il valore $f(x_0)$ in $x_0$ e $f(x_k)$ in $x_k$, e in $x_i$ con $0 < i < k$ dà $\bigl( (x_i - x_0) - (x_i - x_k) \bigr) f(x_i)/(x_k - x_0) = f(x_i)$. Quindi $q$ è l'interpolante in $x_0, \dots, x_k$, e il suo coefficiente di $x^k$ è il secondo membro dell'@eq:itp-divided-rec.
:::

::: lean prop:itp-divided-symmetric
:::

## La forma di Newton

::: proposition prop:itp-newton (Forma di Newton) {lean="none: Mathlib has Lagrange interpolation, but not divided differences"}
Il polinomio $p_n \in \mathcal{P}_n$ che interpola $f$ nei nodi distinti $x_0, \dots, x_n$ è
$$ p_n(x) = \sum_{k = 0}^{n} f[x_0, \dots, x_k] \prod_{i = 0}^{k - 1} (x - x_i) . $$ {#eq:itp-newton}
Questa espressione è la **forma di Newton** di $p_n$.
:::

::: proof
Per $k \ge 1$ la differenza $p_k - p_{k - 1}$ appartiene a $\mathcal{P}_k$ e si annulla in $x_0, \dots, x_{k - 1}$. Quindi è $c_k \prod_{i < k} (x - x_i)$, e confrontando i coefficienti di $x^{k}$ ottieni $c_k = f[x_0, \dots, x_k]$. Somma queste differenze a $p_0 = f(x_0)$.
:::

La ricorrenza @eq:itp-divided-rec riempie una tabella triangolare colonna per colonna, come nella @fig:itp-divided-table. Il suo bordo superiore dà i coefficienti dell'@eq:itp-newton.

::: example ex:itp-table (Una tabella delle differenze divise)
Per i nodi $0, 1, 3, 4$ e i valori $1, 3, 1, 5$ le prime differenze sono $2, -1, 4$. Quindi $f[0, 1, 3] = (-1 - 2)/3 = -1$, $f[1, 3, 4] = (4 + 1)/3 = 5/3$ e $f[0, 1, 3, 4] = (5/3 + 1)/4 = 2/3$. Così
$$ p(x) = 1 + 2x - x(x - 1) + \tfrac{2}{3} x(x - 1)(x - 3) , $$
e infatti $p(4) = 1 + 8 - 12 + 8 = 5$.
:::

::: figure fig:itp-divided-table {fig=c1-itp-divided-table width=0.9}
La tabella delle differenze divise dell'@ex:itp-table. Ogni numero si ottiene dai due alla sua sinistra con l'@eq:itp-divided-rec. Il bordo superiore $1, 2, -1, \frac{2}{3}$ (in grassetto) contiene i coefficienti della forma di Newton.
:::

Il programma tiene in memoria una sola colonna. Sovrascrive i $c_i$ dal basso verso l'alto, così $c_{i - 1}$ ha ancora il vecchio valore quando $c_i$ ne ha bisogno; la tabella costa $n(n + 1)/2$ divisioni. La forma di Newton viene poi valutata con moltiplicazioni annidate, come il metodo di Horner (@def:flp-horner) valuta la forma monomiale, con $n$ moltiplicazioni.

```go file=examples/C1/interp/interp.go region=divided
c := append([]float64(nil), f...)
n := len(x) - 1
for k := 1; k <= n; k++ { // column k of the table
    for i := n; i >= k; i-- {
        c[i] = (c[i] - c[i-1]) / (x[i] - x[i-k]) // f[x_(i-k), ..., x_i]
    }
}
return c
```

```go file=examples/C1/interp/interp.go region=newton-eval
n := len(c) - 1
p := c[n]
for k := n - 1; k >= 0; k-- {
    p = p*(t-x[k]) + c[k]
}
return p
```

Il test del pacchetto verifica che questo valore concordi con la formula baricentrica a circa $10^{-13}$ su 13 punti di Chebyshev. Un nuovo nodo aggiunge una nuova riga alla tabella, al costo di $O(n)$ operazioni.

## Differenze divise e derivate

::: theorem thm:itp-divided-mean (Differenze divise e derivate) {lean="none: Mathlib has no divided differences, and the proof needs Rolle's theorem n times"}
Sia $f \in C^{n}[a, b]$ e siano $x_0, \dots, x_n$ punti distinti di $[a, b]$. Esiste allora un $\xi$ compreso tra il nodo minore e il nodo maggiore tale che
$$ f[x_0, \dots, x_n] = \frac{f^{(n)}(\xi)}{n!} . $$
:::

::: proof
La funzione $g = f - p_n$ si annulla negli $n + 1$ nodi. Per il teorema di Rolle (@thm:rolle), $g'$ si annulla in $n$ punti, uno strettamente fra ciascuna coppia di nodi vicini. Applicando di nuovo il teorema di Rolle $n - 1$ volte si ottiene un $\xi$ con $g^{(n)}(\xi) = 0$. Poiché $p_n^{(n)}$ è la costante $n! \, f[x_0, \dots, x_n]$, la tesi segue.
:::

Per $n = 1$ è il teorema del valor medio. Un caso contrario mostra che $\xi$ dipende dai nodi: per $f(x) = x^3$ e i nodi $0, 1, 2$ si ha $f[0, 1] = 1$, $f[1, 2] = 7$ e $f[0, 1, 2] = 3$. Questo valore coincide con $f''(\xi)/2 = 3\xi$ per $\xi = 1$, ma non con $f''(0)/2 = 0$.

## Nodi confluenti

Sia $f \in C^{n}$. Per il @thm:itp-divided-mean, quando i nodi $x_0, \dots, x_k$ tendono tutti a un punto $z$, $f[x_0, \dots, x_k]$ tende a $f^{(k)}(z)/k!$. Definiamo quindi la differenza divisa con nodi ripetuti per continuità:
$$ f[\underbrace{z, \dots, z}_{k + 1}] = \frac{f^{(k)}(z)}{k!} , $$ {#eq:itp-confluent}
e usiamo l'@eq:itp-divided-rec ogni volta che il primo e l'ultimo nodo di un elemento della tabella sono diversi. In particolare $f[z, z] = f'(z)$. La @sec:itp-hermite usa queste differenze divise confluenti.

::: pitfall pit:itp-newton-order
I coefficienti della forma di Newton valgono per un ordine preciso dei nodi. Valuta l'@eq:itp-newton con i nodi nell'ordine della tabella. Con molti nodi l'ordine cambia anche gli errori di arrotondamento. Nodi equispaziati in ordine crescente danno coefficienti grandi; la formula baricentrica evita il problema.
:::

::: check chk:itp-newton
1. Calcola $f[1, 2, 4]$ per $f(x) = 1/x$.
2. Scrivi la forma di Newton per i nodi $0, 1, 2$ e i valori $1, 2, 5$.
3. Per $f \in \mathcal{P}_{n - 1}$, quanto vale $f[x_0, \dots, x_n]$?
:::
