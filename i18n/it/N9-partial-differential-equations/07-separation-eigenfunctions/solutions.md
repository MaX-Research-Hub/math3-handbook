---
title: Soluzioni
source: content/N9-partial-differential-equations/07-separation-eigenfunctions/solutions.md
source_hash: "33eec7fc"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:psv-rod
1. $X T' = X'' T - XT$ dà $X = \sin kx$ e $T' = -(k^2 + 1) T$. Quindi i prodotti sono $e^{-(k^2 + 1)t} \sin kx$, $k \ge 1$, a meno di un fattore.
2. Il tempo $4\tau$. La funzione $u(\frac x2, \frac t4)$ risolve l'equazione sulla barra più lunga.
3. Nella Parte 2: il prolungamento dispari $G$ è continuo solo per questi valori, e il teorema di Fejér richiede una $G$ continua per la convergenza uniforme.
4. No. La condizione agli angoli $g'' = 0$ non è soddisfatta, poiché $g'' = -2$ a entrambe le estremità.
:::

::: answer chk:psv-rectangles
1. $50$, con $(m, k) = (1, 7)$, $(5, 5)$ e $(7, 1)$. Nessun numero minore è somma di due quadrati positivi in tre modi.
2. Gli autovalori sono $\pi^2 \big( \frac{m^2}{4} + k^2 \big)$. I primi tre sono $\frac{5\pi^2}{4} = 12.34$, $2\pi^2 = 19.74$ e $\frac{13\pi^2}{4} = 32.08$.
3. Per ogni $p$ c'è un insieme di misura nulla di punti $x_n$ da escludere. L'unione di un numero numerabile di insiemi di misura nulla è un insieme di misura nulla.
:::

::: answer chk:psv-disc
1. $\frac{j_{m,k}^2}{4}$ dà $1.4458$ (semplice), $3.6705$ (doppio) e $6.5937$ (doppio).
2. L'equazione ha due soluzioni indipendenti per ogni $\lambda$, e una loro combinazione è $0$ per $r = 1$. Quindi senza quella condizione andrebbe bene ogni $\lambda$. La dimostrazione la usa nel Passo 3, per escludere $f_2$.
3. Il coefficiente è $\int_0^1 J_0(jr) \, r \, dr = \frac{J_1(j)}{j}$ diviso per $\frac12 J_1(j)^2$. Quindi $1 = \sum_k \frac{2}{j_{0,k} J_1(j_{0,k})} J_0(j_{0,k} r)$ in $L^2$.
4. Le frequenze sono proporzionali a $\frac1a$. Quindi sono $50$ Hz e $1.5933 \cdot 50 = 79.7$ Hz.
:::

::: answer chk:psv-sphere
1. $1 + 3 + 5 + 7 = 16$.
2. $x_3^2 = \frac13 + \big( x_3^2 - \frac13 \big)$. Su $S$ la seconda parte è $\frac13 (2x_3^2 - x_1^2 - x_2^2)$, di grado $2$.
3. Il polinomio $x_1 x_2$ è armonico, quindi $u(x) = x_1 x_2$.
4. La funzione $g - \frac12$ è dispari rispetto all'altezza e $P_l$ è pari per $l$ pari. Quindi l'integrale del prodotto è $0$.
:::

::: answer chk:psv-general
1. No. Per l'@eq:psv-gradient il suo gradiente è $0$, quindi $D(u, u) = 0$, e questo contraddice l'@eq:psv-poincare.
2. Solo quella sulle funzioni traslate. Le funzioni $R^{1 - n/2} v(x/R)$ hanno tutte lo stesso $D$ e le loro norme crescono come $R$. Copie traslate di un'unica funzione non hanno una maggiorazione comune delle code.
3. $\lambda_1 = \lambda_2 = j_{0,1}^2 = 5.7832$, uno per ogni disco. Quindi la @prop:psv-first richiede un insieme connesso.
4. È armonica. Quindi il lemma di Weyl, la proprietà del valor medio e il principio del massimo forte valgono per questa funzione.
:::

::: answer chk:psv-evolution
1. Il primo termine con $c_k \ne 0$.
2. Sì. Per $g = \varphi_1$ vale l'uguaglianza.
3. Per $\tau = 0$ i fattori $\lambda_k^{2j} e^{2\varepsilon\sqrt{\lambda_k}}$ non sono limitati. E il dato iniziale $g$ può non essere regolare.
:::

::: answer chk:psv-minmax
1. $\frac{2\pi^2}{4} = 4.93 \le \lambda_1 \le \frac{5\pi^2}{4} = 12.34$.
2. Gli spazi generati dalle $\varphi_i$ con $i$ grande hanno un minimo grande, quindi il massimo su $E$ dei minimi sarebbe $\infty$.
3. No, ogni quoziente è almeno $\lambda_1$. Una minorazione viene da un insieme più grande o dalla disuguaglianza di Poincaré.
:::

