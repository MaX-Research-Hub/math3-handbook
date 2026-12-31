---
title: Controimmagini con bordo
source: content/G9-differential-topology/02-transversality/02-trnv-preimages.md
source_hash: "be69e7b5"
translator: agent
reviewed_by: ""
---

Una curva su una superficie con bordo può fermarsi sul bordo. Se tocca il bordo, lì può accadere qualcosa di strano. Perciò per una varietà con bordo serve una seconda condizione, sull'applicazione del bordo. La @fig:trnv-boundary mostra un caso in cui la condizione vale e un caso in cui non vale.

::: figure fig:trnv-boundary (Un emisfero tagliato da due piani) {fig=g9-trnv-boundary width=0.95}
L'emisfero $X$ con $z \geq 0$, tagliato da due piani. (a) Il piano $x = 1/2$ è trasversale a $X$ e al suo bordo. Taglia $X$ in una semicirconferenza con i due estremi sul bordo. (b) Il piano $x + z = 1$ è trasversale a $X$ ma non al suo bordo. Taglia $X$ in una circonferenza intera, che tocca il bordo in $(1, 0, 0)$.
:::

## Le due condizioni

::: example ex:trnv-half-sphere (Un emisfero e dei piani)
Sia $X$ l'insieme dei punti di $S^2$ con $z \geq 0$ e sia $f \colon X \to \mathbb{R}^3$ l'inclusione. Nella @fig:trnv-boundary (a) il piano $x = 1/2$ dà la semicirconferenza $y^2 + z^2 = 3/4$, $z \geq 0$. È una varietà con bordo, e il suo bordo è l'insieme dei suoi due punti sul bordo.

Ora sia $Z_m$ il piano $z = m(1 - x)$ con $m \neq 0$. Incontra il bordo $\partial X$, la circonferenza $x^2 + y^2 = 1$, $z = 0$, solo in $p = (1, 0, 0)$. Il vettore normale $(m, 0, 1)$ di $Z_m$ non è multiplo di $p$, quindi $f$ è trasversale a $Z_m$ in $p$. La retta tangente a $\partial X$ in $p$ è generata da $(0, 1, 0)$, che sta nel piano, quindi $\partial f$ non è trasversale a $Z_m$. Per $m = 1$ la controimmagine $f^{-1}(Z_1)$ è una circonferenza intera. Ha un punto su $\partial X$, ma non ha bordo. Per $m = -1$ il piano sta sotto il disco $z = 0$ per $x < 1$, e $f^{-1}(Z_{-1})$ è il singolo punto $p$. Questo insieme non ha nemmeno la dimensione $1$ che la codimensione di $Z_{-1}$ promette.
:::

