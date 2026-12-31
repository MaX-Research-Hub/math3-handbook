---
title: Soluzioni
source: content/G6-riemann-surfaces/09-uniformization/solutions.md
source_hash: "a9843098"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:unfm-models
1. $z \mapsto e^z$ manda la striscia su $H$. Quindi $z \mapsto \frac{e^z - i}{e^z + i}$ è un'applicazione di questo tipo.
2. Un'applicazione olomorfa $\mathbb{C} \setminus \{ 0 \} \to \mathbb{D}$ è limitata, quindi ha una singolarità eliminabile in $0$ e si estende a una funzione intera limitata. Quindi è costante.
3. $z + 1$ non ha punti fissi. L'applicazione $- 1/z$ fissa esattamente i punti con $z^2 = -1$, e solo $i$ appartiene a $H$.
:::

::: answer chk:unfm-subharmonic
1. La media di $|z|^2$ sulla circonferenza di centro $a$ e raggio $s$ è $|a|^2 + s^2 \geq |a|^2$. Su $|z| = \rho$ si ha $u = \rho^2$, quindi $u_B = \rho^2$.
2. Per la proprietà della media $|f(p)|$ è il modulo della media di $f$ su una circonferenza piccola, che è al più la media di $|f|$. Questo è il criterio locale.
3. Dà un punto di bordo di $W'$. Su una $X$ compatta con $W = X$, con $u = 1$ e $h = 0$ la condizione su $\partial W = \varnothing$ è soddisfatta, ma $u \leq h$ è falsa.
:::

::: answer chk:unfm-perron
1. La costante $5$, poiché appartiene a $\mathcal{F}$.
2. Sì, per la @prop:unfm-max-subharmonic e la @prop:unfm-poisson-modification. Contiene tutte le costanti, quindi l'inviluppo è $\infty$.
3. $\omega_\Omega = \frac{\log(\rho/|z|)}{\log(\rho/r)}$. Tende a $1$ per $\rho \to \infty$.
:::

::: answer chk:unfm-green
1. $\log \left| \frac{z + i}{z - i} \right|$, da $z \mapsto \frac{z - i}{z + i}$ e $- \log |w|$ su $\mathbb{D}$.
2. $|b - a| = |a - b|$ e $|1 - \bar{a} b| = |1 - \bar{b} a|$, poiché i due numeri sono coniugati.
3. La funzione $z$ è limitata e olomorfa su $X$, e non è costante. Per il @lem:unfm-liouville, $X$ non ha funzioni di taglio piccole. Quindi il @thm:unfm-green dà la funzione di Green.
:::

::: answer chk:unfm-theorem
1. Che $f_p$ è iniettiva vicino a $q$ fa parte dell'enunciato. La stima funziona per uno zero di ordine qualsiasi $m \geq 1$, poiché $- m \log |z| \geq - \log |z|$ vicino a $q$.
2. $G_p = - \log |f|$, per la @prop:unfm-green-disc e l'applicazione biolomorfa $f$.
3. Parte 1 della @prop:unfm-dipole. La forma chiusa $\sigma - d(\frac{\chi}{z})$ non è $dS$. Altrimenti ci sarebbe una funzione con un solo polo semplice. Sarebbe un'applicazione di grado $1$ dal toro a $\mathbb{P}^1$, cioè un'applicazione biolomorfa.
:::

::: answer chk:unfm-quotients
1. $\mathbb{D}$ in tutti e due i casi. Tutti e due i gruppi sono liberi su più di un generatore, quindi non sono abeliani. Le superfici non iperboliche hanno gruppi abeliani.
2. Il gruppo è abeliano. Per la @prop:unfm-list i gruppi abeliani che compaiono sono $1$, $\mathbb{Z}$ e $\mathbb{Z}^2$.
3. $\log \lambda = \frac{2 \pi^2}{\log 2} \approx 28.48$, quindi $\lambda = e^{2 \pi^2/\log 2}$.
:::