::: answer chk:psv-weyl
1. $\frac{\omega_3^2}{(2\pi)^3} \lambda^{3/2} = \frac{2}{9\pi} \lambda^{3/2} \approx 0.0707 \, \lambda^{3/2}$.
2. La funzione $u$ può non essere $0$ sui lati di un cubo esterno. Nell'@eq:psv-by-parts il seno sta con $\nabla u$, quindi non ci sono termini di bordo, e compaiono i coefficienti dei coseni di $u$.
3. Nel Passo 4, $|\overline U| = |U|$.
4. Prima $\lambda \to \infty$. Per $\lambda$ fissato e $a$ piccolo nessun cubo ha un autovalore inferiore a $\lambda$, e la minorazione è $0$.
:::

::: answer chk:psv-computing
1. $0.16^s \le 10^{-6}$ vale per $s \ge 7.54$, quindi $8$ passi.
2. $\frac{4 \cdot 19.69866 - 19.57739}{3} = 19.73908$, contro $2\pi^2 = 19.73921$.
:::

## Esercizi

::: solution exr:psv-rod-two
Il dato iniziale è una somma finita di onde, quindi $u = e^{-t} \sin x + 3 e^{-4t} \sin 2x$. Il rapporto tra le ampiezze è $3e^{-3t}$. Vale $0.01$ per $t = \frac13 \ln 300 = 1.901$.
:::

::: solution exr:psv-square-five
Gli autovalori sono $\pi^2 (m^2 + k^2)$. Le somme sono $2$, $5$, $8$, $10$, $13$ con le molteplicità $1$, $2$, $1$, $2$, $2$, da $(1,1)$; $(1,2)$, $(2,1)$; $(2,2)$; $(1,3)$, $(3,1)$; $(2,3)$, $(3,2)$. I valori sono $19.74$, $49.35$, $78.96$, $98.70$, $128.30$. Sono tutti, poiché $(1, 4)$ dà $17$ e $(3, 3)$ dà $18$.
:::

::: solution exr:psv-disc-data
Poiché $\cos^2\theta = \frac12 + \frac12 \cos 2\theta$, $u = \frac12 + \frac12 r^2 \cos 2\theta = \frac12 (1 + x^2 - y^2)$.

Sia $a_m = \frac1\pi \int_0^{2\pi} g \cos m\theta \, d\theta$ e $b_m = \frac1\pi \int_0^{2\pi} g \sin m\theta \, d\theta$. La soluzione è
$$ u = \frac{a_0}{2} + \sum_{m=1}^\infty r^m (a_m \cos m\theta + b_m \sin m\theta) . $$
I coefficienti sono al più $2 \max |g|$, quindi per $r \le \rho < 1$ la serie e le sue serie derivate convergono come $\sum m^j \rho^m$, e $u$ è armonica. Sostituisci negli integrali e somma la serie geometrica $1 + 2 \sum r^m \cos m(\theta - \varphi) = \frac{1 - r^2}{1 - 2r\cos(\theta - \varphi) + r^2}$. Questa è la formula di Poisson, quindi il @thm:pgn-dirichlet-ball dà i valori al bordo.
:::

::: solution exr:psv-p2
Da $P_2(c) = \frac12 (3c^2 - 1)$ ottieni $r^2 P_2 = \frac12 (3z^2 - r^2) = \frac12 (2z^2 - x^2 - y^2)$. Il laplaciano è $\frac12 (4 - 2 - 2) = 0$. Da $P_3(c) = \frac12 (5c^3 - 3c)$ ottieni $r^3 P_3 = \frac12 (5z^3 - 3z r^2) = \frac12 (2z^3 - 3zx^2 - 3zy^2)$.

Sulla sfera $z^2 = \frac13 + \frac23 P_2$. Quindi $u = \frac13 + \frac23 r^2 P_2 = \frac13 + z^2 - \frac{r^2}{3}$.
:::

::: solution exr:psv-insulated
Sia $G$ il prolungamento pari di $g$ di periodo $2L$. È continua. Sia $a_k = \frac2L \int_0^L g \cos \frac{k\pi x}{L} \, dx$ e
$$ u(x, t) = \frac{a_0}{2} + \sum_{k=1}^\infty a_k e^{-(k\pi/L)^2 t} \cos \frac{k\pi x}{L} \quad (t > 0) , \qquad u(x, 0) = g(x) . $$
Per $t \ge \tau > 0$ tutte le serie derivate convergono uniformemente, come nella parte 1 del @thm:psv-rod. Quindi $u_t = u_{xx}$, e $u_x = 0$ agli estremi perché lì ogni seno è $0$.

