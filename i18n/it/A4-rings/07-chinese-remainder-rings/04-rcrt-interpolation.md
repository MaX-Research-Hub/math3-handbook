---
title: Interpolazione
source: content/A4-rings/07-chinese-remainder-rings/04-rcrt-interpolation.md
source_hash: "e03e2f0e"
translator: agent
reviewed_by: ""
---

Nei volumi scolastici si trova un polinomio per punti assegnati (S17), e A2, Capitolo 3 costruisce la base di Lagrange (@def:dual-lagrange-basis). Questa sezione mostra che l'interpolazione è il teorema cinese dei resti nell'anello $F[x]$. Il resto di $f$ modulo $x - a$ è il valore $f(a)$, quindi un sistema di resti è un elenco di valori. Gli ideali $(x - a)^m$ danno di più: fissano anche i valori delle derivate.

## Interpolazione di Lagrange

Sia $F$ un campo e siano $a_0, a_1, \dots, a_n$ elementi distinti di $F$. Gli ideali $(x - a_i)$ sono coprimi a due a due per l'@ex:rcrt-coprime-poly, e il loro prodotto è $(m)$ con
$$ m = (x - a_0)(x - a_1) \cdots (x - a_n) . $$
Per la @prop:pring-factor-theorem, la valutazione in $a_i$ dà $F[x]/(x - a_i) \cong F$, e la classe di $f$ va in $f(a_i)$. Quindi il @thm:rcrt-crt dà un isomorfismo
$$ F[x]/(m) \;\cong\; F^{n+1}, \qquad f \mapsto (f(a_0), f(a_1), \dots, f(a_n)) . $$ {#eq:rcrt-values}
La divisione per $m$ (@thm:pring-division) dà a ogni classe modulo $m$ esattamente un rappresentante che è $0$ o ha grado al più $n$. Insieme, questi due fatti danno il teorema.

::: theorem thm:rcrt-interpolation (Interpolazione)
Sia $F$ un campo, siano $a_0, \dots, a_n$ elementi distinti di $F$ e siano $b_0, \dots, b_n$ elementi qualsiasi di $F$. Esiste esattamente un polinomio $f$ in $F[x]$ che è $0$ o ha grado al più $n$, con $f(a_i) = b_i$ per ogni $i$. È
$$ f = \sum_{i=0}^{n} b_i \, l_i, \qquad l_i = \prod_{j \neq i} \frac{x - a_j}{a_i - a_j} . $$
:::

::: proof
Per l'@eq:rcrt-values esiste una classe modulo $m$ i cui valori sono $b_0, \dots, b_n$, e una sola. Il suo resto nella divisione per $m$ è l'unico $f$ di grado al più $n$ nella classe. Due polinomi di grado al più $n$ con gli stessi valori appartengono alla stessa classe, poiché la loro differenza ha le $n + 1$ radici $a_i$ e quindi è un multiplo di $m$ (@thm:pring-roots). Il suo grado è al più $n$, quindi è $0$.

Per la formula, seguiamo la dimostrazione del @thm:rcrt-crt. L'elemento $e_i$ deve stare nel prodotto degli ideali $(x - a_j)$ per $j \neq i$, e deve essere $1$ modulo $x - a_i$. Il polinomio $l_i$ è un multiplo di ogni $x - a_j$ con $j \neq i$, e $l_i(a_i) = 1$. Quindi $e_i = l_i$ va bene, e $f = \sum b_i l_i$ ha i valori $b_i$. Ogni $l_i$ ha grado $n$, quindi $f$ è $0$ o ha grado al più $n$.
:::

::: lean thm:rcrt-interpolation
:::

Gli $l_i$ sono la base di Lagrange di A2, e il teorema è la @prop:dual-lagrange. Le equazioni @eq:rcrt-idempotents diventano le identità
$$ l_i \, l_j \equiv 0 \ (i \neq j), \qquad l_i^2 \equiv l_i, \qquad l_0 + l_1 + \dots + l_n \equiv 1 \pmod m . $$
L'ultima è un'equazione di polinomi, non solo una congruenza. Entrambi i membri hanno grado al più $n$ e gli stessi valori negli $n + 1$ nodi.

::: example ex:rcrt-three-points (Tre punti)
Trova il polinomio $f$ in $\mathbb{Q}[x]$ di grado al più $2$ con $f(0) = 1$, $f(1) = 3$ e $f(3) = 2$. La base di Lagrange per i nodi $0$, $1$, $3$ è
$$ l_0 = \frac{(x - 1)(x - 3)}{3}, \qquad l_1 = -\frac{x(x - 3)}{2}, \qquad l_2 = \frac{x(x - 1)}{6} . $$
Quindi
$$ f = l_0 + 3 l_1 + 2 l_2 = \frac{-5x^2 + 17x + 6}{6} . $$
Verifica: $f(1) = 18/6 = 3$ e $f(3) = 12/6 = 2$.
:::

La @fig:rcrt-interpolation disegna i tre polinomi di base e la loro combinazione.

::: figure fig:rcrt-interpolation {fig=a4-rcrt-interpolation width=0.95}
(a) I polinomi di base di Lagrange $l_0$, $l_1$ e $l_2$ per i nodi $0$, $1$ e $3$. Ognuno ha valore $1$ nel proprio nodo, indicato con un punto, e valore $0$ negli altri due nodi. (b) Il polinomio $f = l_0 + 3 l_1 + 2 l_2$ per i punti $(0, 1)$, $(1, 3)$ e $(3, 2)$.
:::

Sul campo finito $\mathbb{F}_p$ lo stesso metodo funziona per al più $p$ nodi, poiché i nodi devono essere elementi distinti di $\mathbb{F}_p$. Su un anello che non è un campo può fallire. In $\mathbb{Z}[x]$ gli ideali $(x)$ e $(x - 2)$ non sono coprimi (@ex:rcrt-coprime-poly), e infatti il polinomio con $f(0) = 0$ e $f(2) = 1$ è $x/2$, che non sta in $\mathbb{Z}[x]$.

::: algorithm alg:rcrt-polynomials (Interpolazione su un campo primo)
1. $m \gets (x - a_0)(x - a_1) \cdots (x - a_n)$, $f \gets 0$
2. per $i = 0, \dots, n$
3. | $m_i \gets m / (x - a_i)$, con la divisione con resto
4. | $v \gets m_i(a_i)$; se $v = 0$, fermati: due nodi sono uguali
5. | $e_i \gets v^{-1} m_i$
6. | $f \gets f + b_i e_i$
7. restituisci $f$
:::

Il passo 3 sostituisce il prodotto $\prod_{j \neq i}(x - a_j)$ con una divisione, e il passo 5 lo scala in modo che il suo valore in $a_i$ sia $1$. Il pacchetto `crt` usa il pacchetto `fpoly` del Capitolo 2 per i polinomi su $\mathbb{F}_p$:

```go file=examples/A4/crt/crt.go region=polynomials
m := fpoly.New(p, 1) // m = (x - a_0)(x - a_1) ... (x - a_n)
for _, a := range xs {
    m = m.Mul(fpoly.New(p, -a, 1))
}
f := fpoly.Zero(p)
for i, a := range xs {
    mi, r := m.DivMod(fpoly.New(p, -a, 1)) // m_i = m / (x - a_i)
    if !r.IsZero() {
        panic("crt: impossible remainder")
    }
    v := mi.Eval(a) // m_i(a_i), not 0 when the nodes are distinct
    if v == 0 {
        panic("crt: two nodes are equal modulo p")
    }
    e := mi.Scale(fpoly.InvMod(v, p)) // e_i(a_i) = 1, e_i(a_j) = 0
    f = f.Add(e.Scale(ys[i]))
}
return f
```

## Interpolazione di Hermite

Ora sostituiamo $x - a$ con una potenza $(x - a)^m$. Scriviamo $f$ in potenze di $x - a$, ponendo $x = (x - a) + a$ e sviluppando:
$$ f = c_0 + c_1 (x - a) + c_2 (x - a)^2 + \cdots . $$
Allora $f \bmod (x - a)^m$ è $c_0 + c_1(x - a) + \dots + c_{m-1}(x - a)^{m-1}$. Per $F = \mathbb{Q}$, $\mathbb{R}$ o $\mathbb{C}$, deriviamo $j$ volte e poniamo $x = a$ per ottenere $f^{(j)}(a) = j! \, c_j$. Quindi la classe di $f$ modulo $(x - a)^m$ è fissata dai valori $f(a), f'(a), \dots, f^{(m-1)}(a)$, e questi valori possono essere qualsiasi.

::: corollary cor:rcrt-hermite (Interpolazione di Hermite)
Sia $F$ uguale a $\mathbb{Q}$, $\mathbb{R}$ o $\mathbb{C}$. Siano $a_1, \dots, a_k$ elementi distinti di $F$, e siano $m_1, \dots, m_k \geq 1$ con $N = m_1 + \dots + m_k$. Per valori qualsiasi $b_{ij}$ in $F$ esiste esattamente un polinomio $f$ che è $0$ o ha grado minore di $N$, con
$$ f^{(j)}(a_i) = b_{ij} \qquad \text{per } 1 \leq i \leq k \text{ e } 0 \leq j < m_i . $$
:::

::: proof
Gli ideali $(x - a_i)$ sono coprimi a due a due, quindi gli ideali $(x - a_i)^{m_i}$ sono coprimi a due a due per il @lem:rcrt-coprime-product. Il loro prodotto è $(h)$ con $h = \prod (x - a_i)^{m_i}$, di grado $N$. Per il @thm:rcrt-crt,
$$ F[x]/(h) \cong F[x]/(x - a_1)^{m_1} \times \dots \times F[x]/(x - a_k)^{m_k} . $$
Per l'osservazione che precede il corollario, i valori $b_{ij}$ fissano una classe in ogni fattore. Quindi fissano una classe modulo $h$, e il suo resto nella divisione per $h$ è l'unico $f$ di grado minore di $N$.
:::

Per un punto il corollario è la formula di Taylor per i polinomi. Per $m_i = 1$ è il @thm:rcrt-interpolation.

::: example ex:rcrt-hermite (Valori e pendenze in due punti)
Trova il polinomio $f$ di grado al più $3$ con $f(0) = 0$, $f'(0) = 1$, $f(1) = 1$ e $f'(1) = 0$. Le prime due condizioni dicono $f \equiv x \pmod{x^2}$, quindi $f = x + x^2 (c + dx)$. Allora $f(1) = 1 + c + d = 1$ e $f'(1) = 1 + 2(c + d) + d = 0$. Quindi $d = -1$, $c = 1$, e
$$ f = x + x^2 - x^3 . $$
La @fig:rcrt-hermite mostra il grafico con le sue due rette tangenti.
:::

::: figure fig:rcrt-hermite {fig=a4-rcrt-hermite width=0.7}
Il polinomio di terzo grado $f = x + x^2 - x^3$ con $f(0) = 0$ e $f'(0) = 1$, e con $f(1) = 1$ e $f'(1) = 0$. Le linee brevi sono le tangenti in $0$ e in $1$, con pendenze $1$ e $0$.
:::

::: check chk:rcrt-interpolation
1. Trova il polinomio $f$ in $\mathbb{Q}[x]$ di grado al più $2$ con $f(-1) = 4$, $f(0) = 1$ e $f(1) = 0$.
2. Trova il polinomio $f$ di grado al più $2$ su $\mathbb{F}_5$ con $f(1) = 1$, $f(2) = 0$ e $f(3) = 0$.
3. Trova il polinomio $f$ di grado al più $2$ con $f(0) = 1$, $f'(0) = 2$ e $f(1) = 0$.
:::
