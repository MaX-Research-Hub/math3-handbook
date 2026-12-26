---
title: Insiemi connessi per cammini
source: content/N3-real-analysis/06-connectedness/05-mcon-paths.md
source_hash: "1bafec97"
translator: agent
reviewed_by: ""
---

Un insieme sembra connesso quando possiamo camminare da un suo punto a un altro qualsiasi senza uscirne. Questa sezione rende il cammino una funzione continua e confronta il risultato con la connessione.

## Cammini

::: definition def:mcon-path (Cammino)
Un **cammino** in uno spazio metrico $X$ è una funzione continua $\gamma \colon [0, 1] \to X$. Il cammino unisce il suo punto iniziale $\gamma(0)$ al suo punto finale $\gamma(1)$.
:::

::: lean def:mcon-path
:::

::: definition def:mcon-path-connected (Spazio connesso per cammini)
Uno spazio metrico $X$ è **connesso per cammini** quando due suoi punti qualsiasi sono uniti da un cammino in $X$. Un sottoinsieme è connesso per cammini quando lo è con la metrica indotta.
:::

::: lean def:mcon-path-connected
:::

Possiamo invertire i cammini e metterli uno dopo l'altro. Se $\gamma$ unisce $x$ a $y$, allora $t \mapsto \gamma(1 - t)$ unisce $y$ a $x$. Se $\delta$ unisce $y$ a $z$, la funzione
$$ (\gamma \ast \delta)(t) = \begin{cases} \gamma(2t) , & 0 \le t \le \tfrac12 , \\ \delta(2t - 1) , & \tfrac12 \le t \le 1 , \end{cases} $$
unisce $x$ a $z$. È continua sulle due metà chiuse, e le due formule coincidono in $t = \tfrac12$, quindi è continua per l'@exr:mcont-pasting. Dunque «un cammino unisce $x$ a $y$» è una relazione di equivalenza, e le sue classi sono le [componenti per cammini]{.idx} di $X$.

Ogni segmento di $\mathbb{R}^n$ è un cammino, quindi ogni palla di $\mathbb{R}^n$ è connessa per cammini, e così pure $\mathbb{R}^n$. La circonferenza è connessa per cammini: due punti $(\cos s, \sin s)$ e $(\cos t, \sin t)$ sono uniti da $u \mapsto (\cos((1-u)s + ut), \sin((1-u)s + ut))$. L'immagine continua di uno spazio connesso per cammini è connessa per cammini, poiché $f \circ \gamma$ è un cammino quando $\gamma$ lo è.

::: theorem thm:mcon-path-connected (Gli spazi connessi per cammini sono connessi)
Ogni spazio metrico connesso per cammini è connesso.
:::

::: proof
Sia $X$ connesso per cammini e non vuoto, e fissiamo $p \in X$. Per ogni $x \in X$ scegliamo un cammino $\gamma_x$ da $p$ a $x$. La sua immagine $\gamma_x([0, 1])$ è connessa per il @thm:mcon-intervals e il @thm:mcon-image, e contiene $p$ e $x$. Dunque $X$ è l'unione di queste immagini, che hanno il punto comune $p$, ed è connessa per la @prop:mcon-unions.
:::

::: lean thm:mcon-path-connected
:::

## La curva seno del topologo

Il viceversa del @thm:mcon-path-connected non vale. L'esempio classico usa il grafico di $\sin(1/x)$, che oscilla tra $-1$ e $1$ sempre più rapidamente per $x \to 0$ (@fig:mcon-sine-curve).

::: proposition prop:mcon-sine-curve (La curva seno del topologo)
Siano $G = \{ (x, \sin(1/x)) : 0 < x \le 1 \}$ e $J = \{ 0 \} \times [-1, 1]$ in $\mathbb{R}^2$. La **curva seno del topologo** $S = G \cup J$ è connessa ma non connessa per cammini. Nessun cammino in $S$ unisce un punto di $J$ a un punto di $G$.
:::