*Continuità in $t = 0$.* Sia $G_N$ la media di Fejér di $G$, che è una somma finita di coseni, e sia $v_N$ la stessa somma con i fattori $e^{-(k\pi/L)^2 t}$. Per l'@ex:pht-gaussian, $v_N(\cdot, t) = K_t * G_N$. Il nucleo è positivo con integrale $1$, quindi $|v_N - v_M| \le \max |G_N - G_M|$ per ogni $x$ e $t \ge 0$. Per il teorema di Fejér il secondo membro tende a $0$. Quindi $v_N$ converge uniformemente a una funzione continua, che è $g$ in $t = 0$ e $u$ per $t > 0$, come nel teorema.

*Il limite.* Il numero $\frac{a_0}{2} = \frac1L \int_0^L g \, dx$ è la media di $g$. Con $\kappa = \frac\pi L$, $|a_k| \le 2 \max |g|$ e $t \ge 1$ vale
$$ \Big| u - \frac{a_0}{2} \Big| \le e^{-\kappa^2 t} \cdot 2 \max |g| \sum_{k=1}^\infty e^{-(k^2 - 1)\kappa^2} . $$
Quindi il tasso è $\big( \frac\pi L \big)^2$. Il calore totale $\int_0^L u \, dx$ non cambia.
:::

::: solution exr:psv-rectangle-ab
Per l'@eq:psv-box e la @prop:psv-rectangle gli autovalori sono $\pi^2 \big( \frac{m^2}{a^2} + \frac{k^2}{b^2} \big)$ con $m, k \ge 1$. Per $ab = 1$, $\lambda_1 = \pi^2 \big( \frac{1}{a^2} + \frac{1}{b^2} \big) \ge \frac{2\pi^2}{ab} = 2\pi^2$, con uguaglianza solo per $a = b$. Quindi il quadrato ha il più piccolo $\lambda_1$.

Il valore successivo viene da $(2, 1)$ oppure da $(1, 2)$. Il primo dà $\frac{4}{a^2} + \frac{1}{b^2}$, che è al più $\frac{1}{a^2} + \frac{4}{b^2}$ poiché $a \ge b$. Sono uguali solo per $a = b$. Per $a > b$ il valore $\lambda_2$ corrisponde solo a $(2, 1)$, poiché $(3, 1)$ dà un valore maggiore. Quindi $\lambda_2$ è doppio solo per il quadrato.

Per $a > b$ il terzo è $(3, 1)$ oppure $(1, 2)$. Vale $\frac{9}{a^2} + \frac{1}{b^2} < \frac{1}{a^2} + \frac{4}{b^2}$ se e solo se $\frac{8}{a^2} < \frac{3}{b^2}$, cioè per $\frac ab > \sqrt{8/3} = 1.633$. Allora è $(3, 1)$. Per $\frac ab < 1.633$ è $(1, 2)$ e per $\frac ab = \sqrt{8/3}$ corrispondono entrambi a $\lambda_3 = \lambda_4$.
:::

::: solution exr:psv-ball
Per una funzione di $r$ l'@eq:psv-axial dà $\Delta u = u_{rr} + \frac2r u_r = \frac1r (ru)_{rr}$. Qui $ru = \sin \pi r$, quindi $\Delta u = -\pi^2 u$ per $r > 0$. La funzione è una serie di potenze in $r^2$, quindi è liscia, e l'equazione vale anche in $0$. È $0$ per $r = 1$. Per la @prop:psv-classical $\pi^2$ è un autovalore di Dirichlet.

Per $r < 1$ la funzione è positiva. Per la @prop:psv-first un'autofunzione relativa a un autovalore diverso da $\lambda_1$ assume entrambi i segni. Quindi $\pi^2 = \lambda_1$.
:::

::: solution exr:psv-plucked
Due integrazioni per parti su ogni metà danno $a_k = \frac{8h}{k^2\pi^2} \sin \frac{k\pi}{2}$ e $b_k = 0$. Quindi $u = \sum a_k \cos \omega_k t \, \sin \frac{k\pi x}{L}$. Poiché $\sum |a_k| < \infty$, la serie converge uniformemente su $[0, L] \times \mathbb{R}$ e $\sum a_k \sin \frac{k\pi x}{L}$ è il prolungamento dispari $G$ di $g$. La formula per $2 \sin A \cos B$ dà $u = \frac12 (G(x + ct) + G(x - ct))$.

La funzione $G$ ha punti angolosi in $\frac L2 + iL$, $i \in \mathbb{Z}$, ed è lineare tra loro. Quindi $u$ è lineare in $(x, t)$ tranne che sulle rette $x \pm ct = \frac L2 + iL$. Lì non è derivabile. La corda ha la forma di una spezzata: la parte centrale è orizzontale e si sposta verso il basso.

Le somme parziali $u_N$ sono soluzioni lisce e convergono uniformemente a $u$. Per $\psi \in C_c^\infty((0, L) \times \mathbb{R})$ due integrazioni per parti danno $\iint u_N (\psi_{tt} - c^2 \psi_{xx}) \, dx \, dt = 0$, e per la convergenza uniforme la stessa relazione vale per $u$. Quindi $u$ risolve l'equazione nella forma integrata, con le derivate sulla funzione test.
:::

