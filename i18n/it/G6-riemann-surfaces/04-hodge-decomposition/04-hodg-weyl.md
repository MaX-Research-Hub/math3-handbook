---
title: Il lemma di Weyl
source: content/G6-riemann-surfaces/04-hodge-decomposition/04-hodg-weyl.md
source_hash: "6498c334"
translator: agent
reviewed_by: ""
---

Un elemento $\xi$ di $L^2(X)$ non ha valori, ma ha un accoppiamento $\langle \xi, \varphi \rangle$ con ogni $\varphi \in A^1_c(X)$. Se $\varphi$ è una forma a gobba vicino a un punto, l'accoppiamento è una media ponderata di $\xi$ vicino a quel punto. Mostriamo che per $\xi \in \mathcal{H}(X)$ queste medie formano un differenziale armonico, e che questo differenziale è $\xi$.

::: theorem thm:hodg-weyl (Lemma di Weyl) {lean="none: Mathlib has no lemma of Weyl that a weakly harmonic function is smooth"}
Sia $X$ una superficie di Riemann, $U \subseteq X$ aperto e $\xi \in L^2(X)$ con

$$ \langle \xi, df \rangle = 0 \quad \text{e} \quad \langle \xi, \star df \rangle = 0 \qquad \text{per ogni } f \in C^\infty_c(U) . $$ {#eq:hodg-weak}

Allora $\xi$ è un differenziale armonico $\omega$ su $U$. Se $U = X$, allora $\| \omega \| < \infty$ e $\omega = \xi$ in $L^2(X)$.
:::

Questo è il **lemma di Weyl** per i differenziali. Le equazioni @eq:hodg-weak hanno senso senza derivate di $\xi$. Per la @prop:hodg-orthogonal sono la forma debole di $d \star \xi = 0$ e $d \xi = 0$. La conclusione è che $\xi$ è liscio.

## Medie in una carta

Sia $z = x + iy$ una carta in un punto di $U$ che manda un insieme aperto $D \subseteq U$ sul disco $|z| < R$. Scrivi i punti di $D$ come numeri complessi, $w = u + iv$ per il centro di una media, e $dA$ per l'area $dx \, dy$. Sia $\rho \colon \mathbb{C} \to [0, \infty)$ liscia e radiale, cioè una funzione di $|z|$, con $\rho(z) = 0$ per $|z| \ge 1$ e $\int \rho \, dA = 1$. Un multiplo di un gradino liscio in $|z|^2$ è una funzione di questo tipo (@lem:pou-step). Per $\varepsilon > 0$ sia $\rho_\varepsilon(z) = \varepsilon^{-2} \rho(z / \varepsilon)$. È $0$ per $|z| \ge \varepsilon$, e il suo integrale è $1$.

Per $|w| < R - \varepsilon$ la funzione $z \mapsto \rho_\varepsilon(z - w)$ ha supporto compatto in $D$. Poni

$$ P_\varepsilon(w) = \langle \xi, \, \rho_\varepsilon(z - w) \, dx \rangle , \qquad Q_\varepsilon(w) = \langle \xi, \, \rho_\varepsilon(z - w) \, dy \rangle . $$ {#eq:hodg-averages}

Se $\xi$ è una forma liscia $P \, dx + Q \, dy$ su $D$, allora $P_\varepsilon(w) = \int \rho_\varepsilon(z - w) P(z) \, dA(z)$, la media di $P$ su un disco di raggio $\varepsilon$ con il peso $\rho_\varepsilon$. La @fig:hodg-mollify mostra queste medie.

::: figure fig:hodg-mollify {fig=g6-hodg-mollify width=0.95}
Medie con un peso radiale, disegnate lungo una retta. (a) I pesi $\rho_\varepsilon$ per $\varepsilon = 0.5$, $0.7$ e $1$. (b) Le medie di una funzione irregolare (tratteggiata) per $\varepsilon = 0.25$ (blu) e $0.6$ (arancione). Sono lisce, e cambiano con $\varepsilon$. (c) Le medie della funzione armonica $\operatorname{Re}(z^3 - z)$ per i due stessi raggi stanno sulla funzione stessa, per il teorema del valore medio.
:::

Usiamo un fatto sulle norme. Siano $\varphi_n$ e $\varphi$ forme lisce con supporto in un compatto $K \subseteq D$, e siano i coefficienti di $\varphi_n$ convergenti uniformemente a quelli di $\varphi$. Allora $\| \varphi_n - \varphi \|^2$ è al più l'area di $K$ nella carta moltiplicata per $\sup (|a_n - a|^2 + |b_n - b|^2)$, dove $a_n, b_n$ e $a, b$ sono i coefficienti. Quindi $\varphi_n \to \varphi$ in norma, e $\langle \xi, \varphi_n \rangle \to \langle \xi, \varphi \rangle$ per Cauchy-Schwarz. Lo usiamo in due modi.

- *Derivate.* I rapporti incrementali in $u$ e $v$ di $\rho_\varepsilon(z - w)$ convergono alle sue derivate parziali uniformemente in $z$, per la formula di Taylor con derivate seconde limitate. Per $w$ vicino a $w_0$ tutti i supporti stanno in un sottoinsieme compatto di $D$. Quindi $P_\varepsilon$ e $Q_\varepsilon$ si possono derivare dentro l'accoppiamento. Questo si può ripetere, quindi sono lisce. Poiché $\partial_u \rho_\varepsilon(z - w) = - (\partial_x \rho_\varepsilon)(z - w)$, per esempio $\partial_u P_\varepsilon(w) = - \langle \xi, (\partial_x \rho_\varepsilon)(z - w) \, dx \rangle$.
- *Integrali.* Sia $c(w)$ continua con supporto compatto in $|w| < R - \varepsilon$. Le somme di Riemann in $w$ di $\int c(w) \rho_\varepsilon(z - w) \, dA(w)$ convergono uniformemente in $z$. Quindi una funzione reale $c$ si può portare dentro l'accoppiamento: $\int c(w) P_\varepsilon(w) \, dA(w) = \langle \xi, \int c(w) \rho_\varepsilon(z - w) \, dA(w) \, dx \rangle$. Una funzione $c$ complessa esce dal secondo posto come $\bar c$.

## La dimostrazione

::: proof
*Passo 1: $P_\varepsilon$ e $Q_\varepsilon$ sono armoniche.* Fissa $w$ e poni $f(z) = \rho_\varepsilon(z - w)$, una funzione in $C^\infty_c(D)$. Allora $df = f_x \, dx + f_y \, dy$ e $\star df = - f_y \, dx + f_x \, dy$. Per la regola sulle derivate, @eq:hodg-weak diventa
$$ 0 = \langle \xi, df \rangle = - (\partial_u P_\varepsilon + \partial_v Q_\varepsilon)(w) , \qquad 0 = \langle \xi, \star df \rangle = (\partial_v P_\varepsilon - \partial_u Q_\varepsilon)(w) . $$ {#eq:hodg-averaged-equations}
Per l'@eq:hodg-harmonic-chart la forma $P_\varepsilon \, du + Q_\varepsilon \, dv$ è un differenziale armonico su $|w| < R - \varepsilon$. In particolare $P_\varepsilon$ e $Q_\varepsilon$ sono funzioni armoniche.

*Passo 2: non dipendono da $\varepsilon$.* Sia $h$ armonica su $|z| < r$ e $|w| < r - \delta$. In coordinate polari attorno a $w$, il peso $\rho_\delta$ è costante sulle circonferenze, e la media di $h$ su ogni circonferenza è $h(w)$ per il @thm:harm-mean-value. Quindi
$$ \int \rho_\delta(z - w) \, h(z) \, dA(z) = h(w) . $$ {#eq:hodg-reproduce}
Siano $\varepsilon, \delta > 0$ e $|w| < R - \varepsilon - \delta$. Applica questo a $h = P_\varepsilon$ e usa la regola sugli integrali:
$$ P_\varepsilon(w) = \int \rho_\delta(z' - w) \, P_\varepsilon(z') \, dA(z') = \Big\langle \xi, \int \rho_\delta(z' - w) \, \rho_\varepsilon(z - z') \, dA(z') \; dx \Big\rangle . $$
La sostituzione $z' \mapsto z + w - z'$ mostra che l'integrale interno non cambia quando si scambiano $\varepsilon$ e $\delta$. Quindi $P_\varepsilon(w) = P_\delta(w)$, e nello stesso modo $Q_\varepsilon(w) = Q_\delta(w)$.

Per $|w| < R$ siano $P(w)$ e $Q(w)$ i valori comuni per ogni $\varepsilon < (R - |w|)/2$. Per $r < R$, $P = P_\varepsilon$ e $Q = Q_\varepsilon$ su $|w| < r$ per ogni $\varepsilon < (R - r)/2$. Quindi $\omega = P \, dx + Q \, dy$ è un differenziale armonico su $D$, per il passo 1.

*Passo 3: $\xi$ è $\omega$ su $D$.* Sia $\varphi = a \, dx + b \, dy$ liscio con supporto in $|z| \le r < R$, e sia $\varepsilon < (R - r)/2$. Per la regola sugli integrali,
$$ \int_D \omega \wedge \star \bar\varphi = \int (P_\varepsilon \bar a + Q_\varepsilon \bar b) \, dA = \langle \xi, \varphi_\varepsilon \rangle , \quad \varphi_\varepsilon(z) = \int \rho_\varepsilon(z - w) \big( a(w) \, dx + b(w) \, dy \big) \, dA(w) . $$
I coefficienti di $\varphi_\varepsilon$ sono medie di $a$ e $b$ su dischi di raggio $\varepsilon$. Per $\varepsilon \to 0$ convergono uniformemente ad $a$ e $b$, che sono uniformemente continue, e tutti i supporti stanno in $|z| \le (R + r)/2$. Quindi $\langle \xi, \varphi_\varepsilon \rangle \to \langle \xi, \varphi \rangle$. Il primo membro non dipende da $\varepsilon$, quindi $\langle \xi, \varphi \rangle = \int_D \omega \wedge \star \bar\varphi$.

*Passo 4: dai dischi a $U$.* I dischi $D$ coprono $U$. Per il passo 3, $\xi$ è liscio su ognuno di essi, quindi per l'osservazione dopo il @lem:hodg-embed è una forma liscia $\omega$ su $U$, e $\omega$ è armonica su ogni disco.

*Passo 5: la norma.* Sia $U = X$, e sia $\chi \colon X \to [0, 1]$ liscio con supporto compatto. Allora $\chi^2 \omega \in A^1_c(X)$ e
$$ \| \chi \omega \|^2 = \int_X \omega \wedge \star \overline{\chi^2 \omega} = \langle \xi, \chi^2 \omega \rangle \le \| \xi \| \, \| \chi^2 \omega \| \le \| \xi \| \, \| \chi \omega \| . $$
Quindi $\| \chi \omega \| \le \| \xi \|$ per ogni $\chi$. Per ogni $\chi'$ nell'@eq:hodg-norm esiste un $\chi$ con $\chi = 1$ sul supporto di $\chi'$, quindi $\int \chi' \, \omega \wedge \star \bar\omega \le \| \chi \omega \|^2 \le \| \xi \|^2$, e $\| \omega \| < \infty$. Per il @lem:hodg-embed $\omega$ è un elemento di $L^2(X)$ con gli stessi accoppiamenti di $\xi$, quindi è $\xi$. Questo passo usa solo che $\xi$ è liscio su $X$, quindi vale per ogni $\xi$ di questo tipo.
:::

Quindi $\mathcal{H}(X)$ è lo spazio dei differenziali armonici di norma finita. Su una superficie compatta è lo spazio di tutti i differenziali armonici.

## Le altre due parti

Le proiezioni di una forma liscia su $E$ e $E^\star$ sono anch'esse lisce. Per questo risolviamo l'equazione $\Delta u = \kappa$ in una carta, dove $\Delta u = u_{xx} + u_{yy}$.

::: lemma lem:hodg-poisson (Il potenziale logaritmico) {lean="none: Mathlib has no theorem on the Laplacian of the logarithmic potential and no identity of Green in the plane"}
Sia $\kappa \colon \mathbb{C} \to \mathbb{C}$ liscio con supporto compatto. Allora

$$ u(z) = \frac{1}{2 \pi} \int_{\mathbb{C}} \log |w| \; \kappa(z + w) \, dA(w) $$ {#eq:hodg-log-potential}

è una funzione liscia su $\mathbb{C}$ con $\Delta u = \kappa$.
:::

::: proof
In coordinate polari $w = s e^{i \theta}$ e $dA = s \, ds \, d\theta$, quindi
$$ u(z) = \frac{1}{2 \pi} \int_0^{2 \pi} \int_0^{\infty} (s \log s) \, \kappa(z + s e^{i \theta}) \, ds \, d\theta . $$
La funzione $s \log s$ è continua su $[0, \infty)$ con valore $0$ in $0$, e per $z$ in un insieme limitato la funzione integranda è $0$ per ogni $s$ abbastanza grande. Quindi si può derivare sotto il segno di integrale quante volte si vuole (@lem:li-differentiate-under), e $\Delta u$ è lo stesso integrale con $\Delta \kappa$ al posto di $\kappa$. Fissa $z$, e poni $m(s) = \frac{1}{2 \pi} \int_0^{2 \pi} \kappa(z + s e^{i \theta}) \, d\theta$. In coordinate polari $\Delta = \partial_s^2 + \frac{1}{s} \partial_s + \frac{1}{s^2} \partial_\theta^2$, e l'ultimo termine ha media $0$ rispetto a $\theta$. Quindi la media di $\Delta \kappa$ sulla circonferenza è $m'' + m'/s = (s m')'/s$, e
$$ \Delta u(z) = \int_0^\infty \log s \; (s m'(s))' \, ds = \Big[ s \log s \; m'(s) \Big]_0^\infty - \int_0^\infty m'(s) \, ds = 0 + m(0) = \kappa(z) . $$
Qui $m$ è $0$ per $s$ grande, e $m'$ è limitata vicino a $0$.
:::

::: proposition prop:hodg-smooth-parts (Le parti di una forma liscia) {lean="none: the proof needs the lemma of Weyl and the square integrable forms on a surface, which Mathlib does not have"}
Sia $\xi \in L^2(X)$ con parti $e \in E$, $e^\star \in E^\star$ e $h \in \mathcal{H}(X)$. Se $\xi$ è una forma liscia $\omega$ su un insieme aperto $U$, allora $e$ e $e^\star$ sono lisce su $U$. Lì $de = 0$, $d \star e^\star = 0$, $d \star e = d \star \omega$ e $d e^\star = d\omega$.
:::

::: proof
Sia $D \subseteq U$ un disco di carta e $D' \subseteq D$ un disco concentrico più piccolo con $\overline{D'} \subseteq D$. Prendi $\psi \in C^\infty_c(D)$ con $\psi = 1$ su $D'$, e scrivi $d \star \omega = \kappa \, dx \wedge dy$ su $D$. Per il @lem:hodg-poisson esiste una $u$ liscia su $D$ con $\Delta u = \psi \kappa$, quindi $d \star du = d \star \omega$ su $D'$. La forma $\psi \, du$ sta in $A^1_c(X)$. Applica il @thm:hodg-weyl a $e - \psi \, du$ su $D'$. Sia $f \in C^\infty_c(D')$. Poiché $e^\star$ e $h$ sono ortogonali a $df$, l'@eq:hodg-by-parts dà
$$ \langle e, df \rangle = \langle \xi, df \rangle = - \int \bar f \, d \star \omega = - \int \bar f \, d \star du = \langle \psi \, du, df \rangle . $$
Inoltre $\langle e, \star df \rangle = 0$, e $\langle \psi \, du, \star df \rangle = - \int \bar f \, d(du) = 0$. Quindi $e - \psi \, du$ è un differenziale armonico su $D'$, e $e$ è liscio su $D'$ con $de = 0$ e $d \star e = d \star du = d \star \omega$.

La stella manda $\xi$ in $\star \xi$, la cui parte in $E$ è $\star e^\star$. Quindi $\star e^\star$ è liscio su $U$ con $d \star e^\star = 0$ e $d \star \star e^\star = d \star \star \omega$, cioè $d e^\star = d\omega$.
:::

::: check chk:hodg-weyl
1. Nel passo 1, che cosa succede a $P_\varepsilon$ e $Q_\varepsilon$ se vale solo la prima equazione dell'@eq:hodg-weak?
2. Dove si usa nel passo 2 che $\rho$ è radiale?
3. Verifica il @lem:hodg-poisson in un punto: $\kappa$ dipenda solo da $|z|$. Esprimi $u(0)$ mediante un integrale in $s$. Qual è il segno di $u(0)$ se $\kappa \ge 0$ ha supporto in $|z| < 1$ e non è identicamente $0$?
:::
