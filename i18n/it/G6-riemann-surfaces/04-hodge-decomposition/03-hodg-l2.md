---
title: Forme a quadrato integrabile
source: content/G6-riemann-surfaces/04-hodge-decomposition/03-hodg-l2.md
source_hash: "782b72e7"
translator: agent
reviewed_by: ""
---

Sia $X$ una superficie di Riemann, compatta oppure no. Indichiamo con $A^1_c(X)$ lo spazio vettoriale complesso delle $1$-forme lisce a supporto compatto su $X$. È dotato del prodotto scalare $\langle \omega, \eta \rangle = \int_X \omega \wedge \star \bar\eta$ della @def:sdf-inner-product, lineare nel primo argomento, e della norma $\| \omega \|$. In una carta, $\omega \wedge \star \bar\eta = (P \bar R + Q \bar S) \, dx \wedge dy$ per $\omega = P \, dx + Q \, dy$ e $\eta = R \, dx + S \, dy$ (@eq:sdf-pointwise). Questo spazio non è completo, quindi una successione di forme la cui energia tende all'estremo inferiore potrebbe non avere un limite in esso. Aggiungiamo allora i limiti.

## Il completamento

::: definition def:hodg-square-integrable (1-forme a quadrato integrabile) {lean="none: Mathlib has no space of square integrable 1-forms on a surface"}
Lo spazio $L^2(X)$ è il completamento di $A^1_c(X)$ nella metrica $\| \omega - \eta \|$ (@def:cmpl-completion). I suoi elementi sono le **1-forme a quadrato integrabile** su $X$.
:::

Il completamento esiste ed è unico per il @thm:cmpl-completion-exists. Un elemento $\xi$ di esso è un limite di forme $\omega_n \in A^1_c(X)$. Due successioni di Cauchy hanno lo stesso limite quando la loro distanza tende a $0$. Le operazioni vettoriali e il prodotto scalare passano al limite: per $\xi = \lim \omega_n$ e $\zeta = \lim \eta_n$ poni

$$ \xi + \zeta = \lim (\omega_n + \eta_n) , \qquad c \, \xi = \lim c \, \omega_n , \qquad \langle \xi, \zeta \rangle = \lim \langle \omega_n, \eta_n \rangle . $$

L'ultimo limite esiste e non dipende dalle successioni, poiché per la disuguaglianza di Cauchy-Schwarz (@thm:cip-cauchy-schwarz)

