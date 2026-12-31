---
title: Punti geometrici
source: content/G13-schemes/04-fibre-products/08-fpr-geometric.md
source_hash: "e1c987ad"
translator: agent
reviewed_by: ""
---

## Un punto reale con due rette complesse

Il polinomio $x^2 + y^2$ è irriducibile su $\mathbb{R}$. Quindi $X = \operatorname{Spec}\mathbb{R}[x, y]/(x^2 + y^2)$ è uno schema integro. Su $\mathbb{C}$ esso diventa $(x + iy)(x - iy)$, e $X_{\mathbb{C}}$ è l'unione di due rette. Le due rette si intersecano nell'origine, l'unico punto di $X$ con campo residuo $\mathbb{R}$ (@fig:fpr-geometric). La coniugazione complessa scambia le due rette. Quindi su $\mathbb{R}$ esse formano un'unica curva.

::: figure fig:fpr-geometric {fig=g13-fpr-geometric width=0.9}
Lo schema $x^2 + y^2 = 0$. Sotto: su $\mathbb{R}$ c'è un'unica curva irriducibile con un punto reale. Sopra: su $\mathbb{C}$ ci sono due rette, e la coniugazione $\sigma$ le scambia. I punti cerchiati sono un punto chiuso di $X$ con campo residuo $\mathbb{C}$ e i due punti sopra di esso.
:::

Una proprietà che sopravvive a tutte le estensioni del campo dice di più sulle equazioni e di meno sul campo. Chiamiamo *geometriche* queste proprietà. Un punto può anche essere considerato con un campo abbastanza grande.

::: definition def:fpr-geometric-point (Punto geometrico)
Un **punto geometrico** di uno schema $X$ è un morfismo $\operatorname{Spec}\Omega \to X$ con $\Omega$ campo algebricamente chiuso.
:::

::: lean def:fpr-geometric-point
:::

Un punto geometrico è un punto $x \in X$ con un omomorfismo $\kappa(x) \to \Omega$ (@prop:schm-points). Sia $k$ un campo con una chiusura algebrica $\overline{k}$, e sia $X$ uno schema su $k$ con un ricoprimento formato da spettri di $k$-algebre finitamente generate. Per l'@eq:fpr-base-change i $k$-morfismi $\operatorname{Spec}\overline{k} \to X$ sono i punti $\overline{k}$-razionali di $X_{\overline{k}}$. Per la @prop:nlst-residue-fields essi sono i punti chiusi dei pezzi affini di $X_{\overline{k}}$. Per $X = \operatorname{Spec} k[x_1, \dots, x_n]/(F_1, \dots, F_r)$ essi sono le soluzioni in $\overline{k}^n$. Un punto chiuso $x$ di $X$ è l'immagine di al più $[\kappa(x) : k]$ di essi, uno per ogni $k$-omomorfismo $\kappa(x) \to \overline{k}$.

## Proprietà geometriche

::: definition def:fpr-geometrically (Geometricamente irriducibile, ridotto, connesso)
Sia $X$ uno schema su un campo $k$. È uno **schema geometricamente irriducibile** su $k$ se $X_K$ è irriducibile per ogni estensione $K$ di $k$. È *geometricamente ridotto* se ogni $X_K$ è ridotto, e *geometricamente connesso* se ogni $X_K$ è connesso. È *geometricamente integro* se ogni $X_K$ è integro.
:::

::: lean def:fpr-geometrically
:::

Il campo $k$ fa parte della definizione. Lo schema $\operatorname{Spec}\mathbb{C}$ è geometricamente irriducibile su $\mathbb{C}$ ma non su $\mathbb{R}$. La definizione richiede tutti i campi $K$. Mostriamo che $K = \overline{k}$ basta. L'algebra proviene da G7.

::: lemma lem:fpr-domain (Domini su un campo algebricamente chiuso) {lean="none: the proof is long and is left to a later pass"}
Sia $k$ un campo algebricamente chiuso, e siano $A$ e $B$ $k$-algebre che sono domini. Allora $A \otimes_k B$ è un dominio.
:::

::: proof
Sia $uv = 0$ in $A \otimes_k B$. Un numero finito di elementi di $A$ e $B$ compare in $u$ e $v$. Generano sottoalgebre $A_0$ e $B_0$, e $A_0 \otimes_k B_0 \to A \otimes_k B$ è iniettivo, perché i moduli su un campo sono piatti (@prop:injf-projective-flat). Quindi $uv = 0$ in $A_0 \otimes_k B_0$. Questo anello è un dominio per il @cor:avar-tensor-domain. Quindi $u = 0$ oppure $v = 0$.
:::

