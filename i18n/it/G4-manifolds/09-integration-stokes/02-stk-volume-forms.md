---
title: Forme di volume e orientamento del bordo
source: content/G4-manifolds/09-integration-stokes/02-stk-volume-forms.md
source_hash: "a7990868"
translator: agent
reviewed_by: ""
---

La forma d'area $\omega_p(v, w) = \det(p, v, w)$ di $S^2$ (@eq:dfm-area-form) è positiva su una base $(v, w)$ di $T_pS^2$ esattamente quando la base è orientata in senso antiorario vista dall'esterno. Quindi un'unica forma, mai nulla, registra l'orientamento esterno in tutti i punti insieme. Questa sezione mostra che ogni orientamento viene da una forma di questo tipo e poi orienta il bordo di una varietà.

## Forme di volume

::: definition def:stk-volume-form (Forma di volume)
Una **forma di volume** su una varietà $M$ di dimensione $n \ge 1$ è una $n$-forma $\mu \in \Omega^n(M)$ con $\mu_p \ne 0$ in ogni punto $p$. È positiva per un orientamento di $M$ se $\mu_p(v_1, \dots, v_n) > 0$ per ogni base positiva di ogni $T_pM$.
:::

::: lean def:stk-volume-form
:::

In una carta, $\mu = f \, dx^1 \wedge \dots \wedge dx^n$ con $f = \mu(\partial_1, \dots, \partial_n)$ e $f \ne 0$. Su $S^2$ la forma d'area è $\sin\varphi \, d\varphi \wedge d\theta$ in coordinate sferiche (@eq:dfm-area-spherical), con $\sin\varphi > 0$, e $-4(1 + u^2 + v^2)^{-2} \, du \wedge dv$ nella carta $\varphi_N$ (@eq:dfm-area-stereo). Quindi la carta sferica $(\varphi, \theta)$ è positiva per l'orientamento esterno, mentre $\varphi_N$ è negativa.

::: theorem thm:stk-volume-form-orientable (Forme di volume e orientamenti) {lean="none: this library has orientations and volume forms, but not this result"}
Una varietà $M$ di dimensione $n \ge 1$, con o senza bordo, è orientabile se e solo se ammette una forma di volume. Ogni forma di volume è positiva per esattamente un orientamento, e due forme di volume sono positive per lo stesso orientamento se e solo se il loro rapporto è una funzione positiva.
:::

::: proof
Sia $\mu$ una forma di volume. In ogni $p$, scegli l'orientamento di $T_pM$ le cui basi positive soddisfano $\mu_p > 0$. Sia $(U, x)$ una carta con $U$ connesso. Allora $f = \mu(\partial_1, \dots, \partial_n)$ non si annulla su $U$, quindi ha segno costante. Quindi la carta è positiva se $f > 0$ e negativa se $f < 0$, e l'orientamento definito punto per punto è continuo. Ogni altro orientamento per cui $\mu$ è positiva coincide con questa in ogni punto. Se $\nu$ è una seconda forma di volume, allora $\nu = g \mu$ dove $g = \nu(\partial_1, \dots, \partial_n) / f$ è una funzione liscia, e $\nu$ è positiva per lo stesso orientamento esattamente quando $g > 0$.

