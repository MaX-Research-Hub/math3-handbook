---
title: Soluzioni
source: content/G3-curves-and-surfaces/09-local-gauss-bonnet/solutions.md
source_hash: "f68c3459"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:lgb-angles
1. $\mathbf{x}_r = (\cos\theta, \sin\theta, 0)$ e $\mathbf{x}_\theta = (-r\sin\theta, r\cos\theta, 0)$, quindi $E = 1$, $F = 0$, $G = r^2$ e la normale della carta è $(0, 0, 1)$. Allora $\mathbf{e}_1 = (\cos\theta, \sin\theta, 0)$ e $\mathbf{e}_2 = (-\sin\theta, \cos\theta, 0)$. Con $F = 0$, l'@eq:lgb-ab dà $a = -E_\theta/(2r) = 0$ e $b = G_r/(2r) = 1$.
2. Percorriamo la circonferenza con $r = r_0$, $\theta = s/r_0$. La sua tangente è $\mathbf{e}_2$, quindi $\varphi = \pi/2$ è costante, e l'@eq:lgb-kappa-g dà $\kappa_g = 0 + 0 + b\,\frac{d\theta}{ds} = 1/r_0$.
3. $(-\mathbf{w})' \cdot (\mathbf{N} \times (-\mathbf{w})) = \mathbf{w}' \cdot (\mathbf{N} \times \mathbf{w})$, poiché i due segni si cancellano.
:::

::: answer chk:lgb-simple-regions
1. In ogni vertice la tangente gira a destra di un angolo retto, quindi ogni angolo esterno è $-\pi/2$. I lati sono segmenti, quindi il primo membro dell'@eq:lgb-turning è $4 \cdot (-\pi/2) = -2\pi$. Una curva in senso orario ha indice di rotazione $-1$.
2. L'equatore delimita l'emisfero boreale e quello australe. Ognuno dei due contiene un polo, e la carta non copre i poli. Quindi nessuno dei due emisferi è l'immagine di una regione del dominio della carta.
3. Con gli angoli interni $\iota_i$ vale $\theta_i = \pi - \iota_i$, quindi gli angoli esterni sono $\frac{\pi}{2}$, $\frac{\pi}{2}$ e $\frac{2\pi}{3}$. La loro somma è $\frac{5\pi}{3}$, e il resto, $\frac{\pi}{3}$, viene dalla curvatura geodetica dei lati e dalla curvatura della regione.
:::

::: answer chk:lgb-theorem
1. Con $K = 1$, l'@eq:lgb-gauss-bonnet dà $\pi + A = 2\pi$, quindi $A = \pi$.
2. $\oint \kappa_g\,ds = \frac1r \cdot 2\pi r = 2\pi$, il piano ha $K = 0$ e non ci sono vertici. La somma è $2\pi$.
3. $\oint \kappa_g\,ds = 2\pi - \iint_R K\,dA$, e $\iint_R K\,dA \le 0$.
:::

::: answer chk:lgb-triangles
1. L'eccesso è $\frac{\pi}{2} + \frac{\pi}{3} + \frac{\pi}{3} - \pi = \frac{\pi}{6}$, ed è proprio l'area.
2. No. Due angoli retti danno una somma maggiore di $\pi$, poiché il terzo angolo è positivo. Ma il @thm:lgb-angle-sum dà una somma di $\pi + \iint K\,dA < \pi$.
3. Per il @thm:lgb-angle-sum con $n = 4$, $2\pi = 2\pi + \iint K\,dA$, quindi la curvatura totale è $0$.
:::

::: answer chk:lgb-holonomy
1. La calotta $z \ge \frac12$ sta a nord del parallelo di latitudine $v_0 = \pi/6$, e la sua area è $2\pi(1 - \frac12) = \pi$. Quindi l'angolo di olonomia è $\pi$: il vettore torna con il verso opposto.
2. Il cilindro ha $K = 0$, e un campo parallelo lungo la circonferenza forma un angolo costante con la circonferenza, che è una geodetica. Quindi il vettore non ruota. Il @thm:lgb-holonomy non si applica, perché la circonferenza non delimita una regione semplice; qui comunque il risultato è $0$.
3. $23.93/\lvert\sin v_0\rvert = 47.86$ dà $\lvert\sin v_0\rvert = \frac12$, quindi alle latitudini $30^\circ$ nord e sud.
:::