::: proof
*Connessa.* Il grafico $G$ è connesso per l'@ex:mcon-images. Ciascun punto $(0, y)$ di $J$ è limite di punti di $G$. Prendiamo $\theta \in [-\pi/2, \pi/2]$ con $\sin \theta = y$, e $x_k = 1/(\theta + 2\pi k)$ per $k \ge 1$. Allora $(x_k, \sin(1/x_k)) = (x_k, y) \to (0, y)$. Dunque $G \subseteq S \subseteq \overline{G}$, e $S$ è connessa per la @prop:mcon-closure.

*Non connessa per cammini.* Supponiamo che $\gamma = (x, y) \colon [0, 1] \to S$ sia un cammino con $\gamma(0) \in J$ e $\gamma(1) \in G$. L'insieme $\gamma^{-1}(J)$ è chiuso, poiché $J$ è chiuso e $\gamma$ è continua. Dunque contiene il suo estremo superiore $t_0$, e $t_0 < 1$. Per $t > t_0$ il punto $\gamma(t)$ appartiene a $G$, quindi $x(t) > 0$, mentre $x(t_0) = 0$.

Poiché $\gamma$ è continua in $t_0$, esiste un $\delta > 0$ tale che $\lVert \gamma(t) - \gamma(t_0) \rVert < 1$ per $t \in [t_0, t_1]$, dove $t_1 = \min(t_0 + \delta, 1)$. Allora $x(t_1) > 0$. Per $k$ abbastanza grande i due numeri
$$ a = \frac{1}{\pi/2 + 2\pi k} , \qquad b = \frac{1}{3\pi/2 + 2\pi k} $$
appartengono a $(0, x(t_1))$. Per il @thm:intermediate-value applicato a $x$ su $[t_0, t_1]$ esistono istanti $s, s'$ in questo intervallo con $x(s) = a$ e $x(s') = b$. I punti $\gamma(s)$ e $\gamma(s')$ appartengono a $G$, quindi $y(s) = \sin(1/a) = 1$ e $y(s') = \sin(1/b) = -1$. Dunque
$$ 2 = \lvert y(s) - y(s') \rvert \le \lvert y(s) - y(t_0) \rvert + \lvert y(t_0) - y(s') \rvert < 1 + 1 , $$
che è falso. Quindi nessun cammino di questo tipo esiste.
:::

::: figure fig:mcon-sine-curve {fig=n3-mcon-sine-curve width=0.8}
La curva seno del topologo. Il grafico di $\sin(1/x)$ per $0 < x \le 1$ oscilla tra $-1$ e $1$ sempre più rapidamente vicino all'asse $y$. Il segmento $J$ sull'asse appartiene alla chiusura del grafico. L'insieme è connesso, ma nessun cammino va dal segmento al grafico.
:::

La dimostrazione mostra di più. Le componenti per cammini di $S$ sono $G$ e $J$, poiché ciascuna di esse è connessa per cammini. Dunque un insieme connesso può avere due componenti per cammini, e le componenti per cammini non sono sempre chiuse: $G$ non lo è.

## Insiemi aperti di $\mathbb{R}^n$

Per gli insiemi aperti di $\mathbb{R}^n$ le due nozioni coincidono, e i cammini hanno una forma semplice, come nella @fig:mcon-open-path. Un [cammino poligonale]{.idx} è un cammino formato da un numero finito di segmenti, uno dopo l'altro.

::: theorem thm:mcon-open-path-connected (Insiemi aperti e connessi di $\mathbb{R}^n$)
Sia $U \subseteq \mathbb{R}^n$ aperto e connesso. Allora due punti qualsiasi di $U$ sono uniti da un cammino poligonale in $U$. In particolare, $U$ è connesso per cammini.
:::