::: solution exr:psv-trial-square
Sia $p(x) = x(1 - x)$. Allora $\int_0^1 p^2 = \frac{1}{30}$ e $\int_0^1 p'^2 = \int_0^1 (1 - 2x)^2 = \frac13$. Per $u = p(x)p(y)$ ottieni $D(u, u) = 2 \cdot \frac13 \cdot \frac{1}{30}$ e $\lVert u \rVert^2 = \frac{1}{30^2}$. Il quoziente è $20$, contro $2\pi^2 = 19.739$. È troppo grande dell'$1.3$ per cento. Da $2\pi^2 \le 20$ segue $\pi \le \sqrt{10} = 3.1623$.
:::

::: solution exr:psv-poincare
Ruota e trasla le coordinate in modo che $0 < x_1 < d$ su $U$. Sia $v \in C_c^\infty(U)$, prolungata con $0$. Fissa $x_2, \dots, x_n$ e poni $w(s) = v(s, x_2, \dots, x_n)$ su $[0, d]$. Questa funzione è regolare e nulla vicino a entrambi gli estremi. Siano $b_k$ i suoi coefficienti dei seni. L'integrazione per parti mostra che $w'$ ha come coefficienti dei coseni $\frac{k\pi}{d} b_k$ e media nulla. L'identità di Parseval per entrambi i sistemi della @prop:psv-rectangle con $n = 1$ dà
$$ \int_0^d w'^2 \, ds = \frac d2 \sum_{k=1}^\infty \Big( \frac{k\pi}{d} \Big)^2 b_k^2 \ge \Big( \frac\pi d \Big)^2 \frac d2 \sum_{k=1}^\infty b_k^2 = \Big( \frac\pi d \Big)^2 \int_0^d w^2 \, ds . $$
Integra sulle altre variabili. Ottieni $\int v^2 \le \big( \frac d\pi \big)^2 \int (\partial_1 v)^2 \le \big( \frac d\pi \big)^2 D(v, v)$. Per $u \in V(U)$ prendi $v_j \to u$ come nella @def:psv-energy. Entrambi i membri convergono, quindi vale l'@eq:psv-poincare.

*Spazio di Hilbert.* L'insieme $V(U)$ è uno spazio vettoriale, $D$ è bilineare e simmetrica, e $D(u, u) = 0$ implica $u = 0$ per la disuguaglianza. Sia $(u_j)$ una successione di Cauchy rispetto a $D$. Per la disuguaglianza è una successione di Cauchy in $L^2(U)$. Quindi $u_j \to u$ e $\nabla u_j \to F$ in $L^2(U)$, per certe $u$ e $F$. Per ogni $j$ scegli una funzione test $v_j$ tale che $\lVert v_j - u_j \rVert + \lVert \nabla v_j - \nabla u_j \rVert \le \frac1j$. Allora $v_j \to u$ e $\nabla v_j \to F$. Quindi $u \in V(U)$, $\nabla u = F$ e $D(u_j - u, u_j - u) \to 0$.
:::

::: solution exr:psv-dimension
*Parte 1.* Per i monomi di grado $l$, $[x^\alpha, x^\beta]$ vale $\alpha_1! \, \alpha_2! \, \alpha_3!$ se $\alpha = \beta$, e $0$ altrimenti. Quindi $[p, q]$ è un prodotto scalare su $\mathcal{P}_l$ con i monomi come base ortogonale. L'operatore associato a $r^2 s$ è $s(\partial) \Delta$, quindi $[r^2 s, q] = [s, \Delta q]$ per $s \in \mathcal{P}_{l-2}$ e $q \in \mathcal{P}_l$. Quindi $q$ è ortogonale a $r^2 \mathcal{P}_{l-2}$ se e solo se $\Delta q \in \mathcal{P}_{l-2}$ è ortogonale a tutto $\mathcal{P}_{l-2}$, cioè $\Delta q = 0$. Quindi $\mathcal{H}_l$ è il complemento ortogonale di $r^2 \mathcal{P}_{l-2}$, e ogni $p$ si scrive in modo unico come $q + r^2 s$.

Lo spazio $\mathcal{P}_l$ ha dimensione $\frac{(l+1)(l+2)}{2}$ e l'applicazione $s \mapsto r^2 s$ è iniettiva. Quindi $\dim \mathcal{H}_l = \frac{(l+1)(l+2)}{2} - \frac{(l-1)l}{2} = 2l + 1$. La formula vale anche per $l = 0$ e $l = 1$.

