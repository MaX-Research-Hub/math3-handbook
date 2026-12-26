---
title: Esercizi
source: content/N9-partial-differential-equations/04-green-poisson/exercises.md
source_hash: "5a00631a"
translator: agent
reviewed_by: ""
---

::: exercise exr:pgn-harmonic {level=1}
Calcola $\partial_j \partial_i \Phi(x)$ per $x \ne 0$ a partire dall'@eq:pgn-gradient, e dimostra che lì $\Delta \Phi = 0$.
:::

::: exercise exr:pgn-cube-flux {level=1}
Dimostra che il flusso di $\nabla\Phi$ attraverso la sfera $\partial B(0, r)$ verso l'esterno è $-1$. Poi calcola il flusso attraverso il cubo $(-1, 1)^3$ in $\mathbb{R}^3$, e attraverso una faccia del cubo.
:::

::: exercise exr:pgn-quarter-plane {level=1}
1. Dimostra che $G$ nell'@eq:pgn-quarter-plane vale $0$ su entrambi gli assi.
2. Il lato $x_2 = 0$ del quarto di piano ha temperatura $1$, e il lato $x_1 = 0$ ha temperatura $0$. Trova una funzione armonica limitata con questi valori al bordo, e calcolane il valore in $(\sqrt3, 1)$.
:::

::: exercise exr:pgn-center {level=1}
Trova il nucleo di Poisson $K(0, y)$ della palla $B(0, r)$ nel suo centro. Quale proprietà delle funzioni armoniche dà la formula di Poisson in $x = 0$? Per quali $x$ la funzione $K(x, y)$ è la stessa per ogni $y$ sulla sfera?
:::

::: exercise exr:pgn-shell {level=2}
Un guscio $a < |x| < b$ in $\mathbb{R}^3$ ha densità $1$. Trova il suo potenziale newtoniano nelle tre regioni $|x| \le a$, $a \le |x| \le b$ e $|x| \ge b$. Dove è nullo il campo, e dove è più intenso?
:::

::: exercise exr:pgn-symmetry {level=2}
Dimostra la @prop:pgn-symmetry.

1. Per la parte 2, rimuovi una piccola palla intorno a $x$ su cui $G(x, \cdot) > 0$, e usa il principio del massimo.
2. Per la parte 3, applica l'@eq:pgn-green-second a $v = G(x, \cdot)$ e $w = G(y, \cdot)$ su $U$ senza le piccole palle intorno a $x$ e $y$.
:::

::: exercise exr:pgn-harnack-three {level=2}
Sia $u \ge 0$ armonica su $B(0, 1) \subset \mathbb{R}^3$. Deduci dalla formula di Poisson che $\frac29 u(0) \le u(x) \le 6 u(0)$ per $|x| = \frac12$. Dai una funzione $u$ per cui entrambi gli estremi sono raggiunti, e calcolala in entrambi i punti.
:::

::: exercise exr:pgn-half-ball {level=2}
Sia $B^+$ la parte $x_n > 0$ della palla unitaria. Sia $u$ continua su $\bar B^+$, armonica su $B^+$, e nulla per $x_n = 0$.

1. Prolunga i valori di $u$ sulla parte sferica a una funzione dispari $g$ sulla sfera. Mostra con l'integrale di Poisson di $g$ che $u$ si prolunga a una funzione armonica sulla palla.
2. Supponi inoltre che $\partial_n u = 0$ per $x_n = 0$. Dimostra che $u = 0$.
:::

::: exercise exr:pgn-half-ball-green {level=2}
Trova la funzione di Green della semipalla $B^+$ in $\mathbb{R}^3$ per immagini. Dove si trovano le cariche, e quanto valgono?
:::

::: exercise exr:pgn-kelvin {level=3}
Dimostra la @prop:pgn-kelvin. Sia $\sigma(x) = \frac{x}{|x|^2}$. Calcola la matrice $J$ delle derivate prime di $\sigma$, e $J J^{\mathsf T}$ e $\Delta \sigma$. Poi calcola $\Delta(|x|^{2-n} \, u(\sigma(x)))$ con la regola del prodotto.
:::

::: exercise exr:pgn-half-space {level=3}
Dimostra la @prop:pgn-half-space. Usa il fatto che $P(x, y)$ è una costante per $\partial_n \Phi(x - y)$.
:::

::: exercise exr:pgn-exterior-ball {level=3}
Sia $g$ continua sulla sfera unitaria di $\mathbb{R}^3$.

1. Dimostra che esiste al più una funzione armonica $u$ su $|x| > 1$ con valori al bordo $g$ e tale che $u(x) \to 0$ per $|x| \to \infty$.
2. Costruiscila con la trasformata di Kelvin e ricava l'@eq:pgn-exterior per $n = 3$ e $r = 1$.
3. Trova il limite di $|x| \, u(x)$ per $|x| \to \infty$.
:::

