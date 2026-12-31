---
title: Proprietà dei morfismi
source: content/G13-schemes/05-properties-of-morphisms/02-mph-permanence.md
source_hash: "84f61445"
translator: agent
reviewed_by: ""
---

## Tre domande su una proprietà

Sia $f : X \to S$ un morfismo. Per un aperto $V \subseteq S$ scriviamo $f^{-1}(V) \to V$ per la restrizione di $f$. È il cambio di base di $f$ a $V$ (@lem:fpr-open). Sia $\mathbf{P}$ una proprietà dei morfismi. Poni tre domande.

1. È $\mathbf{P}$ *locale sul codominio*? Questo significa: per ogni ricoprimento aperto $S = \bigcup_i V_i$, il morfismo $f$ ha $\mathbf{P}$ esattamente quando tutti i morfismi $f^{-1}(V_i) \to V_i$ hanno $\mathbf{P}$.
2. È $\mathbf{P}$ *preservata dalla composizione*? Se $f : X \to Y$ e $g : Y \to S$ hanno $\mathbf{P}$, allora anche $g \circ f$ deve avere $\mathbf{P}$.
3. È $\mathbf{P}$ preservata dal cambio di base, come nella @sec:fpr-base-change?

La @fig:mph-permanence mostra le ultime due domande.

::: figure fig:mph-permanence {fig=g13-mph-permanence width=0.95}
Le domande 2 e 3 come diagrammi. A sinistra: due morfismi con la proprietà $\mathbf{P}$, e la loro composizione. A destra: un morfismo con la proprietà $\mathbf{P}$, e il suo cambio di base a $S'$. Le frecce tratteggiate sono quelle che devono avere $\mathbf{P}$ anch'esse.
:::

La proprietà «suriettivo» ha risposta sì a tutte e tre le domande (@exr:fpr-surjective per la terza). La proprietà «iniettivo» è locale sul codominio e preservata dalla composizione, ma non è preservata dal cambio di base (@exr:fpr-universally-injective).

Se una proprietà è preservata dalla composizione e dal cambio di base, allora è preservata dai prodotti: se $X \to X'$ e $Y \to Y'$ hanno la proprietà, la ha anche $X \times_S Y \to X' \times_S Y'$ (@exr:fpr-pasting).

## Da un ricoprimento affine a tutti gli aperti affini

Molte proprietà di $f : X \to Y$ sono condizioni sugli insiemi $f^{-1}(V)$ per tutti gli aperti affini $V$ di $Y$. Vogliamo verificarle su un solo ricoprimento affine. Per gli anelli questo è il @lem:schm-communication. Lo stesso ragionamento funziona per una condizione sugli aperti.

::: lemma lem:mph-communication (Comunicazione sul codominio) {lean="none: the proof is long and is left to a later pass"}
Sia $Y$ uno schema e $\mathbf{Q}$ una condizione sugli aperti affini di $Y$ con due proprietà.

1. *Giù.* Se $V$ soddisfa $\mathbf{Q}$, allora $V_a$ soddisfa $\mathbf{Q}$ per ogni $a \in \mathcal{O}_Y(V)$.
2. *Su.* Siano $a_1, \dots, a_n$ elementi che generano l'ideale $\mathcal{O}_Y(V)$. Se tutti gli $V_{a_i}$ soddisfano $\mathbf{Q}$, allora $V$ soddisfa $\mathbf{Q}$.

Se $Y$ ammette un ricoprimento con aperti affini $V_i$ che soddisfano $\mathbf{Q}$, allora ogni aperto affine di $Y$ soddisfa $\mathbf{Q}$.
:::

::: proof
Sia $V$ affine e $y \in V$. Scegli $i$ tale che $y \in V_i$. Per la parte 3 della @prop:schm-basis esiste un intorno aperto $W$ di $y$ che è un aperto principale sia di $V$ sia di $V_i$. Per *Giù* applicato a $V_i$, l'insieme $W$ soddisfa $\mathbf{Q}$. Quindi $V$ è ricoperto dagli aperti principali $V_a$ che soddisfano $\mathbf{Q}$. Un numero finito di essi ricopre $V$, e allora le loro funzioni $a$ generano l'ideale $\mathcal{O}_Y(V)$. Ora usa *Su*.
:::

