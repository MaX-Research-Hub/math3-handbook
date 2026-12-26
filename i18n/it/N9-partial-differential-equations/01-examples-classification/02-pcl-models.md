---
title: Le equazioni modello
source: content/N9-partial-differential-equations/01-examples-classification/02-pcl-models.md
source_hash: "58ef610b"
translator: agent
reviewed_by: ""
---

Quattro equazioni stanno al centro di questo libro. Ognuna viene da una legge di bilancio e da una legge per il flusso.

## La legge di bilancio

Una grandezza è distribuita in un aperto $U \subseteq \mathbb{R}^3$ con densità $u(x, t)$, cioè quantità per unità di volume. Il flusso $\mathbf{F}(x, t)$ è un campo vettoriale: nell'unità di tempo la quantità $\mathbf{F} \cdot \nu$ attraversa un'unità di area con versore normale $\nu$. Una sorgente produce la quantità $f(x, t)$ per unità di volume e di tempo. La legge di bilancio vale per ogni parallelepipedo chiuso $Q \subseteq U$. La quantità in $Q$ varia solo per il flusso attraverso $\partial Q$ e per la sorgente:
$$ \frac{d}{dt} \int_Q u \, dx = - \int_{\partial Q} \mathbf{F} \cdot \nu \, dS + \int_Q f \, dx . $$ {#eq:pcl-balance}
Qui $\nu$ è la normale esterna, quindi $\mathbf{F} \cdot \nu > 0$ indica una perdita (@fig:pcl-balance).

::: figure fig:pcl-balance {fig=n9-pcl-balance width=0.7}
Il bilancio in un parallelepipedo da $x$ a $x + h$, per un flusso $F$ lungo l'asse $x$. $F(x)$ entra a sinistra, $F(x + h)$ esce a destra, e la sorgente aggiunge $f$.
:::

::: proposition prop:pcl-balance (La forma differenziale di una legge di bilancio) {lean="none: Mathlib has the divergence theorem only for boxes in Fin n to R, not for a vector field F(x, t) with a time derivative under the integral over all boxes"}
Sia $J$ un intervallo aperto. Siano $u$ e $u_t$ continue su $U \times J$, sia $f$ continua e sia $\mathbf{F}(\cdot, t)$ di classe $C^1$ su $U$ con $\operatorname{div} \mathbf{F}$ continua su $U \times J$. Allora l'@eq:pcl-balance vale per tutti i parallelepipedi chiusi $Q \subseteq U$ e per ogni $t \in J$ se e solo se
$$ u_t + \operatorname{div} \mathbf{F} = f \qquad \text{su } U \times J . $$ {#eq:pcl-balance-pde}
:::

::: proof
Fissa un parallelepipedo $Q$ e un $t \in J$. Sull'insieme compatto $Q \times [t - \eta, t + \eta] \subseteq U \times J$ la funzione $u_t$ è uniformemente continua. Per il teorema del valor medio i quozienti incrementali di $u$ rispetto a $t$ tendono a $u_t$ uniformemente su $Q$. Quindi $\frac{d}{dt} \int_Q u \, dx = \int_Q u_t \, dx$. Per il @thm:gauss-general, $\int_{\partial Q} \mathbf{F} \cdot \nu \, dS = \int_Q \operatorname{div} \mathbf{F} \, dx$. Quindi l'@eq:pcl-balance equivale a $\int_Q (u_t + \operatorname{div} \mathbf{F} - f) \, dx = 0$. Se vale l'@eq:pcl-balance-pde, questa uguaglianza è vera. Viceversa, la funzione integranda è continua e il suo integrale è $0$ su ogni parallelepipedo, quindi è $0$ per il @lem:sg-zero-integral.
:::

La dimostrazione vale in ogni dimensione $n$, e il Capitolo 3 enuncia il teorema della divergenza in $\mathbb{R}^n$. Per $n = 1$ usa solo $\int_a^b F_x \, dx = F(b) - F(a)$. Con $f = 0$ l'@eq:pcl-balance-pde è l'[[continuity-equation|equazione di continuità]]. Una seconda legge deve dare il flusso.

## Quattro leggi per il flusso

Trasporto. Un fluido porta la grandezza con velocità costante $b \in \mathbb{R}^n$. Allora $\mathbf{F} = u b$ e
$$ u_t + b \cdot \nabla u = 0 . $$ {#eq:pcl-transport}
Per $g \in C^1(\mathbb{R}^n)$ la funzione $u(x, t) = g(x - bt)$ la risolve, per la regola della catena. Il profilo si sposta e non cambia.

Calore. Sia $T(x, t)$ una temperatura. Il calore per unità di volume è $\kappa T$, con una costante $\kappa > 0$ del materiale. La legge di Fourier dice che il calore va dal caldo al freddo in proporzione alla pendenza della temperatura: $\mathbf{F} = -\lambda \nabla T$, con $\lambda > 0$ costante [@fourier1822]. Poiché $\operatorname{div} \nabla T = \Delta T$, la legge di bilancio dà $\kappa T_t = \lambda \Delta T$. Con $k = \lambda/\kappa$ e $u = T$ questa è l'[[heat-equation|equazione del calore]]
$$ u_t = k \, \Delta u . $$ {#eq:pcl-heat}

Onde. Una corda ha massa $\rho$ per unità di lunghezza e tensione $\tau$, entrambe costanti, e $u(x, t)$ è il suo piccolo spostamento. La grandezza del bilancio è la quantità di moto, con densità $\rho u_t$. La parte della corda a destra di $x$ tira la parte a sinistra con la forza verticale $\tau u_x(x, t)$, purché la pendenza sia piccola. Quindi il flusso di quantità di moto verso destra è $-\tau u_x$, e la legge di bilancio dà $\rho u_{tt} = \tau u_{xx}$. Con $c = \sqrt{\tau/\rho}$ ottieni $u_{tt} = c^2 u_{xx}$. Una membrana ha flusso $-\tau \nabla u$, e in $n$ variabili l'[[wave-equation|equazione delle onde]] è
$$ u_{tt} = c^2 \Delta u . $$ {#eq:pcl-wave}

Equilibrio. Una temperatura che non varia nel tempo soddisfa l'equazione di Laplace
$$ \Delta u = 0 , $$ {#eq:pcl-laplace}
e le sue soluzioni sono le [[harmonic-function|funzioni armoniche]]. Con una sorgente $f$ che non varia nel tempo l'equazione è $-\Delta u = f$, l'equazione di Poisson, per $k = 1$.

Queste parole della fisica suggeriscono le equazioni. Nessuna dimostrazione di questo libro le usa.

::: example ex:pcl-models-check (Soluzioni delle equazioni modello)
Nel piano, $x^2 - y^2$ e $e^x \cos y$ sono armoniche: le derivate seconde sono rispettivamente $2$ e $-2$, e $e^x \cos y$ e $-e^x \cos y$. Per ogni $a \in \mathbb{R}$ la funzione $e^{-k a^2 t} \sin ax$ risolve $u_t = k u_{xx}$, poiché entrambi i membri valgono $-k a^2 u$. La funzione $\sin(ax) \cos(act)$ risolve $u_{tt} = c^2 u_{xx}$, poiché entrambi i membri valgono $-a^2 c^2 u$. Quindi un seno tende a $0$ nell'equazione del calore, più in fretta se $|a|$ è più grande, e oscilla per sempre nell'equazione delle onde.
:::

## Una mappa delle equazioni

Altri tre nomi ricorrono spesso. L'equazione di Burgers $u_t + u u_x = 0$ è un'equazione di trasporto la cui velocità è l'incognita stessa, e il Capitolo 10 mostra che le sue soluzioni possono formare salti. L'equazione della piastra $u_{tt} + \Delta^2 u = 0$, con $\Delta^2 u = \Delta(\Delta u)$, ha ordine $4$. L'equazione di Schrödinger $i u_t + \Delta u = 0$ ha soluzioni complesse, con $|u|^2$ densità di probabilità. La @fig:pcl-map raccoglie le equazioni.

::: figure fig:pcl-map {fig=n9-pcl-map width=0.95}
Le equazioni di questa sezione. Le righe danno l'ordine e le colonne il tipo, come nella Sezione 1.3. I tre tipi riguardano equazioni reali del secondo ordine, quindi l'ultima colonna contiene le altre.
:::

::: check chk:pcl-models
1. Un fiume trasporta un sale con velocità $b$, e il sale si diffonde anche con flusso $-k \nabla u$. Quale equazione soddisfa la densità $u$?
2. Per quali numeri $a$ e $b$ la funzione $e^{at} \sin bx$ risolve $u_t = 3 u_{xx}$?
3. Nella legge di bilancio, perché il termine con $\mathbf{F} \cdot \nu$ ha segno meno?
:::
