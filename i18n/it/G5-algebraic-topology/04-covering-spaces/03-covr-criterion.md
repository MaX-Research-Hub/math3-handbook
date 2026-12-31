---
title: Il criterio di sollevamento
source: content/G5-algebraic-topology/04-covering-spaces/03-covr-criterion.md
source_hash: "dfcc009c"
translator: agent
reviewed_by: ""
---

Un cammino si solleva sempre, ma l'identità di $S^1$ non ha sollevamento a $\mathbb{R}$, poiché il sollevamento di $\omega_1$ non è un laccio. Questa sezione fornisce un criterio in termini di gruppi fondamentali.

## Il criterio

Ricorda da G1 che uno spazio è localmente connesso per archi quando ogni intorno di ogni punto contiene un intorno aperto connesso per archi del punto (@def:tcon-locally-path-connected). Un rivestimento di uno spazio localmente connesso per archi è localmente connesso per archi, poiché ogni foglio è omeomorfa a un sottoinsieme aperto della base.

::: theorem thm:covr-lifting-criterion (Criterio di sollevamento)
Sia $p \colon (\tilde{X}, \tilde{x}_0) \to (X, x_0)$ un rivestimento e sia $f \colon (Y, y_0) \to (X, x_0)$ un'applicazione con $Y$ connesso per archi e localmente connesso per archi. Un sollevamento $\tilde{f} \colon (Y, y_0) \to (\tilde{X}, \tilde{x}_0)$ di $f$ esiste se e solo se
$$ f_* \pi_1(Y, y_0) \subseteq p_* \pi_1(\tilde{X}, \tilde{x}_0) . $$ {#eq:covr-criterion}
Se esiste, è unico.
:::

::: proof
Se $\tilde{f}$ esiste, allora $f_* = p_* \tilde{f}_*$, per la regola del funtore @eq:fgrp-functor, e quindi l'immagine di $f_*$ è contenuta nell'immagine di $p_*$. L'unicità segue dalla @prop:covr-unique-lift, poiché $Y$ è connesso.

Supponi ora l'@eq:covr-criterion e poni $H = p_* \pi_1(\tilde{X}, \tilde{x}_0)$. *Definizione di $\tilde{f}$.* Sia $y \in Y$. Prendi un cammino $\gamma$ in $Y$ da $y_0$ a $y$ e sia $\tilde{f}(y)$ l'estremo del sollevamento di $f \circ \gamma$ da $\tilde{x}_0$. Mostriamo che $\tilde{f}(y)$ non dipende da $\gamma$. Sia $\gamma'$ un secondo cammino da $y_0$ a $y$. Il laccio $\gamma \cdot \bar{\gamma}'$ in $y_0$ ha una classe in $\pi_1(Y, y_0)$, quindi la classe di $(f \circ \gamma) \cdot (f \circ \bar{\gamma}')$ appartiene a $H$. Per la @prop:covr-injective, il sollevamento di questo laccio da $\tilde{x}_0$ è un laccio. Questo sollevamento è il sollevamento di $f \circ \gamma$ da $\tilde{x}_0$, che termina in un punto $e$, seguito da un sollevamento $\lambda$ di $f \circ \bar{\gamma}'$ da $e$, che termina in $\tilde{x}_0$. Il cammino inverso $\bar{\lambda}$ solleva $f \circ \gamma'$ e inizia in $\tilde{x}_0$, quindi è il sollevamento di $f \circ \gamma'$ da $\tilde{x}_0$ e termina in $e$. Tutti e due i cammini danno quindi il punto $e$. Se $y = y_0$, il cammino costante dà $\tilde{f}(y_0) = \tilde{x}_0$, e in ogni caso $p(\tilde{f}(y)) = f(y)$.

*Continuità.* Sia $y \in Y$, sia $U$ un intorno uniformemente rivestito di $f(y)$ e sia $V$ la foglio su $U$ che contiene $\tilde{f}(y)$. Poiché $f$ è continua e $Y$ è localmente connesso per archi, esiste un intorno aperto connesso per archi $N$ di $y$ con $f(N) \subseteq U$. Sia $y' \in N$, prendi un cammino $\gamma$ da $y_0$ a $y$ e un cammino $\eta$ in $N$ da $y$ a $y'$, e usa il cammino $\gamma \cdot \eta$ per calcolare $\tilde{f}(y')$. Il sollevamento di $f \circ (\gamma \cdot \eta)$ è il sollevamento di $f \circ \gamma$, che termina in $\tilde{f}(y)$, seguito dal sollevamento di $f \circ \eta$ da $\tilde{f}(y)$. Il cammino $f \circ \eta$ è contenuto in $U$, quindi il suo sollevamento da $\tilde{f}(y)$ è $(p|_V)^{-1} \circ f \circ \eta$. Quindi $\tilde{f}(y') = (p|_V)^{-1}(f(y'))$. Così $\tilde{f} = (p|_V)^{-1} \circ f$ su $N$, e $\tilde{f}$ è continua in $y$.
:::

Il teorema è il **criterio di sollevamento**. La connessione locale per archi è usata solo per la continuità, e l'@exr:covr-warsaw fornisce uno spazio connesso per archi $Y$ con $\pi_1(Y)$ banale e un'applicazione $Y \to S^1$ che non ha sollevamento a $\mathbb{R}$.

::: corollary cor:covr-simply-connected-lift (Applicazioni da uno spazio semplicemente connesso)
Sia $p \colon (\tilde{X}, \tilde{x}_0) \to (X, x_0)$ un rivestimento e sia $Y$ semplicemente connesso e localmente connesso per archi. Ogni applicazione $f \colon (Y, y_0) \to (X, x_0)$ ha esattamente un sollevamento $\tilde{f}$ con $\tilde{f}(y_0) = \tilde{x}_0$.
:::

::: proof
Il gruppo $\pi_1(Y, y_0)$ è banale, quindi l'@eq:covr-criterion è soddisfatto.
:::

Per esempio, sia $n \ge 2$. Allora $S^n$ è semplicemente connesso (@prop:fgrp-sphere), quindi ogni applicazione $f \colon S^n \to S^1$ si solleva a un'applicazione $\tilde{f} \colon S^n \to \mathbb{R}$. La retta è contraibile, quindi $\tilde{f}$ e $f = p \circ \tilde{f}$ sono nullomotope.

## Tre applicazioni

::: example ex:covr-roots (Radici di applicazioni della circonferenza)
Sia $f \colon S^1 \to S^1$ un'applicazione con $f(1) = 1$ e grado $d$, e sia $n \ge 1$. Ci chiediamo quando $f$ ha una radice $n$-esima: un'applicazione $g \colon S^1 \to S^1$ con $g(1) = 1$ e $g(z)^n = f(z)$ per ogni $z$. Una tale $g$ è un sollevamento di $f$ attraverso il rivestimento $p_n(z) = z^n$. Per l'@ex:covr-sheets-examples, $(p_n)_* \pi_1(S^1)$ è $n \mathbb{Z}$ e $f_* \pi_1(S^1)$ è $d \mathbb{Z}$. Per il @thm:covr-lifting-criterion, $g$ esiste esattamente quando $d \mathbb{Z} \subseteq n \mathbb{Z}$, cioè quando $n$ divide $d$. Allora $g$ è unica e ha grado $d / n$.
:::

::: example ex:covr-logarithm (Un logaritmo continuo)
L'applicazione $\exp \colon \mathbb{C} \to \mathbb{C} \setminus \{ 0 \}$ è un rivestimento. Con l'omeomorfismo $\mathbb{C} \setminus \{ 0 \} \cong (0, \infty) \times S^1$ è il prodotto dell'omeomorfismo $x \mapsto e^x$ e del rivestimento $y \mapsto e^{i y}$. Sia $\Omega \subseteq \mathbb{C} \setminus \{ 0 \}$ un insieme aperto semplicemente connesso e sia $z_0 \in \Omega$. Per il @cor:covr-simply-connected-lift, l'inclusione di $\Omega$ ha un sollevamento $L \colon \Omega \to \mathbb{C}$ con $L(z_0)$ uguale a un logaritmo di $z_0$ scelto a piacere. Allora $e^{L(z)} = z$ su $\Omega$, quindi $L$ è un logaritmo continuo su $\Omega$.
:::

La terza applicazione usa il fatto che $\pi_1(\mathbb{R}P^2)$ ha ordine $2$, per la @prop:svk-surfaces.

::: proposition prop:covr-rp2-circle (Applicazioni del piano proiettivo alla circonferenza) {lean="none: the proof needs the fundamental group of the projective plane, which this library has not stated yet"}
Ogni applicazione $f \colon \mathbb{R}P^2 \to S^1$ è nullomotopa.
:::

::: proof
Lo spazio $\mathbb{R}P^2$ è connesso per archi, essendo l'immagine di $S^2$, e localmente connesso per archi, poiché $S^2 \to \mathbb{R}P^2$ è un omeomorfismo locale (@ex:covr-sphere-projective). Scegli un punto base $y_0$ e ruota la circonferenza in modo che $f(y_0) = (1, 0)$. L'immagine $f_* \pi_1(\mathbb{R}P^2, y_0)$ è un sottogruppo di $\mathbb{Z}$ con al più $2$ elementi. L'unico sottogruppo di questo tipo è $0$, poiché $\mathbb{Z}$ non ha elementi di ordine $2$. Quindi l'@eq:covr-criterion è soddisfatto per il rivestimento $p \colon \mathbb{R} \to S^1$, e $f$ ha un sollevamento $\tilde{f} \colon \mathbb{R}P^2 \to \mathbb{R}$. L'omotopia $(y, t) \mapsto p((1 - t) \tilde{f}(y))$ porta da $f$ a un'applicazione costante.
:::

Il laccio della @fig:covr-sphere-rp2 non è nullomotopa. Il suo sollevamento dal polo nord termina al polo sud, quindi per la @prop:covr-injective la sua classe non appartiene all'immagine banale di $p_*$.

## Rivestimenti isomorfi

Due rivestimenti $p_1 \colon \tilde{X}_1 \to X$ e $p_2 \colon \tilde{X}_2 \to X$ sono isomorfi quando esiste un omeomorfismo $\varphi \colon \tilde{X}_1 \to \tilde{X}_2$ tale che $p_2 \circ \varphi = p_1$. L'applicazione $z \mapsto z^2$ e l'applicazione $S^1 \to \mathbb{R}P^1$ dell'@ex:covr-sphere-projective sono isomorfe, con un omeomorfismo $\mathbb{R}P^1 \cong S^1$.

::: proposition prop:covr-isomorphic (Quando due rivestimenti sono isomorfi) {lean="none: this library has not stated it yet"}
Sia $X$ connesso per archi e localmente connesso per archi, e siano $p_1 \colon (\tilde{X}_1, \tilde{x}_1) \to (X, x_0)$ e $p_2 \colon (\tilde{X}_2, \tilde{x}_2) \to (X, x_0)$ rivestimenti con $\tilde{X}_1$ e $\tilde{X}_2$ connessi per archi. Esiste un isomorfismo $\varphi$ con $\varphi(\tilde{x}_1) = \tilde{x}_2$ se e solo se
$$ p_{1*} \pi_1(\tilde{X}_1, \tilde{x}_1) = p_{2*} \pi_1(\tilde{X}_2, \tilde{x}_2) . $$ {#eq:covr-same-subgroup}
Senza punti base, $\tilde{X}_1$ e $\tilde{X}_2$ sono isomorfi se e solo se i due sottogruppi sono coniugati in $\pi_1(X, x_0)$.
:::

::: proof
Gli spazi $\tilde{X}_1$ e $\tilde{X}_2$ sono localmente connessi per archi, come rivestimenti di $X$. Se $\varphi$ esiste, allora $p_{1*} = p_{2*} \varphi_*$ e $p_{2*} = p_{1*} (\varphi^{-1})_*$, quindi le due immagini sono uguali. Viceversa, supponi @eq:covr-same-subgroup. Per il @thm:covr-lifting-criterion, $p_1$ ha un sollevamento $\varphi \colon \tilde{X}_1 \to \tilde{X}_2$ attraverso $p_2$ con $\varphi(\tilde{x}_1) = \tilde{x}_2$, e $p_2$ ha un sollevamento $\psi \colon \tilde{X}_2 \to \tilde{X}_1$ attraverso $p_1$ con $\psi(\tilde{x}_2) = \tilde{x}_1$. L'applicazione $\psi \circ \varphi$ è un sollevamento di $p_1$ attraverso $p_1$ che fissa $\tilde{x}_1$, e l'identità di $\tilde{X}_1$ è un altro sollevamento di questo tipo. Per la @prop:covr-unique-lift, $\psi \circ \varphi$ è l'identità. Allo stesso modo $\varphi \circ \psi$ è l'identità, quindi $\varphi$ è un omeomorfismo.

Per la seconda affermazione, un isomorfismo $\varphi$ manda $\tilde{x}_1$ in un punto della fibra $p_2^{-1}(x_0)$. Per il @lem:covr-conjugate, i sottogruppi nei punti di questa fibra formano la classe di coniugazione di $p_{2*} \pi_1(\tilde{X}_2, \tilde{x}_2)$. Quindi $\tilde{X}_1 \cong \tilde{X}_2$ esattamente quando il sottogruppo di $\tilde{X}_1$ è uno di questi sottogruppi.
:::

Quindi un rivestimento connesso per archi è determinato, a meno di isomorfismo, da un sottogruppo di $\pi_1(X, x_0)$ a meno di coniugazione. La Sezione 4.5 mostra che ogni sottogruppo si realizza, con un'altra condizione debole su $X$.

::: check chk:covr-criterion
1. Quali applicazioni $f \colon S^1 \to S^1$ con $f(1) = 1$ si sollevano attraverso $z \mapsto z^4$ in un'applicazione che manda $1$ in $i$?
2. Sia $f \colon S^1 \to S^1 \times S^1$ l'applicazione $f(z) = (z^2, z^3)$. $f$ si solleva a $\mathbb{R}^2$? L'applicazione $S^2 \to S^1 \times S^1$ a valore costante si solleva?
3. Spiega perché l'applicazione $z \mapsto z^2$ della circonferenza e il rivestimento banale a 2 fogli $S^1 \times \{ 0, 1 \} \to S^1$ non sono isomorfi.
:::
