---
title: Costruzioni
source: content/A8-representations-of-finite-groups/01-representations-modules/05-rgal-constructions.md
source_hash: "4b2fb74c"
translator: agent
reviewed_by: ""
---

Le costruzioni dell'algebra lineare creano nuove rappresentazioni a partire da quelle vecchie. Siano $(V, \rho)$ e $(W, \sigma)$ rappresentazioni di $G$ su $k$. La somma diretta $V \oplus W$ della @sec:rgal-modules è la prima costruzione.

## Il duale

::: definition def:rgal-dual (Rappresentazione duale)
La **rappresentazione duale** di $V$ è lo spazio duale $V^{*} = \operatorname{Hom}(V, k)$ con $(\rho^{*}(g)\alpha)(v) = \alpha(\rho(g^{-1})v)$.
:::

::: lean def:rgal-dual
:::

L'inverso è necessario per l'ordine dei prodotti: $\rho^{*}(g)\rho^{*}(h)\alpha$ manda $v$ in $\alpha(\rho(h^{-1})\rho(g^{-1})v) = \alpha(\rho((gh)^{-1})v)$, quindi $\rho^{*}(g)\rho^{*}(h) = \rho^{*}(gh)$. Come spazio vettoriale $V^{*}$ è il modulo duale della @def:hadj-dual-module, sul campo $k$. Nella base duale $e_1^{*}, \dots, e_n^{*}$, la matrice di $\rho^{*}(g)$ è $\rho(g^{-1})^{\mathsf{T}}$. Infatti, $(\rho^{*}(g)e_j^{*})(e_i) = e_j^{*}(\rho(g^{-1})e_i)$ è l'elemento $(j, i)$ di $\rho(g^{-1})$.

La rappresentazione $g \mapsto \omega$ di $C_3$ ha come duale $g \mapsto \omega^{-1} = \omega^2$, che non è equivalente ad essa (@fig:rgal-dual). Il piano reale della rotazione di $120^\circ$ è uguale al proprio duale, poiché una matrice di rotazione $R$ soddisfa $(R^{-1})^{\mathsf{T}} = R$.

::: figure fig:rgal-dual {fig=a8-rgal-dual width=0.95}
Una rappresentazione di $C_3$ e il suo duale. A sinistra il generatore agisce su $\mathbb{C}$ tramite $\omega$, e le frecce percorrono $1, \omega, \omega^2$ in senso antiorario. A destra agisce tramite $\omega^2 = \omega^{-1}$, e le frecce percorrono i vertici in senso orario.
:::

## Il prodotto tensoriale

::: definition def:rgal-tensor (Prodotto tensoriale di rappresentazioni)
Il **prodotto tensoriale delle rappresentazioni** $V$ e $W$ è $V \otimes W$ con $g(v \otimes w) = \rho(g)v \otimes \sigma(g)w$. In basi, la matrice di $g$ è il prodotto di Kronecker $\rho(g) \otimes \sigma(g)$ (@def:tp-kronecker).
:::

::: lean def:rgal-tensor
:::

È una rappresentazione, poiché $(A \otimes B)(C \otimes D) = AC \otimes BD$. Il suo grado è $\dim V \cdot \dim W$, e la sua traccia in $g$ è $\operatorname{tr}\rho(g) \cdot \operatorname{tr}\sigma(g)$, poiché i blocchi diagonali di $A \otimes B$ sono $a_{ii}B$. Per esempio, il prodotto tensoriale della rappresentazione segno di $S_3$ con il piano del triangolo ha matrici $\operatorname{sgn}(g)\rho(g)$.

## Applicazioni lineari

La **rappresentazione su uno spazio Hom**, $\operatorname{Hom}(V, W)$, è data da $(gf)(v) = \sigma(g)f(\rho(g^{-1})v)$, cioè $gf = \sigma(g) f \rho(g)^{-1}$. È una rappresentazione per lo stesso calcolo del duale, che è il caso $W = k$ con l'azione banale.

