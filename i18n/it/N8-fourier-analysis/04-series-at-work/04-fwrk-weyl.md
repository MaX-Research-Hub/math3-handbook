---
title: Il teorema di equidistribuzione di Weyl
source: content/N8-fourier-analysis/04-series-at-work/04-fwrk-weyl.md
source_hash: "0b44c86a"
translator: agent
reviewed_by: ""
---

Questa sezione trasforma i conteggi della Sezione 4.1 in un teorema. Lo strumento è il teorema di Fejér, che permette di controllare una successione con le onde $e^{2\pi i k x}$ invece che con gli intervalli. In questa sezione le funzioni hanno periodo $1$ e $x - \lfloor x \rfloor$ è la parte frazionaria di $x$.

## Il criterio

::: definition def:fwrk-uniform-distribution (Distribuzione uniforme modulo 1)
Una successione $x_1, x_2, \dots$ di numeri reali è uniformemente distribuita modulo $1$ se per ogni $0 \le a < b \le 1$,
$$ \lim_{N \to \infty} \frac{1}{N} \, \# \{ 1 \le n \le N : x_n - \lfloor x_n \rfloor \in [a, b) \} = b - a . $$
:::

::: lean def:fwrk-uniform-distribution
:::

Ogni intervallo riceve la quota di termini che corrisponde alla sua lunghezza.

::: theorem thm:fwrk-weyl-criterion (Criterio di Weyl) {lean="none: Mathlib has no uniform distribution modulo 1 and no Weyl criterion"}
Per una successione $x_1, x_2, \dots$ di numeri reali le condizioni seguenti sono equivalenti.

1. La successione è uniformemente distribuita modulo $1$.
2. Per ogni $f : \mathbb{R} \to \mathbb{C}$ continua di periodo $1$, $\frac{1}{N} \sum_{n=1}^{N} f(x_n) \to \int_0^1 f(x) \, dx$.
3. Per ogni intero $k \ne 0$, $\frac{1}{N} \sum_{n=1}^{N} e^{2\pi i k x_n} \to 0$.
:::

::: proof
Scrivi $\operatorname{av}_N(f) = \frac{1}{N} \sum_{n \le N} f(x_n)$ e $I(f) = \int_0^1 f$. Entrambe sono lineari in $f$ e monotone per $f$ reale, e $|\operatorname{av}_N(f)| \le \sup |f|$ e $|I(f)| \le \sup |f|$.

(1) implica (2). Basta considerare $f$ reale. Per una funzione $s$ di periodo $1$, costante su ogni intervallo $[\frac{j}{m}, \frac{j+1}{m})$, la condizione (1) e la linearità danno $\operatorname{av}_N(s) \to I(s)$, poiché $s(x_n)$ dipende solo da $x_n - \lfloor x_n \rfloor$. Sia $\varepsilon > 0$. La funzione $f$ è uniformemente continua su $[0, 1]$ per il @thm:heine-cantor, e quindi su $\mathbb{R}$ per periodicità. Scegli $m$ tale che $|f(x) - f(y)| < \varepsilon$ ogni volta che $|x - y| \le \frac1m$, e poni $s = f(\frac jm)$ su $[\frac jm, \frac{j+1}{m})$. Allora $|f - s| < \varepsilon$ ovunque, quindi
$$ |\operatorname{av}_N(f) - I(f)| \le |\operatorname{av}_N(f - s)| + |\operatorname{av}_N(s) - I(s)| + |I(s - f)| < 2\varepsilon + |\operatorname{av}_N(s) - I(s)| . $$
L'ultimo termine tende a $0$, ed $\varepsilon$ è arbitrario.

(2) implica (3). Prendi $f(x) = e^{2\pi i k x}$, il cui integrale su $[0, 1]$ è $0$ per $k \ne 0$.

(3) implica (2). Per un polinomio trigonometrico $P(x) = \sum_{|k| \le K} a_k e^{2\pi i k x}$, la condizione (3) dà $\operatorname{av}_N(P) \to a_0 = I(P)$. Sia $f$ continua di periodo $1$ e sia $\varepsilon > 0$. La funzione $g(\theta) = f(\theta/2\pi)$ è continua su $\mathbb{T}$, e per il @thm:fejr-fejer le sue medie di Fejér convergono a $g$ uniformemente. Una media di Fejér di $g$ è un polinomio trigonometrico in $\theta$. Sostituendo $\theta = 2\pi x$ si ottiene un polinomio trigonometrico $P$ con $|f - P| < \varepsilon$ ovunque. La stima della prima implicazione, con $P$ al posto di $s$, completa la dimostrazione.

