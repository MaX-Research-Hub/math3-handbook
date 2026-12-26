---
title: Medie temporali
source: content/N10-dynamical-systems/11-ergodic-basics/01-erg-averages.md
source_hash: "30c290d0"
translator: agent
reviewed_by: ""
---

Nella @fig:erg-opening ogni curva è una media mobile di una funzione lungo un'orbita. In tutto il capitolo $X$ è uno spazio metrico compatto, $f \colon X \to X$ è continua e $C(X)$ è lo spazio delle funzioni reali continue su $X$ con la norma $\|\varphi\| = \max_X |\varphi|$.

::: definition def:erg-birkhoff-average (Media di Birkhoff)
Siano $\varphi \in C(X)$, $x \in X$ e $n \ge 1$. La **media di Birkhoff** di $\varphi$ lungo l'orbita di $x$ è
$$ A_n \varphi(x) = \frac1n \sum_{k=0}^{n-1} \varphi\bigl(f^k(x)\bigr) . $$ {#eq:erg-average}
Quando esiste il limite $\varphi^*(x) = \lim_{n \to \infty} A_n \varphi(x)$, è la [media temporale]{.idx} di $\varphi$ in $x$.
:::

Ogni $A_n$ è lineare in $\varphi$, $|A_n \varphi(x)| \le \|\varphi\|$, e $A_n 1 = 1$. Dalla somma seguono subito due fatti:
$$ A_n(\varphi \circ f)(x) - A_n \varphi(x) = \frac{\varphi(f^n x) - \varphi(x)}{n} , \qquad \bigl| A_n(\varphi \circ f) - A_n \varphi \bigr| \le \frac{2 \|\varphi\|}{n} . $$ {#eq:erg-shift}
Quindi una media temporale non cambia lungo un'orbita: $\varphi^*(f x) = \varphi^*(x)$ ogni volta che uno dei due membri esiste.

Sulla circonferenza $\mathbb{S} = \mathbb{R}/\mathbb{Z}$ le funzioni $e_k(x) = e^{2\pi i k x}$, $k \in \mathbb{Z}$, danno formule esplicite per le medie della rotazione $R_\alpha(x) = x + \alpha$. Qui ammettiamo $\varphi$ complessa, con la stessa definizione. Per $k \ne 0$ e $\alpha$ irrazionale, $e_k(x + j\alpha) = e_k(x) \, \omega^j$ con $\omega = e^{2\pi i k \alpha} \ne 1$, e la somma geometrica dà
$$ A_n e_k(x) = \frac{e_k(x)}{n} \, \frac{\omega^n - 1}{\omega - 1} , \qquad \bigl| A_n e_k(x) \bigr| \le \frac{2}{n \, |\omega - 1|} = \frac{1}{n \, |\sin \pi k \alpha|} . $$ {#eq:erg-rotation-sum}
Per $\varphi(x) = \cos 2\pi x$, parte reale di $e_1$, e per il numero aureo $\alpha = \frac{\sqrt5 - 1}{2}$ la maggiorazione è $1.0729/n$. Le medie calcolate da $x = 0$ sono $0.0112$ per $n = 10$, $-2.98 \times 10^{-5}$ per $n = 10^3$ e $1.50 \times 10^{-8}$ per $n = 10^6$. Ogni punto di partenza dà il limite $0 = \int_0^1 \cos 2\pi x \, dx$, cioè la media nello spazio.

L'applicazione di raddoppio $D(x) = 2x \bmod 1$ si comporta diversamente. Nel punto fisso $0$ ogni media di $\cos 2\pi x$ è $1$. Sul $2$-ciclo $\{\frac13, \frac23\}$ vale $-\frac12$ per ogni $n$. Un punto le cui cifre binarie sono lunghi blocchi di zeri, alternati a blocchi più lunghi di $01$, ha medie che oscillano all'infinito tra valori vicini a $1$ e a $-\frac12$ (@exr:erg-doubling-many). L'orbita di $\sqrt2 - 1$, calcolata esattamente, dà $0.0103$ per $n = 10^4$, e la sua media sembra tendere a $0$.

Un'applicazione con punti fissi attrattivi dà una terza situazione. Sia $S(x) = x^2(3 - 2x)$ su $[0, 1]$. I suoi punti fissi sono $0$, $\frac12$ e $1$, con $S'(0) = S'(1) = 0$ e $S'(\frac12) = \frac32$. Le orbite da $[0, \frac12)$ tendono a $0$, quelle da $(\frac12, 1]$ tendono a $1$ (@fig:erg-two-integrals). Per $\varphi(x) = x$ la media da $0.45$ è $0.21283$ per $n = 10$ e $0.021283$ per $n = 100$. La somma dell'orbita converge, quindi la media decresce come $2.128/n$. Da $0.55$ la media è $0.97872$ per $n = 100$ e tende a $1$. La media temporale esiste in ogni punto e dipende da quale parte di $\frac12$ sta il punto.

::: figure fig:erg-two-integrals {fig=n10-erg-two-integrals panels=2 width=1.0}
(a)~L'applicazione $S(x) = x^2(3 - 2x)$ con le ragnatele da $0.45$ e $0.55$. (b)~Le medie di $\varphi(x) = x$ lungo le due orbite per $n \le 100$; valgono $0.021283$ e $0.97872$ per $n = 100$.
:::

L'applicazione logistica $L(x) = 4x(1 - x)$ è caotica, eppure le sue medie si stabilizzano. Da $x = 0.3$ le medie di $\cos 2\pi x$ sono $0.2408$, $0.2868$, $0.3010$ e $0.30413$ per $n = 10$, $10^3$, $10^4$ e $10^6$, e le medie di $x$ arrivano a $0.50008$ per $n = 10^6$. La @fig:erg-histogram spiega i due numeri. La frazione dei primi $10^6$ punti in ognuno dei $40$ intervalli segue la densità
$$ \rho(x) = \frac{1}{\pi \sqrt{x(1 - x)}} , \qquad 0 < x < 1 , $$ {#eq:erg-logistic-density}
con uno scarto al più dell'$1.4$ per cento su ogni intervallo. Quindi la media di $\varphi$ dovrebbe essere $\int_0^1 \varphi \rho \, dx$. Per $\varphi(x) = x$ questa vale $\frac12$ per simmetria. Per $\cos 2\pi x$ la sostituzione $x = \sin^2(\pi y/2)$ dà $\int_0^1 \cos(\pi(1 - \cos \pi y)) \, dy = -J_0(\pi) = 0.30424$, con $J_0$ funzione di Bessel. La @sec:erg-invariant-integrals dimostra il ruolo di $\rho$.

::: figure fig:erg-histogram {fig=n10-erg-histogram panels=1 width=1.0}
L'istogramma dei primi $10^6$ punti dell'orbita di $0.3$ rispetto a $L$, in $40$ intervalli e con area totale $1$, sotto la densità $1/(\pi \sqrt{x(1-x)})$. Ogni barra differisce al più dell'$1.4$ per cento dalla media della densità sul suo intervallo.
:::

::: pitfall pit:erg-float-orbit
Un'orbita in virgola mobile di $L$ non è l'orbita di $0.3$. Gli errori raddoppiano a ogni passo, quindi dopo circa $50$ passi i punti calcolati non hanno più niente a che fare con quelli veri. L'istogramma descrive la pseudo-orbita calcolata. Segue $\rho$, come fanno anche le orbite vere di quasi ogni punto iniziale, e lo spiega l'ultima sezione. L'aritmetica esatta, come per l'applicazione di raddoppio nella @fig:erg-opening, costa un bit per passo.
:::

Le somme lunghe richiedono attenzione in virgola mobile. Aggiungere un termine piccolo a una somma grande fa perdere le ultime cifre binarie del termine, e su $10^6$ passi le perdite si accumulano. La somma compensata le conserva in una seconda variabile.

::: algorithm alg:erg-average (Medie di Birkhoff con somma compensata)
1. In ingresso: un'applicazione $f$, una funzione $\varphi$, un punto di partenza $x$ e punti di controllo crescenti $n_1 < n_2 < \cdots$.
2. Poni $s \leftarrow 0$, $c \leftarrow 0$, $k \leftarrow 0$.
3. Per ogni punto di controllo $n_j$, finché $k < n_j$: poni $v \leftarrow \varphi(x)$ e $t \leftarrow s + v$; aggiungi a $c$ i bit persi in $t$, cioè $(s - t) + v$ se $|s| \ge |v|$ e $(v - t) + s$ altrimenti.
4. Poi poni $s \leftarrow t$, $x \leftarrow f(x)$, $k \leftarrow k + 1$. Per $k = n_j$, in uscita: $(s + c)/n_j$.
:::

La funzione `Average` del pacchetto `ergodic` segue l'algoritmo.

```go file=examples/N10/ergodic/ergodic.go region=average
out := make([]float64, 0, len(checkpoints))
sum, comp := 0.0, 0.0
k := 0
for _, n := range checkpoints {
    for ; k < n; k++ {
        v := g(x)
        t := sum + v
        if math.Abs(sum) >= math.Abs(v) {
            comp += (sum - t) + v // the bits of v lost in t
        } else {
            comp += (v - t) + sum // the bits of sum lost in t
        }
        sum = t
        x = f(x)
    }
    out = append(out, (sum+comp)/float64(n))
}
return out
```

Il test usa la costante $0.1$, che non ha una forma binaria esatta. Con una somma semplice di $10^7$ copie il risultato differisce da $10^6$ di $1.61 \times 10^{-4}$, mentre la somma compensata dà $10^6$ fino all'ultimo bit.

::: check chk:erg-averages
1. Trova $A_n \varphi(0)$ per la rotazione $R_{1/4}$ e $\varphi(x) = \cos 2\pi x$, per ogni $n$.
2. Perché $A_n \varphi(x)$ lungo l'orbita di $0.45$ rispetto a $S$ decresce come $c/n$ invece di tendere a un numero positivo?
3. Ricava la maggiorazione dell'@eq:erg-rotation-sum da $|\omega - 1| = 2 |\sin \pi k \alpha|$.
:::
