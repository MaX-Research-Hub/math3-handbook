---
title: Moduli semplici e indecomponibili
source: content/A8-representations-of-finite-groups/11-modular-representations/02-modr-indecomposable.md
source_hash: "28149764"
translator: agent
reviewed_by: ""
---

In questa sezione $k$ è un campo di caratteristica $p$ e tutti i moduli sono a dimensione finita. Senza il teorema di Maschke, due tipi di mattoni prendono strade diverse: i moduli semplici, i fattori di una serie di composizione, e i moduli indecomponibili, gli addendi di una somma diretta.

## Addendi indecomponibili

Per il @thm:flen-krull-schmidt, ogni $k[G]$-modulo è una somma diretta di moduli indecomponibili, e gli addendi sono unici a meno di isomorfismo e ordine. Per il @thm:flen-jordan-holder, anche i fattori di composizione sono unici. Se $p \nmid |G|$ i due elenchi coincidono. Se $p \mid |G|$ sono diverse: il modulo $J_p$ della @prop:modr-cyclic-p è indecomponibile con $p$ fattori di composizione banali.

## Il radicale

Sia $J = J(k[G])$ il radicale della @def:jrad-jacobson-radical. Per il @thm:jrad-characterizations, $J$ è l'insieme degli elementi che agiscono come $0$ su ogni modulo semplice. Per il @thm:jrad-semisimple-quotient, $k[G]/J$ è semisemplice. Quindi i $k[G]$-moduli semplici sono i moduli semplici di $k[G]/J$.

Se $p \mid |G|$, allora $J \ne 0$. Infatti $N = \sum_{g \in G} g$ genera un ideale bilatero con $N^2 = |G| N = 0$ (@prop:msk-converse), quindi $N \in J$ per la @prop:jrad-nil-in-radical. Se $p \nmid |G|$, allora $k[G]$ è semisemplice (@cor:msk-semisimple) e $J = 0$. Per un gruppo ciclico, la @prop:jrad-group-algebra calcola $J$: per $C_p$ è l'ideale $(g - 1)$.

L'algebra $\mathbb{F}_2[S_3]$ fa vedere il radicale in un caso concreto (@fig:modr-loewy). Siano $r = (1\,2\,3)$ e $s = (1\,2)$. L'elemento $e = 1 + r + r^2$ è centrale, e $re = e$, quindi $e^2 = 3e = e$ in caratteristica $2$. L'ideale $P_1 = k[G]e$ ha per base $e, se$. Qui $r$ agisce come $1$ e $s$ scambia i due vettori, quindi $P_1$ è il modulo $J_2$ di $S_3/C_3 \cong C_2$. Sul piano $V_0$ della @sec:modr-opening, $e$ agisce come $0$, poiché lì $r^2 + r + 1 = 0$. Le sei matrici di $S_3$ su $V_0$ sono i sei elementi di $\mathrm{GL}_2(\mathbb{F}_2)$, e generano $M_2(\mathbb{F}_2)$. Quindi $k[G](1 - e) \cong M_2(\mathbb{F}_2)$, che è la somma di due copie di $V_0$. L'azione su $k \oplus V_0$ manda $k[G]$ su $k \times M_2(\mathbb{F}_2)$, di dimensione $5$. Questo quoziente è semisemplice, quindi $J$ sta nel nucleo, che è la retta $kN$ con $N = e(1 + s)$. Poiché $N^2 = 0$, si ottiene $J = kN$ e $J^2 = 0$.

::: figure fig:modr-loewy {fig=a8-modr-loewy width=0.9}
L'algebra $\mathbb{F}_2[S_3]$ come somma di ideali sinistri indecomponibili, per strati. L'ideale $P_1 = k[G]e$ ha lo strato superiore $P_1/JP_1$ e lo strato inferiore $JP_1 = kN$, entrambi banali. Le due copie di $V_0$ hanno ciascuna un solo strato, e $J$ le annulla.
:::

## Gruppi di ordine potenza di un primo

Per un $p$-gruppo il radicale è grande quanto può essere. Sia $\varepsilon: k[G] \to k$ l'applicazione che manda $\sum a_gg$ in $\sum a_g$. Il suo nucleo $I$ è l'**ideale di aumentazione**, con base $g - 1$ per $g \ne 1$.

::: proposition prop:modr-p-group (Gruppi di ordine potenza di $p$) {lean="none: the proof needs a fixed vector of a p-group in characteristic p and the Jacobson radical of k[G], which is long and left to a later pass"}
Sia $\operatorname{char} k = p$.

1. Se $G$ è un $p$-gruppo, allora il modulo banale è l'unico $k[G]$-modulo semplice.
2. Se $G$ è un $p$-gruppo, allora $J(k[G]) = I$, di dimensione $|G| - 1$.
3. Per ogni $G$, un $p$-sottogruppo normale $P$ agisce come identità su ogni $k[G]$-modulo semplice.
:::

::: proof
1. Procediamo per induzione su $|G|$. Sia $S$ un modulo semplice e sia $G \ne 1$. Per la @prop:act-p-group-center, $Z(G) \ne 1$, quindi contiene un elemento $z$ di ordine $p$. Su $S$, $(z - 1)^p = z^p - 1 = 0$, quindi $z - 1$ ha nucleo $K \ne 0$. Poiché $z$ è centrale, $K$ è un sottomodulo, quindi $K = S$ e $z$ agisce come $1$. Dunque $S$ è un modulo semplice di $G/\langle z \rangle$ ed è banale per induzione.

2. Per il punto 1 e per il @thm:jrad-characterizations, $J$ è l'insieme degli elementi che agiscono come $0$ sul modulo banale, cioè $J = \ker \varepsilon = I$.

3. Sia $S$ semplice. Per il punto 1, un $k[P]$-sottomodulo semplice di $S$ è banale, quindi lo spazio $S^P$ dei vettori fissati da $P$ non è $0$. Per $g \in G$ e $v \in S^P$, $x(gv) = g(g^{-1}xg)v = gv$ per ogni $x \in P$, poiché $P$ è normale. Quindi $S^P$ è un sottomodulo, e $S^P = S$.
:::

Per $S_4$ e $p = 2$, il punto 3 si applica al sottogruppo normale $V_4$ di ordine $4$. Quindi gli $\mathbb{F}_2[S_4]$-moduli semplici sono i moduli semplici di $S_4/V_4 \cong S_3$: il modulo banale e il piano $V_0$.

Quanti moduli semplici ci sono? Poiché $k[G]/J$ è semisemplice, il @cor:artw-closed di A6 dà $k[G]/J \cong M_{n_1}(k) \times \dots \times M_{n_l}(k)$ quando $k$ è algebricamente chiuso, con $l$ moduli semplici di dimensioni $n_1, \dots, n_l$. La sezione successiva mostra che $l$ è il numero delle classi $p$-regolari, quindi $l$ è al più il numero delle classi.

::: check chk:modr-indecomposable
1. Trova la dimensione di $J(\mathbb{F}_2[C_2 \times C_2])$ e una sua base.
2. Perché $\mathbb{F}_2[S_3]$ ha dimensione $6 = 2 + 2 \cdot 2$ nella @fig:modr-loewy?
3. Sia $G = \langle g \rangle \cong C_6$ e $k = \mathbb{F}_3$. Usa il punto 3 della @prop:modr-p-group con $P = \langle g^2 \rangle$ per trovare i $k[G]$-moduli semplici.
:::
