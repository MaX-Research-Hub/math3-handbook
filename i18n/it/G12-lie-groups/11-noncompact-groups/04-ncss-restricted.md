---
title: Radici ristrette
source: content/G12-lie-groups/11-noncompact-groups/04-ncss-restricted.md
source_hash: "6683d9a6"
translator: agent
reviewed_by: ""
---

Per $X \in \mathfrak{p}$ l'applicazione $\operatorname{ad} X$ è simmetrica rispetto a $\kappa_\theta$, quindi ha autovalori reali. Se gli elementi di un sottospazio di $\mathfrak{p}$ commutano, allora le loro applicazioni hanno una base comune di autovettori.

::: definition def:ncss-restricted-roots (Radici ristrette)
Sia $\mathfrak{a}$ un sottospazio abeliano massimale di $\mathfrak{p}$. Per una forma lineare $\alpha$ su $\mathfrak{a}$ sia $\mathfrak{g}_\alpha$ lo spazio degli $X \in \mathfrak{g}$ tali che $[H, X] = \alpha(H)X$ per ogni $H \in \mathfrak{a}$. Una forma $\alpha \ne 0$ con $\mathfrak{g}_\alpha \ne 0$ è una **radice ristretta**, e $m_\alpha = \dim\mathfrak{g}_\alpha$ è la sua *molteplicità*. L'insieme delle radici ristrette è $\Phi$.
:::

::: lean def:ncss-restricted-roots
:::

::: example ex:ncss-roots-sln (Il gruppo $SL(n, \mathbb{R})$)
Qui $\mathfrak{a}$ è lo spazio delle matrici diagonali $H = \operatorname{diag}(t_1, \dots, t_n)$ di traccia $0$. Poiché $[H, E_{ij}] = (t_i - t_j)E_{ij}$, le radici ristrette sono $t_i - t_j$ per $i \ne j$, tutte con molteplicità $1$. Formano il sistema $A_{n - 1}$. Per $SL(n, \mathbb{C})$ lo spazio $\mathfrak{a}$ è lo stesso, ma $E_{ij}$ e $iE_{ij}$ generano $\mathfrak{g}_\alpha$ su $\mathbb{R}$, quindi $m_\alpha = 2$.
:::

::: lemma lem:ncss-root-spaces (La decomposizione) {lean="none: the proof is long and is left to a later pass"}
1. $\mathfrak{g} = \mathfrak{g}_0 \oplus \bigoplus_{\alpha \in \Phi} \mathfrak{g}_\alpha$, una somma ortogonale rispetto a $\kappa_\theta$, e $\Phi$ è finito e genera $\mathfrak{a}^*$.
2. $[\mathfrak{g}_\alpha, \mathfrak{g}_\beta] \subseteq \mathfrak{g}_{\alpha + \beta}$ e $\theta\mathfrak{g}_\alpha = \mathfrak{g}_{-\alpha}$.
3. $\mathfrak{g}_0 = \mathfrak{m} \oplus \mathfrak{a}$, dove $\mathfrak{m} = \{U \in \mathfrak{k} : [U, \mathfrak{a}] = 0\}$.
4. Se $H \in \mathfrak{a}$ è *regolare*, cioè $\alpha(H) \ne 0$ per ogni $\alpha \in \Phi$, allora gli elementi di $\mathfrak{p}$ che commutano con $H$ sono esattamente quelli di $\mathfrak{a}$.
:::

::: proof
1\. Questo è il teorema spettrale per applicazioni simmetriche che commutano. Se tutti gli $\alpha(H)$ sono $0$, allora $\operatorname{ad} H = 0$ e $H = 0$. Quindi $\Phi$ genera $\mathfrak{a}^*$.

2\. La prima parte è l'identità di Jacobi. La seconda vale perché $\theta H = -H$.

3\. Per la parte 2, $\theta\mathfrak{g}_0 = \mathfrak{g}_0$, quindi $\mathfrak{g}_0$ è la somma delle sue parti in $\mathfrak{k}$ e in $\mathfrak{p}$. La prima è $\mathfrak{m}$. Un elemento di $\mathfrak{p}$ che commuta con $\mathfrak{a}$ appartiene ad $\mathfrak{a}$, perché $\mathfrak{a}$ è massimale.

