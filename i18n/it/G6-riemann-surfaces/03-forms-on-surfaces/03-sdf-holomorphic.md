---
title: Differenziali olomorfi e meromorfi
source: content/G6-riemann-surfaces/03-forms-on-surfaces/03-sdf-holomorphic.md
source_hash: "c71f0731"
translator: agent
reviewed_by: ""
---

Questa sezione definisce i differenziali della Sezione 3.1 e i loro ordini in generale. Poi scrive $g$ differenziali linearmente indipendenti senza poli su una superficie iperellittica di genere $g$ e su una curva piana liscia.

## Definizioni

::: definition def:sdf-holomorphic-differential (Differenziale olomorfo)
Un **differenziale olomorfo** su una superficie di Riemann $X$ è una forma $\omega$ di tipo $(1, 0)$ che è $f(z) \, dz$ con $f$ olomorfa in ogni carta $z$. Lo spazio vettoriale complesso dei differenziali olomorfi su $X$ si scrive $\Omega(X)$.
:::

::: lean def:sdf-holomorphic-differential
:::

Per l'@eq:sdf-chart-change, se $\omega = f \, dz = g \, dw$, allora $f = g \, w'$ con $w'$ olomorfa. Perciò basta controllare le carte di un solo atlante. Se $\omega$ è olomorfo e $h$ è una funzione olomorfa, allora $h \omega$ è un differenziale olomorfo, e lo è anche $dh$ per la @prop:sdf-holomorphic-dbar.

::: definition def:sdf-meromorphic-differential (Differenziale meromorfo)
Un **differenziale meromorfo** su $X$ è un differenziale olomorfo $\omega$ su $X \setminus P$, dove $P \subset X$ è un insieme privo di punti di accumulazione in $X$, con questa proprietà. In una carta $z$ in ogni $p \in P$ il coefficiente $f$ di $\omega = f \, dz$ ha un polo in $p$. I punti di $P$ sono i poli di $\omega$.
:::

::: lean def:sdf-meromorphic-differential
:::

::: definition def:sdf-order (Ordine di un differenziale)
Sia $\omega$ un differenziale meromorfo non nullo, e sia $\omega = f \, dz$ in una carta $z$ in $p$. L'ordine $\operatorname{ord}_p \omega$ è l'ordine in $p$ della funzione meromorfa $f$ (@eq:rsurf-order). Il punto $p$ è uno zero di ordine $k$ se $\operatorname{ord}_p \omega = k > 0$, e un polo di ordine $k$ se $\operatorname{ord}_p \omega = -k < 0$.
:::

::: lean def:sdf-order
:::

In un'altra carta $g = f / w'$, e $w'$ è olomorfa e non nulla in $p$. Perciò l'ordine non dipende dalla carta. L'ordine è finito: se $f$ fosse nulla vicino a $p$, l'insieme dei punti vicino ai quali $\omega$ è nullo sarebbe aperto e non vuoto. Per la @prop:rsurf-identity sarebbe anche chiuso nelle carte, e $\omega$ sarebbe nullo sulla superficie connessa $X$. Allo stesso modo, gli zeri di $\omega$ non hanno punti di accumulazione. Perciò, se $X$ è compatta, ci sono solo un numero finito di zeri e poli.

::: proposition prop:sdf-quotient (Quoziente di due differenziali) {lean="none: the proof that the quotient of two differentials does not depend on the chart and is meromorphic on the whole surface is long and is not in Mathlib"}
Siano $\omega$ ed $\eta$ differenziali meromorfi su $X$ con $\eta \neq 0$. Esiste una sola funzione meromorfa $\varphi$ su $X$ tale che $\omega = \varphi \, \eta$. Se $\omega \neq 0$, allora $\operatorname{ord}_p \omega = \operatorname{ord}_p \varphi + \operatorname{ord}_p \eta$ in ogni punto.
:::

::: proof
In una carta $\omega = f \, dz$ ed $\eta = h \, dz$, e $\varphi = f/h$ è meromorfa. In un'altra carta sia $f$ che $h$ vengono divisi per la stessa funzione $w'$, quindi il quoziente è lo stesso. Le funzioni si incollano in $\varphi$ su $X$. La regola per gli ordini è la regola dei quozienti tra funzioni.
:::

Perciò un differenziale meromorfo non nullo $\eta$ li dà tutti, come prodotti $\varphi \eta$. Su $\mathbb{P}^1$ sono le forme $R(z) \, dz$ con $R$ funzione razionale, per la @prop:rsurf-sphere-functions. Su $\mathbb{C}/\Lambda$ sono le forme $f \, dz$ con $f$ funzione ellittica.

## Il differenziale di una funzione meromorfa

