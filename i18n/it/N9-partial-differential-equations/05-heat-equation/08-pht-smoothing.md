---
title: Regolarizzazione e verso del tempo
source: content/N9-partial-differential-equations/05-heat-equation/08-pht-smoothing.md
source_hash: "b4d45711"
translator: agent
reviewed_by: ""
---

## Le soluzioni sono regolari

Per il @thm:pht-cauchy la soluzione $K_t * g$ è regolare per $t > 0$, anche quando $g$ presenta salti. Vale di più: ogni soluzione in una piccola regione di spazio e di tempo è regolare, qualunque cosa accada all'esterno.

::: definition def:pht-smoothing (Effetto di regolarizzazione) {lean="none: an informal name for the smoothness of solutions for t > 0, not a definition to state"}
Un'equazione di evoluzione ha un **effetto di regolarizzazione** se le sue soluzioni hanno derivate di ogni ordine a ogni istante $t > 0$, anche quando i dati per $t = 0$ non sono regolari.
:::

L'equazione di trasporto non ha questo effetto: sposta un punto angoloso e lo mantiene.

::: proposition prop:pht-interior (Regolarità interna) {lean="none: Mathlib has no interior regularity for the heat equation with a cutoff and a heat kernel representation"}
Sia $U \subset \mathbb{R}^n$ aperto e sia $u$ una funzione con derivate continue $u_t$, $u_{x_i}$, $u_{x_i x_j}$ su $U \times (0, T]$, dove $u_t = \Delta u$.

1. $u$ ha derivate parziali continue di ogni ordine su $U \times (0, T]$.
2. Per ogni $t \in (0, T]$ la funzione $x \mapsto u(x, t)$ è analitica su $U$: vicino a ogni punto è la somma della sua serie di Taylor.
:::

::: proof
Il piano. Il Passo 1 moltiplica $u$ per una funzione di taglio e scrive il prodotto come integrale del nucleo del calore. Il Passo 2 osserva che la singolarità del nucleo non viene mai incontrata, quindi si può derivare. Il Passo 3 lascia che $x$ diventi complesso e usa le stime di Cauchy.

