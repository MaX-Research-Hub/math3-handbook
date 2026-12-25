---
title: Sviluppi in autofunzioni
source: content/N4-ordinary-differential-equations/08-sturm-liouville/06-strm-expansion.md
source_hash: "da108ce1"
translator: agent
reviewed_by: ""
---

Una matrice simmetrica di dimensione $n$ ha una base ortonormale di autovettori, e ogni vettore è la somma delle sue componenti lungo di essi. Per un problema regolare di Sturm-Liouville le autofunzioni normalizzate $\varphi_1, \varphi_2, \dots$ formano un insieme ortonormale infinito rispetto a $\langle \cdot , \cdot \rangle_w$. Questa sezione dimostra che sono complete: ogni funzione continua è la somma delle sue componenti $\langle f, \varphi_k \rangle_w \varphi_k$, in media, e uniformemente quando $f$ è abbastanza liscia. Lo strumento è la funzione di Green del Capitolo 7, che trasforma l'operatore differenziale in un operatore integrale compatto. Tutte le funzioni di questa sezione sono reali.

## L'operatore di Green

Possiamo supporre che $0$ non sia un autovalore, e addirittura che $\lambda_1 > 0$. Infatti, sostituendo $q$ con $q + c w$, dove $c$ è una costante, l'equazione diventa $L y + c w y = (\lambda + c) w y$. Questo mantiene le autofunzioni e trasla ogni autovalore di $c$, e per $c > -\lambda_1$ tutti gli autovalori traslati sono positivi. Allora il problema $L y = g$ con le condizioni @eq:strm-conditions ha una e una sola soluzione per ogni $g$ continua, per il @thm:bvp-alternative. Per la @prop:bvp-green-symmetric, applicata all'operatore $-L = (p y')' - q y$ nella forma @eq:bvp-self-adjoint, si ha
$$ y(t) = \int_a^b G(t, s) \, g(s) \, ds $$
con un nucleo continuo $G(t, s) = G(s, t)$ sul quadrato $[a, b]^2$.

::: proposition prop:strm-green-compact (L'operatore di Green)
Sia $\lambda_1 > 0$ e per una $f$ continua su $[a, b]$ sia
$$ K f(t) = \int_a^b G(t, s) \, f(s) \, w(s) \, ds . $$ {#eq:strm-green-operator}
Allora:

1. $y = K f$ è la soluzione di $L y = w f$ con le condizioni @eq:strm-conditions. Quindi $K \varphi = \mu \varphi$ con $\mu \ne 0$ e $\varphi \ne 0$ vale esattamente quando $\varphi$ è un'autofunzione con autovalore $1/\mu$, e $K f = 0$ solo per $f = 0$.
2. $K$ è simmetrico: $\langle K f, g \rangle_w = \langle f, K g \rangle_w$.
3. Esiste una costante $M$ tale che $\max |K f| \le M \| f \|_w$, e ogni successione $f_n$ con $\| f_n \|_w \le 1$ ha una sottosuccessione per cui $K f_n$ converge uniformemente su $[a, b]$.
:::

::: proof
La prima parte è la formula della soluzione con $g = w f$. Se $K f = 0$, allora $w f = L(K f) = 0$, e $f = 0$ poiché $w > 0$. La seconda parte segue dal teorema di Fubini e da $G(t, s) = G(s, t)$: entrambi i membri sono uguali a $\int\!\!\int G(t, s) f(s) g(t) w(s) w(t) \, ds \, dt$.

Per la terza parte, applichiamo il @thm:cip-cauchy-schwarz al prodotto interno pesato di $G(t, \cdot)$ e $f$:
$$ \begin{gathered} |K f(t)| \le \Big( \int_a^b G(t, s)^2 \, w(s) \, ds \Big)^{1/2} \| f \|_w , \\[6pt] |K f(t) - K f(t')| \le \Big( \int_a^b \big( G(t, s) - G(t', s) \big)^2 w(s) \, ds \Big)^{1/2} \| f \|_w . \end{gathered} $$
La prima disuguaglianza dà $M$. Poiché $G$ è uniformemente continua sul quadrato, il secondo integrale è piccolo quando $|t - t'|$ è piccolo, uniformemente in $s$. Quindi le funzioni $K f_n$ sono limitate ed equicontinue, e il @thm:asc-arzela-ascoli dà la sottosuccessione.
:::

La terza parte è una forma più forte del @thm:asc-integral-operator. Lì l'operatore agisce su $C[a, b]$ con la norma del sup. Qui per $f$ basta la norma più debole $\| \cdot \|_w$. Questo è importante, perché lo sviluppo in autofunzioni converge in $\| \cdot \|_w$, non in norma del sup, per una $f$ continua generale.

## Completezza

Il caso simmetrico finito trova gli autovettori come massimizzatori di $\langle K f, f \rangle$ sulla sfera unità. Lo stesso vale per $K$, con la compattezza di $K$ al posto di quella della sfera.

::: theorem thm:strm-expansion (Sviluppo in autofunzioni)
Siano $\varphi_1, \varphi_2, \dots$ le autofunzioni di un problema regolare di Sturm-Liouville, normalizzate con $\| \varphi_k \|_w = 1$, e per una $f$ continua su $[a, b]$ sia $c_k = \langle f, \varphi_k \rangle_w$.

1. Se $c_k = 0$ per ogni $k$, allora $f = 0$.
2. Le somme parziali $S_N f = \sum_{k \le N} c_k \varphi_k$ convergono a $f$ nella norma $\| \cdot \|_w$, e $\sum_k c_k^2 = \| f \|_w^2$.
3. Se $f$ è di classe $C^2$ e soddisfa le condizioni @eq:strm-conditions, allora $\sum_k c_k \varphi_k$ converge a $f$ assolutamente e uniformemente su $[a, b]$.
:::

::: proof
Trasliamo $q$ in modo che $\lambda_1 > 0$. Questo non cambia le $\varphi_k$, e $K \varphi_k = \varphi_k / \lambda_k$ per la @prop:strm-green-compact.

Parte 1. Sia $V$ l'insieme delle funzioni continue $f$ con $\langle f, \varphi_k \rangle_w = 0$ per ogni $k$. Per $f \in V$, $\langle K f, \varphi_k \rangle_w = \langle f, K \varphi_k \rangle_w = \langle f, \varphi_k \rangle_w / \lambda_k = 0$, quindi $K$ manda $V$ in $V$. Sia
$$ m = \sup \big\{ |\langle K f, f \rangle_w| : f \in V , \ \| f \|_w = 1 \big\} , $$
che è finito grazie alla maggiorazione con $M$. Per $f, g \in V$ con norma $1$, la simmetria di $K$ dà $4 \langle K f, g \rangle_w = \langle K(f + g), f + g \rangle_w - \langle K(f - g), f - g \rangle_w \le m \big( \| f + g \|_w^2 + \| f - g \|_w^2 \big) = 4 m$. Con $g = K f / \| K f \|_w$ questo mostra $\| K f \|_w \le m \| f \|_w$ su $V$. Se $m = 0$, allora $K f = 0$ e quindi $f = 0$ per ogni $f \in V$, e la parte 1 vale.

Supponiamo $m > 0$, e scegliamo $f_n \in V$ con $\| f_n \|_w = 1$ e $\langle K f_n, f_n \rangle_w \to \mu$, dove $|\mu| = m$. Per la @prop:strm-green-compact possiamo supporre che $K f_n \to g$ uniformemente. Ora
$$ \| K f_n - \mu f_n \|_w^2 = \| K f_n \|_w^2 - 2 \mu \langle K f_n, f_n \rangle_w + \mu^2 \le 2 m^2 - 2 \mu \langle K f_n, f_n \rangle_w \to 0 . $$
Quindi $\mu f_n \to g$ in $\| \cdot \|_w$, e $\| g \|_w = |\mu| = m > 0$. La maggiorazione con $M$ dà $K(\mu f_n) \to K g$ uniformemente, mentre $K(\mu f_n) = \mu K f_n \to \mu g$. Quindi $K g = \mu g$ con $g \ne 0$, e $g$ è un'autofunzione con autovalore $1/\mu$. Inoltre $\langle g, \varphi_k \rangle_w = \lim \mu \langle f_n, \varphi_k \rangle_w = 0$ per ogni $k$. Ma per il @thm:strm-oscillation e la @prop:strm-simple, $g$ è un multiplo di una certa $\varphi_j$, e $\langle g, \varphi_j \rangle_w = 0$ impone $g = 0$. Questa contraddizione dimostra che $m = 0$.

Parte 3. Sia $h = L f / w$, che è continua. Per la parte 1 della @prop:strm-green-compact, $f = K h$, e $c_k = \langle K h, \varphi_k \rangle_w = \langle h, \varphi_k \rangle_w / \lambda_k = d_k / \lambda_k$. Per la @prop:cip-bessel, $\sum_k d_k^2 \le \| h \|_w^2$. Per $t$ fisso, i coefficienti di $G(t, \cdot)$ sono $\langle G(t, \cdot), \varphi_k \rangle_w = K \varphi_k(t) = \varphi_k(t) / \lambda_k$, e la disuguaglianza di Bessel dà di nuovo
$$ \sum_k \frac{\varphi_k(t)^2}{\lambda_k^2} \le \int_a^b G(t, s)^2 \, w(s) \, ds \le M^2 . $$
Per la disuguaglianza di Cauchy-Schwarz per le somme, $\sum_{k \ge N} |c_k \varphi_k(t)| \le \big( \sum_{k \ge N} d_k^2 \big)^{1/2} M$, che tende a $0$ uniformemente in $t$. Quindi la serie converge assolutamente e uniformemente a una funzione continua $u$. L'integrazione termine a termine dà $\langle u, \varphi_k \rangle_w = c_k$, quindi $u - f$ appartiene a $V$, e $u = f$ per la parte 1.

Parte 2. La somma $S_N f$ è la proiezione ortogonale di $f$ sullo spazio generato da $\varphi_1, \dots, \varphi_N$, quindi è il punto di questo spazio più vicino a $f$ (@thm:best-approximation), e $\| f - S_N f \|_w^2 = \| f \|_w^2 - \sum_{k \le N} c_k^2$. Sia $\varepsilon > 0$. Esiste una funzione $u$ di classe $C^2$ che si annulla vicino a $a$ e vicino a $b$ con $\| f - u \|_w < \varepsilon$: prendiamo un polinomio vicino a $f$ in norma del sup per il @thm:sw-weierstrass. Moltiplichiamolo poi per una funzione $C^2$ a valori in $[0, 1]$ che è $0$ vicino agli estremi e $1$ fuori di due intervalli brevi agli estremi. Una $u$ di questo tipo soddisfa le condizioni @eq:strm-conditions, quindi $S_N u \to u$ uniformemente per la parte 3. Per $N$ grande,
$$ \| f - S_N f \|_w \le \| f - S_N u \|_w \le \| f - u \|_w + \| u - S_N u \|_w < 2 \varepsilon . $$
Quindi $\| f - S_N f \|_w \to 0$, e la formula precedente dà $\sum_k c_k^2 = \| f \|_w^2$.
:::

La serie $\sum_k c_k \varphi_k$ è lo **sviluppo in autofunzioni** di $f$, e la parte 2 è la sua identità di Parseval. Per $-y'' = \lambda y$ su $[0, 1]$ con condizioni di Dirichlet, $\varphi_k = \sqrt2 \sin k\pi t$, e il teorema dà la convergenza della serie di Fourier in seni che il Capitolo 7 ha assunto nell'@ex:bvp-sine-series. Con condizioni di Neumann dà la serie in coseni. Le condizioni periodiche non sono separate, e i loro autovalori possono non essere semplici, ma una dimostrazione analoga funziona anche per queste. N8 tratta le serie di Fourier in modo autonomo.

## Uno sviluppo per la corda variabile

Per la corda dell'@ex:strm-euler le autofunzioni $y_k = \sqrt{1 + t} \sin\big( k\pi \ln(1 + t) / \ln 2 \big)$ hanno $\| y_k \|_w^2 = \frac{\ln 2}{2}$, per la sostituzione $s = \ln(1 + t)/\ln 2$. La @fig:strm-expansion mostra lo sviluppo della funzione a tenda $f(t) = \min(t, 1 - t)$, con i coefficienti $c_k = \langle f, y_k \rangle_w / \| y_k \|_w^2$. I primi quattro sono $0.3279$, $-0.0436$, $-0.0266$ e $0.0188$. A differenza della serie in seni della tenda, i coefficienti pari non sono $0$, poiché le autofunzioni non sono simmetriche rispetto a $t = \frac12$. L'errore massimo delle somme parziali è $0.113$ per $N = 1$, $0.063$ per $N = 3$ e $0.014$ per $N = 15$, sempre nello spigolo. La tenda ha uno spigolo, quindi non è di classe $C^2$ e la parte 3 non si applica. Ciononostante la convergenza è uniforme, come per la serie in seni della tenda nell'@exr:bvp-fourier-tent.

::: figure fig:strm-expansion {fig=n4-strm-expansion width=1.0}
La tenda $f(t) = \min(t, 1 - t)$ (grigia) e le somme parziali del suo sviluppo nelle autofunzioni della corda $-y'' = \lambda y / (1 + t)^2$ con $y(0) = y(1) = 0$, per $N = 1$ (punteggiata), $3$ (tratteggiata) e $15$ (continua). Gli errori massimi sono $0.113$, $0.063$ e $0.014$, e l'errore nella norma $\| \cdot \|_w$ per $N = 15$ è inferiore a $0.003$.
:::

## Risolvere equazioni con lo sviluppo

Lo sviluppo diagonalizza $L$, come una base di autovettori diagonalizza una matrice simmetrica. Siano $\lambda$ un numero che non è un autovalore e $g$ continua. Se $y$ è la soluzione di $L y - \lambda w y = w g$ con le condizioni, allora l'identità di Lagrange dà $\langle y, \varphi_k \rangle_w (\lambda_k - \lambda) = \langle g, \varphi_k \rangle_w$, quindi
$$ y = \sum_k \frac{\langle g, \varphi_k \rangle_w}{\lambda_k - \lambda} \, \varphi_k . $$ {#eq:strm-resolvent}
Allo stesso modo l'equazione del calore $c(t) u_\tau = (k(t) u_t)_t$ di una barra con le condizioni agli estremi @eq:strm-conditions ha la soluzione $u(t, \tau) = \sum_k a_k e^{-\lambda_k \tau} \varphi_k(t)$, dove $a_k$ sono i coefficienti della temperatura iniziale rispetto al peso $c$. Ogni modo decade con la propria rapidità, e per tempi grandi il primo modo, che non ha zeri, domina gli altri. Questo è il metodo di separazione delle variabili, e N9 si basa su di esso.

::: check chk:strm-expansion
1. Perché si può sostituire $q$ con $q + c w$ senza cambiare le autofunzioni?
2. Trova i coefficienti di $f = \sin \pi t + 3 \sin 2\pi t$ nelle autofunzioni $\sqrt2 \sin k\pi t$ della corda con condizioni di Dirichlet.
3. Per il problema con $\lambda_1 > 0$, quali sono gli autovalori dell'operatore $K$?
:::