## Morfismi quasicompatti e quasiseparati

::: definition def:mph-quasi-compact (Morfismo quasicompatto)
Un morfismo $f : X \to Y$ è un **morfismo quasicompatto** se $f^{-1}(V)$ è quasicompatto per ogni aperto affine $V$ di $Y$. È un *morfismo quasiseparato* se ogni $f^{-1}(V)$ è uno schema quasiseparato (@def:schm-qcqs).
:::

::: lean def:mph-quasi-compact
:::

Questa è la condizione di cui ha bisogno la @prop:fpr-image. Se $X$ è uno schema noetheriano, allora ogni sottoinsieme di $X$ è quasicompatto, quindi ogni morfismo da $X$ è quasicompatto e quasiseparato. Le condizioni possono non valere solo fuori dal mondo noetheriano o per unioni infinite.

::: example ex:mph-quasi-compact (Due morfismi che non sono quasicompatti)
1. Sia $X$ l'unione disgiunta di infinite copie di $\operatorname{Spec} k$. Allora $X \to \operatorname{Spec} k$ non è quasicompatto. È quasiseparato, perché un sottoinsieme aperto quasicompatto di $X$ è finito.
2. Sia $Y = \operatorname{Spec} k[x_1, x_2, \dots]$ con infinite variabili, e sia $U$ l'aperto dei punti in cui qualche $x_i$ non è zero. L'inclusione $U \to Y$ non è un morfismo quasicompatto. La controimmagine di $Y$ è $U$, e nessun numero finito degli insiemi $D(x_i)$ ricopre $U$: il punto con $x_{n + 1} = 1$ e tutte le altre coordinate uguali a $0$ non appartiene a $D(x_1) \cup \dots \cup D(x_n)$.
:::

## Morfismi affini

::: definition def:mph-affine (Morfismo affine)
Un morfismo $f : X \to Y$ è un **morfismo affine** se $f^{-1}(V)$ è affine per ogni aperto affine $V$ di $Y$.
:::

::: lean def:mph-affine
:::

Ogni morfismo $\operatorname{Spec} B \to \operatorname{Spec} A$ è affine, perché la controimmagine di un aperto affine $V$ è lo schema affine $\operatorname{Spec} B \times_{\operatorname{Spec} A} V$ (@lem:fpr-affine). Le immersioni chiuse sono affini per il @cor:fpr-closed-pieces. La proiezione $\mathbb{A}^n_S \to S$ è affine.

L'inclusione del piano privato dell'origine nel piano non è affine. La controimmagine dell'intero piano è il piano privato dell'origine, e non è affine (@prop:aff-punctured).

::: theorem thm:mph-affine-local (Un ricoprimento affine basta) {lean="none: the proof is long and is left to a later pass"}
Sia $f : X \to Y$ un morfismo e $Y = \bigcup_i V_i$ un ricoprimento con aperti affini.

1. Se tutti gli $f^{-1}(V_i)$ sono quasicompatti, allora $f$ è quasicompatto. Se tutti gli $f^{-1}(V_i)$ sono quasiseparati, allora $f$ è quasiseparato.
2. Se tutti gli $f^{-1}(V_i)$ sono affini, allora $f$ è affine.
:::

::: proof
Verifichiamo le due condizioni del @lem:mph-communication. Sia $V = \operatorname{Spec} A$ un aperto affine di $Y$, sia $W = f^{-1}(V)$, e per $a \in A$ sia $a' = f^\flat(a) \in \Gamma(W, \mathcal{O}_X)$. Allora $f^{-1}(V_a) = W_{a'}$ per l'@eq:aff-preimage. Se $U$ è un aperto affine di $W$, allora $U \cap W_{a'}$ è un aperto principale di $U$. Quindi è affine e in particolare quasicompatto.

