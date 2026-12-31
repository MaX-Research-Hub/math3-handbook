---
title: Quattro quadrati
source: content/T1-elementary-number-theory/06-sums-of-squares/05-sqs-four.md
source_hash: "3d868fe6"
translator: agent
reviewed_by: ""
---

Il numero 7 non è una somma di tre quadrati: i quadrati minori di 7 sono 0, 1 e 4, e nessuna terna ha somma 7. Ma $7 = 2^2 + 1^2 + 1^2 + 1^2$. Bachet congetturò nel 1621 che ogni intero positivo è una somma di quattro quadrati, e Fermat affermò di avere una dimostrazione che non pubblicò mai [@weil1984]. Lagrange diede la prima dimostrazione nel 1770 [@lagrange1770].

## L'identità di Eulero

Come per due quadrati, il primo passo è un'identità. Eulero la trovò nel 1748, nei suoi lavori sul problema [@weil1984].

::: proposition prop:sqs-euler-identity (Identità di Eulero sui quattro quadrati)
Per tutti i numeri $a, b, c, d, w, x, y, z$,
$$
\begin{aligned} (a^2 + b^2 + c^2 + d^2)(w^2 + x^2 + y^2 + z^2) = {} & (aw + bx + cy + dz)^2 + (ax - bw + cz - dy)^2 \\ & + (ay - bz - cw + dx)^2 + (az + by - cx - dw)^2 . \end{aligned}
$$
:::

::: proof
Sviluppa il secondo membro. I quadrati danno i 16 prodotti $a^2 w^2, a^2 x^2, \dots, d^2 z^2$ del primo membro. Ognuno dei 24 termini misti, come $2 aw \cdot bx$ nel primo quadrato, appare una seconda volta con segno opposto, qui come $-2 ax \cdot bw$ nel secondo. Così i termini misti si annullano.
:::

Quindi un prodotto di somme di quattro quadrati è ancora una somma di quattro quadrati. Poiché $1 = 1^2 + 0^2 + 0^2 + 0^2$ e $2 = 1^2 + 1^2 + 0^2 + 0^2$, basta trattare i primi dispari.

## Il teorema di Lagrange

::: theorem thm:sqs-four-squares (Teorema dei quattro quadrati di Lagrange)
Ogni intero non negativo è una somma di quattro quadrati di interi.
:::