(2) implica (1). Fissa $0 \le a < b \le 1$ e $\varepsilon > 0$. Il caso $a = 0$, $b = 1$ è banale, quindi sia $b - a < 1$. Sia $E$ l'insieme dei punti $x$ con $x - \lfloor x \rfloor \in [a, b)$, e $\chi$ la sua funzione indicatrice. Sia $d_+(x)$ la distanza di $x$ da $E$, e $d_-(x)$ la distanza di $x$ dal complementare dell'interno di $E$. Poni
$$ g_+ = \max\Big(0, 1 - \frac{d_+}{\varepsilon}\Big) , \qquad g_- = \min\Big(1, \frac{d_-}{\varepsilon}\Big) . $$
Le funzioni distanza sono continue, e queste hanno periodo $1$. Allora $g_- \le \chi \le g_+$, $g_+ = 0$ a distanza almeno $\varepsilon$ da $E$, e $g_- = 1$ su $[a + \varepsilon, b - \varepsilon]$. Quindi $I(g_+) \le b - a + 2\varepsilon$ e $I(g_-) \ge b - a - 2\varepsilon$. Per monotonia, $\operatorname{av}_N(g_-) \le \frac1N \# \{ n \le N : x_n \in E \} \le \operatorname{av}_N(g_+)$. Passando al limite per $N \to \infty$ e usando (2) per $g_\pm$, ogni punto limite del termine centrale appartiene a $[b - a - 2\varepsilon, b - a + 2\varepsilon]$. Poiché $\varepsilon$ è arbitrario, la proporzione tende a $b - a$.
:::

L'equivalenza tra (1) e (3) è il **criterio di Weyl** [@weyl1916]. Sostituisce infiniti intervalli con una quantità numerabile di somme, e ogni somma si può stimare con l'algebra.

## Multipli di un numero

::: theorem thm:fwrk-equidistribution (Equidistribuzione dei multipli) {lean="none: Mathlib has no uniform distribution modulo 1 of sequences"}
La successione $x_n = n\alpha$ è uniformemente distribuita modulo $1$ esattamente quando $\alpha$ è irrazionale.
:::

