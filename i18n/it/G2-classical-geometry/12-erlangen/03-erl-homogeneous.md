---
title: Spazi omogenei
source: content/G2-classical-geometry/12-erlangen/03-erl-homogeneous.md
source_hash: "5026214c"
translator: agent
reviewed_by: ""
---

In una geometria di Klein il gruppo è l'oggetto principale, e l'insieme dei punti si ricostruisce dal gruppo. Un punto è determinato dal sottogruppo che lo fissa.

::: definition def:erl-homogeneous-space (Spazio omogeneo)
Uno **spazio omogeneo** di un gruppo $G$ è un insieme $X$ con un'azione transitiva di $G$. Per un sottogruppo $H$ di $G$, il gruppo agisce sull'insieme $G / H$ delle classi sinistre di $H$ mediante $g \cdot (g' H) = (g g') H$.
:::

::: lean def:erl-homogeneous-space
:::

Quindi una geometria di Klein è uno spazio omogeneo con un nome per le sue figure.

::: theorem thm:erl-homogeneous (Uno spazio omogeneo è un insieme di classi laterali)
Supponiamo che $G$ agisca transitivamente su $X$, sia $x$ un elemento di $X$ e sia $H = G_x$ il suo stabilizzatore (@def:act-stabilizer).

1. L'applicazione $\varphi : G / H \to X$, $\varphi(g H) = g \cdot x$, è una biiezione, e $\varphi(g' \cdot g H) = g' \cdot \varphi(g H)$ per ogni $g$ e $g'$.
2. Per ogni $g$ in $G$, lo stabilizzatore di $g \cdot x$ è $g H g^{-1}$.
3. Per ogni sottogruppo $K$ di $G$, l'azione di $G$ su $G / K$ è transitiva, e lo stabilizzatore della classe $K$ è $K$.
:::

::: proof
1. Per il @thm:act-orbit-stabilizer, $\varphi$ è ben definita ed è una biiezione sull'orbita di $x$, che è $X$ poiché l'azione è transitiva. Inoltre $\varphi(g' g H) = (g' g) \cdot x = g' \cdot (g \cdot x)$.
2. Un elemento $k$ fissa $g \cdot x$ esattamente quando $g^{-1} k g$ fissa $x$, cioè quando $k$ appartiene a $g H g^{-1}$.
3. La classe $g K$ è $g \cdot K$, quindi l'orbita di $K$ è tutto $G / K$. Inoltre $g K = K$ esattamente quando $g$ appartiene a $K$.
:::

::: lean thm:erl-homogeneous
:::

Per il punto 2, gli stabilizzatori di tutti i punti sono coniugati, quindi un solo sottogruppo $H$ li descrive tutti. Per i tre piani metrici di questo volume scegliamo come punto base $o$: l'origine di $\mathbb{R}^2$, e il punto $e_3 = (0, 0, 1)$ di $S^2$ e di $\mathbf{H}^2$.

::: example ex:erl-three-quotients (Tre piani come quozienti)
1. Per la @prop:ipl-semidirect, lo stabilizzatore di $0$ in $\mathrm{E}(2)$ è $\mathrm{O}(2)$, quindi $\mathrm{E}^2 = \mathrm{E}(2) / \mathrm{O}(2)$.
2. Una matrice $A$ di $\mathrm{O}(3)$ con $A e_3 = e_3$ lascia invariato il piano $e_3^{\perp}$, quindi è $\operatorname{diag}(Q, 1)$ con $Q$ in $\mathrm{O}(2)$. Con il @thm:sph-isometries, $S^2 = \mathrm{O}(3) / \mathrm{O}(2)$.
3. Per il @lem:hyb-transitive, $\mathbf{H}^2 = \mathrm{O}^+(2,1) / \mathrm{O}(2)$, con le stesse matrici a blocchi $\operatorname{diag}(Q, 1)$.
:::

I tre stabilizzatori sono lo stesso gruppo $\mathrm{O}(2)$, che agisce nello stesso modo sulle direzioni nel punto base. La differenza sta nei moti che spostano il punto base: le traslazioni del piano commutano, ma le rotazioni della sfera attorno a due assi non commutano. La @fig:erl-homogeneous mostra lo stabilizzatore all'opera.

