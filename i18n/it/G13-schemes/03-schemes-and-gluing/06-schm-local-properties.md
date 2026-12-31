---
title: Proprietà sui pezzi affini
source: content/G13-schemes/03-schemes-and-gluing/06-schm-local-properties.md
source_hash: "c7b3c5c3"
translator: agent
reviewed_by: ""
---

## Il lemma di comunicazione

Vogliamo dire che uno schema è noetheriano o ridotto se i suoi anelli lo sono. Uno schema ha molti aperti affini. Se conosciamo una proprietà per gli anelli di un ricoprimento, vale per gli anelli di tutti gli aperti affini? Grazie al **lemma di comunicazione affine** bastano due condizioni sulla proprietà, una per scendere a sottoinsiemi più piccoli e una per risalire.

::: lemma lem:schm-communication (Comunicazione affine)
Sia $P$ una proprietà degli anelli che dipende solo dalla classe di isomorfismo, con due condizioni.

1. *Discesa.* Se $A$ ha $P$, allora $A_f$ ha $P$ per ogni $f \in A$.
2. *Risalita.* Se $f_1, \dots, f_n \in A$ generano l'ideale $A$ e tutti gli $A_{f_i}$ hanno $P$, allora $A$ ha $P$. Il caso $n = 0$ dice che l'anello zero ha $P$.

Sia $X$ uno schema con un ricoprimento affine $X = \bigcup_i U_i$ tale che tutti gli anelli $\mathcal{O}_X(U_i)$ abbiano $P$. Allora $\mathcal{O}_X(V)$ ha $P$ per ogni aperto affine $V \subseteq X$.
:::

::: proof
Sia $V$ un aperto affine con anello $A$. Per ogni $x \in V$ scegli $i$ con $x \in U_i$. Per la parte 3 della @prop:schm-basis esiste un aperto $W$ con $x \in W \subseteq U_i \cap V$ che è un aperto principale di $U_i$ e di $V$. Quindi $W = V_f$ per qualche $f \in A$, e $\mathcal{O}_X(W) = A_f$. Lo stesso anello è una localizzazione di $\mathcal{O}_X(U_i)$ in un elemento. Per la condizione 1 ha $P$.

Questi insiemi $V_f$ ricoprono $V$, e $V$ è quasicompatto (@prop:prsp-quasi-compact). Quindi $V = V_{f_1} \cup \dots \cup V_{f_n}$ per un numero finito di essi. Nessun primo di $A$ contiene tutti gli $f_i$, quindi generano l'ideale $A$. Per la condizione 2 l'anello $A$ ha $P$.
:::

::: lean lem:schm-communication
:::

La dimostrazione prima rimpicciolisce i pezzi, poi ne incolla un numero finito (@fig:schm-communication).

::: figure fig:schm-communication {fig=g13-schm-communication width=0.95}
I due passi. A sinistra: la proprietà scende dagli insiemi $U_i$ a insiemi piccoli che sono aperti principali di qualche $U_i$ e di $V$. A destra: un numero finito di insiemi piccoli ricopre $V$, e la proprietà risale a $V$.
:::

::: lemma lem:schm-examples (Tre proprietà) {lean="none: the proof is long and is left to a later pass"}
Le condizioni del @lem:schm-communication valgono per queste proprietà di un anello $A$:

1. $A$ è noetheriano;
2. $A$ è ridotto;
3. $A$ è un'algebra di tipo finito su un anello fisso $B$, per anelli con un omomorfismo da $B$ e isomorfismi $B$-lineari.
:::

::: proof
*Discesa.* Una localizzazione di un anello noetheriano è noetheriana (@prop:lclz-noetherian). Se $(a/f^m)^r = 0$ in $A_f$ con $r \ge 1$, allora $f^sa^r = 0$ in $A$ per qualche $s \ge 1$, quindi $(f^sa)^r = 0$. Se $A$ è ridotto, allora $f^sa = 0$ e $a/f^m = 0$. Se $A$ è generato da $a_1, \dots, a_r$ su $B$, allora $A_f$ è generato da questi e da $1/f$.

*Risalita.* Siano $f_1, \dots, f_n$ generatori dell'ideale $A$. Usiamo che un $A$-modulo $M$ è $0$ se tutti gli $M_{f_i}$ sono $0$. Ogni primo sta in qualche $D(f_i)$, quindi tutte le localizzazioni di $M$ nei primi sono $0$, e la parte 1 della @prop:lclz-exact-local dà $M = 0$. Per un elemento $a$ applichiamo questo al modulo $Aa$: se $a = 0$ in tutti gli $A_{f_i}$, allora $a = 0$.