Passo 1. Fissa $(x_0, t_0)$ con $x_0 \in U$ e $0 < t_0 \le T$. Scegli $r > 0$ tale che la palla chiusa $|x - x_0| \le 3r$ sia contenuta in $U$, e poni $t_1 = \frac{t_0}{4}$, $t_2 = \frac{t_0}{2}$. Prendi le funzioni lisce $\eta(y)$, che vale $1$ per $|y - x_0| \le 2r$ e $0$ per $|y - x_0| \ge 3r$, e $\theta(s)$, che vale $0$ per $s \le t_1$ e $1$ per $s \ge t_2$. Queste funzioni esistono. Sia $\varphi$ un mollificatore (@def:lsp-mollifier). Per $\eta$ prendi $\mathbf{1}_A * \varphi_{r/2}$, dove $A$ è la palla $|y - x_0| \le \frac52 r$. Per $\theta$ prendi $\mathbf{1}_I * \varphi_{t_0/8}$ in una dimensione, dove $I = [\frac38 t_0, 2T]$, e usala per $s \le T$; entrambe sono lisce per il testo dopo la @prop:lsp-mollify. Sia $\zeta(y, s) = \eta(y) \theta(s)$ e $v = \zeta u$, con $v = 0$ dove $\zeta = 0$. Allora
$$ v_s - \Delta v = \zeta_s u - 2 \nabla\zeta \cdot \nabla u - u \Delta\zeta = F(y, s) , $$ {#eq:pht-cutoff}
poiché $u_s = \Delta u$. La funzione $F$ è continua su $\mathbb{R}^n \times [0, T]$ e vale $0$ all'esterno di un sottoinsieme compatto di $U \times (0, T]$, quindi è limitata. Inoltre vale $0$ dove $\zeta$ è costante, in particolare per $|y - x_0| < 2r$ e $s > t_2$.

Fissa $x$ e $0 < t \le T$ e, per $0 \le s < t$, poni $G(s) = \int K_{t-s}(x - y) v(y, s) \, dy$. L'integrale è esteso alla palla $|y - x_0| \le 3r$ e la funzione integranda ha una derivata continua in $s$. Quindi, per il @thm:mct-parameter-derivative,
$$ G'(s) = \int_{\mathbb{R}^n} \big( -\Delta K_{t-s}(x - y) \, v + K_{t-s}(x - y) \, v_s \big) \, dy = \int_{\mathbb{R}^n} K_{t-s}(x - y) F(y, s) \, dy . $$
Nell'ultimo passaggio abbiamo portato il laplaciano su $v$ con due integrazioni per parti, senza termini di bordo poiché $v = 0$ vicino al bordo della palla. Ora $G(0) = 0$. Per $s \to t$ la stima dell'@eq:pht-near-far per la funzione limitata e uniformemente continua $v$ dà $G(s) \to v(x, t)$. Inoltre $|G'| \le \sup |F|$. Quindi
$$ v(x, t) = \int_0^t \int_{\mathbb{R}^n} K_{t-s}(x - y) F(y, s) \, dy \, ds . $$ {#eq:pht-representation}

Passo 2. Poni $K(z, \tau) = K_\tau(z)$ per $\tau > 0$ e $K(z, \tau) = 0$ per $\tau \le 0$. Questa funzione è regolare su $\mathbb{R}^n \times \mathbb{R}$ privato dell'origine. Solo i punti $(z, 0)$ con $z \ne 0$ richiedono una spiegazione. Vicino a un punto di questo tipo ogni derivata per $\tau > 0$ è una somma finita di termini $q(z) \tau^{-l} e^{-|z|^2/(4\tau)}$ con polinomi $q$ ed esponenti $l$, e questi tendono a $0$ per $\tau \to 0$ (@lem:tay-exp-small).

Sia ora $|x - x_0| < r$ e $\frac34 t_0 < t \le T$. Se $F(y, s) \ne 0$, allora $|y - x_0| \ge 2r$ oppure $s \le t_2$. Quindi
$$ |x - y| \ge r \qquad \text{oppure} \qquad t - s \ge \tfrac14 t_0 . $$ {#eq:pht-gap}
Il punto $(x - y, t - s)$ resta in un insieme compatto che non contiene l'origine. Lì tutte le derivate di $K$ sono limitate. Possiamo quindi derivare $v(x, t) = \int_0^T \int_{\mathbb{R}^n} K(x - y, t - s) F(y, s) \, dy \, ds$ sotto il segno di integrale quante volte vogliamo e i risultati sono continui. Per questi $(x, t)$ vale $v = u$. Questo dimostra la parte 1.

Passo 3. Poni $t = t_0$ e sostituisci $x$ con un punto $z = x + ix' \in \mathbb{C}^n$ con $|x - x_0| < r$ e $|x'| < \frac r2$. Nel nucleo sostituiamo $|x - y|^2$ con $\sum_j (z_j - y_j)^2$, la cui parte reale è $|x - y|^2 - |x'|^2$. Per l'@eq:pht-gap abbiamo due casi. Se $|x - y| \ge r$, la parte reale è almeno $\frac34 r^2$ e, con $\tau = t_0 - s$, il nucleo è al più $(4\pi\tau)^{-n/2} e^{-3r^2/(16\tau)}$, che è limitato per $\tau > 0$. Se $\tau \ge \frac14 t_0$, è al più $(\pi t_0)^{-n/2} e^{r^2/(4t_0)}$. Quindi l'integrale in $(y, s)$ converge per tutti questi $z$. È una funzione limitata $V(z)$, diciamo $|V| \le C$, continua in $z$ e olomorfa in ciascuna $z_j$ (@prop:cif-integral-holomorphic). Per $z$ reale è $u(z, t_0)$.

Sia $\rho > 0$ con $\rho\sqrt n < \frac r2$. Per $x$ reale con $|x - x_0| < \frac r2$ tutti gli $z$ con $|z_j - x_j| \le \rho$ sono ammissibili. La stima di Cauchy (@thm:cif-estimates), usata in una variabile dopo l'altra, dà
$$ |D^\alpha u(x, t_0)| \le C \, \alpha! \, \rho^{-|\alpha|} $$ {#eq:pht-analytic-bound}
per ogni multi-indice $\alpha$. Per la formula di Taylor in $x_0$ (@thm:taylor-higher-order-rn), il resto dopo i termini di ordine minore di $m$ in $x_0 + h$ è al più $C\rho^{-m} \sum_{|\alpha| = m} |h^\alpha| \le C\big( \frac{n|h|}{\rho} \big)^m$. Per $|h| < \frac\rho n$ questa quantità tende a $0$ al crescere di $m$, e la parte 2 è dimostrata.
:::

In $t$ la soluzione è liscia ma in generale non analitica. Nell'esempio di Tychonoff $u(0, t) = \varphi(t)$ ha serie di Taylor $0$ in $t = 0$, ma non è $0$ per $t > 0$.

Per dati limitati l'integrale di $|\partial_{x_i} K_t|$ è $\frac{1}{\sqrt{\pi t}}$ (@eq:pht-kernel-gradient), quindi la soluzione del @thm:pht-cauchy soddisfa
$$ |u_{x_i}(x, t)| \le \frac{\sup |g|}{\sqrt{\pi t}} . $$ {#eq:pht-gradient}

## Il tempo non scorre all'indietro

Supponi di conoscere la temperatura $h$ all'istante $T$ e di voler risalire al passato. Cerchiamo una soluzione su $\mathbb{R}^n \times (0, T]$ con $u(\cdot, T) = h$. Per la parte 2 della @prop:pht-interior, $h$ deve essere analitica. Quindi se $h$ ha un punto angoloso, oppure è $0$ su un aperto ma non ovunque, non esiste un passato su nessun intervallo di tempo, per breve che sia.

Se un passato esiste, un piccolo errore in $h$ può produrre un errore enorme nel passato.

::: example ex:pht-backward (Un errore che risale il tempo)
All'istante $t = \frac12$ la temperatura vera è $e^{-1/2} \cos x$. Un termometro mostra $e^{-1/2} \cos x + 0.001 \cos 4x$. Entrambe le funzioni hanno un passato, poiché $e^{-\omega^2 t} \cos \omega x$ è una soluzione. La prima viene da $\cos x$ per $t = 0$. La seconda viene da $\cos x + 0.001 \, e^{8} \cos 4x = \cos x + 2.98 \cos 4x$. In mezza unità di tempo, risalendo, l'errore è cresciuto del fattore $e^8 = 2981$. La @fig:pht-backward mostra entrambe.
:::

::: figure fig:pht-backward {fig=n9-pht-backward width=0.95}
(a) Le due temperature $e^{-1/2} \cos x$ ed $e^{-1/2} \cos x + 0.001 \cos 4x$ per $t = \frac12$. Le due curve non si distinguono a occhio. (b) Le temperature per $t = 0$ da cui provengono: $\cos x$ (linea sottile) e $\cos x + 2.98 \cos 4x$ (linea spessa).
:::

Quindi il problema all'indietro non è ben posto in nessuna norma che tiene conto solo di un numero finito di derivate. In avanti l'equazione dimentica le onde corte e nessuno può recuperarle da dati imprecisi. La sostituzione $t \to -t$ dà un'equazione diversa, $u_t = -\Delta u$. L'equazione del calore conosce il verso del tempo.

Su un insieme limitato con valori $0$ sul bordo il passato è almeno unico quando esiste. Il Capitolo 8 lo dimostra con l'energia, come in [@evans2010, Sezione 2.3].

::: check chk:pht-smoothing
1. Esiste una soluzione di $u_t = u_{xx}$ su $\mathbb{R} \times (0, 1]$ con $u(x, 1) = |x|$? E con $u(x, 1) = x^2$?
2. Nella dimostrazione della @prop:pht-interior, perché $F(y, s) = 0$ per $|y - x_0| < 2r$ e $s > t_2$?
3. Un errore $\varepsilon \cos 10x$ viene commesso all'istante $t = 0.1$. Quanto vale all'istante $t = 0$?
:::
