---
title: Immersioni
source: content/G13-schemes/04-fibre-products/06-fpr-immersions.md
source_hash: "dc3636be"
translator: agent
reviewed_by: ""
---

## Immersioni aperte e chiuse

Un sottoinsieme aperto di uno schema è uno schema in un solo modo. Un sottoinsieme chiuso è diverso: sopra il punto $x = 0$ di una retta ci sono gli anelli $k[x]/(x)$, $k[x]/(x^2)$, $k[x]/(x^3)$ e così via. Quindi una parte chiusa di uno schema richiede un fascio di funzioni tra i dati.

::: definition def:fpr-immersions (Immersioni)
Sia $i : Z \to X$ un morfismo di schemi.

1. $i$ è un'**immersione aperta di schemi** se è un isomorfismo di $Z$ su un sottoschema aperto di $X$.
2. $i$ è un'**immersione chiusa di schemi** se $i(Z)$ è chiuso in $X$, l'applicazione $i : Z \to i(Z)$ è un omeomorfismo e l'omomorfismo di fasci $\mathcal{O}_X \to i_*\mathcal{O}_Z$ è suriettivo.
3. $i$ è un'**immersione di schemi** se è un'immersione chiusa $Z \to U$ seguita da un'immersione aperta $U \to X$.

Un **sottoschema chiuso** di $X$ è un'immersione chiusa $i : Z \to X$. Due immersioni chiuse $i$ e $i'$ definiscono lo stesso sottoschema chiuso se $i' = i \circ u$ per un isomorfismo $u$.
:::

::: lean def:fpr-immersions
:::

Un omomorfismo di fasci è suriettivo quando lo è su tutte le spighe. Sia $i : Z \to i(Z)$ un omeomorfismo su un chiuso. La spiga di $i_*\mathcal{O}_Z$ in $x = i(z)$ è $\mathcal{O}_{Z, z}$, e in un punto fuori da $i(Z)$ è $0$. Quindi la terza parte della condizione 2 dice che $\mathcal{O}_{X, i(z)} \to \mathcal{O}_{Z, z}$ è suriettivo per ogni $z \in Z$. In particolare $z$ e $i(z)$ hanno lo stesso campo residuo.

Le condizioni di un'immersione aperta o chiusa si possono verificare sugli elementi di un ricoprimento aperto di $X$. Se $X = \bigcup_j U_j$ e ogni $i^{-1}(U_j) \to U_j$ è un'immersione chiusa, allora anche $i$ lo è. Questo vale perché «chiuso», «omeomorfismo sull'immagine» e la condizione sulle spighe sono proprietà locali su $X$.

::: pitfall pit:fpr-surjective-sheaf (Suriettività sulle spighe)
Un'immersione chiusa può non essere suriettiva sulle funzioni globali. Sia $Z$ l'unione dei due punti chiusi $0$ e $\infty$ di $\mathbb{P}^1_k$, con $\mathcal{O}(Z) = k \times k$. Le uniche funzioni globali su $\mathbb{P}^1_k$ sono le costanti, quindi $k \to k \times k$ non è suriettivo. Per un $X$ affine il teorema seguente esclude questo caso.
:::

## Sottoschemi chiusi di uno schema affine

::: theorem thm:fpr-closed-affine (Sottoschemi chiusi di uno schema affine) {lean="none: the proof is long and is left to a later pass"}
Sia $X = \operatorname{Spec} A$.

1. Per ogni ideale $I$ di $A$ il morfismo $\operatorname{Spec} A/I \to X$ è un'immersione chiusa con immagine $V(I)$.
2. Sia $i : Z \to X$ un'immersione chiusa. Allora $Z$ è affine e $A \to \Gamma(Z, \mathcal{O}_Z)$ è suriettivo. Con il suo nucleo $I$ si ha $Z = \operatorname{Spec} A/I$ come sottoschema chiuso.
3. Quindi l'applicazione $I \mapsto \operatorname{Spec} A/I$ è una biiezione dagli ideali di $A$ ai sottoschemi chiusi di $X$. Il morfismo $\operatorname{Spec} A/J \to X$ si fattorizza attraverso $\operatorname{Spec} A/I$ esattamente quando $I \subseteq J$.
:::

L'ideale $I = A$ corrisponde allo schema vuoto, e $I = (0)$ corrisponde a $X$.

