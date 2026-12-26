---
title: Commutatori e abelianizzazione
source: content/A3-groups/03-homomorphisms-quotients/07-hom-abelianization.md
source_hash: "a24db99e"
translator: agent
reviewed_by: ""
---

$S_3$ non è abeliano, ma il suo quoziente $S_3/A_3$ lo è. $D_4$ non è abeliano, ma $D_4/Z$ è il gruppo di Klein a quattro elementi. Dividendo per un sottogruppo normale abbastanza grande, qualsiasi gruppo diventa abeliano. Questa sezione trova il più piccolo sottogruppo normale che lo rende abeliano.

## Commutatori

::: definition def:hom-commutator-subgroup (Commutatore e sottogruppo dei commutatori)
Il **commutatore** di due elementi $a$ e $b$ di un gruppo $G$ è $[a, b] = aba^{-1}b^{-1}$. Il **sottogruppo dei commutatori** $G'$ di $G$ è il sottogruppo generato da tutti i commutatori. Il quoziente $G/G'$ è l'**abelianizzazione** di $G$.
:::

Il commutatore misura quanto $a$ e $b$ sono lontani dal commutare: $ab = [a, b]\,ba$, quindi $ab = ba$ esattamente quando $[a, b] = e$. Un gruppo è abeliano esattamente quando $G' = \{e\}$. L'inverso di un commutatore è un commutatore, $[a, b]^{-1} = [b, a]$, ma un prodotto di due commutatori non è necessariamente un commutatore. Per questo $G'$ è definito come sottogruppo generato.

::: example ex:hom-commutators (Sottogruppi dei commutatori)
1. In $S_3$, $[(1\ 2), (1\ 3)] = (1\ 2)(1\ 3)(1\ 2)(1\ 3) = (1\ 3\ 2)(1\ 3\ 2) = (1\ 2\ 3)$. Quindi $S_3'$ contiene $A_3$. Ogni commutatore è pari, poiché $\operatorname{sgn}[a, b] = \operatorname{sgn} a \operatorname{sgn} b \operatorname{sgn} a \operatorname{sgn} b = 1$. Quindi $S_3' = A_3$.
2. In $D_n$, $[r, s] = rsr^{-1}s^{-1} = r^2 s s^{-1} = r^2$, per il calcolo $rsr^{-1} = r^2 s$ della @sec:hom-automorphisms. Quindi $D_n'$ contiene $\langle r^2 \rangle$. L'@exr:hom-commutator-dn mostra che $D_n' = \langle r^2 \rangle$. In $D_4$ è $\{e, r^2\}$.
3. In $Q_8$, $[i, j] = iji^{-1}j^{-1} = ij(-i)(-j) = ijij = k^2 = -1$, quindi $Q_8' = \{1, -1\}$.
:::

::: proposition prop:hom-abelianization (Il quoziente abeliano più grande)
Sia $G$ un gruppo. Allora:

1. $G'$ è un sottogruppo normale di $G$ e $G/G'$ è abeliano;
2. per un sottogruppo normale $N$, il quoziente $G/N$ è abeliano esattamente quando $G' \subseteq N$;
3. ogni omomorfismo $\varphi$ da $G$ a un gruppo abeliano $A$ è della forma $\bar\varphi \circ \pi$ per un unico omomorfismo $\bar\varphi : G/G' \to A$.
:::

::: proof
1. Un coniugato di un commutatore è un commutatore, $g[a, b]g^{-1} = [gag^{-1}, gbg^{-1}]$, poiché $c_g$ è un omomorfismo. Quindi $c_g$ manda un insieme di generatori di $G'$ in $G'$, e quindi manda $G'$ in $G'$, e $G'$ è normale per la @prop:hom-normal-test. Che $G/G'$ sia abeliano è il caso $N = G'$ del punto 2.
2. In $G/N$, $(aN)(bN) = (bN)(aN)$ esattamente quando $abN = baN$, cioè quando $[a, b] = ab(ba)^{-1} \in N$. Quindi $G/N$ è abeliano esattamente quando $N$ contiene ogni commutatore, cioè quando $N \supseteq G'$.
3. $\varphi([a, b]) = \varphi(a)\varphi(b)\varphi(a)^{-1}\varphi(b)^{-1} = e$, poiché $A$ è abeliano. Quindi $G' \subseteq \ker \varphi$, e la @prop:hom-universal fornisce $\bar\varphi$.
:::

Quindi $G/G'$ è il quoziente abeliano più grande di $G$: ogni altro quoziente abeliano $G/N$ è un quoziente di questo, per il terzo teorema di isomorfismo. Nella parte 3, ogni applicazione da $G$ a un gruppo abeliano si fattorizza attraverso $G/G'$.

## Centri e commutatori a confronto

Il pacchetto `quotient` calcola il centro e il sottogruppo dei commutatori a partire da una tabella. I suoi test verificano gli ordini seguenti.

| Gruppo | Ordine | $\lvert Z(G) \rvert$ | $\lvert G' \rvert$ | $G/G'$ |
| --- | --- | --- | --- | --- |
| $S_3$ | 6 | 1 | 3 | ordine 2 |
| $D_4$ | 8 | 2 | 2 | gruppo di Klein a quattro elementi |
| $Q_8$ | 8 | 2 | 2 | gruppo di Klein a quattro elementi |
| $D_5$ | 10 | 1 | 5 | ordine 2 |
| $A_4$ | 12 | 1 | 4 | ordine 3 |
| $D_6$ | 12 | 2 | 3 | ordine 4 |
| $S_4$ | 24 | 1 | 12 | ordine 2 |

In $A_4$ il sottogruppo dei commutatori è $V$, e $A_4/V$ ha ordine 3. In $S_4$ è $A_4$. Sia in $D_4$ che in $Q_8$ il centro e il sottogruppo dei commutatori coincidono con lo stesso sottogruppo di ordine 2, e l'abelianizzazione è il gruppo di Klein a quattro elementi. Il Capitolo 10 approfondisce il sottogruppo dei commutatori: prende $G'$, poi $G''$, e così via, e chiama $G$ risolubile quando questa catena raggiunge $\{e\}$.

::: check chk:hom-abelianization
1. Calcola $[a, b]$ in un gruppo abeliano.
2. Perché ogni omomorfismo da $S_3$ a un gruppo abeliano manda $(1\ 2\ 3)$ nell'elemento neutro?
3. Trova tutti gli omomorfismi da $Q_8$ a $\mathbb{Z}/2$, usando la sua abelianizzazione.
:::
