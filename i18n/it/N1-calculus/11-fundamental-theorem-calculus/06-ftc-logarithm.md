---
title: Il logaritmo come integrale
source: content/N1-calculus/11-fundamental-theorem-calculus/06-ftc-logarithm.md
source_hash: "4bd5ca6c"
translator: agent
reviewed_by: ""
---

La regola delle potenze dà una primitiva di $x^n$ per ogni intero $n \ne -1$: la funzione $x^{n+1}/(n+1)$. Per $n = -1$ questa formula divide per 0, e nessuna potenza di $x$ ha derivata $1/x$. La prima forma dà comunque una primitiva di $1/t$ su $(0, \infty)$. In questa sezione la studiamo usando solo gli strumenti di questo capitolo. Per $x > 0$ poniamo
$$ \ell(x) = \int_1^x \frac{dt}{t} , $$ {#eq:ftc-log}
con la convenzione sull'orientamento (@eq:ri-additivity-any-order) per $x < 1$. La @fig:ftc-log-area mostra $\ell(x)$ come un'area. Per $x > 1$ è l'area sotto il grafico di $1/t$ da 1 a $x$. Per $0 < x < 1$ è l'opposto dell'area da $x$ a 1.

::: figure fig:ftc-log-area {fig=n1-ftc-log-area width=0.8}
Il grafico di $y = 1/t$ su $[0.25, 4]$. La regione da 1 a $x = 2.5$ ha area $\ell(2.5) \approx 0.9163$. La regione grigia da $0.4$ a 1 ha la stessa area, quindi $\ell(0.4) \approx -0.9163$. L'uguaglianza non è casuale, poiché $0.4 = 1/2.5$.
:::

## Le regole del logaritmo

Dimostriamo che $\ell$ trasforma i prodotti in somme. La dimostrazione usa una dilatazione dell'asse. La funzione $t = a s$ porta l'intervallo $[1, b]$ su $[a, ab]$. Moltiplica ogni larghezza per $a$ e divide ogni altezza di $1/t$ per $a$, così conserva ogni area, come mostra la @fig:ftc-log-product con i rettangoli.

::: figure fig:ftc-log-product {fig=n1-log-product width=1}
(a) La regione sotto $1/t$ da 1 a $b = 2$, con i rettangoli della somma inferiore per 8 pezzi uguali. (b) La regione da $a = 1.5$ a $ab = 3$, con i rettangoli della somma inferiore per 8 pezzi uguali. Ogni rettangolo in (b) è l'immagine di un rettangolo in (a), largo $1.5$ volte e alto $1.5$ volte meno. Quindi le due somme inferiori sono uguali, e lo sono anche le due somme superiori e le due aree.
:::

::: proposition prop:ftc-log-properties (Le regole del logaritmo)
La funzione $\ell : (0, \infty) \to \mathbb{R}$ dell'@eq:ftc-log ha le seguenti proprietà.

1. $\ell(1) = 0$, e $\ell$ è derivabile su $(0, \infty)$ con $\ell'(x) = 1/x$.
2. $\ell$ è strettamente crescente.
3. $\ell(ab) = \ell(a) + \ell(b)$ per ogni $a, b > 0$.
4. $\ell(1/a) = -\ell(a)$, e $\ell(a^n) = n \, \ell(a)$ per ogni $a > 0$ e ogni intero $n$.
5. $\tfrac12 \le \ell(2) \le 1$, e $\ell$ ha per immagine tutto $\mathbb{R}$.
:::

::: proof
1. $\ell(1) = \int_1^1 dt/t = 0$. Sia $x > 0$ e prendiamo $0 < c < \min(1, x)$ e $d > \max(1, x)$. La funzione $1/t$ è continua su $[c, d]$. Su $[c, d]$ la funzione $\ell$ è la funzione integrale con punto base $c$ meno la costante $\int_c^1 dt/t$, quindi il @cor:ftc-continuous dà $\ell'(x) = 1/x$.
2. Sia $0 < x < y$. Su $[x, y]$ si ha $1/t \ge 1/y$, quindi l'@eq:ri-integral-bounds dà $\ell(y) - \ell(x) = \int_x^y dt/t \ge (y - x)/y > 0$.
3. Fissiamo $a > 0$. Per l'additività, $\ell(ab) = \ell(a) + \int_a^{ab} dt/t$. La dilatazione del @cor:ftc-linear-substitution con $c = a$, applicata a $f(u) = 1/u$ su $(0, \infty)$, dà
$$ \int_1^b \frac{ds}{a s} = \frac1a \int_a^{ab} \frac{du}{u} . $$
Moltiplichiamo per $a$: $\int_a^{ab} du/u = \int_1^b ds/s = \ell(b)$. Quindi $\ell(ab) = \ell(a) + \ell(b)$.
4. Per il punto 3, $0 = \ell(1) = \ell(a \cdot \tfrac1a) = \ell(a) + \ell(1/a)$. Per $n \ge 1$, il punto 3 e l'induzione danno $\ell(a^n) = \ell(a^{n-1}) + \ell(a) = n \, \ell(a)$, e $\ell(a^0) = \ell(1) = 0$. Per $n < 0$, $\ell(a^n) = -\ell(a^{-n}) = n \, \ell(a)$.
5. Su $[1, 2]$ si ha $\tfrac12 \le 1/t \le 1$, quindi $\tfrac12 \le \ell(2) \le 1$ per l'@eq:ri-integral-bounds. Sia $y \in \mathbb{R}$ e prendiamo un intero $n$ con $n \ge 2|y|$. Allora $\ell(2^n) = n \, \ell(2) \ge n/2 \ge y$ e $\ell(2^{-n}) = -n \, \ell(2) \le -n/2 \le y$. La funzione $\ell$ è continua su $[2^{-n}, 2^n]$, quindi il teorema dei valori intermedi (@thm:intermediate-value) dà un $x$ in quell'intervallo con $\ell(x) = y$.
:::

::: lean prop:ftc-log-properties
:::

Una seconda dimostrazione del punto 3 usa le derivate. La funzione $h(x) = \ell(a x) - \ell(x)$ ha derivata $a \cdot \frac{1}{ax} - \frac1x = 0$ su $(0, \infty)$, per la regola della catena. Quindi $h$ è costante (@prop:zero-derivative-constant), e $h(x) = h(1) = \ell(a)$. L'@exr:ftc-log-characterization usa questa idea per dimostrare che le regole della proposizione determinano $\ell$ a meno di un fattore.

Per i punti 2 e 5, $\ell$ è una funzione strettamente crescente da $(0, \infty)$ su tutto $\mathbb{R}$. Quindi esiste esattamente un numero $e$ con $\ell(e) = 1$. Poiché $\ell(2) \le 1$ e $\ell(4) = 2\ell(2) \ge 1$, il numero $e$ appartiene a $[2, 4]$. Il Capitolo 16 definisce la funzione esponenziale tramite la sua serie e il logaritmo naturale $\ln$ come sua inversa. Lì si dimostra che $\ln = \ell$, e che $e = \exp(1) \approx 2.71828$. Fino ad allora usiamo solo le proprietà che questa sezione dimostra.

## Valori tramite somme

La funzione $1/t$ decresce su $[1, x]$ per $x > 1$. Prendi la partizione di $[1, x]$ in $n$ pezzi uguali di ampiezza $h = (x - 1)/n$. Sul $k$-esimo pezzo l'estremo inferiore dei valori è il valore nell'estremo destro, e l'estremo superiore è il valore nell'estremo sinistro. Il programma calcola entrambe le somme con l'aritmetica esatta dei razionali.

```go file=examples/N1/logarithm/logarithm.go region=bounds
one := big.NewRat(1, 1)
h := new(big.Rat).Sub(x, one)
h.Quo(h, big.NewRat(int64(n), 1)) // the width of each piece
lower, upper = new(big.Rat), new(big.Rat)
t := new(big.Rat).Set(one) // the left end of the current piece
for k := 1; k <= n; k++ {
    upper.Add(upper, new(big.Rat).Inv(t)) // M_k = 1/x_{k-1}
    t.Add(t, h)
    lower.Add(lower, new(big.Rat).Inv(t)) // m_k = 1/x_k
}
lower.Mul(lower, h)
upper.Mul(upper, h)
return lower, upper
```

La differenza è una somma telescopica, come nella dimostrazione del @thm:monotone-integrable, e vale
$$ U - L = h \Big( 1 - \frac1x \Big) = \frac{(x - 1)(1 - 1/x)}{n} . $$
Per $x = 2$ la differenza è $1/(2n)$. La tabella dà le due somme, arrotondate a sei cifre.

| $n$ | somma inferiore | somma superiore | differenza |
|---:|---:|---:|---:|
| 10 | 0.668771 | 0.718771 | 0.05 |
| 100 | 0.690653 | 0.695653 | 0.005 |
| 1000 | 0.692897 | 0.693397 | 0.0005 |

Quindi $0.69289 < \ell(2) < 0.69340$. Il valore di $\ln 2$ nel Capitolo 16 è $0.693147$, che sta in questo intervallo. Per $x = 3$ e $n = 2$ le somme sono $\tfrac56$ e $\tfrac32$, e per $n = 4$ sono $\tfrac{19}{20}$ e $\tfrac{77}{60}$. Quindi $0.95 < \ell(3) < 1.284$. Con $n = 8$ la somma inferiore è $\tfrac15 + \tfrac16 + \dots + \tfrac1{12} \approx 1.0199$, quindi $\ell(3) > 1 = \ell(e)$, e $e < 3$.

Per $x = 2$ la somma inferiore con $n$ pezzi è
$$ \sum_{k=1}^{n} \frac1n \cdot \frac{1}{1 + k/n} = \sum_{k=1}^{n} \frac{1}{n + k} = \frac{1}{n + 1} + \frac{1}{n + 2} + \dots + \frac{1}{2n} . $$
Quindi queste somme di reciproci tendono a $\ell(2)$. È il limite dell'@ex:ri-limit-of-sum, dove il Capitolo 10 ha trovato l'integrale $\int_0^1 dx/(1 + x)$. Per la traslazione del @cor:ftc-linear-substitution con $d = 1$, quell'integrale è $\int_1^2 dt/t = \ell(2)$.

::: check chk:ftc-logarithm
1. Esprimi $\ell(12)$ in termini di $\ell(2)$ e $\ell(3)$, e anche $\ell(\tfrac{8}{9})$.
2. Calcola $\frac{d}{dx} \ell(x^2 + 1)$ per $x \in \mathbb{R}$.
3. Usa la tabella per dare un intervallo di lunghezza al massimo $0.002$ che contenga $\ell(4)$.
:::