::: proposition prop:fpr-geometric-test (La chiusura algebrica basta) {lean="none: the proof is long and is left to a later pass"}
Sia $X$ uno schema su un campo $k$. Se $X_{\overline{k}}$ è irriducibile, allora $X$ è geometricamente irriducibile.
:::

::: proof
*Un campo comune.* Sia $K$ un'estensione di $k$. L'anello $\overline{k} \otimes_k K$ non è $0$. Sia $L$ un campo residuo di esso. Allora $L$ contiene $\overline{k}$ e $K$. Si ha $X_L = (X_K)_L$, e la proiezione $X_L \to X_K$ è suriettiva per la @prop:fpr-points. L'immagine di uno spazio irriducibile è irriducibile. Quindi basta che $X_L$ sia irriducibile. È $(X_{\overline{k}})_L$. Quindi possiamo supporre che $k = \overline{k}$ e che $X$ sia irriducibile.

*Gli schemi ridotti bastano.* L'immersione chiusa $X_{\mathrm{red}} \to X$ ha il cambio di base $(X_{\mathrm{red}})_L \to X_L$. Questa è un'immersione chiusa, ed è suriettiva per la @prop:fpr-points. Quindi è un omeomorfismo, e possiamo sostituire $X$ con $X_{\mathrm{red}}$. Questo schema è integro (@prop:schm-integral).

*Pezzi integri.* Sia $U = \operatorname{Spec} A$ un aperto affine non vuoto di $X$. Allora $A$ è un dominio, e il pezzo aperto $U_L = \operatorname{Spec}(A \otimes_k L)$ di $X_L$ è irriducibile per il @lem:fpr-domain. Due pezzi di questo tipo $U_L$ e $V_L$ si intersecano, poiché $U \cap V \ne \varnothing$ e $X_L \to X$ è suriettiva. Siano $O$ e $O'$ aperti non vuoti di $X_L$. Allora $O$ interseca qualche $U_L$, e $O'$ interseca qualche $V_L$. Nello spazio irriducibile $U_L$ gli aperti non vuoti $O \cap U_L$ e $U_L \cap V_L$ si intersecano. Quindi $O$ interseca $V_L$. In $V_L$ gli aperti non vuoti $O \cap V_L$ e $O' \cap V_L$ si intersecano. Quindi $O \cap O' \ne \varnothing$.
:::

Lo stesso vale per gli schemi connessi. L'ultimo passo della soluzione dell'@exr:fpr-rational-connected lo dimostra. Per gli schemi ridotti fa parte del risultato successivo.

## Ridotto su un campo perfetto

::: proposition prop:fpr-perfect (Schemi ridotti su un campo perfetto) {lean="none: the proof is long and is left to a later pass"}
Sia $X$ uno schema su un campo $k$.

1. Se $k$ è perfetto e $X$ è ridotto, allora $X$ è geometricamente ridotto.
2. Per ogni campo $k$: se $X_{\overline{k}}$ è ridotto, allora $X$ è geometricamente ridotto.
:::

Ricorda che $k$ è perfetto se ogni polinomio irriducibile su $k$ è separabile (@def:sepn-perfect). Questo vale in caratteristica $0$, e in caratteristica $p$ esattamente quando ogni elemento è una $p$-esima potenza (@thm:sepn-perfect-fields).

