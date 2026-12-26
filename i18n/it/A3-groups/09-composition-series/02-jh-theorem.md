---
title: Il teorema di Jordan-Hölder
source: content/A3-groups/09-composition-series/02-jh-theorem.md
source_hash: "670190f0"
translator: agent
reviewed_by: ""
---

Il gruppo $\mathbb{Z}/60$ ha 12 serie di composizione. La @fig:jh-opening ne disegna due, con i fattori $\mathbb{Z}/2, \mathbb{Z}/2, \mathbb{Z}/3, \mathbb{Z}/5$ in un ordine e $\mathbb{Z}/5, \mathbb{Z}/3, \mathbb{Z}/2, \mathbb{Z}/2$ nell'altro. Le altre dieci serie danno gli stessi quattro fattori negli altri ordini. Il teorema di questa sezione afferma che l'elenco dei fattori è la stessa per ogni serie di composizione di ogni gruppo finito.

## Serie equivalenti

::: definition def:jh-equivalent-series (Serie equivalenti)
Due serie subnormali $G = G_0 \supseteq \dots \supseteq G_m = \{e\}$ e $G = H_0 \supseteq \dots \supseteq H_n = \{e\}$ di un gruppo $G$ sono **equivalenti** se $m = n$ ed esiste una biiezione $\sigma$ di $\{0, 1, \dots, n - 1\}$ tale che
$$ G_i / G_{i+1} \cong H_{\sigma(i)} / H_{\sigma(i)+1} \qquad \text{per } i = 0, 1, \dots, n - 1 . $$
:::

In parole, due serie sono equivalenti quando hanno gli stessi fattori, a meno dell'ordine e dell'isomorfismo, ciascuno contato tante volte quante compare. L'equivalenza tra serie è una relazione di equivalenza: si prende come $\sigma$ l'identità, poi $\sigma^{-1}$, poi la composizione di due biiezioni. Le tre serie di composizione di $\mathbb{Z}/12$ nella @fig:jh-z12-paths sono equivalenti tra loro.

## Il teorema

::: theorem thm:jh-jordan-holder (Teorema di Jordan-Hölder)
Due serie di composizione qualsiasi di un gruppo finito sono equivalenti.
:::

::: proof
Procediamo per induzione su $|G|$. Se $|G| = 1$, entrambe le serie hanno lunghezza 0. Sia $|G| > 1$ e siano
$$ G = G_0 \supseteq G_1 \supseteq \dots \supseteq G_m = \{e\}, \qquad G = H_0 \supseteq H_1 \supseteq \dots \supseteq H_n = \{e\} $$
due serie di composizione. Allora $m, n \geq 1$.

*Caso $G_1 = H_1$.* Le due code $G_1 \supseteq \dots \supseteq G_m$ e $H_1 \supseteq \dots \supseteq H_n$ sono serie di composizione di $G_1$, e $|G_1| < |G|$. Per l'ipotesi induttiva sono equivalenti, quindi $m = n$. Aggiungendo il fattore comune $G/G_1$ a entrambe si ottiene l'equivalenza delle due serie di $G$.

