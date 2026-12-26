---
title: Anelli locali
source: content/A6-modules/09-length-krull-schmidt/06-flen-local.md
source_hash: "a3d0e798"
translator: agent
reviewed_by: ""
---

## La definizione

Un elemento invertibile di un anello ha un inverso da entrambe le parti (@def:rng-unit). In $\mathbb{Z}_{(2)}$, le frazioni $a/b$ con $b$ dispari, gli elementi invertibili sono le frazioni con $a$ anch'esso dispari, e gli elementi non invertibili sono le frazioni con $a$ pari (@prop:idom-local). La somma di due frazioni di questo tipo ha di nuovo un numeratore pari (@fig:flen-local). Questa è la proprietà che ci serve per la dimostrazione del teorema di Krull-Schmidt.

::: definition def:flen-local-ring (Anello locale)
Un anello $R \neq 0$ è un **anello locale** quando la somma di due elementi non invertibili di $R$ è non invertibile.
:::

::: lean def:flen-local-ring
:::

::: figure fig:flen-local {fig=a6-flen-local width=0.85}
Le frazioni $a/b$ di $\mathbb{Z}_{(2)}$ con $|a| \leq 6$ e $b \in \{1, 3, 5, 7\}$, nel punto $(a, b)$. Gli elementi non invertibili, con $a$ pari, formano le colonne nel colore in evidenza. Sono chiusi per addizione e formano l'ideale $2\mathbb{Z}_{(2)}$.
:::

