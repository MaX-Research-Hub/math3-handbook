---
title: Schemi propri ma non proiettivi
source: content/G13-schemes/07-proj/08-prj-chow.md
source_hash: "624bc1ef"
translator: agent
reviewed_by: ""
---

## Morfismi quasi-proiettivi

Uno schema affine di tipo finito su un campo in generale non è proiettivo, ma è una parte aperta di uno schema proiettivo.

::: definition def:prj-quasi-projective (Morfismo quasi-proiettivo) {lean="none: the definition uses projective morphisms, which this library has not stated yet"}
Un morfismo $X \to S$ è un **morfismo quasi-proiettivo** se per qualche $n \ge 0$ è la composizione di un'immersione quasicompatta $X \to \mathbb{P}^n_S$ e della proiezione.
:::

Se $S$ è localmente noetheriano, allora anche $\mathbb{P}^n_S$ lo è, e ogni immersione in esso è quasicompatta. In generale la condizione serve: con essa un morfismo quasi-proiettivo è separato e di tipo finito. Uno schema $\operatorname{Spec} A[t_1, \dots, t_n]/J$ è quasi-proiettivo su $A$, per $\mathbb{A}^n_A = D_+(x_0) \subseteq \mathbb{P}^n_A$.

::: proposition prop:prj-quasi-proper (Quasi-proiettivo e proprio) {lean="none: the statement uses quasi-projective morphisms, which this library has not stated yet"}
Un morfismo $X \to S$ è proiettivo esattamente quando è quasi-proiettivo e proprio.
:::

::: proof
Un morfismo proiettivo è proprio per il @thm:prj-projective-proper, e le immersioni chiuse sono quasicompatte. Viceversa sia $i : X \to \mathbb{P}^n_S$ un'immersione su $S$ con $X$ proprio su $S$. Poiché $\mathbb{P}^n_S$ è separato su $S$, il morfismo $i$ è proprio (@prop:vlc-proper-rules), quindi $i(X)$ è chiuso. Per definizione $i$ è un'immersione chiusa in un aperto $U$, seguita dall'inclusione di $U$. Gli insiemi $U$ e $\mathbb{P}^n_S \setminus i(X)$ formano un ricoprimento aperto, e $i$ è un'immersione chiusa su entrambi. Quindi $i$ è un'immersione chiusa.
:::

## Lemma di Chow

Ogni morfismo proprio è proiettivo? No, ma dopo una modifica di $X$ su un chiuso senza punti interni la risposta è sì. Questo è il **lemma di Chow**.

::: theorem thm:prj-chow (Lemma di Chow) {lean="none: stated here, not proved"}
Sia $S$ uno schema noetheriano e $X \to S$ un morfismo separato di tipo finito. Allora esistono uno schema $X'$ quasi-proiettivo su $S$, un $S$-morfismo proprio e suriettivo $\pi : X' \to X$ e un aperto denso $U \subseteq X$ con $\pi^{-1}(U) \cong U$. Se $X$ è proprio su $S$, allora $X'$ è proiettivo su $S$.
:::

Non dimostriamo il caso generale: vedi [@grothendieck1961a, Teorema 5.6.1] e [@stacksproject2026, Tag 0200]. L'ultima frase segue dalle altre per la @prop:prj-quasi-proper, perché $X' \to X \to S$ è allora proprio. L'@exr:prj-chow dà la dimostrazione per $X$ integro. L'idea è di ricoprire $X$ con un numero finito di aperti che sono quasi-proiettivi su $S$, di immergere la loro intersezione nel prodotto degli spazi proiettivi e di prendere la chiusura. L'uso del lemma è sempre lo stesso: dimostrare un enunciato per morfismi proiettivi con le coordinate, poi trasportarlo su $X$ lungo $\pi$.

## L'esempio di Hironaka

::: example ex:prj-hironaka (Uno schema proprio che non è proiettivo)
Sia $k$ algebricamente chiuso e $P = \mathbb{P}^3_k$. Prendi due coniche lisce $C_1$ e $C_2$ in $P$ che si incontrano esattamente in due punti $p_1$ e $p_2$, con rette tangenti diverse in essi.