Viceversa, sia $M$ orientata. Copri $M$ con carte $(U_\alpha, x_\alpha)$ a domini connessi, ognuna positiva o negativa, con segno $\epsilon_\alpha = \pm 1$, e sia $\{\rho_\alpha\}$ una partizione dell'unità con $\operatorname{supp} \rho_\alpha \subseteq U_\alpha$ (@thm:pou-partition-exists). Poni
$$ \mu = \sum_\alpha \epsilon_\alpha \rho_\alpha \, dx_\alpha^1 \wedge \dots \wedge dx_\alpha^n , $$ {#eq:stk-volume-glue}
dove ogni termine è prolungato con $0$ fuori da $U_\alpha$. La somma è localmente finita, quindi $\mu$ è liscia. Sia $(v_1, \dots, v_n)$ una base positiva di $T_pM$. Ogni termine dà $\epsilon_\alpha \rho_\alpha(p) \det(dx_\alpha^i(v_j)) \ge 0$, e i termini con $\rho_\alpha(p) > 0$ danno un valore positivo. Un termine così esiste, poiché i $\rho_\alpha(p)$ hanno somma $1$. Quindi $\mu_p(v_1, \dots, v_n) > 0$ e $\mu$ è una forma di volume.
:::

Il toro $T^2$ ha la forma di volume $d\theta \wedge d\varphi$ delle sue carte angolari. Il nastro di Möbius aperto non ha forme di volume, per la @prop:stk-mobius.

## Applicazioni che conservano l'orientamento

::: definition def:stk-orientation-preserving (Applicazioni che conservano l'orientamento)
Siano $M$ e $N$ varietà orientate della stessa dimensione e sia $F \colon M \to N$ un diffeomorfismo locale. Allora $F$ **conserva l'orientamento** se ogni $dF_p$ manda basi positive di $T_pM$ in basi positive di $T_{F(p)}N$, e inverte l'orientamento se le manda in basi negative.
:::

::: lean def:stk-orientation-preserving
:::

Se $\mu$ è una forma di volume positiva su $N$, allora per la definizione di pullback, $F$ conserva l'orientamento esattamente quando $F^*\mu$ è positiva su $M$. Per un'applicazione tra aperti di $\mathbb{R}^n$ si tratta del segno del determinante jacobiano, per la @prop:dfm-top-pullback. Una carta è positiva esattamente quando conserva l'orientamento come applicazione in $\mathbb{R}^n$. L'applicazione antipodale di $S^n$ conserva l'orientamento esterno se $n$ è dispari e lo inverte se $n$ è pari, come nella @sec:stk-orientation.

## Il rivestimento doppio degli orientamenti

Una varietà non orientabile ammette un rivestimento a due falde che è orientabile. Un punto del rivestimento è un punto di $M$ insieme a uno dei due orientamenti del suo spazio tangente.

::: definition def:stk-orientation-cover (Rivestimento doppio degli orientamenti)
Sia $M$ una varietà di dimensione $n \ge 1$. Il suo **rivestimento doppio degli orientamenti** è l'insieme $\widetilde{M}$ delle coppie $(p, o)$, dove $p \in M$ e $o$ è un orientamento di $T_pM$, munito dell'applicazione $\pi(p, o) = p$. Per ogni carta $(U, x)$ di $M$, i due insiemi $U^\pm = \{(p, \pm o_x(p)) : p \in U\}$, dove $o_x(p)$ è la classe della base coordinata, sono i domini delle carte $x \circ \pi$ di $\widetilde{M}$.
:::

::: lean def:stk-orientation-cover
:::

::: proposition prop:stk-double-cover (Il rivestimento doppio degli orientamenti) {lean="none: this library has the orientation double cover as a set, but not its smooth structure"}
Le carte della @def:stk-orientation-cover formano un atlante liscio di una topologia di Hausdorff con base numerabile su $\widetilde{M}$. L'applicazione $\pi$ è un diffeomorfismo locale, due a uno. Lo spazio tangente in $(p, o)$ ha l'orientamento che $d\pi$ manda in $o$, e questo definisce un orientamento di $\widetilde{M}$.
:::

::: proof
Due carte $x \circ \pi$ su $U^+$ e $y \circ \pi$ su $V^+$ si incontrano nell'insieme dei punti $(p, o_x(p))$ con $o_x(p) = o_y(p)$. Questa è la parte di $U \cap V$ dove la transizione $y \circ x^{-1}$ ha determinante positivo, che è un aperto, e la transizione tra le due carte di $\widetilde{M}$ lì è $y \circ x^{-1}$. Gli altri casi sono analoghi. Quindi le carte formano un atlante liscio e $\pi$ è un diffeomorfismo locale in queste carte. Due punti distinti di $\widetilde{M}$ sopra uno stesso $p$ appartengono agli insiemi disgiunti $U^+$ e $U^-$, e punti sopra punti distinti di $M$ sono separati dalle controimmagini di aperti di $M$. Un atlante numerabile di $M$ dà un atlante numerabile di $\widetilde{M}$. Infine, la carta $x \circ \pi$ su $U^+$ manda l'orientamento dato in $(p, o_x(p))$ nell'orientamento coordinato $o_x(p)$, quindi è una carta positiva. Su $U^-$ la carta diventa positiva cambiando il segno della sua prima coordinata.
:::

Se $M$ è orientata, $\widetilde{M}$ è dato da due copie di $M$, una per ogni orientamento. I casi interessanti sono gli altri.

::: example ex:stk-projective-cover (Il rivestimento di $\mathbb{R}P^2$)
L'applicazione $p \mapsto (\pi(p), d\pi_p(o_p))$, dove $o_p$ è l'orientamento esterno di $T_pS^2$, è un diffeomorfismo da $S^2$ al rivestimento doppio degli orientamenti di $\mathbb{R}P^2$. È biunivoca perché $a$ inverte l'orientamento: i punti $p$ e $-p$ danno due orientamenti diversi in $\pi(p)$. In carte è $\pi$ stessa, quindi è un diffeomorfismo locale. Quindi il rivestimento della @def:stk-orientation-cover è la sfera, e l'applicazione antipodale scambia le sue due falde.
:::

Per il nastro di Möbius $E_1$, il rivestimento è il cilindro $S^1 \times \mathbb{R}$, che si avvolge due volte attorno al nastro, come mostra la @fig:stk-double-cover. Un punto $[t, v]$ del nastro con l'orientamento dato da $(\partial_t, \partial_v)$ in $(t, v)$ coincide con $[t + 2\pi, -v]$ con l'orientamento opposto, quindi il rivestimento è il quoziente del piano rispetto a $(t, v) \sim (t + 4\pi, v)$.

::: figure fig:stk-double-cover {fig=g4-stk-double-cover width=1.0}
Il rivestimento doppio degli orientamenti del nastro di Möbius. (a) Il nastro, con la sua circonferenza centrale e una piccola circonferenza orientata che torna invertita dopo un giro completo. (b) Il cilindro sopra di esso, con angoli $t \in [0, 4\pi]$. Ognuno dei due archi $t \in [0, 2\pi]$ e $t \in [2\pi, 4\pi]$ copre tutto il nastro, e sul cilindro la piccola circonferenza conserva il suo verso.
:::

## L'orientamento del bordo

Sul disco unitario chiuso la circonferenza di bordo di solito è percorsa in senso antiorario, con il disco a sinistra. Sulla corona circolare $1 \le |x| \le 2$ la circonferenza esterna è percorsa in senso antiorario e quella interna in senso orario. Una sola regola dà i due versi.

Sia $M$ una varietà con bordo e sia $p \in \partial M$. Un vettore $v \in T_pM$ è uscente se $dx^n(v) < 0$ in una carta di bordo a valori nel semispazio $\mathbb{H}^n = \{x^n \ge 0\}$ (@def:smf-half-space). Questo non dipende dalla carta di bordo, poiché una transizione manda $\partial \mathbb{H}^n$ in se stessa e l'interno nell'interno, quindi $\partial y^n / \partial x^n > 0$ sul bordo.

::: definition def:stk-boundary-orientation (Orientamento del bordo) {lean="none: the definition uses the smooth structure of the boundary, which Mathlib does not have"}
Sia $M$ una varietà orientata di dimensione $n \ge 1$ con bordo. L'**orientamento del bordo** di $\partial M$ dichiara positiva una base $(v_1, \dots, v_{n-1})$ di $T_p\partial M$ se $(N, v_1, \dots, v_{n-1})$ è una base positiva di $T_pM$ per un vettore uscente $N$. Per $n = 1$, un punto di bordo riceve il segno $+1$ se un vettore uscente è una base positiva di $T_pM$, e $-1$ altrimenti.
:::

In breve, la normale esterna viene per prima. Due vettori uscenti differiscono per un multiplo positivo più un vettore tangente a $\partial M$, quindi la regola non dipende da $N$. Su $[a, b]$ con l'orientamento di $\partial_t$, il punto $b$ riceve $+1$ e $a$ riceve $-1$. Per il disco chiuso, in $p = (1, 0)$ il vettore uscente è $e_1$ e $(e_1, e_2)$ è positiva, quindi $e_2$ è positiva: la circonferenza è percorsa in senso antiorario. Sulla circonferenza interna della corona circolare in $(1, 0)$, il vettore uscente è $-e_1$ e $(-e_1, -e_2)$ è positiva, quindi la circonferenza è percorsa in senso orario. La @fig:stk-boundary disegna queste regole.

::: figure fig:stk-boundary {fig=g4-stk-boundary width=1.0}
Normale esterna per prima. (a) Il disco chiuso: in ogni punto del bordo la normale esterna $N$ e la tangente positiva $v$ formano una coppia antioraria. (b) La corona circolare: la circonferenza esterna è percorsa in senso antiorario e quella interna in senso orario, e in tutti e due i casi la regione sta a sinistra. (c) Un cilindro pieno: sulla faccia superiore l'orientamento del bordo è antiorario visto dall'alto, su quella inferiore è orario visto dall'alto, e sulla superficie laterale è antiorario visto dall'esterno.
:::

L'orientamento del bordo è continuo. Sia $(U, x)$ una carta di bordo positiva. In un punto di bordo, $-\partial_n$ è uscente, e $(-\partial_n, \partial_1, \dots, \partial_{n-1})$ si ottiene da $(\partial_1, \dots, \partial_n)$ con $n - 1$ scambi e un cambio di segno. Quindi la carta $(x^1, \dots, x^{n-1})$ di $\partial M$ ha segno $(-1)^n$ in ogni punto. In particolare,
$$ \partial \mathbb{H}^n = \mathbb{R}^{n-1} \text{ con il segno } (-1)^n . $$ {#eq:stk-half-space-boundary}
Per $M \times [0, 1]$ con l'orientamento prodotto, con $\partial_t$ per ultimo, il vettore uscente è $\partial_t$ in $t = 1$ e $-\partial_t$ in $t = 0$. Quindi $\partial(M \times [0, 1]) = (-1)^{m} (M \times \{1\} - M \times \{0\})$ per $\dim M = m$, e per $[0, 1] \times M$ è $M \times \{1\}$ meno $M \times \{0\}$ senza il segno.

::: proposition prop:stk-boundary-sphere (La sfera come bordo) {lean="none: the statement uses the boundary orientation, which this library has not defined yet"}
L'orientamento del bordo di $S^{n-1} = \partial \bar B^n$, rispetto all'orientamento standard della palla chiusa, è l'orientamento di $S^{n-1}$ data dalla normale esterna della @sec:stk-orientation.
:::

::: proof
In $p \in S^{n-1}$ il vettore $p$ è uscente dalla palla. Una base $(v_1, \dots, v_{n-1})$ di $T_pS^{n-1}$ è positiva per l'orientamento del bordo se $(p, v_1, \dots, v_{n-1})$ è una base positiva di $\mathbb{R}^n$, e questa è la definizione dell'orientamento esterno.
:::

::: check chk:stk-volume-forms
1. $x \, dy \wedge dz + y \, dz \wedge dx + z \, dx \wedge dy$ è una forma di volume su $\mathbb{R}^3$? E su $S^2$, dopo il pullback con l'inclusione?
2. Orienta la striscia $[0, 1] \times \mathbb{R}$ con $(\partial_t, \partial_v)$. In che verso è percorsa ognuna delle due rette di bordo?
3. Dimostra che l'applicazione $(x, y, z) \mapsto (x, y, -z)$ di $S^2$ inverte l'orientamento esterno.
:::
