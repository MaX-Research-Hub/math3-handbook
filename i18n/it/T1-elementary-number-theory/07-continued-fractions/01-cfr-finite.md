---
title: L'algoritmo di Euclide come frazione continua
source: content/T1-elementary-number-theory/07-continued-fractions/01-cfr-finite.md
source_hash: "2b7df4a6"
translator: agent
reviewed_by: ""
---

L'algoritmo di Euclide su 67 e 29 funziona così:
$$
\begin{aligned} 67 &= 2 \cdot 29 + 9, & 29 &= 3 \cdot 9 + 2, & 9 &= 4 \cdot 2 + 1, & 2 &= 2 \cdot 1 + 0 . \end{aligned}
$$
Ogni passaggio dà $\frac{a}{b} = q + \frac{r}{b} = q + 1 \big/ \frac{b}{r}$. Quindi $\frac{67}{29} = 2 + 1 \big/ \frac{29}{9}$, poi $\frac{29}{9} = 3 + 1 \big/ \frac{9}{2}$, poi $\frac{9}{2} = 4 + \frac{1}{2}$. Mettendo insieme, si ottiene lo sviluppo all'inizio del capitolo.

::: definition def:cfr-continued-fraction (Frazione continua)
Sia $a_0$ un numero reale e siano $a_1, \dots, a_n$ numeri reali con $a_i \geq 1$. Il valore della **frazione continua** $[a_0; a_1, \dots, a_n]$ è definito per ricorsione su $n$:
$$
[a_0] = a_0, \qquad [a_0; a_1, \dots, a_n] = a_0 + \frac{1}{[a_1; a_2, \dots, a_n]} .
$$
È una frazione continua semplice se tutti gli $a_i$ sono interi.
:::

La ricorsione dà anche $[a_0; a_1, \dots, a_n] = [a_0; \dots, a_{n-2}, a_{n-1} + 1/a_n]$, per induzione su $n$. Quindi $67/29 = [2; 3, 4, 2]$. Una frazione continua finita a termini interi è un numero razionale. Viceversa, ogni numero reale ha uno sviluppo, che si ottiene prendendo la parte intera e capovolgendo il resto.

::: definition def:cfr-partial-quotient (Quozienti parziali)
Sia $x$ un numero reale. Poni $x_0 = x$. Per $k \geq 0$, sia $a_k = \lfloor x_k \rfloor$ e, se $x_k \neq a_k$, sia $x_{k+1} = 1/(x_k - a_k)$. Gli interi $a_k$ sono i **quozienti parziali** di $x$, e i numeri $x_k$ sono i suoi quozienti completi. Se qualche $x_n$ è intero, il processo si ferma lì.
:::

Poiché $0 < x_k - a_k < 1$, si ha $x_{k+1} > 1$, quindi $a_k \geq 1$ per $k \geq 1$. La definizione dà $x_k = a_k + 1/x_{k+1}$, quindi
$$
x = [a_0; a_1, \dots, a_{k-1}, x_k]
$$
per ogni $k$ per cui $x_k$ è definito. Per un razionale $x = a/b$ con $b > 0$, i passaggi sono quelli dell'algoritmo di Euclide. La parte intera di $a/b$ è il quoziente $q$ della divisione $a = qb + r$, e $1/(a/b - q) = b/r$.

::: algorithm alg:cfr-expand (Lo sviluppo di un numero razionale)
1. dati gli interi $a$ e $b > 0$
2. finché $b \neq 0$
3. | sia $q = \lfloor a/b \rfloor$ e $r = a - qb$
4. | restituisci $q$
5. | sostituisci $(a, b)$ con $(b, r)$
:::

Prendere la parte intera, cioè arrotondare per difetto, è importante per i numeri negativi: $-7/3 = -3 + 2/3$, quindi $-7/3 = [-3; 1, 2]$. Il pacchetto Go `contfrac` segue l'algoritmo. Go arrotonda la divisione tra interi verso zero, quindi il codice corregge il quoziente quando $a$ è negativo.

```go file=examples/T1/contfrac/contfrac.go region=expand
// Expand returns the partial quotients of a/b for b > 0, by Euclid's
// algorithm. The last partial quotient is at least 2 unless a/b is an integer.
func Expand(a, b int64) []int64 {
    var out []int64
    for b != 0 {
        q := a / b
        if a%b != 0 && a < 0 {
            q-- // Go rounds toward zero; we want the floor
        }
        out = append(out, q)
        a, b = b, a-q*b
    }
    return out
}
```

::: proposition prop:cfr-rational-finite (Gli sviluppi finiti sono i razionali)
Lo sviluppo di un numero reale $x$ si ferma se e solo se $x$ è razionale. Un numero razionale ha esattamente due sviluppi come frazione continua semplice finita. Lo sviluppo della @def:cfr-partial-quotient termina con $a_n \geq 2$ oppure ha $n = 0$, e l'altro è $[a_0; a_1, \dots, a_n - 1, 1]$.
:::

::: proof
Se $x = a/b$ è razionale, i passaggi sono quelli dell'algoritmo di Euclide su $a$ e $b$, e i resti decrescono, quindi raggiungono 0. Se $x$ è irrazionale, allora ogni $x_k$ è irrazionale, poiché $x_k = a_k + 1/x_{k+1}$. Quindi nessun $x_k$ è intero e lo sviluppo non si ferma mai. Se si ferma a $x_n = a_n$ con $n \geq 1$, allora $a_n = x_n > 1$, quindi $a_n \geq 2$. L'identità $a_n = (a_n - 1) + 1/1$ dà il secondo sviluppo.

Per l'unicità, sia $x = [b_0; b_1, \dots, b_m]$ con interi $b_i$, $b_i \geq 1$ per $i \geq 1$, e $b_m \geq 2$ se $m \geq 1$. Allora $y = [b_1; \dots, b_m] > 1$, per induzione su $m$. Quindi $x = b_0 + 1/y$ con $0 < 1/y < 1$, e $b_0 = \lfloor x \rfloor = a_0$ e $y = x_1$. Per induzione su $m$, $(b_1, \dots, b_m) = (a_1, \dots, a_n)$. Uno sviluppo che termina con 1 diventa uno che termina con un numero $\geq 2$ quando si fondono gli ultimi due termini, quindi non ce ne sono altri.
:::

::: check chk:cfr-finite
1. Sviluppa $43/19$ e $19/43$ come frazioni continue. In che cosa sono diversi i due sviluppi?
2. Calcola il valore di $[1; 2, 3, 4]$.
3. Scrivi tutti e due gli sviluppi finiti di $5/3$.
:::