::: theorem thm:trnv-preimage-boundary (Controimmagini per applicazioni trasversali, con bordo) {lean="none: Mathlib has no transversality of maps to a submanifold"}
Sia $X$ una varietà con bordo e sia $Z \subseteq N$ una sottovarietà regolare di codimensione $k$ senza bordo, chiusa in $N$ oppure no. Sia $f \colon X \to N$ un'applicazione liscia, con $f \pitchfork Z$ e $\partial f \pitchfork Z$. Allora $W = f^{-1}(Z)$ è vuota oppure una sottovarietà con bordo di $X$, di codimensione $k$. Il suo bordo è $W \cap \partial X$, e i suoi spazi tangenti sono
$$ T_xW = (df_x)^{-1}(T_{f(x)}Z) . $$ {#eq:trnv-preimage-tangent}
Se $Z$ è chiusa in $N$, allora $W$ è chiusa in $X$, ed è compatta se $X$ è compatta.
:::

::: proof
Sia $x \in W$. Per una carta adattata (@thm:sie-slice-chart) esiste un aperto $V \ni f(x)$ in $N$ e una submersione $\Phi \colon V \to \mathbb{R}^k$ con $Z \cap V = \Phi^{-1}(\mathbf{0})$. Per $q \in Z \cap V$ il nucleo di $d\Phi_q$ è $T_qZ$. L'insieme $X' = f^{-1}(V)$ è aperto in $X$, e $W \cap X' = (\Phi \circ f)^{-1}(\mathbf{0})$.

Verifichiamo che $\mathbf{0}$ sia un valore regolare di $\Phi \circ f$ su $X'$. Sia $x' \in W \cap X'$ e $q = f(x')$. L'applicazione $d\Phi_q$ è suriettiva e si annulla su $T_qZ$, quindi l'@eq:trnv-transverse-at dà $d\Phi_q(df_{x'}(T_{x'}X)) = d\Phi_q(T_qN) = \mathbb{R}^k$. In un punto di $W \cap \partial X'$ lo stesso calcolo con $\partial f$ mostra che $\mathbf{0}$ è un valore regolare dell'applicazione del bordo. Per il @thm:msrd-preimage-boundary l'insieme $W \cap X'$ è una varietà con bordo $W \cap \partial X'$, di codimensione $k$. Il suo spazio tangente in $x$ sta in $\ker d(\Phi \circ f)_x$, che è $(df_x)^{-1}(T_{f(x)}Z)$. Tutti e due hanno dimensione $\dim X - k$, quindi coincidono.

Gli insiemi $X'$ coprono $W$. Su un'intersezione le due strutture lisce coincidono. In tutte e due una funzione è liscia esattamente quando è localmente la restrizione di una funzione liscia su $X$. Quindi $W$ è una sottovarietà con bordo. L'ultima frase vale perché $f$ è continua e un sottoinsieme chiuso di uno spazio compatto è compatto.
:::

Sono ammessi due casi estremi. Se $k = 0$, allora $Z$ è aperto in $N$ e $W$ è aperto in $X$. Se $k = \dim X$, allora $\partial X$ ha dimensione troppo piccola per essere trasversale e incontrare $Z$. Quindi $W$ è un insieme di punti isolati nell'interno di $X$. Se $X$ è compatta e $Z$ è chiusa, questo insieme è finito.

Una sottovarietà $P \subseteq N$ è trasversale a $Z$ se la sua inclusione lo è. Il teorema dice allora che $P \cap Z$ è vuota oppure una sottovarietà di dimensione $\dim P + \dim Z - \dim N$.

::: example ex:trnv-sphere-cylinder (Una sfera e un cilindro)
Sia $S^2$ la sfera unitaria e sia $C$ il cilindro $(x - a)^2 + y^2 = b^2$ con $b \neq 0$. Possiamo supporre $a \geq 0$, poiché la riflessione $x \mapsto -x$ cambia il segno di $a$. I vettori normali in un punto comune sono $(x, y, z)$ e $(x - a, y, 0)$, tutti e due diversi da $\mathbf{0}$. Le superfici non sono trasversali in quel punto esattamente quando un vettore è multiplo dell'altro. Questo richiede $z = 0$ e $xy - (x - a)y = ay = 0$.

- Se $a \neq 0$, allora $y = 0$, quindi $x = \pm 1$, e il punto sta su $C$ esattamente se $b^2 = (\pm 1 - a)^2$.
- Se $a = 0$, allora $z = 0$ dà $x^2 + y^2 = 1$, quindi $b^2 = 1$.

In tutti e due i casi $|b| = |1 - a|$ oppure $|b| = |1 + a|$. Viceversa, se una di queste equazioni vale, allora $(1, 0, 0)$ oppure $(-1, 0, 0)$ è un punto comune con vettori normali paralleli. Quindi $S^2$ e $C$ sono trasversali esattamente se $|b| \neq |1 - a|$ e $|b| \neq |1 + a|$.

