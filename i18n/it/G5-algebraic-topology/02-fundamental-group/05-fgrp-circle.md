---
title: La circonferenza
source: content/G5-algebraic-topology/02-fundamental-group/05-fgrp-circle.md
source_hash: "c912db2d"
translator: agent
reviewed_by: ""
---

Questa sezione dimostra che $\pi_1(S^1) \cong \mathbb{Z}$. Un laccio nella circonferenza unitaria viene percorso seguendo un punto che si muove sulla retta reale, e il laccio ha compiuto tanti giri quante sono le unità di cui quel punto si è spostato. Lo strumento è il sollevamento di cammini e omotopie alla retta. Una volta trattata la circonferenza unitaria, la regola del prodotto fornisce il toro. La sezione si conclude con due programmi che calcolano il grado di un laccio poligonale.

## Sollevamenti alla retta reale

Sia
$$ p \colon \mathbb{R} \to S^1 , \qquad p(x) = (\cos 2\pi x, \sin 2\pi x) . $$ {#eq:fgrp-p}
Su $I$ è il laccio $\omega_1$ della @sec:fgrp-examples. Vale $p(x) = p(y)$ esattamente quando $x - y$ è un numero intero. La @fig:fgrp-helix rappresenta $\mathbb{R}$ come un'elica $x \mapsto (\cos 2\pi x, \sin 2\pi x, x)$ in $\mathbb{R}^3$, e $p$ come la proiezione sul piano della circonferenza. Un sollevamento di un'applicazione $f \colon Z \to S^1$ è un'applicazione $\tilde{f} \colon Z \to \mathbb{R}$ tale che $p \circ \tilde{f} = f$.

::: figure fig:fgrp-helix {fig=g5-fgrp-helix width=0.85}
La retta reale disegnata come elica sulla circonferenza, con $p$ la proiezione verticale verso il basso. Un laccio $f$ in $S^1$ in $(1, 0)$ che compie due giri, e il suo sollevamento $\tilde{f}$ dal punto $0$ dell'elica. Il sollevamento termina nel punto $2$, due giri più in alto, quindi il grado di $f$ è $2$.
:::

::: lemma lem:fgrp-unique-lift (Unicità dei sollevamenti)
Sia $Z$ uno spazio connesso e siano $u, v \colon Z \to \mathbb{R}$ due sollevamenti della stessa applicazione $f \colon Z \to S^1$. Allora $u - v$ è un intero costante. Se $u$ e $v$ coincidono in un punto, allora $u = v$.
:::

::: proof
Per ogni $z$, $p(u(z)) = p(v(z))$, quindi $u(z) - v(z)$ è un numero intero. Sia $n$ il suo valore in un punto $z_0$. L'insieme dove $u - v = n$ è la controimmagine dell'intervallo aperto $(n - \frac12, n + \frac12)$ con l'applicazione continua $u - v$, quindi è aperto. È anche la controimmagine dell'intervallo chiuso $[n - \frac12, n + \frac12]$, quindi è chiuso. Non è vuoto, quindi è $Z$ per la @prop:tcon-clopen.
:::

Solleviamo dapprima le applicazioni del quadrato, su una griglia di quadratini. I cammini sono poi un caso particolare.

::: proposition prop:fgrp-homotopy-lifting (Sollevamento di omotopie)
Sia $F \colon I \times I \to S^1$ un'applicazione e sia $\tilde{x}_0 \in \mathbb{R}$ con $p(\tilde{x}_0) = F(0, 0)$. Esiste un unico sollevamento $\tilde{F} \colon I \times I \to \mathbb{R}$ di $F$ tale che $\tilde{F}(0, 0) = \tilde{x}_0$.
:::

::: proof
L'unicità segue dal @lem:fgrp-unique-lift, poiché $I \times I$ è connesso. Per l'esistenza, i due archi aperti $U_+ = S^1 \setminus \{ (-1, 0) \}$ e $U_- = S^1 \setminus \{ (1, 0) \}$ ricoprono la circonferenza. La controimmagine $p^{-1}(U_+)$ è l'unione degli intervalli aperti disgiunti $(k - \frac12, k + \frac12)$, $k \in \mathbb{Z}$. Su ognuno di essi $p$ è una biiezione su $U_+$, con inversa continua $(x, y) \mapsto k + \operatorname{atan2}(y, x) / 2\pi$. Lo stesso vale per $U_-$ con gli intervalli $(k, k + 1)$ e l'inversa $(x, y) \mapsto k + \frac12 + \operatorname{atan2}(-y, -x) / 2\pi$.

Gli insiemi $F^{-1}(U_+)$ e $F^{-1}(U_-)$ formano un ricoprimento aperto del quadrato compatto. Per il @thm:cpt-lebesgue-number esiste un $N$ tale che $F$ manda ogni quadratino piccolo $S_{ij} = [\frac{i}{N}, \frac{i+1}{N}] \times [\frac{j}{N}, \frac{j+1}{N}]$ in $U_+$ oppure in $U_-$. Solleviamo i quadratini piccoli uno alla volta, riga per riga: prima $j = 0$ con $i = 0, 1, \dots, N - 1$, poi $j = 1$, e così via (@fig:fgrp-lifting-square).

Sia $A$ l'unione dei quadratini già sollevati, con un sollevamento continuo $\tilde{F}$ su $A$ che soddisfa $\tilde{F}(0, 0) = \tilde{x}_0$. Sia $S = S_{ij}$ il quadrato successivo, con $F(S) \subseteq U$, dove $U$ è $U_+$ oppure $U_-$. L'insieme $S \cap A$ è il lato inferiore di $S$, il lato sinistro, oppure la loro unione, quindi è connesso. La sua immagine con $\tilde{F}$ è connessa e sta in $p^{-1}(U)$, quindi sta in uno degli intervalli aperti disgiunti, diciamo $J$. Per il primo quadrato, $A$ è vuoto, e $J$ è l'intervallo che contiene $\tilde{x}_0$. Sia $\ell_J \colon U \to J$ l'inversa di $p$ su $J$ e poni $\tilde{F} = \ell_J \circ F$ su $S$. Su $S \cap A$ i valori vecchio e nuovo sono sollevamenti dello stesso punto in $J$, e $p$ è iniettiva su $J$, quindi coincidono. Sia $A$ che $S$ sono chiusi, quindi $\tilde{F}$ è continua su $A \cup S$ per il @thm:tmap-pasting. Dopo $N^2$ passi $\tilde{F}$ è definita su tutto il quadrato.
:::

::: figure fig:fgrp-lifting-square {fig=g5-fgrp-lifting-square width=0.9}
Sollevamento dell'omotopia su una griglia. (a) Il quadrato $I \times I$ tagliato in $4 \times 4$ quadratini piccoli, numerati nell'ordine del sollevamento. I quadratini ombreggiati sono già completati. Il quadrato $7$, che è $S_{21}$, viene dopo, e i suoi lati inferiore e sinistro sono già sollevati. (b) $F$ manda $S_{21}$ nell'arco $U_+$. Sopra $U_+$ la retta si divide in intervalli disgiunti, e il sollevamento del quadrato va nell'intervallo che contiene il sollevamento dei suoi lati inferiore e sinistro.
:::

::: proposition prop:fgrp-path-lifting (Sollevamento di cammini)
Sia $f \colon I \to S^1$ un cammino e sia $\tilde{x}_0 \in \mathbb{R}$ con $p(\tilde{x}_0) = f(0)$. Esiste esattamente un sollevamento $\tilde{f} \colon I \to \mathbb{R}$ di $f$ con $\tilde{f}(0) = \tilde{x}_0$.
:::

::: proof
Poni $F(s, t) = f(s)$, un'applicazione $I \times I \to S^1$ con $F(0, 0) = p(\tilde{x}_0)$. Per la @prop:fgrp-homotopy-lifting $F$ ha un sollevamento $\tilde{F}$ con $\tilde{F}(0, 0) = \tilde{x}_0$. Allora $\tilde{f}(s) = \tilde{F}(s, 0)$ è un sollevamento di $f$ con $\tilde{f}(0) = \tilde{x}_0$. È l'unico, per il @lem:fgrp-unique-lift, poiché $I$ è connesso.
:::

## Il grado

::: definition def:fgrp-loop-degree (Grado di un laccio nella circonferenza)
Sia $f$ un laccio in $S^1$ e $\tilde{f}$ un sollevamento di $f$. Il **grado di un laccio** $f$ nella circonferenza è $\deg f = \tilde{f}(1) - \tilde{f}(0)$.
:::

Il numero $\deg f$ è un intero, poiché $p(\tilde{f}(1)) = f(1) = f(0) = p(\tilde{f}(0))$. Non dipende dal sollevamento, dato che due sollevamenti differiscono per una costante (@lem:fgrp-unique-lift). Per i lacci dell'@eq:fgrp-omega, $s \mapsto n s$ è un sollevamento di $\omega_n$, quindi $\deg \omega_n = n$. Il laccio della @fig:fgrp-helix ha grado $2$.

::: lemma lem:fgrp-degree-homotopy (Omotopia attraverso lacci) {lean="none: this library has not stated it yet"}
Sia $F \colon I \times I \to S^1$ un'applicazione con $F(0, t) = F(1, t)$ per ogni $t$. Allora i lacci $F(\cdot, 0)$ e $F(\cdot, 1)$ hanno lo stesso grado.
:::

::: proof
Sia $\tilde{F}$ un sollevamento di $F$, per la @prop:fgrp-homotopy-lifting. Per ogni $t$ il cammino $s \mapsto \tilde{F}(s, t)$ solleva il laccio $F(\cdot, t)$, quindi il suo grado è $\tilde{F}(1, t) - \tilde{F}(0, t)$. Si tratta di un intero che dipende continuamente da $t$, quindi è costante sullo spazio connesso $I$, per l'argomento della dimostrazione del @lem:fgrp-unique-lift.
:::

Il punto base può variare nel lemma. Così due applicazioni $S^1 \to S^1$ omotopiche danno lacci dello stesso grado, e parliamo del grado di un'applicazione $g \colon S^1 \to S^1$: è il grado del laccio $g \circ \omega_1$.

::: theorem thm:fgrp-circle (Il gruppo fondamentale della circonferenza)
L'applicazione $[f] \mapsto \deg f$ è un isomorfismo $\deg \colon \pi_1(S^1, (1, 0)) \to \mathbb{Z}$. Manda $[\omega_n]$ in $n$.
:::

::: proof
Un'omotopia di cammini tra lacci in $(1, 0)$ soddisfa la condizione del @lem:fgrp-degree-homotopy. Quindi $\deg$ è ben definito sulle classi. Siano $f$ e $g$ lacci in $(1, 0)$, con sollevamenti $\tilde{f}$ e $\tilde{g}$ che partono da $0$. Allora $\tilde{f}(1) = \deg f$ è un intero, e il cammino uguale a $\tilde{f}(2s)$ per $s \le \frac12$ e a $\deg f + \tilde{g}(2s - 1)$ per $s \ge \frac12$ è continuo e solleva $f \cdot g$, poiché $p(\deg f + x) = p(x)$. Termina in $\deg f + \deg g$, quindi $\deg$ è un omomorfismo. È suriettivo, poiché $\deg \omega_n = n$. Supponi $\deg f = 0$. Allora $\tilde{f}$ è un laccio in $0$ in $\mathbb{R}$, e $H(s, t) = (1 - t) \tilde{f}(s)$ è un'omotopia di cammini da $\tilde{f}$ al laccio costante. Quindi $p \circ H$ è un'omotopia di cammini da $f$ a $c_{(1, 0)}$, e il nucleo è banale.
:::

Per il @thm:fgrp-basepoint il gruppo in ogni punto della circonferenza è $\mathbb{Z}$, quindi $S^1$ non è semplicemente connessa. Per il @cor:fgrp-contractible non è contraibile, e questo dimostra un enunciato del Capitolo 1. Perciò le lettere del tipo della circonferenza dell'@ex:htpy-letters, come O, non sono contraibili, e l'identità di $S^1$ non è nullomotopa. La retrazione radiale $x \mapsto x / |x|$ è un'equivalenza omotopica da $\mathbb{R}^2 \setminus \{ 0 \}$ a $S^1$ (@prop:htpy-punctured-space), quindi $\pi_1(\mathbb{R}^2 \setminus \{ 0 \}) \cong \mathbb{Z}$. Per un laccio $\gamma$ in $\mathbb{R}^2 \setminus \{ 0 \}$ chiamiamo $\deg(\gamma / |\gamma|)$ il grado di $\gamma$ attorno a $0$, scritto $\deg \gamma$.

## Applicazioni della circonferenza

::: example ex:fgrp-semicircles (Due semicirconferenze)
Siano $u(s) = (\cos \pi s, \sin \pi s)$ e $l(s) = (\cos \pi s, -\sin \pi s)$, la semicirconferenza superiore e quella inferiore di $S^1$, tutte e due da $(1, 0)$ a $(-1, 0)$. In $\mathbb{R}^2$ sono omotope come cammini, per l'omotopia rettilinea. In $S^1$ non lo sono. Se $u \simeq_p l$, allora $u \cdot \bar{l} \simeq_p l \cdot \bar{l} \simeq_p c_{(1, 0)}$ per il @lem:fgrp-product-classes e la @prop:fgrp-path-laws. Ma $u \cdot \bar{l}$ è un laccio in $(1, 0)$ con sollevamento $s \mapsto s$: su $[0, \frac12]$ è $p(s)$, e su $[\frac12, 1]$ è $\bar{l}(2s - 1) = l(2 - 2s) = (\cos 2\pi s, \sin 2\pi s) = p(s)$. Quindi $\deg(u \cdot \bar{l}) = 1 \ne 0$. Lo stesso vale in $\mathbb{R}^2 \setminus \{ 0 \}$, poiché la retrazione radiale la manda su $S^1$ e fissa $u$ e $l$. L'omotopia rettilinea passa per $0$ in $s = \frac12$, $t = \frac12$, e nessun omotopia tra cammini da $u$ a $l$ evita $0$.
:::

::: example ex:fgrp-circle-maps (Rotazioni e riflessione)
Sia $\tau(x, y) = (x, -y)$ la riflessione di $S^1$ rispetto all'asse $x$. Fissa $(1, 0)$ e $\tau \circ \omega_n = \omega_{-n}$, quindi $\tau_*$ è la moltiplicazione per $-1$ su $\pi_1(S^1, (1, 0)) \cong \mathbb{Z}$. La rotazione $\mathrm{rot}_\alpha$ di angolo $\alpha$ è omotopa a $\mathrm{id}_{S^1}$ con l'omotopia $(z, t) \mapsto \mathrm{rot}_{t\alpha}(z)$. La traccia di $(1, 0)$ è un arco $h$, e la parte 1 del @thm:fgrp-homotopy-invariance dà $(\mathrm{rot}_\alpha)_* = \beta_h$. Sia $d$ la variazione di un sollevamento del cammino $h$. Un sollevamento di $\bar{h} \cdot f \cdot h$ si sposta di $-d$, poi di $\deg f$, poi di $d$, quindi $\beta_h[f]$ ha il grado di $[f]$. Così ogni rotazione ha grado $1$ e $\tau$ ha grado $-1$. Quindi $\tau$ non è omotopa a una rotazione. L'applicazione antipodale $z \mapsto -z$ è la rotazione di angolo $\pi$, quindi su $S^1$ è omotopa all'identità.
:::

::: proposition prop:fgrp-circle-classes (Applicazioni della circonferenza a meno di omotopia) {lean="none: Mathlib has the winding number of a loop, but not the degree of a map of the circle"}
Due applicazioni $S^1 \to S^1$ sono omotope esattamente quando hanno lo stesso grado. Quindi il grado è una biiezione dall'insieme $[S^1, S^1]$ delle classi di omotopia su $\mathbb{Z}$, e la classe di grado $n$ contiene l'applicazione $z \mapsto z^n$.
:::

::: proof
Le applicazioni omotope hanno lo stesso grado, per il @lem:fgrp-degree-homotopy e l'osservazione che lo segue. Viceversa, supponi che $g$ abbia grado $n$ e sia $\tilde{f}$ un sollevamento di $g \circ \omega_1$, con $\tilde{f}(0) = x_0$ e quindi $\tilde{f}(1) = x_0 + n$. Poni
$$ H(s, t) = p \bigl( (1 - t) \tilde{f}(s) + t (x_0 + n s) \bigr) . $$
Allora $H(0, t) = p(x_0)$ e $H(1, t) = p(x_0 + n) = p(x_0)$, quindi ogni $H(\cdot, t)$ è un laccio. L'applicazione $\omega_1 \times \mathrm{id}_I \colon I \times I \to S^1 \times I$ è continua e suriettiva, da uno spazio compatto a uno di Hausdorff, quindi è chiusa (@thm:tcpt-homeomorphism) ed è un'applicazione quoziente (@prop:spq-closed-surjection). Incolla solo $(0, t)$ con $(1, t)$, dove $H$ coincide, quindi $H$ induce un'omotopia su $S^1 \times I$ per il @thm:spq-quotient-universal. Va da $g$ all'applicazione $z \mapsto \mathrm{rot}_{2\pi x_0}(z^n)$, che è omotopa a $z \mapsto z^n$ riportando la rotazione a zero. Quindi ogni applicazione di grado $n$ è omotopa a $z \mapsto z^n$, che ha grado $n$ (@exr:fgrp-power-degree).
:::

Questo calcola l'insieme $[S^1, S^1]$ del Capitolo 1. Ogni applicazione $S^1 \to S^1$ è omotopa a esattamente una delle applicazioni $z \mapsto z^n$. Il grado trasforma la composizione in moltiplicazione. Supponi che $f$ abbia grado $m$ e $g$ grado $n$. Allora $f$ è omotopa a $z \mapsto z^m$ e $g$ a $z \mapsto z^n$, quindi $g \circ f$ è omotopa a $z \mapsto (z^m)^n = z^{mn}$ per la @prop:htpy-composition, e $\deg(g \circ f) = m n$. Per un omeomorfismo $f$ questo dà $\deg f \cdot \deg f^{-1} = \deg \mathrm{id} = 1$, quindi $f$ ha grado $1$ oppure $-1$.

## Il toro

::: corollary cor:fgrp-torus (Il gruppo fondamentale del toro) {lean="none: the proof needs the fundamental group of a product, which this library has not stated yet"}
Sia $x_0 = ((1, 0), (1, 0))$. Allora $\pi_1(T^2, x_0) \cong \mathbb{Z}^2$ e la classe del laccio $(\omega_m, \omega_n)$ corrisponde a $(m, n)$. I lacci $a$ e $b$ dell'@ex:fgrp-torus-loops danno i generatori $(1, 0)$ e $(0, 1)$.
:::

::: proof
Come dice G1, $T^2 \cong S^1 \times S^1$. Applica la @prop:fgrp-product e il @thm:fgrp-circle a ogni fattore.
:::

Questo risponde alla domanda della @fig:fgrp-opening. Il meridiano $a$ non si riduce a un punto, poiché $[a] \ne 1$, e non si deforma nella longitudine $b$ con il punto base fisso, poiché $[a] \ne [b]$. Un laccio in $x_0$ è omotopo come cammino a $a$ esattamente quando le sue due coordinate hanno grado $1$ e $0$.

Il gruppo è abeliano, quindi $a \cdot b \simeq_p b \cdot a$. La @fig:fgrp-torus-loops mostra un'omotopia di cammini. Sia $q \colon I^2 \to T^2$, $q(s, t) = (p(s), p(t))$, l'applicazione quoziente del quadrato. Manda il lato inferiore e quello superiore in $a$, e i lati sinistro e destro in $b$. Quindi $a \cdot b$ è $q$ applicata al cammino lungo il lato inferiore e su per il lato destro, mentre $b \cdot a$ è $q$ applicata al cammino su per il lato sinistro e lungo il lato superiore. Tutti e due i cammini vanno da $(0, 0)$ a $(1, 1)$ nel quadrato convesso, quindi lì sono omotopi come cammini, e $q$ trasporta l'omotopia a $T^2$.

::: figure fig:fgrp-torus-loops {fig=g5-fgrp-torus-loops width=0.85}
La relazione $a b = b a$ nel toro. (a) Il quadrato del toro con la parola $a b a^{-1} b^{-1}$, e il cammino lungo il lato inferiore e verso l'alto lungo il lato destro, che è $a \cdot b$. (b) Il cammino verso l'alto lungo il lato sinistro e lungo il lato superiore, che è $b \cdot a$. (c) Cammini dell'omotopia rettilinea tra i due, che spazzano il quadrato attraverso la diagonale.
:::

::: example ex:fgrp-solid-torus (Il toro pieno)
Il toro pieno è $D^2 \times S^1$, la ciambella della @fig:fgrp-opening con il suo interno. Per la @prop:fgrp-product, l'@ex:fgrp-convex e il @thm:fgrp-circle, il suo gruppo in $x_0 = ((1, 0), (1, 0))$ è isomorfo a $\{ 0 \} \times \mathbb{Z} \cong \mathbb{Z}$. Il toro $S^1 \times S^1$ è il suo bordo, con l'inclusione $i = j \times \mathrm{id}$, dove $j \colon S^1 \to D^2$ è l'inclusione. Poiché $j_*$ è banale, gli isomorfismi della @prop:fgrp-product trasformano $i_*$ nell'omomorfismo $(m, n) \mapsto n$ da $\mathbb{Z}^2$ a $\mathbb{Z}$. Quindi il meridiano $a$ si riduce a un punto nel toro pieno, poiché è il bordo del disco $D^2 \times \{ (1, 0) \}$, mentre la longitudine $b$ no. Un laccio del toro si riduce nel toro pieno esattamente quando la sua seconda coordinata ha grado $0$. Poiché $i_*$ non è iniettivo, il toro di bordo non è un retratto del toro pieno, cfr. l'osservazione sui retratti nella @sec:fgrp-functor.
:::

::: example ex:fgrp-figure-eight (La figura a otto non è semplicemente connessa)
Sia $X = S^1 \vee S^1$ la figura a otto della @def:spq-wedge, con il punto comune $x_0$, e siano $a$ e $b$ lacci in $x_0$ che percorrono una volta il primo e la seconda circonferenza. Sia $r_1 \colon X \to S^1$ l'identità sulla prima circonferenza, vista come $S^1$ con $x_0 = (1, 0)$, e l'applicazione costante $x_0$ sul secondo. Le due circonferenze sono chiusi in $X$ e $r_1$ è continua su ognuno, quindi $r_1$ è continua per il @thm:tmap-pasting. Definisci $r_2$ allo stesso modo. L'omomorfismo $\gamma \mapsto ((r_1)_* \gamma, (r_2)_* \gamma)$ da $\pi_1(X, x_0)$ a $\mathbb{Z}^2$ manda $[a]$ in $(1, 0)$ e $[b]$ in $(0, 1)$, quindi è suriettivo. Quindi $\pi_1(X, x_0)$ non è banale. Non è nemmeno isomorfo a $\mathbb{Z}$, poiché l'immagine di un gruppo ciclico è ciclica e $\mathbb{Z}^2$ non è ciclico. Per il @thm:fgrp-homotopy-invariance, la figura a otto e la circonferenza, tutte e due non contraibili, hanno tipi omotopici diversi. Quindi il punto, la circonferenza e la figura a otto appartengono a tre classi distinte, e le lettere dell'@ex:htpy-letters ricadono esattamente in tre tipi omotopici. Il Capitolo 3 dimostra che $[a][b] \ne [b][a]$, quindi questo omomorfismo non è iniettivo.
:::

## Lacci poligonali

Un laccio poligonale è dato dai suoi vertici $v_0, v_1, \dots, v_{m-1}$ in $\mathbb{R}^2$. Percorre i lati da $v_k$ a $v_{k+1}$, con $v_m = v_0$, impiegando lo stesso tempo per ogni lato. Supponi che nessun lato passi per $0$. Per i punti $u = (u_1, u_2)$ e $v = (v_1, v_2)$ poni
$$ \sigma(u, v) = \operatorname{atan2}(u_1 v_2 - u_2 v_1, \ u_1 v_1 + u_2 v_2) \in (-\pi, \pi) , $$ {#eq:fgrp-step}
l'angolo orientato dalla direzione di $u$ alla direzione di $v$. Qui $\operatorname{atan2}(y, x)$ è l'angolo del punto $(x, y)$ in $(-\pi, \pi]$. Il valore $\pi$ non si presenta, poiché allora $0$ starebbe su un lato.

Lungo un lato da $u$ a $v$, l'angolo del punto mobile varia esattamente di $\sigma(u, v)$. Se la retta per $u$ e $v$ non passa per $0$, il lato sta in un semipiano aperto delimitato da una retta per $0$. Quindi le sue direzioni stanno in una semicirconferenza aperta, e un sollevamento varia dell'angolo orientato da $u$ a $v$, il cui valore assoluto è minore di $\pi$. Se la retta passa per $0$, allora $u$ e $v$ puntano nella stessa direzione, e la variazione e $\sigma(u, v)$ sono tutti e due $0$. Sommando sui lati si ottiene
$$ \deg = \frac{1}{2\pi} \sum_{k=0}^{m-1} \sigma(v_k, v_{k+1}) . $$ {#eq:fgrp-angle-sum}

::: algorithm alg:fgrp-winding (Grado per passi angolari)
1. In ingresso: i vertici $v_0, \dots, v_{m-1}$ di un laccio poligonale senza lati che passano per $0$
2. $S \leftarrow 0$
3. per $k = 0, 1, \dots, m - 1$: $S \leftarrow S + \sigma(v_k, v_{k+1})$, con $v_m = v_0$
4. restituisci l'intero più vicino a $S / 2\pi$
:::

La funzione `Steps` in `examples/G5/winding/winding.go` segue l'algoritmo. In virgola mobile la somma $S$ è vicina a un multiplo di $2\pi$ e il passo 4 arrotonda. I test verificano che $S$ sia entro $10^{-9}$ da $2\pi \deg$.

Un secondo metodo conta gli incroci di un raggio. Un sollevamento del laccio va da un numero $\tilde{x}_0$ a $\tilde{x}_0 + \deg$, quindi attraversa gli interi verso l'alto $\deg$ volte più che verso il basso. Attraversa un intero esattamente quando il punto mobile attraversa l'asse $x$ positivo, verso l'alto quando il punto lo attraversa in senso antiorario. Un vertice sull'asse viene contato come se fosse sopra di esso, così che ogni passaggio venga contato una sola volta.

::: algorithm alg:fgrp-crossing (Grado con intersezioni con segno)
1. In ingresso: i vertici $v_0, \dots, v_{m-1}$ di un laccio poligonale senza lati che passano per $0$
2. $D \leftarrow 0$
3. per ogni lato da $u$ a $v$: se $u_2 < 0 \le v_2$ oppure $v_2 < 0 \le u_2$, sia $x = u_1 - u_2 (v_1 - u_1) / (v_2 - u_2)$, il punto in cui il lato incontra l'asse $x$
4. se $x > 0$, aggiungi $+1$ a $D$ quando $u_2 < 0 \le v_2$ e $-1$ quando $v_2 < 0 \le u_2$
5. restituisci $D$
:::

La funzione `Crossings` nello stesso file la segue, e `Signs` restituisce i due conteggi. Tutti e due i metodi richiedono un tempo proporzionale a $m$. Il secondo non usa angoli né arrotondamenti, solo confronti, un prodotto e un quoziente per ogni lato.

::: example ex:fgrp-pentagram (Il pentagramma)
Prendi i cinque punti $(\cos \phi_k, \sin \phi_k)$ con $\phi_k = \frac{\pi}{2} + \frac{4\pi}{5} k$ per $k = 0, \dots, 4$ e uniscili in questo ordine (@fig:fgrp-winding). Ogni passo ruota di $\sigma = \frac{4\pi}{5}$, quindi la somma è $4\pi$ e il grado è $2$. L'asse $x$ positivo viene attraversato due volte verso l'alto e mai verso il basso, quindi il conteggio dà di nuovo $2$. I test del pacchetto verificano questi numeri. Verificano anche un quadrato attorno a $0$ (grado $1$), lo stesso quadrato percorso due volte (grado $2$) e un quadrato che non contiene $0$ (grado $0$). I poligoni dei lacci $\omega_3$ e $\omega_{-2}$ danno i gradi $3$ e $-2$. Su $1000$ poligoni casuali i due metodi concordano. Un vertice in $0$ viene segnalato come errore, e un vertice in cui il laccio tocca l'asse positivo e torna indietro dà un attraversamento verso l'alto e uno verso il basso, oppure nessuno.
:::

::: figure fig:fgrp-winding {fig=g5-fgrp-winding width=0.6}
Il pentagramma come poligonale chiusa attorno all'origine. Gli archi grigi indicano i cinque passi angolari di $\frac{4\pi}{5}$ ognuno, che sommano a $4\pi$. La semiretta tratteggiata lungo l'asse $x$ positivo viene attraversata due volte, in tutti e due i casi verso l'alto. Il grado è $2$.
:::

Il conteggio non dipende dal raggio. Una rotazione del piano aggiunge una costante all'angolo del punto mobile, quindi non cambia il grado, e porta qualsiasi raggio da $0$ nell'asse $x$ positivo.

::: example ex:fgrp-convex-polygon (Poligoni convessi)
Siano $v_0, \dots, v_{m-1}$ i vertici di un poligono convesso $Q$, elencati in senso antiorario. Supponi dapprima che $0$ sia interno a $Q$. Allora $0$ si trova a sinistra di ogni lato, quindi $u_1 v_2 - u_2 v_1 > 0$ per ogni lato da $u$ a $v$, e ogni passo $\sigma(u, v)$ appartiene a $(0, \pi)$. Un raggio uscente da $0$ incontra il bordo di $Q$ in esattamente un punto. Se incontrasse il bordo in $b$ e in un punto più lontano $b'$, allora l'inviluppo convesso di $b'$ e di un piccolo disco attorno a $0$ conterrebbe un disco attorno a $b$. Quindi il raggio attraversa il laccio una volta, verso l'alto poiché i passi sono positivi, e il grado è $1$. Ora supponi che $0$ sia esterno a $Q$ e sia $y$ il punto di $Q$ più vicino a $0$, che esiste poiché $Q$ è compatto. Per $k \in Q$ e $t \in (0, 1]$ il punto $y + t (k - y)$ appartiene a $Q$, quindi $|y + t (k - y)|^2 \ge |y|^2$. Questo dà $2 y \cdot (k - y) + t |k - y|^2 \ge 0$ e, passando al limite per $t \to 0$, $y \cdot (k - y) \ge 0$. Quindi $Q$ è contenuto nel semipiano $y \cdot x \ge |y|^2 > 0$, il raggio da $0$ nella direzione $-y$ non incontra $Q$ e il grado è $0$.
:::

::: check chk:fgrp-circle
1. Trova un sollevamento del laccio $f(s) = (\cos 2\pi s^2, \sin 2\pi s^2)$ che parte da $3$, e calcola $\deg f$.
2. Sia $f$ un laccio in $S^1$ che non passa per il punto $(-1, 0)$. Perché $\deg f = 0$?
3. Quale elemento di $\mathbb{Z}^2$ è la classe di $a \cdot b \cdot \bar{a}$ in $\pi_1(T^2, x_0)$?
4. Che cosa dà l'@eq:fgrp-angle-sum per il triangolo di vertici $(1, 0)$, $(0, 1)$ e $(-1, -1)$?
5. Perché l'@alg:fgrp-crossing ha bisogno della regola che un vertice sull'asse conta come sopra di esso? Prova con il quadrato di vertici $(1, 0)$, $(0, 1)$, $(-1, 0)$ e $(0, -1)$.
:::
