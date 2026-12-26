---
title: Ordini 2p e pq
source: content/A3-groups/12-small-groups/03-cls-pq.md
source_hash: "32ef0a6e"
translator: agent
reviewed_by: ""
---

Sia $G$ un gruppo di ordine 6. Per il teorema di Cauchy contiene un elemento $r$ di ordine 3 e un elemento $s$ di ordine 2. Il sottogruppo $\langle r \rangle$ ha indice 2, quindi è normale, e $s r s^{-1}$ è $r$ oppure $r^2$. Se $s r s^{-1} = r$, allora $r$ e $s$ commutano e $rs$ ha ordine 6, dunque $G$ è ciclico. Se $s r s^{-1} = r^2 = r^{-1}$, allora $r$ e $s$ soddisfano le relazioni di $D_3$, il gruppo delle simmetrie di un triangolo. Esistono quindi due gruppi di ordine 6. Questa sezione fa lo stesso per ogni ordine $2p$, e poi per ogni prodotto $pq$ di due primi.

## Ordini 2p

::: proposition prop:cls-2p (Gruppi di ordine 2p)
Sia $p$ un primo dispari. Ogni gruppo di ordine $2p$ è isomorfo esattamente a uno tra $\mathbb{Z}/2p$ e il gruppo diedrale $D_p$.
:::

::: proof
Sia $|G| = 2p$. Per il @thm:act-cauchy, $G$ contiene un elemento $r$ di ordine $p$ e un elemento $s$ di ordine 2. Sia $N = \langle r \rangle$. Ha indice 2, quindi è normale (@prop:hom-index-two), e $s \notin N$, poiché gli elementi di $N$ diversi da $e$ hanno ordine $p$. Quindi $G = N \cup N s$, e ogni elemento è $r^i$ oppure $r^i s$ con $0 \leq i < p$.

Poiché $N$ è normale, $s r s^{-1} = r^k$ per un certo $k$. Il coniugio per $s$ applicato due volte è il coniugio per $s^2 = e$, quindi $r = s^2 r s^{-2} = r^{k^2}$, e $p$ divide $k^2 - 1 = (k - 1)(k + 1)$. Poiché $p$ è primo, $k \equiv 1$ oppure $k \equiv -1 \pmod p$.

Se $k \equiv 1$, allora $s r = r s$, quindi $G$ è abeliano. L'elemento $rs$ soddisfa $(rs)^j = r^j s^j$, che è $e$ solo quando $p \mid j$ e $2 \mid j$. Quindi $rs$ ha ordine $2p$, e $G \cong \mathbb{Z}/2p$.

Se $k \equiv -1$, allora $s r s^{-1} = r^{-1}$, quindi $(sr)^2 = (s r s^{-1}) r = e$, usando $s^{-1} = s$. Quindi $r$ e $s$ soddisfano i relatori di $\langle r, s \mid r^p, s^2, (sr)^2 \rangle$, che è una presentazione di $D_p$ (@prop:pres-dihedral). Per il teorema di von Dyck (@thm:pres-dyck) esiste un omomorfismo da $D_p$ a $G$ che manda i generatori in $r$ e $s$. È suriettivo, poiché $r$ e $s$ generano $G$, ed entrambi i gruppi hanno $2p$ elementi, quindi è un isomorfismo.

I due gruppi non sono isomorfi, poiché $\mathbb{Z}/2p$ è abeliano e $D_p$ non lo è.
:::

La dimostrazione dà più del semplice elenco. Mostra che un gruppo di ordine $2p$ è determinato da un solo numero, il $k$ con $s r s^{-1} = r^k$, e che $k$ deve essere una radice quadrata di 1 modulo $p$. Le due radici quadrate $1$ e $-1$ danno i due gruppi. Fino all'ordine 15 questo copre $6 = 2 \cdot 3$, $10 = 2 \cdot 5$ e $14 = 2 \cdot 7$. I loro profili sono

