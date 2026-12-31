---
title: Una funzione con due punti critici
source: content/G9-differential-topology/10-exotic-spheres/03-exot-reeb.md
source_hash: "9f5c2567"
translator: agent
reviewed_by: ""
---

$M_{h,j}$ con $h + j = 1$ è una sfera di omotopia di dimensione $7$. Quindi il @thm:hcob-poincare afferma che è omeomorfa a $S^7$. Quella dimostrazione richiede tutta la potenza dell'ultimo capitolo. La dimostrazione di Milnor è più breve e dice di più: ha scritto esplicitamente una funzione.

## La funzione

Su $S^7 \subset \mathbb{H}^2$ una buona funzione di Morse è la parte reale di una coordinata, $(a, b) \mapsto \operatorname{Re}(b)$. Nelle coordinate dell'@ex:exot-hopf è $\operatorname{Re}(v)/\sqrt{1 + |u|^2}$. Usiamo la stessa formula su tutte le $M_{h,j}$ con $h + j = 1$:
$$ f(u, v) = \frac{\operatorname{Re}(v)}{\sqrt{1 + |u|^2}} . $$ {#eq:exot-function}
Questa formula vale nella prima carta. La domanda è se $f$ si prolunga alla fibra sopra $u' = 0$ e che cosa fa lì. Nelle coordinate $(u', v')$ la risposta è difficile da vedere, poiché $\operatorname{Re}(v)$ dipende da $u'$, $v'$ e dalle potenze di $u'$. Il passo giusto è sostituire $u'$ con
$$ u'' = u'(v')^{-1} . $$ {#eq:exot-second-coordinate}
L'applicazione $(u', v') \mapsto (u'', v')$ è un diffeomorfismo di $\mathbb{H} \times S^3$, e la sua inversa è $(u'', v') \mapsto (u''v', v')$. Quindi $(u'', v')$ sono coordinate nella seconda metà.

::: theorem thm:exot-topological-sphere (I fibrati di Milnor sono sfere topologiche) {lean="none: Mathlib has no theorem of Reeb and no bundles over the 4-sphere"}
Sia $h + j = \pm 1$. Allora $M_{h,j}$ ammette una funzione di Morse con esattamente due punti critici e $M_{h,j}$ è omeomorfa a $S^7$.
:::

::: proof
Per l'@exr:exot-mirror-bundle le varietà $M_{h,j}$ e $M_{-h,-j}$ sono diffeomorfe. Quindi sia $h + j = 1$.

