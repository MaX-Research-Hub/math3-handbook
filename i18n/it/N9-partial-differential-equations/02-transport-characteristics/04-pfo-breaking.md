---
title: Quando le soluzioni si rompono
source: content/N9-partial-differential-equations/02-transport-characteristics/04-pfo-breaking.md
source_hash: "06b2dd18"
translator: agent
reviewed_by: ""
---

Considera l'equazione
$$ u_t + a(u) \, u_x = 0 , \qquad u(x, 0) = g(x) , $$ {#eq:pfo-conservation}
sulla retta, con $a$ e $g$ di classe $C^1$ su $\mathbb{R}$. Per l'@ex:pfo-implicit, il valore $g(\xi)$ si propaga lungo la retta $x = \xi + a(g(\xi))t$. La velocità di un valore dipende dal valore stesso.

Se $a \circ g$ cresce, le rette si diradano. Se $a \circ g$ decresce da qualche parte, un valore più veloce parte dietro uno più lento e lo raggiunge. La @fig:pfo-breaking mostra le rette per $a(u) = u$ e $g(x) = \frac{1}{1 + x^2}$.

::: figure fig:pfo-breaking {fig=n9-pfo-breaking width=0.8}
Le rette caratteristiche di $u_t + uu_x = 0$ con $g(x) = \frac{1}{1 + x^2}$. Due qualsiasi di queste rette non si incontrano prima del tempo $T = 1.5396$. Dopo questo istante le rette vicine si intersecano nella regione in ombra, che comincia dal punto $(\sqrt3, T)$.
:::

Quando si incontrano le rette vicine? Il punto al tempo $t$ sulla retta da $\xi$ è
$$ \Phi_t(\xi) = \xi + t F(\xi) , \qquad F = a \circ g . $$ {#eq:pfo-phi}
Finché $\Phi_t'(\xi) = 1 + tF'(\xi) > 0$, l'applicazione $\Phi_t$ conserva l'ordine dei punti. Il primo istante in cui questo non avviene per qualche $\xi$ è $-1/F'(\xi)$ con il valore di $F'(\xi)$ più negativo.

::: theorem thm:pfo-breaking (Il tempo di rottura) {lean="none: Mathlib has no method of characteristics for a quasilinear first-order equation and no time of breaking"}
Siano $a, g \in C^1(\mathbb{R})$, sia $F = a \circ g$ e sia $m = \inf_{\xi \in \mathbb{R}} F'(\xi)$, ammettendo anche $m = -\infty$. Sia $T = \infty$ se $m \ge 0$, $T = -\frac1m$ se $-\infty < m < 0$ e $T = 0$ se $m = -\infty$.

1. Se $T > 0$, allora l'@eq:pfo-conservation ha una e una sola soluzione $u$ di classe $C^1$ su $\mathbb{R} \times [0, T)$. Soddisfa $u(\Phi_t(\xi), t) = g(\xi)$ per ogni $\xi \in \mathbb{R}$ e $0 \le t < T$.
2. Se $T < \infty$ e $T' > T$, allora l'@eq:pfo-conservation non ha soluzioni di classe $C^1$ su $\mathbb{R} \times [0, T')$.
3. Se $0 < T < \infty$, allora per $0 \le t < T$ la soluzione della parte 1 soddisfa
$$ \inf_{x \in \mathbb{R}} \frac{\partial}{\partial x} a\big( u(x, t) \big) = -\frac{1}{T - t} . $$ {#eq:pfo-slope}
:::

::: proof
Il piano prevede tre passi.

1. Dimostra che una soluzione $C^1$ su qualsiasi striscia è costante lungo le rette dell'@eq:pfo-lines. Questo dà l'unicità.
2. Per $t < T$, mostra che $\Phi_t$ è una biiezione di $\mathbb{R}$ e definisci $u$ ponendo $u(\Phi_t(\xi), t) = g(\xi)$.
3. Deriva questa identità rispetto a $\xi$. Così vedi che nessuna soluzione $C^1$ va oltre $T$, e trovi la pendenza.

Passo 1. Sia $u$ una soluzione $C^1$ su $\mathbb{R} \times [0, T_1)$ con $0 < T_1 \le \infty$. Fissa $\xi$, e siano $\ell(t) = \xi + tF(\xi)$ la retta da $\xi$ e $w(t) = u(\ell(t), t)$. L'equazione dà $u_t = -a(u)u_x$, quindi
$$ w' = u_t + F(\xi) u_x = \big( F(\xi) - a(w) \big) \, u_x(\ell(t), t) . $$
Questa è un'equazione differenziale ordinaria $w' = q(t) \big( F(\xi) - a(w) \big)$ con la funzione continua $q(t) = u_x(\ell(t), t)$. Il suo secondo membro è di classe $C^1$ in $w$. La costante $w = g(\xi)$ la risolve, poiché $F(\xi) = a(g(\xi))$, e assume lo stesso valore $g(\xi)$ in $t = 0$. Per l'unicità (@lem:exu-uniqueness)
$$ u(\Phi_t(\xi), t) = g(\xi) \qquad (\xi \in \mathbb{R} , \; 0 \le t < T_1) . $$ {#eq:pfo-carried}

Passo 2. Sia $T > 0$ e $0 \le t < T$. Se $m \ge 0$, allora $\Phi_t' = 1 + tF' \ge 1$. Se $m < 0$, allora $\Phi_t' \ge 1 + tm = 1 - \frac tT > 0$. In entrambi i casi $\Phi_t'$ ha un minorante positivo, quindi $\Phi_t$ è strettamente crescente e illimitata in entrambe le direzioni. È una biiezione di $\mathbb{R}$. Con l'@eq:pfo-carried questo dimostra che esiste al più una soluzione su $\mathbb{R} \times [0, T)$.

Per l'esistenza, considera $\Psi(\xi, t) = (\Phi_t(\xi), t)$. È di classe $C^1$ su $\mathbb{R}^2$ e manda $\mathbb{R} \times [0, T)$ in sé in modo biunivoco. Il determinante della sua derivata è $1 + tF'(\xi) > 0$ lì. Per il @thm:inverse-function, $\Psi$ ha un'inversa $C^1$ intorno a ogni punto di questa striscia, e questa inversa locale manda punti con $t \ge 0$ in punti con $t \ge 0$. Quindi sulla striscia coincide con l'inversa globale. Scrivi l'inversa globale come $(x, t) \mapsto (\xi(x, t), t)$; allora $\xi(x, t)$ è di classe $C^1$ su $\mathbb{R} \times [0, T)$. Poni $u(x, t) = g(\xi(x, t))$. Allora $u$ è di classe $C^1$, $u(x, 0) = g(x)$ e $u(\Phi_t(\xi), t) = g(\xi)$. Deriva questa identità rispetto a $t$ con $\xi$ fisso:
$$ u_t + F(\xi) u_x = 0 \quad \text{in } (\Phi_t(\xi), t) , \qquad F(\xi) = a(g(\xi)) = a(u) . $$
Quindi l'@eq:pfo-conservation vale in ogni punto della striscia. Questo dimostra la parte 1.

Passo 3. Sia $T < \infty$ e supponi che $u$ sia una soluzione $C^1$ su $\mathbb{R} \times [0, T')$ con $T' > T$. Per la definizione di $T$ esiste $\xi$ con $F'(\xi) < 0$ e $t_1 = -1/F'(\xi) < T'$. Deriva l'@eq:pfo-carried rispetto a $\xi$ per $t = t_1$:
$$ u_x(\Phi_{t_1}(\xi), t_1) \, \big( 1 + t_1 F'(\xi) \big) = g'(\xi) . $$ {#eq:pfo-ux}
La parentesi è $0$, quindi $g'(\xi) = 0$. Ma allora $F'(\xi) = a'(g(\xi)) g'(\xi) = 0$, e questo è assurdo. Questo dimostra la parte 2.

Per la parte 3, applica $a$ all'@eq:pfo-carried: $a(u(\Phi_t(\xi), t)) = F(\xi)$. Deriva rispetto a $\xi$, per $0 \le t < T$:
$$ \frac{\partial}{\partial x} a(u) \Big|_{(\Phi_t(\xi), t)} = \frac{F'(\xi)}{1 + tF'(\xi)} . $$ {#eq:pfo-slope-formula}
La funzione $p \mapsto \frac{p}{1 + tp}$ è continua e crescente su $[m, \infty)$, poiché $1 + tm > 0$ e la sua derivata è $(1 + tp)^{-2}$. Quindi l'estremo inferiore rispetto a $\xi$ è $\frac{m}{1 + tm} = \frac{-1/T}{1 - t/T} = -\frac{1}{T - t}$.
:::

Per $a(u) = u$ la parte 3 dice che la pendenza più negativa di $u$ è $-\frac{1}{T - t}$. Per $0 < T < \infty$ i valori di $u$ restano compresi tra $\inf g$ e $\sup g$, ma l'estremo inferiore della pendenza tende a $-\infty$ al crescere di $t$ verso $T$. Quindi la soluzione non esplode come la soluzione di $y' = y^2$; il suo grafico diventa ripido senza limite.

::: definition def:pfo-catastrophe (Catastrofe del gradiente)
Sia $u$ una soluzione $C^1$ su $\mathbb{R} \times [0, T)$ con $T < \infty$. Ha una **catastrofe del gradiente** al tempo $T$ se $u$ è limitata e $u_x$ è illimitata su $\mathbb{R} \times [t_0, T)$ per ogni $t_0 < T$.
:::

::: lean def:pfo-catastrophe
:::

Se $T$ è finito e positivo e $g$ è limitata, la soluzione del @thm:pfo-breaking ha una catastrofe del gradiente in $T$. Infatti $\frac{\partial}{\partial x} a(u) = a'(u)u_x$ e $a'$ è limitata sull'intervallo limitato dei valori di $g$. Quindi $u_x$ è illimitata, per l'@eq:pfo-slope.

::: example ex:pfo-breaking-bump (Una gobba si rompe)
Siano $a(u) = u$ e $g(x) = \frac{1}{1 + x^2}$. Qui $F' = g' = -\frac{2x}{(1 + x^2)^2}$ e
$$ g''(x) = \frac{6x^2 - 2}{(1 + x^2)^3} , $$
quindi $g'$ ha il suo minimo in $\xi_0 = \frac{1}{\sqrt3}$. Il suo valore è $m = -\frac{2}{\sqrt3} \cdot \frac{9}{16} = -\frac{3\sqrt3}{8}$ e
$$ T = \frac{8}{3\sqrt3} = 1.5396 . $$
Il valore $g(\xi_0) = \frac34$ si rompe nel punto $x = \xi_0 + \frac34 T = \frac{1}{\sqrt3} + \frac{2}{\sqrt3} = \sqrt3$. La @fig:pfo-steepening mostra cinque profili fino a questo istante.
:::

::: figure fig:pfo-steepening {fig=n9-pfo-steepening width=0.9}
La soluzione dell'@ex:pfo-breaking-bump agli istanti $0$, $0.4$, $0.8$, $1.2$ e $T = 1.5396$. Il fronte della gobba diventa più ripido e al tempo $T$ la sua tangente in $x = \sqrt3$ è verticale. L'altezza resta $1$.
:::

::: example ex:pfo-breaking-sine (Un'onda sinusoidale si rompe)
Siano $a(u) = u$ e $g(x) = \sin x$. Allora $m = \min \cos \xi = -1$ e $T = 1$. Il minimo è raggiunto in $\xi_0 = \pi$ e nei punti a distanza $2\pi k$ da esso, con $k$ intero. Poiché $g(\pi) = 0$, il punto di rottura $x = \pi$ non si muove. Per l'@eq:pfo-slope-formula la pendenza in $x = \pi$ è $\frac{-1}{1 - t}$, che vale $-2$ in $t = \frac12$ e $-10$ in $t = 0.9$.
:::

Che cosa accade al tempo $T$ stesso? Se l'estremo inferiore $m$ è raggiunto in qualche $\xi_0$, allora per l'@eq:pfo-slope-formula la pendenza di $a(u)$ lungo la retta da $\xi_0$ tende a $-\infty$. Quindi $u$ non ha un prolungamento $C^1$ fino a $t = T$ nel punto $\Phi_T(\xi_0)$. In entrambi gli esempi ciò avviene. Se $m$ non è raggiunto, allora la pendenza diventa grande solo in lontananza e la soluzione può essere di classe $C^1$ sulla striscia chiusa $\mathbb{R} \times [0, T]$. Per la parte 2 termina comunque lì.

::: pitfall pit:pfo-crossing (Disegnare il profilo oltre $T$)
Per $t > T$ i punti $(\xi + tg(\xi), g(\xi))$ formano ancora una curva liscia nel piano $(x, u)$. Sporge in avanti, come un'onda che si rompe, e ha tre altezze sopra un dato $x$. Questa curva non è il grafico di una funzione, quindi non è una soluzione. Il Capitolo 10 sostituisce la parte sporgente con un salto e ne determina la velocità.
:::

::: check chk:pfo-breaking
1. Trova $T$ per $u_t + uu_x = 0$ con $g(x) = \arctan x$ e con $g(x) = -\arctan x$.
2. Siano $a(u) = u^2$ e $g(x) = \frac{1}{1 + x}$ vicino a $x = 0$. In che direzione si muovono i valori? In quel punto il profilo diventa più ripido?
3. Siano $a(u) = u$ e $g(x) = -x^3$. Dimostra che non esiste una soluzione $C^1$ su $\mathbb{R} \times [0, T')$ per nessun $T' > 0$.
:::