*La costruzione.* Su $P \setminus \{p_2\}$ prima scoppia $C_1$, poi fai lo scoppiamento della trasformata stretta di $C_2$. Su $P \setminus \{p_1\}$ prima scoppia $C_2$, poi fai lo scoppiamento della trasformata stretta di $C_1$. Su $P \setminus \{p_1, p_2\}$ le curve sono disgiunte, e l'ordine non conta. Quindi le due parti si incollano in uno schema $X$ su $P$. È proprio su $P$, poiché essere proprio è una condizione locale su $P$ (@prop:vlc-proper-rules) e gli scoppiamenti di ideali di tipo finito sono propri. Quindi $X$ è proprio su $k$.

*Le curve.* La fibra di $X$ sopra un punto generale di $C_i$ è una retta proiettiva $L_i$. Sopra $p_1$ la superficie sopra $C_1$ viene per prima, e lo scoppiamento di $C_2$ modifica poi un punto della sua fibra. Quindi, se un punto di $C_1$ tende a $p_1$, la retta $L_1$ tende a un'unione di una retta $M_1$ e di una retta della famiglia $L_2$. Sopra $p_2$ i ruoli si scambiano, e $L_2$ tende a un'unione di una retta $M_2$ e di una retta della famiglia $L_1$ (@fig:prj-hironaka).

*La contraddizione.* Supponi che $X$ sia un sottoschema chiuso di qualche $\mathbb{P}^N_k$. Ogni curva in $X$ ha allora un grado, un intero positivo. Il grado non cambia in una famiglia di questo tipo, quindi
$$ \deg L_1 = \deg M_1 + \deg L_2 , \qquad \deg L_2 = \deg M_2 + \deg L_1 . $$ {#eq:prj-hironaka}
La somma dà $\deg M_1 + \deg M_2 = 0$, il che è impossibile.
:::

::: figure fig:prj-hironaka {fig=g13-prj-hironaka width=0.95}
A sinistra: le curve $C_1$ e $C_2$ in $\mathbb{P}^3$, con l'ordine degli scoppiamenti in ogni punto. A destra: le rette sopra di esse. In $p_1$ la retta $L_1$ si spezza in $M_1$ e una retta della famiglia $L_2$. In $p_2$ la retta $L_2$ si spezza in $M_2$ e una retta della famiglia $L_1$.
:::

Questa è una descrizione, non una dimostrazione. Non abbiamo dimostrato che il grado è costante nelle due famiglie, e non abbiamo calcolato le fibre sopra $p_1$ e $p_2$. L'esempio è di Hironaka [@hironaka1962]. Una variante con tre rette al posto di due coniche è l'@exr:vspc-hironaka in G7. Lì i pezzi sono calcolati, e i gradi provengono da fibrati in rette. La costruzione con due coniche si trova anche nel capitolo sulla piattezza di [@vakil2025].

Si può dimostrare che $X \to P$ è proiettivo sopra ogni aperto affine abbastanza piccolo di $P$. La dimostrazione usa fibrati in rette ampi, che arrivano nel Capitolo 9. Se $X \to P$ fosse proiettivo, allora $X$ sarebbe proiettivo su $k$ per la @prop:prj-segre. Quindi «proiettivo» non è una proprietà locale sul codominio, mentre «proprio» lo è. Per «quasi-proiettivo» lo dice [@grothendieck1961a, Definition 5.3.1].

::: check chk:prj-chow
1. Il morfismo $\mathbb{P}^1_k \setminus \{0\} \to \operatorname{Spec} k$ è quasi-proiettivo? È proiettivo?
2. Sia $X$ proprio su $k$ e sia $U \subseteq X$ un sottoschema aperto che è proiettivo su $k$. Supponi che $X$ sia connesso e che $U$ non sia vuoto. Che cos'è $U$?
3. Nel @thm:prj-chow, che cosa puoi prendere come $X'$ se $X$ è quasi-proiettivo su $S$?
4. Supponi di fare per primo lo scoppiamento di $C_1$ su tutto $P$. Quale delle due equazioni @eq:prj-hironaka è allora falsa, e che cosa la sostituisce?
:::
