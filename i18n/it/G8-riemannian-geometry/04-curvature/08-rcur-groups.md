---
title: Gruppi e submersioni
source: content/G8-riemannian-geometry/04-curvature/08-rcur-groups.md
source_hash: "88a9d241"
translator: agent
reviewed_by: ""
---

## Metriche biinvarianti

::: proposition prop:rcur-biinvariant (Curvatura di una metrica biinvariante)
Sia $G$ un gruppo di Lie con una metrica biinvariante. Per $X, Y$ ortonormali nella sua algebra di Lie
$$ K(X, Y) = \tfrac{1}{4} \, |[X, Y]|^2 . $$ {#eq:rcur-biinvariant}
:::

::: proof
Per l'@exr:lcc-lie-group si ha $R(X, Y)Y = -\frac{1}{4} [[X, Y], Y] = \frac{1}{4} [Y, [X, Y]]$. La metrica è biinvariante, quindi $\langle [Y, Z], X \rangle = -\langle Z, [Y, X] \rangle$, come nella dimostrazione della @prop:lcc-biinvariant. Con $Z = [X, Y]$ ottieni $\langle R(X, Y) Y, X \rangle = -\frac{1}{4} \langle [X, Y], [Y, X] \rangle = \frac{1}{4} |[X, Y]|^2$.
:::

Quindi $K \ge 0$, e $K(X, Y) = 0$ esattamente quando $X$ e $Y$ commutano. Su $SU(2)$ con la metrica dell'@ex:rmet-su2, che è la sfera unitaria, $K = 1$. Quindi $|[X, Y]| = 2$ per ogni coppia ortonormale.

## Formula di O'Neill

Sia $\pi \colon M \to N$ una [[riemannian-submersion|submersione riemanniana]], e scrivi $v = v^H + v^V$ per la parte orizzontale e quella verticale di un vettore di $M$. Per un campo $X$ su $N$ sia $\bar{X}$ il suo sollevamento orizzontale.

::: lemma lem:rcur-lifts (Sollevamenti di campi)
Siano $X, Y$ campi su $N$ e sia $V$ un campo verticale.

1. Il campo $[\bar{X}, V]$ è verticale.
2. $\nabla_{\bar{X}} \bar{Y} = \overline{\nabla_X Y} + \frac{1}{2} [\bar{X}, \bar{Y}]^V$.
3. Il valore di $[\bar{X}, \bar{Y}]^V$ in un punto dipende solo dai valori di $\bar{X}$ e $\bar{Y}$ in quel punto.
:::

::: proof
Il campo $\bar{X}$ è $\pi$-correlato a $X$, e $V$ a $0$ (@def:vff-related). Quindi $[\bar{X}, V]$ è $\pi$-correlato a $[X, 0] = 0$, e $[\bar{X}, \bar{Y}]$ a $[X, Y]$. Questo dimostra la parte 1, e mostra che $[\bar{X}, \bar{Y}]^H = \overline{[X, Y]}$.

Per la parte 2 si usa la formula di Koszul (@eq:lcc-koszul). Per un terzo sollevamento $\bar{Z}$ tutti i suoi termini sono i termini corrispondenti per $X, Y, Z$ su $N$, perché $\langle \bar{X}, \bar{Y} \rangle = \langle X, Y \rangle \circ \pi$. Quindi $\langle \nabla_{\bar{X}} \bar{Y}, \bar{Z} \rangle = \langle \nabla_X Y, Z \rangle \circ \pi$. Per un $V$ verticale la funzione $\langle \bar{X}, \bar{Y} \rangle$ è costante lungo le fibre, e le parentesi con $V$ sono verticali. Rimane solo $2 \langle \nabla_{\bar{X}} \bar{Y}, V \rangle = \langle [\bar{X}, \bar{Y}], V \rangle$.

Per la parte 3 sia $\varphi$ una funzione su $M$. Allora $[\bar{X}, \varphi \bar{Y}]^V = \varphi [\bar{X}, \bar{Y}]^V + (\bar{X}\varphi) \bar{Y}^V$, e $\bar{Y}^V = 0$. Quindi la parte verticale della parentesi è lineare rispetto alle funzioni sui campi orizzontali.
:::

Per la parte 3 possiamo scrivere $[u, v]^V$ per due vettori orizzontali in un punto.

::: theorem thm:rcur-oneill (Formula di O'Neill)
Siano $x, y$ vettori ortonormali in un punto di $N$ con i sollevamenti orizzontali $\bar{x}, \bar{y}$ in un punto di $M$. Allora
$$ K_N(x, y) = K_M(\bar{x}, \bar{y}) + \tfrac{3}{4} \, \big| [\bar{x}, \bar{y}]^V \big|^2 . $$ {#eq:rcur-oneill}
:::

::: proof
Estendi $x, y$ a campi commutanti $X, Y$ in un intorno del punto. Allora $A = [\bar{X}, \bar{Y}]$ è verticale. In
$$ \langle R(\bar{X}, \bar{Y}) \bar{Y}, \bar{X} \rangle = \langle \nabla_{\bar{X}} \nabla_{\bar{Y}} \bar{Y}, \bar{X} \rangle - \langle \nabla_{\bar{Y}} \nabla_{\bar{X}} \bar{Y}, \bar{X} \rangle - \langle \nabla_A \bar{Y}, \bar{X} \rangle $$
si usa il lemma. Il primo termine è $\langle \nabla_X \nabla_Y Y, X \rangle$, poiché $[\bar{Y}, \bar{Y}] = 0$. Nel secondo termine $\nabla_{\bar{X}} \bar{Y} = \overline{\nabla_X Y} + \frac{1}{2} A$, e $\langle \nabla_{\bar{Y}} A, \bar{X} \rangle = -\langle A, \nabla_{\bar{Y}} \bar{X} \rangle = \frac{1}{2} |A|^2$. Quindi il secondo termine è $-\langle \nabla_Y \nabla_X Y, X \rangle - \frac{1}{4} |A|^2$. Nel terzo termine $\nabla_A \bar{Y} = \nabla_{\bar{Y}} A + [A, \bar{Y}]$, e la parentesi è verticale. Quindi questo termine è $-\frac{1}{2} |A|^2$. La somma dà $K_M(\bar{x}, \bar{y}) = K_N(x, y) - \frac{3}{4} |A|^2$.
:::

Questa è la **formula di O'Neill** [@oneill1966]. Una submersione riemanniana non diminuisce mai la curvatura di un piano orizzontale. In particolare, sia $G$ un gruppo di Lie compatto con una metrica biinvariante, e sia $G \to N$ una submersione riemanniana suriettiva. Allora $N$ ha $K \ge 0$ per la @prop:rcur-biinvariant. Il Capitolo 11 contiene molti quozienti di questo tipo.

## Spazio proiettivo complesso

::: corollary cor:rcur-cpn (La curvatura di $\mathbb{C}P^n$)
Dai a $\mathbb{C}P^n$ la metrica della @def:rmet-fubini-study. Siano $u, v$ vettori orizzontali ortonormali in $z \in S^{2n+1}$, e sia $\langle \cdot, \cdot \rangle$ il prodotto scalare reale. Il piano delle loro immagini ha
$$ K = 1 + 3 \langle iu, v \rangle^2 . $$ {#eq:rcur-cpn}
Per $n = 1$ ottieni $4$. Per $n \ge 2$ assume tutti i valori da $1$ a $4$. La metrica è di Einstein con $\operatorname{Ric} = 2(n+1) \, g$.
:::

::: proof
Lo spazio verticale è generato dal versore $iz$. Estendi $u, v$ a campi orizzontali $U, V$. La derivata di $z \mapsto iz$ lungo $U$ è $iU$, e $\langle V, iz \rangle = 0$. Quindi
$$ \langle [U, V], iz \rangle = \langle \bar{\nabla}_U V - \bar{\nabla}_V U, iz \rangle = -\langle V, iU \rangle + \langle U, iV \rangle = -2 \langle iU, V \rangle , $$
dove $\bar{\nabla}$ è la derivata in $\mathbb{C}^{n+1}$. La sfera ha $K = 1$, quindi l'@eq:rcur-oneill dà $1 + \frac{3}{4} \cdot 4 \langle iu, v \rangle^2$.

Il vettore $iu$ è orizzontale e ortogonale a $u$. Per $n = 1$ lo spazio orizzontale ha dimensione $2$, quindi $v = \pm iu$. Per $n \ge 2$ esiste un versore orizzontale $w$ ortogonale a $u$ e $iu$, e $v = \cos t \, iu + \sin t \, w$ dà $1 + 3 \cos^2 t$. Per la curvatura di Ricci prendi una base ortonormale $u, iu, w_1, \dots, w_{2n-2}$. La somma delle curvature è $4 + (2n - 2)$.
:::

Una retta complessa ha $K = 4$. Un piano reale, con $\langle iu, v \rangle = 0$, ha $K = 1$.

## Le sfere di Berger

::: example ex:rcur-berger (Sfere di Berger)
Su $S^3 = SU(2)$ esistono $1$-forme ortonormali invarianti a sinistra con $d\sigma^1 = -2 \sigma^2 \wedge \sigma^3$ e le sue copie cicliche, e $\sigma^3$ è duale al campo unitario lungo le fibre di Hopf. Per $\varepsilon > 0$ poni $\theta^1 = \sigma^1$, $\theta^2 = \sigma^2$, $\theta^3 = \varepsilon \sigma^3$. La metrica $g_\varepsilon = \sum_i (\theta^i)^2$ moltiplica le lunghezze delle fibre per $\varepsilon$. Si può verificare la prima equazione di struttura per
$$ \omega^1_2 = \big( \varepsilon - \tfrac{2}{\varepsilon} \big) \theta^3 , \qquad \omega^2_3 = -\varepsilon \, \theta^1 , \qquad \omega^3_1 = -\varepsilon \, \theta^2 . $$
Quindi $\Omega^1_2 = (4 - 3\varepsilon^2) \, \theta^1 \wedge \theta^2$, $\Omega^2_3 = \varepsilon^2 \, \theta^2 \wedge \theta^3$ e $\Omega^3_1 = \varepsilon^2 \, \theta^3 \wedge \theta^1$. Così i piani che contengono la direzione della fibra hanno $K = \varepsilon^2$, e il piano orizzontale ha $K = 4 - 3\varepsilon^2$ (@fig:rcur-berger). Per $\varepsilon < 1$ tutti i piani hanno un valore compreso tra questi due, poiché un piano con versore normale $\nu$ ha la media dei tre valori con pesi $\nu_i^2$. La base è sempre $S^2(\frac{1}{2})$ con $K = 4$. Questo concorda con l'@eq:rcur-oneill: $|[e_1, e_2]^V| = 2\varepsilon$, e $4 - 3\varepsilon^2 + \frac{3}{4} (2\varepsilon)^2 = 4$.
:::

::: figure fig:rcur-berger {fig=g8-rcur-berger width=1.0}
Le sfere di Berger. (a) La curvatura $\varepsilon^2$ dei piani che contengono la direzione della fibra, e $4 - 3\varepsilon^2$ del piano orizzontale. La striscia contiene tutte le curvature sezionali. (b) La curvatura scalare $8 - 2\varepsilon^2$, con i valori del programma (punti), e il volume $2\pi^2 \varepsilon$.
:::

Per $\varepsilon \to 0$ il volume tende a $0$, ma tutte le curvature restano comprese tra $0$ e $4$.

::: check chk:rcur-groups
1. Quali piani invarianti a sinistra di $SU(2) \times SU(2)$, con una metrica prodotto biinvariante, sono piatti?
2. Sia $\pi \colon M \to N$ una submersione riemanniana con $K_N \le 0$. Che cosa si può dire di $K_M$ sui piani orizzontali?
3. Per quali $\varepsilon$ si ha $\operatorname{Ric} > 0$ per $g_\varepsilon$?
:::
