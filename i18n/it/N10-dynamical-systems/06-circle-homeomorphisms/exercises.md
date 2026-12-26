---
title: Esercizi
source: content/N10-dynamical-systems/06-circle-homeomorphisms/exercises.md
source_hash: "04ab97bc"
translator: agent
reviewed_by: ""
---

::: exercise exr:rotn-rotation-of-rotation {level=1}
Sia $0 < \varepsilon \le 1/(8\pi)$ e $F(x) = x + \frac14 + \varepsilon \sin 8\pi x$.

1. Dimostra che $F$ è il sollevamento di un omeomorfismo $f$ della circonferenza, e che $F(x + \frac14) = F(x) + \frac14$.
2. Calcola l'orbita di $0$ e dimostra che $\rho(F) = \frac14$.
3. Dimostra che $\frac{1}{16}$ non è un punto periodico di $f$. Deduci che $f$ non è coniugato alla rotazione $R_{1/4}$, benché le due applicazioni abbiano lo stesso numero di rotazione.
:::

::: exercise exr:rotn-sine-lift {level=1}
Sia $F(x) = x + 0.1 \sin 2\pi x$.

1. Dimostra che $F$ è il sollevamento di un omeomorfismo $f$ della circonferenza, e trova i punti fissi di $f$ in $[0, 1)$.
2. Calcola $F'$ nei punti fissi e stabilisci quale punto fisso attira e quale respinge.
3. Trova $\rho(F)$ e descrivi $\omega(x)$ per ogni $x$, in accordo con la @prop:rotn-rational-limit.
:::

::: exercise exr:rotn-fixed-point {level=1}
Sia $F$ il sollevamento di un omeomorfismo della circonferenza.

1. Dimostra che $\min_x (F(x) - x) \le \rho(F) \le \max_x (F(x) - x)$.
2. Dimostra che se $F(x) > x$ per ogni $x$, allora $\rho(F) > 0$. (Suggerimento: $F(x) - x$ ha periodo $1$.)
3. Deduci dalla parte 2 e dal teorema dei valori intermedi (@thm:intermediate-value) che $\rho(F) = 0$ implica che $F$ ha un punto fisso. Questo è il caso $p/q = 0/1$ del @thm:rotn-rational.
:::

::: exercise exr:rotn-arnold-half {level=2}
Sia $F_{\omega, K}$ la famiglia di Arnold (@eq:rotn-arnold), con $0 \le K \le 1$.

1. Dimostra che $F_{1/2, K}(0) = \frac12$ e $F_{1/2, K}(\frac12) = 1$, e deduci che $\rho(F_{1/2, K}) = \frac12$.
2. Sia $S(x) = -x$. Dimostra che $S \circ F_{\omega, K} \circ S = F_{-\omega, K}$, e deduci che $\rho(F_{-\omega, K}) = -\rho(F_{\omega, K})$ e $\rho(F_{1 - \omega, K}) = 1 - \rho(F_{\omega, K})$.
3. Deduci che la lingua $T_{1/2}$ è simmetrica rispetto alla retta $\omega = \frac12$, e che $T_{2/3}$ è l'immagine speculare di $T_{1/3}$.
:::

::: exercise exr:rotn-rotations-conjugate {level=2}
1. Sia $S(x) = -x$. Dimostra che $S \circ R_\alpha \circ S^{-1} = R_{-\alpha}$.
2. Sia $h$ un omeomorfismo della circonferenza di grado $-1$ e $f$ un omeomorfismo della circonferenza. Dimostra che $h \circ f \circ h^{-1}$ è un omeomorfismo della circonferenza con numero di rotazione $-\rho(f)$. (Suggerimento: scrivi $h = (h \circ S) \circ S$.)
3. Deduci che $R_\alpha$ e $R_\beta$ sono coniugate con un omeomorfismo della circonferenza se e solo se $\beta \equiv \alpha$ oppure $\beta \equiv -\alpha \pmod 1$.
:::

::: exercise exr:rotn-tongue-half {level=2}
Sia $k = K/2\pi$ e $\omega = \frac12 + \delta$, e sia $F = F_{\omega, K}$ l'applicazione di Arnold (@eq:rotn-arnold).

1. Dimostra che $F^2(x) - x - 1 = 2\delta + k \sin a - k \sin(a + 2\pi\delta + 2\pi k \sin a)$ con $a = 2\pi x$.
2. Sviluppa al secondo ordine in $\delta$ e $k$, e dimostra che $F^2(x) - x - 1 = 2\delta - 2\pi k \delta \cos a - \pi k^2 \sin 2a$ a meno di termini del terzo ordine.
3. Deduci dall'@eq:rotn-locked che il gradino di $\frac12$ ha larghezza $K^2/4\pi$ a meno di termini del terzo ordine in $K$. Confronta con la larghezza $0.0195$ per $K = \frac12$ trovata dall'@alg:rotn-tongue.
:::

::: exercise exr:rotn-composition {level=2}
Siano $F$ e $G$ sollevamenti di omeomorfismi della circonferenza.

