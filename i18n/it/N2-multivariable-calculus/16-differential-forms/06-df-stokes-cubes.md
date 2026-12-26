---
title: Il teorema di Stokes per i cubi
source: content/N2-multivariable-calculus/16-differential-forms/06-df-stokes-cubes.md
source_hash: "23ca99ba"
translator: agent
reviewed_by: ""
---

Per integrare una $k$-forma abbiamo bisogno di un insieme di dimensione $k$ con un verso. Gli insiemi più semplici di questo tipo sono le immagini del cubo $[0, 1]^k$.

## I cubi e i loro integrali

::: definition def:singular-cube (Cubo singolare)
Sia $k \ge 1$. Un **cubo singolare** di dimensione $k$ in $U$, o un $k$-cubo singolare, è un'applicazione liscia $c \colon [0, 1]^k \to U$. «Liscia» significa che $c$ si estende a un'applicazione liscia su un aperto che contiene $[0, 1]^k$. Un cubo singolare di dimensione $0$ è un punto di $U$. Una **catena di cubi** è una somma formale $m_1 c_1 + \dots + m_r c_r$ di $k$-cubi singolari con coefficienti interi.
:::

::: lean def:singular-cube
:::

L'aggettivo «singolare» indica che $c$ può non essere iniettiva: l'immagine può essere una curva oppure un punto. Una curva su $[0, 1]$ è un 1-cubo singolare e un pezzo di superficie sul quadrato unitario è un 2-cubo singolare. L'applicazione identità $I^k$ di $[0, 1]^k$ è un $k$-cubo singolare in $\mathbb{R}^k$.

