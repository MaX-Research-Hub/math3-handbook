---
title: Esercizi
source: content/N10-dynamical-systems/10-chaos/exercises.md
source_hash: "d220be41"
translator: agent
reviewed_by: ""
---

::: exercise exr:chao-tripling-exponent {level=1}
Sia $E(x) = 3x \bmod 1$ sulla circonferenza.

1. Dimostra che ogni punto ha esponente di Ljapunov $\log 3$.
2. Adatta l'@ex:chao-doubling-entropy per dimostrare che $h(E) = \log 3$.
:::

::: exercise exr:chao-rotation-entropy {level=1}
1. Dimostra che $f(x) = x/2$ su $[0, 1]$ ha $d_n = d$, e deducine che $h(f) = 0$.
2. Dimostra che un'applicazione $f$ di uno spazio metrico compatto con $d(f(x), f(y)) \le d(x, y)$ per ogni $x, y$ ha $h(f) = 0$.
:::

::: exercise exr:chao-identity {level=1}
Quali delle tre condizioni della @def:chao-devaney valgono per queste applicazioni?

1. L'identità di $[0, 1]$.
2. La rotazione $R_{1/3}$ della circonferenza.
3. L'applicazione $x \mapsto 2x$ di $\mathbb{R}$.
:::

::: exercise exr:chao-exponent-periodic {level=1}
1. Trova l'esponente di Ljapunov di ogni punto fisso dell'applicazione a tenda e di $L(x) = 4x(1 - x)$.
2. Sia $\mu = 3.2$. Trova l'esponente del punto fisso $p_\mu$ e di' se è attrattivo.
3. Dimostra che un ciclo superstabile, cioè uno che contiene il punto di piega $\frac12$ di $f_\mu$, ha esponente $-\infty$ nel senso dell'@eq:chao-mean-log.
:::

::: exercise exr:chao-doubling-devaney {level=2}
Sia $D$ l'applicazione di raddoppio sulla circonferenza.

1. Dimostra che $D^n$ manda ogni arco $[j 2^{-n}, (j + 1) 2^{-n}]$ sulla circonferenza.
2. Deducine che $D$ è topologicamente transitiva e, con la @prop:orb-doubling-periodic, che $D$ è caotica nel senso di Devaney.
3. Trova un $\delta$ che vada bene nella definizione di dipendenza sensibile per $D$.
:::

::: exercise exr:chao-tent-laps {level=2}
1. Dimostra che $\ell(T^n) = 2^n$ per l'applicazione a tenda.
2. Sia $f$ unimodale con punto di piega $c$ e $f(c) \le c$. Dimostra che $\ell(f^n) = 2$ per ogni $n$, e deducine che $h(f) = 0$. Per quali $\mu$ questo vale per $f_\mu$?
3. Svolgi a mano l'@alg:chao-laps per $f_4$ per tre passi.
:::

::: exercise exr:chao-two-cycle-exponent {level=2}
Per $3 < \mu < 1 + \sqrt6$ l'applicazione logistica ha un $2$-ciclo attrattivo con moltiplicatore $5 - (\mu - 1)^2$ (@prop:logi-two-cycle).

1. Dimostra che il suo esponente di Ljapunov è $\frac12 \log |4 + 2\mu - \mu^2|$.
2. Trova i parametri per cui è $0$ e il parametro per cui è $-\infty$.
3. Confronta con la @fig:chao-lyapunov-logistic.
:::

::: exercise exr:chao-middle-half {level=2}
Togli la metà centrale aperta di $[0, 1]$, tieni $[0, \frac14]$ e $[\frac34, 1]$, e ripeti su ogni pezzo. Sia $C_{1/4}$ l'intersezione di tutti gli stadi.

1. Dimostra che $C_{1/4}$ è l'attrattore di $f_1(x) = x/4$ e $f_2(x) = x/4 + \frac34$.
2. Adatta la @prop:chao-box-cantor per dimostrare che $\dim_B C_{1/4} = \frac12$.
:::

::: exercise exr:chao-kaplan-yorke {level=2}
1. Calcola $D_{KY}$ per gli esponenti dell'applicazione del gatto, dell'applicazione di Hénon e del sistema di Lorenz dati nella @sec:chao-lyapunov.
2. Dimostra che $j \le D_{KY} < j + 1$ nell'@eq:chao-kaplan-yorke.
3. Un'applicazione del piano ha esponenti $\lambda_1 > 0 > \lambda_2$ con $\lambda_1 + \lambda_2 < 0$. Dimostra che $1 < D_{KY} < 2$. Che cosa dice $\lambda_1 + \lambda_2 < 0$ sulle aree?
:::

::: exercise exr:chao-henon-basics {level=2}
Sia $H$ l'applicazione di Hénon (@eq:chao-henon) con $b \ne 0$.

1. Dimostra che $H$ è una biiezione del piano con inversa $(x, y) \mapsto (y/b, \, x - 1 + a y^2/b^2)$.
2. Dimostra che $\det DH = -b$ in ogni punto, e deducine che $\lambda_1 + \lambda_2 = \log |b|$ per ogni orbita con esponenti.
3. Trova i punti fissi di $H$ per $a = 1.4$ e $b = 0.3$.
:::

::: exercise exr:chao-lyapunov-compute {level=2 compute=true}
Usa le funzioni `Lyapunov`, `LyapunovFlow` e `KaplanYorke` del pacchetto `chaos` (@alg:chao-lyapunov).

