---
title: La distanza p-adica
source: content/N3-real-analysis/01-metric-spaces/05-ms-p-adic.md
source_hash: "fee1da5f"
translator: agent
reviewed_by: ""
---

Sulla retta, due interi sono vicini quando la loro differenza è piccola. La teoria dei numeri usa spesso un'altra nozione: due interi sono vicini quando la loro differenza è divisibile per una potenza elevata di un primo fissato $p$. In base 10 i numeri 1984 e 3984 coincidono nelle ultime tre cifre, poiché $10^3$ divide la loro differenza. Con un primo al posto di 10, questa idea dà una metrica sui numeri razionali.

## La valutazione e il valore assoluto p-adici

Fissiamo un primo $p$ (@def:prime). Per il teorema fondamentale dell'aritmetica (@thm:fundamental-theorem-arithmetic), ogni intero non nullo $n$ si scrive come $n = p^k m$ con un intero $k \ge 0$ e un intero $m$ non divisibile per $p$. Poniamo $v_p(n) = k$, l'esponente di $p$ in $n$. Per un numero razionale non nullo $x = a/b$ con $a$ e $b$ interi, poniamo
$$ v_p(x) = v_p(a) - v_p(b) . $$
Questo non dipende dalla scelta di $a$ e $b$. Se $a/b = c/d$, allora $ad = bc$, quindi $v_p(a) + v_p(d) = v_p(b) + v_p(c)$ per l'unicità della fattorizzazione, e ciò dà $v_p(a) - v_p(b) = v_p(c) - v_p(d)$. L'intero $v_p(x)$ è la [valutazione p-adica]{.idx} di $x$: l'esponente di $p$ in $x$, che è negativo quando $p$ divide il denominatore.

::: definition def:ms-p-adic (Valore assoluto p-adico)
Il **valore assoluto p-adico** di un numero razionale $x$ è
$$ |x|_p = p^{-v_p(x)} \quad \text{per } x \ne 0 , \qquad |0|_p = 0 . $$
La **distanza p-adica** di due numeri razionali $x$ e $y$ è $|x - y|_p$.
:::

::: lean def:ms-p-adic
:::

Quindi un numero razionale è piccolo in senso $p$-adico quando il suo numeratore è divisibile per una potenza elevata di $p$. Le potenze $p, p^2, p^3, \dots$ soddisfano $|p^n|_p = p^{-n}$, che tende a 0, mentre la frazione $1/p^n$ ha il valore assoluto grande $p^n$.

::: example ex:ms-p-adic-values (Alcuni valori assoluti p-adici)
1. $12 = 2^2 \cdot 3$, quindi $|12|_2 = \tfrac14$, $|12|_3 = \tfrac13$, e $|12|_p = 1$ per ogni primo $p \ge 5$.
2. $-\tfrac{63}{550} = -\tfrac{3^2 \cdot 7}{2 \cdot 5^2 \cdot 11}$, quindi il suo valore assoluto 3-adico è $\tfrac19$, quello 5-adico è $25$, e quello 2-adico è $2$.
3. La distanza 2-adica di 1984 e 3984 è $|{-2000}|_2 = 2^{-4}$, poiché $2000 = 2^4 \cdot 5^3$. La loro distanza 5-adica è $5^{-3}$, e la loro distanza 3-adica è 1.
:::

Il valore assoluto $p$-adico condivide le regole di quello abituale, con una disuguaglianza triangolare più forte.

::: proposition prop:ms-p-adic-rules (Regole del valore assoluto p-adico)
Per tutti i numeri razionali $x$ e $y$:

1. $|x|_p \ge 0$, e $|x|_p = 0$ solo per $x = 0$;
2. $|xy|_p = |x|_p \, |y|_p$;
3. $|x + y|_p \le \max(|x|_p, |y|_p)$, con uguaglianza quando $|x|_p \ne |y|_p$.
:::

::: proof
La regola 1 vale per definizione. Per la regola 2, siano $x$ e $y$ non nulli. Moltiplicando le frazioni si ottiene $v_p(xy) = v_p(x) + v_p(y)$, e quindi $p^{-v_p(xy)} = p^{-v_p(x)} p^{-v_p(y)}$.

