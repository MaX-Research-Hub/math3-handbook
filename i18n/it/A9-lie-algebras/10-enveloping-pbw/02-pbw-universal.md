---
title: La proprietà universale
source: content/A9-lie-algebras/10-enveloping-pbw/02-pbw-universal.md
source_hash: "1386bb9c"
translator: agent
reviewed_by: ""
---

## La definizione

::: definition def:pbw-enveloping (Algebra inviluppante universale)
Sia $L$ un'algebra di Lie su $k$ e sia $J$ l'ideale bilatero di $T(L)$ generato dagli elementi $x \otimes y - y \otimes x - [x, y]$ con $x, y \in L$. L'**algebra inviluppante universale** di $L$ è l'algebra
$$ U(L) = T(L)/J . $$
L'applicazione $\iota \colon L \to U(L)$ manda $x$ nella classe di $x$.
:::

::: lean def:pbw-enveloping
:::

L'applicazione $\iota$ è lineare e, per la scelta di $J$,
$$ \iota([x, y]) = \iota(x)\iota(y) - \iota(y)\iota(x) . $$ {#eq:pbw-iota}
Quindi $\iota$ è un omomorfismo da $L$ all'algebra di Lie $U(L)$ con il commutatore come parentesi. Gli elementi $\iota(x)$ generano $U(L)$ come algebra, poiché $L$ genera $T(L)$. Non sappiamo ancora che $\iota$ sia iniettiva.

::: theorem thm:pbw-universal (La proprietà universale di $U(L)$)
Sia $A$ un'algebra e sia $f \colon L \to A$ un'applicazione lineare con $f([x, y]) = f(x)f(y) - f(y)f(x)$ per ogni $x, y \in L$. Esiste esattamente un omomorfismo di algebre $F \colon U(L) \to A$ tale che $F \circ \iota = f$.
:::

::: proof
Per il @thm:talg-universal esiste un omomorfismo di algebre $\tilde f \colon T(L) \to A$ che coincide con $f$ su $L$. Manda $x \otimes y - y \otimes x - [x, y]$ in $f(x)f(y) - f(y)f(x) - f([x, y]) = 0$. Il nucleo di $\tilde f$ è un ideale bilatero, quindi contiene $J$. Così $\tilde f$ induce un omomorfismo $F \colon U(L) \to A$ con $F(\iota(x)) = f(x)$. È l'unico, perché gli elementi $\iota(x)$ generano $U(L)$.
:::

::: lean thm:pbw-universal
:::

La @fig:pbw-universal mostra il triangolo del teorema. Come per ogni proprietà universale, la coppia $(U(L), \iota)$ è determinata a meno di un isomorfismo.

::: figure fig:pbw-universal {fig=a9-pbw-universal width=0.8}
La proprietà universale. La freccia piena $f$ è un omomorfismo di algebre di Lie in un'algebra associativa $A$. La freccia tratteggiata $F$ è l'unico omomorfismo di algebre che rende commutativo il triangolo.
:::

Un omomorfismo di algebre di Lie $\varphi \colon L \to M$ induce un omomorfismo di algebre $U(\varphi) \colon U(L) \to U(M)$: si applica il teorema a $\iota_M \circ \varphi$. Per l'unicità, $U(\psi \circ \varphi) = U(\psi) \circ U(\varphi)$.

::: example ex:pbw-counit (Gli scalari stanno in $U(L)$)
Prendiamo $A = k$ e $f = 0$. Il teorema fornisce un omomorfismo $\varepsilon \colon U(L) \to k$ con $\varepsilon(1) = 1$ e $\varepsilon(\iota(x)) = 0$. Quindi $1 \neq 0$ in $U(L)$, e $k$ sta in $U(L)$ come i multipli di $1$. Ogni elemento di $U(L)$ è uno scalare più una combinazione di prodotti di almeno un $\iota(x)$. Quindi il nucleo di $\varepsilon$ è l'ideale generato da $\iota(L)$.
:::

## Moduli

::: proposition prop:pbw-modules (Moduli su $L$ e su $U(L)$)
Sia $V$ uno spazio vettoriale.

1. Per ogni struttura di $L$-modulo su $V$ esiste esattamente una struttura di $U(L)$-modulo sinistro su $V$ tale che $\iota(x)v = xv$ per ogni $x \in L$, $v \in V$. Ogni struttura di $U(L)$-modulo sinistro su $V$ in cui gli scalari di $k$ agiscono come su $V$ si ottiene così.
2. I sottomoduli di $V$ su $L$ e su $U(L)$ sono gli stessi sottospazi. Un'applicazione lineare tra due moduli è un omomorfismo su $L$ esattamente quando lo è su $U(L)$.
:::

::: proof
1. Una struttura di $U(L)$-modulo sinistro sullo spazio vettoriale $V$ (@def:lmod-left-module) è un omomorfismo di algebre $U(L) \to \operatorname{End}(V)$. Una struttura di $L$-modulo è un'applicazione lineare $\rho \colon L \to \operatorname{End}(V)$ con la regola dell'@eq:pbw-rule. Per il @thm:pbw-universal con $A = \operatorname{End}(V)$, la composizione con $\iota$ è una biiezione dal primo al secondo.
2. Gli elementi $\iota(x)$ generano $U(L)$. Quindi un sottospazio $W$ con $xW \subseteq W$ per ogni $x \in L$ soddisfa $uW \subseteq W$ per ogni $u \in U(L)$. Analogamente, un'applicazione lineare $T$ con $T(xv) = xT(v)$ per ogni $x \in L$ soddisfa $T(uv) = uT(v)$ per ogni $u \in U(L)$. I viceversa seguono con $u = \iota(x)$.
:::

::: lean prop:pbw-modules
:::

Quindi la teoria dei moduli su $L$ è una parte della teoria dei moduli sugli anelli. In particolare $U(L)$ stessa è un $L$-modulo, su cui $x$ agisce per moltiplicazione a sinistra per $\iota(x)$. Per $v$ in un modulo $V$, l'applicazione $u \mapsto uv$ è un omomorfismo $U(L) \to V$. Se $V$ è irriducibile e $v \neq 0$, è suriettivo. Quindi ogni modulo irriducibile di $L$ è un quoziente $U(L)/I$ per un ideale sinistro $I$. Il Capitolo 11 parte da questa osservazione.

## Prodotti e cambio di segno

Il prodotto $L \times M$ di due algebre di Lie ha la parentesi $[(x, y), (x', y')] = ([x, x'], [y, y'])$. Il prodotto tensoriale di due algebre $A \otimes B$ ha il prodotto $(a \otimes b)(a' \otimes b') = aa' \otimes bb'$ (@thm:tnsm-algebra).

::: proposition prop:pbw-products (Prodotti e antiautomorfismo) {lean="none: needs the antiautomorphism of the enveloping algebra, which Mathlib does not have"}
1. Esiste un isomorfismo di algebre $U(L \times M) \cong U(L) \otimes U(M)$ tale che $\iota(x, y) \mapsto \iota(x) \otimes 1 + 1 \otimes \iota(y)$.
2. Esiste esattamente una biiezione lineare $S \colon U(L) \to U(L)$ con $S(1) = 1$, $S(\iota(x)) = -\iota(x)$ e $S(uv) = S(v)S(u)$. Soddisfa $S \circ S = \mathrm{id}$.
:::

::: proof
1. Poniamo $f(x, y) = \iota(x) \otimes 1 + 1 \otimes \iota(y)$. Gli elementi $a \otimes 1$ e $1 \otimes b$ commutano, quindi
$$ [f(x, y), f(x', y')] = [\iota(x), \iota(x')] \otimes 1 + 1 \otimes [\iota(y), \iota(y')] = f([x, x'], [y, y']) . $$
Quindi $f$ induce un omomorfismo $F \colon U(L \times M) \to U(L) \otimes U(M)$. Nella direzione opposta, le inclusioni di $L$ e $M$ in $L \times M$ forniscono omomorfismi $\alpha \colon U(L) \to U(L \times M)$ e $\beta \colon U(M) \to U(L \times M)$. Poiché $[(x, 0), (0, y)] = 0$, gli elementi $\alpha(\iota(x))$ e $\beta(\iota(y))$ commutano. Quindi le immagini di $\alpha$ e $\beta$ commutano e $G(u \otimes v) = \alpha(u)\beta(v)$ è un omomorfismo di algebre. Le composizioni $G \circ F$ e $F \circ G$ fissano i generatori $\iota(x, y)$, $\iota(x) \otimes 1$ e $1 \otimes \iota(y)$. Quindi sono identità.
2. Sia $U(L)^{\mathrm{op}}$ lo stesso spazio vettoriale con il prodotto $u * v = vu$. L'applicazione $s(x) = -\iota(x)$ soddisfa
$$ s(x) * s(y) - s(y) * s(x) = \iota(y)\iota(x) - \iota(x)\iota(y) = -\iota([x, y]) = s([x, y]) . $$
Per il @thm:pbw-universal essa si estende a un unico omomorfismo $S \colon U(L) \to U(L)^{\mathrm{op}}$. Ciò significa che $S(uv) = S(v)S(u)$. L'applicazione $S \circ S$ è un omomorfismo $U(L) \to U(L)$ che fissa ogni $\iota(x)$, quindi è l'identità.
:::

Una biiezione lineare che inverte i prodotti, come $S$, è un antiautomorfismo. Per esempio $S(\iota(x)\iota(y)\iota(z)) = -\iota(z)\iota(y)\iota(x)$. I due punti spiegano le costruzioni della @prop:lalg-new-modules. Sul duale $V^*$ di un modulo, $u \in U(L)$ agisce tramite $(u\varphi)(v) = \varphi(S(u)v)$. Il prodotto tensoriale $V \otimes W$ è un modulo su $U(L) \otimes U(L)$, e l'omomorfismo $L \to L \times L$, $x \mapsto (x, x)$, lo rende un modulo su $L$ (@exr:pbw-products).

::: check chk:pbw-universal
1. Siano $L$ un'algebra di Lie e $F \colon U(L) \to k$ un omomorfismo di algebre. Dimostra che $F \circ \iota$ è $0$ su $[L, L]$.
2. Siano $e, h, f$ la base di $\mathfrak{sl}_2$. Calcola $S(ef)$ e $S(ef + fe + \tfrac12 h^2)$ in $U(\mathfrak{sl}_2)$ su $\mathbb{C}$, dove $e$ indica $\iota(e)$.
3. Sia $V$ un modulo su cui $L$ agisce come $0$. Come agisce $u \in U(L)$?
:::
