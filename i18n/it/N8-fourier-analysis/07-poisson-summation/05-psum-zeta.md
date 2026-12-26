---
title: La funzione zeta e le somme di Gauss
source: content/N8-fourier-analysis/07-poisson-summation/05-psum-zeta.md
source_hash: "a85280c2"
translator: agent
reviewed_by: ""
---

Due risultati derivano dalla legge della funzione theta. Uno la usa sull'asse positivo, l'altro vicino ai punti dell'asse immaginario.

## L'equazione funzionale, riletta

N5, *Analisi complessa*, dimostra l'equazione funzionale $\Lambda(s) = \Lambda(1 - s)$ della funzione zeta (@thm:gz-functional-equation), dove $\Lambda(s) = \pi^{-s/2} \Gamma(\frac s2) \zeta(s)$. Non ripetiamo la dimostrazione, ma guardiamo il punto in cui entra in gioco la somma di Poisson. Per $\operatorname{Re} s > 1$, l'@eq:gz-riemann-integral dà $\Lambda(s) = \int_0^\infty \frac{\vartheta(t) - 1}{2} \, t^{s/2 - 1} \, dt$. Per $t \to \infty$ la funzione integranda decade esponenzialmente per ogni $s$. Per $t \to 0$ è dell'ordine di $t^{-1/2 + \operatorname{Re} s/2 - 1}$, che è integrabile solo per $\operatorname{Re} s > 1$. La legge $\vartheta(t) = t^{-1/2} \vartheta(\frac1t)$ trasforma la parte su $(0, 1)$ in $(1, \infty)$. Il risultato è l'@eq:gz-lambda, che è simmetrica rispetto a $s \mapsto 1 - s$.

I due poli di $\Lambda$ vengono dai termini con indice $0$ nella formula di Poisson. Il termine $n = 0$ è l'$1$ sottratto da $\vartheta$, e dà $-\frac1s$. Il termine $k = 0$ è $t^{-1/2} = \hat f(0)$, e dà $\frac{1}{s - 1}$. Quindi il polo di $\zeta$ in $1$ viene dall'integrale della gaussiana. L'@exr:psum-zeta-general dimostra l'equazione funzionale a partire da una qualsiasi funzione di Schwartz pari.

## Una somma di Gauss

