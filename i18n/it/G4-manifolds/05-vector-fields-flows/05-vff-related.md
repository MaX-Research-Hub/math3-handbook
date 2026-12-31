---
title: Campi correlati e pushforward
source: content/G4-manifolds/05-vector-fields-flows/05-vff-related.md
source_hash: "62b8baca"
translator: agent
reviewed_by: ""
---

Un'applicazione liscia $F \colon M \to N$ trasporta in avanti i vettori tangenti con il suo differenziale. Non sempre trasporta un campo vettoriale in un campo vettoriale: due punti con la stessa immagine possono dare lì due vettori diversi, e i punti fuori dall'immagine non ne ricevono nessuno. Ci si chiede quindi quando un campo su $N$ corrisponde a un campo su $M$.

::: definition def:vff-related (Campi correlati)
Sia $F \colon M \to N$ liscia e siano $X$ e $Y$ campi vettoriali lisci su $M$ e $N$. Allora $X$ e $Y$ sono **correlati** con $F$, o $F$-correlati, quando
$$ dF_p(X_p) = Y_{F(p)} \qquad \text{per ogni } p \in M . $$ {#eq:vff-related}
:::

::: lean def:vff-related
:::

::: example ex:vff-related-circle (La retta e la circonferenza)
Sia $F \colon \mathbb{R} \to S^1$, $F(t) = (\cos t, \sin t)$. Il differenziale manda $d/dt$ in $t$ nella velocità di $F$ in $t$, che è $\partial_\theta$ in $F(t)$. Quindi $d/dt$ e il campo di rotazione $\partial_\theta$ dell'@ex:vff-circle sono $F$-correlati. Il campo $t \, d/dt$ non è correlato a nessun campo di $S^1$, poiché i punti $0$ e $2\pi$ hanno la stessa immagine ma $d F(t\, d/dt)$ è $0$ nel primo e $2\pi \, \partial_\theta$ nel secondo.
:::

L'inclusione $\iota \colon S^2 \to \mathbb{R}^3$ fornisce un secondo esempio. Per la @prop:vff-restriction, il campo $Z = (-y, x, 0)$ di $\mathbb{R}^3$ si restringe a un campo su $S^2$ e, con $d\iota$ come identificazione della @prop:sie-tangent-subspace, i due sono $\iota$-correlati.

::: lemma lem:vff-related-functions (Campi correlati sulle funzioni) {lean="none: this library has not stated it yet"}
$X$ e $Y$ sono $F$-correlati esattamente quando $X(f \circ F) = (Yf) \circ F$ per ogni $f \in C^\infty(N)$.
:::

::: proof
In $p$, il primo membro è $X_p(f \circ F) = dF_p(X_p) f$ per la @def:tgt-differential, e il secondo è $Y_{F(p)} f$. Due vettori tangenti in $F(p)$ coincidono quando coincidono su tutte le funzioni lisce.
:::

## Pushforward

Se $F$ è un diffeomorfismo, ogni punto di $N$ è l'immagine di esattamente un punto di $M$, e ogni campo su $M$ ha un corrispondente su $N$.

::: definition def:vff-pushforward (Pushforward)
Sia $F \colon M \to N$ un diffeomorfismo e sia $X$ un campo vettoriale liscio su $M$. Il **pushforward di un campo vettoriale** $X$ con $F$ è il campo $F_*X$ su $N$ definito da
$$ (F_*X)_q = dF_{F^{-1}(q)}\big( X_{F^{-1}(q)} \big) . $$ {#eq:vff-pushforward}
:::

::: lean def:vff-pushforward
:::

Come applicazione $N \to TN$, $F_*X = dF \circ X \circ F^{-1}$, una composizione di applicazioni lisce per la @prop:tgt-global-differential. Quindi $F_*X$ è liscio. È l'unico campo su $N$ che è $F$-correlato a $X$. Sulle funzioni, il @lem:vff-related-functions dà $(F_*X)f = \big( X(f \circ F) \big) \circ F^{-1}$. In carte, le componenti di $F_*X$ in $F(p)$ sono la matrice jacobiana del rappresentante locale di $F$ applicata alle componenti di $X$ in $p$.

## I campi correlati hanno flussi correlati

::: proposition prop:vff-related-flows (Flussi correlati) {lean="none: the statement uses the maximal flow of a vector field, which this library has not defined yet"}
Sia $F \colon M \to N$ liscia e siano $X$ su $M$ e $Y$ su $N$ $F$-correlati, con flussi $\theta$ e $\psi$.

1. Se $\gamma$ è una curva integrale di $X$, allora $F \circ \gamma$ è una curva integrale di $Y$.
2. Per ogni $t$, $F(M_t) \subseteq N_t$ e $\psi_t \circ F = F \circ \theta_t$ su $M_t$.
3. Se $F$ è un diffeomorfismo, il flusso di $F_*X$ è $\psi_t = F \circ \theta_t \circ F^{-1}$.
:::

::: proof
1. Per il @thm:tgt-chain-rule e l'@eq:vff-related, $(F \circ \gamma)'(t) = dF\big( \gamma'(t) \big) = dF\big( X_{\gamma(t)} \big) = Y_{F(\gamma(t))}$.
2. Sia $p \in M$. Per la parte 1, $F \circ \gamma_p$ è una curva integrale di $Y$ su $J_p$ che parte da $F(p)$. Per il @thm:vff-integral-curves, $J_p \subseteq J_{F(p)}$ e $F(\gamma_p(t)) = \gamma_{F(p)}(t)$ per $t \in J_p$.
3. Applica la parte 2 a $F$, con $X$ e $F_*X$. Poi applicala a $F^{-1}$, con $F_*X$ e $X$, che sono correlati da $F^{-1}$. Le due inclusioni danno $F(M_t) = N_t$.
:::

## Il campo di rotazione in una carta

La carta stereografica $\varphi_N(x, y, z) = (x, y)/(1 - z)$ dell'@eq:smf-stereographic è un diffeomorfismo di $S^2 \setminus \{N\}$ su $\mathbb{R}^2$. Non cambia $z$ e commuta con le rotazioni attorno all'asse $z$:
$$ \varphi_N(R_t \, p) = \frac{1}{1 - z} \begin{pmatrix} x\cos t - y\sin t \\ x\sin t + y\cos t \end{pmatrix} = \rho_t \, \varphi_N(p) , $$
dove $\rho_t$ è la rotazione del piano di angolo $t$. Per la @prop:vff-related-flows, il campo $(\varphi_N)_*Z$ ha flusso $\rho_t$, quindi è il campo di rotazione del piano:
$$ (\varphi_N)_* Z = -u^2 \, \frac{\partial}{\partial u^1} + u^1 \, \frac{\partial}{\partial u^2} . $$ {#eq:vff-stereographic-rotation}
Un calcolo diretto lo conferma: il differenziale di $\varphi_N$ manda $(-y, x, 0)$ in $(-y, x)/(1 - z) = (-u^2, u^1)$, poiché la derivata lungo questo vettore non cambia $z$. La @fig:vff-stereographic-rotation mostra quattro circonferenze di latitudine e le loro immagini, circonferenze centrate nell'origine. Le circonferenze dell'emisfero australe finiscono dentro la circonferenza unitaria e quelle dell'emisfero boreale fuori di essa. Lo zero di $Z$ al polo sud è lo zero del campo del piano nell'origine.

::: figure fig:vff-stereographic-rotation {fig=g4-vff-stereographic-rotation width=1.0}
(a) Il campo di rotazione $Z$ su $S^2$ lungo quattro circonferenze di latitudine, alle latitudini $-50°$, $-20°$, $10°$ e $35°$. (b) Le loro immagini con la carta $\varphi_N$: circonferenze centrate nell'origine con il campo $(-u^2, u^1)$, negli stessi colori. La circonferenza alla latitudine $v$ ha raggio $\cos v/(1 - \sin v)$.
:::

Lo stesso calcolo funziona per ogni rotazione che fissa l'asse per $N$, e non funziona per le altre rotazioni. Per il campo di rotazione attorno all'asse $x$, il pushforward con $\varphi_N$ è un campo del piano con zeri in $(\pm 1, 0)$, le immagini dei punti fissi $(\pm 1, 0, 0)$. Le sue curve sono circonferenze attorno a questi zeri, insieme a una retta, come dimostrerai nell'@exr:vff-stereographic-x.

::: check chk:vff-related
1. Sia $F(x) = 2x$ su $\mathbb{R}$. Calcola $F_*(d/dx)$ e $F_*(x \, d/dx)$.
2. Sia $F \colon \mathbb{R}^2 \to \mathbb{R}$, $F(x, y) = x$. Il campo $\partial/\partial x + y \, \partial/\partial y$ è $F$-correlato a $d/dx$?
3. Qual è l'immagine dell'equatore di $S^2$ con $\varphi_N$?
:::