::: definition def:integral-form-cube (Integrale di una forma su un cubo)
Sia $k \ge 1$, sia $\omega$ una $k$-forma continua su $U$ e sia $c$ un $k$-cubo singolare in $U$. Il pullback $c^{*} \omega$ è una forma di grado $k$ su $[0, 1]^k$ e l'integrale di $\omega$ su $c$ è
$$ \int_c \omega = \int_{[0, 1]^k} c^{*} \omega , $$ {#eq:df-integral-cube}
con il secondo membro come nell'@eq:df-integral-top. Per un 0-cubo singolare, un punto $\mathbf{p}$, e una funzione $f$, l'integrale è $f(\mathbf{p})$. Su una catena, $\int_{m_1 c_1 + \dots + m_r c_r} \omega = m_1 \int_{c_1} \omega + \dots + m_r \int_{c_r} \omega$.
:::

::: lean def:integral-form-cube
:::

Per $k = 1$ questo è l'integrale di linea dell'@eq:df-line-integral lungo la curva $c$. Per $k = 2$ in $\mathbb{R}^3$, sia $\omega$ la forma di flusso di $\mathbf{F}$. Per l'@eq:df-pullback-value e l'@eq:df-two-form-flux, $c^{*} \omega = \mathbf{F}(c) \cdot (c_u \times c_v) \, du \wedge dv$. Quindi $\int_c \omega$ è il flusso di $\mathbf{F}$ attraverso il pezzo di superficie $c$ con normale $c_u \times c_v$, come nella @def:flux-integral.

## Il bordo

Il bordo di un cubo è una catena di cubi di una dimensione inferiore. Per $1 \le i \le k$ e $\alpha \in \{0, 1\}$, la faccia $(i, \alpha)$ di $c$ è il $(k - 1)$-cubo singolare
$$ c_{(i, \alpha)}(t_1, \dots, t_{k-1}) = c(t_1, \dots, t_{i-1}, \alpha, t_i, \dots, t_{k-1}) , $$ {#eq:df-face}
dove mettiamo $\alpha$ al posto $i$. Il bordo di $c$ è la catena
$$ \partial c = \sum_{i=1}^{k} \sum_{\alpha = 0, 1} (-1)^{i + \alpha} \, c_{(i, \alpha)} . $$ {#eq:df-cube-boundary}
Per un 1-cubo, $\partial c = c(1) - c(0)$, il punto finale meno il punto iniziale. Per il quadrato $I^2$ le quattro facce con i loro segni sono i quattro lati, percorsi in senso antiorario (@fig:df-cube-boundary).

::: figure fig:df-cube-boundary {fig=n2-cube-boundary width=0.6}
Il quadrato unitario $I^2$ e le sue quattro facce. La faccia $(i, \alpha)$ fissa la coordinata $t_i$ ad $\alpha$, va nella direzione dell'altra coordinata e porta il segno $(-1)^{i + \alpha}$. Con i segni, il lato inferiore e quello destro sono percorsi in avanti e quello superiore e quello sinistro sono percorsi all'indietro, quindi il bordo è percorso in senso antiorario.
:::

## Il teorema

::: theorem thm:stokes-cube (Teorema di Stokes per i cubi) {lean="none: the statement uses the boundary of a singular cube, which this library has not defined yet"}
Sia $k \ge 1$, sia $\omega$ una $(k - 1)$-forma di classe $C^1$ su $U$ e sia $c$ un $k$-cubo singolare in $U$. Allora
$$ \int_c d\omega = \int_{\partial c} \omega . $$ {#eq:df-stokes-cube}
:::

::: proof
Cominciamo da $c = I^k$, il cubo identità in $\mathbb{R}^k$. Una $(k-1)$-forma su $\mathbb{R}^k$ è una somma di termini $f \, dx_1 \wedge \dots \wedge \widehat{dx_i} \wedge \dots \wedge dx_k$, dove il cappello indica che il fattore $dx_i$ è omesso. Entrambi i membri dell'@eq:df-stokes-cube sono lineari in $\omega$, quindi possiamo prendere $\omega$ uguale a uno di questi termini. In $d\omega = \sum_j f_{x_j} \, dx_j \wedge dx_1 \wedge \dots \wedge \widehat{dx_i} \wedge \dots \wedge dx_k$ sopravvive solo $j = i$, e spostare $dx_i$ nella posizione $i$ fa passare $i - 1$ fattori. Per il teorema di Fubini (@thm:fubini-box), integrando prima in $x_i$, e per il teorema fondamentale del calcolo (@thm:ftc-second), si ottiene
$$ \int_{I^k} d\omega = (-1)^{i-1} \int_{[0, 1]^k} f_{x_i} = (-1)^{i-1} \int_{[0, 1]^{k-1}} \big( f(\dots, 1, \dots) - f(\dots, 0, \dots) \big) , $$
dove $f(\dots, \alpha, \dots)$ ha $\alpha$ nella posizione $i$ e $t_1, \dots, t_{k-1}$ nelle altre posizioni. Passiamo al bordo. Sulla faccia $(j, \alpha)$ la coordinata $x_j$ è la costante $\alpha$, quindi il pullback di $dx_j$ è 0. Per $j \ne i$ la forma $\omega$ contiene $dx_j$, e il suo pullback sulla faccia è 0. Per $j = i$ la faccia manda $x_1, \dots, \widehat{x_i}, \dots, x_k$ in $t_1, \dots, t_{k-1}$, e il pullback di $\omega$ è $f(\dots, \alpha, \dots) \, dt_1 \wedge \dots \wedge dt_{k-1}$. Con i segni $(-1)^{i+1}$ per $\alpha = 1$ e $(-1)^i$ per $\alpha = 0$,
$$ \int_{\partial I^k} \omega = (-1)^{i+1} \int_{[0, 1]^{k-1}} f(\dots, 1, \dots) + (-1)^{i} \int_{[0, 1]^{k-1}} f(\dots, 0, \dots) , $$
che è lo stesso numero.

Ora sia $c$ un $k$-cubo singolare. Per il @thm:pullback-commutes-d e per il primo passo,
$$ \int_c d\omega = \int_{I^k} c^{*}(d\omega) = \int_{I^k} d(c^{*} \omega) = \int_{\partial I^k} c^{*} \omega . $$
La faccia $(i, \alpha)$ di $c$ è $c \circ I^k_{(i, \alpha)}$, quindi $\int_{I^k_{(i, \alpha)}} c^{*} \omega = \int_{[0, 1]^{k-1}} (c \circ I^k_{(i, \alpha)})^{*} \omega = \int_{c_{(i, \alpha)}} \omega$. Sommando sulle facce con i loro segni si ottiene $\int_{\partial c} \omega$.
:::

## Di nuovo i quattro teoremi

Il teorema contiene i quattro teoremi dell'@eq:df-four-theorems per i cubi, come nella @fig:df-stokes-unified.

- Per $k = 1$, una 0-forma $f$ e una curva $c$, il teorema è $\int_c df = f(c(1)) - f(c(0))$, il teorema del gradiente.
- Per $k = 2$ in $\mathbb{R}^2$ e $\omega = P \, dx + Q \, dy$, si ha $d\omega = (Q_x - P_y) \, dx \wedge dy$. Se $c$ è un diffeomorfismo su $D = c([0, 1]^2)$ con $\det Dc > 0$, allora l'@eq:df-cov-forms trasforma il primo membro in $\iint_D (Q_x - P_y) \, dA$, e il secondo membro è l'integrale di linea lungo $\partial D$, in senso antiorario. Questo è il teorema di Green per $D$.
- Per $k = 2$ in $\mathbb{R}^3$ e la forma di lavoro $\omega$ di $\mathbf{F}$, $d\omega$ è la forma di flusso di $\operatorname{curl} \mathbf{F}$, e il teorema è il teorema di Stokes per il pezzo di superficie $c$ sul quadrato unitario (@thm:stokes-patch).
- Per $k = 3$, la scatola $c(\mathbf{t}) = (a_1 + (b_1 - a_1) t_1, \ a_2 + (b_2 - a_2) t_2, \ a_3 + (b_3 - a_3) t_3)$ e la forma di flusso $\omega$ di $\mathbf{F}$, $d\omega = \operatorname{div} \mathbf{F} \, dx \wedge dy \wedge dz$. La faccia $(1, 0)$ sta nel piano $x = a_1$, la sua normale $c_{t_2} \times c_{t_3}$ punta nel verso di $+\mathbf{e}_1$ e il suo segno è $-1$. Quindi la faccia conta con la normale esterna $-\mathbf{e}_1$, e lo stesso vale per le altre cinque facce. Questo è il teorema di Gauss per la scatola (@thm:gauss-box).

::: check chk:df-stokes-cube
1. Verifica il @thm:stokes-cube per $c = I^2$ e $\omega = x \, dy$: calcola entrambi i membri.
2. Quante facce ha un 3-cubo singolare? Scrivi i segni delle facce $(1, 0)$, $(2, 1)$ e $(3, 1)$.
:::