1. Calcola gli esponenti dell'applicazione di Hénon per $n = 10^3, 10^4, 10^5, 10^6$ passi. Quanto in fretta si stabilizzano, e quanto è vicino $\lambda_1 + \lambda_2$ a $\log 0.3$?
2. Calcola gli esponenti del sistema di Lorenz con i passi $h = 0.01$ e $0.005$ e i tempi $1000$ e $4000$. Quali cifre sono stabili?
3. Calcola $D_{KY}$ nei due casi, e confronta il valore per l'applicazione di Hénon con quello della @fig:chao-box-counting.
:::

::: exercise exr:chao-lean {level=2 lean=true}
In Lean, definisci l'applicazione $x \mapsto 2x$ di $\mathbb{R}$ con `def dbl (x : ℝ) : ℝ := 2 * x`. Dimostra che l'iterata $n$-esima ha derivata $2^n$ nel punto fisso $0$, cioè `HasDerivAt dbl^[n] (2 ^ n) 0`, con `HasDerivAt.iterate`. Poi dimostra che `dbl^[n] = fun x => 2 ^ n * x`, e deducine la stessa derivata in ogni punto. Quindi l'esponente di Ljapunov è $\log 2$ dappertutto.
:::

::: exercise exr:chao-banks-finite {level=3}
1. Sia $X$ un insieme finito con la metrica discreta, e sia $f$ una permutazione con un solo ciclo. Dimostra che $f$ è transitiva con punti periodici densi ma non ha dipendenza sensibile. Quale passo della dimostrazione del @thm:chao-banks non vale più?
2. Dimostra che $x \mapsto 2x$ su $(0, \infty)$ ha dipendenza sensibile, e che è coniugata a un'applicazione di $\mathbb{R}$ che non ce l'ha.
3. Dimostra che una coniugazione tra applicazioni di spazi metrici compatti conserva la dipendenza sensibile.
:::

::: exercise exr:chao-entropy-power {level=3}
1. Sia $(a_n)$ una successione reale con $a_{m+n} \le a_m + a_n$. Dimostra che $a_n/n \to \inf_n a_n/n$, che può essere $-\infty$.
2. Sia $f$ un'applicazione continua di uno spazio metrico compatto e sia $k \ge 1$. Dimostra che $h(f^k) = k \, h(f)$.
3. Deducine che l'applicazione logistica $f_\mu$ ha $h(f_\mu^2) = 2 h(f_\mu)$, e trova $h(L^3)$.
:::

::: exercise exr:chao-doubling-shadowing {level=3}
Sia $D$ l'applicazione di raddoppio sulla circonferenza.

1. Sia $(y_k)_{0 \le k \le N}$ una $\delta$-pseudo-orbita con $\delta < \frac18$. Scrivi $\tilde y_{k+1} = 2 \tilde y_k + e_k$ con $|e_k| \le \delta$, e dimostra che $u_k = \sum_{j \ge 0} 2^{-(j+1)} e_{k+j}$ dà un'orbita vera $\tilde y_k + u_k$ che la segue a distanza $\delta$.
2. Spiega perché l'orbita vera può non essere unica per una pseudo-orbita finita, e perché è unica per una pseudo-orbita con indici $k \ge 0$ quando $\delta$ è piccolo.
3. Un programma calcola $D$ in virgola mobile binaria. Che cosa calcola, e quale orbita vera segue il risultato?
:::

::: exercise exr:chao-entropy-factor {level=3}
1. Dimostra che l'applicazione a tenda soddisfa $T \circ T = T \circ D$, quindi $T$, come applicazione della circonferenza su $[0, 1]$, è una semiconiugazione da $D$ a $T$.
2. Dimostra che $h(T) \le \log 2$ con il @thm:chao-entropy-conjugacy.
3. Dimostra che le cifre binarie danno una semiconiugazione dallo shift completo su due simboli a $D$. È una coniugazione?
:::

::: exercise exr:chao-akm {level=4 source=adler1965}
Adler, Konheim e McAndrew definirono l'entropia con ricoprimenti aperti. Per un ricoprimento aperto finito $\mathcal{U}$ di uno spazio compatto $X$, sia $N(\mathcal{U})$ il minor numero di suoi insiemi che ricoprono $X$, e sia $\mathcal{U}_n$ il ricoprimento formato dagli insiemi $U_0 \cap f^{-1}(U_1) \cap \cdots \cap f^{-(n-1)}(U_{n-1})$ con $U_i \in \mathcal{U}$.

1. Dimostra che $\lim \frac1n \log N(\mathcal{U}_n)$ esiste, con l'@exr:chao-entropy-power.
2. Sia $h_{AKM}(f)$ l'estremo superiore di questi limiti su tutti i ricoprimenti aperti finiti. Dimostra che coincide con la @def:chao-entropy su uno spazio metrico compatto, usando ricoprimenti con palle e un numero di Lebesgue.
3. Ricava di nuovo il @thm:chao-entropy-conjugacy per le coniugazioni, senza metriche.
:::

::: exercise exr:chao-lorenz-paper {level=4 source=lorenz1963}
Leggi l'articolo di Lorenz del 1963.

1. Lorenz disegnò i massimi successivi di $z$, come nella @fig:chao-lorenz-map. Dimostra che un'applicazione continua di un intervallo con $|g'| > 1$ dove $g$ è derivabile, e con un numero finito di punti angolosi, non ha cicli attrattivi. Che cosa suggerisce questo sul sistema di Lorenz?
2. Lorenz fece i calcoli con passo $0.01$ con un metodo del secondo ordine. Ripeti la @fig:chao-opening con il metodo di Eulero e il passo $0.01$. Per quanto tempo i due metodi vanno d'accordo dalla stessa condizione iniziale?
3. Spiega con il @thm:chao-shadowing perché le sue figure potevano essere affidabili nonostante tutto, e perché il teorema non vale direttamente per il sistema di Lorenz.
:::
