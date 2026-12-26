---
title: Esercizi
source: content/N10-dynamical-systems/11-ergodic-basics/exercises.md
source_hash: "7aad3760"
translator: agent
reviewed_by: ""
---

::: exercise exr:erg-periodic-average {level=1}
Sia $x$ un punto periodico di periodo $p$, e sia $J_x$ come nella @prop:erg-periodic-integral.

1. Dimostra che $A_{mp} \varphi(x) = J_x(\varphi)$ per ogni $m \ge 1$.
2. Trova $A_n \varphi(0)$ per ogni $n$, per la rotazione $R_{1/3}$ e $\varphi(x) = \cos 2\pi x$.
:::

::: exercise exr:erg-identity-integrals {level=1}
1. Trova tutti gli integrali invarianti dell'applicazione identità di un insieme finito $\{1, \ldots, m\}$.
2. Dimostra che ogni funzionale lineare $J \colon C(X) \to \mathbb{R}$ positivo con $J(1) = 1$ è un integrale invariante dell'identità di $X$. Quando l'identità è unicamente ergodica?
:::

::: exercise exr:erg-n-sevenths {level=1}
1. La successione $x_n = \frac n7 \bmod 1$ è equidistribuita?
2. Calcola $D_{70}^*$ per $x_1, \ldots, x_{70}$ con l'@eq:erg-sorted, e dimostra che $D_N^* \ge \frac1{14}$ per ogni $N \ge 1$.
:::

::: exercise exr:erg-benford-seven {level=2}
1. Dimostra che la frazione degli $n \le N$ per cui $2^n$ ha cifra iniziale $7$ tende a $\log_{10} \frac87 = 0.05799$. Il pacchetto ne conta $5797$ per $N = 10^5$. Trova il più piccolo $n$.
2. Trova il limite della frazione degli $n \le N$ per cui $2^n$ inizia con le due cifre $77$.
:::

::: exercise exr:erg-tent-average {level=2}
Sia $T(y) = 1 - |2y - 1|$ l'applicazione a tenda e $h(y) = \sin^2(\pi y/2)$.

1. Trova le medie di $\varphi(y) = y$ lungo l'orbita di $\frac15$.
2. Sia $y_k = T^k(y)$. Dimostra che le medie di $\varphi(x) = x$ lungo l'orbita di $h(y)$ rispetto a $L$ sono le medie di $h$ lungo l'orbita di $y$ rispetto a $T$.
3. Calcola l'orbita di $0.3$ rispetto a $T$ in virgola mobile. Perché arriva a $0$ dopo $55$ passi, e a che cosa tendono le sue medie?
:::

::: exercise exr:erg-unique-not-minimal {level=2}
1. Dimostra che $f(x) = x/2$ su $[0, 1]$ è unicamente ergodica, con l'integrale $\varphi \mapsto \varphi(0)$, e che $[0, 1]$ non è un insieme minimale.
2. Trova un esempio di omeomorfismo della circonferenza che sia unicamente ergodico e abbia uno e un solo punto fisso.
:::

::: exercise exr:erg-logistic-invariance {level=2}
Sia $\rho$ la densità dell'@eq:erg-logistic-density.

1. Dimostra che $\int_0^c \rho \, dx = \frac2\pi \arcsin \sqrt c$ per $0 \le c \le 1$.
2. Dimostra che $L^{-1}([0, c]) = [0, u] \cup [1 - u, 1]$ con $u = \frac12 (1 - \sqrt{1 - c})$, e che questo insieme ha la stessa massa di $[0, c]$ rispetto a $\rho$. Questo dimostra l'invarianza della @prop:erg-logistic-density per gli intervalli, senza l'applicazione a tenda.
:::

::: exercise exr:erg-doubling-many {level=2}
Siano $D(x) = 2x \bmod 1$ e $\varphi(x) = \cos 2\pi x$.

1. Dimostra che $D$ ha infiniti integrali invarianti.
2. Sia $x$ il numero con le cifre binarie $0^{m_1} (01)^{m_2} 0^{m_3} (01)^{m_4} \cdots$, dove $0^m$ è un blocco di $m$ zeri e $(01)^m$ sono $m$ copie di $01$. Dimostra che se $m_k$ cresce abbastanza in fretta, per esempio $m_k = k!$, allora $A_n \varphi(x)$ ha $\limsup$ uguale a $1$ e $\liminf$ uguale a $-\frac12$.
:::

::: exercise exr:erg-kac-two-state {level=2}
Prendi la catena dell'@ex:mk-two-state con $0 < a, b \le 1$, in modo che il primo stato passi al secondo con probabilità $a$ e il secondo passi al primo con probabilità $b$.

1. Per una catena che parte dal primo stato, trova la probabilità che il primo ritorno richieda esattamente $k$ passi, per ogni $k \ge 1$.
2. Dimostra che il tempo medio di ritorno è $1 + a/b = 1/q_1$, come dice il lemma di Kac.
:::

::: exercise exr:erg-sqrt-n {level=2}
1. Sia $0 \le a < b \le 1$. Dimostra che il numero di $n$ con $m^2 \le n < (m + 1)^2$ e $\sqrt n - m \in [a, b)$ è $2m(b - a) + O(1)$, con una costante che non dipende da $m$.
2. Deducine che $\sqrt n$ è equidistribuita modulo $1$, con $D_N^* = O(1/\sqrt N)$.
3. Dimostra che $\log n$ non è equidistribuita modulo $1$.
:::

::: exercise exr:erg-compute {level=2 compute=true}
Usa le funzioni `Average`, `Discrepancy`, `Rotation`, `LeadingDigits` e `LeadingDigitsLog` del pacchetto `ergodic`.

