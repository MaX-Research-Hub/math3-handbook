---
title: Una derivata senza un limite
source: content/G13-schemes/10-smooth-morphisms/01-smo-opening.md
source_hash: "1c6214f4"
translator: agent
reviewed_by: ""
---

## Un numero con quadrato nullo

Sia $A$ un anello. Nei numeri duali $A[\varepsilon]$ si ha $\varepsilon^2 = 0$ (@def:aff-thickening). Quindi $(a + \varepsilon)^m = a^m + ma^{m - 1}\varepsilon$, perché tutti gli altri termini del teorema binomiale contengono $\varepsilon^2$. Per un polinomio $f \in A[x]$ sia $f'$ il polinomio con $mx^{m - 1}$ al posto di ogni $x^m$. Sommando si ottiene
$$ f(a + b\varepsilon) = f(a) + f'(a)\,b\,\varepsilon \qquad (a, b \in A) . $$ {#eq:smo-dual}
Questa è la formula di Taylor, ed è esatta. Vale su ogni anello, anche dove $m = 0$ in $A$.

::: algorithm alg:smo-dual (La derivata con i numeri duali)
*Input:* un polinomio $f = c_0 + c_1x + \dots + c_dx^d$ su $\mathbb{Z}/m$, e $a \in \mathbb{Z}/m$. *Output:* $f(a)$ e $f'(a)$.

1. Poni $r = 0$ in $(\mathbb{Z}/m)[\varepsilon]$.
2. Per $i = d, d - 1, \dots, 0$ sostituisci $r$ con $r \cdot (a + \varepsilon) + c_i$.
3. Restituisci le due parti di $r = f(a) + f'(a)\varepsilon$.
:::

*Perché è corretto.* I passi 1 e 2 sono la regola di Horner per $f(a + \varepsilon)$, e l'@eq:smo-dual dà il risultato. Nel programma non compare alcuna formula per la derivata.

```go file=examples/G13/smooth/smooth.go region=dual
// Dual is the number A + B e over Z/m, where e^2 = 0.
type Dual struct{ A, B int }

// Taylor returns f(a + e) for f = c[0] + c[1] x + c[2] x^2 + ... over Z/m. The numbers a and c[i] lie between 0 and m-1.
func Taylor(c []int, a, m int) Dual {
    var r Dual
    for i := len(c) - 1; i >= 0; i-- {
        r = Dual{(r.A*a + c[i]) % m, (r.A + r.B*a) % m} // r (a + e) + c[i]
    }
    return r
}
```

Per il grafico nella @fig:smo-opening il programma restituisce $f(2 + \varepsilon) = 3 + 4\varepsilon$ su $\mathbb{F}_5$.

## Vettori tangenti di una curva

Sia $k$ un campo, $g \in k[x, y]$, e $(a, b)$ un punto con coordinate in $k$ sulla curva $g = 0$. Un morfismo da $\operatorname{Spec} k[\varepsilon]$ alla curva che parte da $(a, b)$ è una soluzione $(a + u\varepsilon, b + v\varepsilon)$ di $g = 0$. Per l'@eq:smo-dual, per ogni variabile questo significa
$$ \frac{\partial g}{\partial x}(a, b)\,u + \frac{\partial g}{\partial y}(a, b)\,v = 0 . $$ {#eq:smo-tangent}
Quindi i vettori tangenti in un punto formano uno spazio vettoriale, di dimensione $1$ o $2$. La dimensione è $2$ esattamente quando entrambe le derivate si annullano nel punto.

::: example ex:smo-tangent-line (Una curva con una retta tangente in ogni punto)
Sia $g = y^2 - x^3 + x$. Le derivate sono $1 - 3x^2$ e $2y$. Supponi che la caratteristica di $k$ sia diversa da $2$, e che entrambe si annullino in $(a, b)$. Allora $b = 0$, quindi $a \in \{0, 1, -1\}$. Ma $1 - 3a^2$ vale $1$ oppure $-2$ in quei punti, e non è $0$. Quindi la curva $y^2 = x^3 - x$ ha una retta tangente in ogni punto con coordinate in $k$.

In caratteristica $2$ le derivate sono $1 + x^2 = (1 + x)^2$ e $0$. Si annullano in $(1, 0)$, e questo punto sta sulla curva. Lì ogni vettore $(u, v)$ è un vettore tangente.
:::

Le coordinate sono numeri interi, quindi la curva vive su $\mathbb{Z}$, e abbiamo una curva per ogni primo. Il primo $2$ è diverso dagli altri. Il nostro obiettivo è un linguaggio in cui questo sia un enunciato su un unico morfismo $X \to \operatorname{Spec}\mathbb{Z}$. Per questo abbiamo bisogno delle derivate di una funzione prima di scegliere un punto.

::: check chk:smo-opening
1. Calcola $f(1 + \varepsilon)$ per $f = x^4 + x$ su $\mathbb{Z}/6$. Quanto vale $f'(1)$?
2. Sia $k$ di caratteristica $p$. Per quali $u$ si ha $(a + u\varepsilon)^p = a^p$?
3. Trova i vettori tangenti di $xy = 0$ in $(0, 0)$ e in $(1, 0)$.
4. I polinomi $x^5 - x$ e $0$ hanno gli stessi valori su $\mathbb{F}_5$. Hanno le stesse derivate?
:::