::: proof
1. Per la parte 1 della @prop:aff-closed l'applicazione è un omeomorfismo sul chiuso $V(I)$. L'omomorfismo sulle spighe in un primo $\mathfrak{p} \in V(I)$ è $A_{\mathfrak{p}} \to A_{\mathfrak{p}}/IA_{\mathfrak{p}}$, che è suriettivo.
2. Sia $B = \Gamma(Z, \mathcal{O}_Z)$ e sia $\varphi : A \to B$ l'omomorfismo di $i$. Si ha $i^{-1}(D(g)) = Z_{\varphi(g)}$ per $g \in A$ per l'@eq:aff-preimage.

   *Pezzi affini della forma $Z_{\varphi(g)}$.* Sia $x \in X$. Cerchiamo $g \in A$ con $x \in D(g)$ e $Z_{\varphi(g)}$ affine. Se $x \notin i(Z)$, esiste un aperto principale $D(g)$ attorno a $x$ che non interseca il chiuso $i(Z)$. Allora $Z_{\varphi(g)} = \varnothing$, che è lo schema affine dell'anello nullo. Se $x = i(z)$, prendi un intorno aperto affine $W$ di $z$ in $Z$. Poiché $i$ è un omeomorfismo sulla sua immagine, $i(W) = i(Z) \cap O$ per un aperto $O$ di $X$. Prendi $g$ con $x \in D(g) \subseteq O$. Allora $Z_{\varphi(g)} = i^{-1}(D(g)) \subseteq W$. Quindi $Z_{\varphi(g)}$ è l'aperto principale della funzione $\varphi(g)|_W$ nello schema affine $W$, ed è affine.

   *Lo schema $Z$ è affine.* Gli insiemi $D(g)$ del primo passo ricoprono $X$, e $X$ è quasicompatto (@prop:prsp-quasi-compact). Quindi un numero finito di essi, $D(g_1), \dots, D(g_n)$, ricopre $X$. Allora $g_1, \dots, g_n$ generano l'ideale $A$. Gli elementi $\varphi(g_1), \dots, \varphi(g_n)$ generano l'ideale $B$, poiché $\varphi$ manda un'identità $1 = \sum_j c_jg_j$ in un'identità analoga in $B$. Gli insiemi $Z_{\varphi(g_j)}$ sono affini. Per il @thm:schm-affine-criterion $Z$ è affine, quindi $Z = \operatorname{Spec} B$.

   *L'omomorfismo $\varphi$ è suriettivo.* Per la @prop:lclz-exact-local basta che $A_{\mathfrak{p}} \to B_{\mathfrak{p}} = B \otimes_A A_{\mathfrak{p}}$ sia suriettivo per ogni primo $\mathfrak{p}$ di $A$. I primi di $B_{\mathfrak{p}}$ sono i primi $\mathfrak{q}'$ di $B$ con $\varphi^{-1}(\mathfrak{q}') \subseteq \mathfrak{p}$. Questa condizione dice che $\mathfrak{p}$ appartiene alla chiusura del punto $i(\mathfrak{q}')$. Se $\mathfrak{p} \notin i(Z)$, non esiste un $\mathfrak{q}'$ di questo tipo, perché $i(Z)$ è chiuso. Quindi $B_{\mathfrak{p}} = 0$. Se $\mathfrak{p} = i(\mathfrak{q})$, allora $\mathfrak{q}$ appartiene alla chiusura di $\mathfrak{q}'$, perché $i$ è un omeomorfismo su $i(Z)$. Quindi $\mathfrak{q}' \subseteq \mathfrak{q}$. Quindi $B_{\mathfrak{p}}$ è un anello locale in cui gli elementi di $B \setminus \mathfrak{q}$ sono invertibili, e $B_{\mathfrak{p}} = B_{\mathfrak{q}}$. L'omomorfismo $A_{\mathfrak{p}} \to B_{\mathfrak{q}}$ è l'omomorfismo di $i$ sulle spighe, che è suriettivo.

   Quindi $\varphi$ induce un isomorfismo $A/I \to B$, e $\operatorname{Spec} B \to \operatorname{Spec} A/I$ è un isomorfismo sopra $X$.
3. Per la parte 2 ogni sottoschema chiuso proviene da un ideale. La parte 4 della @prop:aff-closed è l'enunciato sulla fattorizzazione. Se $I$ e $J$ definiscono lo stesso sottoschema chiuso, allora $I \subseteq J$ e $J \subseteq I$.
:::

