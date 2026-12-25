---
title: Esercizi
source: content/F2-logic/10-peano-arithmetic/exercises.md
source_hash: "d78f0b47"
translator: agent
reviewed_by: ""
---

::: exercise exr:pa-numerals {level=1}
Lavora in $\mathsf{Q}$ e indica l'assioma usato a ogni passo.

1. Ricava $\bar{2} + \bar{2} = \bar{4}$ e $\bar{2} \cdot \bar{2} = \bar{4}$.
2. Ricava $\bar{1} \neq \bar{3}$.
3. Ricava $\bar{1} < \bar{3}$, con un testimone $z$ per Q8.
:::

::: exercise exr:pa-bounded {level=1}
1. Quali di queste formule sono limitate? $\exists y < x \; (y \cdot y = x)$; $\forall y \, (y < x \to y + y < x + x)$; $\exists y < y \; (x = y)$; $\exists y \, (x < y)$.
2. Scrivi formule limitate che dicono: $x$ divide $y$; $x$ è un quadrato; $z$ è il massimo comun divisore di $x$ e $y$.
3. Usa la @prop:pa-delta-zero-absolute per mostrare che $\mathsf{Q} \vdash \exists y < \bar{5} \; (y \cdot y = \bar{9})$.
:::

::: exercise exr:pa-periodic {level=1}
Quali di questi sottoinsiemi di $\mathbb{N}$ sono definitivamente periodici? Quali sono definibili in $\mathfrak{N}_+$?

1. I multipli di $3$.
2. I numeri la cui ultima cifra decimale è $7$.
3. I numeri primi.
4. $\{0, 1, 5\} \cup \{ n : n \geq 10 \}$.
5. Le potenze di $2$.
:::

::: exercise exr:pa-successor {level=2}
1. Dimostra $\mathsf{PA} \vdash S(x) \neq x$ per induzione su $x$.
2. Dimostra $\mathsf{PA} \vdash x + y = x \to y = 0$ e $\mathsf{PA} \vdash x + y = 0 \to (x = 0 \wedge y = 0)$.
3. Mostra che $\mathsf{Q}$ non dimostra $x + y = x \to y = 0$.
:::

::: exercise exr:pa-q-model {level=2}
Sia $\mathfrak{M}$ il modello di $\mathsf{Q}$ della @prop:pa-q-not-commutative.

1. Verifica Q7 per $x = a$ e $y = 3$, e per $x = 2$ e $y = b$.
2. $\mathfrak{M}$ soddisfa $\forall x \, (0 + x = x)$? Soddisfa $\forall x \, \forall y \, (x \cdot y = y \cdot x)$?
3. Trova una formula $\varphi(x, y)$ tale che $\mathfrak{M}$ non soddisfi $\mathrm{I}_\varphi$.
:::

::: exercise exr:pa-sigma-one {level=2}
1. Sia $\sigma$ l'enunciato $\Sigma_1$ $\exists x \, (x \cdot x = \bar{2} \cdot x + \bar{8})$. Mostra che $\mathsf{Q} \vdash \sigma$ e indica il testimone.
2. L'enunciato $\exists x \, (S(x) = x)$ è $\Sigma_1$ e falso in $\mathfrak{N}$. Mostra che $\mathsf{Q}$ non dimostra la sua negazione.
3. $\mathsf{PA}$ dimostra la negazione?
:::

::: exercise exr:pa-no-sup {level=2}
Sia $\mathfrak{M}$ un modello non standard di $\mathsf{PA}$.

1. Mostra che la parte standard non ha estremo superiore in $M$: ogni maggiorante non standard $c$ ne ha uno più piccolo.
2. Mostra che l'insieme degli elementi non standard non ha elemento minimo.
3. Perché il punto 2 non contraddice la @prop:pa-least-number?
:::

::: exercise exr:pa-descending {level=2}
Sia $c$ un elemento non standard di un modello di $\mathsf{PA}$.

1. Costruisci una successione $c = c_0 > c_1 > c_2 > \dots$ di elementi non standard, ciascuno in un blocco più basso del precedente.
2. Costruisci una successione $c < c_1' < c_2' < \dots$ di elementi, ciascuno in un blocco più alto del precedente.
3. In $\mathbb{N}$ ogni successione strettamente decrescente è finita. Quale parte della dimostrazione di questo fatto non vale in $\mathfrak{M}$?
:::

::: exercise exr:pa-goodstein-hand {level=2}
1. Scrivi $35$ e $100$ in notazione ereditaria in base $2$.
2. Calcola i primi quattro termini della successione di Goodstein a partire da $5$.
3. Mostra che la successione a partire da $m$ soddisfa $g_1 > g_0$ per ogni $m \geq 4$.
:::

::: exercise exr:pa-compute {level=2 compute=true}
Usa le funzioni `Goodstein`, `Hereditary` e `Sat` di examples/F2/arith.

1. Stampa le successioni a partire da $1$, $2$ e $3$ fino alla fine, e i primi $20$ termini a partire da $4$, ciascuno con la sua notazione ereditaria nella base corrente.
2. Da quale passo in poi la successione a partire da $4$ ha un termine superiore a $10^4$? Superiore a $10^5$?
3. Usa `Sat` per elencare i valori $x < 100$ che soddisfano $\forall y < x \; \forall z < x \; \neg (y \cdot z = x)$. Perché l'elenco contiene $0$ e $1$?
:::

::: exercise exr:pa-arith-laws {level=3}
Dimostra le parti rimanenti della @prop:pa-add-commutative e della @prop:pa-order in $\mathsf{PA}$.

