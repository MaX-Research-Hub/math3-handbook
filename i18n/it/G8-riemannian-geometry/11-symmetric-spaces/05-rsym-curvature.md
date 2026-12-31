---
title: Curvatura con parentesi
source: content/G8-riemannian-geometry/11-symmetric-spaces/05-rsym-curvature.md
source_hash: "425a2ad8"
translator: agent
reviewed_by: ""
---

In questa sezione $(G, K)$ è una coppia simmetrica, e $M = G/K$ ha una metrica che $G$ lascia invariante. Identifichiamo $T_oM$ con $\mathfrak{p}$. Ogni $X \in \mathfrak{g}$ dà il campo di Killing $X^*$ di $M$ con $X^*_x = \frac{d}{dt}|_{t = 0} \exp(tX)x$. Il valore $X^*_o$ è la parte di $X$ in $\mathfrak{p}$. Il campo $X^*$ è $\pi$-correlato al campo invariante a destra di $X$ su $G$. Quindi questi campi invertono la parentesi: $[X^*, Y^*] = -[X, Y]^*$ (@exr:lgp-right-invariant). Scrivi $\operatorname{ad} X$ per l'applicazione $Z \mapsto [X, Z]$. Allora $\mathrm{Ad}(\exp tX) = e^{t \operatorname{ad} X}$, perché la derivata di $\mathrm{Ad}(\exp tX)$ in $t = 0$ è $\operatorname{ad} X$ (@prop:vff-lie-derivative per campi invarianti a sinistra).

::: theorem thm:rsym-curvature (Geodetiche e curvatura)
Siano $X, Y, Z \in \mathfrak{p}$.

