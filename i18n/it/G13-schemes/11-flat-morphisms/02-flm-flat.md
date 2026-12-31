---
title: Morfismi piatti
source: content/G13-schemes/11-flat-morphisms/02-flm-flat.md
source_hash: "33efadad"
translator: agent
reviewed_by: ""
---

## La definizione con le spighe

Sia $f : X \to S$ un morfismo di schemi e $x \in X$ con $s = f(x)$. L'omomorfismo $f^\flat_x : \mathcal{O}_{S,s} \to \mathcal{O}_{X,x}$ rende la spiga di ogni $\mathcal{O}_X$-modulo in $x$ un modulo su $\mathcal{O}_{S,s}$.

::: definition def:flm-flat (Morfismo piatto)
Un fascio $\mathcal{F}$ di $\mathcal{O}_X$-moduli è *piatto su $S$ in $x$* se $\mathcal{F}_x$ è un modulo piatto su $\mathcal{O}_{S,f(x)}$. È *piatto su $S$* se questo vale in ogni $x \in X$. Il morfismo $f$ è un **morfismo piatto** se $\mathcal{O}_X$ è piatto su $S$. In questo caso anche le fibre $X_s$, con $s \in S$, si chiamano una **famiglia piatta** su $S$.
:::

::: lean def:flm-flat
:::

Per i calcoli ci servono gli anelli degli aperti affini.

::: proposition prop:flm-affine (Il criterio affine) {lean="none: Mathlib has the statement only for the structure sheaf, not for a quasi-coherent sheaf"}
Sia $f : X \to S$ un morfismo e $\mathcal{F}$ un fascio quasicoerente su $X$. Le seguenti condizioni sono equivalenti.

1. $\mathcal{F}$ è piatto su $S$.
2. Per ogni aperto affine $U \subseteq X$ e $V \subseteq S$ con $f(U) \subseteq V$, il modulo $\mathcal{F}(U)$ è piatto su $\mathcal{O}_S(V)$.
3. Esistono aperti affini $U_i$ che ricoprono $X$, e aperti affini $V_i \supseteq f(U_i)$ di $S$, tali che ogni $\mathcal{F}(U_i)$ sia piatto su $\mathcal{O}_S(V_i)$.
:::

::: proof
Sia $U = \operatorname{Spec} B$ e $V = \operatorname{Spec} A$ con $f(U) \subseteq V$, e $M = \mathcal{F}(U)$. Un punto $x \in U$ è un primo $\mathfrak{q}$ di $B$. Sta sopra un primo $\mathfrak{p}$ di $A$, e $\mathcal{F}_x = M_{\mathfrak{q}}$. Basta mostrare che $M$ è piatto su $A$ esattamente quando $M_{\mathfrak{q}}$ è piatto su $A_{\mathfrak{p}}$ per ogni $\mathfrak{q}$. Da qui segue la proposizione, poiché la condizione 1 riguarda solo i punti.

Sia $N' \to N$ un omomorfismo iniettivo di $A$-moduli e sia $K$ il nucleo di $N' \otimes_A M \to N \otimes_A M$. Questo è un omomorfismo di $B$-moduli, quindi $K$ è un $B$-modulo. La localizzazione è esatta, quindi $K_{\mathfrak{q}}$ è il nucleo di
$$ N' \otimes_A M_{\mathfrak{q}} \to N \otimes_A M_{\mathfrak{q}} . $$ {#eq:flm-stalk-kernel}
Gli elementi di $A \setminus \mathfrak{p}$ agiscono su $M_{\mathfrak{q}}$ come unità. Quindi l'@eq:flm-stalk-kernel è anche l'applicazione $N'_{\mathfrak{p}} \otimes_{A_{\mathfrak{p}}} M_{\mathfrak{q}} \to N_{\mathfrak{p}} \otimes_{A_{\mathfrak{p}}} M_{\mathfrak{q}}$.

Se tutti gli $M_{\mathfrak{q}}$ sono piatti su $A_{\mathfrak{p}}$, allora tutti i $K_{\mathfrak{q}}$ sono nulli, poiché $N'_{\mathfrak{p}} \to N_{\mathfrak{p}}$ è iniettivo. Quindi $K = 0$ (@prop:lclz-exact-local) e $M$ è piatto. Viceversa, sia $M$ piatto su $A$ e sia $N' \to N$ un omomorfismo iniettivo di $A_{\mathfrak{p}}$-moduli. Allora $N'_{\mathfrak{p}} = N'$ e $N_{\mathfrak{p}} = N$. Per $N' \to N$ come omomorfismo di $A$-moduli si ha $K = 0$, quindi $K_{\mathfrak{q}} = 0$. Quindi $M_{\mathfrak{q}}$ è piatto su $A_{\mathfrak{p}}$.
:::