1. La legge di cancellazione: $x + z = y + z \to x = y$.
2. Le leggi della moltiplicazione: $x \cdot (y + z) = x \cdot y + x \cdot z$, $0 \cdot x = 0$, $S(x) \cdot y = x \cdot y + y$, $x \cdot y = y \cdot x$ e $(x \cdot y) \cdot z = x \cdot (y \cdot z)$, in un ordine in cui ogni passo usa quelli precedenti.
3. Il punto 5 della @prop:pa-order.
:::

::: exercise exr:pa-underspill {level=3}
Sia $\mathfrak{M}$ un modello non standard di $\mathsf{PA}$ e sia $\varphi(x, \bar{b})$ una formula con parametri.

1. Dimostra l'*underspill*: se $\varphi$ vale per ogni elemento non standard, allora esiste $n \in \mathbb{N}$ tale che $\varphi$ vale per ogni $a \geq \bar{n}$.
2. Mostra che se $\varphi$ vale per elementi standard grandi quanto si vuole, allora vale per qualche elemento non standard. Suggerimento: applica l'overspill a $\exists y \, (x \leq y \wedge \varphi(y, \bar{b}))$.
:::

::: exercise exr:pa-nonstandard-prime {level=3}
Sia $\mathfrak{M}$ un modello non standard di $\mathsf{PA}$ e sia $\pi(x)$ la formula limitata per «$x$ è primo» della @sec:pa-proves.

1. Mostra che $\mathfrak{M} \models \exists p \, (\bar{n} < p \wedge \pi(p))$ per ogni $n \in \mathbb{N}$.
2. Usa il @thm:pa-overspill per trovare un $p$ non standard tale che $\mathfrak{M} \models \pi[p]$.
3. Mostra che $p$ non ha divisori in $\mathfrak{M}$ oltre a $1$ e $p$, e che $p$ non è divisibile per alcun $\bar{n}$ standard con $n \geq 2$.
:::

::: exercise exr:pa-divisible-induction {level=3}
1. Dimostra in $\mathsf{PA}$, per induzione su $x$, che $\forall x \, \exists y \, (y \neq 0 \wedge \forall z \, ((z \neq 0 \wedge z \leq x) \to \exists w \, (z \cdot w = y)))$.
2. Usa il punto 1 con un $x$ non standard per dare una seconda dimostrazione della @prop:pa-divisible-element, senza overspill.
3. Sia $d$ come nella @prop:pa-divisible-element. Mostra che gli elementi $d + \bar{1}$, $2d + \bar{1}$, $3d + \bar{1}$ non hanno divisori standard oltre a $\bar{1}$.
:::

::: exercise exr:pa-order-only {level=3}
L'ordine di un modello non standard di $\operatorname{Th}(\mathbb{N}, <)$ non ha per forza il tipo del @thm:pa-order-type.

1. Usa l'@exr:dfn-ehrenfeucht per mostrare che $\mathbb{N} + \mathbb{Z}$ è un modello di $\operatorname{Th}(\mathbb{N}, <)$ con esattamente un blocco non standard.
2. Indica i passi della dimostrazione del @thm:pa-order-type che usano l'addizione e di' quali di essi non valgono per $\mathbb{N} + \mathbb{Z}$.
3. Anche $\mathbb{N} + \mathbb{Z} + \mathbb{Z}$ è un modello di $\operatorname{Th}(\mathbb{N}, <)$? Indica un motivo.
:::

::: exercise exr:pa-paris-harrington {level=4 source=paris1977}
[@paris1977] dimostra che il teorema di Ramsey finito rafforzato della @sec:pa-independent non è dimostrabile in $\mathsf{PA}$. Dimostra la metà facile: ricava il teorema rafforzato dal teorema di Ramsey infinito per compattezza. Supponiamo che per alcuni $n$, $k$ e $m$ nessun $N$ funzioni, e prendi per ogni $N$ una colorazione che lo mostra. Usa il @thm:lsk-compactness o il [[konig-lemma|lemma di König]] per costruire una colorazione dei sottoinsiemi di $\mathbb{N}$ di cardinalità $n$ senza un insieme grande di un solo colore.
:::

::: exercise exr:pa-kirby-paris {level=4 source=kirby1982}
[@kirby1982] dimostra il punto 2 del @thm:pa-goodstein. Leggi la dimostrazione del punto 1 con gli ordinali minori di $\varepsilon_0$, il più piccolo ordinale $\alpha$ tale che $\omega^{\alpha} = \alpha$. Scrivi l'ordinale per ciascun termine della successione a partire da $4$ per i primi cinque termini, e mostra che gli ordinali decrescono. Poi spiega, seguendo l'articolo, perché la dimostrazione non si può fare dentro $\mathsf{PA}$.
:::

::: exercise exr:pa-tennenbaum {level=4 source=kaye1991}
[@kaye1991] dimostra il @thm:pa-tennenbaum. Segui la sua dimostrazione per l'addizione. Due insiemi $A$ e $B$ di numeri naturali senza elementi comuni sono *ricorsivamente inseparabili* quando nessun insieme decidibile contiene $A$ ed evita $B$. Prendi due insiemi così e usa l'overspill per trovare un elemento $c$ tale che l'insieme $C$ dei valori $n$ per cui l'$n$-esimo numero primo divide $c$ contenga $A$ ed eviti $B$. Mostra che un programma per $+^{\mathfrak{M}}$ deciderebbe $C$.
:::
