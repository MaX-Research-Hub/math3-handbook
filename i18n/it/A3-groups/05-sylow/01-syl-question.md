---
title: La domanda
source: content/A3-groups/05-sylow/01-syl-question.md
source_hash: "d11599d7"
translator: agent
reviewed_by: ""
---

Il teorema di Lagrange dice che l'ordine di un sottogruppo divide l'ordine del gruppo. Il viceversa è falso. Il gruppo $A_4$ ha ordine 12, e 6 divide 12, ma $A_4$ non ha alcun sottogruppo di ordine 6 (@prop:cos-a4-no-six). Il teorema di Cauchy dà un viceversa parziale: per ogni primo $p$ che divide $|G|$ esiste un sottogruppo di ordine $p$ (@thm:act-cauchy). In questo capitolo mostriamo che il viceversa vale per ogni potenza di un primo, e in particolare per la più grande.

## Sottogruppi di Sylow

Sia $G$ un gruppo finito e $p$ un primo. Scriviamo
$$ |G| = p^k m \qquad \text{con } p \nmid m . $$ {#eq:syl-order}
Quindi $p^k$ è la più grande potenza di $p$ che divide $|G|$. Un sottogruppo di $G$ il cui ordine è una potenza di $p$ è un $p$-sottogruppo. Per il teorema di Lagrange il suo ordine è al più $p^k$.

::: definition def:syl-sylow-subgroup (Sottogruppo di Sylow)
Sia $|G| = p^k m$ con $p \nmid m$. Un **$p$-sottogruppo di Sylow** di $G$ è un sottogruppo di ordine $p^k$. Indichiamo con $\operatorname{Syl}_p(G)$ l'insieme dei $p$-sottogruppi di Sylow di $G$.
:::

::: definition def:syl-number (Il numero dei sottogruppi di Sylow)
Il **numero dei $p$-sottogruppi di Sylow** di $G$ è $n_p = |\operatorname{Syl}_p(G)|$. Quando il gruppo non è chiaro dal contesto, scriviamo $n_p(G)$.
:::

Se $p$ non divide $|G|$, allora $k = 0$, l'unico $p$-sottogruppo di Sylow è $\{e\}$ e $n_p = 1$. I primi interessanti sono quelli che dividono $|G|$. Ciascuno di essi dà un sottogruppo di Sylow, così $|G|$ viene scomposto nelle sue potenze di primi, con un sottogruppo per ogni pezzo (@fig:syl-order-bars).

::: figure fig:syl-order-bars {fig=a3-syl-order-bars width=0.9}
Gli ordini $60 = 4 \cdot 3 \cdot 5$ di $A_5$ e $24 = 8 \cdot 3$ di $S_4$, scomposti nelle loro potenze di primi. Sotto ogni pezzo c'è un sottogruppo di Sylow di quell'ordine. In $A_5$ sono $V_4$ e i sottogruppi generati da un 3-ciclo e da un 5-ciclo. In $S_4$ sono $D_4$ e il sottogruppo generato da un 3-ciclo.
:::

## Esempi

::: example ex:syl-examples (Sottogruppi di Sylow di gruppi piccoli)
1. $S_3$ ha ordine $6 = 2 \cdot 3$. I suoi 2-sottogruppi di Sylow sono $\{e, (1\ 2)\}$, $\{e, (1\ 3)\}$ e $\{e, (2\ 3)\}$, quindi $n_2 = 3$. Il suo unico 3-sottogruppo di Sylow è $A_3 = \{e, r, r^2\}$, quindi $n_3 = 1$.
2. $A_4$ ha ordine $12 = 4 \cdot 3$. I suoi elementi di ordine 2 sono i tre prodotti di due trasposizioni e, insieme a $e$, formano $V_4$. Un sottogruppo di ordine 4 contiene solo elementi di ordine 1, 2 o 4, quindi $V_4$ è l'unico 2-sottogruppo di Sylow, e $n_2 = 1$. Gli otto 3-cicli danno quattro sottogruppi di ordine 3, quindi $n_3 = 4$. Questi sono i sottogruppi della @fig:syl-opening.
3. $S_4$ ha ordine $24 = 8 \cdot 3$. I 3-sottogruppi di Sylow sono i quattro sottogruppi di ordine 3 di $A_4$, quindi $n_3 = 4$. Un 2-sottogruppo di Sylow ha ordine 8. Le simmetrie di un quadrato con vertici $1, 2, 3, 4$ formano un sottogruppo di questo tipo, una copia di $D_4$. La @sec:syl-conjugacy mostra che $n_2 = 3$.
4. Sia $n$ dispari. Il gruppo diedrale $D_n$ ha ordine $2n$, e i suoi 2-sottogruppi di Sylow hanno ordine 2. Ciascuna delle $n$ riflessioni ne dà uno, quindi $n_2 = n$. Per un primo dispari $p$ che divide $n$, un $p$-sottogruppo di Sylow è formato da rotazioni, poiché una riflessione ha ordine 2. Le rotazioni formano il gruppo ciclico $\langle r \rangle$ di ordine $n$, che ha esattamente un sottogruppo per ogni ordine che divide $n$ (@thm:cos-cyclic-subgroups). Quindi $n_p = 1$.
5. Il gruppo degli elementi invertibili $U(21)$ ha ordine $\varphi(21) = 12$. Il suo 2-sottogruppo di Sylow è $\{1, 8, 13, 20\}$, e ciascuno dei suoi elementi diversi da 1 ha quadrato uguale a 1 modulo 21. Il suo 3-sottogruppo di Sylow è $\{1, 4, 16\}$, generato da 4, poiché $4^3 = 64 \equiv 1 \pmod{21}$. In un gruppo abeliano ogni sottogruppo è normale, e vediamo nel @cor:syl-normal-iff-unique che questo implica $n_p = 1$ per ogni $p$.
:::

In ogni esempio, $n_p$ divide $m$ e lascia resto 1 nella divisione per $p$. Per $S_3$: $n_2 = 3$ divide 3 e $n_3 = 1$ divide 2. Per $A_4$: $n_3 = 4$ divide 4 e $4 \equiv 1 \pmod 3$. Per $D_n$ con $n$ dispari: $n_2 = n$ divide $n$ ed è dispari.

## I tre teoremi

Ecco ciò che dimostrano le due prossime sezioni. Sia $G$ un gruppo finito con $|G| = p^k m$ e $p \nmid m$.

1. Esistenza: $G$ ha un $p$-sottogruppo di Sylow (@thm:syl-first).
2. Coniugio: due $p$-sottogruppi di Sylow qualsiasi sono coniugati, e ogni $p$-sottogruppo è contenuto in un $p$-sottogruppo di Sylow (@thm:syl-second).
3. Numero: $n_p$ divide $m$, e $n_p \equiv 1 \pmod p$ (@thm:syl-third).

Il terzo teorema è una restrizione forte. Per un gruppo di ordine 12 ammette solo $n_2 \in \{1, 3\}$ e $n_3 \in \{1, 4\}$. Per un gruppo di ordine 15 ammette solo $n_3 = 1$ e $n_5 = 1$, e la @sec:syl-not-simple usa questo fatto per mostrare che un gruppo così è ciclico.

::: check chk:syl-question
1. Qual è l'ordine di un 2-sottogruppo di Sylow di un gruppo di ordine 40? Di un 5-sottogruppo di Sylow?
2. Trova i 3-sottogruppi di Sylow di $\mathbb{Z}/12$ e di $\mathbb{Z}/9$.
3. Trova $n_2$ e $n_5$ per $D_5$.
4. Quali valori di $n_3$ ammette il terzo teorema per un gruppo di ordine 12? Per un gruppo di ordine 15?
:::