::: answer chk:unfm-metrics
1. La metrica è $2 m_{\mathbb{D}}$. Un fattore costante $c$ non cambia $\Delta \log \lambda$, e divide $K$ per $c^2$. Quindi $K = - \frac{1}{4}$.
2. $\cosh d = 1 + \frac{2}{2 \cdot 1 \cdot 2} = \frac{3}{2}$, quindi $d \approx 0.9624$.
3. La funzione $e^f$ non assume il valore $0$, e non assume il valore $1$, poiché $e^g \neq 0$. Per il @thm:unfm-picard è costante. Quindi la funzione continua $f$ ha valori in un insieme discreto $c + 2 \pi i \mathbb{Z}$, ed è costante. Lo stesso vale per $g$.
:::

## Esercizi

::: solution exr:unfm-automorphisms
1. Sia $g(z) = az + b$. Allora $g(T(z)) = az + a + b$ e $T(g(z)) = az + b + 1$. Quindi $a = 1$, e $g$ è una traslazione.
2. Qui $\Gamma$ è formato dalle applicazioni $z \mapsto z + n$. Ogni automorfismo ha un sollevamento $g(z) = az + b$ con $g \Gamma g^{-1} = \Gamma$. L'applicazione $g T g^{-1}$ è $z \mapsto z + a$, quindi $a \mathbb{Z} = \mathbb{Z}$ e $a = \pm 1$. Con $w = e^{2 \pi i z}$ e $c = e^{2 \pi i b}$ gli automorfismi sono $w \mapsto cw$ e $w \mapsto c/w$ con $c \neq 0$. Sono tutti automorfismi.
:::

::: solution exr:unfm-green-examples
1. $G_a(0) = - \log |a|$. La curva $G_a = t$ è la controimmagine della circonferenza $|w| = e^{-t}$ con l'applicazione di Möbius $\varphi(z) = \frac{z - a}{1 - \bar{a} z}$. La controimmagine è una circonferenza o una retta, e sta in $\mathbb{D}$, quindi è una circonferenza.
2. Sia $\sqrt{z}$ la radice con parte reale positiva. Manda la regione sul semipiano destro e $1$ in $1$. Quindi $s \mapsto \frac{s - 1}{s + 1}$ manda il semipiano su $\mathbb{D}$ e $1$ in $0$. Quindi $G_1(z) = \log \left| \frac{\sqrt{z} + 1}{\sqrt{z} - 1} \right|$.
:::

::: solution exr:unfm-curvature-examples
1. $\log \lambda = a \log |z|$ è armonica, quindi $K = 0$.
2. $\Delta |z|^2 = 4$ e $\lambda^2 = e^{2 |z|^2}$, quindi $K = - 4 e^{- 2 |z|^2}$.
3. $\log \lambda = - \log \cos x$ ha derivata seconda $\frac{1}{\cos^2 x} = \lambda^2$, quindi $K = -1$. La metrica è il pullback di $m_H$ con $z \mapsto i e^{iz}$.
:::

::: solution exr:unfm-classify
1. $\mathbb{D}$. Se $\mathbb{C}$ o $\mathbb{P}^1$ ricoprissero la superficie, allora $\pi$ sarebbe limitata e quindi costante.
2. $\mathbb{D}$. La superficie non è compatta, quindi un rivestimento da $\mathbb{P}^1$ è impossibile. Un'applicazione di rivestimento $\pi \colon \mathbb{C} \to \mathbb{C} \setminus \mathbb{Z}$ sarebbe una funzione intera non costante che omette $0$ e $1$, contro il @thm:unfm-picard.
3. $\mathbb{D}$. Il genere è $3$ per la @prop:brc-plane-curve-genus.
4. $\mathbb{C}$. La curva è biolomorfa a $\mathbb{C} \setminus \{ 0 \}$ con la coordinata $x$.
:::