*Parte 2.* Qui $Y = r^{-l} p$. Vale $\Delta r^{-l} = l(l-1) r^{-l-2}$ e $\nabla r^{-l} = -l r^{-l-2} x$, e $x \cdot \nabla p = lp$ per l'identità di Eulero. Con $\Delta p = 0$ questo dà
$$ \Delta Y = \big( l(l-1) - 2l^2 \big) r^{-l-2} p = -l(l+1) \, r^{-2} Y . $$
Su $S$ vale $r = 1$.

*Parte 3.* Siano $p \in \mathcal{H}_l$ e $q \in \mathcal{H}_k$. Su $S$ la derivata lungo la normale è $x \cdot \nabla p = lp$, e $kq$ per $q$. Per l'@eq:pgn-green-second sulla palla unitaria, $0 = \int_S (p \cdot kq - q \cdot lp) \, dS = (k - l) \int_S pq \, dS$. Quindi l'integrale è $0$ per $k \ne l$.
:::

::: solution exr:psv-addition
*Il caso $l = 1$.* Per simmetria $\int_S x_i x_j \, dS = 0$ per $i \ne j$, e $\int_S x_i^2 \, dS = \frac13 \int_S 1 \, dS = \frac{4\pi}{3}$. Quindi le funzioni $\sqrt{3/(4\pi)} \, x_i$ formano una base ortonormale. La somma è $\frac{3}{4\pi} \, \omega \cdot y$, e $P_1(c) = c$. Un'altra base ortonormale si ottiene da questa con una matrice ortogonale, che non modifica la somma.

*Per ogni $l$.* Fissa $\omega \in S$. Per ogni $g$ continua su $S$ la proiezione di $g$ sulle armoniche di grado $l$ ha in $\omega$ il valore
$$ \int_S \Big( \sum_j Y_j(\omega) Y_j(y) \Big) g(y) \, dS(y) = \int_S \frac{2l+1}{4\pi} P_l(\omega \cdot y) \, g(y) \, dS(y) . $$
Il primo membro è lo sviluppo nella base ortonormale, e il secondo è l'@eq:psv-laplace-series. Sia $g$ la differenza dei due nuclei, che è continua in $y$. Allora $\int_S g^2 \, dS = 0$, quindi $g = 0$.
:::

::: solution exr:psv-monotone
*Parte 1.* Una funzione test su $U$, prolungata con $0$, è una funzione test su $U'$. Sia $v_j \to u$ come nella @def:psv-energy. I prolungamenti delle $v_j$ e i loro gradienti convergono in $L^2(U')$ al prolungamento di $u$ e a $\nabla u$. Quindi $u \in V(U')$, con gli stessi $D(u, u)$ e $\lVert u \rVert$. Perciò ogni sottospazio $E$ di $V(U)$ è anche un sottospazio di $V(U')$, e il minimo nell'@eq:psv-minmax per $U'$ è preso su una famiglia più grande.

*Parte 2.* Sia $E_i$ lo spazio generato dalle autofunzioni di $U_i$ con autovalori $\le \lambda$, prolungate con $0$. La sua dimensione è $N_{U_i}(\lambda)$. Le funzioni di spazi $E_i$ diversi sono diverse da $0$ solo su insiemi disgiunti. Quindi la somma $E = E_1 + \dots + E_p$ è diretta, e per $u = \sum u_i$
$$ D(u, u) = \sum_{i=1}^p D(u_i, u_i) \le \lambda \sum_{i=1}^p \lVert u_i \rVert^2 = \lambda \lVert u \rVert^2 . $$
Quindi $V(U)$ ha un sottospazio di dimensione $\sum N_{U_i}(\lambda)$ sul quale $D(u, u) \le \lambda \lVert u \rVert^2$. Per il @thm:psv-minmax, $N_U(\lambda)$ è almeno pari a questo numero.

*Lati isolati.* Il quadrato ha come secondo autovalore $\pi^2$. Prendi un rettangolo di lati $1.3$ e $0.1$, con il lato lungo parallelo alla diagonale, con lo stesso centro. Ci sta, perché $1.3 + 0.1 < \sqrt2$. I suoi autovalori sono $\pi^2 \big( \frac{m^2}{1.69} + 100 k^2 \big)$ con $m, k \ge 0$. Il secondo è $\frac{\pi^2}{1.69} = 5.84 < \pi^2 = 9.87$. Qui la dimostrazione della parte 1 non funziona, perché una funzione che non è $0$ sui lati ha un salto quando la si prolunga con $0$.
:::

