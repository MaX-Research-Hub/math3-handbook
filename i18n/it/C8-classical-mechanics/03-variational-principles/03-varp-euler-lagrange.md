---
title: L'equazione di Euleroo-Lagrange
source: content/C8-classical-mechanics/03-variational-principles/03-varp-euler-lagrange.md
source_hash: "6dbeb77a"
translator: agent
reviewed_by: ""
---

La formula della prima variazione e il lemma fondamentale trasformano una questione su tutte le curve in un'equazione differenziale per una curva [@arnold1989, §12].

## L'equazione

::: theorem thm:varp-euler-lagrange (Equazione di Euleroo-Lagrange)
Sia $q \colon [a, b] \to \mathbb{R}^n$ una curva ammissibile per cui $t \mapsto L_v(q(t), q'(t), t)$ è di classe $C^1$. Questo vale quando $L$ e $q$ sono di classe $C^2$. Allora $q$ è una curva stazionaria di $S$ esattamente quando
$$ \frac{d}{dt} \frac{\partial L}{\partial v^i}(q, q', t) = \frac{\partial L}{\partial q^i}(q, q', t) , \qquad i = 1, \dots, n , \quad a \le t \le b . $$ {#eq:varp-euler-lagrange}
Questa è l'**equazione di Euleroo-Lagrange** di $L$.
:::

::: proof
Sia $f = L_q - \frac{d}{dt}L_v$ lungo $q$, una funzione continua. Per $h$ con $h(a) = h(b) = 0$, l'@eq:varp-first-variation-parts dà $\delta S(q)[h] = \int_a^b f \cdot h \, dt$. Se $f = 0$, allora $q$ è stazionaria. Se $q$ è stazionaria, l'integrale si annulla per ogni $h$ liscia che si annulla vicino ad $a$ e a $b$, e quindi $f = 0$ per il @lem:varp-fundamental.
:::

::: lean thm:varp-euler-lagrange
:::

L'equazione è locale: un pezzo di una curva stazionaria è stazionario. È l'equazione di Lagrange del Capitolo 2, ora con un integrando arbitrario. Per $L = \frac12 v^2 - \frac12 q^2$ ottieni $q'' = -q$, l'equazione dell'oscillatore.

::: example ex:varp-lines (Rette)
La lunghezza in $\mathbb{R}^n$ ha $L = \lvert v \rvert$ sull'insieme $v \ne 0$. Allora $L_q = 0$ e $L_v = v/\lvert v \rvert$. Una curva di classe $C^2$ regolare $\sigma$ è stazionaria esattamente quando $\sigma'/\lvert\sigma'\rvert$ è costante, cioè quando $\sigma$ è un segmento percorso in una direzione con velocità arbitraria. Per i grafici $y(x)$ nel piano, l'@exr:varp-lines ottiene lo stesso risultato.
:::

## Un primo integrale

::: proposition prop:varp-beltrami (Identità di Beltrami)
Sia $L(q, v)$ di classe $C^2$ e indipendente da $t$, e sia $q$ una curva ammissibile di classe $C^2$. Se $q$ risolve l'@eq:varp-euler-lagrange, allora
$$ q' \cdot L_v(q, q') - L(q, q') = \text{const} . $$ {#eq:varp-beltrami}
Viceversa, sia $n = 1$, valga l'@eq:varp-beltrami e ogni sottointervallo di $[a, b]$ contenga un punto con $q' \ne 0$. Allora $q$ risolve l'@eq:varp-euler-lagrange.
:::

::: lean prop:varp-beltrami
:::

La dimostrazione è nell'@exr:varp-beltrami. Si basa sull'identità
$$ \frac{d}{dt}\big( q' \cdot L_v - L \big) = q' \cdot \Big( \frac{d}{dt} L_v - L_q \Big) . $$ {#eq:varp-beltrami-identity}
In meccanica il primo membro dell'@eq:varp-beltrami è la funzione energia (@def:lagm-energy-function). Per $n = 1$ riduce l'equazione di Euleroo-Lagrange a un'equazione del primo ordine.

::: pitfall pit:varp-constants (Soluzioni costanti del primo integrale)
Una curva costante ha $q' = 0$, quindi soddisfa l'@eq:varp-beltrami per ogni $L$. Risolve l'equazione di Euleroo-Lagrange solo se lì $L_q = 0$. Dopo ogni uso dell'@eq:varp-beltrami, controlla dove $q' = 0$.
:::

## La brachistocrona

Per un filo che è un grafico $y(x)$ sopra $0 \le x \le a$, l'@eq:varp-descent-time è l'integrale di
$$ L(y, y') = \sqrt{\frac{1 + y'^2}{2gy}} , \qquad y > 0 . $$ {#eq:varp-brachistochrone-l}
In $x = 0$ il filo ha $y = 0$, e lì $L$ non è definita.

::: proposition prop:varp-brachistochrone (La brachistocrona) {lean="none: the proof needs a change of variables for curves that are not smooth at the start, which is not done in Lean"}
Siano $a > 0$, $b > 0$ e $r > 0$.

1. Il grafico della cicloide $x = r(\theta - \sin\theta)$, $y = r(1 - \cos\theta)$, $0 < \theta < 2\pi$, risolve l'equazione di Euleroo-Lagrange dell'@eq:varp-brachistochrone-l su $0 < x < 2\pi r$.
2. Esiste un unico $r > 0$ e un unico $\theta_1 \in (0, 2\pi)$ che danno una cicloide con $(x(\theta_1), y(\theta_1)) = (a, b)$. Il suo tempo di discesa è $\theta_1\sqrt{r/g}$.
3. Considera tutte le funzioni continue $y \colon [0, a] \to \mathbb{R}$ con $y(0) = 0$ e $y(a) = b$ che sono positive e di classe $C^1$ su $(0, a]$. Tra queste, la cicloide della parte 2 ha il tempo di discesa minore, ed è l'unica con questo tempo.
:::

Tre di queste curve sono nella @fig:varp-cycloid.

::: figure fig:varp-cycloid {fig=c8-varp-cycloid width=0.8}
Una circonferenza di raggio $r = 1$ rotola sotto la retta $y = 0$, e un suo punto traccia la cicloide. Le cicloidi in scala sono le brachistocrone dei punti segnati. Quella verso $(5, 1)$ scende fino alla profondità $1.789660$ e risale.
:::

::: proof
*Parte 1.* Per $0 < \theta < 2\pi$ si ha $dx/d\theta = r(1 - \cos\theta) > 0$. Quindi $y$ è una funzione liscia e positiva di $x$, con $y' = \sin\theta/(1 - \cos\theta) = \cot(\theta/2)$. Per l'@eq:varp-brachistochrone-l,
$$ y' L_v - L = \frac{1}{\sqrt{2gy}} \Big( \frac{y'^2}{\sqrt{1 + y'^2}} - \sqrt{1 + y'^2} \Big) = \frac{-1}{\sqrt{2g\,y(1 + y'^2)}} . $$ {#eq:varp-brachistochrone-integral}
Sulla cicloide $y(1 + y'^2) = 2r\sin^2(\theta/2)/\sin^2(\theta/2) = 2r$, quindi questa quantità è costante. Poiché $y' = 0$ solo in $\theta = \pi$, si applica il viceversa della @prop:varp-beltrami.

*Parte 2.* Il rapporto $x/y = (\theta - \sin\theta)/(1 - \cos\theta)$ non dipende da $r$. La sua derivata ha il segno di
$$ (1 - \cos\theta)^2 - (\theta - \sin\theta)\sin\theta = 4\sin\tfrac\theta2 \, \Big( \sin\tfrac\theta2 - \tfrac\theta2\cos\tfrac\theta2 \Big) . $$
Con $\varphi = \theta/2 \in (0, \pi)$, la funzione $\sin\varphi - \varphi\cos\varphi$ vale $0$ in $0$ e ha derivata $\varphi\sin\varphi > 0$. Quindi $x/y$ è strettamente crescente. Tende a $0$ per $\theta \to 0$ e a $\infty$ per $\theta \to 2\pi$. Assume il valore $a/b$ per un unico $\theta_1$, e allora $r = b/(1 - \cos\theta_1)$. Il tempo è dato dall'@eq:varp-cycloid-time.

*Parte 3.* Poni $z = \sqrt y$. Allora $y' = 2zz'$, e $\sqrt{2g} \, T = \int_0^a F(z, z') \, dx$ con
$$ F(z, w) = \sqrt{z^{-2} + 4w^2} , \qquad z > 0 . $$ {#eq:varp-convex-integrand}
Questa $F$ è la lunghezza del vettore $(1/z, 2w)$. Poiché $1/z$ è strettamente convessa, la lunghezza cresce con la prima componente $1/z > 0$, e la lunghezza è una funzione convessa, quindi $F$ è convessa. È strettamente convessa sui segmenti lungo i quali $z$ non è costante. Sia $z$ la funzione che corrisponde alla cicloide della parte 2, e sia $u \ne z$ quella di un'altra curva con tempo finito. Per la @prop:ext-convex-tangent, in ogni $x \in (0, a]$,
$$ F(u, u') - F(z, z') \ge F_z \cdot (u - z) + F_w \cdot (u' - z') , $$ {#eq:varp-tangent-inequality}
con le derivate calcolate in $(z, z')$, e con disuguaglianza stretta dove $u(x) \ne z(x)$, per la convessità stretta e la stessa disuguaglianza nel punto medio.

Sia $0 < \delta < a$. Una variazione $z_s$ di $z$ su $[\delta, a]$ dà la variazione $z_s^2$ di $y$. Quindi $z$ è stazionaria per $F$ su $[\delta, a]$, poiché $y$ è stazionaria per la parte 1. Quindi $F_z = \frac{d}{dx} F_w$, e il secondo membro dell'@eq:varp-tangent-inequality è la derivata di $F_w \cdot (u - z)$. Poiché $u(a) = z(a)$, l'integrale del primo membro su $[\delta, a]$ è almeno $-F_w(\delta)\,(u(\delta) - z(\delta))$. Ora $\lvert F_w \rvert = 4\lvert w \rvert/F \le 2$, e $u(\delta) - z(\delta) \to 0$ per $\delta \to 0$. Quindi l'integrale su $[0, a]$ è almeno $0$. È positivo, poiché l'@eq:varp-tangent-inequality è stretta su qualche intervallo.
:::

Quindi non sappiamo solo che la cicloide è stazionaria su ogni intervallo lontano dall'inizio. Sappiamo che è il grafico più veloce. La dimostrazione non copre le curve che non sono grafici rispetto all'asse $x$. Per il punto $(\pi, 2)$ della @fig:varp-cycloid la parte 2 dà $\theta_1 = \pi$ e $r = 1$. Per $(1, 1)$ dà $\theta_1 = 2.412011$ e $r = 0.572917$, con il tempo $0.582895$ s contro $0.638551$ s sulla retta. Per $(5, 1)$ dà $\theta_1 = 4.594586 > \pi$, $r = 0.894830$ e $1.387657$ s contro $2.302328$ s.

## La catenaria

::: example ex:varp-catenary (Un film di sapone tra due anelli)
Un film di sapone tra due anelli di raggio $1$ con centri $(\pm\ell, 0)$ sull'asse $x$ è una superficie di area minima. Una superficie di rotazione con profilo $y(x) > 0$ ha area $2\pi\int_{-\ell}^{\ell} y\sqrt{1 + y'^2} \, dx$. L'equazione di Euleroo-Lagrange di $L = y\sqrt{1 + y'^2}$ è
$$ y\,y'' = 1 + y'^2 , $$ {#eq:varp-catenary}
come nell'@exr:varp-catenary. Le sue soluzioni sono le catenarie $y = c\cosh((x - x_0)/c)$ con $c > 0$. Gli estremi alla stessa altezza danno $x_0 = 0$ e $c\cosh(\ell/c) = 1$. Con $u = \ell/c$ si ha
$$ \ell = \frac{u}{\cosh u} , \qquad c = \frac{1}{\cosh u} . $$ {#eq:varp-catenary-ends}
La derivata di $u/\cosh u$ ha il segno di $1 - u\tanh u$, e $u\tanh u$ cresce da $0$ a $\infty$. Quindi $\ell$ cresce fino a $u^* = 1.199679$ e poi decresce fino a $0$. Il suo valore massimo è $\ell^* = 0.662743$. Esistono due catenarie per $\ell < \ell^*$, una per $\ell = \ell^*$ e nessuna per $\ell > \ell^*$ (@fig:varp-catenary).

Per $\ell = 0.5$ i raggi della strozzatura sono $c = 0.848338$ e $0.235095$, con le aree $5.991797$ e $6.845655$. Due dischi che riempiono gli anelli hanno area $2\pi = 6.283185$. Tutte e due le catenarie sono stazionarie, ma la seconda non è nemmeno migliore dei dischi.
:::

::: figure fig:varp-catenary {fig=c8-varp-catenary width=0.8}
A sinistra: le due catenarie per $(\pm 0.5, 1)$. A destra: la semidistanza $\ell = u/\cosh u$ degli anelli in funzione di $u = \ell/c$. Una retta orizzontale incontra il grafico due volte sotto $\ell^* = 0.662743$ e non lo incontra affatto sopra.
:::

::: check chk:varp-euler-lagrange
1. Scrivi l'equazione di Euleroo-Lagrange di $L = \frac12 t\,v^2$ per $t > 0$ e risolvila. Perché la @prop:varp-beltrami non si applica?
2. La curva $y = c$ soddisfa l'@eq:varp-beltrami per la brachistocrona. È stazionaria?
3. Trova la brachistocrona da $(0, 0)$ a $(\pi/2 - 1, 1)$ e il suo tempo.
:::