Per $X = \operatorname{Spec} B$ e $S = \operatorname{Spec} A$ il morfismo è piatto esattamente quando $A \to B$ è un omomorfismo di anelli piatto (@def:flt-flat-hom). Quindi tutti gli esempi di A7 sono esempi anche qui. Gli spazi affini $\mathbb{A}^n_S$ e gli spazi proiettivi $\mathbb{P}^n_S$ sono piatti su $S$, perché gli anelli di polinomi sono liberi. Ogni morfismo verso lo spettro di un campo è piatto.

## Composizione e cambio di base

::: proposition prop:flm-permanence (Composizione e cambio di base)
1. Le immersioni aperte sono piatte. Se $f : X \to Y$ è piatto in $x$ e $g : Y \to S$ è piatto in $f(x)$, allora $g \circ f$ è piatto in $x$.
2. Sia $X \to S$ un morfismo e $\mathcal{F}$ un fascio quasicoerente su $X$ piatto su $S$. Per ogni morfismo $T \to S$ il pullback di $\mathcal{F}$ su $X_T = X \times_S T$ è piatto su $T$. In particolare, se $X \to S$ è piatto, allora $X_T \to T$ è piatto.
:::

::: proof
1. Un'immersione aperta induce isomorfismi sulle spighe. La seconda affermazione è la parte 2 della @prop:flt-base-change per le spighe $\mathcal{O}_{S,g(f(x))} \to \mathcal{O}_{Y,f(x)} \to \mathcal{O}_{X,x}$.
2. Lo schema $X_T$ è ricoperto dagli insiemi affini $\operatorname{Spec} B \otimes_A A'$, dove $\operatorname{Spec} B \subseteq X$ e $\operatorname{Spec} A' \subseteq T$ sono mandati in $\operatorname{Spec} A \subseteq S$. Su un insieme di questo tipo il pullback è il modulo $M \otimes_B (B \otimes_A A') = M \otimes_A A'$ con $M = \mathcal{F}(\operatorname{Spec} B)$. È piatto su $A'$ per la parte 1 della @prop:flt-base-change.
:::

::: lean prop:flm-permanence
:::

Un morfismo piatto può non raggiungere ogni punto della base.

::: definition def:flm-faithfully-flat (Morfismo fedelmente piatto)
Un morfismo di schemi è un **morfismo fedelmente piatto** se è piatto e suriettivo.
:::

::: lean def:flm-faithfully-flat
:::

Per il @thm:flt-faithful il morfismo $\operatorname{Spec} B \to \operatorname{Spec} A$ è fedelmente piatto esattamente quando $B$ è un $A$-modulo fedelmente piatto. I morfismi suriettivi restano suriettivi dopo un cambio di base (@exr:fpr-surjective), e lo stesso vale per i morfismi fedelmente piatti.

::: example ex:flm-half (Piatto ma non fedelmente piatto)
Il morfismo $\operatorname{Spec}\mathbb{Z}[1/2] \to \operatorname{Spec}\mathbb{Z}$ è piatto e non raggiunge il punto $(2)$. Quindi non è fedelmente piatto. Il modulo $N = \mathbb{Z}/2$ diventa $N \otimes \mathbb{Z}[1/2] = 0$, quindi sopra non lo vedi. Ora prendi $B = \mathbb{Z}[1/2] \times \mathbb{Z}[1/3]$. Il suo spettro è unione disgiunta degli aperti $D(2)$ e $D(3)$, che ricoprono $\operatorname{Spec}\mathbb{Z}$. Quindi $\mathbb{Z} \to B$ è fedelmente piatto. Allo stesso modo ogni ricoprimento aperto di uno schema determina un morfismo fedelmente piatto dall'unione disgiunta degli aperti.
:::

## Famiglie su una curva

Su una curva la piattezza si vede. Sia $C$ uno schema noetheriano integro regolare di dimensione $1$ (@def:smo-regular), con punto generico $\eta$. Esempi sono $\mathbb{A}^1_k$, $\mathbb{P}^1_k$, $\operatorname{Spec}\mathbb{Z}$ e lo spettro di un anello di valutazione discreta. Ogni aperto affine non vuoto di $C$ è $\operatorname{Spec} A$ per un dominio di Dedekind $A$: gli anelli locali di $A$ sono campi o anelli di valutazione discreta (@prop:rlr-dimension-one), quindi $A$ è integralmente chiuso (@prop:intx-normal-local).

::: proposition prop:flm-curve (Piatto su una curva regolare) {lean="none: the proof is long and is left to a later pass"}
Sia $f : X \to C$ un morfismo verso uno schema $C$ come prima.

1. Sia $X$ integro. Allora $f$ è piatto esattamente quando $f(X)$ è denso in $C$.
2. Sia $X$ localmente noetheriano. Allora $f$ è piatto esattamente quando per ogni aperto affine $\operatorname{Spec} B$ di $X$ tutti i primi associati di $B$ sono mandati in $\eta$.
3. Sia $X$ localmente noetheriano e ridotto. Allora $f$ è piatto esattamente quando ogni componente irriducibile di $X$ ha immagine densa in $C$.
:::

::: proof
Per la @prop:flm-affine puoi lavorare su aperti affini $\operatorname{Spec} B \ne \varnothing$ di $X$ mandati in $\operatorname{Spec} A \subseteq C$. Per la @prop:flt-dedekind l'anello $B$ è piatto su $A$ esattamente quando nessun elemento non nullo $a \in A$ è un divisore dello zero su $B$. Qui un primo di $B$ è mandato in $\eta$ esattamente quando non contiene l'immagine di alcun $a \in A$ non nullo.

1. Ora $B$ è un dominio, quindi la condizione dice che $A \to B$ è iniettivo. Questo significa che il primo $(0)$ di $B$, il punto generico $\xi$ di $X$, è mandato in $\eta$. Poiché $f(X) \subseteq \overline{\{f(\xi)\}}$, questo vale esattamente quando $f(X)$ è denso.
2. I divisori dello zero su $B$ sono gli elementi dei primi associati (@thm:pdec-zero-divisors). Quindi la condizione dice che nessun primo associato contiene l'immagine di un $a$ non nullo. I primi associati sono compatibili con la localizzazione (@prop:pdec-ass-exact), quindi basta verificare i membri di un ricoprimento affine.
3. In un anello noetheriano ridotto $B$ l'intersezione dei primi minimali $\mathfrak{q}_1, \dots, \mathfrak{q}_r$ è $0$. Quindi $B$ è un sottomodulo di $\prod_i B/\mathfrak{q}_i$, e i primi associati sono quelli minimali (@prop:pdec-ass-exact). Sono i punti generici delle componenti che incontrano $\operatorname{Spec} B$. Come nella parte 1, una componente ha immagine densa esattamente quando il suo punto generico è mandato in $\eta$.
:::

La @fig:flm-curve mostra come la parte 3 fallisce: una componente che sta in una fibra non è nel limite delle altre fibre.

::: figure fig:flm-curve {fig=g13-flm-curve width=0.95}
Due superfici sulla retta $t$. A sinistra: la superficie $xy = t$ è irriducibile ed è piatta sulla retta. A destra: la superficie $ty = 0$ ha due componenti. Il piano $t = 0$ sta in una fibra, quindi questa superficie non è piatta sulla retta. Le linee spesse sono le fibre.
:::

::: example ex:flm-embedded (Una componente che non si vede)
Sia $B = k[t, y]/(ty, y^2)$. Lo spettro di $B$ ha i punti della retta $t$, e $B_{\mathrm{red}} = k[t]$ è piatto su $k[t]$. Ma $y \neq 0$ e $ty = 0$, quindi $B$ non è piatto. I primi associati di $B$ sono $(y)$ e $(t, y)$, e il secondo è un punto incorporato sopra $t = 0$.
:::

La proposizione richiede una curva regolare. La normalizzazione di una curva nodale è un morfismo di curve integre, ed è finito e suriettivo, ma non è piatto (@exr:flm-node). Richiede anche la dimensione $1$, come mostra lo scoppiamento.

::: check chk:flm-flat
1. Un'immersione chiusa $\operatorname{Spec} A/I \to \operatorname{Spec} A$ è piatta per $A = \mathbb{Z}$ e $I = (6)$? E per $A = \mathbb{Z} \times \mathbb{Z}$ e $I = 0 \times \mathbb{Z}$?
2. Per quali $n \ge 0$ il morfismo $\operatorname{Spec}\mathbb{Z}[x]/(nx - 1) \to \operatorname{Spec}\mathbb{Z}$ è piatto, e per quali $n$ è fedelmente piatto?
3. Quali componenti ha $\operatorname{Spec} k[t, x, y]/(txy)$? È piatto sulla retta $t$?
4. Sia $X \to S$ piatto e $T \to S$ un'immersione chiusa. Il morfismo $X_T \to X$ è piatto?
:::