1. Sia $I \subseteq A$ un ideale. Ciascun $I_{f_i}$ è generato da un numero finito di elementi, e possiamo sceglierli in $I$. Sia $J \subseteq I$ l'ideale generato da tutti questi elementi per ogni $i$. Allora $J_{f_i} = I_{f_i}$ per ogni $i$, quindi $(I/J)_{f_i} = 0$ per ogni $i$, e $I = J$.
2. Se $a^r = 0$ in $A$, allora $a = 0$ in ogni $A_{f_i}$. Quindi $a = 0$.
3. Sia $A_{f_i}$ generato su $B$ da un numero finito di frazioni con numeratori $a_{ij} \in A$ e potenze di $f_i$ come denominatori. Scrivi $1 = \sum_i c_if_i$. Sia $A' \subseteq A$ la $B$-sottoalgebra generata da tutti gli $a_{ij}$, da tutti gli $f_i$ e da tutti i $c_i$. Allora $A'_{f_i} = A_{f_i}$. Gli $f_i$ generano l'ideale $A'$ di $A'$, e l'$A'$-modulo $A/A'$ è $0$ in ogni localizzazione. Quindi $A = A'$.
:::

## Schemi ridotti e noetheriani

::: definition def:schm-reduced (Schemi ridotti e noetheriani)
Sia $X$ uno schema.

- $X$ è uno **schema ridotto** se $\mathcal{O}_X(U)$ è un anello ridotto per ogni aperto affine $U$.
- $X$ è *localmente noetheriano* se $\mathcal{O}_X(U)$ è un anello noetheriano per ogni aperto affine $U$. È uno **schema noetheriano** se è anche quasicompatto.
:::

::: lean def:schm-reduced
:::

Grazie ai due lemmi basta controllare gli anelli di un ricoprimento affine. Se $X$ è ridotto, allora $\mathcal{O}_X(U)$ è ridotto per ogni aperto $U$, poiché una funzione che è $0$ su ogni pezzo affine è $0$. Per gli anelli noetheriani un enunciato di questo tipo è falso: esistono schemi noetheriani $X$ per cui l'anello $\Gamma(X, \mathcal{O}_X)$ non è noetheriano. Prendi $\operatorname{Spec} k[x, y, \varepsilon]/(\varepsilon^2, y\varepsilon)$ senza il punto $(x, y, \varepsilon)$, che è $D(x) \cup D(y)$. Su $D(y)$ si ha $\varepsilon = 0$. Quindi l'anello delle funzioni globali è $k[x, y] \oplus \varepsilon k[x, 1/x]$. Il suo ideale $\varepsilon k[x, 1/x]$ non è di tipo finito, perché $y$ e $\varepsilon$ vi agiscono come $0$ e $k[x, 1/x]$ non è un $k[x]$-modulo di tipo finito.

Uno schema noetheriano è un'unione finita di spettri di anelli noetheriani, quindi il suo spazio è uno [[noetherian-space|spazio noetheriano]] (@prop:prsp-noetherian-space). In particolare, tutti i suoi aperti sono quasicompatti, e ha un numero finito di componenti irriducibili (@thm:prsp-components).

::: example ex:schm-nonreduced (Proprietà di alcuni schemi)
1. $\mathbb{P}^n_A$ è noetheriano se $A$ è noetheriano, e ridotto se $A$ è ridotto. I suoi $n + 1$ pezzi hanno anelli di polinomi su $A$.
2. $\operatorname{Spec} k[x, y]/(y^2)$ è noetheriano e non ridotto. Il suo spazio è la retta, e ha la funzione $y$ che vale $0$ in ogni punto.
3. L'unione disgiunta di un numero infinito di copie di $\operatorname{Spec} k$ è localmente noetheriano e non noetheriano.
:::

## Schemi integri

::: definition def:schm-integral (Schema integro)
Uno schema $X$ è uno **schema integro** se è non vuoto e $\mathcal{O}_X(U)$ è un dominio per ogni aperto non vuoto $U \subseteq X$.
:::

::: lean def:schm-integral
:::

Questa condizione non è del tipo del @lem:schm-communication. Lo schema $\operatorname{Spec}(k \times k)$ è un'unione di due copie di $\operatorname{Spec} k$, e $k \times k$ non è un dominio. Il risultato successivo mostra che cosa manca (@fig:schm-integral).

::: proposition prop:schm-integral (Integro significa ridotto e irriducibile)
Uno schema $X$ è integro esattamente quando è ridotto e il suo spazio è irriducibile. In particolare $\operatorname{Spec} A$ è integro esattamente quando $A$ è un dominio.
:::

::: proof
Sia $X$ integro. Un dominio è un anello ridotto, quindi $X$ è ridotto. Se $X$ non è irriducibile, allora ci sono due aperti non vuoti e disgiunti $U$ e $V$, poiché $X \ne \varnothing$. Per la condizione di fascio $\mathcal{O}_X(U \cup V) = \mathcal{O}_X(U) \times \mathcal{O}_X(V)$. Questo è un prodotto di due anelli non nulli, quindi non è un dominio, una contraddizione.