*Caso $G_1 \neq H_1$.* Sia $G_1$ sia $H_1$ sono normali in $G$, quindi $G_1 H_1$ è un sottogruppo normale di $G$ che contiene $G_1$. Se $G_1 H_1 = G_1$, allora $H_1 \subseteq G_1 \subsetneq G$, e la massimalità di $H_1$ (@lem:jh-maximal-simple) dà $H_1 = G_1$, che è falso. Quindi $G_1 \subsetneq G_1 H_1$, e la massimalità di $G_1$ dà $G_1 H_1 = G$. Poniamo $K = G_1 \cap H_1$, un sottogruppo normale di $G$. Il secondo teorema di isomorfismo (@thm:hom-second-isomorphism) dà
$$ G/G_1 = G_1 H_1 / G_1 \cong H_1 / K, \qquad G/H_1 = H_1 G_1 / H_1 \cong G_1 / K . $$ {#eq:jh-diamond}
Quindi $G_1/K$ e $H_1/K$ sono semplici. Per la @prop:jh-existence, $K$ ammette una serie di composizione $K = K_0 \supseteq \dots \supseteq K_r = \{e\}$. Allora
$$ G_1 \supseteq K_0 \supseteq K_1 \supseteq \dots \supseteq K_r $$
è una serie di composizione di $G_1$ di lunghezza $r + 1$. Per l'ipotesi induttiva è equivalente a $G_1 \supseteq G_2 \supseteq \dots \supseteq G_m$, quindi $m - 1 = r + 1$. Allo stesso modo $n - 1 = r + 1$, e $H_1 \supseteq K_0 \supseteq \dots \supseteq K_r$ è equivalente a $H_1 \supseteq H_2 \supseteq \dots \supseteq H_n$. Quindi le quattro serie seguenti di $G$ sono equivalenti, ciascuna alla successiva:

1. $G \supseteq G_1 \supseteq G_2 \supseteq \dots \supseteq G_m$;
2. $G \supseteq G_1 \supseteq K_0 \supseteq \dots \supseteq K_r$, per l'ipotesi induttiva su $G_1$;
3. $G \supseteq H_1 \supseteq K_0 \supseteq \dots \supseteq K_r$, poiché per l'@eq:jh-diamond i primi due fattori $G/G_1$ e $G_1/K$ della serie 2 sono isomorfi al secondo e al primo fattore $H_1/K$ e $G/H_1$ della serie 3;
4. $G \supseteq H_1 \supseteq H_2 \supseteq \dots \supseteq H_n$, per l'ipotesi induttiva su $H_1$.

Quindi la prima serie è equivalente all'ultima.
:::

La @fig:jh-proof-diamond mostra il passo della dimostrazione. Per $G = \mathbb{Z}/6$, $G_1 = \langle 2 \rangle$ e $H_1 = \langle 3 \rangle$, il rombo ha $K = \{0\}$, e i fattori sono $G/G_1 \cong H_1 \cong \mathbb{Z}/2$ e $G/H_1 \cong G_1 \cong \mathbb{Z}/3$.

::: figure fig:jh-proof-diamond {fig=a3-jh-proof-diamond width=0.6}
Il passo della dimostrazione. I sottogruppi normali massimali $G_1$ e $H_1$ si incontrano in $K$. I lati opposti del rombo portano fattori isomorfi, dello stesso colore: $G/G_1 \cong H_1/K$ e $G/H_1 \cong G_1/K$. Le linee tratteggiate rappresentano il resto delle tre serie di composizione, fino a $\{e\}$.
:::

Per il @thm:jh-jordan-holder, la lunghezza di una serie di composizione di un gruppo finito $G$ e il suo elenco di fattori, con le loro molteplicità, dipendono solo da $G$. Li chiamiamo lunghezza di composizione e fattori di composizione di $G$. La @sec:jh-refinement dimostra di nuovo il teorema per ogni gruppo che ammette una serie di composizione, finito o no.

::: example ex:jh-z60 (Le serie di composizione di $\mathbb{Z}/60$)
I sottogruppi di $\mathbb{Z}/60$ sono i $\langle 60/d \rangle$ di ordine $d$, uno per ogni divisore $d$ di 60. Una serie di composizione parte dall'ordine 60 e divide l'ordine per un primo a ogni passo, fino a raggiungere 1. Quindi si divide per 2, 2, 3 e 5 in qualche ordine, e ogni ordine dà una serie. Ci sono $4!/2! = 12$ ordini dell'elenco $2, 2, 3, 5$, e quindi 12 serie di composizione, tutte con i fattori $\mathbb{Z}/2, \mathbb{Z}/2, \mathbb{Z}/3, \mathbb{Z}/5$.
:::

## Di nuovo la scomposizione unica

Gli interi forniscono il primo esempio del teorema. F1 dimostra che ogni intero $n \geq 2$ è prodotto di primi in un modo solo, a meno dell'ordine (@thm:fundamental-theorem-arithmetic). L'unicità segue anche dal @thm:jh-jordan-holder.

::: corollary cor:jh-fta (Scomposizione unica in primi)
Se $n = p_1 p_2 \cdots p_k = q_1 q_2 \cdots q_l$ con primi $p_i$ e $q_j$, allora $k = l$, e i $q_j$ sono i $p_i$ in qualche ordine.
:::

::: proof
In $\mathbb{Z}/n$ il sottogruppo $\langle d \rangle$ per un divisore $d$ di $n$ ha ordine $n/d$. Quindi nella catena
$$ \mathbb{Z}/n \supseteq \langle p_1 \rangle \supseteq \langle p_1 p_2 \rangle \supseteq \dots \supseteq \langle p_1 \cdots p_k \rangle = \{0\} $$
il fattore $\langle p_1 \cdots p_{i-1} \rangle / \langle p_1 \cdots p_i \rangle$ ha ordine $p_i$. Un gruppo di ordine primo è ciclico e semplice, quindi la catena è una serie di composizione con i fattori $\mathbb{Z}/p_1, \dots, \mathbb{Z}/p_k$. I $q_j$ danno una seconda serie di composizione, con i fattori $\mathbb{Z}/q_1, \dots, \mathbb{Z}/q_l$. Per il @thm:jh-jordan-holder, $k = l$ e i due elenchi coincidono a meno dell'ordine e dell'isomorfismo. Poiché $\mathbb{Z}/p \cong \mathbb{Z}/q$ implica $p = q$, gli elenchi dei primi coincidono a meno dell'ordine.
:::

::: check chk:jh-theorem
1. Elenca i fattori di composizione di $\mathbb{Z}/36$ e conta le sue serie di composizione.
2. Un gruppo finito $G$ ha una serie di composizione con i fattori $\mathbb{Z}/2$, $\mathbb{Z}/3$, $\mathbb{Z}/2$. Trova $|G|$. $G$ può avere una serie di composizione di lunghezza 2?
3. Dimostra che un gruppo finito è semplice esattamente quando la sua lunghezza di composizione è 1.
:::
