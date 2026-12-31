---
title: Applicazioni nello spazio proiettivo
source: content/G13-schemes/09-line-bundles-and-divisors/07-lbd-maps.md
source_hash: "2e788b5f"
translator: agent
reviewed_by: ""
---

## Coordinate a valori in un fibrato in rette

Sia $A$ un anello e $X$ uno schema su $A$. Un vettore di funzioni $(a_0, \dots, a_n)$ senza zeri comuni definisce un morfismo in $\mathbb{P}^n_A$ (@lem:schm-vector-map). Le coordinate omogenee di un morfismo possono non essere funzioni: sono sezioni di un fibrato in rette, e quozienti di due di esse sono funzioni.

Sia $\mathcal{L}$ invertibile su $X$ con sezioni $s_0, \dots, s_n$ che lo generano. Come nel Capitolo 8, $X_{s_i}$ è l'aperto dei punti dove $s_i$ genera la spiga. Quindi gli insiemi $X_{s_i}$ ricoprono $X$. Due famiglie $(\mathcal{L}, s_0, \dots, s_n)$ e $(\mathcal{L}', s_0', \dots, s_n')$ sono *isomorfe* se esiste un isomorfismo $\mathcal{L} \to \mathcal{L}'$ tale che $s_i \mapsto s_i'$ per ogni $i$. Su $X_{s_i}$ scriviamo $s_j/s_i$ per la funzione $a$ tale che $s_j = as_i$.

