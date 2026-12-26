---
title: Variazione totale
source: content/N3-real-analysis/12-bounded-variation/01-bv-variation.md
source_hash: "c9cfd675"
translator: agent
reviewed_by: ""
---

Una partizione di $[a, b]$ taglia il grafico di una funzione in pezzi. Su ogni pezzo registriamo quanto la funzione si muove da un estremo all'altro e sommiamo queste distanze. Le partizioni più fini colgono una parte maggiore del movimento, e l'estremo superiore su tutte le partizioni misura l'intero percorso del grafico in su e in giù.

## La variazione di una funzione

Come in N1 (@def:ri-partition), una partizione $P$ di $[a, b]$ è un insieme finito di punti $a = x_0 < x_1 < \dots < x_m = b$. Per una funzione $f \colon [a, b] \to \mathbb{R}$ poniamo
$$ V(f, P) = \sum_{i = 1}^{m} |f(x_i) - f(x_{i-1})| . $$ {#eq:bv-variation-sum}

::: definition def:bv-variation (Variazione totale)
La **variazione totale** di $f \colon [a, b] \to \mathbb{R}$ è
$$ V_a^b(f) = \sup_P V(f, P) , $$
l'estremo superiore su tutte le partizioni $P$ di $[a, b]$. È un numero in $[0, \infty]$.
:::

::: lean def:bv-variation
:::

Se aggiungiamo un punto $y$ fra $x_{i-1}$ e $x_i$, il termine $|f(x_i) - f(x_{i-1})|$ diventa $|f(y) - f(x_{i-1})| + |f(x_i) - f(y)|$, che per la disuguaglianza triangolare è almeno pari a quello precedente. Quindi un raffinamento $Q$ di $P$ dà
$$ V(f, Q) \ge V(f, P) . $$ {#eq:bv-refinement}
La partizione $\{a, b\}$ dà $V_a^b(f) \ge |f(b) - f(a)|$. Per la funzione della @fig:bv-opening la partizione nei quattro punti di svolta dà la somma $6.08$, e ogni raffinamento conserva questo valore, poiché $f$ è monotona fra i punti di svolta. Dunque $V_0^3(f) = 6.08$.

::: definition def:bv-bounded-variation (Variazione limitata)
Una funzione $f \colon [a, b] \to \mathbb{R}$ ha **variazione limitata** quando $V_a^b(f) < \infty$. Indichiamo con $BV[a, b]$ l'insieme di queste funzioni.
:::

::: lean def:bv-bounded-variation
:::

Una funzione a variazione limitata è limitata. Per $x \in [a, b]$ la partizione $\{a, x, b\}$ dà $|f(x) - f(a)| \le V_a^b(f)$, quindi $|f(x)| \le |f(a)| + V_a^b(f)$. La disuguaglianza triangolare dà $V(f + g, P) \le V(f, P) + V(g, P)$ e $V(cf, P) = |c| \, V(f, P)$. Dunque somme e multipli di funzioni a variazione limitata hanno variazione limitata, e $BV[a, b]$ è uno spazio vettoriale. I prodotti sono trattati nell'@exr:bv-algebra.

## Funzioni monotone e funzioni lipschitziane

Per una funzione crescente i termini dell'@eq:bv-variation-sum sono $f(x_i) - f(x_{i-1})$, e la somma telescopica dà $f(b) - f(a)$ per ogni partizione. Quindi una funzione crescente ha $V_a^b(f) = f(b) - f(a)$, e una funzione decrescente ha $V_a^b(f) = f(a) - f(b)$. Anche le funzioni regolari hanno variazione limitata.

::: proposition prop:bv-lipschitz (Funzioni lipschitziane e funzioni regolari)
1. Se $|f(x) - f(y)| \le L |x - y|$ per ogni $x, y \in [a, b]$, allora $V_a^b(f) \le L (b - a)$.
2. Se $f$ ha derivata continua su $[a, b]$, allora
$$ V_a^b(f) = \int_a^b |f'(x)| \, dx . $$ {#eq:bv-variation-integral}
:::

::: proof
1. Per ogni partizione, $V(f, P) \le \sum L (x_i - x_{i-1}) = L (b - a)$.
2. Per il teorema fondamentale del calcolo (@thm:ftc-second), $|f(x_i) - f(x_{i-1})| = \big| \int_{x_{i-1}}^{x_i} f' \big| \le \int_{x_{i-1}}^{x_i} |f'|$. Sommando su $i$ si ottiene $V(f, P) \le \int_a^b |f'|$. Per la disuguaglianza opposta, il teorema di Lagrange (@thm:mean-value) dà un punto $s_i \in (x_{i-1}, x_i)$ con $f(x_i) - f(x_{i-1}) = f'(s_i)(x_i - x_{i-1})$. Quindi $V(f, P) = \sum |f'(s_i)| (x_i - x_{i-1})$ è almeno la somma di Darboux inferiore di $|f'|$ relativa a $P$. L'estremo superiore delle somme inferiori al variare di $P$ è $\int_a^b |f'|$, dunque $V_a^b(f) \ge \int_a^b |f'|$.
:::

::: lean prop:bv-lipschitz
:::

Per esempio, $V_0^{2\pi}(\sin) = \int_0^{2\pi} |\cos x| \, dx = 4$. Il seno cresce di $1$, cala di $2$ e risale di $1$. La funzione $x^2 \sin(1/x)$ con valore $0$ in $0$ ha derivata $2x \sin(1/x) - \cos(1/x)$ per $x \ne 0$ e $0$ in $0$. La derivata è limitata in modulo per $3$ su $[0, 1]$, quindi per il teorema di Lagrange la funzione è lipschitziana con costante $3$, e ha variazione limitata su $[0, 1]$. Il fattore $x^2$ è essenziale.

::: example ex:bv-xsin (Una funzione continua a variazione non limitata)
Sia $f(x) = x \sin(1/x)$ per $0 < x \le 1$, e $f(0) = 0$. Poiché $|f(x)| \le x$, la funzione $f$ è continua in $0$, quindi $f$ è continua su $[0, 1]$. Nei punti $x_k = 1/((k + \frac12)\pi)$ il seno vale $\pm 1$, e $f(x_k) = (-1)^k x_k$. La partizione $0 < x_n < x_{n-1} < \dots < x_1 < 1$ dà
$$ V(f, P) \ge \sum_{k = 1}^{n - 1} |f(x_k) - f(x_{k+1})| = \sum_{k = 1}^{n - 1} (x_k + x_{k+1}) \ge \frac{1}{\pi} \sum_{k = 1}^{n - 1} \frac{1}{k + 1} . $$
La serie armonica diverge, quindi $V_0^1(f) = \infty$. La @fig:bv-xsin mostra le altezze $x_k$, che vengono sommate due volte.
:::

::: figure fig:bv-xsin {fig=n3-bv-xsin width=0.85}
La funzione $x \sin(1/x)$ su $[0, 0.4]$, fra le rette $y = \pm x$. Nei punti $x_k = 1/((k + \frac12)\pi)$ tocca le rette. Ogni passo da $x_{k+1}$ a $x_k$ sposta il valore di $x_k + x_{k+1}$, e queste altezze decrescono come $2/(\pi k)$, quindi la loro somma diverge.
:::

## La variazione si somma sugli intervalli

::: proposition prop:bv-additive (Additività della variazione)
Sia $a < c < b$. Allora $V_a^b(f) = V_a^c(f) + V_c^b(f)$, con le regole usuali per $\infty$. In particolare $f$ ha variazione limitata su $[a, b]$ esattamente quando ha variazione limitata su $[a, c]$ e su $[c, b]$.
:::

::: proof
Una partizione $P_1$ di $[a, c]$ e una partizione $P_2$ di $[c, b]$ formano insieme una partizione $P$ di $[a, b]$ con $V(f, P) = V(f, P_1) + V(f, P_2)$. Prendendo l'estremo superiore su $P_1$ e poi su $P_2$ si ottiene $V_a^b(f) \ge V_a^c(f) + V_c^b(f)$. Viceversa, sia $P$ una partizione di $[a, b]$ e sia $Q = P \cup \{c\}$. Per l'@eq:bv-refinement, $V(f, P) \le V(f, Q)$, e $Q$ si divide in due partizioni, di $[a, c]$ e $[c, b]$. Quindi $V(f, P) \le V_a^c(f) + V_c^b(f)$, e lo stesso vale per l'estremo superiore.
:::

::: lean prop:bv-additive
:::

## Calcolare la variazione

La definizione prende un estremo superiore su tutte le partizioni, e un programma può provarne solo un numero finito. Per le funzioni continue bastano le partizioni uniformi.

::: proposition prop:bv-mesh-limit (La variazione come limite)
Sia $f$ continua su $[a, b]$. Allora $V(f, P) \to V_a^b(f)$ quando la maglia di $P$ tende a $0$. In particolare, le somme relative alle partizioni uniformi con $n$ pezzi tendono a $V_a^b(f)$, finito o no.
:::

::: proof
Per il @thm:mcont-heine-cantor la funzione $f$ è uniformemente continua. Sia $\omega(\delta)$ l'estremo superiore di $|f(u) - f(v)|$ al variare di $|u - v| \le \delta$, così $\omega(\delta) \to 0$ per $\delta \to 0$. Prendiamo un numero $s < V_a^b(f)$ e una partizione $P_0$ con $V(f, P_0) > s$, con $k$ punti interni a $(a, b)$. Sia $P$ una partizione di maglia $\delta$. Quando aggiungiamo un punto $y$ fra $x_{i-1}$ e $x_i$, la somma cresce di al più $|f(y) - f(x_{i-1})| + |f(x_i) - f(y)| \le 2 \omega(\delta)$. Quindi $V(f, P) \ge V(f, P \cup P_0) - 2 k \, \omega(\delta) \ge V(f, P_0) - 2 k \, \omega(\delta)$, che supera $s$ per $\delta$ piccolo. Poiché $V(f, P) \le V_a^b(f)$ per ogni $P$, segue la tesi.
:::

::: algorithm alg:bv-variation (La variazione di una funzione campionata)
1. dati $f$, $a < b$ e un numero $n$ di pezzi
2. poni $x_i = a + i (b - a)/n$ per $i = 0, \dots, n$
3. poni $V = 0$
4. per $i = 1, \dots, n$
5. | poni $V = V + |f(x_i) - f(x_{i-1})|$
6. restituisci $V$
:::

Il programma Go `stieltjes` segue l'algoritmo. I passi da 3 a 5 sono queste righe.

```go file=examples/N3/stieltjes/stieltjes.go region=variation
v := 0.0
prev := f(x[0])
for _, xi := range x[1:] {
    cur := f(xi)
    if cur > prev {
        v += cur - prev
    } else {
        v += prev - cur
    }
    prev = cur
}
```

Per la funzione della @fig:bv-opening le somme con $n = 16$, $256$ e $4096$ pezzi valgono $5.9968$, $6.0759$ e $6.0762$. Per $x \sin(1/x)$ su $[0, 1]$ le somme con $n = 2^8$, $2^{12}$, $2^{16}$ e $2^{20}$ pezzi valgono $2.32$, $3.21$, $4.06$ e $4.97$. Crescono di circa $0.88 = (\log 16)/\pi$ ogni volta che $n$ si moltiplica per $16$, quindi come $(\log n)/\pi$, e la @prop:bv-mesh-limit conferma che non hanno limite finito.

::: check chk:bv-variation
1. Trova $V_{-1}^{2}(f)$ per $f(x) = x^2$.
2. Sia $f$ uguale a $0$ su $[0, 1)$ e a $1$ su $[1, 2]$, e sia $g = f$ tranne che $g(1) = 3$. Trova $V_0^2(f)$ e $V_0^2(g)$.
3. Dimostra che $V_a^b(f) = 0$ esattamente quando $f$ è costante.
:::