$$ | \langle \omega_n, \eta_n \rangle - \langle \omega_m, \eta_m \rangle | \le \| \omega_n - \omega_m \| \, \| \eta_n \| + \| \omega_m \| \, \| \eta_n - \eta_m \| . $$ {#eq:hodg-pairing-limit}

Le regole di un prodotto scalare passano al limite, e $\langle \xi, \xi \rangle = \lim \| \omega_n \|^2$ è $0$ solo per $\xi = 0$. Quindi $L^2(X)$ è uno spazio con prodotto scalare completo su $\mathbb{C}$, e $A^1_c(X)$ è denso in esso. In particolare un elemento $\xi$ tale che $\langle \xi, \varphi \rangle = 0$ per ogni $\varphi \in A^1_c(X)$ è $0$. L'operatore stella conserva la norma, quindi si estende a $L^2(X)$, con $\star \star = -1$ e $\langle \star \xi, \star \zeta \rangle = \langle \xi, \zeta \rangle$.

Per il momento un elemento di $L^2(X)$ è soltanto una classe di successioni di Cauchy. Non ha un valore in un punto e può non venire da una forma liscia. Sul toro quadrato siano $h_n(x)$ funzioni lisce di periodo $1$ a valori in $[0, 1]$. Supponi che convergano a $1$ su $(0, \frac{1}{2})$ e a $0$ su $(\frac{1}{2}, 1)$, con $h_n \ne h_m$ solo su intervalli di lunghezza totale al più $4/n$ per $m > n$. Allora $\| h_n \, dx - h_m \, dx \|^2 \le 4/n$, e il limite è un gradino, non una forma continua.

## Forme lisce come elementi

Su una superficie compatta ogni forma liscia è un elemento di $L^2(X)$. Su una superficie $X$ qualsiasi lo sono le forme di norma finita. Sia $\omega$ una $1$-forma liscia. La $2$-forma $\omega \wedge \star \bar\omega$ è $(|P|^2 + |Q|^2) \, dx \wedge dy$ in una carta, quindi è $\ge 0$. Poni

$$ \| \omega \|^2 = \sup_\chi \int_X \chi \; \omega \wedge \star \bar\omega \in [0, \infty] , $$ {#eq:hodg-norm}

dove l'estremo superiore è esteso a tutte le funzioni $\chi \colon X \to [0, 1]$ lisce a supporto compatto. Per $\omega \in A^1_c(X)$ questa è la norma precedente.

::: lemma lem:hodg-embed (Forme lisce di norma finita) {lean="none: the statement uses the space of square integrable 1-forms on a surface, which Mathlib does not have"}
Sia $\omega$ una $1$-forma liscia su $X$ con $\| \omega \| < \infty$. Esiste un unico $\xi \in L^2(X)$ tale che

$$ \langle \xi, \varphi \rangle = \int_X \omega \wedge \star \bar\varphi \qquad \text{per ogni } \varphi \in A^1_c(X) . $$ {#eq:hodg-represents}

La sua norma è $\| \xi \| = \| \omega \|$. L'applicazione $\omega \mapsto \xi$ è lineare e iniettiva.
:::

::: proof
L'unicità vale poiché $A^1_c(X)$ è denso. Per l'esistenza, prendi compatti $K_1 \subseteq K_2 \subseteq \cdots$ con unione $X$ e $K_n \subseteq \operatorname{int} K_{n+1}$ (@lem:pou-compact-exhaustion), e funzioni lisce $\chi_n \colon X \to [0, 1]$ con $\chi_n = 1$ su $K_n$ e supporto in $\operatorname{int} K_{n+1}$ (@prop:pou-cutoff). Sia $I(\chi) = \int_X \chi \, \omega \wedge \star \bar\omega$. Allora $\chi_n \le \chi_{n+1}$, quindi i numeri $I(\chi_n)$ crescono, e sono al più $\| \omega \|^2$. Ogni $\chi$ nell'@eq:hodg-norm ha supporto in qualche $K_n$, quindi $I(\chi) \le I(\chi_n)$ e $I(\chi_n) \to \| \omega \|^2$.

Per $m > n \ge 2$ la funzione $\chi_m - \chi_n$ è $0$ su $K_n$ e fuori da $K_{m+1}$. Quindi $(\chi_m - \chi_n)^2 \le \chi_{m+1} - \chi_{n-1}$ in ogni punto, e

$$ \| \chi_m \omega - \chi_n \omega \|^2 \le I(\chi_{m+1}) - I(\chi_{n-1}) \to 0 . $$

Quindi $(\chi_n \omega)$ è una successione di Cauchy. Sia $\xi$ il suo limite. Per $\varphi \in A^1_c(X)$ si ha $\chi_n = 1$ sul supporto di $\varphi$ per ogni $n$ abbastanza grande, quindi $\langle \xi, \varphi \rangle = \lim \langle \chi_n \omega, \varphi \rangle = \int_X \omega \wedge \star \bar\varphi$. Poiché $\chi_{n-1} \le \chi_n^2 \le \chi_n$, la norma $\| \chi_n \omega \|^2 = I(\chi_n^2)$ tende a $\| \omega \|^2$.

Per l'@eq:hodg-represents l'applicazione è lineare. Se $\omega(p) \ne 0$, prendi una funzione a gobba $\psi$ in $p$. Allora $\langle \xi, \psi \omega \rangle = I(\psi) > 0$, quindi $\xi \ne 0$.
:::

Scriviamo $\omega$ anche per l'elemento $\xi$. Più in generale, sia $U \subseteq X$ aperto e $\omega$ una forma liscia su $U$. Diciamo che $\xi \in L^2(X)$ *è la forma $\omega$ su $U$*, oppure che $\xi$ è liscia su $U$, se vale l'@eq:hodg-represents per ogni $\varphi \in A^1_c(X)$ con supporto in $U$. Per l'ultimo passo della dimostrazione, $\omega$ è allora unica. Quindi se $\xi$ è liscia su ogni insieme di un ricoprimento aperto, le forme locali coincidono sulle intersezioni e una partizione dell'unità mostra che $\xi$ è liscia sull'unione.

## Proiezione ortogonale

Lo strumento centrale vale in ogni spazio con prodotto scalare completo (@fig:hodg-projection). Un sottospazio $K$ è chiuso se contiene il limite di ogni successione convergente in $K$, e $K^\perp$ è l'insieme di tutti i $z$ con $\langle z, k \rangle = 0$ per ogni $k \in K$.

::: theorem thm:hodg-projection (Teorema di proiezione)
Sia $V$ uno spazio con prodotto scalare completo su $\mathbb{R}$ o $\mathbb{C}$, e sia $K$ un sottospazio chiuso.

1. Per ogni $x \in V$ esiste un unico $k \in K$ tale che $\| x - k \| \le \| x - k' \|$ per ogni $k' \in K$.
2. Questo $k$ è l'unico elemento di $K$ con $x - k \in K^\perp$. Quindi $V = K \oplus K^\perp$.
:::

::: proof
1. Sia $\delta = \inf_{k' \in K} \| x - k' \|$, e scegli $k_n \in K$ con $\| x - k_n \| \to \delta$. In uno spazio con prodotto scalare, sviluppando tutti e due i quadrati a sinistra si ottiene la legge del parallelogramma
$$ \| u + v \|^2 + \| u - v \|^2 = 2 \| u \|^2 + 2 \| v \|^2 . $$ {#eq:hodg-parallelogram}
Applicala a $u = x - k_n$ e $v = x - k_m$. Allora $u + v = 2 (x - \frac{1}{2}(k_n + k_m))$ con $\frac{1}{2} (k_n + k_m) \in K$, quindi $\| u + v \|^2 \ge 4 \delta^2$ e
$$ \| k_n - k_m \|^2 \le 2 \| x - k_n \|^2 + 2 \| x - k_m \|^2 - 4 \delta^2 \to 0 . $$ {#eq:hodg-minimizing}
Quindi $(k_n)$ è una successione di Cauchy. Poiché $V$ è completo, ha un limite $k$, e $k \in K$ poiché $K$ è chiuso. La norma è continua, quindi $\| x - k \| = \delta$. Se $k'$ fosse un secondo punto a distanza $\delta$, la stessa stima per $k$ e $k'$ darebbe $\| k - k' \|^2 \le 0$.
2. Sia $z = x - k$ e $k' \in K$ con $k' \ne 0$, e sia $c = \langle z, k' \rangle / \| k' \|^2$. Allora
$$ \delta^2 \le \| z - c k' \|^2 = \| z \|^2 - \frac{| \langle z, k' \rangle |^2}{\| k' \|^2} = \delta^2 - \frac{| \langle z, k' \rangle |^2}{\| k' \|^2} , $$
quindi $\langle z, k' \rangle = 0$. Quindi $x = k + z$ con $z \in K^\perp$. Se anche $x = k_1 + z_1$ di questo tipo, allora $k - k_1 = z_1 - z$ appartiene a $K$ e a $K^\perp$. Quindi è ortogonale a se stesso, ed è $0$.
:::

::: lean thm:hodg-projection
:::

::: figure fig:hodg-projection {fig=g6-hodg-projection width=0.9}
La dimostrazione del teorema di proiezione. (a) Il punto più vicino $k$ di $K$ a $x$ è il piede della perpendicolare, e $k'$ è un altro punto di $K$. (b) Due punti $k_n$ e $k_m$ di $K$ quasi alla distanza minima. Il parallelogramma con lati $x - k_n$ e $x - k_m$ ha diagonali $2(x - b)$ e $k_n - k_m$, dove $b$ è il punto medio di $k_n$ e $k_m$. Poiché $\| x - b \| \ge \delta$, la seconda diagonale è corta.
:::

La completezza viene usata una volta, per il limite di $(k_n)$, il passo che mancava nell'argomento di Riemann.

## Due sottospazi ortogonali

Indichiamo con $C^\infty_c(X)$ le funzioni lisce $f \colon X \to \mathbb{C}$ a supporto compatto.

::: definition def:hodg-exact-closure (Gli spazi E ed E⋆) {lean="none: the definition uses the space of square integrable 1-forms on a surface, which Mathlib does not have"}
Lo spazio $E \subseteq L^2(X)$ è la chiusura di $\{ df : f \in C^\infty_c(X) \}$, e $E^\star$ è la chiusura di $\{ \star df : f \in C^\infty_c(X) \}$.
:::

Tutti e due sono sottospazi chiusi, e $\star E = E^\star$, $\star E^\star = E$. Le formule seguenti dicono che cosa significa che una forma liscia sia ortogonale a questi spazi.

::: proposition prop:hodg-orthogonal (Ortogonalità) {lean="none: the statement uses closures of spaces of exact forms among the square integrable 1-forms on a surface, which Mathlib does not have"}
1. $E$ ed $E^\star$ sono ortogonali.
2. Sia $\omega$ una $1$-forma liscia su un insieme aperto $U \subseteq X$, e sia $f \in C^\infty_c(U)$. Allora
$$ \int_U \omega \wedge \star \overline{df} = - \int_U \bar f \, d \star \omega , \qquad \int_U \omega \wedge \star \overline{\star df} = - \int_U \bar f \, d\omega . $$ {#eq:hodg-by-parts}
3. Una $1$-forma liscia $\omega$ su $U$ è armonica se e solo se tutti e due gli integrali nell'@eq:hodg-by-parts sono $0$ per ogni $f \in C^\infty_c(U)$.
:::

::: proof
*Parte 2.* Il prodotto $\omega \wedge \star \eta$ è simmetrico in $\omega$ ed $\eta$, per la formula in una carta. Quindi il primo integrando è $d\bar f \wedge \star \omega = d(\bar f \star \omega) - \bar f \, d \star \omega$. Il secondo è $- \omega \wedge d\bar f = d\bar f \wedge \omega = d(\bar f \omega) - \bar f \, d\omega$, poiché $\star \star = -1$. Le forme $\bar f \star \omega$ e $\bar f \omega$ hanno supporto compatto in $U$, quindi gli integrali di $d(\bar f \star \omega)$ e $d(\bar f \omega)$ sono $0$ per il teorema di Stokes (@thm:stk-stokes).

*Parte 1.* Per $g, f \in C^\infty_c(X)$, la seconda formula con $\omega = dg$ dà $\langle dg, \star df \rangle = - \int_X \bar f \, d(dg) = 0$. Per l'@eq:hodg-pairing-limit questo passa alle chiusure.

*Parte 3.* Se $\omega$ è armonica, tutti e due i membri destri sono $0$. Viceversa, sia $d\omega = h \, dx \wedge dy$ vicino a un punto $p$ con $h(p) \ne 0$. Per una funzione a gobba $\psi$ in $p$ con supporto piccolo e $f = \psi h$, $\int \bar f \, d\omega = \int \psi |h|^2 \, dx \, dy > 0$. Lo stesso argomento vale per $d \star \omega$.
:::

La somma $E \oplus E^\star$ è chiusa. Infatti se $e_n + e_n^\star$ converge, allora $\| e_n - e_m \|^2 + \| e_n^\star - e_m^\star \|^2 = \| (e_n + e_n^\star) - (e_m + e_m^\star) \|^2 \to 0$, quindi tutte e due le parti convergono. Sia $\mathcal{H}(X) = (E \oplus E^\star)^\perp$. Per il @thm:hodg-projection (@fig:hodg-three-spaces),

$$ L^2(X) = E \oplus E^\star \oplus \mathcal{H}(X) . $$ {#eq:hodg-three-spaces}

Per la @prop:hodg-orthogonal una forma liscia di norma finita appartiene a $\mathcal{H}(X)$ esattamente quando è armonica: se $\omega$ è ortogonale a tutti i $df$ e $\star df$, è ortogonale anche alle chiusure. Ma un elemento di $\mathcal{H}(X)$ è un limite in uno spazio astratto, e nulla dice ancora che sia una forma.

::: figure fig:hodg-three-spaces {fig=g6-hodg-three-spaces width=0.62}
La decomposizione @eq:hodg-three-spaces, disegnata come tre assi ortogonali. Una forma a quadrato integrabile $\omega$ è la somma delle sue proiezioni $e$, $e^\star$ e $h$. Una forma chiusa sta nel piano di $E$ e $\mathcal{H}(X)$. Infatti $E$ ed $E^\star$ hanno dimensione infinita, e su una superficie compatta $\mathcal{H}(X)$ ha dimensione $2g$.
:::

::: check chk:hodg-l2
1. Quali tra le forme $dx$, $dz/z$, $dz/z^2$ ed $e^{-|z|^2} dz$ hanno norma finita su $\{ |z| > 1 \}$?
2. Sul toro quadrato, trova le parti in $E$, $E^\star$ e $\mathcal{H}(X)$ di $\omega = (1 + \cos 2 \pi x + \cos 2 \pi y) \, dx$.
3. Dove nella dimostrazione del @thm:hodg-projection si usa che $K$ è un sottospazio, e dove che è chiuso?
:::