1. Supponi che $F \circ G = G \circ F$. Dimostra che $\rho(F \circ G) = \rho(F) + \rho(G)$. (Suggerimento: $(F \circ G)^n = F^n \circ G^n$, e usa due volte l'@eq:rotn-error.)
2. Sia $F(x) = x + 0.15 (1 - \cos 2\pi x)$ e $G(x) = x + 0.15 (1 + \cos 2\pi x)$. Dimostra che sono sollevamenti di omeomorfismi della circonferenza con numero di rotazione $0$, e che $\rho(F \circ G) > 0$.
3. Le applicazioni $F$ e $G$ della parte 2 commutano?
:::

::: exercise exr:rotn-pruefer-zeros {level=2}
Siano $p > 0$ e $Q$ continue con periodo $T > 0$, e sia $F$ l'applicazione di Prüfer di $(p y')' + Q y = 0$ della @sec:rotn-homeomorphisms.

1. Sia $N(t)$ il numero di zeri di una soluzione $y \ne 0$ in $(0, t]$. Dimostra che $N(nT)/n \to \rho(F)$ al crescere di $n$, e che il limite è lo stesso per tutte le soluzioni.
2. Trova $\rho(F)$ quando $p = 1$ e $Q = c^2$ è una costante positiva, dagli zeri di $\sin(ct)$.
3. Dimostra che $\rho(F) = 0$ quando $Q \le 0$. (Suggerimento: mostra da $(p y')' = -Q y$ che una soluzione $y \ne 0$ ha al più un zero.)
:::

::: exercise exr:rotn-three-gaps {level=2}
Sia $\rho = \sqrt2 - 1 = [0; 2, 2, 2, \ldots]$, con i denominatori delle convergenti $1, 2, 5, 12, \ldots$.

1. Calcola $\| \rho \|$, $\| 2\rho \|$ e $\| 5\rho \|$ a quattro cifre decimali.
2. Per $2 \le N \le 7$, elenca le lunghezze degli archi determinati da $j\rho \bmod 1$, $0 \le j < N$. Verifica la @prop:rotn-three-distance, e controlla che la lunghezza minima è $\| q\rho \|$ per il più grande $q_k < N$.
3. Dimostra che $0.2426 = \| \rho \| - \| 2\rho \|$ e $\| 5\rho \| = \| \rho \| - 2 \| 2\rho \|$. Spiega la seconda identità con la ricorrenza $q_2 = 2q_1 + q_0$ e i segni di $q_k \rho - p_k$ nella @prop:rotn-closest-returns.
:::

::: exercise exr:rotn-inverse {level=2}
Sia $f$ un omeomorfismo della circonferenza con sollevamento $F$.

1. Dimostra che $F^{-1}$ è un sollevamento di $f^{-1}$ e che $\rho(F^{-1}) = -\rho(F)$.
2. Dimostra che $\rho(F^{-k}) = -k \rho(F)$ per ogni $k \ge 1$, e che $\rho(f^{-1}) = -\rho(f)$ sulla circonferenza.
3. Dimostra che $f$ e $f^{-1}$ hanno gli stessi punti periodici, e verifica che questo è coerente con il @thm:rotn-rational.
:::

::: exercise exr:rotn-staircase-compute {level=2 compute=true}
Usa la funzione `Tongue` del pacchetto `rotation` (@alg:rotn-tongue).

1. Calcola la larghezza delil gradino di $p/q$ per $K = 1$ per ogni frazione $p/q$ in $(0, 1)$ con $q \le 8$, e aggiungi i gradini di $0$ e $1$ dentro $[0, 1]$, ciascuno di larghezza $K/2\pi$. Quale frazione di $[0, 1]$ riempiono i gradini con $q \le 5$, e quelli con $q \le 8$?
2. Ripeti per $K = \frac12$.
3. Confronta i due totali al crescere di $q$ con i risultati di Świątek e Arnold citati nella @sec:rotn-staircase.
:::

::: exercise exr:rotn-lean {level=2 lean=true}
Mathlib rappresenta il sollevamento di un'applicazione della circonferenza di grado $1$ con il tipo `CircleDeg1Lift`, il suo numero di traslazione con `CircleDeg1Lift.translationNumber`, e la traslazione di $\alpha$ con `CircleDeg1Lift.translate (Multiplicative.ofAdd α)`. Dimostra in Lean che la traslazione di $\alpha$ ha numero di traslazione $\alpha$, e che la sua $n$-esima potenza ha numero di traslazione $n\alpha$. Dimostra anche che una sua coniugata con un sollevamento invertibile ha numero di traslazione $\alpha$.
:::

::: exercise exr:rotn-semiconjugate-rho {level=3}
Siano $F$ e $G$ sollevamenti di omeomorfismi della circonferenza, e sia $H \colon \mathbb{R} \to \mathbb{R}$ continua e non decrescente con $H(x + 1) = H(x) + 1$ e $H \circ F = G \circ H$.

1. Dimostra che $|H(x) - x - H(0)| < 1$ per ogni $x$.
2. Dimostra che $\rho(F) = \rho(G)$. Questo è il passaggio della dimostrazione della @prop:rotn-denjoy-example che usa la @prop:rotn-conjugacy per un'applicazione che è solo monotona.
3. Il risultato vale anche se $H$ è continua con $H(x + 1) = H(x) + 1$ ma non monotona?
:::

::: exercise exr:rotn-rational-alternate {level=3}
Sia $f$ un diffeomorfismo della circonferenza di classe $C^1$ con $\rho(f) = p/q$ ai minimi termini. Supponi che $f$ abbia un numero finito di punti periodici, e che $(f^q)'(x) \ne 1$ in ciascuno di essi.

1. Dimostra che $(f^q)'$ assume lo stesso valore in tutti i punti di un'orbita periodica.
2. Sia $g(x) = F^q(x) - x - p$ per il sollevamento $F$ con $\rho(F) = p/q$. Dimostra che gli zeri di $g$ in $[0, 1)$ sono i punti periodici, e che il segno di $g'$ si alterna da uno zero al successivo.
3. Deduci che le orbite periodiche attrattive e quelle repulsive di $f$ si alternano lungo la circonferenza, e che ce ne sono tante di ciascun tipo quante sono dell'altro. Verificalo sulla @fig:rotn-periodic.
:::

::: exercise exr:rotn-order {level=3}
Dimostra il caso razionale della @prop:rotn-order. Sia $\rho(F) = p/q$ ai minimi termini, e sia $F^q(x) = x + p$.

1. Dimostra che $F^{n + q}(x) = F^n(x) + p$ per ogni $n$, quindi ogni punto $F^n(x) + m$ è uguale a un $F^j(x) + m'$ con $0 \le j < q$.
2. Sia $y = F^{j}(x)$, $0 < k < q$ e $m \in \mathbb{Z}$. Dimostra che $F^k(y) \ne y + m$. Dimostra che $F^k(y) < y + m$ implica $F^{qk}(y) < y + qm$, e deduci che $kp < qm$. Mostra nello stesso modo che $F^k(y) > y + m$ implica $kp > qm$.
3. Deduci l'@eq:rotn-order con $\le$ al posto di $<$. Deduci che i punti $x_j = \pi(F^j(x))$, $0 \le j < q$, si dispongono sulla circonferenza nell'ordine ciclico dei punti $jp/q \bmod 1$.
:::

::: exercise exr:rotn-poincare-limit {level=3}
Sia $f$ un omeomorfismo della circonferenza con numero di rotazione irrazionale $\rho$, e sia $h$ la semiconiugazione del @thm:rotn-poincare. Sia $E$ l'unione degli interni delle fibre $h^{-1}(t)$ che sono archi, e sia $\Omega$ il complementare di $E$.

1. Dimostra che $f(E) = E$, e che $E$ è un'unione di un numero numerabile di intervalli erranti.
2. Sia $x \in \mathbb{S}$ e $y \in \Omega$. Dimostra che $y \in \omega(x)$. (Suggerimento: $h$ non è costante su nessun arco aperto $U$ intorno a $y$, quindi $h(U)$ contiene un arco aperto, e l'orbita in avanti di $h(x)$ rispetto a $R_\rho$ è densa.)
3. Dimostra che $\omega(x) \subseteq \Omega$, quindi $\omega(x) = \Omega$ per ogni $x$.
4. Dimostra che $\Omega$ è chiuso, non ha punti isolati, e che o è tutta la circonferenza o non ha punti interni.
:::

::: exercise exr:rotn-denjoy-source {level=4 source=denjoy1932}
L'articolo di Denjoy sulle curve definite da equazioni differenziali sul toro [@denjoy1932] contiene sia il suo teorema sia il suo esempio.

1. Trova la condizione sulla derivata con cui Denjoy dimostra che l'applicazione di ritorno non ha intervalli erranti. Confrontala con l'ipotesi del @thm:rotn-denjoy.
2. Trova la sua costruzione di un esempio di classe $C^1$ con un intervallo errante. Come sceglie le lunghezze degli archi inseriti, e come rende continua la derivata?
3. Denjoy lavora con il flusso sul toro, non con l'applicazione della circonferenza. Traduci uno dei suoi enunciati sulle curve integrali in un enunciato sulle orbite dell'applicazione di ritorno.
:::

::: exercise exr:rotn-arnold-source {level=4 source=arnold1961}
L'articolo di Arnold sui denominatori piccoli e sulle applicazioni della circonferenza in se stessa [@arnold1961] studia la famiglia $x \mapsto x + \omega + \varepsilon \sin 2\pi x$ e la coniugazione analitica a una rotazione.

1. Trova la figura delle regioni nel piano dei parametri in cui il numero di rotazione è razionale. Che cosa dice Arnold sulla loro forma vicino a $\varepsilon = 0$?
2. Trova la condizione sul numero di rotazione con cui Arnold dimostra che un'applicazione analitica vicina a una rotazione le è coniugata in modo analitico. Mettila in relazione con le frazioni continue della @sec:rotn-link-t1.
3. Arnold dimostra anche che per $\varepsilon$ piccolo la maggior parte degli $\omega$ dà un numero di rotazione irrazionale. In che senso si intende «maggior parte»?
:::