*La seconda carta.* Sia $u \neq 0$. Per l'@eq:exot-gluing si ha $v' = u^hvu^{1-h}/|u|$, quindi $(v')^{-1} = |u|\, u^{h-1}v^{-1}u^{-h}$. Con $u' = u/|u|^2$ si ottiene
$$ u'' = \frac{u}{|u|^2} \cdot |u| \, u^{h-1}v^{-1}u^{-h} = \frac{u^h v^{-1} u^{-h}}{|u|} . $$ {#eq:exot-overlap}
Qui serviva $h + j = 1$: la potenza a sinistra è $h$ e quella a destra è $-h$, quindi si tratta di una coniugazione. La parte reale non cambia sotto una coniugazione, e $\operatorname{Re}(v^{-1}) = \operatorname{Re}(\bar{v}) = \operatorname{Re}(v)$. Quindi
$$ \operatorname{Re}(u'') = \frac{\operatorname{Re}(v)}{|u|} , \qquad |u''| = \frac{1}{|u|} , \qquad \frac{\operatorname{Re}(u'')}{\sqrt{1 + |u''|^2}} = \frac{\operatorname{Re}(v)}{\sqrt{|u|^2 + 1}} = f . $$ {#eq:exot-function-second}
Il primo membro dell'ultima equazione è liscio per ogni $(u'', v')$. Quindi $f$ è una funzione liscia su $M_{h,j}$.

*Nessun punto critico nella seconda carta.* Fissa $v'$ e la parte immaginaria di $u''$, e fai variare la parte reale $t$ di $u''$. Con $c^2 = 1 + |\operatorname{Im} u''|^2$ si ha
$$ \frac{\partial}{\partial t} \, \frac{t}{\sqrt{c^2 + t^2}} = \frac{c^2}{(c^2 + t^2)^{3/2}} > 0 . $$ {#eq:exot-no-critical}
Quindi $df \neq 0$ in ogni punto di questa carta.

*I punti critici nella prima carta.* Fissa $u$. Allora $f$ è un multiplo positivo di $\operatorname{Re}(v)$ su $S^3$. I suoi unici punti critici sono $v = 1$ e $v = -1$. Per $v = \pm 1$ fissato, la funzione $\pm (1 + |u|^2)^{-1/2}$ ha come unico punto critico $u = 0$. Quindi $df = 0$ esattamente in $(0, 1)$ e $(0, -1)$.

*Sono non degeneri.* Vicino a $(0, 1)$ poni $v = \sqrt{1 - |w|^2} + w$ con un piccolo quaternione immaginario $w$. Allora $(u, w) \in \mathbb{R}^4 \times \mathbb{R}^3$ sono coordinate, e
$$ f = \sqrt{\frac{1 - |w|^2}{1 + |u|^2}} = 1 - \tfrac12 |w|^2 - \tfrac12 |u|^2 + \text{termini di ordine almeno } 4 . $$ {#eq:exot-hessian}
Quindi $(0, 1)$ è non degenere di indice $7$. Allo stesso modo $f = -1 + \frac12|w|^2 + \frac12|u|^2 + \dots$ vicino a $(0, -1)$, e l'indice è $0$.

Ora il @thm:mrse-reeb afferma che $M_{h,j}$ è omeomorfa a $S^7$.
:::

La @fig:exot-levels mostra le due formule per $f$. Nella prima carta i livelli si chiudono attorno ai due punti critici. Nella seconda carta $f$ non ha punti critici e vale $0$ su tutta la fibra $u'' = 0$.

::: figure fig:exot-levels {fig=g9-exot-levels width=1.0}
I livelli $0, \pm 0.2, \pm 0.4, \pm 0.6, \pm 0.8$ di $f$ in tutte e due le carte. (a) Nella prima carta $f$ dipende solo da $|u|$ e $\operatorname{Re}(v)$. I due punti critici si trovano in $u = 0$ e $v = \pm 1$. (b) Nella seconda carta $f$ dipende solo dalla parte reale e dalla norma della parte immaginaria di $u''$, e cresce ovunque verso destra.
:::

## Che cosa la funzione non vede

Riguarda di nuovo l'@eq:exot-function. I numeri $h$ e $j$ non vi compaiono, e non compaiono nemmeno nell'@eq:exot-function-second. Sono nascosti nell'incollaggio delle due carte. Quindi per ogni $k$ dispari la funzione $f$ ha gli stessi livelli, gli stessi punti critici e le stesse forme hessiane.

::: example ex:exot-two-discs (Dove sta la differenza)
Taglia $M_{h,j}$ lungo il livello $f = 0$. Per il @thm:mrse-regular-interval e il lemma di Morse, tutti e due i pezzi $f \leq 0$ e $f \geq 0$ sono diffeomorfi a $D^7$. Il livello stesso è una 6-sfera. Quindi $M_{h,j}$ è fatto di due dischi standard e di un diffeomorfismo di incollaggio $\varphi_{h}$ di $S^6$. Per $h = 0$ e $h = 1$ ottieni $S^7$. Per gli altri valori di $h$ l'applicazione $\varphi_h$ contiene tutte le informazioni. Se $M_{h,j}$ è esotica, allora $\varphi_h$ non si prolunga a un diffeomorfismo di $D^7$. Nella @prop:exot-twisted dimostriamo ciò e il viceversa.
:::

Quindi tutte le $M_{h,j}$ con $h + j = 1$ sono omeomorfe tra loro. Ciò che manca è un numero che vede $k$.

::: check chk:exot-reeb
1. Sia $h + j = 1$ e $u = 2$, $v = \mathbf{i}$. Calcola $u'$, $v'$, $u''$ e tutte e due le formule per $f$.
2. Perché non possiamo usare l'@eq:exot-function per $h + j = 2$? Che cosa non va nella seconda carta?
3. Quale livello di $f$ contiene l'insieme $\operatorname{Re}(v) = 0$ della prima carta?
:::