| gruppo | profilo | gruppo | profilo |
| --- | --- | --- | --- |
| $\mathbb{Z}/6$ | $1{:}1 \ 2{:}1 \ 3{:}2 \ 6{:}2$ | $D_3$ | $1{:}1 \ 2{:}3 \ 3{:}2$ |
| $\mathbb{Z}/10$ | $1{:}1 \ 2{:}1 \ 5{:}4 \ 10{:}4$ | $D_5$ | $1{:}1 \ 2{:}5 \ 5{:}4$ |
| $\mathbb{Z}/14$ | $1{:}1 \ 2{:}1 \ 7{:}6 \ 14{:}6$ | $D_7$ | $1{:}1 \ 2{:}7 \ 7{:}6$ |

e $D_3 \cong S_3$, poiché $S_3$ è un gruppo di ordine 6 che non è abeliano.

## Ordini pq

Per due primi dispari la stessa idea funziona con i prodotti semidiretti. I Capitoli 5 e 7 hanno già preparato il lavoro.

::: theorem thm:cls-pq (Gruppi di ordine pq)
Siano $p < q$ primi.

1. Se $p \nmid q - 1$, ogni gruppo di ordine $pq$ è ciclico.
2. Se $p \mid q - 1$, esistono esattamente due gruppi di ordine $pq$ a meno di isomorfismo: $\mathbb{Z}/pq$, e $\mathbb{Z}/q \rtimes_\varphi \mathbb{Z}/p$ con $\varphi_1(x) = bx$, dove $b$ è un qualsiasi elemento di ordine $p$ in $U(q)$. Il secondo non è abeliano.
:::

::: proof
Il punto 1 è la @prop:syl-order-pq-cyclic, e il punto 2 è la @prop:sdp-order-pq.
:::

Il caso $p = 2$ è la @prop:cls-2p, poiché l'elemento di ordine 2 in $U(q)$ è $-1$. L'elemento $b$ nel punto 2 agisce su $\mathbb{Z}/q$ per moltiplicazione, e la @fig:cls-order-pq disegna questa azione per $q = 7$. La moltiplicazione per $2$ sposta i sei elementi $x \neq 0$ in due cicli di lunghezza 3, poiché $2^3 = 8 = 1$ in $U(7)$. Questa costruisce il gruppo di ordine 21. La moltiplicazione per $-1$ scambia $x$ e $-x$, una riflessione dei 7 punti, e costruisce $D_7$.

::: figure fig:cls-order-pq {fig=a3-cls-order-pq width=0.9}
Due automorfismi di $\mathbb{Z}/7$, disegnati sui suoi sette elementi. (a) $x \mapsto 2x$ ha ordine 3 in $U(7)$, con i cicli $(1\ 2\ 4)$ e $(3\ 6\ 5)$; dà $\mathbb{Z}/7 \rtimes \mathbb{Z}/3$, di ordine 21. (b) $x \mapsto -x$ ha ordine 2, con i cicli $(1\ 6)$, $(2\ 5)$ e $(3\ 4)$; dà $D_7$.
:::

Nell'intervallo di questo capitolo, l'unico ordine $pq$ con due primi dispari è $15 = 3 \cdot 5$. Qui $3 \nmid 4$, quindi ogni gruppo di ordine 15 è ciclico, con profilo $1{:}1 \ 3{:}2 \ 5{:}4 \ 15{:}8$. Il primo ordine dispari con un gruppo non abeliano è $21 = 3 \cdot 7$, poiché $3 \mid 6$.

::: check chk:cls-pq
1. Quali tra gli ordini 15, 21, 33, 35, 39 e 55 ammettono un gruppo non abeliano?
2. In $D_5$, sia $r$ una rotazione di ordine 5 e $s$ una riflessione. Trova il $k$ con $s r s^{-1} = r^k$.
3. Trova gli elementi di ordine 2 in $U(11)$ e quelli di ordine 5 in $U(11)$.
:::