*Quasicompatto.* Se $W$ è un'unione finita di aperti affini $U_j$, allora $W_{a'}$ è l'unione finita degli insiemi affini $U_j \cap W_{a'}$. Questo è *Giù*. Se $V$ è l'unione di $V_{a_1}, \dots, V_{a_n}$, allora $W$ è l'unione finita degli insiemi $W_{a_i'}$. Questo è *Su*.

*Quasiseparato.* Un sottospazio aperto di uno schema quasiseparato è quasiseparato. Questo è *Giù*. Per *Su*, sia $W$ l'unione degli insiemi quasiseparati $W_i = W_{a_i'}$, per $i = 1, \dots, n$. Siano $U$ e $U'$ aperti quasicompatti di $W$. Ciascuno è un'unione finita di aperti affini, quindi possiamo supporre $U$ e $U'$ affini. Allora $U \cap W_i$ e $U' \cap W_i$ sono aperti quasicompatti di $W_i$, quindi $U \cap U' \cap W_i$ è quasicompatto. L'insieme $U \cap U'$ è l'unione di questi $n$ insiemi.

*Affine.* Se $W = \operatorname{Spec} B$, allora $W_{a'} = \operatorname{Spec} B_{a'}$. Questo è *Giù*. Per *Su*, siano $a_1, \dots, a_n$ elementi che generano l'ideale $A$, e supponi che tutti i $W_{a_i'}$ siano affini. Da $1 = \sum_i c_i a_i$ in $A$ si ricava $1 = \sum_i c_i' a_i'$ in $\Gamma(W, \mathcal{O}_X)$. Quindi le funzioni $a_i'$ generano l'ideale $\Gamma(W, \mathcal{O}_X)$, e gli insiemi $W_{a_i'}$ sono affini. Per il @thm:schm-affine-criterion lo schema $W$ è affine.
:::

Quindi tutte e tre le proprietà sono locali sul codominio. Per vederlo, sia $Y = \bigcup_i V_i$ un ricoprimento aperto qualsiasi per cui tutti i morfismi $f^{-1}(V_i) \to V_i$ abbiano la proprietà. Gli aperti affini contenuti in qualche $V_i$ ricoprono $Y$, e il teorema si applica.

::: proposition prop:mph-permanence (Composizione e cambio di base)
Le proprietà quasicompatto, quasiseparato e affine sono preservate dalla composizione e dal cambio di base.
:::

::: proof
*Composizione.* Siano $f : X \to Y$ e $g : Y \to S$ morfismi, e sia $V \subseteq S$ un aperto affine. Se $f$ e $g$ sono affini, allora $g^{-1}(V)$ è affine, e lo è anche $f^{-1}(g^{-1}(V))$. Se $f$ e $g$ sono quasicompatti, allora $g^{-1}(V)$ è un'unione finita di aperti affini $V_j$. Quindi $f^{-1}(g^{-1}(V))$ è l'unione finita degli insiemi quasicompatti $f^{-1}(V_j)$. Per i morfismi quasiseparati, la parte 2 dell'@exr:mph-quasi-compact-base-change tratta la composizione e il cambio di base.

*Cambio di base.* Sia $X \to S$ un morfismo con la proprietà e sia $S' \to S$ un morfismo. Ricopri $S'$ con aperti affini $T_i$ le cui immagini sono contenute in aperti affini $V_i$ di $S$. La controimmagine di $T_i$ in $X_{S'}$ è $X_i \times_{V_i} T_i$, dove $X_i$ è la controimmagine di $V_i$ in $X$. Per il @thm:mph-affine-local basta esaminare un solo $i$. Sia quindi $S = \operatorname{Spec} A$ e $S' = \operatorname{Spec} A'$. Se $X = \operatorname{Spec} B$, allora $X_{S'} = \operatorname{Spec}(B \otimes_A A')$ è affine. Il caso quasicompatto è la parte 1 dell'@exr:mph-quasi-compact-base-change.
:::

::: lean prop:mph-permanence
:::

::: check chk:mph-permanence
1. Dimostra che «iniettivo» è preservato dalla composizione ed è locale sul codominio. E «le fibre sono insiemi finiti» è preservato dalla composizione?
2. La proiezione $\mathbb{P}^1_{\mathbb{Z}} \to \operatorname{Spec}\mathbb{Z}$ è un morfismo affine? È quasicompatto?
3. Sia $f : X \to Y$ un morfismo affine. Dimostra che $X$ è quasicompatto se $Y$ lo è.
4. La retta con due origini ha un morfismo nella retta che è l'identità su entrambi i pezzi. Questo morfismo è affine? Usa il @thm:mph-affine-local.
:::
