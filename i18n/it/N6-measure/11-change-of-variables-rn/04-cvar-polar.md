---
title: Le coordinate polari e la sfera
source: content/N6-measure/11-change-of-variables-rn/04-cvar-polar.md
source_hash: "7c19daf0"
translator: agent
reviewed_by: ""
---

Nel piano, l'applicazione $P(r, \theta) = (r \cos\theta, r \sin\theta)$ è un diffeomorfismo di classe $C^1$ da $(0, \infty) \times (0, 2\pi)$ al piano privato della semiretta $\{ (x, 0) : x \ge 0 \}$, e $\det DP(r, \theta) = r$. La @fig:cvar-polar mostra una cella e la sua immagine. La semiretta è un insieme di misura nulla, quindi il @thm:cvar-change-of-variables e il teorema di Tonelli danno
$$ \int_{\mathbb{R}^2} f \, dm = \int_0^\infty \int_0^{2\pi} f(r \cos\theta, r \sin\theta) \, d\theta \; r \, dr $$ {#eq:cvar-polar-plane}
per ogni funzione misurabile $f \ge 0$ e ogni funzione integrabile $f$ su $\mathbb{R}^2$. In N2 abbiamo dimostrato questa formula per funzioni continue su regioni comprese tra due curve polari (@thm:polar-integral), e la formula in coordinate sferiche in $\mathbb{R}^3$ (@thm:spherical-integral). Qui $f$ può essere una qualsiasi funzione misurabile, e il teorema successivo fa lo stesso in ogni dimensione $n$.

::: figure fig:cvar-polar {fig=n6-cvar-polar width=0.9}
A sinistra: una griglia nel piano $(r, \theta)$ e la cella $W = [2, 2.5] \times [\frac{\pi}{4}, \frac{\pi}{3}]$, di area $0.5 \cdot \frac{\pi}{12} \approx 0.131$. A destra: le immagini tramite $P(r, \theta) = (r \cos\theta, r \sin\theta)$. Il settore $P(W)$ ha area $\frac{2.5^2 - 2^2}{2} \cdot \frac{\pi}{12} \approx 0.295$, che è l'area di $W$ moltiplicata per il raggio medio $2.25$.
:::

In $\mathbb{R}^n$ usiamo la sfera unitaria $S^{n-1} = \{ \xi \in \mathbb{R}^n : |\xi| = 1 \}$, con i suoi insiemi di Borel. Scriviamo $\omega_n = m(B(0, 1))$ per il [[unit-ball-volume|volume della palla unitaria]], che N2 ha calcolato con una ricorsione (@thm:volume-ball). Per la @prop:omeas-jordan la misura di Lebesgue della palla coincide con il suo contenuto di Jordan. Ciascun $x \ne 0$ si scrive come $x = r\xi$ con $r = |x| > 0$ e $\xi = x / |x| \in S^{n-1}$. Il cono su $A \subseteq S^{n-1}$ è $C_A = \{ r\xi : 0 < r < 1, \ \xi \in A \}$.

::: example ex:cvar-sector (Archi e settori)
Nel piano, sia $A$ l'arco della circonferenza unitaria con angoli in $(0, \theta)$, dove $0 < \theta \le 2\pi$. La sua lunghezza è $\theta$. Il cono $C_A$ è il settore aperto di raggio $1$ e angolo $\theta$, e l'@eq:cvar-polar-plane dà $m(C_A) = \int_0^1 \theta \, r \, dr = \frac{\theta}{2}$. Quindi la lunghezza di $A$ è $2 \, m(C_A)$.
:::

In $\mathbb{R}^n$ il fattore $2$ diventa $n$, come abbiamo trovato in N2 con gusci sottili (@rem:cov-sphere-area).

::: definition def:cvar-surface-measure (Misura superficiale)
La **misura superficiale** su $S^{n-1}$ è $\sigma(A) = n \, m(C_A)$ per gli insiemi di Borel $A \subseteq S^{n-1}$.
:::

L'applicazione $x \mapsto (|x|, x / |x|)$ è continua, quindi $C_A$ è un insieme di Borel. Insiemi disgiunti $A$ hanno coni disgiunti, quindi $\sigma$ è una misura, e $\sigma(S^{n-1}) = n \, m(B(0, 1) \setminus \{0\}) = n \omega_n$. Per $n = 2$, l'@ex:cvar-sector mostra che $\sigma$ è la lunghezza degli archi.

Il teorema successivo, l'**integrazione in coordinate polari**, scompone un integrale su $\mathbb{R}^n$ in un integrale sul raggio e un integrale sulla sfera.

::: theorem thm:cvar-polar (Integrazione in coordinate polari)
Per ogni funzione di Borel $f : \mathbb{R}^n \to [0, \infty]$,
$$ \int_{\mathbb{R}^n} f \, dm = \int_0^\infty \Big( \int_{S^{n-1}} f(r\xi) \, d\sigma(\xi) \Big) r^{n-1} \, dr . $$ {#eq:cvar-polar}
Lo stesso vale per ogni funzione di Borel integrabile $f$. La misura $\sigma$ è invariante per rotazioni: $\sigma(R(A)) = \sigma(A)$ per ogni operatore lineare $R$ con $|Rx| = |x|$ per ogni $x$.
:::

::: proof
La dimostrazione ha tre passi. Prima trasportiamo $m$ su $(0, \infty) \times S^{n-1}$. Poi mostriamo che coincide con una misura prodotto, con una verifica sugli insiemi $[a, b) \times A$ e l'unicità delle misure. Infine applichiamo il teorema di Tonelli al prodotto.

Sia $\Pi(x) = (|x|, x / |x|)$ su $\mathbb{R}^n \setminus \{0\}$, un omeomorfismo su $(0, \infty) \times S^{n-1}$ con inversa $(r, \xi) \mapsto r\xi$. Sia $\mathcal{A}$ il prodotto delle σ-algebre di Borel di $(0, \infty)$ e $S^{n-1}$. Poiché $\Pi$ è continua, la misura immagine $\mu = \Pi_* m$ è definita su $\mathcal{A}$ (@def:mfn-image). Sia $\rho$ la misura su $(0, \infty)$ definita da $\rho(I) = \int_I r^{n-1} \, dr$.

Per $0 < a < b$ e un insieme di Borel $A \subseteq S^{n-1}$, l'insieme $\Pi^{-1}([a, b) \times A)$ è $b C_A \setminus a C_A$. Per la @prop:omeas-dilation,
$$ \mu([a, b) \times A) = (b^n - a^n) \, m(C_A) = \frac{b^n - a^n}{n} \, \sigma(A) = (\rho \otimes \sigma)([a, b) \times A) . $$
Questi insiemi formano un π-sistema che genera $\mathcal{A}$, e gli insiemi $[\frac1k, k) \times S^{n-1}$ hanno misura finita e crescono fino a tutto lo spazio. Per la @prop:salg-sigma-finite-uniqueness, $\mu = \rho \otimes \sigma$.

Ogni coordinata $r \xi_i$ dell'applicazione inversa è un prodotto di due funzioni $\mathcal{A}$-misurabili, quindi per la @prop:fub-borel-plane la funzione $F(r, \xi) = f(r\xi)$ è $\mathcal{A}$-misurabile. Il punto $0$ ha misura nulla, quindi per la @prop:lint-translation e il teorema di Tonelli
$$ \int_{\mathbb{R}^n} f \, dm = \int F \, d\mu = \int_0^\infty \int_{S^{n-1}} F(r, \xi) \, d\sigma(\xi) \, d\rho(r) , $$
che è l'@eq:cvar-polar per la @prop:radn-chain-rule. Per $f$ integrabile, si usano $f^+$ e $f^-$. Infine, $R(C_A) = C_{R(A)}$, quindi $\sigma(R(A)) = \sigma(A)$ per la @prop:cvar-rotation.
:::

::: definition def:cvar-radial (Funzione radiale)
Una funzione $f$ su $\mathbb{R}^n$ è **radiale** quando esiste una funzione $f_0$ su $(0, \infty)$ tale che $f(x) = f_0(|x|)$ per ogni $x \ne 0$.
:::

Per una funzione di Borel radiale $f \ge 0$ l'integrale interno nell'@eq:cvar-polar è $f_0(r) \, \sigma(S^{n-1})$, quindi
$$ \int_{\mathbb{R}^n} f \, dm = n \omega_n \int_0^\infty f_0(r) \, r^{n-1} \, dr . $$ {#eq:cvar-radial}

::: proposition prop:cvar-power-integrable (Potenze di $|x|$)
Sia $a \in \mathbb{R}$. La funzione $|x|^{-a}$ è integrabile sulla palla unitaria $B(0, 1)$ esattamente quando $a < n$, e in tal caso il suo integrale è $\frac{n \omega_n}{n - a}$. È integrabile su $\{ |x| > 1 \}$ esattamente quando $a > n$, e in tal caso il suo integrale è $\frac{n \omega_n}{a - n}$.
:::

::: proof
Per l'@eq:cvar-radial l'integrale sulla palla è $n \omega_n \int_0^1 r^{n - 1 - a} \, dr$, che è finito esattamente quando $n - 1 - a > -1$. L'integrale su $\{ |x| > 1 \}$ è $n \omega_n \int_1^\infty r^{n - 1 - a} \, dr$, finito esattamente quando $n - 1 - a < -1$.
:::

Quindi $|x|^{-1}$ è integrabile intorno a $0$ nel piano, ma non sulla retta. Più spazio c'è intorno a $0$, più forte è la singolarità che si può integrare.

::: check chk:cvar-polar
1. Usa l'@eq:cvar-polar-plane per calcolare l'area del disco di raggio $R$.
2. Per quali valori di $a$ la funzione $|x|^{-a}$ è integrabile su tutto $\mathbb{R}^n$?
3. Calcola $\sigma(A)$ per la semisfera $A = \{ \xi \in S^{n-1} : \xi_n > 0 \}$.
:::