::: theorem thm:lbd-maps (Morfismi nello spazio proiettivo) {lean="none: the statement uses projective space over a ring as a scheme, which Mathlib does not have"}
Sia $X$ uno schema su un anello $A$ e $n \geq 0$. La regola
$$ \varphi \mapsto (\varphi^\ast\mathcal{O}(1), \varphi^\ast x_0, \dots, \varphi^\ast x_n) $$ {#eq:lbd-maps}
è una biiezione tra i morfismi $A$-lineari $\varphi : X \to \mathbb{P}^n_A$ e le classi di isomorfismo di famiglie $(\mathcal{L}, s_0, \dots, s_n)$ formate da un fascio invertibile su $X$ e $n + 1$ sezioni che lo generano. Ponendo $s_i = \varphi^\ast x_i$ si ha $\varphi^{-1}(U_i) = X_{s_i}$, e lì $\varphi$ è data da $x_j/x_i \mapsto s_j/s_i$.
:::

::: proof
*Da un morfismo a una famiglia.* La sezione $x_i$ di $\mathcal{O}(1)$ è una base su $U_i$. Quindi le $x_i$ generano $\mathcal{O}(1)$ e le loro controimmagini generano $\varphi^\ast\mathcal{O}(1)$. Su $\varphi^{-1}(U_i)$ la sezione $s_i$ è una base. Sia $x \in X$ un punto tale che $\varphi(x) \in U_j$ e $\varphi(x) \notin U_i$. La funzione $x_i/x_j$ non è un'unità in $\varphi(x)$, quindi $s_i/s_j$ non è un'unità in $x$. Perciò $x \notin X_{s_i}$, e $\varphi^{-1}(U_i) = X_{s_i}$. Da $x_j = (x_j/x_i)x_i$ si ricava $\varphi^\sharp(x_j/x_i) = s_j/s_i$.

*La famiglia determina il morfismo.* Per l'ultima formula essa determina gli aperti $X_{s_i}$ e i morfismi $X_{s_i} \to U_i = \operatorname{Spec} A[x_0/x_i, \dots, x_n/x_i]$. Una famiglia isomorfa ha gli stessi insiemi e gli stessi quozienti.

*Ogni famiglia si realizza.* Sia data $(\mathcal{L}, s_0, \dots, s_n)$. Per il @thm:aff-adjunction esiste un morfismo $\varphi_i : X_{s_i} \to U_i$ su $A$ tale che $x_j/x_i \mapsto s_j/s_i$. Su $X_{s_i} \cap X_{s_j}$ la funzione $s_j/s_i$ è un'unità, quindi $\varphi_i$ e $\varphi_j$ mandano questo insieme in $U_i \cap U_j$. Coincidono lì, perché $s_l/s_i = (s_l/s_j)(s_j/s_i)$ per ogni $l$. Per la @prop:lrs-glue-morphisms essi si incollano in un morfismo $\varphi : X \to \mathbb{P}^n_A$. Le basi $\varphi^\ast x_i$ e $s_i$ su $X_{s_i}$ forniscono isomorfismi $\varphi^\ast\mathcal{O}(1) \to \mathcal{L}$ su $X_{s_i}$ con $\varphi^\ast x_i \mapsto s_i$. Mandano $\varphi^\ast x_j = (s_j/s_i)\varphi^\ast x_i$ in $s_j$. Quindi coincidono sulle intersezioni e costituiscono un unico isomorfismo di famiglie.
:::

Scrivi $\varphi = (s_0 : \dots : s_n)$. Per $\mathcal{L} = \mathcal{O}_X$ questo è il morfismo $[a]$ del Capitolo 3.

::: example ex:lbd-not-vector (La correzione del Capitolo 3)
Su un anello locale ogni morfismo in $\mathbb{P}^n$ è dato da un vettore (@thm:schm-local-points), poiché ogni fibrato in rette lì è libero. Su $B = \mathbb{Z}[\sqrt{-5}]$ questo non vale. Le sezioni $2$ e $w = 1 + \sqrt{-5}$ di $\widetilde{P}$ lo generano e definiscono un morfismo $\operatorname{Spec} B \to \mathbb{P}^1_{\mathbb{Z}}$. Su $D(2)$ e $D(3)$ esso coincide con quello dell'@exr:schm-class-group. Se fosse $[a]$ per un vettore $a$, allora per il teorema si avrebbe $\widetilde{P} \cong \mathcal{O}$, il che è falso. Quindi i punti di $\mathbb{P}^n$ a valori in $B$ sono i vettori unimodulari a meno di unità, e anche le famiglie con $\mathcal{L} = \widetilde{P}$.
:::

::: example ex:lbd-twisted-cubic (La cubica sghemba)
Le sezioni $x_0^3, x_0^2x_1, x_0x_1^2, x_1^3$ di $\mathcal{O}(3)$ su $\mathbb{P}^1_A$ lo generano, poiché $x_0^3$ è una base su $U_0$ e $x_1^3$ su $U_1$. Definiscono un morfismo $\varphi : \mathbb{P}^1_A \to \mathbb{P}^3_A$ con $\varphi^\ast\mathcal{O}(1) = \mathcal{O}(3)$. Su $U_0$, ponendo $t = x_1/x_0$, è dato da $t \mapsto (t, t^2, t^3)$, e l'omomorfismo $A[y_1, y_2, y_3] \to A[t]$ è suriettivo. Lo stesso vale su $U_1$. Sull'insieme $y_1 \neq 0$ di $\mathbb{P}^3_A$ la controimmagine è $U_0 \cap U_1$. L'omomorfismo in $A[t, t^{-1}]$ è suriettivo, perché $y_0/y_1 \mapsto t^{-1}$ e $y_2/y_1 \mapsto t$. Per $y_2 \neq 0$ si procede allo stesso modo usando $y_1/y_2$ e $y_3/y_2$. Quindi $\varphi$ è un'immersione chiusa, la cubica sghemba sulla base $A$.

Lo stesso metodo con grado $2$ fornisce una conica (@fig:lbd-sections).

Se si omette $x_0x_1^2$, le altre tre sezioni generano comunque $\mathcal{O}(3)$. Il morfismo in $\mathbb{P}^2_A$ è $t \mapsto (t, t^3)$ intorno a $x_1 = 0$, e $s \mapsto (s^3, s^2)$ intorno a $x_0 = 0$ con $s = x_0/x_1$. La sua immagine ha una cuspide. Se si omette $x_0^3$, le tre sezioni si annullano in $x_1 = 0$ e non si ottiene alcun morfismo da questa famiglia.
:::

::: figure fig:lbd-sections {fig=g13-lbd-sections width=0.95}
Tre sezioni $s_0, s_1, s_2$ di $\mathcal{O}(2)$ sulla retta e il morfismo $(s_0 : s_1 : s_2)$ nel piano. A sinistra sono gli zeri delle sezioni, due per ciascuna. A destra c'è l'immagine, una conica. Interseca la retta $y_i = 0$ nelle due immagini degli zeri di $s_i$. Nessun punto della retta è zero di tutte e tre le sezioni, così come nessun punto del piano appartiene a tutte e tre le rette.
:::

## Automorfismi

::: corollary cor:lbd-automorphisms (Automorfismi dello spazio proiettivo) {lean="none: the statement uses projective space over a ring as a scheme, which Mathlib does not have"}
Sia $k$ un campo e $n \geq 1$. Ogni automorfismo di $\mathbb{P}^n_k$ su $k$ è della forma $(x_0 : \dots : x_n) \mapsto (\sum_j g_{0j}x_j : \dots : \sum_j g_{nj}x_j)$ per una matrice invertibile $g$ su $k$, e $g$ è unico a meno di un fattore in $k^\times$. Quindi il gruppo degli automorfismi è $\operatorname{GL}_{n + 1}(k)/k^\times = \mathrm{PGL}_{n + 1}(k)$.
:::

::: proof
Sia $\varphi$ un automorfismo. Allora $\varphi^\ast$ è un automorfismo di $\operatorname{Pic}(\mathbb{P}^n_k) = \mathbb{Z}$. Quindi $\varphi^\ast\mathcal{O}(1)$ è $\mathcal{O}(1)$ oppure $\mathcal{O}(-1)$. Il pullback con un isomorfismo conserva la dimensione dello spazio delle sezioni globali. È $n + 1 > 0$ per $\mathcal{O}(1)$ e $0$ per $\mathcal{O}(-1)$ (@thm:qcoh-sections). Perciò $\varphi^\ast\mathcal{O}(1) \cong \mathcal{O}(1)$. Fissato un isomorfismo, le immagini delle $\varphi^\ast x_i$ sono forme lineari $\sum_j g_{ij}x_j$ e costituiscono una base dello spazio delle forme lineari. Quindi $g$ è invertibile. Un altro isomorfismo differisce da questo per un automorfismo di $\mathcal{O}(1)$. Questo è un'unità globale, un elemento di $k^\times$. Per il teorema $\varphi$ è dato da $g$, e determina $g$ a meno di un fattore.

Viceversa, per $g$ invertibile le forme $\sum_j g_{ij}x_j$ generano $\mathcal{O}(1)$, poiché le $x_j$ sono combinazioni lineari di queste. Il morfismo di $g^{-1}$ è l'inverso del morfismo di $g$. La composizione dei morfismi di $g$ e $h$ è quello del prodotto delle matrici.
:::

## Sistemi lineari

::: definition def:lbd-linear-system (Sistema lineare) {lean="none: the definition uses invertible sheaves, which this library has not stated yet"}
Sia $X$ uno schema su un campo $k$. Un **sistema lineare su uno schema** $X$ è una coppia $(\mathcal{L}, V)$ formata da un fascio invertibile e un $k$-sottospazio $V \subseteq \Gamma(X, \mathcal{L})$ di dimensione finita. Un punto $x$ è un *punto base* se nessuna sezione $s \in V$ genera $\mathcal{L}_x$.
:::

Se $V \ne 0$ non ha punti base, una base $s_0, \dots, s_n$ di $V$ definisce un morfismo $X \to \mathbb{P}^n_k$. Un'altra base lo modifica con un automorfismo di $\mathbb{P}^n_k$. Se ci sono punti base, si ottiene un morfismo sul complementare del chiuso dei punti base.

Sia $X$ uno schema integro, proprio, geometricamente connesso e geometricamente ridotto su $k$. Allora $\Gamma(X, \mathcal{O}_X) = k$ (@prop:vlc-constants). Sia $D$ un divisore di Cartier su $X$. Per $g \in \Gamma(X, \mathcal{O}_X(D))$, $g \neq 0$, il divisore $D + \operatorname{div} g$ è effettivo, ed è lo schema zero di $g$ come sezione. Due sezioni danno lo stesso divisore se e solo se differiscono per una costante. Quindi i divisori effettivi linearmente equivalenti a $D$ corrispondono alle rette dello spazio vettoriale $\Gamma(X, \mathcal{O}_X(D))$. Per $dH$ su $\mathbb{P}^n_k$ questi sono le ipersuperfici di grado $d$, dove i fattori della forma si contano con molteplicità.

::: example ex:lbd-projection (Proiezione da un punto)
Su $\mathbb{P}^2_k$ si prenda $\mathcal{L} = \mathcal{O}(1)$ e lo spazio $V$ con base $x_1, x_2$. L'unico punto base è $(1 : 0 : 0)$. Al di fuori di esso si ottiene il morfismo $(x_1 : x_2)$ in $\mathbb{P}^1_k$, la proiezione dal punto base. Le sue fibre sono le rette per questo punto, private del punto stesso. Non si estende al piano: le rette per $(1 : 0 : 0)$ hanno immagini diverse. Nella @sec:lbd-blow-up si sostituisce il punto con una retta, e allora si estende.
:::

::: check chk:lbd-maps
1. Quale morfismo $\mathbb{P}^1_k \to \mathbb{P}^2_k$ definiscono le sezioni $x_0^2, x_0x_1, x_1^2$ di $\mathcal{O}(2)$? Trova il pullback della retta $y_0 = y_2$ come divisore.
2. Trova una famiglia $(\mathcal{L}, s_0, \dots, s_n)$ per l'identità di $\mathbb{P}^n_A$, e una per un morfismo costante di valore $(1 : 0 : \dots : 0)$.
3. Due sezioni $f, g$ di $\mathcal{O}$ su $\operatorname{Spec}\mathbb{Z}$ definiscono un morfismo in $\mathbb{P}^1_{\mathbb{Z}}$. Qual è la condizione sugli interi $f$ e $g$? Quando $(f, g)$ e $(f', g')$ definiscono lo stesso morfismo?
4. Trova i punti base del sistema lineare delle coniche per $(1 : 0 : 0)$, $(0 : 1 : 0)$ e $(0 : 0 : 1)$, e una sua base.
:::