4\. Per un $H$ regolare il nucleo di $\operatorname{ad} H$ è $\mathfrak{g}_0$, e $\mathfrak{g}_0 \cap \mathfrak{p} = \mathfrak{a}$.
:::

## La scelta di $\mathfrak{a}$ {#sec:ncss-choice}

Una matrice simmetrica si può diagonalizzare con una rotazione. Troviamo tale rotazione per un massimo. L'elemento fisso $Z$ del lemma ci sarà utile in seguito.

::: lemma lem:ncss-maximum (Trasportare uno spazio nell'altro) {lean="none: the proof needs the exponential map of a Lie group, which Mathlib does not have"}
Siano $\mathfrak{a}$ e $\mathfrak{b}$ sottospazi abeliani massimali di $\mathfrak{p}$, e sia $Z \in \mathfrak{a} \cap \mathfrak{b}$. Esiste un $k \in K$ tale che $\operatorname{Ad}(k)Z = Z$ e $\operatorname{Ad}(k)\mathfrak{b} = \mathfrak{a}$.
:::

::: proof
Siano $H \in \mathfrak{a}$ e $B \in \mathfrak{b}$ regolari. Il gruppo $L = \{l \in \operatorname{Ad}(K) : lZ = Z\}$ è compatto, poiché $\operatorname{Ad}(K) = K_1$ lo è. Sia $l$ un punto dove l'applicazione $l \mapsto \kappa(lB, H)$ raggiunge il massimo su $L$, e sia $Y = lB \in \mathfrak{p}$. Per $U \in \mathfrak{k}$ con $[U, Z] = 0$ la derivata di $\kappa(e^{t\operatorname{ad} U}Y, H)$ in $t = 0$ è $\kappa([U, Y], H) = \kappa(U, [Y, H]) = 0$. Ora $[Y, H]$ appartiene a $\mathfrak{k}$. Commuta con $Z$, perché $Y$ e $H$ lo fanno. Quindi possiamo prendere $U = [Y, H]$, e $U = 0$ poiché $\kappa$ è definita negativa su $\mathfrak{k}$. Per il @lem:ncss-root-spaces, $Y \in \mathfrak{a}$. Gli elementi di $\mathfrak{p}$ che commutano con $Y$ sono quelli di $l\mathfrak{b}$, quindi $\mathfrak{a} \subseteq l\mathfrak{b}$. Poiché $\mathfrak{a}$ è massimale, $\mathfrak{a} = l\mathfrak{b}$.
:::

::: theorem thm:ncss-a-conjugate (I sottospazi abeliani massimali sono coniugati) {lean="none: the proof needs the adjoint representation of a Lie group, which Mathlib does not have"}
1. Se $\mathfrak{a}$ e $\mathfrak{b}$ sono sottospazi abeliani massimali di $\mathfrak{p}$, allora $\mathfrak{a} = \operatorname{Ad}(k)\mathfrak{b}$ per un opportuno $k \in K$.
2. Per ogni $X \in \mathfrak{p}$ esiste un $k \in K$ tale che $\operatorname{Ad}(k)X \in \mathfrak{a}$.
:::

::: proof
Per la parte 1, prendi $Z = 0$ nel @lem:ncss-maximum. Per la parte 2, scegli un sottospazio abeliano massimale $\mathfrak{b}$ che contenga $X$.
:::

::: definition def:ncss-real-rank (Rango reale)
Il **rango reale** di $\mathfrak{g}$, e di $G$, è $\dim\mathfrak{a}$.
:::

::: lean def:ncss-real-rank
:::

dipende solo da $\mathfrak{g}$, per il @thm:ncss-a-conjugate e il @thm:ncss-conjugate. È $0$ esattamente quando $\mathfrak{p} = 0$, quindi esattamente quando $\mathfrak{g}$ è compatta.

## Un sistema di radici {#sec:ncss-root-system}

La forma $\kappa$ è un prodotto scalare su $\mathfrak{a}$. Per $\alpha \in \mathfrak{a}^*$ sia $H_\alpha \in \mathfrak{a}$ il vettore tale che $\kappa(H, H_\alpha) = \alpha(H)$, e sia $(\alpha, \beta) = \kappa(H_\alpha, H_\beta)$. La riflessione $s_\alpha$ è $s_\alpha(H) = H - \alpha(H)\frac{2H_\alpha}{(\alpha, \alpha)}$ su $\mathfrak{a}$, e agisce su $\mathfrak{a}^*$ nello stesso modo. Sia $W$ il gruppo generato dalle $s_\alpha$ con $\alpha \in \Phi$. Siano $N_K(\mathfrak{a})$ e $Z_K(\mathfrak{a})$ i gruppi degli $k \in K$ per cui $\operatorname{Ad}(k)$ lascia invariante lo spazio $\mathfrak{a}$, e fissa ognuno dei suoi punti.

::: theorem thm:ncss-restricted-system (Il sistema di radici ristrette) {lean="none: Mathlib has root systems, but not the restricted root system of a real semisimple Lie algebra"}
Sia $\mathfrak{a} \ne 0$.

1. Per $\alpha, \beta \in \Phi$ il numero $2(\beta, \alpha)/(\alpha, \alpha)$ è un intero, $s_\alpha\Phi = \Phi$, e $m_{s_\alpha\beta} = m_\beta$. Se $c\alpha \in \Phi$ per un numero $c$, allora $c \in \{\pm\frac12, \pm1, \pm2\}$.
2. L'insieme $\Phi_0 = \{\alpha \in \Phi : \frac12\alpha \notin \Phi\}$ è un sistema di radici nel senso della @def:rsys-root-system, con lo stesso gruppo $W$.
3. L'azione su $\mathfrak{a}$ induce un isomorfismo $N_K(\mathfrak{a})/Z_K(\mathfrak{a}) \cong W$.
:::

*Traccia:* ogni radice ristretta dà una copia di $\mathfrak{sl}(2, \mathbb{R})$. Contiene una rotazione di $90^\circ$ che agisce su $\mathfrak{a}$ come $s_\alpha$. Per la parte 3 usiamo un toro in un gruppo compatto.

::: proof
*Una copia di $\mathfrak{sl}(2, \mathbb{R})$.* Sia $E \in \mathfrak{g}_\alpha$ con $E \ne 0$. L'elemento $[E, \theta E]$ appartiene a $\mathfrak{g}_0$, e $\theta$ lo manda nel suo opposto, quindi appartiene ad $\mathfrak{a}$. Per $H \in \mathfrak{a}$ si ha $[\theta E, H] = \alpha(H)\theta E$, quindi $\kappa([E, \theta E], H) = \kappa(E, [\theta E, H]) = -\alpha(H)\kappa_\theta(E, E)$. Quindi $[E, \theta E] = -\kappa_\theta(E, E)H_\alpha$. Scala $E$ in modo che $\kappa_\theta(E, E) = 2/(\alpha, \alpha)$, e poni $F = -\theta E$ e $h = 2H_\alpha/(\alpha, \alpha)$. Allora $[E, F] = h$, $[h, E] = 2E$ e $[h, F] = -2F$. Queste sono le parentesi di $\mathfrak{sl}(2, \mathbb{R})$.

*Parte 1.* Su $\mathfrak{g}_\beta$ l'applicazione $\operatorname{ad} h$ è il numero $\beta(h) = 2(\beta, \alpha)/(\alpha, \alpha)$. È un intero per il @cor:ssla-integer-eigenvalues, applicato a $\mathfrak{g}_{\mathbb{C}}$. Per $\beta = c\alpha$ i numeri $2c$ e $2/c$ sono interi, quindi $|2c|$ divide $4$. Sia $k_\alpha = \exp(\frac\pi2(E - F)) = \exp(\frac\pi2(E + \theta E)) \in K$. Se $\alpha(H) = 0$, allora $E - F$ commuta con $H$, e $\operatorname{Ad}(k_\alpha)H = H$. Il vettore $\operatorname{Ad}(k_\alpha)h$ dipende solo da queste parentesi, quindi possiamo calcolarlo con le matrici. Lì $k_\alpha$ diventa $J = \begin{pmatrix} 0 & 1 \\ -1 & 0 \end{pmatrix}$ e $JhJ^{-1} = -h$ per $h = \operatorname{diag}(1, -1)$. Quindi $\operatorname{Ad}(k_\alpha) = s_\alpha$ su $\mathfrak{a}$. Ogni $k \in N_K(\mathfrak{a})$ manda $\mathfrak{g}_\beta$ in $\mathfrak{g}_{\beta'}$ con $\beta' = \beta \circ \operatorname{Ad}(k)^{-1}$. Per $k = k_\alpha$ questo dà $s_\alpha\Phi = \Phi$ e le molteplicità uguali.