::: answer chk:lgb-consequences
1. No. Per il @thm:lgb-angle-sum la somma è $\pi + \iint K\,dA$, e l'integrale è negativo, poiché $K < 0$ sul triangolo, che ha area positiva.
2. La circonferenza più stretta gira attorno all'iperboloide e non è il bordo di una regione semplice. Sull'iperboloide non c'è un disco con questo bordo.
3. Per la @prop:lgb-small-loop, $K(\mathbf{p}) \approx -0.003/0.01 = -0.3$.
:::

## Esercizi

::: solution exr:lgb-three-right-angles
1. Prendiamo i vertici $(0, 0, 1)$, $(1, 0, 0)$ e $(0, 1, 0)$. I lati stanno nei piani coordinati, che si incontrano ad angolo retto, quindi tutti e tre gli angoli sono $\pi/2$. L'eccesso è $\pi/2$, e il triangolo è un ottavo della sfera, con area $4\pi/8 = \pi/2$.
2. Per il @thm:lgb-girard l'area è $r^2(\frac{3\pi}{2} - \pi) = \pi r^2/2$, e la sfera ha area $4\pi r^2$.
3. No. Per il @thm:lgb-angle-sum la somma degli angoli è $\pi + \iint K\,dA \le \pi$, ma tre angoli retti danno $\frac{3\pi}{2}$.
:::

::: solution exr:lgb-disc
1. I lati hanno $\kappa_g = 0$, ogni vertice ha angolo esterno $\pi/2$, e $K = 0$. La somma è $4 \cdot \frac{\pi}{2} = 2\pi$.
2. Percorriamo il diametro da $(-r, 0)$ a $(r, 0)$ e poi torniamo lungo la semicirconferenza. Il diametro ha $\kappa_g = 0$. La semicirconferenza ha $\kappa_g = 1/r$ e lunghezza $\pi r$, e contribuisce con $\pi$. In $(r, 0)$ la tangente passa da $(1, 0)$ a $(0, 1)$, e in $(-r, 0)$ da $(0, -1)$ a $(1, 0)$, quindi tutti e due gli angoli esterni sono $\pi/2$. La somma è $\pi + \pi = 2\pi$.
:::

::: solution exr:lgb-cap-holonomy
1. La calotta ha area $2\pi r^2(1 - \cos(\rho/r))$ e $K = 1/r^2$, quindi l'angolo di olonomia è $2\pi(1 - \cos(\rho/r))$, modulo $2\pi$.
2. Il rapporto è $1/r^2$ per ogni $\rho$. Questo è $K$ in ogni punto, come dice la @prop:lgb-small-loop nel limite.
3. Poiché $0 < 1 - \cos(\rho/r) < 2$, l'angolo è multiplo di $2\pi$ solo quando $\cos(\rho/r) = 0$, quindi per $\rho = \pi r/2$: la calotta è un emisfero e il suo bordo è una circonferenza massima.
:::

::: solution exr:lgb-spherical-area
1. Ogni triangolo ha area $4\pi/4 = \pi$, quindi la somma dei suoi angoli è $2\pi$. Le simmetrie del tetraedro permutano i vertici di un triangolo in tutti i modi possibili, quindi i suoi tre angoli sono uguali e ognuno vale $2\pi/3$.
2. Siano $A = (1, 1, 1)/\sqrt3$, $B = (1, -1, -1)/\sqrt3$, $C = (-1, 1, -1)/\sqrt3$. Allora $A \cdot B = A \cdot C = B \cdot C = -\frac13$. Le tangenti in $A$ sono $\mathbf{t}_B = B + \frac13 A$ e $\mathbf{t}_C = C + \frac13 A$, con $\mathbf{t}_B \cdot \mathbf{t}_C = -\frac13 - \frac29 + \frac19 = -\frac49$ e $\lVert \mathbf{t}_B \rVert^2 = \lVert \mathbf{t}_C \rVert^2 = 1 - \frac29 + \frac19 = \frac89$. Quindi il coseno dell'angolo è $-\frac12$, e l'angolo è $2\pi/3$.
3. Ogni quadrilatero ha area $4\pi/6 = 2\pi/3$. Per il @thm:lgb-angle-sum con $n = 4$, la somma degli angoli è $2\pi + 2\pi/3$, e per simmetria ogni angolo è $2\pi/3$. Tre facce del cubo si incontrano in ogni vertice, e $3 \cdot 2\pi/3 = 2\pi$, come deve essere.
:::