::: proof
Sia $p$ un primo dispari. Per prima cosa trova un multiplo di $p$ che è somma di quattro quadrati. I $(p + 1)/2$ numeri $x^2$ con $0 \leq x \leq (p - 1)/2$ sono distinti modulo $p$, poiché $x^2 \equiv x'^2$ dà $p \mid (x - x')(x + x')$ e $0 < x + x' < p$ a meno che $x = x' = 0$. Lo stesso vale per i $(p + 1)/2$ numeri $-1 - y^2$. Insieme sono $p + 1$ numeri, più dei $p$ resti, quindi per il principio dei cassetti si ha $x^2 \equiv -1 - y^2$ per qualche coppia. Allora
$$
m p = x^2 + y^2 + 1^2 + 0^2 \quad \text{con} \quad 0 < m p \leq 2 \bigl( \tfrac{p}{2} \bigr)^2 + 1 < p^2 ,
$$
e quindi $0 < m < p$.

Ora sia $m$ il più piccolo intero positivo tale che $mp$ sia una somma di quattro quadrati, quindi $m < p$. Resta da mostrare che $m = 1$. Supponi $m > 1$ e sia $mp = a^2 + b^2 + c^2 + d^2$.

Se $m$ è pari, allora tra $a, b, c, d$ i dispari sono in numero pari, così puoi ordinarli in modo che $a \equiv b$ e $c \equiv d \pmod 2$. Allora
$$
\frac{m}{2} \, p = \Bigl( \frac{a + b}{2} \Bigr)^2 + \Bigl( \frac{a - b}{2} \Bigr)^2 + \Bigl( \frac{c + d}{2} \Bigr)^2 + \Bigl( \frac{c - d}{2} \Bigr)^2 ,
$$
una somma di quattro quadrati di interi, che contraddice la scelta di $m$.

Se $m$ è dispari, allora $m \geq 3$. Scegli $w \equiv a$, $x \equiv b$, $y \equiv c$, $z \equiv d \pmod m$ con $|w|, |x|, |y|, |z| < m/2$. Allora $w^2 + x^2 + y^2 + z^2 \equiv mp \equiv 0 \pmod m$, quindi è uguale a $m r$ con $0 \leq r < m$. Se $r = 0$, allora $w = x = y = z = 0$, quindi $m$ divide $a, b, c, d$, e $m^2 \mid mp$. Allora $m \mid p$, il che è impossibile per $1 < m < p$. Quindi $0 < r < m$. Per l'identità di Eulero, $(mp)(mr) = m^2 r p$ è la somma dei quattro quadrati che compaiono nel secondo membro. Ognuno di quei quattro termini è divisibile per $m$: il primo è $\equiv a^2 + b^2 + c^2 + d^2 \equiv 0$, il secondo è $\equiv ab - ba + cd - dc = 0$, e così via. Dividendo ogni termine per $m$ si scrive $rp$ come somma di quattro quadrati, con $0 < r < m$. Questo contraddice la scelta di $m$.

Quindi $m = 1$, e $p$ è una somma di quattro quadrati. Ogni $n \geq 2$ è un prodotto di primi, quindi è una somma di quattro quadrati per l'identità di Eulero, e i casi $0$ e $1$ sono immediati.
:::

Questo è il **teorema dei quattro quadrati**. La dimostrazione è una discesa: da una rappresentazione di $mp$ costruisce una di $rp$ con $r < m$. Il Capitolo 9 usa la discesa per mostrare che alcune equazioni non hanno soluzioni.

Per $n$ piccolo, una ricerca trova in fretta quattro quadrati. La funzione `FourSquares` del pacchetto `squares` prova $a \geq b \geq c \geq d$ partendo dall'alto, con $d$ a partire dalla radice quadrata intera. Il suo test controlla tutti gli $n \leq 10^4$.

```go file=examples/T1/squares/squares.go region=four
    for a := isqrt(n); ; a-- {
        for b := min(a, isqrt(n-a*a)); ; b-- {
            m := n - a*a - b*b // left for c^2 + d^2, with c >= d
            for c := min(b, isqrt(m)); 2*c*c >= m; c-- {
                d := isqrt(m - c*c)
                if d*d == m-c*c {
                    return [4]uint64{a, b, c, d}
                }
                if c == 0 {
                    break
                }
            }
            if b == 0 {
                break
            }
        }
    }
```

Anche il numero delle rappresentazioni ha una formula. Sia $r_4(n)$ il numero delle quadruple $(a, b, c, d) \in \mathbb{Z}^4$ con $a^2 + b^2 + c^2 + d^2 = n$. Jacobi dimostrò nel 1829 che
$$
r_4(n) = 8 \sum_{d \mid n, \ 4 \nmid d} d
$$
per $n \geq 1$ [@hardy2008]. Per esempio $r_4(1) = 8$, poiché $\pm 1$ può occupare ognuno dei quattro posti, e $r_4(2) = 8 (1 + 2) = 24$. La somma è almeno $8$, quindi la formula dà una seconda dimostrazione del teorema di Lagrange.

::: check chk:sqs-four
1. Scrivi 15, 23 e 30 come somme di quattro quadrati.
2. Per $p = 11$, trova $x$ e $y$ con $x^2 + y^2 + 1 \equiv 0 \pmod{11}$, come nel primo passo della dimostrazione.
3. Calcola $r_4(3)$ con la formula di Jacobi e verificalo elencando le rappresentazioni.
:::
