---
title: Le varietà sono schemi
source: content/G13-schemes/03-schemes-and-gluing/08-schm-varieties.md
source_hash: "0ffe9702"
translator: agent
reviewed_by: ""
---

## Schemi su un campo

In questa sezione $k$ è un campo algebricamente chiuso, come in G7. La struttura di un $k$-schema $Y \to \operatorname{Spec} k$ è la stessa di un omomorfismo $k \to \Gamma(Y, \mathcal{O}_Y)$ (@thm:aff-adjunction). Tutti gli anelli $\mathcal{O}_Y(U)$ sono quindi $k$-algebre. Un morfismo è un $k$-morfismo esattamente quando il pullback delle funzioni è $k$-lineare. Diciamo che $Y$ è *di tipo finito su* $k$ se è un'unione finita di aperti affini i cui anelli sono $k$-algebre finitamente generate. Allora ogni aperto affine ha un anello di questo tipo, per il @lem:schm-communication e la parte 3 del @lem:schm-examples. Il Capitolo 4 tratta basi diverse da $k$, e il Capitolo 5 tratta il tipo finito in generale.

Una prevarietà di G7 è uno spazio con funzioni che è un'unione di un numero finito di aperti affini (@def:vspc-prevariety). Può essere riducibile, e può non essere separata: la retta con due origini è un esempio. Una varietà affine di G7 è il suo insieme di punti in $k^n$, e anch'essa può essere riducibile. Il suo schema ha un punto per ogni sottoinsieme chiuso irriducibile (@fig:schm-variety).

::: figure fig:schm-variety {fig=g13-schm-variety width=0.95}
La curva $y^2 = x^3 + x^2$ di G7 e il suo schema. A sinistra: i punti con coordinate in $k$. A destra: lo schema ha gli stessi punti come punti chiusi, e un punto in più $\eta$, la cui chiusura è tutta la curva.
:::

Per un $k$-schema $Y$ sia $Y_0 \subseteq Y$ l'insieme dei punti chiusi, con la topologia di sottospazio. Per un aperto $U \subseteq Y$ poni $U_0 = U \cap Y_0$.

::: lemma lem:schm-closed-points (Punti chiusi) {lean="none: the proof is long and is left to a later pass"}
Sia $Y$ un $k$-schema di tipo finito su $k$.

1. Per $y \in Y$ e un aperto affine $U$ con $y \in U$ sono equivalenti: $y$ è chiuso in $Y$; $y$ è chiuso in $U$; l'omomorfismo $k \to \kappa(y)$ è un isomorfismo. Quindi $Y_0$ è l'insieme $Y(k)$ dei $k$-morfismi $\operatorname{Spec} k \to Y$.
2. Ogni intersezione non vuota di un aperto e di un chiuso di $Y$ contiene un punto di $Y_0$. Quindi l'applicazione $U \mapsto U_0$ è una biiezione dagli aperti di $Y$ agli aperti di $Y_0$. Rispetta unioni, intersezioni e inclusioni.
:::