1. Calcola $N D_N^*$ per $k\alpha$, $k < N$, con $\alpha$ il numero aureo e $\alpha = \sqrt2$, per $N = 10, 10^2, \ldots, 10^5$. Quale cresce più in fretta, e come si comporta $N D_N^* / \log N$?
2. Conta le cifre iniziali di $2^n$ per $n \le 10^5$ con i due metodi e trova l'$n \ge 4$ per cui la parte frazionaria di $n \log_{10} 2$ è più vicina a un $\log_{10} d$.
3. Somma $10^7$ copie di $0.1$ con e senza somma compensata, e confronta le due somme con $10^6$.
:::

::: exercise exr:erg-lean {level=2 lean=true}
Mathlib definisce `birkhoffSum f g n x` come la somma di `g (f^[k] x)` per `k ∈ Finset.range n`, e `birkhoffAverage` come questa somma divisa per `n`. Sia `x` un punto fisso di `f`, cioè `Function.IsFixedPt f x`. Dimostra che `birkhoffSum f g n x = n • g x` per induzione su `n`, usando `birkhoffSum_succ_apply`. Poi trova il lemma `Function.IsFixedPt.birkhoffSum_eq` e verifica che dà lo stesso enunciato.
:::

::: exercise exr:erg-krylov-limits {level=3}
1. Dimostra di nuovo il @thm:erg-krylov-bogolyubov per $X = [0, 1]$, con i monomi $x^m$ al posto della successione densa del @cor:sw-separable.
2. Siano $\varphi \in C(X)$ e $x \in X$. Dimostra che ogni punto limite della successione $A_n \varphi(x)$ è $J(\varphi)$ per un integrale invariante $J$.
3. Deducine che, se tutti gli integrali invarianti coincidono su $\varphi$, allora $A_n \varphi$ converge in ogni punto.
:::

::: exercise exr:erg-strictly-ergodic {level=3}
Sia $f$ unicamente ergodica con integrale $J$.

1. Dimostra il @thm:erg-unique-uniform nella forma: per ogni $\varphi$ e $\varepsilon > 0$ esiste $N$ tale che $|A_n \varphi(x) - J(\varphi)| < \varepsilon$ per ogni $n \ge N$ e per ogni $x$.
2. Supponi che $J(\psi) > 0$ per ogni $\psi \ge 0$ non identicamente nullo. Dimostra che ogni orbita di $f$ è densa.
3. Dimostra il viceversa della parte 2: se ogni orbita è densa, allora $J(\psi) > 0$ per ogni $\psi \ge 0$ non identicamente nullo. Verifica che le due proprietà non valgono per l'applicazione dell'@exr:erg-unique-not-minimal.
:::

::: exercise exr:erg-weyl-torus {level=3}
1. Enuncia e dimostra il criterio di Weyl per le successioni nel toro $[0, 1)^2$, con le funzioni $e^{2\pi i (k x + l y)}$, $(k, l) \ne (0, 0)$.
2. Dimostra che $(n\alpha, n\beta)$ è equidistribuita nel toro se e solo se $k\alpha + l\beta$ non è un numero intero per ogni coppia di interi $(k, l) \ne (0, 0)$.
3. Deducine che l'orbita della @fig:erg-recurrence, con $\alpha = \sqrt2 - 1$ e $\beta = \sqrt3 - 1$, è densa, e che $(0, 0)$ è un punto ricorrente.
:::

::: exercise exr:erg-recurrence-proofs {level=3}
1. Dimostra la @prop:erg-minimal-exists senza il lemma di Zorn. Sia $U_1, U_2, \ldots$ una base numerabile di $X$. Costruisci insiemi chiusi invarianti annidati $Y_0 = X \supseteq Y_1 \supseteq \cdots$, dove $Y_m$ non incontra $U_m$ se qualche sottoinsieme non vuoto, chiuso e invariante di $Y_{m-1}$ non lo incontra.
2. Sia $M$ un insieme minimale, $x \in M$ e $U$ un aperto che incontra $M$. Dimostra che esiste $N$ tale che $M \subseteq U \cup f^{-1}(U) \cup \cdots \cup f^{-N}(U)$.
3. Deducine che tra due tempi $n$ consecutivi con $f^n(x) \in U$ passano al più $N + 1$ passi. Un punto di questo tipo si chiama uniformemente ricorrente.
:::

::: exercise exr:erg-weyl-paper {level=4 source=weyl1916}
Leggi la prima parte dell'articolo di Weyl del 1916.

1. Weyl dimostra il suo criterio con le funzioni $e^{2\pi i k x}$ e una stima dall'alto e dal basso con funzioni continue. Confronta il suo ragionamento con la dimostrazione del @thm:erg-weyl.
2. Weyl tratta i polinomi $p(n)$ per induzione sul grado, con un passaggio alle differenze. Svolgi in dettaglio il passo dal grado $1$ al grado $2$, e così completa lo schema per $n^2\alpha$ nella @sec:erg-weyl.
:::

::: exercise exr:erg-birkhoff-paper {level=4 source=birkhoff1927}
Leggi il Capitolo VII del libro di Birkhoff del 1927.

1. Birkhoff chiama un moto ricorrente quando ogni suo arco di una certa lunghezza passa a distanza minore di $\varepsilon$ da ogni punto del moto. Confronta questa nozione con la @def:erg-recurrent e con la parte 3 dell'@exr:erg-recurrence-proofs.
2. Segui la dimostrazione di Birkhoff che un insieme chiuso invariante contiene un insieme minimale, scritta prima del lemma di Zorn. Confrontala con la @prop:erg-minimal-exists e con la parte 1 dell'@exr:erg-recurrence-proofs.
:::