::: solution exr:unfm-plane-not-disc
1. Un'applicazione biolomorfa trasporta le funzioni di Green in funzioni di Green. Il disco le ha per la @prop:unfm-green-disc, e $\mathbb{C}$ non ne ha per la @prop:unfm-compact-no-green e il @thm:unfm-green.
2. Per la @prop:unfm-models gli automorfismi di $\mathbb{C}$ senza punti fissi sono traslazioni, e queste commutano. Su $H \cong \mathbb{D}$ le applicazioni $z + 1$ e $2z$ non hanno punti fissi, ma $2(z + 1) \neq 2z + 1$.
3. Sia $\lambda \, |dz|$ una metrica di questo tipo. Le traslazioni sono isometrie, quindi $\lambda$ è costante. L'applicazione $z \mapsto 2z$ trasforma $\lambda$ in $2 \lambda$. Quindi $\lambda = 0$, il che non è ammesso. Il disco ha la metrica $m_{\mathbb{D}}$ con questa proprietà.
:::

::: solution exr:unfm-smooth-subharmonic
1. Sia $B = \{ |z| \leq \rho \}$ e $v = u - u_B + \varepsilon |z|^2$ su $B$. In $\operatorname{int} B$ si ha $\Delta v \geq 4 \varepsilon > 0$. In un massimo in $\operatorname{int} B$ tutte e due le derivate seconde sarebbero al più $0$. Quindi il massimo è su $\partial B$, dove $v = \varepsilon \rho^2$. Quindi $u - u_B \leq \varepsilon \rho^2$ su $B$. Sia $\varepsilon \to 0$.
2. Per una funzione reale $\Delta = 4 \, \partial_z \partial_{\bar{z}}$. Prima $\partial_{\bar{z}} \log(1 + f \bar{f}) = \frac{f \overline{f'}}{1 + f \bar{f}}$. Poi
$$ \Delta \log(1 + |f|^2) = 4 \, \frac{f' \overline{f'} (1 + f \bar{f}) - f \overline{f'} f' \bar{f}}{(1 + f \bar{f})^2} = \frac{4 |f'|^2}{(1 + |f|^2)^2} . $$
3. Per le parti 1 e 2, $\log(1 + |f|^2)$ è subarmonica. Su una superficie compatta è costante. Quindi il suo laplaciano è $0$, e $f' = 0$ in ogni carta.
:::

::: solution exr:unfm-no-green
1. Sia $h$ una funzione armonica positiva su $X \setminus \{ p \}$ con un polo logaritmico in $p$. Allora $h \to \infty$ in $p$. Fuori da un piccolo disco aperto attorno a $p$ l'insieme è compatto, quindi $h$ ha un minimo su $X \setminus \{ p \}$. Per la @prop:unfm-maximum $h$ è costante: contraddizione.
2. Sia $h$ una funzione armonica positiva su $\mathbb{C} \setminus \{ 0 \}$ con un polo logaritmico in $0$. La restrizione di $h$ a $|z| < R$ è positiva. Il disco $|z| < R$ ha funzione di Green $\log(R/|z|)$, per la @prop:unfm-green-disc applicata a $z/R$. È la più piccola funzione di questo tipo, quindi $h(z) \geq \log(R/|z|)$ per ogni $R > |z|$. Allora $h(z) = \infty$: contraddizione. Lo stesso ragionamento funziona per ogni altro polo.
:::

::: solution exr:unfm-flat-cylinder
1. Con $w = e^z$ si ha $|dw| = |w| \, |dz|$. Quindi $m = \frac{|dw|}{|w|}$.
2. La lunghezza è $\frac{2 \pi r}{r} = 2 \pi$ per ogni $r$. L'area è $\int_1^R \frac{2 \pi t \, dt}{t^2} = 2 \pi \log R$. Con questa metrica $X$ è un cilindro infinito di circonferenza $2 \pi$.
3. Ora $|dw| = 2 \pi |w| \, |dz|$, e $m = \frac{|dw|}{2 \pi |w|}$. Quindi la metrica dipende dalla scelta dell'applicazione di rivestimento, e solo una superficie iperbolica ha una metrica determinata in questo modo.
:::

::: solution exr:unfm-constant-maps
1. Sia $\pi \colon M \to X$ il rivestimento da un modello. Un'applicazione olomorfa $f \colon \mathbb{P}^1 \to X$ ha un sollevamento $\tilde{f} \colon \mathbb{P}^1 \to M$, che è olomorfa per il @lem:unfm-cover. Se $f$ non è costante, nemmeno $\tilde{f}$ lo è, quindi $M$ è compatta per la @prop:rsurf-onto. Allora $M = \mathbb{P}^1$, e $X \cong \mathbb{P}^1$ per la @prop:unfm-list.
2. Componi l'applicazione con $\mathbb{C} \to \mathbb{C}/\Lambda$. La superficie è ricoperta da $\mathbb{D}$, quindi la composizione ha un sollevamento olomorfo $\mathbb{C} \to \mathbb{D}$, che è costante.
:::

::: solution exr:unfm-hyperbolic-maps
1. Siano $\pi_X$ e $\pi_Y$ i rivestimenti da $\mathbb{D}$. L'applicazione $f \circ \pi_X$ ha un sollevamento olomorfo $F \colon \mathbb{D} \to \mathbb{D}$ con $\pi_Y \circ F = f \circ \pi_X$. Sia $\tilde{\gamma}$ un sollevamento di $\gamma$ a $\mathbb{D}$. Le applicazioni di rivestimento conservano le lunghezze. Quindi $\gamma$ ha la lunghezza di $\tilde{\gamma}$, e $f \circ \gamma = \pi_Y \circ F \circ \tilde{\gamma}$ ha la lunghezza di $F \circ \tilde{\gamma}$. Questa è al più la lunghezza di $\tilde{\gamma}$ per la @prop:unfm-hyperbolic-metric.
2. L'applicazione di rivestimento è $w = e^{2 \pi i z}$ su $H$, per l'@ex:unfm-rings. Con $y = \operatorname{Im} z$ si ha $|w| = e^{-2 \pi y}$, quindi $\log(1/|w|) = 2 \pi y$, e $|dw| = 2 \pi |w| \, |dz|$. Quindi il pullback della metrica data è $\frac{|dz|}{y} = m_H$.
3. La lunghezza è $\frac{2 \pi r}{r \log(1/r)} = \frac{2 \pi}{\log(1/r)}$, che tende a $0$.
:::

::: solution exr:unfm-prove-perron
1. Prendi $v_n \in \mathcal{F}$ con $v_n(x_0) \to s(x_0)$ e $w_n = (\max(v_1, \dots, v_n))_B$. Per le due proprietà di una famiglia di Perron $w_n \in \mathcal{F}$, quindi $w_n \leq s$. I massimi crescono con $n$, e così anche le funzioni $w_n$, per la @prop:unfm-poisson-modification. Poiché $v_n(x_0) \leq w_n(x_0) \leq s(x_0)$, il limite in $x_0$ è $s(x_0)$.
2. Per il principio di Harnack $w$ è armonica, poiché $w(x_0) < \infty$. Sia $x_1 \in \operatorname{int} B$ e $v_n' \in \mathcal{F}$ con $v_n'(x_1) \to s(x_1)$. Poni $w_n' = (\max(v_1, \dots, v_n, v_1', \dots, v_n'))_B$. Cresce verso una funzione $w'$ con $w \leq w' \leq s$ e $w'(x_1) = s(x_1)$. Poiché $w'(x_0) \leq s(x_0) < \infty$, $w'$ è armonica. La funzione armonica $w' - w \geq 0$ è $0$ in $x_0$, quindi è $0$ per la @prop:unfm-maximum. Quindi $w(x_1) = s(x_1)$.
3. Se $s(x_0) < \infty$ per un punto di $\operatorname{int} B$, allora $s$ è armonica su $\operatorname{int} B$ per la parte 2. Altrimenti $s = \infty$ su $\operatorname{int} B$. Quindi sia $\{ s < \infty \}$ sia $\{ s = \infty \}$ sono aperti. Poiché $W$ è connessa, uno di essi è $W$.
:::

::: solution exr:unfm-prove-uniformization
1. Vicino a ogni punto esiste una $F$ olomorfa con $|F| = e^{-G_p}$: fuori da $p$ prendi $e^{- (G_p + i G_p^*)}$ con una funzione coniugata su un disco, e vicino a $p$ prendi $z e^{- (k + i k^*)}$ con $k = G_p + \log |z|$. Due di queste funzioni su un insieme connesso differiscono per un fattore costante di modulo $1$. Quindi i germi di queste funzioni formano uno spazio di rivestimento di $X$. Poiché $X$ è semplicemente connessa, ammette una sezione. La sezione dà $f_p$. Si ha $|f_p| < 1$, poiché $G_p > 0$.
2. Sia $a = f_p(q)$, $F = \frac{f_p - a}{1 - \bar{a} f_p}$, $h = - \log |F|$, e sia $Z$ l'insieme degli zeri di $F$. Sia $v \in \mathcal{F}_q$ e $\varepsilon > 0$. Allora $v - (1 + \varepsilon) h$ tende a $- \infty$ in $q$, per ogni ordine $m \geq 1$ dello zero, e negli altri punti di $Z$. È negativa fuori da un insieme compatto. Per il principio di confronto è al più $0$. Quindi $G_q \leq h$. In $p$ questo dice $G_q(p) \leq - \log |a| = G_p(q)$. Scambia $p$ e $q$ per ottenere l'uguaglianza.
3. La funzione armonica $h - G_q \geq 0$ su $X \setminus Z$ è $0$ in $p$, quindi è $0$. Quindi $h$ è finita fuori da $q$, e $Z = \{ q \}$. Cioè, $f_p$ assume il valore $a$ solo in $q$. Questo vale per ogni $q \neq p$, e il valore $0$ è assunto solo in $p$. Quindi $f_p$ è iniettiva, e $X$ è biolomorfa a $f_p(X) \subseteq \mathbb{D}$. Questa è una regione semplicemente connessa diversa da $\mathbb{C}$. Per il @thm:rmt-riemann-mapping è biolomorfa a $\mathbb{D}$.
:::

::: solution exr:unfm-prove-picard
1. Sia $f$ una funzione che omette $a \neq b$. Allora $\frac{f - a}{b - a}$ è un'applicazione $\mathbb{C} \to \mathbb{C} \setminus \{ 0, 1 \}$. Questa superficie ha un gruppo non abeliano, quindi è ricoperta da $\mathbb{D}$. Il sollevamento $\mathbb{C} \to \mathbb{D}$ è olomorfo, poiché l'applicazione di rivestimento è localmente biolomorfa, ed è costante per il teorema di Liouville. Quindi $f$ è costante.
2. Un punto fisso di $f$ è un punto fisso di $f \circ f$, quindi $f$ non ne ha, e $h$ è intera. Omette $0$, e omette $1$, poiché $f(f(z)) = f(z)$ farebbe di $f(z)$ un punto fisso di $f$. Quindi $h$ è una costante $c \neq 0, 1$, e
$$ f(f(z)) - z = c \, (f(z) - z) . $$
La derivata dà $f'(z) \, (f'(f(z)) - c) = 1 - c \neq 0$. Quindi $f'$ non ha zeri, e $f'(f(z))$ non è mai $c$. La funzione intera $f' \circ f$ omette $0$ e $c$, quindi è costante. La funzione $f$ non è costante, poiché una costante ha un punto fisso. Quindi $f(\mathbb{C})$ è aperto, e $f'$ è costante su questo aperto, quindi ovunque. Così $f(z) = a z + b$. Senza punti fissi, $a = 1$ e $b \neq 0$.
:::

::: solution exr:unfm-curvature-comparison
1. La metrica $\lambda_r \, |dz|$ su $|z| < r$ è il pullback di $m_{\mathbb{D}}$ con $z \mapsto z/r$, quindi ha curvatura $-1$. Su $|z| \leq r$ la funzione $\lambda$ è limitata, e $\lambda_r \to \infty$ per $|z| \to r$. Allora $\lambda/\lambda_r$ ha un massimo in un punto $z_0$. Abbiamo
$$ 0 \geq \Delta \log \lambda - \Delta \log \lambda_r = - K \lambda^2 - \lambda_r^2 \geq \lambda^2 - \lambda_r^2 . $$
Quindi $\lambda \leq \lambda_r$ in $z_0$, e poi su $|z| < r$. Fai tendere $r \to 1$.
2. Siano $m_1 = \lambda_1 \, |dz|$ e $m_2 = \lambda_2 \, |dz|$ due metriche di questo tipo. Per l'@eq:unfm-metric-change il rapporto $\lambda_1/\lambda_2$ è una funzione su $X$. Nel suo massimo vale $0 \geq \Delta \log \lambda_1 - \Delta \log \lambda_2 = \lambda_1^2 - \lambda_2^2$. Quindi $\lambda_1 \leq \lambda_2$ in quel punto, e poi su $X$. Scambiando le metriche ottieni $\lambda_1 = \lambda_2$.
:::

::: solution exr:unfm-exhaustion
1. Per il @thm:unfm-uniformization applicato a $\Omega_n$, una superficie con funzione di Green, esiste un'applicazione biolomorfa $g_n \colon \Omega_n \to \mathbb{D}$. Dopo un automorfismo di $\mathbb{D}$ si ha $g_n(p) = 0$. Sia $c$ la sua derivata in $p$ nella carta $z$. Poiché $g_n$ è iniettiva, $c \neq 0$. Poni $f_n = g_n/c$ e $R_n = 1/|c|$. L'applicazione $F = f_{n + 1} \circ f_n^{-1}$ da $|w| < R_n$ a $|w| < R_{n + 1}$ ha $F(0) = 0$ e $F'(0) = 1$. Per il lemma di Schwarz applicato a $F(R_n \zeta)/R_{n + 1}$ ottieni $R_n/R_{n + 1} \leq 1$.
2. Fissa $m$. Per $n \geq m$ l'applicazione $F_n = f_n \circ f_m^{-1}$ su $|\zeta| < R_m$ soddisfa le condizioni con $R = R_m$. Quindi queste applicazioni sono limitate su ogni disco $|\zeta| \leq \rho < R_m$ da un numero. Per il @thm:rmt-montel una sottosuccessione converge uniformemente sugli insiemi compatti, e così anche la successione delle $f_n$ su $\Omega_m$. Ripeti per $m = 1, 2, \dots$, ogni volta con una sottosuccessione della precedente, e prendi la successione diagonale. Converge uniformemente sui sottoinsiemi compatti di ogni $\Omega_m$, e ogni sottoinsieme compatto di $X$ è contenuto in qualche $\Omega_m$. Il limite $f$ ha derivata $1$ in $p$, quindi non è costante su nessun $\Omega_m$. Per il @cor:argp-univalent-limits è iniettiva su ogni $\Omega_m$, quindi è iniettiva su $X$.
3. Un cammino chiuso in $X$ è un insieme compatto, quindi sta in qualche $\Omega_m$ ed lì è contraibile. Quindi $X$ è semplicemente connessa, ed è biolomorfa alla regione semplicemente connessa $f(X) \subseteq \mathbb{C}$. Questa è $\mathbb{C}$, oppure per il @thm:rmt-riemann-mapping è biolomorfa a $\mathbb{D}$.
:::

::: solution exr:unfm-algebraic-functions
1. Sia $\pi \colon M \to X$ e $\Gamma$ come nel @thm:unfm-quotients. Siano $x(t)$ e $y(t)$ le composizioni delle funzioni meromorfe $x$ e $y$ su $X$ con $\pi$. Soddisfano $F = 0$, e sono invarianti poiché $\pi \circ g = \pi$ per $g \in \Gamma$.
2. In genere $0$ si ha $M = X = \mathbb{P}^1$, quindi $x(t)$ e $y(t)$ sono funzioni razionali (@prop:rsurf-sphere-functions). In genere $1$ si ha $M = \mathbb{C}$ e un reticolo $\Gamma$, quindi sono funzioni ellittiche.
3. Supponi che $x(t)$ non sia costante. Per $t$ fuori da un insieme $E$ privo di punti di accumulazione in $\mathbb{C}$, $(x(t), y(t))$ è un punto dell'aperto $X_0 \subset X$ del @thm:brc-algebraic-function, dove $x$ è una coordinata locale. Questo dà un'applicazione $\varphi \colon \mathbb{C} \setminus E \to X$. È olomorfa, poiché $x \circ \varphi = x(t)$ è olomorfa lì. Sia $t_0 \in E$. Quando $t$ tende a $t_0$, il punto $x(t)$ tende a un punto $x_0 \in \mathbb{P}^1$. La controimmagine in $X$ di un piccolo disco attorno a $x_0$ è un'unione finita di dischi di carta disgiunti. Quindi $\varphi$ manda un disco privato del centro attorno a $t_0$ in uno di loro. Nella sua coordinata $\varphi$ è limitata, quindi la singolarità in $t_0$ è eliminabile. Quindi $\varphi$ si estende a un'applicazione olomorfa $\mathbb{C} \to X$. Poiché $X$ è iperbolica, $\varphi$ ha un sollevamento $\mathbb{C} \to \mathbb{D}$ ed è costante. Allora $x(t)$ è costante: contraddizione. Quindi $x(t)$ è una costante $c$. Il polinomio $F(c, y)$ non è $0$, poiché $F$ è irriducibile di grado positivo in $y$ e $x - c$ non lo divide. Quindi $y(t)$ assume solo un numero finito di valori, ed è costante.
:::

::: solution exr:unfm-compute
1. I valori sono $0.7012$ per il disco e $0.7644$ per il quadrato. La funzione di Green del quadrato con polo $0$ è positiva su $\mathbb{D}$ e ha un polo logaritmico in $0$. La funzione di Green di $\mathbb{D}$ è la più piccola funzione di questo tipo, quindi non è maggiore.
2. I valori sono $0.9446$, $1.6296$ e $2.3168$. Ogni volta che il raggio raddoppia, il valore cresce di circa $\log 2$. Questo è coerente con $\log(R/|z|)$ per $R = n/2$ e $|z| = 4$. I valori non restano limitati, poiché $\mathbb{C}$ non ha funzione di Green.
:::

::: solution exr:unfm-lean
Tutti e due gli enunciati sono in Mathlib.

```lean
import Mathlib.Analysis.Complex.CoveringMap

example : IsCoveringMap
    (fun z : ℂ ↦ (⟨Complex.exp z, z.exp_ne_zero⟩ : {z : ℂ // z ≠ 0})) := by
  exact Complex.isCoveringMap_exp

example (z w : ℂ) : Complex.exp z = Complex.exp w ↔
    ∃ n : ℤ, z = w + n * (2 * Real.pi * Complex.I) := by
  exact Complex.exp_eq_exp_iff_exists_int
```
:::
