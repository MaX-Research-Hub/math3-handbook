---
title: Il teorema di Lagrange
source: content/A3-groups/02-subgroups-cosets/05-cos-lagrange.md
source_hash: "6aeac389"
translator: agent
reviewed_by: ""
---

Le classi laterali di un sottogruppo $H$ scompongono un gruppo finito in pezzi della stessa dimensione $|H|$, come un muro costruito con mattoni uguali (@fig:cos-lagrange-bricks). Contare i mattoni dà il primo teorema della teoria dei gruppi davvero potente. Dice quali ordini può avere un sottogruppo, e dimostra in poche righe i teoremi di Fermat ed Eulero di F1.

::: figure fig:cos-lagrange-bricks {fig=a3-cos-lagrange-bricks width=0.9}
Il gruppo $\mathbb{Z}/12$ come un muro di classi laterali. Per $H = \langle 4 \rangle$ ci sono quattro file di tre; per $H = \langle 3 \rangle$ ci sono tre file di quattro. In entrambi i casi $12 = [G : H] \cdot |H|$.
:::

::: theorem thm:cos-lagrange (Teorema di Lagrange)
Sia $G$ un gruppo finito e $H$ un sottogruppo di $G$. Allora
$$ |G| = [G : H] \cdot |H| . $$ {#eq:cos-lagrange}
In particolare l'ordine di $H$ e l'indice di $H$ dividono entrambi l'ordine di $G$.
:::

::: proof
Per la @prop:cos-cosets-partition le classi laterali sinistre di $H$ formano una partizione di $G$, e ce ne sono $[G : H]$. Per la @prop:cos-coset-size ciascuna ha $|H|$ elementi. Sommando le dimensioni dei pezzi si ottiene $|G| = [G : H] \cdot |H|$.
:::

Quindi un gruppo di ordine 12 non ha sottogruppi di ordine 5, 7, 8, 9, 10 o 11. In $D_4$ i sottogruppi della @fig:cos-opening hanno ordini 1, 2, 4 e 8, tutti divisori di 8. Il teorema non afferma che esista un sottogruppo per ogni divisore; la @sec:cos-converse mostra che può non essere così.

## Ordini degli elementi

::: corollary cor:cos-order-divides (L'ordine di un elemento divide l'ordine del gruppo)
Sia $G$ un gruppo finito e $g \in G$. Allora $\operatorname{ord}(g)$ divide $|G|$, e $g^{|G|} = e$.
:::

::: proof
Per la @prop:cos-cyclic-order il sottogruppo $\langle g \rangle$ ha $\operatorname{ord}(g)$ elementi, e per il @thm:cos-lagrange questo numero divide $|G|$. Scriviamo $|G| = m \operatorname{ord}(g)$. Allora $g^{|G|} = (g^{\operatorname{ord}(g)})^m = e$.
:::

::: example ex:cos-orders-s4 (Ordini in $S_4$)
I 24 elementi di $S_4$ hanno ordini 1 (un elemento), 2 (nove), 3 (otto) e 4 (sei), come si trova nell'@exr:grp-closure-compute. Tutti dividono 24. Nessun elemento ha ordine 6, 8, 12 o 24, benché anche questi numeri dividano 24. Quindi $S_4$ non è ciclico, e il corollario dà una condizione necessaria ma non sufficiente.
:::

::: corollary cor:cos-prime-order (Gruppi di ordine primo)
Un gruppo $G$ di ordine primo $p$ è ciclico, e ogni elemento diverso da $e$ lo genera. Quindi $G \cong \mathbb{Z}/p$.
:::

::: proof
Sia $g \neq e$. L'ordine di $\langle g \rangle$ divide $p$ e non è 1, quindi è $p$, e $\langle g \rangle = G$. Un gruppo ciclico di ordine $p$ è isomorfo a $\mathbb{Z}/p$ per la @sec:cos-cyclic.
:::

Quindi esiste un solo gruppo di ordine 2, uno di ordine 3, uno di ordine 5 e uno di ordine 7, a meno di isomorfismo. Con i due gruppi di ordine 4 e i due di ordine 6 trovati da Cayley (@exr:grp-cayley-1854), questo elenca i gruppi di ordine inferiore a 8. Il Capitolo 12 prosegue fino all'ordine 15.

## Fermat ed Eulero

Gli elementi invertibili modulo $n$ formano il gruppo $U(n)$ di ordine $\varphi(n)$. Il teorema di Lagrange in questo gruppo è il teorema di Eulero di F1 (@prop:euler-theorem).

::: corollary cor:cos-euler (Teorema di Eulero)
Se $\gcd(a, n) = 1$, allora $a^{\varphi(n)} \equiv 1 \pmod{n}$. In particolare, se $p$ è un primo che non divide $a$, allora $a^{p-1} \equiv 1 \pmod{p}$.
:::

::: proof
La classe di $a$ appartiene a $U(n)$, un gruppo di ordine $\varphi(n)$. Per il @cor:cos-order-divides la sua potenza $\varphi(n)$ è la classe $1$, l'elemento neutro. Per un primo $p$, $\varphi(p) = p - 1$, il che dà il piccolo teorema di Fermat (@thm:fermat-little).
:::

F1 ha dimostrato questi teoremi calcolando in due modi diversi il prodotto di tutti gli elementi invertibili. La dimostrazione con i gruppi nasconde quel calcolo dentro la partizione in classi laterali. L'ordine di $a$ modulo $n$, cioè il più piccolo $k \ge 1$ tale che $a^k \equiv 1$, divide $\varphi(n)$. Per esempio $2$ ha ordine $10$ modulo $11$, un divisore di $\varphi(11) = 10$, e $3$ ha ordine $5$, poiché $3^5 = 243 = 22 \cdot 11 + 1$.

::: check chk:cos-lagrange
1. Un gruppo di ordine 20 può avere un elemento di ordine 8? Un sottogruppo di ordine 10?
2. Usa il @cor:cos-euler per calcolare $7^{100}$ modulo 15.
3. Un gruppo ha ordine 35, e $g^5 \neq e$ e $g^7 \neq e$. Qual è l'ordine di $g$?
:::
