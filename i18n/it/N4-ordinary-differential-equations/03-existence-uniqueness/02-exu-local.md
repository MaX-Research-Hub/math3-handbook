---
title: Esistenza e unicità locali
source: content/N4-ordinary-differential-equations/03-existence-uniqueness/02-exu-local.md
source_hash: "c832b8cc"
translator: agent
reviewed_by: ""
---

Il teorema locale di N3 dà una soluzione su un intervallo breve a destra del tempo iniziale. Questa sezione aggiunge il lato sinistro ed enuncia il teorema per un sistema su un insieme aperto. Dimostra anche che due soluzioni che coincidono in un istante coincidono su tutto l'intervallo dove entrambe esistono. Le due affermazioni insieme sono la base del resto del capitolo.

## Il teorema

::: theorem thm:exu-picard-lindelof (Picard e Lindelöf per sistemi)
Sia $\mathbf{f} \colon U \to \mathbb{R}^n$ continua e localmente lipschitziana in $\mathbf{x}$, e sia $(t_0, \mathbf{x}_0) \in U$. Siano $a, r > 0$ tali che il rettangolo
$$ R = [t_0 - a, t_0 + a] \times \bar B(\mathbf{x}_0, r) $$
sia contenuto in $U$, sia $M > 0$ una maggiorazione per $\lVert \mathbf{f} \rVert$ su $R$, e sia $h = \min(a, r/M)$. Allora il problema di Cauchy @eq:exu-system, @eq:exu-initial ha esattamente una soluzione su $[t_0 - h, t_0 + h]$ a valori in $\bar B(\mathbf{x}_0, r)$. Le iterate di Picard convergono a essa uniformemente.
:::

::: proof
Il rettangolo $R$ è compatto, quindi il @lem:exu-compact-lipschitz dà una costante di Lipschitz $L$ per $\mathbf{f}$ su $R$. Per il @thm:cmap-picard-local esiste esattamente una soluzione $\mathbf{x}_+$ su $[t_0, t_0 + h]$ a valori nella palla. N3 ha usato la norma del massimo; per un'altra norma la stessa dimostrazione funziona, poiché usa solo la disuguaglianza triangolare e la maggiorazione per la norma di un integrale.

Per il lato sinistro, sia $\mathbf{g}(s, \mathbf{y}) = -\mathbf{f}(2t_0 - s, \mathbf{y})$ sul rettangolo riflesso. Ha la stessa maggiorazione $M$ e la stessa costante $L$. Una funzione $\mathbf{x}$ su $[t_0 - h, t_0]$ risolve il problema per $\mathbf{f}$ esattamente quando $\mathbf{y}(s) = \mathbf{x}(2t_0 - s)$ risolve $\mathbf{y}' = \mathbf{g}(s, \mathbf{y})$, $\mathbf{y}(t_0) = \mathbf{x}_0$ su $[t_0, t_0 + h]$, per la regola della catena. Quindi esiste esattamente una soluzione $\mathbf{x}_-$ su $[t_0 - h, t_0]$ a valori nella palla.

Sia $\mathbf{x}$ uguale a $\mathbf{x}_-$ su $[t_0 - h, t_0]$ e a $\mathbf{x}_+$ su $[t_0, t_0 + h]$. Entrambe soddisfano l'equazione integrale @eq:exu-integral sui rispettivi intervalli, quindi $\mathbf{x}$ la soddisfa su $[t_0 - h, t_0 + h]$. È continua, quindi è una soluzione per il @lem:ode-integral-equation. Una soluzione sull'intero intervallo a valori nella palla si restringe a soluzioni sulle due metà, e queste sono $\mathbf{x}_-$ e $\mathbf{x}_+$. Le iterate convergono su ciascuna metà per N3, quindi convergono sull'intero intervallo.
:::

::: lean thm:exu-picard-lindelof
:::

La limitazione $h \le r/M$ si vede in un disegno. Una soluzione parte da $\mathbf{x}_0$ e si muove con velocità $\lVert \mathbf{x}' \rVert \le M$ finché resta nel rettangolo. Nel tempo $|t - t_0|$ percorre al massimo la distanza $M|t - t_0|$, quindi non può uscire dalla palla prima di $|t - t_0| = r/M$. La @fig:exu-picard-box mostra ciò per un'equazione: la soluzione resta nel cono di pendenze $\pm M$ attorno al punto iniziale, e il cono esce dal rettangolo per i lati quando $r/M < a$.

::: figure fig:exu-picard-box {fig=n4-exu-picard-box width=0.75}
Il teorema per $y' = y^2$, $y(0) = 1$ con $a = 1$ e $r = 1$. Il rettangolo $R = [-1, 1] \times [0, 2]$ dà $M = 4$, quindi $h = \tfrac14$. Le linee tratteggiate sono $y = 1 \pm 4t$, e la soluzione $y = 1/(1 - t)$ (in colore) resta nel cono colorato tra esse. Il teorema promette la soluzione su $[-\tfrac14, \tfrac14]$. La soluzione esiste su $(-\infty, 1)$ ed esce dal rettangolo in $t = \tfrac12$.
:::

::: example ex:exu-box-quadratic (L'intervallo per $y' = y^2$)
Prendi $y' = y^2$, $y(0) = 1$ su $U = \mathbb{R}^2$. Un rettangolo con $a > 0$ e $r > 0$ dà $M = (1 + r)^2$ e $h = \min(a, r/(1 + r)^2)$. La funzione $r/(1 + r)^2$ ha massimo $\tfrac14$ in $r = 1$, quindi nessuna scelta del rettangolo dà più di $h = \tfrac14$. La soluzione $1/(1 - t)$ esiste su $(-\infty, 1)$. Il teorema vede solo un rettangolo e non può vedere che la soluzione continua. La @sec:exu-maximal continua la soluzione da un rettangolo all'altro.
:::

