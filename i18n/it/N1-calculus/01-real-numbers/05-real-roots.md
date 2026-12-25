---
title: Radici quadrate e radici ennesime
source: content/N1-calculus/01-real-numbers/05-real-roots.md
source_hash: "06012406"
translator: agent
reviewed_by: ""
---

A scuola $\sqrt{2}$ è il numero il cui quadrato è 2, e una calcolatrice mostra $1.4142135\dots$. Né l'una né l'altra cosa ti dice che un tale numero esiste. In $\mathbb{Q}$ non esiste. Ora dimostriamo che in $\mathbb{R}$ esiste, e che ogni numero positivo ha esattamente una radice $n$-esima positiva. La dimostrazione prende l'insieme della @sec:rationals-not-enough, ora come insieme di numeri reali, e mostra che il suo estremo superiore è la radice.

## La dimostrazione con l'estremo superiore

Ci serve un fatto algebrico. Per numeri $0 \le a < b$ e un intero $n \ge 1$,
$$ b^n - a^n = (b - a)\bigl(b^{n-1} + b^{n-2}a + \dots + a^{n-1}\bigr) , $$
e ciascuno degli $n$ termini del secondo fattore vale al massimo $b^{n-1}$. Quindi
$$ 0 < b^n - a^n \le n\, b^{n-1} (b - a) . $$ {#eq:reals-power-difference}
A parole: su $[0, b]$ quando $t$ cresce di una certa quantità, la potenza $t^n$ cresce al massimo $n b^{n-1}$ volte tanto. La disuguaglianza a sinistra dice che $t \mapsto t^n$ è strettamente crescente per i numeri $t \ge 0$.

::: theorem thm:reals-nth-root (Esistenza delle radici ennesime)
Sia $x > 0$ un numero reale e $n \ge 1$ un intero. Esiste esattamente un reale $y > 0$ con $y^n = x$.
:::

::: proof
L'unicità segue dall'@eq:reals-power-difference: se $0 < y_1 < y_2$, allora $y_1^n < y_2^n$, quindi al massimo un $y$ positivo ha $y^n = x$.

Per l'esistenza, sia $A = \{ t > 0 : t^n < x \}$. L'insieme $A$ è non vuoto: il numero $t = x / (1 + x)$ soddisfa $0 < t < 1$ e $t < x$, quindi $t^n \le t < x$. L'insieme $A$ è limitato superiormente da $1 + x$: se $t \ge 1 + x$, allora $t > 1$, quindi $t^n \ge t > x$ e $t \notin A$. Per completezza, $A$ ha un estremo superiore $y$, e $y \ge x/(1+x) > 0$. Mostriamo che sia $y^n < x$ sia $y^n > x$ sono impossibili.

Supponiamo che $y^n < x$. Scegliamo $h$ con $0 < h < 1$ e
$$ h < \frac{x - y^n}{n (y + 1)^{n-1}} . $$
Dall'@eq:reals-power-difference con $a = y$ e $b = y + h$,
$$ (y + h)^n - y^n \le n (y + h)^{n-1} h \le n (y + 1)^{n-1} h < x - y^n . $$
Quindi $(y + h)^n < x$ e $y + h \in A$. Questo contraddice il fatto che $y$ sia un maggiorante di $A$.

Supponiamo che $y^n > x$. Sia
$$ k = \frac{y^n - x}{n y^{n-1}} . $$
Allora $0 < k < y$, poiché $y^n - x < y^n \le n y^n$. Per ogni $t \ge y - k$ con $t < y$, l'@eq:reals-power-difference con $a = t$ e $b = y$ dà
$$ y^n - t^n \le n y^{n-1} (y - t) \le n y^{n-1} k = y^n - x , $$
quindi $t^n \ge x$ e $t \notin A$. Ogni $t \ge y$ ha pure $t^n \ge y^n > x$. Quindi nessun elemento di $A$ è $\ge y - k$, e $y - k$ è un maggiorante di $A$ più piccolo di $y$. Questo contraddice il fatto che $y$ sia il minimo dei maggioranti.

Quindi $y^n = x$.
:::

::: lean thm:reals-nth-root
:::

Scriviamo la radice come $\sqrt[n]{x}$ oppure $x^{1/n}$, e $\sqrt{x}$ per $n = 2$. Poniamo anche $\sqrt[n]{0} = 0$. Con $x = 2$ e $n = 2$ il teorema dà un numero reale $\sqrt{2}$, e F1, Capitolo 3 mostra che non è razionale. Quindi $\mathbb{R}$ è strettamente più grande di $\mathbb{Q}$, e i numeri di $\mathbb{R} \setminus \mathbb{Q}$ sono i numeri irrazionali.

La dimostrazione riprende l'argomento della @prop:reals-rationals-gap in un punto. Lì i numeri vicini al buco servivano a mostrare che nessun razionale è il minimo dei maggioranti. Qui le stesse stime mostrano che l'estremo superiore, che ora esiste, non può stare né a sinistra né a destra della radice. Quindi è la radice. La @fig:reals-root-bisection (a) disegna l'insieme $A$ della dimostrazione.

::: figure fig:reals-root-bisection {fig=n1-root-bisection width=1}
Due strade verso la radice quadrata di 2. (a) L'insieme $A = \{t > 0 : t^2 < 2\}$ è la parte dell'asse dove la parabola $y = t^2$ sta sotto la retta $y = 2$; il suo estremo superiore è $\sqrt{2}$. (b) Bisezione su $[1, 2]$: ogni passo dimezza l'intervallo e mantiene la metà che contiene $\sqrt{2}$. Sono disegnati i primi sette intervalli, dall'alto verso il basso.
:::

## Bisezione

La dimostrazione non dà nessuna cifra. La bisezione ne dà quante ne vuoi, con calcoli esatti sui razionali. Parti da un intervallo $[a, b]$ con $a^2 < 2 \le b^2$, per esempio $[1, 2]$. Guarda il punto medio $m$. Se $m^2 < 2$, la radice sta in $[m, b]$; altrimenti sta in $[a, m]$. Tieni la metà che contiene la radice e ripeti.

::: algorithm alg:reals-bisection-sqrt (Bisezione per una radice quadrata)
1. dati $x > 0$ e $a < b$ con $a^2 < x \le b^2$
2. ripeti $n$ volte
3. | poni $m = (a + b)/2$
4. | se $m^2 < x$ poni $a = m$, altrimenti poni $b = m$
5. restituisci $[a, b]$
:::

I passi conservano la proprietà $a^2 < x \le b^2$, quindi la radice $\sqrt{x}$ resta in $[a, b]$, per la parte di unicità del @thm:reals-nth-root. Dopo $k$ passi l'intervallo ha lunghezza $(b - a)/2^k$. Per $\sqrt{2}$ a partire da $[1, 2]$ i primi passi sono:

| $k$ | $a_k$ | $b_k$ | $b_k - a_k$ |
| --- | --- | --- | --- |
| 0 | $1$ | $2$ | $1$ |
| 1 | $1$ | $3/2 = 1.5$ | $1/2$ |
| 2 | $5/4 = 1.25$ | $3/2$ | $1/4$ |
| 3 | $11/8 = 1.375$ | $3/2$ | $1/8$ |
| 4 | $11/8$ | $23/16 = 1.4375$ | $1/16$ |
| 5 | $45/32 = 1.40625$ | $23/16$ | $1/32$ |
| 6 | $45/32$ | $91/64 = 1.421875$ | $1/64$ |
| 7 | $181/128 = 1.4140625$ | $91/64$ | $1/128$ |

Dopo sette passi sappiamo che $1.4140 < \sqrt{2} < 1.4219$. Ogni passo dà una cifra binaria in più, quindi una cifra decimale costa circa $\log_2 10 \approx 3.3$ passi. Poiché $2^{-107} < 10^{-32}$, 107 passi danno $\sqrt{2}$ con 30 cifre decimali e un po' di margine. La funzione Go `SqrtBisect` degli esempi esegue l'@alg:reals-bisection-sqrt con i razionali esatti di `math/big`, così nessun errore di arrotondamento entra in gioco. Il suo test controlla la tabella qui sopra e verifica che il centodecimo intervallo dà $\sqrt{2} = 1.414213562373095048801688724210$ con 30 cifre.

```go file=examples/N1/bisection/sqrt.go region=bisect
lo, hi := new(big.Rat).Set(a), new(big.Rat).Set(b)
out := [][2]*big.Rat{{lo, hi}}
for k := 0; k < n; k++ {
    m := new(big.Rat).Add(lo, hi)
    m.Quo(m, two) // the midpoint
    sq := new(big.Rat).Mul(m, m)
    if sq.Cmp(x) < 0 {
        lo = m // m*m < x: the root lies to the right of m
    } else {
        hi = m // m*m >= x: the root is m or lies to its left
    }
    out = append(out, [2]*big.Rat{lo, hi})
}
return out
```

Le frazioni crescono: il centodecimo estremo ha un denominatore di circa 34 cifre. L'aritmetica esatta costa: i numeri diventano sempre più lunghi. Il Capitolo 6 esegue la bisezione in virgola mobile per funzioni continue qualsiasi, e il Capitolo 13 la confronta con metodi più veloci.

La bisezione dà anche una seconda dimostrazione del teorema, appena sappiamo che intervalli incapsulati le cui lunghezze tendono a 0 si incontrano in un solo punto. È l'argomento della sezione seguente.

::: check chk:real-roots
1. Perché l'insieme $A$ della prova contiene il numero $x/(1+x)$?
2. Esegui due passi dell'@alg:reals-bisection-sqrt per $x = 3$ a partire da $[1, 2]$.
3. Quanti passi di bisezione a partire da $[1, 2]$ servono per dare $\sqrt{2}$ con un errore minore di $10^{-6}$?
:::