Sia $f$ una funzione meromorfa non costante su $X$. Allora $df$ è un differenziale meromorfo. In una carta $z$ centrata in $p$ scrivi $f = c + a z^k + \cdots$ con $a \neq 0$ e $k \geq 1$ se $f(p) = c$ è finito, e $f = a z^{-n} + \cdots$ se $p$ è un polo di ordine $n$. Derivando si ottiene
$$ \operatorname{ord}_p (df) = \begin{cases} k - 1 & \text{se } f(p) \text{ è finito e } f \text{ ha molteplicità } k \text{ in } p , \\ - n - 1 & \text{se } p \text{ è un polo di ordine } n . \end{cases} $$ {#eq:sdf-order-df}
Perciò $df$ non ha poli semplici. Il quoziente $df/f$ ha solo poli semplici, negli zeri e nei poli di $f$: se $m = \operatorname{ord}_p f \neq 0$, allora $f = z^m h$ con $h(p) \neq 0$, e $df/f = m \, dz/z + dh/h$.

## Superfici iperellittiche

Sia $h$ un polinomio a radici distinte, di grado $2g + 1$ oppure $2g + 2$ con $g \geq 1$. Sia $X$ la superficie compatta $y^2 = h(x)$, incollata come nella Sezione 2.4 dalle due curve affini
$$ y^2 = h(x) , \qquad v^2 = k(u) = u^{2g + 2} \, h(1/u) , \qquad u = \frac{1}{x} , \quad v = \frac{y}{x^{g + 1}} . $$ {#eq:sdf-hyperelliptic-charts}
Anche il polinomio $k$ ha radici distinte, e $X$ ha genere $g$ (@prop:brc-hyperelliptic-genus).

::: proposition prop:sdf-hyperelliptic-differentials (Differenziali su $y^2 = h(x)$) {lean="none: the proof needs the charts of y² = h(x) and the genus, which Mathlib does not have"}
I differenziali
$$ \frac{dx}{y} , \quad \frac{x \, dx}{y} , \quad \dots , \quad \frac{x^{g - 1} \, dx}{y} $$ {#eq:sdf-hyperelliptic-differentials}
su $X$ sono olomorfi e linearmente indipendenti. Per $j \geq g$ il differenziale $x^j \, dx/y$ ha un polo sopra $x = \infty$.
:::

::: proof
Considera prima la curva affine $y^2 = h(x)$. Dove $y \neq 0$, $x$ è una carta e $dx/y$ è olomorfo senza zeri. Dove $y = 0$, $y$ è una carta e $h'(x) \neq 0$, e $2 y \, dy = h'(x) \, dx$ dà $dx/y = 2 \, dy/h'(x)$, di nuovo olomorfo senza zeri. Quindi $x^j \, dx/y$ è olomorfo su questa curva per ogni $j \geq 0$. Lo stesso ragionamento su $v^2 = k(u)$ mostra che lì $du/v$ è olomorfo senza zeri. Ora $dx = - du/u^2$ e $y = v/u^{g + 1}$, quindi
$$ \frac{x^j \, dx}{y} = - u^{-j} \, \frac{du}{u^2} \, \frac{u^{g + 1}}{v} = - u^{g - 1 - j} \, \frac{du}{v} . $$ {#eq:sdf-hyperelliptic-infinity}
Per $0 \leq j \leq g - 1$ questo non ha poli nei punti con $u = 0$. Per $j \geq g$ ha un polo lì. Se $\sum c_j x^j \, dx/y = 0$, allora il polinomio $\sum c_j x^j$ si annulla in infiniti punti, quindi tutti i $c_j$ sono $0$.
:::

## Curve piane lisce

Sia $C \subset \mathbb{P}^2$ una curva proiettiva piana liscia di grado $d$, data da $F(X, Y, Z)$, e sia $f(x, y) = F(x, y, 1)$ la sua parte affine. Per la @prop:brc-plane-curve-genus, $C$ è connessa, quindi è una superficie di Riemann compatta, e il suo genere è $(d - 1)(d - 2)/2$. Sulla parte affine vale $f_x \, dx + f_y \, dy = 0$, poiché lì $f = 0$. Perciò
$$ \frac{dx}{f_y} = - \frac{dy}{f_x} $$ {#eq:sdf-plane-form}
dove nessuno dei due denominatori è nullo. Per un polinomio $P(x, y)$ sia $\omega_P$ il differenziale sulla parte affine che è $P \, dx/f_y$ dove $f_y \neq 0$ e $- P \, dy/f_x$ dove $f_x \neq 0$. Poiché $C$ è liscia, questi due insiemi coprono la parte affine. Né $f_x$ né $f_y$ è nullo su tutta $C$ quando $d \geq 2$. Per esempio, se fosse $f_y = 0$, allora il polinomio irriducibile $F$ dividerebbe $F_Y$, che ha grado minore, quindi $F_Y = 0$. Allora $F$ sarebbe un polinomio in $X$ e $Z$, e $(0 : 1 : 0)$ sarebbe un punto singolare di $C$.

::: theorem thm:sdf-plane-curve-differentials (Differenziali su una curva piana liscia) {lean="none: the proof needs the complex manifold structure on a smooth plane curve, which Mathlib does not have"}
Sia $C$ una curva proiettiva piana liscia di grado $d \geq 3$. Per ogni polinomio $P(x, y)$ di grado al più $d - 3$, $\omega_P$ si estende a un differenziale olomorfo su $C$. Se $P \neq 0$, allora $\omega_P \neq 0$. Perciò gli $\omega_P$ formano uno spazio vettoriale di dimensione $(d - 1)(d - 2)/2$ in $\Omega(C)$.
:::

::: proof
*La parte affine.* Dove $f_y \neq 0$, $x$ è una carta per il @thm:rsurf-affine-curve, e $\omega_P = P \, dx/f_y$ è olomorfo. Dove $f_x \neq 0$, $y$ è una carta, e $- P \, dy/f_x$ è olomorfo.

*I punti all'infinito.* Un punto di questo tipo ha $Z = 0$, e $X \neq 0$ oppure $Y \neq 0$. Scambiando $x$ e $y$, $\omega_P$ viene sostituito da $- \omega_P$ per i polinomi scambiati, quindi supponi $X \neq 0$. Usa le coordinate $s = Y/X$ e $t = Z/X$, in cui $C$ è $G(s, t) = F(1, s, t) = 0$ e $x = 1/t$, $y = s/t$. Poiché $F$ è omogeneo di grado $d$ e $F_Y$ di grado $d - 1$,
$$ G_s(s, t) = F_Y(1, s, t) = t^{d - 1} f_y(1/t, s/t) . $$
Poiché $\deg P \leq d - 3$, il polinomio $Q(s, t) = t^{d - 3} P(1/t, s/t)$ è un polinomio. Con $dx = - dt/t^2$,
$$ \omega_P = \frac{P \, dx}{f_y} = - \frac{t^{3 - d} \, Q}{t^{1 - d} \, G_s} \, \frac{dt}{t^2} = - \frac{Q \, dt}{G_s} . $$ {#eq:sdf-plane-infinity}
Questa formula vale dove $t \neq 0$ e $G_s \neq 0$. Dove $t \neq 0$ e $G_t \neq 0$, da $G_s \, ds + G_t \, dt = 0$ diventa $Q \, ds/G_t$. Per il primo passo, applicato a $G$ e a $Q$, le ultime due espressioni definiscono un differenziale olomorfo sulla parte $X \neq 0$ di $C$, punti con $t = 0$ inclusi. Coincide con $\omega_P$ dove $t \neq 0$ e $f_y \neq 0$, quindi per la @prop:rsurf-identity ovunque $t \neq 0$.

*Indipendenza.* Supponi $\omega_P = 0$. Vicino a un punto della parte affine, una tra $dx/f_y$ e $- dy/f_x$ è un differenziale senza zeri, quindi $P = 0$ in ogni punto della parte affine, che è un insieme infinito. Il polinomio $f$ è irriducibile, poiché $F$ è irriducibile (@exr:rsurf-irreducible) e non è un multiplo di $Z$. Se $P \neq 0$, allora $f$ non divide $P$, perché $\deg P < d$. Allora $f$ e $P$ hanno solo un numero finito di zeri comuni: contraddizione. I polinomi di grado al più $d - 3$ hanno come base i monomi $x^a y^b$ con $a + b \leq d - 3$, e ce ne sono $\binom{d - 1}{2}$.
:::

::: example ex:sdf-klein-fermat (La quartica di Klein e le curve di Fermat)
Per la quartica di Klein $f = x^3 y + y^3 + x$, si ha $d = 4$ e $f_y = x^3 + 3 y^2$. I tre differenziali $dx/f_y$, $x \, dx/f_y$ e $y \, dx/f_y$ sono olomorfi e linearmente indipendenti, e il genere è $3$. Sulla curva di Fermat $x^d + y^d = 1$, $f_y = d \, y^{d - 1}$. Perciò le forme $x^a y^b \, dx/y^{d - 1}$ con $a + b \leq d - 3$ sono olomorfe. Per $d = 3$ questa è l'unica forma $dx/y^2$.
:::

In tutte e due le famiglie il numero trovato è il genere $g$. Per l'@exr:sdf-upper-bound $\dim \Omega(X) \leq g$, quindi l'@eq:sdf-hyperelliptic-differentials è una base di $\Omega(X)$, e gli $\omega_P$ formano tutto $\Omega(C)$. Il Capitolo 4 dimostra che $\dim \Omega(X) = g$ per ogni superficie compatta $X$ di genere $g$.

::: check chk:sdf-holomorphic
1. Trova gli ordini di $z^2 \, dz/(z - 1)$ in ogni punto di $\mathbb{P}^1$.
2. Scrivi una base dello spazio @eq:sdf-hyperelliptic-differentials per $y^2 = x^8 - 1$, e trova gli zeri di $dx/y$.
3. Sulla curva di Fermat di grado $4$, scrivi le tre forme del @thm:sdf-plane-curve-differentials.
:::