::: exercise exr:pgn-punctured-disc {level=3}
1. Dimostra che non esiste una funzione continua sul disco unitario chiuso, armonica per $0 < |x| < 1$, uguale a $0$ sulla circonferenza e uguale a $1$ al centro.
2. Sostituisci il centro con il piccolo disco $|x| \le \delta$, mantenuto a $1$. Trova la soluzione per $\delta < |x| < 1$. Quanto vale in $|x| = \frac12$ per $\delta = 10^{-6}$?
:::

::: exercise exr:pgn-exterior-cone {level=3}
Sia $U \subset \mathbb{R}^2$ limitato e aperto con $0 \in \partial U$. Usa coordinate polari con $-\pi < \theta \le \pi$.

1. Supponi che per alcuni $\rho, \alpha > 0$ l'insieme $U$ non contenga nessun punto con $r < \rho$ e $|\theta| > \pi - \alpha$. Dimostra che $r^s \cos(s\theta)$ è una barriera vicino a $0$ per un $s$. Quindi $0$ è regolare.
2. Dimostra che basta che $U$ non contenga nessun punto di un segmento che termina in $0$.
:::

::: exercise exr:pgn-green-essay {level=4 source=green1828}
Green lavorava nello spazio con il potenziale $\frac{1}{|x - y|}$ di una carica unitaria. La sua funzione è $4\pi G$ nella nostra notazione. Ne deduceva l'esistenza dalla fisica: un conduttore messo a terra attorno a una carica si carica in modo che il potenziale sia $0$.

1. Sia $\partial U$ liscio, e sia $h_x$ di classe $C^2$ su un intorno aperto di $\bar U$. La carica sulla parete ha densità $\partial_\nu G(x, y)$ in $y$. Dimostra che è ovunque non positiva, e che la carica totale è $-1$.
2. Scrivi l'@eq:pgn-green-solution per una funzione armonica $u$ con la funzione di Green. Che cosa dice sulla carica sulla parete?
3. Dimostra che la palla forata $0 < |y| < 1$ non ha funzione di Green nel senso della @def:pgn-green. Quindi il ragionamento fisico richiede una condizione sulla parete.
:::

::: exercise exr:pgn-perron-1923 {level=4 source=perron1923}
Il metodo di Perron può partire anche dall'alto. Per $U$ aperto limitato e $g$ continua su $\partial U$, sia $\bar u_g$ l'estremo inferiore di tutte le funzioni $w$ continue su $\bar U$ e superarmoniche su $U$ con $w \ge g$ su $\partial U$.

1. Dimostra che $\bar u_g = -u_{-g}$, che $\bar u_g$ è armonica, e che $u_g \le \bar u_g$.
2. Dimostra che $u_g = \bar u_g$ se tutti i punti del bordo sono regolari.
3. Dimostra che $u_g = \bar u_g$ anche nell'@ex:pgn-punctured-ball.
:::

::: exercise exr:pgn-ellipsoid-square {level=2 compute=true}
Sia $U$ l'ellissoide con centro $0$ e semiassi $1$, $0.8$ e $0.6$, e sia $g(x) = x_1^2$. Usa l'@alg:pgn-charges con $k = 25, 50, 100, 200$ cariche sull'ellissoide che è $s = 1.5, 2, 3, 4$ volte più grande. Annota l'errore massimo sul bordo. Poi trova la soluzione esatta nella forma $x_1^2 + c \, q(x)$ con un polinomio $q$ che è $0$ su $\partial U$, e annota l'errore massimo all'interno.
:::

::: exercise exr:pgn-lean-radial {level=1 lean=true}
In Lean con Mathlib, dimostra che $w(r) = \frac1r$ soddisfa $w'' + \frac2r w' = 0$ per $r > 0$. Questa è l'equazione delle funzioni armoniche radiali in $\mathbb{R}^3$.
:::

## Approfondimenti

- La funzione di Green è simmetrica: una sorgente in $x$ riscalda $y$ quanto una sorgente in $y$ riscalda $x$. È plausibile per un punto in un'insenatura stretta? Che cosa diresti a chi non ci crede?
- Un computer può risolvere il problema di Dirichlet per quasi ogni regione. A che cosa serve ancora la formula di Poisson?
- Insegna il metodo delle immagini a qualcuno che ha uno specchio e una lampada. Che cosa mostra correttamente lo specchio, e dove l'immagine inganna?
- Progetto: prolunga il programma a un cubo, e metti delle cariche all'esterno degli spigoli e dei vertici. Come cambia l'errore sul bordo, e dove è massimo?