*Parte 2.* Se $\alpha \in \Phi$ non appartiene a $\Phi_0$, allora $\frac12\alpha \in \Phi$, e $\frac14\alpha \notin \Phi$ per la parte 1. Quindi $\frac12\alpha \in \Phi_0$, e ha la stessa riflessione. Quindi $\Phi_0$ genera $\mathfrak{a}^*$ e dà lo stesso $W$. Per la parte 1 esso è finito, $s_\alpha$ lo lascia invariante, e gli interi ci sono. Se $\alpha$ e $c\alpha$ sono in $\Phi_0$, allora $c = \pm1$.

*Parte 3, l'immagine è $W$.* Il nucleo dell'azione di $N_K(\mathfrak{a})$ è $Z_K(\mathfrak{a})$, e l'immagine contiene tutte le $s_\alpha$. Dobbiamo mostrare che l'immagine $w$ di ogni $k \in N_K(\mathfrak{a})$ appartiene a $W$. Permuta $\Phi$, quindi permuta le camere di $\Phi_0$ in $\mathfrak{a}$. Il gruppo $W$ agisce transitivamente sulle camere (@thm:wgrp-regular). Quindi possiamo moltiplicare $k$ per elementi $k_\alpha$ e supporre che $w$ lasci invariata una camera $\mathfrak{a}^+$. Mostriamo allora che $w = 1$. L'insieme $\Phi$ è finito e genera $\mathfrak{a}^*$, quindi $w$ ha un ordine finito $r$. Prendi un punto $H$ del cono convesso $\mathfrak{a}^+$. Allora $H_0 = \sum_{j = 1}^r w^jH$ appartiene ad $\mathfrak{a}^+$ e $\operatorname{Ad}(k)H_0 = H_0$.