::: proof
Supponiamo che $U$ non sia vuoto, e fissiamo $p \in U$. Sia $W$ l'insieme dei punti di $U$ che sono uniti a $p$ da un cammino poligonale in $U$. Allora $p \in W$. Sia $q \in U$, e prendiamo $r > 0$ con $B(q, r) \subseteq U$. Per ogni $z \in B(q, r)$, il segmento da $q$ a $z$ sta in $B(q, r)$, come abbiamo mostrato nella @sec:mcon-images.

*$W$ è aperto.* Se $q \in W$, allora ogni $z \in B(q, r)$ è unito a $p$ da un cammino poligonale fino a $q$ seguito dal segmento da $q$ a $z$. Dunque $B(q, r) \subseteq W$.

*$U \setminus W$ è aperto.* Se $q \notin W$ e qualche $z \in B(q, r)$ appartenesse a $W$, allora un cammino poligonale da $p$ a $z$ seguito dal segmento da $z$ a $q$ metterebbe $q$ in $W$. Dunque $B(q, r) \subseteq U \setminus W$.

Quindi $W$ è aperto e chiuso in $U$, e non è vuoto. Poiché $U$ è connesso, $W = U$ per la @prop:mcon-two-values.
:::

::: lean thm:mcon-open-path-connected
:::

::: figure fig:mcon-open-path {fig=n3-mcon-open-path width=0.5}
Un insieme aperto e connesso $U$ a forma di lettera C, e un suo cammino poligonale da $a$ a $b$. Ogni vertice è il centro di un piccolo disco contenuto in $U$, come nella dimostrazione del @thm:mcon-open-path-connected.
:::

Il teorema richiede che $U$ sia aperto. La curva seno del topologo è connessa e chiusa, ma non è connessa per cammini. Nella direzione opposta il teorema è uno strumento: per dimostrare che un insieme aperto di $\mathbb{R}^n$ è connesso, basta unire i suoi punti con cammini.

L'analisi complessa chiama [dominio]{.idx} un insieme aperto e connesso. N5 integra lungo cammini poligonali in domini del piano complesso.

::: check chk:mcon-paths
1. Dimostra che il piano privato della semiretta chiusa $\{ (x, 0) : x \ge 0 \}$ è connesso per cammini.
2. L'insieme $\mathbb{Q}^2$ è connesso per cammini? L'insieme $(\mathbb{Q} \times \mathbb{R}) \cup (\mathbb{R} \times \mathbb{Q})$ è connesso per cammini?
3. Nella dimostrazione della @prop:mcon-sine-curve, perché $\gamma(t_0)$ è un punto di $J$?
:::

## Insiemi connessi per cammini in $\mathbb{R}^n$ {#sec:mcon-link-n2 link=N2}

Il Capitolo 2 di N2 ha seguito l'altro ordine. Ha definito per prime le curve e gli insiemi [[path-connected|connessi per cammini]] di $\mathbb{R}^n$ (@def:path-connected), e ha dimostrato il teorema dei valori intermedi su di essi (@prop:path-connected-ivt) componendo con una curva e usando N1. Gli insiemi connessi comparivano solo in un'osservazione (@rem:top-connected). L'@exr:top-open-connected era la dimostrazione del @thm:mcon-open-path-connected, e l'@exr:top-sine-curve era la curva seno del topologo.

L'ordine di questo capitolo si adatta meglio agli spazi metrici. La connessione usa solo gli insiemi aperti, quindi è una proprietà topologica e vale anche in spazi privi di segmenti, come $\mathbb{Q}_p$. Il teorema dei valori intermedi non ha allora bisogno di cammini (@cor:mcon-ivt). Un insieme [[convex-set|convesso]] di N2 contiene il segmento tra due dei suoi punti, quindi è connesso per cammini e di conseguenza connesso. Ogni palla di $\mathbb{R}^n$ è un insieme di questo tipo, e questo è il passaggio del @thm:mcon-open-path-connected che usava il segmento dal centro.