::: solution exr:psv-neumann-cube
1. Dividi l'@eq:psv-cube per $\lambda^{n/2}$ e fai tendere $\lambda \to \infty$. Poiché $R = \frac{a\sqrt\lambda}{\pi}$, entrambi i quozienti tendono a $\frac{\omega_n}{2^n} \cdot \frac{a^n}{\pi^n} = \frac{\omega_n a^n}{(2\pi)^n}$.
2. $N_1$ conta in più i punti con $m_1 = 0$ oppure $m_2 = 0$. Si tratta di $(0, 0)$ e di $\lfloor R \rfloor$ punti su ogni semiasse, quindi $N_1 - N_0 = 2\lfloor R \rfloor + 1$. Il disco pieno ha quattro quarti aperti con $N_0$ punti ciascuno, quattro semiassi e il centro. Quindi $L(R) = 4N_0 + 4\lfloor R \rfloor + 1$.
3. $N_0 = \frac{L(R) - 4\lfloor R \rfloor - 1}{4} = \frac{\pi R^2}{4} - R + o(R)$ e $N_1 = \frac{\pi R^2}{4} + R + o(R)$. Con $R = \frac{a\sqrt\lambda}{\pi}$ e il perimetro $4a$ ottieni
$$ N = \frac{a^2 \lambda}{4\pi} \mp \frac{4a\sqrt\lambda}{4\pi} + o(\sqrt\lambda) , $$
con il segno meno per i valori nulli al bordo e il più per i lati isolati. Un valore nulo sul bordo rende le onde più corte e ne elimina alcune.
:::

::: solution exr:psv-weyl-courant
*Parte 1.* Se $\mu = \mu_{i+j-1}(T_1 + T_2) = 0$, il secondo membro è almeno altrettanto grande. Sia $\mu > 0$ e sia $E$ lo spazio generato dai primi $i + j - 1$ autovettori di $T_1 + T_2$. Su $E$ vale $\langle (T_1 + T_2) u, u \rangle \ge \mu \lVert u \rVert^2$. Per il teorema spettrale, $\langle T_1 u, u \rangle \le \mu_i(T_1) \lVert u \rVert^2$ se $u$ è ortogonale ai primi $i - 1$ autovettori di $T_1$ con autovalori positivi, o a tutti loro se questi sono meno. Lo stesso vale per $T_2$ con $j - 1$ vettori. Si tratta al più di $i + j - 2$ condizioni lineari su $E$, quindi esiste un vettore unitario $u \in E$ che le soddisfa tutte. Per questo $u$, $\mu \le \langle T_1 u, u \rangle + \langle T_2 u, u \rangle \le \mu_i(T_1) + \mu_j(T_2)$.

*Parte 2.* Sia $0 < \delta < 1$. Per $k$ grande poni $i = \lceil (1 - \delta) k \rceil$ e $j = \lfloor \delta k \rfloor$. Allora $i + j - 1 \le k$, quindi
$$ k \mu_k(T_1 + T_2) \le \frac ki \, i \mu_i(T_1) + \frac kj \, j \mu_j(T_2) \to \frac{A}{1 - \delta} . $$
Viceversa $T_1 = (T_1 + T_2) + (-T_2)$. Con $j = \lceil \delta i \rceil$ ottieni
$$ i \mu_i(T_1 + T_2) \ge i \mu_{i+j-1}(T_1) - i \mu_j(-T_2) \to \frac{A}{1 + \delta} . $$
Passa al limite per $\delta \to 0$.

*Parte 3, i quadrati.* In questa parte $C$ indica costanti che dipendono solo da $U$. L'area dei punti a distanza al più $\rho$ da $\partial U$ è al più $C\rho$ anche per $\rho \le 3$. Sia $2^J \le \sqrt\lambda < 2^{J+1}$. Per $0 \le i \le J$ considera i quadrati chiusi di lato $2^{-i}$ con vertici in $2^{-i}\mathbb{Z}^2$. Prendi tutti i quadrati unitari che stanno in $U$, e poi per $i = 1, \dots, J$ tutti i quadrati di lato $2^{-i}$ che stanno in $U$ ma non in nessun quadrato più grande preso prima. Sia $m_i$ il loro numero.

Per $i \ge 1$ il quadrato di lato $2^{1-i}$ che contiene un quadrato scelto incontra $U$ e non è contenuto in $U$. Quindi contiene un punto di $\partial U$, e il quadrato piccolo si trova a distanza al più $2\sqrt2 \cdot 2^{-i}$ da $\partial U$. Confronta le aree: $m_i 4^{-i} \le C 2^{-i}$, quindi $m_i \le C 2^i$. Sia $m_*$ il numero dei quadrati di lato $2^{-J}$ che incontrano $U$ e non sono contenuti in $U$. Allo stesso modo $m_* \le C 2^J$. Tutti questi quadrati ricoprono $U$ e hanno interni disgiunti, e l'area totale dei $m_*$ quadrati è al più $C 2^{-J}$.