::: figure fig:erl-homogeneous {fig=g2-erl-homogeneous width=1.0}
Lo stabilizzatore $\mathrm{O}(2)$ del punto base $o$ in $\mathrm{E}^2$, su $S^2$ e in $\mathbf{H}^2$ (rappresentato nel modello di Klein). Sposta un punto $y$ lungo la circonferenza dei punti alla distanza $d(o, y) = 0.8$ da $o$ e a parte $o$ non fissa nessun punto.
:::

## Invarianti di coppie e di quattro punti

Una geometria metrica ha la distanza come invariante di coppie.

::: proposition prop:erl-invariants-pairs (Invarianti di coppie e di quattro punti) {lean="none: the proof is long and is left to a later pass"}
1. In ciascuna delle geometrie $\mathrm{E}^2$, $S^2$ e $\mathbf{H}^2$, due coppie di punti $(x, y)$ e $(x', y')$ sono congruenti esattamente quando $d(x, y) = d(x', y')$.
2. In $\mathbb{RP}^2$ con $\mathrm{PGL}_3(\mathbb{R})$, due coppie qualsiasi di punti distinti sono congruenti. Due liste $(A, B, C, D)$ e $(A', B', C', D')$ di quattro punti distinti, ciascuna su una retta, sono congruenti esattamente quando $(A, B; C, D) = (A', B'; C', D')$.
:::

::: proof
1. Le isometrie conservano le distanze, quindi coppie congruenti hanno la stessa distanza. Viceversa, supponiamo $d(x, y) = d(x', y') = r$. Per la transitività, portiamo $x$ e $x'$ nel punto base $o$, e chiamiamo di nuovo $y$ e $y'$ le immagini di $y$ e $y'$. I punti alla distanza $r$ da $o$ formano la circonferenza $|u| = r$ in $\mathrm{E}^2$, la circonferenza $x_3 = \cos r$ su $S^2$, e la circonferenza $x_3 = \cosh r$ su $\mathbf{H}^2$. In ogni caso lo stabilizzatore $\operatorname{diag}(Q, 1)$ ruota le prime due coordinate, quindi agisce transitivamente su questa circonferenza e manda $y$ in $y'$.
2. Una coppia di punti distinti $P$, $Q$ si estende a un riferimento $P, Q, R, S$ (@def:pmap-frame), e lo stesso vale per $P', Q'$. Per il @thm:pmap-frame un'applicazione proiettiva manda il primo riferimento nel secondo. Per quattro punti su una retta, un'applicazione proiettiva conserva il birapporto (@thm:pmap-cross-ratio-invariant). Viceversa, supponiamo che i birapporti coincidano. Scegliamo vettori con $A = [a]$, $B = [b]$, $C = [a + b]$, il che è possibile poiché $C$ appartiene ad $AB$ e differisce da $A$ e $B$, e nello stesso modo $a'$, $b'$ per la seconda lista. Scegliamo $e$ fuori dal sottospazio generato da $a$ e $b$, e $e'$ fuori dal sottospazio generato da $a'$ e $b'$. L'applicazione lineare con $a \mapsto a'$, $b \mapsto b'$, $e \mapsto e'$ determina un'applicazione proiettiva $f$ con $f(A) = A'$, $f(B) = B'$ e $f(C) = C'$. Allora $(A', B'; C', f(D)) = (A, B; C, D) = (A', B'; C', D')$. Per il @lem:pmap-cross-ratio-coordinates, il birapporto $(c - a)(d - b) / ((c - b)(d - a))$ è una frazione della forma $(\alpha d + \beta) / (\gamma d + \delta)$ in $d$, che assume ogni valore al massimo una volta. Quindi $f(D) = D'$.
:::

Quindi il birapporto ha in geometria proiettiva il ruolo che la distanza ha in geometria metrica. La sezione successiva trasforma questa osservazione in una costruzione: una distanza ottenuta da un birapporto.

::: check chk:erl-homogeneous
1. Qual è lo stabilizzatore del punto $(1, 2)$ in $\mathrm{E}(2)$? Scrivilo nella forma $g\,\mathrm{O}(2)\,g^{-1}$.
2. In $\mathrm{E}^2$, due triangoli con i lati uguali sono congruenti? Una coppia di punti con distanza $5$ è congruente a una coppia con distanza $3$?
3. Perché nel punto 2 della @prop:erl-invariants-pairs serve $C \ne A$ e $C \ne B$?
:::