Per la regola 3, il caso in cui $x$, $y$ o $x + y$ sia 0 è diretto, quindi supponiamo tutti e tre non nulli. Scriviamo $x = p^k a/b$ e $y = p^l c/d$ con interi $a$, $b$, $c$ e $d$ non divisibili per $p$, e sia $k \le l$. Allora
$$ x + y = p^k \, \frac{ad + p^{l-k} bc}{bd} . $$
Il numeratore $ad + p^{l-k} bc$ è un intero e $p$ non divide $bd$, quindi $v_p(x + y) \ge k = \min(v_p(x), v_p(y))$. Questa è la disuguaglianza. Se $k < l$, allora $p$ divide $p^{l-k} bc$ ma non $ad$, quindi non divide il numeratore, e $v_p(x + y) = k$. Questo è il caso di uguaglianza.
:::

::: lean prop:ms-p-adic-rules
:::

Per la regola 3, con $x - y$ e $y - z$ al posto di $x$ e $y$,
$$ |x - z|_p \le \max\big(|x - y|_p, |y - z|_p\big) \le |x - y|_p + |y - z|_p . $$
Quindi la distanza $p$-adica è una metrica su $\mathbb{Q}$, e la sua disuguaglianza triangolare vale nella forma più forte con il massimo.

::: example ex:ms-2-adic-series (Una serie che converge a $-1$)
Le somme parziali di $1 + 2 + 4 + 8 + \cdots$ sono $s_n = 1 + 2 + \dots + 2^{n-1} = 2^n - 1$. Sulla retta crescono senza limite. Nella distanza 2-adica,
$$ |s_n - (-1)|_2 = |2^n|_2 = 2^{-n} \to 0 . $$
Quindi le somme parziali si avvicinano a $-1$ quanto si vuole nella distanza 2-adica. La formula $1 + r + r^2 + \dots = 1/(1 - r)$ della serie geometrica dà $-1$ per $r = 2$, e in questa metrica la formula vale. La convergenza delle successioni dipende dalla metrica, qui in modo estremo.
:::

## Spazi ultrametrici

::: definition def:ms-ultrametric (Ultrametrica)
Una metrica $d$ su un insieme $X$ è un'**ultrametrica** quando soddisfa la **disuguaglianza ultrametrica**
$$ d(x, z) \le \max\big( d(x, y), d(y, z) \big) \qquad \text{per ogni } x, y, z \in X . $$
Uno spazio metrico dotato di un'ultrametrica è uno **spazio ultrametrico**.
:::

::: lean def:ms-ultrametric
:::

La disuguaglianza ultrametrica implica la disuguaglianza triangolare, poiché il massimo di due numeri non negativi è al più la loro somma. La distanza $p$-adica su $\mathbb{Q}$ è un'ultrametrica, così come la metrica discreta: se $x \ne z$, allora $y$ differisce da $x$ oppure da $z$, e il massimo a destra è 1. La distanza usuale su $\mathbb{R}$ non lo è, poiché $d(0, 2) = 2 > \max(d(0, 1), d(1, 2)) = 1$.

In uno spazio ultrametrico ogni triangolo è isoscele, con i due lati uguali almeno lunghi come il terzo. Infatti, siano $x$, $y$ e $z$ tre punti, e supponiamo $d(x, y) \ne d(y, z)$, con $d(x, y) < d(y, z)$. La disuguaglianza ultrametrica dà $d(x, z) \le d(y, z)$. Dà anche $d(y, z) \le \max(d(y, x), d(x, z))$, e il massimo non può essere $d(x, y)$, che è minore di $d(y, z)$. Quindi $d(y, z) \le d(x, z)$, e $d(x, z) = d(y, z)$. Due dei tre lati sono sempre uguali, e il terzo non è più lungo.

Per un punto $a$ di uno spazio metrico e $r > 0$, la @sec:ms-balls chiama l'insieme $B(a, r) = \{x \in X : d(a, x) < r\}$ la palla aperta, e l'insieme $\overline{B}(a, r)$ dei punti con $d(a, x) \le r$ la palla chiusa, di raggio $r$ centrata in $a$.

::: theorem thm:ms-ultrametric-balls (Palle in uno spazio ultrametrico)
Sia $(X, d)$ uno spazio ultrametrico.

1. Ogni punto di una palla è un suo centro: se $b \in B(a, r)$, allora $B(b, r) = B(a, r)$. Lo stesso vale per le palle chiuse.
2. Due palle aperte sono disgiunte o una contiene l'altra. Lo stesso vale per due palle chiuse.
:::

