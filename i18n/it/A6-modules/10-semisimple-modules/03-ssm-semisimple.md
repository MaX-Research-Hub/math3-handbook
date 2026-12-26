---
title: Moduli semisemplici
source: content/A6-modules/10-semisimple-modules/03-ssm-semisimple.md
source_hash: "b356332e"
translator: agent
reviewed_by: ""
---

## Tre forme di una proprietà

Uno spazio vettoriale è la somma diretta delle rette di una base. Ogni sottospazio ha un complemento, e ogni spazio è una somma di rette. Su un anello qualsiasi, i moduli con queste proprietà sono quelli semisemplici.

::: definition def:ssm-semisimple-module (Modulo semisemplice)
Un $R$-modulo sinistro $M$ è un **modulo semisemplice** quando è una somma di sottomoduli semplici: esiste una famiglia $(S_i)_{i \in I}$ di sottomoduli semplici con $M = \sum_{i \in I} S_i$.
:::

::: lean def:ssm-semisimple-module
:::

La famiglia può essere vuota, quindi $M = 0$ è semisemplice. La somma può non essere diretta. Il gruppo $\mathbb{Z}/2 \oplus \mathbb{Z}/2$ è la somma dei suoi tre sottogruppi di ordine $2$, e la somma di due qualsiasi di essi è già diretta e uguale all'intero gruppo.

La dimostrazione del teorema principale si basa su un lemma. Una somma $N + \sum_{j \in J} S_j$ è diretta quando ogni elemento ha un'unica espressione come $n + \sum_j s_j$, con solo un numero finito di $s_j \neq 0$. Equivalentemente, $0 = n + \sum_j s_j$ solo per $n = 0$ e tutti $s_j = 0$.