Viceversa, sia $X$ ridotto e irriducibile, e sia $U \ne \varnothing$ aperto. Allora $U$ ha un punto, e $\mathcal{O}_X(U) \ne 0$. Siano $f, g \in \mathcal{O}_X(U)$ con $fg = 0$. Allora $U_f \cap U_g = U_{fg} = \varnothing$ (@prop:lrs-invertible). Gli aperti $U_f$ e $U_g$ dello spazio irriducibile $X$ sono disgiunti, quindi uno di essi è vuoto, diciamo $U_f$. Su ogni aperto affine $W \subseteq U$ la funzione $f$ sta in tutti gli ideali primi di $\mathcal{O}_X(W)$. Quindi vi è nilpotente (@thm:prsp-nilradical), e poiché $X$ è ridotto essa è $0$. Quindi $f = 0$.

Lo spazio $\operatorname{Spec} A$ è irriducibile esattamente quando $A$ ha esattamente un primo minimale (@cor:prsp-minimal-components). Se $A$ è anche ridotto, l'intersezione di tutti i primi è $0$, quindi questo primo è $0$, e $A$ è un dominio. Viceversa, un dominio è ridotto con l'unico primo minimale $0$.
:::

::: lean prop:schm-integral
:::

::: figure fig:schm-integral {fig=g13-schm-integral width=0.95}
Quattro schemi su un campo $k$. La parabola è integra. I due assi $xy = 0$ sono ridotti e riducibili. La retta con $y^2 = 0$ è irriducibile e ha una funzione nilpotente. Lo schema $xy^2 = 0$ non è né ridotto né irriducibile: ha due componenti, e una di esse è spessa.
:::

## Il campo delle funzioni

Uno schema integro $X$ ha un punto generico $\eta$ con chiusura $X$ (@prop:schm-generic), e $\eta$ appartiene a ogni aperto non vuoto.

::: proposition prop:schm-function-field (Il campo delle funzioni) {lean="none: this library has not stated that the stalk is a field and the field of fractions of each affine open set"}
Sia $X$ uno schema integro con punto generico $\eta$. La spiga $K(X) = \mathcal{O}_{X,\eta}$ è un campo. Per ogni aperto affine non vuoto $U$ è il campo delle frazioni di $\mathcal{O}_X(U)$. Per ogni aperto non vuoto $U$ l'omomorfismo $\mathcal{O}_X(U) \to K(X)$ è iniettivo. Per gli aperti non vuoti $V \subseteq U$ la restrizione $\mathcal{O}_X(U) \to \mathcal{O}_X(V)$ è iniettiva.
:::

::: proof
Se $U$ è affine con dominio $A = \mathcal{O}_X(U)$, allora $\eta$ è il punto generico $(0)$ di $U$, e la spiga è $A_{(0)}$, il campo delle frazioni. Quindi $A \to K(X)$ è iniettivo. Sia $U$ aperto e sia $f \in \mathcal{O}_X(U)$ che va in $0$ in $K(X)$. Allora $f$ è $0$ su ogni aperto affine non vuoto contenuto in $U$, quindi $f = 0$. L'omomorfismo in $K(X)$ si fattorizza attraverso $\mathcal{O}_X(V)$, quindi la restrizione è iniettiva.
:::

Il campo $K(X)$ è il **campo delle funzioni di uno schema integro**. La proposizione dice che tutte le funzioni su tutti gli aperti di $X$ stanno in un unico campo, e la restrizione non cambia nulla se non il nome del dominio. Per lo schema di una varietà irriducibile su $k$ è il campo delle funzioni di G7, poiché entrambi sono il campo delle frazioni dell'anello di un pezzo affine.

::: example ex:schm-function-field (Il piano aritmetico)
Lo schema $\operatorname{Spec}\mathbb{Z}[t]$ è integro, e il suo campo delle funzioni è il campo delle frazioni $\mathbb{Q}(t)$. Il sottoschema aperto $U_0$ di $\mathbb{P}^1_{\mathbb{Z}}$ è questo schema, quindi $K(\mathbb{P}^1_{\mathbb{Z}}) = \mathbb{Q}(t)$ anch'esso. Il campo delle funzioni di $\operatorname{Spec}\mathbb{Z}$ è $\mathbb{Q}$. Un numero razionale è una funzione su una parte aperta di $\operatorname{Spec}\mathbb{Z}$: il numero $3/5$ è una funzione su $D(5)$.
:::

::: check chk:schm-local-properties
1. Quali condizioni del @lem:schm-communication non valgono per la proprietà «$A$ è un dominio»?
2. «$A$ ha al più $10$ ideali primi» è una proprietà per cui valgono entrambe le condizioni?
3. La retta con due origini è integro? Qual è il suo campo delle funzioni?
4. Stabilisci se $\operatorname{Spec}\mathbb{Z}/12$ e $\operatorname{Spec}\mathbb{Z}/8$ sono ridotti, irriducibili o integri.
:::