La @fig:fpr-closed mostra i sottoschemi chiusi di una retta. Per una retta su un campo $k$ gli ideali diversi da $(0)$ sono gli ideali $(F)$ con $F$ monico. Quindi i sottoschemi chiusi che non sono tutta la retta sono gli insiemi finiti di punti chiusi con una molteplicità in ogni punto. In più variabili c'è di più: gli ideali $(x, y^2)$ e $(x^2, xy, y^2)$ di $k[x, y]$ hanno lo stesso insieme degli zeri di $(x, y)$.

::: figure fig:fpr-closed {fig=g13-fpr-closed width=0.95}
Sottoschemi chiusi della retta $\operatorname{Spec} k[x]$ e i loro ideali. Un ideale più grande dà un sottoschema più piccolo. Un disco attorno a un punto rappresenta una molteplicità.
:::

::: corollary cor:fpr-closed-pieces (Sottoschemi chiusi sui pezzi affini) {lean="none: the proof is long and is left to a later pass"}
Sia $i : Z \to X$ un'immersione chiusa e $U = \operatorname{Spec} A$ un aperto affine di $X$. Allora $i^{-1}(U) = \operatorname{Spec} A/I$ per un ideale $I$ di $A$. In particolare $i^{-1}(U)$ è affine. Un morfismo $g : T \to X$ si fattorizza attraverso $i$ in al più un modo.
:::

::: proof
La restrizione $i^{-1}(U) \to U$ è un'immersione chiusa, e si applica il @thm:fpr-closed-affine. Per l'ultima frase siano $h, h' : T \to Z$ con $i \circ h = i \circ h' = g$. Su $g^{-1}(U)$ coincidono per la parte 3 della @prop:aff-closed, e gli insiemi $g^{-1}(U)$ ricoprono $T$.
:::

## Composizione e cambio di base

::: proposition prop:fpr-immersions (Immersioni per composizione e cambio di base)
1. La composizione di due immersioni chiuse è un'immersione chiusa. Il cambio di base di un'immersione chiusa è un'immersione chiusa.
2. Lo stesso vale per le immersioni aperte e per le immersioni.
3. Un'immersione aperta seguita da un'immersione chiusa è un'immersione.
:::

::: proof
1. *Composizione.* Per $Z \to Y \to X$ e un aperto affine $\operatorname{Spec} A$ di $X$ le controimmagini in $Y$ e $Z$ sono $\operatorname{Spec} A/I$ e $\operatorname{Spec} A/J$ con $I \subseteq J$. Quindi la composizione è un'immersione chiusa sugli elementi di un ricoprimento affine di $X$.

   *Cambio di base.* Sia $i : Z \to X$ un'immersione chiusa e $g : X' \to X$. Prendi gli aperti affini $U = \operatorname{Spec} A$ di $X$ e $U' = \operatorname{Spec} A'$ di $X'$ con $g(U') \subseteq U$. Sia $i^{-1}(U) = \operatorname{Spec} A/I$. Per il @lem:fpr-open e il @lem:fpr-affine la controimmagine di $U'$ in $Z \times_X X'$ è lo spettro di $A/I \otimes_A A' = A'/IA'$. Quindi è un sottoschema chiuso di $U'$. Gli insiemi $U'$ ricoprono $X'$.
2. Per le immersioni aperte la composizione è chiara dalla definizione, e il cambio di base è nell'@ex:fpr-open-intersection. Un'immersione $Z \to U \to X$ ha cambio di base $Z' \to g^{-1}(U) \to X'$, un'immersione chiusa seguita da un'immersione aperta. Per la composizione di immersioni serve la parte 3.
3. Sia $V \to Z$ un'immersione aperta e $Z \to X$ un'immersione chiusa. Poiché $Z$ ha la topologia di un sottoinsieme di $X$, esiste un aperto $O \subseteq X$ con $V = Z \cap O$. Allora $V \to O$ è il cambio di base di $Z \to X$ a $O$, quindi è un'immersione chiusa. È seguita dall'immersione aperta $O \to X$.