Per $a = 1/2$ i due raggi critici sono $1/2$ e $3/2$. Per $|b| < 1/2$ l'asse del cilindro attraversa la sfera e l'intersezione è formata da due curve chiuse. Per $1/2 < |b| < 3/2$ è una curva chiusa, e per $|b| > 3/2$ è vuota. Per $|b| = 1/2$ è una figura a otto con il suo punto doppio in $(1, 0, 0)$, e questa curva non è una sottovarietà. Per $|b| = 3/2$ è il punto $(-1, 0, 0)$.
:::

## Famiglie

G4 ha dimostrato che in una famiglia trasversale quasi ogni membro è trasversale (@prop:pou-parametric). Ci serve per applicazioni su una varietà con bordo, e per l'applicazione del bordo allo stesso parametro.

::: theorem thm:trnv-parametric (Trasversalità in famiglie, con bordo) {lean="none: Mathlib has no transversality of maps to a submanifold"}
Sia $X$ una varietà con bordo, siano $S$ e $N$ varietà senza bordo, e siano $Z_1, Z_2, \dots$ una quantità finita o numerabile di sottovarietà regolari di $N$ senza bordo. Sia $F \colon X \times S \to N$ un'applicazione liscia. Supponi che $F$ e la sua restrizione $\partial F$ a $\partial X \times S$ siano trasversali a ogni $Z_i$. Allora per ogni $s \in S$ fuori da un insieme di misura nulla, sia $f_s = F(\cdot, s)$ sia $\partial f_s$ sono trasversali a ogni $Z_i$.
:::

::: proof
Fissa prima $i$. L'interno $\operatorname{Int} X$ è una varietà senza bordo, e $F$ è trasversale a $Z_i$ su $\operatorname{Int} X \times S$. Quindi per la @prop:pou-parametric esiste un insieme $E_i \subseteq S$ di misura nulla tale che $f_s$ è trasversale a $Z_i$ in tutti i punti interni per $s \notin E_i$. La sua dimostrazione applica il teorema di Sard (@thm:pou-sard) alla proiezione di $F^{-1}(Z_i)$ su $S$. Il bordo $\partial X$ è una varietà senza bordo anche lui, e la stessa proposizione per $\partial F$ dà un insieme $E_i'$ di misura nulla tale che $\partial f_s \pitchfork Z_i$ per $s \notin E_i'$.

Sia $s \notin E_i \cup E_i'$ e sia $x \in \partial X$ con $f_s(x) \in Z_i$. Allora $d(\partial f_s)_x(T_x(\partial X))$ e $T_{f_s(x)}Z_i$ generano $T_{f_s(x)}N$. Poiché $T_x(\partial X) \subseteq T_xX$, l'applicazione $f_s$ è trasversale a $Z_i$ anche in $x$. L'unione numerabile di tutti gli $E_i$ e $E_i'$ ha misura nulla.
:::

La parola «quasi» non si può togliere. Per la famiglia $F(x, s) = x + s$ sulla semiretta $X = [0, \infty)$ e $Z = \{0\}$, l'applicazione $\partial f_s$ manda il punto $0$ in $s$. Per $s = 0$ tocca $Z$ e non è trasversale. Serve anche l'ipotesi su $F$: se $F(x, s) = x^2$ non dipende da $s$, allora nessun $f_s$ è trasversale a $\{0\}$.

::: check chk:trnv-preimages
1. Sia $X = [0, 1]$, sia $f(x) = x(1 - x)$ e sia $Z = \{0\} \subset \mathbb{R}$. Vale $f \pitchfork Z$? Vale $\partial f \pitchfork Z$? Che cosa dice questo su $f^{-1}(Z)$?
2. Trova l'intersezione della sfera unitaria con il cilindro $(x - 3)^2 + y^2 = b^2$ per ogni $b > 0$. Per quali $b$ è trasversale?
3. Nel @thm:trnv-parametric, perché $X \times S$ è una varietà con bordo, e perché un bordo di $S$ causerebbe problemi?
:::