::: lemma lem:ssm-complement (Un complemento fatto di addendi) {lean="none: this library has a complement, but not one that is a sum of members of the family"}
Sia $M = \sum_{i \in I} S_i$ con sottomoduli semplici $S_i$, e sia $N$ un sottomodulo di $M$. Allora esiste un sottoinsieme $J \subseteq I$ tale che
$$ M = N \oplus \bigoplus_{j \in J} S_j . $$ {#eq:ssm-complement}
:::

::: proof
Sia $P$ l'insieme dei sottoinsiemi $J \subseteq I$ per i quali la somma $N + \sum_{j \in J} S_j$ è diretta, ordinato per inclusione. Contiene $\varnothing$. Sia $\mathcal{C}$ una catena in $P$ e $U$ la sua unione. Una relazione $0 = n + s_{j_1} + \dots + s_{j_r}$ con $j_1, \dots, j_r \in U$ coinvolge un numero finito di indici. Tutti appartengono a un elemento della catena, dove la somma è diretta, quindi tutti i termini sono $0$. Dunque $U \in P$, ed è una limitazione superiore di $\mathcal{C}$. Per il lemma di Zorn (@thm:fld-zorn), $P$ ha un elemento massimale $J$.

Sia $Q = N \oplus \bigoplus_{j \in J} S_j$. Per $i \in I$, $S_i \cap Q$ è un sottomodulo del modulo semplice $S_i$, quindi è $0$ oppure $S_i$. Se è $0$, allora $i \notin J$, e la somma di $N$, degli $S_j$ con $j \in J$, e di $S_i$ è diretta. Infatti, da $0 = q + s_i$ con $q \in Q$ si ottiene $s_i = -q \in Q \cap S_i = 0$, quindi $q = 0$, e allora tutti i termini sono $0$ perché la somma $Q$ è diretta. Dunque $J \cup \{i\} \in P$, il che contraddice la scelta di $J$. Quindi $S_i \subseteq Q$ per ogni $i$, e $Q = M$.
:::

La @fig:ssm-complement mostra la dimostrazione nel piano $k^2$, un modulo semisemplice sul campo $k$ con le rette come sottomoduli semplici.

::: figure fig:ssm-complement {fig=a6-ssm-complement width=0.95}
La dimostrazione del @lem:ssm-complement in $M = k^2 = S_1 + S_2 + S_3$, con $N$ una retta. A sinistra: $N$ e le tre rette $S_i$. Al centro: $N \cap S_1 = 0$, quindi $S_1$ si aggiunge e $N \oplus S_1$ è tutto il piano. A destra: $S_2$ e $S_3$ sono già contenuti in $N \oplus S_1$, quindi $J = \{1\}$ è massimale e $S_1$ è un complemento di $N$.
:::

::: theorem thm:ssm-equivalent (Tre forme della semisemplicità)
Per un $R$-modulo sinistro $M$ le seguenti proprietà sono equivalenti.

1. $M$ è una somma di sottomoduli semplici.
2. $M$ è una somma diretta di sottomoduli semplici.
3. Ogni sottomodulo $N$ di $M$ ha un complemento: un sottomodulo $N'$ con $M = N \oplus N'$.
:::

::: proof
1 implica 2. Usiamo il @lem:ssm-complement con $N = 0$.

2 implica 1. Una somma diretta è una somma.

1 implica 3. Per il @lem:ssm-complement, $N' = \bigoplus_{j \in J} S_j$ è un complemento.

3 implica 1. Prima, la proprietà 3 passa a ogni sottomodulo $L$ di $M$. Sia $K \subseteq L$ un sottomodulo, e $M = K \oplus C$. Ogni $x \in L$ è $x = a + c$ con $a \in K$, $c \in C$, e $c = x - a \in L$. Dunque $L = K \oplus (L \cap C)$.

Secondo, se $L \neq 0$ soddisfa la proprietà 3, allora $L$ ha un sottomodulo semplice. Sia $x \in L$ non nullo. Per il @cor:ssm-simple-quotient, $Rx$ ha un sottomodulo $K$ con $Rx/K$ semplice. Per il primo passo, $Rx = K \oplus K'$, e $K' \cong Rx/K$ è un sottomodulo semplice di $L$.

Ora sia $N$ la somma di tutti i sottomoduli semplici di $M$, e $M = N \oplus N'$. Se $N' \neq 0$, ha un sottomodulo semplice per il secondo passo. Questo sottomodulo sta in $N$ e in $N'$, che si intersecano in $0$. È impossibile, quindi $N' = 0$ e $M = N$.
:::

::: lean thm:ssm-equivalent
:::

Per uno spazio vettoriale $V$ su un anello a divisione $D$, le rette $Dv$ sono semplici e $V$ è la loro somma. Quindi il teorema dà una base di $V$: un vettore non nullo in ogni retta di una somma diretta. Con $N$ il sottospazio generato da una famiglia indipendente, il @lem:ssm-complement estende la famiglia a una base. Questo è il ragionamento del @thm:fld-basis-exists, ora su un anello a divisione.

## Esempi e stabilità

Il gruppo $\mathbb{Z}/6 = \mathbb{Z}/2 \oplus \mathbb{Z}/3$ è semisemplice. Il gruppo $\mathbb{Z}/4$ non lo è: il suo unico sottomodulo semplice è $2\mathbb{Z}/4$ (@fig:ssm-simple), quindi la somma dei suoi sottomoduli semplici non è tutto $\mathbb{Z}/4$. Nella terza forma, il sottomodulo $2\mathbb{Z}/4$ non ha un complemento. Il gruppo $\mathbb{Z}$ non è semisemplice, poiché non ha affatto sottomoduli semplici (@pit:ssm-no-simple-quotient).

::: example ex:ssm-infinite-sum (Una somma e un prodotto su tutti i primi)
Sia $M = \bigoplus_p \mathbb{Z}/p$, su tutti i primi $p$, e $P = \prod_p \mathbb{Z}/p$. La somma $M$ è semisemplice per definizione, e non è finitamente generata. Il prodotto $P$ contiene $M$ come insieme delle successioni con un numero finito di termini non nulli. L'elemento $u = (1, 1, 1, \dots)$ di $P$ ha ordine infinito, poiché $nu$ non è $0$ nella componente di un primo $p > n$. Quindi $\mathbb{Z}u \cong \mathbb{Z}$ sta in $P$. Un sottomodulo di un modulo semisemplice è semisemplice (@prop:ssm-sub-quotient, più avanti), e $\mathbb{Z}$ non lo è, quindi $P$ non è semisemplice. Qui i sottomoduli semplici di $P$ sono i $\mathbb{Z}/p$ nelle loro componenti, e la loro somma è $M$, non $P$.
:::

::: proposition prop:ssm-sub-quotient (Sottomoduli, quozienti e somme)
I sottomoduli, i quozienti e le somme dirette di moduli semisemplici sono semisemplici.
:::

::: proof
Sia $M = \sum_i S_i$ semisemplice e $f : M \to M'$ un omomorfismo suriettivo. Allora $M' = \sum_i f(S_i)$. Il nucleo di $f$ su $S_i$ è $0$ oppure $S_i$, quindi $f(S_i)$ è semplice o $0$. Dunque $M'$ è una somma di sottomoduli semplici. Questo copre i quozienti. Un sottomodulo $N$ ha un complemento $N'$ per il @thm:ssm-equivalent, e $N \cong M/N'$ è un quoziente. Una somma diretta di somme di sottomoduli semplici è una somma di sottomoduli semplici.
:::

::: lean prop:ssm-sub-quotient
:::

::: check chk:ssm-semisimple
1. $\mathbb{Z}/30$ è semisemplice? E $\mathbb{Z}/12$?
2. Trova due complementi diversi di $\mathbb{Z}/2 \oplus 0$ in $\mathbb{Z}/2 \oplus \mathbb{Z}/2$.
3. $\mathbb{Q}$ è un $\mathbb{Z}$-modulo semisemplice?
:::