*Parte 3, il conteggio.* Per un quadrato di lato $s = 2^{-i}$ e $R = \frac{s\sqrt\lambda}{\pi}$ la disuguaglianza dell'@eq:psv-cube dà, poiché $s\sqrt\lambda \ge 1$,
$$ N_0 \ge \frac\pi4 R^2 - \frac{\pi}{\sqrt2} R \ge \frac{s^2\lambda}{4\pi} - C s\sqrt\lambda , \qquad N_1 \le \frac\pi4 (R + \sqrt2)^2 \le \frac{s^2\lambda}{4\pi} + C s\sqrt\lambda . $$
Per la parte 2 del @cor:psv-monotone $N(\lambda)$ è almeno la somma di $N_0$ sui quadrati in $U$. Il Passo 3 della dimostrazione del @thm:psv-weyl funziona per qualsiasi ricoprimento finito con quadrati chiusi a interni disgiunti. Quindi $N(\lambda)$ è al più la somma di $N_1$ su tutti i quadrati. Le aree danno $\frac{|U|\lambda}{4\pi}$ a meno di $C 2^{-J} \lambda \le 2C\sqrt\lambda$. Gli altri termini sono al più
$$ C\sqrt\lambda \Big( \sum_{i=0}^J m_i 2^{-i} + m_* 2^{-J} \Big) \le C\sqrt\lambda \, (J + 2) \le C\sqrt\lambda \log\lambda \qquad (\lambda \ge 2) , $$
perché $J \le \log_2 \sqrt\lambda$. Le costanti $C$ in una stessa riga possono essere diverse.
:::

::: solution exr:psv-isospectral
*Parte 1.* Per il @thm:psv-weyl la funzione $N(\lambda)$ determina $|U|$.

*Parte 2, l'applicazione.* Scrivi $f_i$ per la funzione sul triangolo $i$, ripiegata su $T$ con le riflessioni. Sia $f'$ la funzione su $U'$ con
$$ \begin{aligned} f_0' &= f_1 + f_2 + f_4 , & f_1' &= f_0 + f_5 - f_4 , & f_2' &= f_0 + f_3 - f_1 , & f_4' &= f_0 + f_6 - f_2 , \\ f_6' &= f_2 - f_5 - f_3 , & f_5' &= f_4 - f_3 - f_6 , & f_3' &= f_1 - f_6 - f_5 . \end{aligned} $$
Sia $f$ una funzione test su $U$. Due funzioni $f_i$ e $f_j$ coincidono su un lato dove i triangoli $i$ e $j$ sono incollati, e $f_i = 0$ su ogni lato di $i$ che appartiene a $\partial U$. Quindi sui lati di $T$
$$ \begin{aligned} a&: & f_0 &= f_1 , & f_2 &= f_5 , & f_3 &= f_4 = f_6 = 0 , \\ b&: & f_0 &= f_2 , & f_4 &= f_3 , & f_1 &= f_5 = f_6 = 0 , \\ c&: & f_0 &= f_4 , & f_1 &= f_6 , & f_2 &= f_3 = f_5 = 0 . \end{aligned} $$
Verifichiamo il lato $a$ di $U'$. Lì sono incollati i triangoli $0'$ e $1'$, e $f_0' = f_0 + f_2 = f_0 + f_5 = f_1'$. Inoltre $4'$ e $3'$ sono incollati, e $f_4' = f_0 - f_2 = f_1 - f_5 = f_3'$. Gli altri tre appartengono a $\partial U'$, e $f_2' = f_0 - f_1 = 0$, $f_6' = f_2 - f_5 = 0$, $f_5' = 0$. Su $b$ e $c$ la verifica è analoga, poiché il cambio $a \to b \to c \to a$, $1 \to 2 \to 4 \to 1$, $5 \to 3 \to 6 \to 5$, anche con le prime, manda tutte le regole in se stesse. Quindi $f'$ è continua, liscia su ogni triangolo chiuso, e $0$ su $\partial U'$. Quindi $f' \in V(U')$, come nella dimostrazione della @prop:psv-classical, dove ora i gradienti regolarizzati convergono in $L^2$. Passando al limite, $f \mapsto f'$ è un'applicazione limitata $M$ da $V(U)$ a $V(U')$.

*Parte 2, il ritorno.* Per $v \in V(U')$ sia $M^* v$ la funzione su $U$ con la matrice trasposta:
$$ \begin{aligned} & v_1' + v_2' + v_4' , \quad v_0' - v_2' + v_3' , \quad v_0' - v_4' + v_6' , \quad v_2' - v_6' - v_5' , \\ & v_0' - v_1' + v_5' , \quad v_1' - v_6' - v_3' , \quad v_4' - v_5' - v_3' \end{aligned} $$
sui triangoli $0, 1, \dots, 6$. Lo stesso controllo mostra che $M^* v \in V(U)$. Per esempio, su $a$ i triangoli $0$ e $1$ sono incollati, e lì vale $v_1' + v_4' = v_0' + v_3'$. Le riflessioni conservano gli integrali di $uv$ e di $\nabla u \cdot \nabla v$. Quindi la regola per la matrice trasposta dà $\langle Mf, v \rangle = \langle f, M^* v \rangle$ e $D(Mf, v) = D(f, M^* v)$. Se $f$ è un'autofunzione di $U$ per $\lambda$, allora per ogni $v \in V(U')$
$$ D(Mf, v) = D(f, M^* v) = \lambda \langle f, M^* v \rangle = \lambda \langle Mf, v \rangle . $$