::: solution exr:lgb-pseudosphere-triangle
1. Un centro $(c, 0)$ equidistante da $A$ e $C$ soddisfa $c^2 + 2.25 = (1.5 - c)^2 + 6.25$, quindi $c = 25/12$ e $R_1^2 = 949/144$, $R_1 \approx 2.5672$. Per $B$ e $C$, $c^2 + 16 = (1.5 - c)^2 + 6.25$ dà $c = -5/2$ e $R_2^2 = 89/4$, $R_2 \approx 4.7170$.
2. La tangente a una semicirconferenza è perpendicolare al raggio. In $A$ il raggio è $(-\frac{25}{12}, \frac32)$, quindi la tangente ad $AC$ punta nella direzione $(\frac32, \frac{25}{12})$, e il suo angolo con la direzione verso l'alto di $AB$ ha tangente $\frac{3/2}{25/12} = \frac{18}{25}$: $35.75^\circ$. In $B$ il raggio è $(\frac52, 4)$ e la tangente a $BC$ punta nella direzione $(4, -\frac52)$; rispetto alla direzione verso il basso la tangente dell'angolo è $\frac85$: $57.99^\circ$. In $C$ l'angolo tra le circonferenze è l'angolo tra i raggi $(-\frac{7}{12}, \frac52)$ e $(4, \frac52)$, con coseno $94/\sqrt{84461} \approx 0.3234$: $71.13^\circ$. La somma è $164.88^\circ$.
3. Con $v_1(u) = \sqrt{R_1^2 - (u - \frac{25}{12})^2}$ in basso e $v_2(u) = \sqrt{R_2^2 - (u + \frac52)^2}$ in alto, l'integrale interno è $1/v_1 - 1/v_2$, e
$$ A = \arcsin\frac{25}{\sqrt{949}} - \arcsin\frac{7}{\sqrt{949}} - \arcsin\frac{8}{\sqrt{89}} + \arcsin\frac{5}{\sqrt{89}} \approx 0.26394 . $$
Quindi $\pi - A \approx 2.87765$, che è $164.88^\circ$.
:::