::: proof
1. Se $y$ è chiuso in $Y$, allora è chiuso in $U$. Se $y$ è chiuso in $U = \operatorname{Spec} A$, allora è un ideale massimale di $A$, e $\kappa(y) = k$ per la @prop:nlst-residue-fields. Ora supponi che $k \to \kappa(y)$ sia un isomorfismo, e sia $V = \operatorname{Spec} C$ un aperto affine qualsiasi che contiene $y$. Per l'ideale primo $\mathfrak{p}$ di $y$ si ha $k \subseteq C/\mathfrak{p} \subseteq \kappa(y) = k$. Quindi $C/\mathfrak{p}$ è un campo, e $y$ è chiuso in $V$. Gli aperti affini ricoprono $Y$, quindi $y$ è chiuso in $Y$. Per la @prop:schm-points un $k$-morfismo $\operatorname{Spec} k \to Y$ è un punto $y$ con un omomorfismo $k$-lineare $\kappa(y) \to k$. Un omomorfismo di questo tipo è biiettivo, quindi è l'inverso di $k \to \kappa(y)$.
2. Sia $U$ aperto e $Z$ chiuso con $U \cap Z \ne \varnothing$. Scegli un aperto affine $V \subseteq U$ che intersechi $Z$. Il chiuso non vuoto $Z \cap V$ di $V$ contiene un punto chiuso di $V$, e per la parte 1 esso è chiuso in $Y$. Se $U$ e $U'$ sono aperti con $U \not\subseteq U'$, allora $U \cap (Y \setminus U')$ contiene un punto di $Y_0$, quindi $U_0 \not\subseteq U'_0$. Quindi l'applicazione è iniettiva. È suriettiva per la definizione della topologia di $Y_0$.
:::

## L'equivalenza

Una funzione $f \in \mathcal{O}_Y(U)$ ha un valore $f(y) \in \kappa(y) = k$ in ogni $y \in U_0$. Quindi definisce una funzione $f_0 : U_0 \to k$. Sia $\mathcal{O}_{Y_0}(U_0)$ l'insieme di tutte queste funzioni.

::: theorem thm:schm-varieties (Le prevarietà sono schemi ridotti) {lean="none: the statement compares with the prevarieties of G7, a link that is left to a later pass"}
Sia $k$ un campo algebricamente chiuso.

1. Per ogni $k$-schema ridotto $Y$ di tipo finito su $k$, lo spazio $Y_0$ con le funzioni $f_0$ è una prevarietà, e $\mathcal{O}_Y(U) \to \mathcal{O}_{Y_0}(U_0)$ è un isomorfismo per ogni aperto $U$. Se $Y = \operatorname{Spec} A$, allora $Y_0$ è la varietà affine con anello $A$.
2. Il funtore $Y \mapsto Y_0$ è una [[equivalence-of-categories|equivalenza]] dalla categoria dei $k$-schemi ridotti di tipo finito su $k$, con i $k$-morfismi, alla categoria delle prevarietà su $k$.
3. Per $Y$ come nella parte 1, $Y$ è integro esattamente quando $Y_0$ è irriducibile.
:::

::: proof
*Le funzioni sono determinate dai loro valori.* Sia $f \in \mathcal{O}_Y(U)$ con $f_0 = 0$. L'aperto $U_f$ non contiene punti di $Y_0$, quindi è vuoto per il @lem:schm-closed-points. Come nella dimostrazione della @prop:schm-integral, $f$ è nilpotente su ogni aperto affine, quindi $f = 0$, poiché $Y$ è ridotto.

*Parte 1.* Verifichiamo le condizioni della @def:vspc-space. Le restrizioni sono chiare, e le costanti provengono da $k$. Sia $U = \bigcup_i U_i$, e sia $h : U_0 \to k$ una funzione che su $(U_i)_0$ è data da $f_i \in \mathcal{O}_Y(U_i)$. Allora $f_i$ e $f_j$ hanno gli stessi valori su $U_i \cap U_j$, quindi coincidono lì, e si incollano in una funzione $f \in \mathcal{O}_Y(U)$ con $f_0 = h$. Per $f \in \mathcal{O}_Y(U)$ l'insieme dove $f_0 \ne 0$ è $(U_f)_0$. È aperto, e $1/f \in \mathcal{O}_Y(U_f)$.

Sia $U = \operatorname{Spec} A$ affine e aperto in $Y$. Allora $A$ è un'algebra affine ridotta. Per la parte 3 del @thm:vspc-affine la sua varietà affine ha come punti gli ideali massimali di $A$, con la topologia di $\operatorname{Spec} A$ e gli stessi valori $f(y)$. Una funzione è regolare esattamente quando è vicino a ogni punto un quoziente $a/h$ con $h$ che lì non è nullo, e questo vale per le funzioni $f_0$ (@thm:aff-structure-sheaf). Quindi $U_0$ è questa varietà affine. Un numero finito di di questi insiemi ricoprono $Y_0$, quindi è una prevarietà.

*Il funtore.* Sia $g : Y \to Z$ un $k$-morfismo e $y \in Y_0$. L'omomorfismo $k$-lineare $\kappa(g(y)) \to \kappa(y) = k$ è iniettivo, quindi $\kappa(g(y)) = k$ e $g(y) \in Z_0$. Per una funzione $f$ vicino a $g(y)$ il valore di $g^\flat(f)$ in $y$ è $f(g(y))$ (@prop:lrs-vanish). Quindi la restrizione $g_0 : Y_0 \to Z_0$ è un morfismo di spazi con funzioni.

*Pienamente fedele, codominio affine.* Sia $Z = \operatorname{Spec} C$. Per il @thm:aff-adjunction i $k$-morfismi $Y \to Z$ sono gli omomorfismi di $k$-algebre $C \to \Gamma(Y, \mathcal{O}_Y)$. Per la @prop:vspc-to-affine i morfismi $Y_0 \to Z_0$ sono gli omomorfismi di $k$-algebre $C \to \mathcal{O}_{Y_0}(Y_0)$. I due anelli a destra sono uguali, ed entrambe le biiezioni sono date dal pullback delle funzioni. Quindi $g \mapsto g_0$ è una biiezione.

*Pienamente fedele, codominio qualsiasi.* Sia $Z$ ricoperto da aperti affini $W_j$, e sia $\gamma : Y_0 \to Z_0$ un morfismo. Sia $V_j \subseteq Y$ l'aperto con $(V_j)_0 = \gamma^{-1}((W_j)_0)$. Gli insiemi $V_j$ ricoprono $Y$ per il @lem:schm-closed-points. Lo schema $Y$ è noetheriano, quindi anche i suoi aperti sono ridotti e di tipo finito. Se $g_0 = \gamma$, allora $g^{-1}(W_j) = V_j$, poiché entrambi hanno gli stessi punti chiusi. Per il caso affine esiste esattamente un $k$-morfismo $g_j : V_j \to W_j$ con $(g_j)_0 = \gamma$ su $(V_j)_0$. Quindi $g$ è unico, ed esiste se le $g_j$ coincidono sulle intersezioni. Sia $W \subseteq W_i \cap W_j$ un aperto affine. Le controimmagini di $W$ con $g_i$ e $g_j$ hanno gli stessi punti chiusi in $V_i \cap V_j$, quindi coincidono lì, e $g_i = g_j$ su di esse per il caso affine. Questi insiemi ricoprono $V_i \cap V_j$. Per la @prop:lrs-glue-morphisms le $g_j$ si incollano in un $g$ con $g_0 = \gamma$.

*Ogni prevarietà compare.* Sia $P = P_1 \cup \dots \cup P_r$ una prevarietà con aperti affini $P_i$, e sia $Y_i = \operatorname{Spec} k[P_i]$. Per la parte 1, $(Y_i)_0 = P_i$. Sia $U_{ij} \subseteq Y_i$ l'aperto con $(U_{ij})_0 = P_i \cap P_j$. L'identità di $P_i \cap P_j$ proviene da esattamente un isomorfismo $\varphi_{ij} : U_{ij} \to U_{ji}$. La condizione di cociclo vale sui punti chiusi, quindi vale in generale per il @lem:schm-closed-points e l'unicità dei morfismi. Per il @thm:schm-glue si ottiene un $k$-schema $Y$. È ridotto e di tipo finito. Le inclusioni $P_i \to P$ si incollano in un isomorfismo $Y_0 \to P$. Quindi il funtore è un'equivalenza per il @thm:eqv-criterion.

*Parte 3.* Uno spazio è irriducibile se è non vuoto e due aperti non vuoti si intersecano sempre. Per il @lem:schm-closed-points questo vale per $Y$ esattamente quando vale per $Y_0$. Ora usa la @prop:schm-integral.
:::

Quindi non si perde nulla quando sostituisci una prevarietà con il suo schema. Lo schema lascia posto a due cose che G7 esclude: funzioni nilpotenti e campi non algebricamente chiusi. Le intersezioni mostrano il primo caso. In G7 la parabola $y = x^2$ e la retta $y = 0$ si incontrano in un punto. Come schemi si incontrano in $\operatorname{Spec} k[x]/(x^2)$, che ricorda che sono tangenti. Il Capitolo 4 costruisce queste intersezioni come prodotti fibrati.

::: pitfall pit:schm-k-structure (Il campo deve agire)
Il teorema parla di $k$-morfismi. La coniugazione complessa dà un isomorfismo di schemi $\operatorname{Spec}\mathbb{C} \to \operatorname{Spec}\mathbb{C}$ che non è un $\mathbb{C}$-morfismo, e non è un morfismo di varietà (@rem:lrs-linear). Due varietà possono avere schemi isomorfi senza essere isomorfe su $k$. Non lo dimostriamo.
:::

::: check chk:schm-varieties
1. Quali punti di $\operatorname{Spec} k[x, y]$ mancano in $\mathbb{A}^2$?
2. Sia $Y$ lo schema di $\mathbb{P}^1$ su $k$. Quali sono i suoi punti?
3. Perché serve che $Y$ sia ridotto per l'iniettività di $\mathcal{O}_Y(U) \to \mathcal{O}_{Y_0}(U_0)$? Fai un esempio.
4. Quale prevarietà corrisponde a $\operatorname{Spec} k[x, y]/(xy)$? Il suo schema è integro?
:::