*Il toro.* Lo spazio $\mathfrak{u} = \mathfrak{k} \oplus i\mathfrak{p}$ è una algebra di Lie reale in $\mathfrak{g}_{\mathbb{C}}$, e $\kappa$ è definita negativa su di esso. Sia $U$ la componente dell'identità di $\operatorname{Aut}(\mathfrak{u})$. È un sottogruppo chiuso di un gruppo ortogonale, quindi è compatto, e la sua algebra di Lie è $\operatorname{ad}\mathfrak{u}$. Il gruppo connesso $\operatorname{Ad}(K)$ agisce su $\mathfrak{g}_{\mathbb{C}}$ e lascia invariante $\mathfrak{u}$, quindi agisce su $\mathfrak{u}$ con elementi di $U$. La chiusura $S$ del gruppo $\{e^{t\operatorname{ad} iH_0}\}$ in $U$ è un toro, e $\operatorname{Ad}(k)$ commuta con esso. Per il @thm:mtor-centralizer il centralizzatore $Z_U(S)$ è connesso. La sua algebra di Lie è $\operatorname{ad}$ dello spazio di tutti gli $X \in \mathfrak{u}$ con $[H_0, X] = 0$. Poiché $H_0$ è regolare, questo spazio è $\mathfrak{m} \oplus i\mathfrak{a}$, e commuta con $\mathfrak{a}$. Quindi ogni elemento di $Z_U(S)$ fissa ogni punto di $i\mathfrak{a}$. In particolare $w = 1$.
:::

::: corollary cor:ncss-orbits (Orbite in $\mathfrak{a}$) {lean="none: the statement uses the adjoint representation of a Lie group, which Mathlib does not have"}
Se $H, H' \in \mathfrak{a}$ e $H' = \operatorname{Ad}(k)H$ con $k \in K$, allora $H' = wH$ per un opportuno $w \in W$.
:::