::: proof
Sia $\alpha$ irrazionale e $k \ne 0$. Allora $k\alpha$ non è un intero, quindi $r = e^{2\pi i k \alpha} \ne 1$. La somma geometrica dà
$$ \Big| \frac1N \sum_{n=1}^{N} e^{2\pi i k n \alpha} \Big| = \frac{1}{N} \Big| r \, \frac{r^N - 1}{r - 1} \Big| \le \frac{2}{N |r - 1|} = \frac{1}{N |\sin \pi k \alpha|} , $$ {#eq:fwrk-geometric}
che tende a $0$. Per il @thm:fwrk-weyl-criterion la successione è uniformemente distribuita. Viceversa, sia $\alpha = p/q$ con $p$ e $q \ge 1$ interi. Allora ogni parte frazionaria $n\alpha - \lfloor n\alpha \rfloor$ è uno dei numeri $0, \frac1q, \dots, \frac{q-1}{q}$. L'intervallo $[\frac{1}{2q}, \frac1q)$ di lunghezza $\frac{1}{2q}$ non ne contiene nessuno.
:::

Per $\alpha = \sqrt2$, $N = 1000$ e $k = 1$, la media in (3) ha valore assoluto $0.00064$, e la stima nell'@eq:fwrk-geometric è $0.00104$. La stima cresce quando $k\sqrt2$ è vicino a un intero: per $k = 12$, $12\sqrt2 = 16.97$, la media è $0.01062$ e la stima $0.01083$. Delle prime $10^6$ parti frazionarie, esattamente $500002$ cadono in $[0, \frac12)$.

Weyl dimostrò molto di più nel 1916. Il risultato seguente è enunciato senza dimostrazione.

::: proposition prop:fwrk-polynomial-sequences (Successioni polinomiali) {lean="none: Mathlib has no uniform distribution modulo 1 and no Weyl differencing"}
Sia $p(x) = a_d x^d + \dots + a_1 x + a_0$ un polinomio a coefficienti reali, e sia almeno uno tra $a_1, \dots, a_d$ irrazionale. Allora la successione $p(1), p(2), \dots$ è uniformemente distribuita modulo $1$ [@weyl1916].
:::

Per $p(x) = \alpha x^2$ le medie in (3) non sono più somme geometriche. La dimostrazione moderna usa il teorema delle differenze di van der Corput [@kuipers1974, Capitolo 1], applicato nell'@exr:fwrk-squares.

::: algorithm alg:fwrk-equidistribution (Conteggi e somme di Weyl dei multipli)
1. in ingresso un reale $\alpha$, un intervallo $[a, b) \subset [0, 1)$, una lunghezza $N$ e una frequenza massima $K$
2. $c \leftarrow 0$ e $S_k \leftarrow 0$ per $1 \le k \le K$
3. per $n = 1, \dots, N$: $x \leftarrow n\alpha - \lfloor n\alpha \rfloor$; se $a \le x < b$ allora $c \leftarrow c + 1$; per ogni $k$, $S_k \leftarrow S_k + e^{2\pi i k x}$
4. restituisci $c$ e $|S_k|/N$ per $1 \le k \le K$
:::

```go file=examples/N8/heat/heat.go region=equidistribution
count := 0
sums := make([]complex128, k+1)
for n := 1; n <= length; n++ {
    x := float64(n) * alpha
    x -= math.Floor(x)
    if a <= x && x < b {
        count++
    }
    for j := 1; j <= k; j++ {
        sums[j] += cmplx.Exp(complex(0, 2*math.Pi*float64(j)*x))
    }
}
```

## Prime cifre delle potenze di due

Le potenze $2, 4, 8, 16, 32, 64, 128, 256, 512, 1024$ iniziano con $1$ tre volte su dieci. Tra le prime $1000$ potenze, $301$ iniziano con $1$.

::: corollary cor:fwrk-benford (Prime cifre delle potenze di due) {lean="none: Mathlib has no uniform distribution modulo 1"}
Per ogni cifra $d \in \{1, \dots, 9\}$, la proporzione di $n \le N$ per cui $2^n$ inizia con $d$ tende a $\log_{10}(1 + \frac1d)$ per $N \to \infty$.
:::

::: proof
Il numero $2^n$ inizia con $d$ esattamente quando $d \cdot 10^m \le 2^n < (d + 1) 10^m$ per un certo intero $m \ge 0$. Passando ai logaritmi, questo significa $\log_{10} d \le n \log_{10} 2 - m < \log_{10}(d + 1)$. Entrambi gli estremi appartengono a $[0, 1]$, quindi $n \log_{10} 2 - m \in [0, 1)$, e questo impone $m = \lfloor n \log_{10} 2 \rfloor$. La condizione è allora che la parte frazionaria di $n \log_{10} 2$ appartenga a $[\log_{10} d, \log_{10}(d + 1))$. Il numero $\log_{10} 2$ è irrazionale. Infatti se $\log_{10} 2 = p/q$ con $p, q \ge 1$ interi, sarebbe $2^q = 10^p$, ma $5$ divide $10^p$ e non $2^q$. Per il @thm:fwrk-equidistribution la proporzione tende a $\log_{10}(d + 1) - \log_{10} d$.
:::

Per $d = 1$ il limite è $\log_{10} 2 = 0.30103$, e per $d = 9$ è $0.04576$. Benford trovò queste proporzioni in venti tabelle di dati, dai bacini dei fiumi ai numeri civici [@benford1938]. N10 chiama questa la legge di Benford e dimostra lo stesso risultato. La @fig:fwrk-digits mostra il meccanismo. Le parti frazionarie di $n \log_{10} 2$ si distribuiscono uniformemente su $[0, 1)$, e alla cifra $d$ spetta un intervallo di lunghezza $\log_{10}(1 + \frac1d)$.

::: figure fig:fwrk-digits {fig=n8-fwrk-digits panels=2 width=1.0}
(a)~Le parti frazionarie di $n \log_{10} 2$ per $n = 1, \dots, 60$ su $[0, 1)$, tagliate nei punti $\log_{10} d$ secondo gli intervalli delle cifre da $1$ a $9$. (b)~La proporzione di $n \le N$ per cui $2^n$ inizia con $1$, per $10 \le N \le 1000$ su scala logaritmica, con il limite $0.30103$. È $0.3$ per $N = 10$ e $N = 100$, e $0.301$ per $N = 1000$.
:::

::: check chk:fwrk-weyl
1. Perché la successione $x_n = 0.1 n$ non soddisfa la @def:fwrk-uniform-distribution? Trova un intervallo che non contiene nessun termine.
2. Dimostra che se $x_n$ è uniformemente distribuita modulo $1$, allora anche $x_n + c$ lo è per ogni reale $c$.
3. La parte frazionaria di $5 \log_{10} 2$ è $0.50515$. Con quale cifra inizia $2^5$? Controlla.
:::