Sia $N \ge 1$ un intero. La somma di Gauss quadratica è
$$ G(N) = \sum_{n=0}^{N-1} e^{2\pi i n^2/N} . $$ {#eq:psum-gauss-def}
I suoi $N$ termini stanno sulla circonferenza unitaria. Per $N = 5$ i quadrati modulo $5$ sono $0, 1, 4, 4, 1$, quindi $G(5) = 1 + 2 e^{2\pi i/5} + 2 e^{-2\pi i/5} = 1 + 4 \cos 72^\circ = \sqrt5 = 2.2360680$.

T1, *Teoria elementare dei numeri*, definisce, per un primo dispari $p$, la somma di Gauss con il simbolo di Legendre, $\sum_a \big( \frac ap \big) e^{2\pi i a/p}$. È lo stesso numero: $1 + \big( \frac ap \big)$ è il numero di $n$ modulo $p$ con $n^2 \equiv a$, e $\sum_a e^{2\pi i a/p} = 0$. T1 dimostra algebricamente che il suo quadrato è $p$ oppure $-p$. Quindi $G(p)$ è uno di due numeri, $\pm\sqrt p$ oppure $\pm i\sqrt p$. Trovare il segno è più difficile, e a Gauss servirono quattro anni. La somma di Poisson dimostra che è sempre quello positivo, come nella @fig:psum-gauss-sum.

::: figure fig:psum-gauss-sum {fig=n8-psum-gauss-sum width=0.95}
Le somme parziali di $G(p)$, collegate da passi di lunghezza $1$ a partire da $0$. (a) $p = 5$: il cammino termina in $\sqrt5 = 2.2361$ sull'asse reale. (b) $p = 13$: il cammino termina in $\sqrt{13} = 3.6056$. I passi per $n$ e $p - n$ sono uguali, quindi la seconda metà del cammino ripete la prima metà in ordine inverso.
:::

::: proposition prop:psum-gauss-sum (Il valore della somma di Gauss) {lean="none: Mathlib has the square of a Gauss sum but not the sign of the quadratic Gauss sum"}
Per ogni intero $N \ge 1$,
$$ G(N) = \frac{(1 + i)(1 + i^{-N})}{2} \, \sqrt N . $$ {#eq:psum-gauss-sum}
In particolare, per un primo dispari $p$, $G(p) = \sqrt p$ se $p \equiv 1 \pmod 4$ e $G(p) = i\sqrt p$ se $p \equiv 3 \pmod 4$.
:::

::: proof
L'idea è porre $z = \varepsilon - \frac{2i}{N}$ in $\vartheta(z) = z^{-1/2} \vartheta(\frac1z)$ e di confrontare i due membri per $\varepsilon \to 0$ dall'alto. La stima seguente serve a entrambi. Siano $q \ge 1$ e $b$ interi e sia $\operatorname{Re} w > 0$. Ponendo $x = \frac bq$ e $z = q^2 w$ nell'@eq:psum-theta-shift:
$$ \sum_{n \equiv b \; (q)} e^{-\pi w n^2} = \frac{1}{q\sqrt w} \, (1 + E), \qquad |E| \le 2 \sum_{k=1}^{\infty} e^{-\pi k^2 \rho/q^2}, \quad \rho = \operatorname{Re} \frac1w . $$ {#eq:psum-gauss-class}
La somma è estesa a tutti gli $n \in \mathbb{Z}$ in una classe modulo $q$. Se $q$ è fisso e $\rho \to \infty$, allora $E \to 0$.

Il primo membro. Poiché $n^2$ modulo $N$ dipende solo da $n$ modulo $N$, raggruppa i termini di $\vartheta(\varepsilon - \frac{2i}{N}) = \sum_n e^{-\pi\varepsilon n^2} e^{2\pi i n^2/N}$ secondo la classe $b$ di $n$, e usa l'@eq:psum-gauss-class con $q = N$ e $w = \varepsilon$:
$$ \sqrt\varepsilon \; \vartheta\Big( \varepsilon - \frac{2i}{N} \Big) = \sum_{b=0}^{N-1} e^{2\pi i b^2/N} \, \sqrt\varepsilon \sum_{n \equiv b \; (N)} e^{-\pi\varepsilon n^2} \to \frac{G(N)}{N} . $$

Il secondo membro. Poiché $z = -\frac{2i}{N} \big( 1 + \frac{iN\varepsilon}{2} \big)$, si ha
$$ \frac1z = \frac{iN}{2} \cdot \frac{1}{1 + iN\varepsilon/2} = \frac{iN}{2} + w, \qquad w = \frac{N^2\varepsilon/4}{1 + iN\varepsilon/2} . $$
Qui $\frac1w = \frac{4}{N^2\varepsilon} + \frac{2i}{N}$, quindi $\operatorname{Re} w > 0$ e $\rho = \frac{4}{N^2\varepsilon} \to \infty$. In $\vartheta(\frac1z) = \sum_n e^{-\pi i N n^2/2} e^{-\pi w n^2}$ il primo fattore dipende solo dalla parità di $n$. Per $n$ pari è $1$. Per $n$ dispari vale $n^2 \equiv 1 \pmod 8$, e il fattore è $e^{-\pi i N/2} = i^{-N}$. Quindi l'@eq:psum-gauss-class con $q = 2$ e $b = 0, 1$ dà
$$ \vartheta\Big( \frac1z \Big) = \frac{1}{2\sqrt w} \big( (1 + E_0) + i^{-N} (1 + E_1) \big), \qquad E_0, E_1 \to 0 . $$
Poiché $w/\varepsilon \to \frac{N^2}{4}$, $\sqrt\varepsilon \; \vartheta(\frac1z) \to \frac{1 + i^{-N}}{N}$. Infine $\frac1z \to \frac{iN}{2}$, e la radice con parte reale positiva di questo limite è $\sqrt{N/2} \; e^{\pi i/4} = \frac{1 + i}{2} \sqrt N$. Quindi
$$ \sqrt\varepsilon \; z^{-1/2} \, \vartheta\Big( \frac1z \Big) \to \frac{(1 + i)\sqrt N}{2} \cdot \frac{1 + i^{-N}}{N} . $$
I due limiti sono uguali, e moltiplicando per $N$ ottieni l'@eq:psum-gauss-sum. Per $p \equiv 1 \pmod 4$ il fattore è $\frac{(1 + i)(1 - i)}{2} = 1$, e per $p \equiv 3 \pmod 4$ è $\frac{(1 + i)^2}{2} = i$.
:::

La formula vale anche per $N$ pari. Per $N = 4m$ il fattore è $1 + i$, e per $N = 4m + 2$ è $0$.

::: algorithm alg:psum-gauss-sum (Somme parziali della somma di Gauss)
1. in ingresso un intero $N \ge 1$.
2. Poni $s = 0$. Per $n = 0, 1, \dots, N - 1$ calcola $r = n^2 \bmod N$ con numeri interi, aggiungi $\cos\frac{2\pi r}{N} + i \sin\frac{2\pi r}{N}$ a $s$ e memorizza $s$.
3. Restituisci l'elenco delle somme parziali. L'ultima è $G(N)$.
:::

```go file=examples/N8/poisson/poisson.go region=gauss
path := make([]complex128, N)
var s complex128
for n := range N {
    r := n * n % N
    sin, cos := math.Sincos(2 * math.Pi * float64(r) / float64(N))
    s += complex(cos, sin)
    path[n] = s
}
return path
```

La riduzione modulo $N$ mantiene l'angolo in $[0, 2\pi)$. Il programma dà $G(5) = 2.2360680$, $G(7) = 2.6457513 \, i$ e $G(13) = 3.6055513$, ed è d'accordo con l'@eq:psum-gauss-sum per ogni $N \le 200$ a meno di $10^{-11}$.

::: check chk:psum-zeta
1. Trova $G(8)$ con l'@eq:psum-gauss-sum, e controllalo con la definizione.
2. Nell'integrale per $\Lambda(s)$, quale potenza di $t$ sostituirebbe $t^{-1/2}$ vicino a $0$ se la somma fosse su $\mathbb{Z}^2$, con $\vartheta(t)^2$ al posto di $\vartheta(t)$?
3. Dimostra che $|G(N)|^2$ è $N$, $2N$, $N$ oppure $0$ quando $N$ è $1$, $0$, $3$ oppure $2$ modulo $4$.
:::