::: proof
Per il punto 1, sia $b \in B(a, r)$ e $x \in B(a, r)$. Allora $d(b, x) \le \max(d(b, a), d(a, x)) < r$, quindi $x \in B(b, r)$. Questo mostra che $B(a, r) \subseteq B(b, r)$. Ora $a \in B(b, r)$ per simmetria, quindi lo stesso ragionamento con $a$ e $b$ scambiati dà l'altra inclusione. Per le palle chiuse, sostituiamo $<$ con $\le$.

Per il punto 2, siano $B(a, r)$ e $B(b, s)$ con un punto comune $c$, e sia $r \le s$. Per il punto 1, $B(a, r) = B(c, r)$ e $B(b, s) = B(c, s)$. Poiché $r \le s$, $B(c, r) \subseteq B(c, s)$. Quindi $B(a, r) \subseteq B(b, s)$. La dimostrazione per le palle chiuse è la stessa.
:::

::: lean thm:ms-ultrametric-balls
:::

Negli interi con la distanza 2-adica, la palla chiusa di raggio $2^{-k}$ centrata in $a$ è l'insieme degli interi $x$ tali che $2^k$ divide $x - a$, la classe $a + 2^k\mathbb{Z}$. Ciascuna di queste palle si divide in due palle di raggio metà, centrate in $a$ e in $a + 2^k$. Quindi le palle formano un albero binario, come nella @fig:ms-p-adic-tree, e due palle sono incapsulate quando una sta sotto l'altra nell'albero, e disgiunte altrimenti.

::: figure fig:ms-p-adic-tree {fig=n3-ms-p-adic-tree width=0.95}
Le palle chiuse 2-adiche in $\mathbb{Z}$ come albero binario. La radice è $\mathbb{Z}$, la palla di raggio 1 centrata in ogni intero. Una palla $a + 2^k\mathbb{Z}$ di raggio $2^{-k}$ si divide nelle due palle $a + 2^{k+1}\mathbb{Z}$ e $a + 2^k + 2^{k+1}\mathbb{Z}$ di raggio $2^{-k-1}$. Due palle sono incapsulate o disgiunte, come afferma il @thm:ms-ultrametric-balls.
:::

## Calcolo dei valori assoluti p-adici

Per calcolare $|x|_p$ con $x = a/b$, dividiamo $a$ per $p$ finché il resto è 0, poi facciamo lo stesso con $b$.

::: algorithm alg:ms-p-adic-valuation (La valutazione p-adica di un numero razionale)
1. dato un primo $p$ e un numero razionale $x \ne 0$, scritto come $a/b$ in forma irriducibile con $b > 0$
2. Poni $k = 0$ e $m = |a|$; finché $p$ divide $m$, poni $m = m/p$ e $k = k + 1$
3. Poni $l = 0$ e $m = b$; finché $p$ divide $m$, poni $m = m/p$ e $l = l + 1$
4. restituisci $v_p(x) = k - l$ e $|x|_p = p^{l - k}$
:::

In forma irriducibile $p$ divide al più uno tra $a$ e $b$, quindi uno dei due cicli si ferma subito. Il pacchetto Go usa gli interi e le frazioni di qualsiasi dimensione del pacchetto `math/big`, così che il risultato sia esatto. La funzione `count` esegue i passi 2 e 3:

```go file=examples/N3/padic/padic.go region=count
k := 0
q, r := new(big.Int), new(big.Int)
m := new(big.Int).Set(n)
for {
    q.QuoRem(m, p, r)
    if r.Sign() != 0 {
        return k
    }
    m.Set(q) // p divides m: divide it out
    k++
}
```

I test calcolano i valori dell'@ex:ms-p-adic-values e le distanze dell'@ex:ms-2-adic-series per $n \le 40$. Verificano anche la disuguaglianza ultrametrica, con il suo caso di uguaglianza, su migliaia di frazioni casuali.

::: check chk:ms-p-adic
1. Calcola $|360|_2$, $|360|_3$, $|360|_5$ e $|360|_7$.
2. Calcola le distanze 3-adiche $|\tfrac12 - 5|_3$ e $|\tfrac12 - \tfrac{1}{11}|_3$.
3. Nella distanza 3-adica su $\mathbb{Z}$, elenca gli interi tra $-10$ e $10$ nella palla chiusa di raggio $\tfrac19$ centrata in 4.
:::