## Unicità su ogni intervallo comune

Il teorema dà l'unicità tra le soluzioni a valori nella palla. Una soluzione su un intervallo breve resta nella palla per l'argomento della velocità, ma una soluzione su un intervallo lungo può uscirne, e allora il teorema non dice nulla. La disuguaglianza di Grönwall dà l'unicità senza una palla.

::: lemma lem:exu-uniqueness (Unicità)
Sia $\mathbf{f}$ continua e localmente lipschitziana in $\mathbf{x}$ su $U$. Siano $\mathbf{x}$ e $\mathbf{y}$ soluzioni dell'@eq:exu-system su intervalli $J_1$ e $J_2$, e sia $\mathbf{x}(\tau) = \mathbf{y}(\tau)$ per un $\tau \in J_1 \cap J_2$. Allora $\mathbf{x} = \mathbf{y}$ su $J_1 \cap J_2$.
:::

::: proof
L'insieme $J = J_1 \cap J_2$ è un intervallo che contiene $\tau$. Sia $t_1 > \tau$ un punto di $J$; mostriamo che $\mathbf{x}(t_1) = \mathbf{y}(t_1)$. I punti a sinistra di $\tau$ seguono dalla riflessione della dimostrazione precedente.

L'insieme $K = \{ (t, \mathbf{x}(t)) : \tau \le t \le t_1 \} \cup \{ (t, \mathbf{y}(t)) : \tau \le t \le t_1 \}$ è l'unione delle immagini di due funzioni continue su $[\tau, t_1]$. Quindi è un sottoinsieme compatto di $U$ (@thm:mcont-compact-image). Per ogni $t$ i punti $(t, \mathbf{x}(t))$ e $(t, \mathbf{y}(t))$ appartengono a $K$, quindi il @lem:exu-compact-lipschitz dà un $L$ tale che
$$ \lVert \mathbf{f}(t, \mathbf{x}(t)) - \mathbf{f}(t, \mathbf{y}(t)) \rVert \le L \lVert \mathbf{x}(t) - \mathbf{y}(t) \rVert \qquad (\tau \le t \le t_1) . $$
Sia $u(t) = \lVert \mathbf{x}(t) - \mathbf{y}(t) \rVert$. Le equazioni integrali per $\mathbf{x}$ e $\mathbf{y}$, con lo stesso valore in $\tau$ danno
$$ u(t) = \Big\lVert \int_\tau^t \big( \mathbf{f}(s, \mathbf{x}(s)) - \mathbf{f}(s, \mathbf{y}(s)) \big) \, ds \Big\rVert \le L \int_\tau^t u(s) \, ds . $$
La funzione $u$ è continua e $u \ge 0$, quindi la disuguaglianza di Grönwall con $C = 0$ (@thm:gronwall) dà $u = 0$ su $[\tau, t_1]$.
:::

Il lemma è il motivo per cui la condizione di Lipschitz è importante. L'esistenza richiede solo la continuità, come mostra la @sec:exu-peano. L'unicità richiede di più, e senza la condizione le soluzioni possono separarsi.

Due casi del teorema non richiedono un rettangolo. Se $\mathbf{f}$ è continua su $J \times \mathbb{R}^n$ per un intervallo $J$ e soddisfa una condizione di Lipschitz su ogni striscia $[a, b] \times \mathbb{R}^n$ con $[a, b] \subseteq J$, allora il @thm:cmap-picard-lindelof dà una soluzione su ciascun tale $[a, b]$ che contiene $t_0$. Per il lemma queste soluzioni coincidono dove i loro intervalli si intersecano, quindi definiscono un'unica soluzione su tutto $J$. Ciò si applica ai sistemi lineari $\mathbf{x}' = A(t)\mathbf{x} + \mathbf{b}(t)$ con coefficienti continui su $J$, che il Capitolo 5 studia, e al pendolo su $\mathbb{R}$.

::: example ex:exu-picard-pendulum (Iterate di Picard per il pendolo)
Per il pendolo @eq:exu-pendulum con $\mathbf{x}(0) = (0, 1)$, le iterate iniziano dalla costante $(0, 1)$. La prima iterata è $\varphi_1(t) = (t, 1)$, poiché $x_2 = 1$ e $\sin 0 = 0$. La seconda è $\varphi_2(t) = \big( t, 1 - \int_0^t \sin s \, ds \big) = (t, \cos t)$. La terza è $\varphi_3(t) = (\sin t, \cos t)$, poiché $\int_0^t \cos s \, ds = \sin t$ e $\int_0^t \sin s \, ds = 1 - \cos t$. Questa è la soluzione del pendolo lineare $\theta'' = -\theta$, e per $t$ piccolo è vicina alla soluzione esatta. Le iterate convergono su ogni intervallo, per la costante di Lipschitz globale $L = 1$, ma lentamente quando l'intervallo è lungo: la maggiorazione di N3 ha il fattore $e^{2L(b - a)}$.
:::

::: check chk:exu-local
1. Per $y' = 1 + y^2$, $y(0) = 0$, calcola l'intervallo $[-h, h]$ del @thm:exu-picard-lindelof per il rettangolo con $a = 2$ e $r = 1$. Quale $r$ dà l'$h$ più grande?
2. Perché la soluzione del @thm:exu-picard-lindelof su $[t_0 - h, t_0 + h]$ coincide con ogni altra soluzione dello stesso problema sull'intervallo comune, anche una che esce dalla palla?
3. Le funzioni $y = 0$ e $y = t^3$ soddisfano entrambe $y' = 3y^{2/3}$, $y(0) = 0$. Quale ipotesi del @lem:exu-uniqueness non è verificata?
:::