*Parte 2, nessuna autofunzione va perduta.* Sia $Mf = 0$. Poni $s = f_3 + f_5 + f_6$. L'equazione $f_0' = 0$ e la somma di $f_1' = f_2' = f_4' = 0$ danno $3f_0 + s = 0$. La somma delle ultime tre equazioni dà $-2s = 0$. Quindi $s = 0$ e $f_0 = 0$, e allora $f_5 = f_4$, $f_3 = f_1$, $f_6 = f_2$. Ora $f_6' = f_2 - f_4 - f_1 = 2f_2$, e nello stesso modo $f_4 = f_1 = 0$. Quindi $M$ è iniettiva, e lo è anche la matrice trasposta. Quindi gli autospazi per $\lambda$ in $U$ e $U'$ hanno la stessa dimensione.

*Parte 3.* Siano $\alpha$, $\beta$, $\gamma$ gli angoli di $T$ opposti a $a$, $b$, $c$, tutti vicini a $60$ gradi. In entrambe le regioni quattro triangoli si incontrano in ogni vertice del triangolo $0$ o $0'$. Quindi i soli angoli maggiori di $180$ gradi sono $4\alpha$, $4\beta$ e $4\gamma$, e sono diversi tra loro. Una congruenza manderebbe il vertice con $4\beta$ nel vertice con $4\beta$. In $U$ i triangoli sono $6, 1, 0, 4$, ed entrambi i lati di bordo che vi terminano hanno lunghezza $a$. In $U'$ sono $1', 0', 4', 3'$, ed entrambi i lati hanno lunghezza $c$. Poiché $a \ne c$, non esiste una congruenza.
:::

::: solution exr:psv-count-disc
La funzione `CountDisc` in `examples/N9/eigen` somma il numero degli zeri di $J_m$ in $(0, \sqrt\lambda]$, una volta per $m = 0$ e due volte per $m \ge 1$.

| $\lambda$ | $N(\lambda)$ | $\frac\lambda4$ | $\frac\lambda4 - \frac{\sqrt\lambda}{2}$ |
|---|---|---|---|
| $100$ | $21$ | $25$ | $20$ |
| $400$ | $92$ | $100$ | $90$ |
| $1000$ | $232$ | $250$ | $234.2$ |
| $2500$ | $604$ | $625$ | $600$ |
| $10000$ | $2456$ | $2500$ | $2450$ |

Il quoziente tra $N$ e $\frac\lambda4$ passa da $0.84$ a $0.98$. Con il secondo termine, $\frac{2\pi\sqrt\lambda}{4\pi} = \frac{\sqrt\lambda}{2}$, l'errore è al più $6$ in tutta la tabella. Puoi fermarti al primo $m$ senza zeri, perché $j_{m,1}$ cresce con $m$ (@ex:frob-interlace).
:::

::: solution exr:psv-lean
La derivata dell'onda rispetto a $x$ si calcola prima come funzione e poi si valuta nel punto.

```lean
import Mathlib.Analysis.SpecialFunctions.Trigonometric.Basic
import Mathlib.Analysis.SpecialFunctions.Trigonometric.Deriv
import Mathlib.Analysis.SpecialFunctions.ExpDeriv

open Real

theorem rod_mode (n : ℕ) (x t : ℝ) :
    deriv (fun s => exp (-(n : ℝ) ^ 2 * s) * sin (n * x)) t =
      deriv (deriv fun y => exp (-(n : ℝ) ^ 2 * t) * sin (n * y)) x ∧
    exp (-(n : ℝ) ^ 2 * t) * sin (n * 0) = 0 ∧
    exp (-(n : ℝ) ^ 2 * t) * sin (n * π) = 0 := by
  have h1 : deriv (fun y : ℝ => exp (-(n : ℝ) ^ 2 * t) * sin (n * y)) =
      fun y => exp (-(n : ℝ) ^ 2 * t) * (cos (n * y) * n) := by
    funext y
    have h := ((hasDerivAt_id y).const_mul (n : ℝ)).sin.const_mul (exp (-(n : ℝ) ^ 2 * t))
    simpa using h.deriv
  have h2 := ((hasDerivAt_id x).const_mul (n : ℝ)).cos.mul_const (n : ℝ)
  have h3 := h2.const_mul (exp (-(n : ℝ) ^ 2 * t))
  have h4 := ((hasDerivAt_id t).const_mul (-(n : ℝ) ^ 2)).exp.mul_const (sin (n * x))
  refine ⟨?_, by simp, by simp⟩
  rw [h1]
  have h3' := h3.deriv
  have h4' := h4.deriv
  simp only [id, mul_one] at h3' h4'
  rw [h3', h4']
  ring
```
:::