::: proposition prop:rgal-dual-tensor-hom (Hom come prodotto tensoriale)
L'applicazione $\Phi: V^{*} \otimes W \to \operatorname{Hom}(V, W)$ con $\Phi(\alpha \otimes w)(v) = \alpha(v)w$ è un'equivalenza di rappresentazioni.
:::

::: proof
Per il @thm:tp-hom, $\Phi$ è un isomorfismo lineare. Resta da mostrare che è un'applicazione equivariante, ed è sufficiente verificarlo sui tensori $\alpha \otimes w$, che generano $V^{*} \otimes W$. Per $v \in V$,
$$ \Phi\bigl(g(\alpha \otimes w)\bigr)(v) = \alpha(\rho(g^{-1})v)\,\sigma(g)w = \sigma(g)\bigl(\Phi(\alpha \otimes w)(\rho(g^{-1})v)\bigr) = \bigl(g\Phi(\alpha \otimes w)\bigr)(v). $$
:::

::: lean prop:rgal-dual-tensor-hom
:::

## I due quadrati

Su $V \otimes V$ lo scambio $\tau(u \otimes v) = v \otimes u$ commuta con ogni $\rho(g) \otimes \rho(g)$. Quindi $\mathrm{Sym} = \ker(\tau - 1)$ e $\mathrm{Alt} = \ker(\tau + 1)$ sono sottorappresentazioni, per la @prop:rgal-kernel-image, e se $1 + 1 \ne 0$ in $k$ allora $V \otimes V = \mathrm{Sym} \oplus \mathrm{Alt}$ (@prop:wedge-tensor-square, e l'@exr:rgal-tensor-square). Per il piano $V$ del triangolo, $\mathrm{Alt}$ è la retta di $e_1 \otimes e_2 - e_2 \otimes e_1$, e $g$ agisce su di essa tramite $\det\rho(g)$. Questo vale $1$ sulle rotazioni e $-1$ sulle riflessioni, quindi $\mathrm{Alt}$ è la rappresentazione segno. Le tracce di $V \otimes V$ in $1$, $r$ e $s_1$ sono $4 = 3 + 1$, $1 = 0 + 1$ e $0 = 1 + (-1)$, ripartite tra $\mathrm{Sym}$ e $\mathrm{Alt}$.

## Restrizione e sollevamento

Se $H$ è un sottogruppo di $G$, allora $\rho$ ristretta a $H$ è una rappresentazione $\operatorname{Res}^G_H V$ di $H$. Se $N$ è un sottogruppo normale e $\bar\rho$ è una rappresentazione di $G/N$, allora $\rho(g) = \bar\rho(gN)$ è una rappresentazione di $G$, il sollevamento di $\bar\rho$, con $N$ nel suo nucleo. Per esempio, $S_4$ permuta i tre modi di partizionare $\{1, 2, 3, 4\}$ in due coppie. Questo è un omomorfismo su $S_3$, poiché $(1\ 2)$ scambia due delle partizioni e $(1\ 2\ 3)$ le permuta in un ciclo. Il suo nucleo contiene il sottogruppo $V_4 = \{1, (1\ 2)(3\ 4), (1\ 3)(2\ 4), (1\ 4)(2\ 3)\}$, e ha ordine $24/6 = 4$, quindi è $V_4$. Il piano del triangolo si solleva a una rappresentazione di $S_4$ di grado $2$ (@exr:rgal-lift-s4).

::: check chk:rgal-constructions
1. Scrivi la matrice del duale della rappresentazione $g \mapsto \operatorname{diag}(i, -i)$ di $C_4$.
2. Trova il grado e la traccia in $r$ di $V \otimes V \otimes V$ per il piano $V$ del triangolo.
3. Dimostra che l'applicazione identità di $V$ è un elemento invariante di $\operatorname{Hom}(V, V)$.
:::