::: solution exr:lgb-latitude-region
1. La normale è $\mathbf{x}$, la tangente è $\mathbf{e}_1$ (a est) e $\mathbf{N} \times \mathbf{e}_1 = \mathbf{e}_2$ punta a nord, verso la calotta. Quindi la calotta sta a sinistra. Il bordo ha $\kappa_g = \tan v_0$ e lunghezza $2\pi\cos v_0$, quindi $\oint \kappa_g\,ds = 2\pi\sin v_0$. La calotta ha $K = 1$ e area $2\pi(1 - \sin v_0)$. La somma è $2\pi$.
2. La curva inversa $\boldsymbol{\beta}(s) = \boldsymbol{\alpha}(-s)$ ha $\boldsymbol{\beta}' = -\boldsymbol{\alpha}'$ e $\boldsymbol{\beta}'' = \boldsymbol{\alpha}''$, quindi la sua curvatura geodetica $\boldsymbol{\beta}'' \cdot (\mathbf{N} \times \boldsymbol{\beta}')$ è $-\tan v_0$. La calotta australe sta alla sua sinistra, con area $2\pi(1 + \sin v_0)$. La somma è $-2\pi\sin v_0 + 2\pi(1 + \sin v_0) = 2\pi$.
3. La carta stereografica dal polo sud (della @prop:rsf-stereographic), in cui la calotta è un disco attorno all'origine. Per la calotta australe, la carta dal polo nord.
:::

::: solution exr:lgb-paris
1. $\sin 48.85^\circ \approx 0.7530$. In un giorno siderale il piano ruota di $360^\circ \cdot 0.7530 \approx 271.1^\circ$, in senso orario, cioè $11.33^\circ$ all'ora. Un giro completo richiede $23.93/0.7530 \approx 31.8$ ore.
2. Il periodo è $2\pi\sqrt{67/9.81} \approx 16.42$ s. In un'oscillazione il piano ruota di $11.33^\circ \cdot 16.42/3600 \approx 0.052^\circ$, circa $3$ minuti d'arco.
3. $360^\circ \lvert\sin v_0\rvert = 90^\circ$ dà $\lvert\sin v_0\rvert = \frac14$, quindi $v_0 \approx \pm 14.48^\circ$.
:::

::: solution exr:lgb-angle-derivative
Suggerimento. Deriviamo: $\mathbf{w}' = \varphi'(-\sin\varphi\,\mathbf{v} + \cos\varphi\,\mathbf{u}) + \cos\varphi\,\mathbf{v}' + \sin\varphi\,\mathbf{u}'$. Poiché $\mathbf{v}$ e $\mathbf{u}$ sono versori, $\mathbf{v}' \cdot \mathbf{v} = \mathbf{u}' \cdot \mathbf{u} = 0$, e poiché $\mathbf{u} \cdot \mathbf{v} = 0$, vale $\mathbf{u}' \cdot \mathbf{v} = -\mathbf{v}' \cdot \mathbf{u}$. Il prodotto scalare con $\cos\varphi\,\mathbf{u} - \sin\varphi\,\mathbf{v}$ è allora $\varphi' + (\cos^2\varphi + \sin^2\varphi)\,\mathbf{v}' \cdot \mathbf{u}$, e per l'@eq:lgb-algebraic $\mathbf{v}' \cdot \mathbf{u} = [D\mathbf{v}/dt]$.
:::

::: solution exr:lgb-cylinder-geodesics
Suggerimento. La carta è un'isometria locale dal piano, quindi le immagini delle rette $u = 0$ e $v = cu$ sono geodetiche. Per $t = 2\pi$ l'elica è in $\mathbf{x}(2\pi, 2\pi c) = \mathbf{x}(0, 2\pi c)$. In tutti e due i punti l'angolo tra le due geodetiche è l'angolo tra $(0, 1)$ e $(1, c)$, cioè $\arctan(1/c)$. Una regione semplice delimitata dai due archi avrebbe $K = 0$, $\kappa_g = 0$ e due vertici, quindi il @thm:lgb-gauss-bonnet darebbe $\theta_1 + \theta_2 = 2\pi$. Ma ogni angolo esterno è minore di $\pi$. La curva chiusa formata dai due archi gira una volta attorno al cilindro, e nessuna delle due parti in cui lo divide è una regione compatta, quindi non esiste una regione semplice e la @prop:lgb-no-digon non dice nulla.
:::

::: solution exr:lgb-annulus
Suggerimento. 1. Per l'@exr:lgb-latitude-region, $\oint \kappa_g\,ds$ è $2\pi\sin v_1$ sulla circonferenza inferiore e $-2\pi\sin v_2$ su quella superiore. La fascia ha area $2\pi(\sin v_2 - \sin v_1)$. La somma è $0$. 2. Ogni taglio è percorso una volta in ogni senso, quindi gli integrali di $\kappa_g$ lungo i tagli si cancellano. In ognuna delle quattro estremità dei tagli, gli angoli interni di $R_1$ e $R_2$ hanno somma $\pi$, quindi i loro angoli esterni hanno somma $2\pi - \pi = \pi$. Sommando i due teoremi otteniamo $4\pi = \oint_{\partial Z} \kappa_g\,ds + \iint_Z K\,dA + 4\pi$. Il Capitolo 10 unisce questo risultato e quello per un disco in un'unica formula con la caratteristica di Eulero.
:::

::: solution exr:lgb-holonomy-per-area
Suggerimento. 1. Qui $a = \sin v$ e $b = 0$, quindi $\psi' = -u'\sin v$. Sul lato inferiore $u$ va da $u_0$ a $u_1$ con $v = v_0$, e questo aggiunge $-(u_1 - u_0)\sin v_0$. Sul lato superiore $u$ torna con $v = v_1$, e questo aggiunge $(u_1 - u_0)\sin v_1$. Sui lati verticali $u' = 0$. Il riferimento è lo stesso all'inizio e alla fine. 2. L'area è $(u_1 - u_0)\big(2(v_1 - v_0) + \sin v_1 - \sin v_0\big)$, e il rapporto $(\sin v_1 - \sin v_0)/\big(2(v_1 - v_0) + \sin v_1 - \sin v_0\big)$ tende a $\cos v_0/(2 + \cos v_0) = K$. 3. $v_0 = 1$, $v_1 = \pi - 1$: la curvatura positiva della parte esterna cancella la curvatura negativa della parte interna.
:::

::: solution exr:lgb-gauss1827
Fonte: Articoli 20 e da 26 a 29 di [@gauss1827]. 1. Per il @thm:gcv-area-ratio l'area orientata dell'immagine di una regione piccola con $\mathbf{N}$ è circa $K$ volte la sua area, e sommando su una suddivisione fine otteniamo $\iint K\,dA$. 2. Per $n = 3$, il @thm:lgb-angle-sum dice che la somma degli angoli meno $\pi$ è $\iint_T K\,dA$, che è l'enunciato di Gauss, poiché le linee più brevi sono geodetiche. 3. Sulla sfera l'eccesso è l'area divisa per $r^2$, e un triangolo con lati di circa $\ell$ ha area dell'ordine di $\ell^2$. Un triangolo equilatero con lati di $100$ km ha area $\frac{\sqrt3}{4}\,100^2 \approx 4330$ km$^2$, quindi l'eccesso è $4330/6371^2 \approx 1.067 \cdot 10^{-4}$, circa $22''$.
:::

::: solution exr:lgb-bonnet1848
Fonte: [@bonnet1848]. 1. Una parte con la geometria di un disco e bordo liscio è una regione semplice senza vertici, e la curvatura integrale è $\iint K\,dA$. 2. In un vertice con angolo esterno $\theta$, sostituiamo il vertice con un piccolo arco lungo cui la tangente ruota di $\theta$. L'arco aggiunge circa $\theta$ a $\oint \kappa_g\,ds$, e la variazione dell'area tende a $0$. Nel limite la formula di Bonnet diventa l'@eq:lgb-gauss-bonnet con i vertici, e per un triangolo geodetico dà il @thm:lgb-angle-sum. 3. Per la fascia dell'@exr:lgb-annulus la somma è $0$, non $2\pi$.
:::

::: solution exr:lgb-foucault1851
Fonte: [@foucault1851]. 1. Con $v_0 = \pi/2$, $\sin v_0 = 1$: il piano ruota rispetto al suolo di $2\pi$ a ogni rotazione della Terra. 2. Per la @prop:lgb-foucault il campo parallelo ruota rispetto a $\mathbf{e}_1$ di $2\pi\sin v_0$ a ogni rotazione, e $2\pi$ è la rotazione della Terra. 3. Sia $\omega$ la velocità angolare della Terra lungo il suo asse. Alla latitudine $v_0$ la componente verticale è $\omega\sin v_0$ e quella orizzontale è $\omega\cos v_0$ lungo il meridiano. La componente orizzontale inclina il suolo attorno a un asse orizzontale e non lo fa ruotare attorno alla verticale; la componente verticale fa ruotare il suolo sotto il piano alla velocità $\omega\sin v_0$.
:::

::: solution exr:lgb-torus-holonomy-compute
1. Con il pezzo $t \mapsto (2\pi t, v_0)$ gli angoli sono $-3.012320$, $0.996067$, $0.569901$ e $-0.886683$, cioè $-2\pi\sin v_0$ riportato in $(-\pi, \pi]$. Come nell'@exr:lgb-holonomy-per-area, integriamo $\psi' = -u'\sin v$ lungo il bordo di $[0, 2\pi] \times [v_0, \pi]$: i lati verticali percorrono lo stesso meridiano in versi opposti, e il lato $v = \pi$ aggiunge $0$. Il risultato $2\pi(\sin\pi - \sin v_0)$ è l'integrale di $\cos v$ sul rettangolo, cioè la curvatura totale della fascia tra $v = v_0$ e $v = \pi$.
2. Tutti e tre valgono $0$: il meridiano ha $u' = 0$, e $\sin v = 0$ sui due equatori.
3. I rapporti sono circa $0.28799$, $0.29109$ e $0.29186$, con errori $-4.13 \cdot 10^{-3}$, $-1.03 \cdot 10^{-3}$ e $-2.6 \cdot 10^{-4}$ rispetto a $K \approx 0.29212$. Ogni volta che $\rho$ si dimezza, l'errore si divide per $4$.
:::

::: solution exr:lgb-lean
Gli angoli interni di un triangolo hanno somma $\pi$, e i tre angoli esterni sono $\pi$ meno questi. Con $p_3 = C$ e il fatto $B \ne A$, il lemma di Mathlib `angle_add_angle_add_angle_eq_pi` dà $\angle A B C + \angle B C A + \angle C A B = \pi$. Questi sono i tre angoli dell'obiettivo, quindi `linarith` lo chiude.

```lean
open EuclideanGeometry in
example (A B C : EuclideanSpace ℝ (Fin 2)) (hAB : A ≠ B) (hBC : B ≠ C) (hCA : C ≠ A) :
    (Real.pi - ∠ C A B) + (Real.pi - ∠ A B C) + (Real.pi - ∠ B C A) = 2 * Real.pi := by
  have h := angle_add_angle_add_angle_eq_pi C hAB.symm
  linarith
```
:::