::: proof
Usa il @lem:ncss-maximum con $\mathfrak{b} = \operatorname{Ad}(k)\mathfrak{a}$ e $Z = H'$. Dà un $l \in K$ tale che $\operatorname{Ad}(l)H' = H'$ e $\operatorname{Ad}(lk)\mathfrak{a} = \mathfrak{a}$. Quindi $lk \in N_K(\mathfrak{a})$, e manda $H$ in $H'$.
:::

::: example ex:ncss-su21 (Un sistema non ridotto)
Sia $SU(2, 1)$ il gruppo delle matrici di determinante $1$ che lasciano invariata la forma $|z_1|^2 + |z_2|^2 - |z_3|^2$. La sua algebra di Lie ha dimensione $8$, e $\theta X = -X^*$. Lo spazio $\mathfrak{a}$ è generato da $H = E_{13} + E_{31}$. Le radici ristrette sono $\pm\lambda$ e $\pm2\lambda$ con $\lambda(H) = 1$. Le molteplicità sono $m_\lambda = 2$ e $m_{2\lambda} = 1$, e $\mathfrak{m}$ è la retta delle matrici $i\operatorname{diag}(s, -2s, s)$. Il conto è $8 = 1 + 1 + 2(2 + 1)$. I vettori radicali sono nell'@exr:ncss-roots-su21. Il rango reale è $1$, e $W = \{1, -1\}$.
:::

::: example ex:ncss-lorentz (Gruppi di Lorentz)
Sia $SO(1, n)_0$ la componente dell'identità del gruppo della forma $x_0^2 - x_1^2 - \dots - x_n^2$, con $n \ge 2$ (@ex:gsub-lorentz). Qui $\mathfrak{p}$ è costituito dalle matrici $\begin{pmatrix} 0 & v^T \\ v & 0 \end{pmatrix}$ con $v \in \mathbb{R}^n$. Due di esse commutano solo per vettori paralleli, quindi il rango reale è $1$. Le rotazioni in $K = SO(n)$ agiscono transitivamente sulle rette $\mathfrak{a}$. C'è una sola radice ristretta positiva, con molteplicità $n - 1$. Per $SO(1, 3)_0$ il conto è $6 = 1 + 1 + 2 \cdot 2$, con le rotazioni attorno alla direzione del boost come $\mathfrak{m}$.
:::

D'ora in poi scegli una camera $\mathfrak{a}^+$ in $\mathfrak{a}$ (@fig:ncss-restricted). Sia $\Phi^+$ l'insieme delle radici che sono positive su di essa e sia $\{\alpha_1, \dots, \alpha_r\}$ la base di $\Phi_0$ per questa camera. Allora $\overline{\mathfrak{a}^+} = \{H : \alpha_i(H) \ge 0 \text{ per ogni } i\}$. Sia $\mathfrak{n} = \bigoplus_{\alpha \in \Phi^+} \mathfrak{g}_\alpha$ e $\rho = \frac12\sum_{\alpha \in \Phi^+} m_\alpha\alpha$. Quindi $2\rho(H)$ è la traccia di $\operatorname{ad} H$ su $\mathfrak{n}$. Se $\mathfrak{a} = 0$, allora $\Phi$ è vuoto, $W = 1$, $\mathfrak{n} = 0$ e $\mathfrak{a}^+ = \{0\}$.

::: figure fig:ncss-restricted {fig=g12-ncss-restricted width=1.0}
Le radici ristrette di $SL(3, \mathbb{R})$, $SU(2, 1)$ e $SU(3, 2)$, ognuna con la sua molteplicità. Una camera $\mathfrak{a}^+$ è ombreggiata. Al centro essa è una semretta.
:::

::: check chk:ncss-restricted
1. Trova $\mathfrak{a}$, $W$ e $\rho$ per $SL(2, \mathbb{R})$ e per $SL(3, \mathbb{R})$.
2. Esiste un'algebra di Lie di rango reale $1$ con $m_\alpha = 5$ e $2\alpha \notin \Phi$?
:::