1. Se $X \ne 0$, allora $\gamma(t) = \exp(tX)o$ è una geodetica, e $\exp(tX)$ agisce su $M$ come la trasvezione $\tau_t$ lungo $\gamma$.
2. Nel punto $o$
$$ R(X, Y)Z = -[[X, Y], Z] . $$ {#eq:rsym-curvature}
:::

La formula è la stessa per tutte le metriche che $G$ lascia invarianti. Soltanto $K(X, Y) = -\langle [[X, Y], Y], X \rangle$ per $X, Y$ ortonormali dipende dalla metrica.

::: proof
*Parte 1.* Vale $s_o(\exp(tX)x) = \exp(-tX)s_o(x)$, quindi $s_o$ manda il campo $X^*$ in $-X^*$. Lascia invariante $\nabla$ e vale $-1$ in $o$. Quindi per $v \in T_oM$ il vettore $\nabla_v X^*$ va in $\nabla_{-v}(-X^*) = \nabla_v X^*$ e anche in $-\nabla_v X^*$. Quindi $\nabla X^* = 0$ in $o$ per $X \in \mathfrak{p}$. Sia $c$ la geodetica con $c'(0) = X$, e sia $X'$ il campo velocità delle trasvezioni lungo $c$. Sia $X^*$ sia $X'$ sono campi di Killing con valore $X$ e derivata $0$ in $o$ (@prop:rsym-transvection). Lungo ogni geodetica da $o$ sono campi di Jacobi con gli stessi dati in $o$ (@prop:jac-killing). Quindi $X^* = X'$, e i flussi coincidono: $\exp(tX) = \tau_t$ su $M$. In particolare $\exp(tX)o = \tau_t(o) = c(t)$.

*Parte 2.* Sia $W$ un campo vettoriale vicino a $o$ e $X \in \mathfrak{p}$. Poiché $\nabla$ non ha torsione e $\nabla X^* = 0$ in $o$, lì si ha $\nabla_{X^*}W = [X^*, W]$. Il flusso di $Y^*$ lascia invariante $\nabla$, quindi $[Y^*, \nabla_V W] = \nabla_{[Y^*, V]}W + \nabla_V [Y^*, W]$ per tutti i campi $V, W$ per la @prop:vff-lie-derivative. Usiamo tutte e due in $o$, dove $[X^*, Y^*] = \nabla_{X^*}Y^* - \nabla_{Y^*}X^* = 0$:
$$ \nabla_{X^*} \nabla_{Y^*} Z^* = [X^*, \nabla_{Y^*} Z^*] = \nabla_{[X^*, Y^*]}Z^* + \nabla_{Y^*}[X^*, Z^*] = [Y^*, [X^*, Z^*]] . $$
I due cambi di segno delle parentesi si cancellano, quindi questo è $[Y, [X, Z]]^*$. Scambia $X$ e $Y$ e sottrai. Il termine $\nabla_{[X^*, Y^*]}Z^*$ è $0$ in $o$, quindi
$$ R(X, Y)Z = [Y, [X, Z]] - [X, [Y, Z]] = -[[X, Y], Z] $$
per l'identità di Jacobi. Sta in $\mathfrak{p}$ per l'@eq:rsym-brackets.
:::

::: example ex:rsym-signs (Il segno su $S^2$ e $\mathbb{H}^2$)
Siano $E_1, E_2, E_3$ la base di $\mathfrak{so}(3)$ con $[E_1, E_2] = E_3$ e le sue versioni cicliche. Per lo stabilizzatore di un punto, con algebra di Lie $\mathbb{R}E_3$, vale $\mathfrak{p} = \mathbb{R}E_1 + \mathbb{R}E_2$. Per la sfera unitaria $E_1, E_2$ sono ortonormali, e $R(E_1, E_2)E_2 = -[E_3, E_2] = E_1$, quindi $K(E_1, E_2) = 1$. Per $\mathbb{H}^2$ sia $\mathrm{SL}(2, \mathbb{R})$ ad agire sul semipiano superiore, con $K = \mathrm{SO}(2)$ e $o = i$. Qui $\sigma(g) = (g^{\mathsf{T}})^{-1}$, quindi $\mathfrak{p}$ è formato dalle matrici simmetriche di traccia $0$. Sia $X = \frac{1}{2}\begin{pmatrix} 1 & 0 \\ 0 & -1 \end{pmatrix}$ e $Y = \frac{1}{2}\begin{pmatrix} 0 & 1 \\ 1 & 0 \end{pmatrix}$. La curva $\exp(tX)i = e^t i$ ha velocità $1$, e $X, Y$ sono ortonormali. Ottieni $[X, Y] = \frac{1}{2}\begin{pmatrix} 0 & 1 \\ -1 & 0 \end{pmatrix}$ e $[[X, Y], Y] = X$. Quindi $R(X, Y)Y = -X$ e $K(X, Y) = -1$.
:::

::: example ex:rsym-group-curvature (Ancora gruppi)
Nell'@ex:rsym-group-pair l'elemento $(X, -X)$ di $\mathfrak{p}$ è il vettore tangente $x = 2X$ di $U$ in $1$. Per tre elementi di questo tipo $-[[(X, -X), (Y, -Y)], (Z, -Z)]$ è $(W, -W)$ con $W = -[[X, Y], Z]$. In termini di $x, y, z$ si ha
$$ R(x, y)z = -\tfrac{1}{4}[[x, y], z] , \qquad \langle R(x, y)y, x \rangle = \tfrac{1}{4}|[x, y]|^2 , $$
la formula dell'@exr:lcc-lie-group.
:::

## Sottospazi totalmente geodetici

Quali sottospazi di $\mathfrak{p}$ sono tangenti a una sottovarietà totalmente geodetica?

::: definition def:rsym-triple (Sistema triplo di Lie)
Un sottospazio $\mathfrak{s} \subseteq \mathfrak{p}$ è un **sistema triplo di Lie** se $[[X, Y], Z] \in \mathfrak{s}$ per tutti i $X, Y, Z \in \mathfrak{s}$.
:::

::: proposition prop:rsym-triple (Sottovarietà totalmente geodetiche)
1. Se $N \subseteq M$ è una sottovarietà totalmente geodetica con $o \in N$, allora $T_oN$ è un sistema triplo di Lie.
2. Sia $\mathfrak{s}$ un sistema triplo di Lie, e sia $\exp_o$ un diffeomorfismo da $B_\rho(0)$ su una palla normale. Allora $S = \exp_o(\mathfrak{s} \cap B_\rho(0))$ è una sottovarietà totalmente geodetica con $T_oS = \mathfrak{s}$.
:::

::: proof
*Parte 1.* Se $\mathrm{II} = 0$, l'@eq:rcur-codazzi mostra che $R(X, Y)Z$ è tangente a $N$ per $X, Y, Z \in T_oN$.

*Parte 2.* Sia $\mathfrak{h} = \mathfrak{s} + [\mathfrak{s}, \mathfrak{s}]$. Per l'identità di Jacobi $[[\mathfrak{s}, \mathfrak{s}], [\mathfrak{s}, \mathfrak{s}]] \subseteq [\mathfrak{s}, \mathfrak{s}]$, quindi $\mathfrak{h}$ è una sottoalgebra di Lie. Sia $x = ao \in S$ con $a = \exp X$, $X \in \mathfrak{s}$.

*$T_xS = da(\mathfrak{s})$.* Per la @prop:jac-dexp i vettori di $T_xS$ sono $J(1)$ per i campi di Jacobi $J$ lungo $\exp(tX)o$ con $J(0) = 0$ e $J'(0) \in \mathfrak{s}$. Scrivi $J(t) = d(\exp tX)j(t)$ con $j(t) \in \mathfrak{p}$. La derivata di $\exp tX$ è il trasporto parallelo, e lascia invariante $R$. Quindi $j'' = -R(j, X)X = [[j, X], X]$. Questa equazione manda $\mathfrak{s}$ in sé, quindi $j$ resta in $\mathfrak{s}$. Le dimensioni sono uguali.

*Campi tangenti.* Sia $Z \in \mathfrak{h}$. Allora $Z^*_x = da\big((\mathrm{Ad}(a^{-1})Z)^*_o\big)$, e $\mathrm{Ad}(a^{-1})Z = e^{-\operatorname{ad} X}Z \in \mathfrak{h}$. La parte in $\mathfrak{p}$ di un elemento di $\mathfrak{h}$ sta in $\mathfrak{s}$, perché $[\mathfrak{s}, \mathfrak{s}] \subseteq \mathfrak{k}$. Quindi $Z^*$ è tangente a $S$ in ogni punto $x$ di $S$.

*Geodetiche.* Una geodetica di $M$ tangente a $S$ in $x$ è $a\exp(tY)o = \exp(t \, \mathrm{Ad}(a)Y)x$ con $Y \in \mathfrak{s}$. È la curva integrale per $x$ di $(\mathrm{Ad}(a)Y)^*$. Questo campo è tangente a $S$, quindi la geodetica resta in $S$ per $|t|$ piccolo. Quindi $S$ è totalmente geodetica.
:::

L'unione di tutte le geodetiche da $o$ nelle direzioni di $\mathfrak{s}$ può non essere un sottoinsieme chiuso di $M$. Nel toro piatto $\mathbb{R}^2/\mathbb{Z}^2$ ogni retta in $\mathfrak{p} = \mathbb{R}^2$ è un sistema triplo di Lie, e una retta con pendenza irrazionale è densa.

::: check chk:rsym-curvature
1. La metrica su $\mathfrak{p}$ viene moltiplicata per $c > 0$. Che cosa succede a $R(X, Y)Z$, e a $K$?
2. $\mathfrak{p}$ è un'algebra di Lie? Quando un sistema triplo di Lie è una sottoalgebra di Lie?
3. Trova un piano in $\mathfrak{p}$ per $\mathbb{C}P^2$ che non sia un sistema triplo di Lie. Usa l'@eq:rcur-cpn.
:::