*Parte 2, composizione di immersioni.* Siano $Y \to V \to Z \to U \to X$ immersioni, nell'ordine chiusa, aperta, chiusa e aperta. Per la parte 3 possiamo sostituire $V \to Z \to U$ con $V \to O \to U$, chiusa e poi aperta. Ora $Y \to V \to O$ è un'immersione chiusa e $O \to U \to X$ è un'immersione aperta.
:::

::: lean prop:fpr-immersions
:::

L'ordine nella definizione di immersione conta. Per la parte 3 anche l'altro ordine dà delle immersioni. Ma non ogni immersione è un'immersione aperta seguita da una chiusa. Lo Stacks project contiene un controesempio, con un $Z$ non ridotto in uno schema $X$ non noetheriano [@stacksproject2026, Tag 01QW]. Nella @sec:fpr-reduced vedremo che i due ordini coincidono quando $Z$ è ridotto.

## Intersezioni

::: definition def:fpr-intersection (Intersezione di sottoschemi chiusi) {lean="none: the definition is left to a later pass, with the results that use it"}
Siano $Z$ e $Z'$ sottoschemi chiusi di $X$. La loro **intersezione schematica** è $Z \cap Z' = Z \times_X Z'$.
:::

Per la @prop:fpr-immersions i morfismi $Z \times_X Z' \to Z' \to X$ ne fanno un sottoschema chiuso di $X$. Un morfismo verso $X$ si fattorizza attraverso $Z \cap Z'$ esattamente quando si fattorizza attraverso $Z$ e attraverso $Z'$. Per la @prop:fpr-points il suo insieme sottostante è l'intersezione dei due insiemi. Sulle pezzi affini è dato dalla somma dei due ideali (@exr:fpr-sum-ideals).

::: example ex:fpr-conic-lines (Una conica e le rette per un punto)
Sia $k$ un campo. La conica $Q$ di equazione $x^2 = yz$ e la retta $L_c$ di equazione $y = cz$, $c \in k$, sono sottoschemi chiusi di $\mathbb{P}^2_k$. Su ciascuno dei tre pezzi affini una coordinata vale $1$, e l'equazione genera un ideale. Su un'intersezione due di queste equazioni differiscono per un'unità, quindi lì gli ideali coincidono. I pezzi si incollano in un unico sottoschema chiuso, come nella dimostrazione del @lem:fpr-ideals nella sezione seguente. Sul pezzo $z = 1$ hanno gli ideali $(y - x^2)$ e $(y - c)$. Un punto con $z = 0$ su entrambi avrebbe $x^2 = 0$ e $y = 0$, quindi non ne esiste nessuno. Quindi
$$ Q \cap L_c = \operatorname{Spec} k[x]/(x^2 - c) . $$ {#eq:fpr-conic-line}
Tutte le rette $L_c$ passano per il punto $(1 : 0 : 0)$, che non appartiene a $Q$. Per $k = \mathbb{R}$ e $c > 0$ l'intersezione ha due punti, per $c < 0$ è un punto con campo residuo $\mathbb{C}$. La retta $L_0$ è tangente, e $Q \cap L_0 = \operatorname{Spec} k[x]/(x^2)$ ricorda questo fatto (@fig:fpr-nonreduced-intersection). L'anello nell'@eq:fpr-conic-line ha dimensione $2$ in tutti i casi. Questo è il numero $2 \cdot 1$ del teorema di Bézout, senza una regola speciale per le tangenti.
:::

::: figure fig:fpr-nonreduced-intersection {fig=g13-fpr-nonreduced-intersection width=0.95}
La conica $y = x^2$ nel pezzo $z = 1$ con le rette $y = 1$, $y = 0$ e $y = -1$. Le intersezioni sono due punti, un punto doppio e un punto con campo residuo $\mathbb{C}$, che la figura reale non mostra.
:::

::: check chk:fpr-immersions
1. Quali sottoschemi chiusi di $\operatorname{Spec}\mathbb{Z}$ hanno come insieme sottostante $\{(2), (3)\}$?
2. $\operatorname{Spec} k[x, 1/x] \to \operatorname{Spec} k[x]$ è un'immersione chiusa, un'immersione aperta o nessuna delle due?
3. Sia $i$ un'immersione insieme chiusa e aperta. Che cosa puoi dire della sua immagine?
4. Trova l'intersezione delle curve $y = x^3$ e $y = 0$ in $\mathbb{A}^2_k$. Quanti punti ha e qual è la dimensione del suo anello su $k$?
:::