::: proof
1. Lo schema $X$ è ricoperto da aperti affini, quindi sia $X = \operatorname{Spec} A$ con $A$ una $k$-algebra ridotta, e sia $K$ un'estensione di $k$. Mostriamo che $A \otimes_k K$ è ridotto. Più volte usiamo che $M \mapsto M \otimes_k N$ preserva le applicazioni iniettive sul campo $k$.

   *Algebre finitamente generate.* Un elemento nilpotente di $A \otimes_k K$ è una somma finita di tensori. Quindi appartiene a $A_0 \otimes_k K$ per una sottoalgebra finitamente generata $A_0$ di $A$. Questa è un sottoanello, e $A_0$ è ridotta. Quindi possiamo supporre che $A$ sia finitamente generata.

   *Campi.* Ora $A$ è noetheriana, quindi ha un numero finito di primi minimali $\mathfrak{p}_1, \dots, \mathfrak{p}_m$ (@thm:prsp-components). La loro intersezione è il nilradicale $(0)$. Sia $F_i$ il campo delle frazioni di $A/\mathfrak{p}_i$. Allora $A \to F_1 \times \dots \times F_m$ è iniettivo, e lo è anche $A \otimes_k K \to \prod_i F_i \otimes_k K$. Quindi basta che $F \otimes_k K$ sia ridotto per un'estensione finitamente generato $F$ di $k$.

   *Un'estensione separabile.* Poiché $k$ è perfetto, il @lem:vdim-separating dà elementi $t_1, \dots, t_r$ di $F$ algebricamente indipendenti su $k$, tali che $F$ è finita e separabile su $E = k(t_1, \dots, t_r)$. Per il @thm:sepn-primitive-element $F = E[y]/(G)$ con $G$ un polinomio irriducibile separabile. L'anello $E \otimes_k K$ è un anello di frazioni di $k[t_1, \dots, t_r] \otimes_k K = K[t_1, \dots, t_r]$, con denominatori non nulli. Quindi è un sottoanello di $M = K(t_1, \dots, t_r)$. Ora $F$ è un $E$-modulo libero. Quindi
   $$ F \otimes_k K = F \otimes_E (E \otimes_k K) \subseteq F \otimes_E M = M[y]/(G) . $$ {#eq:fpr-separable}
   I polinomi $G$ e $G'$ hanno massimo comun divisore $1$ su $E$, e quindi anche su $M$ (@thm:sepn-multiple-root). Quindi $G$ non ha fattori irriducibili multipli su $M$. Per il @thm:tnsm-fields l'anello $M[y]/(G)$ è un prodotto di campi, ed è ridotto.
2. Sia $K$ un'estensione di $k$, e sia $L$ un campo che contiene $\overline{k}$ e $K$ come nella dimostrazione della @prop:fpr-geometric-test. Il campo $\overline{k}$ è perfetto. Per la parte 1 lo schema $X_L = (X_{\overline{k}})_L$ è ridotto. Per un aperto affine $\operatorname{Spec} A$ di $X$ l'anello $A \otimes_k K$ è un sottoanello di $A \otimes_k L$. Quindi $X_K$ è ridotto.
:::

Un campo che non è perfetto ammette sempre un controesempio alla parte 1. Sia $a \in k$ senza radice $p$-esima in $k$, e sia $K = k(u)$ con $u^p = a$. Poiché $a$ non ha radice $p$-esima, $x^p - a$ è irriducibile, e il calcolo è lo stesso della parte 2 dell'@ex:fpr-fields: $K \otimes_k K = K[\varepsilon]/(\varepsilon^p)$. Quindi $\operatorname{Spec} K$ è ridotto ma non geometricamente ridotto su $k$.

::: example ex:fpr-geometric (Curve sui numeri razionali)
1. La circonferenza $C_{\mathbb{Q}}$ è geometricamente integra. Su $\overline{\mathbb{Q}}$ poni $u = x + iy$ e $v = x - iy$. Allora $x^2 + y^2 - 1 = uv - 1$, e l'anello è $\overline{\mathbb{Q}}[u, u^{-1}]$, un dominio. Quindi $C_{\overline{\mathbb{Q}}}$ è irriducibile e ridotto, e le due proposizioni si applicano.
2. Lo schema $x^2 - 2y^2 = 0$ su $\mathbb{Q}$ è integro. Su $\mathbb{Q}(\sqrt{2})$ è l'unione di due rette. È geometricamente connesso, perché entrambe le rette contengono l'origine.
3. Lo schema $x^2 = 2$ in $\mathbb{A}^2_{\mathbb{Q}}$ è integro con anello $\mathbb{Q}(\sqrt{2})[y]$. Su $\mathbb{Q}(\sqrt{2})$ è l'unione disgiunta di due rette. Non è geometricamente connesso.
:::

Nel terzo esempio non c'è alcun punto con campo residuo $\mathbb{Q}$. Questo non è un caso: uno schema su $k$ connesso con un punto $k$-razionale è geometricamente connesso (@exr:fpr-rational-connected).

::: check chk:fpr-geometric
1. Per quali $c \in \mathbb{Q}$ lo schema $x^2 - cy^2 = 0$ in $\mathbb{A}^2_{\mathbb{Q}}$ è geometricamente irriducibile? Per quali $c$ è geometricamente ridotto?
2. Quanti punti geometrici con $\Omega = \mathbb{C}$ di $\operatorname{Spec}\mathbb{Q}[x]/(x^3 - 2)$ ci sono? Quanti punti ha lo schema?
3. Sia $X$ uno schema geometricamente irriducibile su $k$ e $K$ un'estensione di $k$. $X_K$ è geometricamente irriducibile su $K$?
4. Dove la dimostrazione della @prop:fpr-perfect usa che $k$ è perfetto?
:::
