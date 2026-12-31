---
title: Differenziali armoniche
source: content/G6-riemann-surfaces/04-hodge-decomposition/02-hodg-harmonic.md
source_hash: "92cc1797"
translator: agent
reviewed_by: ""
---

Una funzione armonica su una superficie compatta è costante, come mostra questa sezione. Quindi su una superficie compatta gli oggetti giusti non sono le funzioni armoniche, ma le forme che sono localmente $du$ con $u$ armonica. Tutte le forme in questo capitolo sono lisce e a coefficienti complessi, salvo che si dica altrimenti.

## La definizione

::: definition def:hodg-harmonic-differential (Differenziale armonico) {lean="none: Mathlib has no differential forms on a manifold, and no exterior derivative or star operator on them"}
Sia $X$ una superficie di Riemann. Un **differenziale armonico** su $X$ è una $1$-forma liscia $\omega$ su $X$ tale che

$$ d\omega = 0 \qquad \text{e} \qquad d \star \omega = 0 . $$ {#eq:hodg-harmonic}
:::

In una carta sia $\omega = P \, dx + Q \, dy$, così che $\star \omega = - Q \, dx + P \, dy$. Allora $d\omega = (Q_x - P_y) \, dx \wedge dy$ e $d \star \omega = (P_x + Q_y) \, dx \wedge dy$. Quindi $\omega$ è armonica esattamente quando

$$ P_y = Q_x \qquad \text{e} \qquad P_x = - Q_y . $$ {#eq:hodg-harmonic-chart}

Queste sono le equazioni di Cauchy-Riemann per $P - iQ$ quando $P$ e $Q$ sono reali. Un differenziale armonico soddisfa anche $P_{xx} + P_{yy} = - Q_{yx} + Q_{xy} = 0$, e nello stesso modo $Q$ è armonica.

::: proposition prop:hodg-harmonic-local (Forma locale) {lean="none: the statement uses harmonic differentials on a surface, which Mathlib does not have"}
Una $1$-forma liscia $\omega$ su $X$ è armonica se e solo se ogni punto di $X$ ha un intorno $U$ e una funzione armonica complessa $u$ su $U$ tale che $\omega = du$ su $U$.
:::

::: proof
Per una funzione liscia $u$ in una carta, $d \star du = (u_{xx} + u_{yy}) \, dx \wedge dy$. Se $\omega = du$ con $u$ armonica, allora $d\omega = 0$ e $d \star \omega = 0$. Viceversa sia $\omega$ armonica. Su un disco di carta la forma chiusa $\omega$ è $du$ per una funzione liscia $u$, per il lemma di Poincaré (@thm:drc-poincare-lemma) applicato alla sua parte reale e alla sua parte immaginaria. Allora $0 = d \star du$ dice che $u$ è armonica.
:::

Vicino a ogni punto una funzione armonica reale $u$ è la parte reale di una funzione olomorfa (@thm:harm-conjugate-exists). Questo vale solo localmente. Su $\mathbb{C} \setminus \{ 0 \}$ la funzione $\log |z|$ è armonica, ma non è la parte reale di una funzione olomorfa lì.

::: lemma lem:hodg-harmonic-constant (Funzioni armoniche su una superficie compatta)
Una funzione armonica su una superficie di Riemann compatta è costante.
:::

::: proof
Le parti reale e immaginaria sono armoniche, quindi sia $u$ reale. Poiché $X$ è compatta, $u$ raggiunge il suo massimo $M$. L'insieme $\{ u = M \}$ è chiuso e non vuoto. È anche aperto: se $u(p) = M$, allora il principio del massimo (@thm:harm-maximum) in un disco di carta in $p$ mostra che $u = M$ su quel disco. Poiché $X$ è connessa, $u = M$ su $X$.
:::

::: lean lem:hodg-harmonic-constant
:::

Quindi su una superficie compatta un differenziale armonico che è $df$ per una funzione globale $f$ è $0$. I differenziali armonici di una superficie compatta sono determinati dai loro periodi, non con funzioni.

## Parti olomorfa e antiolomorfa

Per la @prop:sdf-star-conformal, $\star$ moltiplica le forme di tipo $(1, 0)$ per $-i$ e le forme di tipo $(0, 1)$ per $i$. Quindi le due parti di una $1$-forma $\omega$ sono

$$ \omega^{1, 0} = \tfrac{1}{2} (\omega + i \star \omega) , \qquad \omega^{0, 1} = \tfrac{1}{2} (\omega - i \star \omega) . $$ {#eq:hodg-parts-star}

::: proposition prop:hodg-harmonic-split (Armonico è olomorfo più antiolomorfo) {lean="none: the statement uses harmonic differentials and the star operator on a surface, which Mathlib does not have"}
Una $1$-forma liscia $\omega$ su $X$ è armonica se e solo se $\omega = \alpha + \bar\beta$ con $\alpha, \beta \in \Omega(X)$. Le forme $\alpha$ e $\beta$ sono uniche. Se $\omega$ è armonica, allora anche $\star \omega$ e $\bar\omega$ lo sono.
:::

::: proof
Sia $\omega$ armonica. Per l'@eq:hodg-parts-star la forma $\omega^{1, 0}$ è chiusa, quindi $\alpha = \omega^{1, 0}$ appartiene a $\Omega(X)$ per il @thm:sdf-closed. Nello stesso modo $\omega^{0, 1}$ è chiusa, e il suo coniugato $\beta$ è una forma chiusa di tipo $(1, 0)$, quindi $\beta \in \Omega(X)$.

Viceversa, sia $\alpha \in \Omega(X)$. Allora $d\alpha = 0$ per lo stesso teorema e $d \star \alpha = - i \, d\alpha = 0$, quindi $\alpha$ è armonica. Le equazioni @eq:hodg-harmonic sono lineari, e $\star \bar\omega = \overline{\star \omega}$, quindi $\bar\omega$ è armonica quando $\omega$ lo è, e $\alpha + \bar\beta$ è armonica. Poiché $\alpha$ ha tipo $(1, 0)$ e $\bar\beta$ tipo $(0, 1)$, sono le due parti di $\omega$, che sono uniche. Infine, $\star \star \omega = - \omega$ è chiusa quando $\omega$ lo è, quindi $\star \omega$ è armonica.
:::

Per esempio, $\mathbb{P}^1$ non ha differenziali olomorfi tranne $0$ (@prop:sdf-sphere-dz). Quindi non ha differenziali armonici tranne $0$. La superficie $X_{a, b}$ dell'@ex:hodg-l-shape ha come differenziali armonici $dz$ e $d\bar z$, e quindi anche $dx$ e $dy$. Vedremo che ce ne sono altre due dimensioni.

::: proposition prop:hodg-torus (Differenziali armoniche su un toro) {lean="none: Mathlib has no de Rham cohomology and no differential forms on a manifold"}
I differenziali armonici su $X = \mathbb{C}/\Lambda$ sono le forme $a \, dx + b \, dy$ con $a, b \in \mathbb{C}$. Ogni classe in $H^1(X; \mathbb{C})$ ne contiene esattamente una.
:::

::: proof
Le forme $dx$ e $dy$ sono invariate per traslazioni, quindi sono forme su $X$, e sono armoniche. Ogni $\alpha \in \Omega(X)$ è della forma $c \, dz$ con $c \in \mathbb{C}$ per la @prop:sdf-torus-dz. Per la @prop:hodg-harmonic-split i differenziali armonici sono i $c \, dz + c' \, d\bar z$, e queste sono le combinazioni di $dx$ e $dy$ (@fig:hodg-harmonic-torus).

Lo spazio $H^1(X; \mathbb{C})$ ha dimensione $2$ (@prop:drc-torus). La forma $a \, dx + b \, dy$ ha periodo $a \operatorname{Re} \lambda + b \operatorname{Im} \lambda$ lungo il segmento da $0$ a $\lambda \in \Lambda$. Se è $0$ per due $\lambda$ linearmente indipendenti su $\mathbb{R}$, allora $a = b = 0$. Quindi l'applicazione dai differenziali armonici a $H^1(X; \mathbb{C})$ è iniettiva tra spazi di dimensione $2$, ed è biiettiva.
:::

Qui $H^1(X; \mathbb{C})$ è lo spazio delle $1$-forme chiuse complesse modulo le forme $df$ con $f$ complessa. Una forma complessa è chiusa o esatta esattamente quando lo sono le sue parti reale e immaginaria, quindi $\dim_{\mathbb{C}} H^1(X; \mathbb{C}) = \dim_{\mathbb{R}} H^1(X)$.

::: figure fig:hodg-harmonic-torus {fig=g6-hodg-harmonic-torus width=0.92}
Tre forme chiuse sul toro quadrato, disegnate sul quadrato unitario. La freccia in un punto ha componenti $P$ e $Q$ di $P \, dx + Q \, dy$. (a) La forma armonica $dx$. (b) La forma armonica $dy = \star dx$. (c) La forma $dx + df$ con $f = \frac{1}{8} \sin(2 \pi x) \cos(2 \pi y)$. Ha gli stessi periodi di $dx$, e una norma maggiore.
:::

## La forma più corta di una classe

::: example ex:hodg-shortest (Norma minima sul toro quadrato)
Sia $X = \mathbb{C}/(\mathbb{Z} + i \mathbb{Z})$, e sia $f$ una funzione liscia su $X$. Per il teorema di Fubini e la periodicità di $f$, $\langle df, dx \rangle = \int_0^1 \int_0^1 f_x \, dx \, dy = 0$. Quindi

$$ \| dx + df \|^2 = \| dx \|^2 + \| df \|^2 \ge \| dx \|^2 = 1 . $$

Tutte le forme chiuse con i periodi di $dx$ hanno la forma $dx + df$. Quindi $dx$ è la forma più corta nella sua classe. Per la $f$ della @fig:hodg-harmonic-torus, $f_x = \frac{\pi}{4} \cos(2 \pi x) \cos(2 \pi y)$ e $f_y = - \frac{\pi}{4} \sin(2 \pi x) \sin(2 \pi y)$. La media di ogni quadrato è $\frac{\pi^2}{16} \cdot \frac{1}{4}$, quindi $\| df \|^2 = \pi^2/32 \approx 0.31$.
:::

Questo è lo schema per ogni superficie compatta. La forma armonica di una classe è la forma chiusa di norma minima nella classe, cioè il piede della perpendicolare da $0$ all'insieme di tutte le $\omega + df$. Per trovare piedi di perpendicolari serve uno spazio completo.

::: check chk:hodg-harmonic
1. È $x \, dx - y \, dy$ armonica su $\mathbb{C}$? È $x \, dy$? È $y \, dx + x \, dy$?
2. Scrivi $dx$ su $\mathbb{C}$ come $\alpha + \bar\beta$ con differenziali olomorfi $\alpha$ e $\beta$.
3. Su $\mathbb{C} \setminus \{ 0 \}$ sia $\omega = d \log |z|$. Trova $\star \omega$ e la parte olomorfa $\omega^{1, 0}$.
:::