::: proposition prop:flen-local-ideal (L'ideale massimale di un anello locale) {lean="none: Mathlib has the maximal ideal of a local ring only for commutative rings"}
Sia $R$ un anello locale e sia $\mathfrak{m}$ l'insieme dei suoi elementi non invertibili.

1. Un elemento con un inverso da un lato è invertibile.
2. $\mathfrak{m}$ è un ideale bilatero, ed è l'unico ideale sinistro massimale di $R$.
3. $R/\mathfrak{m}$ è un anello a divisione.
:::

::: proof
Innanzitutto, $0$ e $1$ sono i soli idempotenti. Infatti, se $e^2 = e$ e $e \neq 0, 1$, allora $e(1 - e) = 0$ con $1 - e \neq 0$, quindi $e$ non è invertibile, e allo stesso modo $1 - e$ non è invertibile. Ma la loro somma $1$ è invertibile.

Per il punto 1, sia $yx = 1$. Allora $(xy)^2 = x(yx)y = xy$, quindi $xy = 0$ oppure $xy = 1$. Se $xy = 0$, allora $x = x(yx) = (xy)x = 0$, e $1 = yx = 0$, il che è falso poiché $R \neq 0$. Quindi $xy = 1$ e $x$ è invertibile. Se invece $x$ ha un inverso destro, scambiamo i ruoli.

Per il punto 2, sia $x \in \mathfrak{m}$ e $r \in R$. Se $rx$ fosse un elemento invertibile $u$, allora $(u^{-1}r)x = 1$, e $x$ sarebbe invertibile per il punto 1. Quindi $rx \in \mathfrak{m}$, e allo stesso modo $xr \in \mathfrak{m}$. Inoltre $0 \in \mathfrak{m}$ e $-x = (-1)x \in \mathfrak{m}$. Per la definizione, $\mathfrak{m}$ è un ideale bilatero, e $\mathfrak{m} \neq R$ poiché $1 \notin \mathfrak{m}$. Un ideale sinistro $L \neq R$ non contiene elementi invertibili, quindi $L \subseteq \mathfrak{m}$. Quindi $\mathfrak{m}$ è l'unico ideale sinistro massimale. Per il punto 3, se $x \notin \mathfrak{m}$, allora $x$ è invertibile, quindi $x + \mathfrak{m}$ è invertibile in $R/\mathfrak{m}$.
:::

## Esempi

1. Un anello a divisione è locale, con $\mathfrak{m} = 0$.
2. $\mathbb{Z}_{(p)}$ è locale, con $\mathfrak{m} = p\mathbb{Z}_{(p)}$, per la @prop:idom-local.
3. L'anello $k[[x]]$ delle serie formali di potenze su un campo è locale. Una serie $a_0 + a_1x + \cdots$ è un elemento invertibile esattamente quando $a_0 \neq 0$, quindi $\mathfrak{m} = (x)$.
4. $k[x]/(x^n)$ è locale, con $\mathfrak{m} = (x)/(x^n)$. Se $a_0 \neq 0$, allora $a = a_0(1 - y)$ con $y \in (x)$, e $y^n = 0$, quindi $a^{-1} = a_0^{-1}(1 + y + \dots + y^{n-1})$. Allo stesso modo, $\mathbb{Z}/p^k$ è locale, con $\mathfrak{m} = (p)$.
5. $\mathbb{Z}$, $\mathbb{Z}/6$ e $k \times k$ non sono locali. In $\mathbb{Z}$, gli elementi non invertibili $3$ e $-2$ hanno somma $1$. In $\mathbb{Z}/6$, $3 + 4 = 1$, e in $k \times k$, $(1, 0) + (0, 1) = (1, 1)$.
6. Per $n \geq 2$, $T_n(k)$ non è locale. La diagonale di un prodotto è il prodotto delle diagonali, quindi l'applicazione che prende la diagonale è un omomorfismo $T_n(k) \to k^n$. Manda elementi invertibili in elementi invertibili, quindi $E_{11}$ e $I - E_{11}$ sono non invertibili, con somma $I$.

Un anello con un idempotente $e \neq 0, 1$ non è mai locale, per il primo passo della dimostrazione. Quindi l'anello degli endomorfismi di un modulo decomponibile non è locale, per il @thm:lmod-summands-idempotents.

## Endomorfismi di moduli indecomponibili

::: theorem thm:flen-local-endomorphisms (Quando l'anello degli endomorfismi è locale) {lean="none: the proof needs the theory of noncommutative local rings, which Mathlib does not have"}
Sia $M$ di lunghezza finita. Allora $M$ è indecomponibile esattamente quando $\operatorname{End}_R(M)$ è locale. Gli elementi non invertibili di $\operatorname{End}_R(M)$ sono allora gli endomorfismi nilpotenti.
:::

::: proof
Se $\operatorname{End}_R(M)$ è locale, non è $0$, quindi $M \neq 0$, e i suoi unici idempotenti sono $0$ e $1$. Quindi $M$ è indecomponibile per il @thm:lmod-summands-idempotents.

Ora sia $M$ indecomponibile. Allora $\operatorname{End}_R(M) \neq 0$, e per il @cor:flen-nilpotent-or-unit i suoi elementi non invertibili sono gli endomorfismi nilpotenti. Siano $f$ e $g$ non invertibili, e supponiamo che $f + g = u$ sia invertibile. Allora $u^{-1}f + u^{-1}g = 1$. L'applicazione $h = u^{-1}f$ non è invertibile, poiché $f = uh$, quindi $h^m = 0$ per un certo $m$. Allora $u^{-1}g = 1 - h$ è invertibile, con inverso $1 + h + \dots + h^{m-1}$. Quindi $g = u(1 - h)$ è invertibile, il che è falso.
:::

Ad esempio, $\operatorname{End}(\mathbb{Z}/8) \cong \mathbb{Z}/8$ è locale, e $\operatorname{End}(\mathbb{Z}) \cong \mathbb{Z}$ non lo è, benché $\mathbb{Z}$ sia indecomponibile.

::: check chk:flen-local
1. Quali tra $\mathbb{Z}/9$, $\mathbb{Z}/10$ e $\mathbb{Q}[x]/(x^2 + 1)$ sono anelli locali?
2. Trova gli elementi non invertibili di $\mathbb{F}_2[x]/(x^3)$ e verifica che formano un ideale.
3. Sia $R$ l'anello delle matrici $\begin{bmatrix} a & b \\ 0 & a \end{bmatrix}$ su $k$. Dimostra che $R$ è locale e trova $\mathfrak{m}$.
:::
