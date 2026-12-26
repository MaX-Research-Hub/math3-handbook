---
title: Il radicale di Jacobson
source: content/A6-modules/12-jacobson-radical/01-jrad-radical.md
source_hash: "ddc6787e"
translator: agent
reviewed_by: ""
---

## Ideali sinistri massimali

Partiamo da $R =  \mathbb{Z}/72$. I suoi ideali sono i $d\mathbb{Z}/72$ con $d \mid 72$, e un ideale è massimale quando il quoziente $\mathbb{Z}/d$ è un campo. Poiché $72 = 2^3 \cdot 3^2$, ci sono due ideali massimali, $(2)$ e $(3)$. La loro intersezione è $(6)$, i $12$ multipli di $6$ (@fig:jrad-maximal). Ciascuno di questi elementi è nilpotente: $6^3 = 216 = 3 \cdot 72$. La definizione che segue considera questa intersezione in un anello qualsiasi.

::: figure fig:jrad-maximal {fig=a6-jrad-maximal width=0.9}
I $72$ elementi di $\mathbb{Z}/72$ in sei righe di $12$, così che $n = 12q + c$ sta nella colonna $c$. L'ideale massimale $(2)$ è formato dalle sei colonne pari, e $(3)$ dalle colonne $0$, $3$, $6$ e $9$. La loro intersezione, il radicale $(6)$, è formata dalle colonne $0$ e $6$, nel colore in evidenza: $12$ elementi.
:::

::: definition def:jrad-jacobson-radical (Radicale di Jacobson)
Il **radicale di Jacobson** $J(R)$ di un anello $R$ è l'intersezione di tutti gli ideali sinistri massimali di $R$.
:::

::: lean def:jrad-jacobson-radical
:::

Se $R \neq 0$, allora $R$ è un modulo ciclico con un quoziente semplice $R/\mathfrak{m}$ (@cor:ssm-simple-quotient), quindi $R$ ha un ideale sinistro massimale $\mathfrak{m}$, e $J(R) \neq R$. La definizione usa gli ideali sinistri. Più avanti dimostriamo che gli ideali destri massimali danno lo stesso insieme, e che $J(R)$ è un ideale bilatero.

## Caratterizzazioni del radicale

Per un modulo sinistro $S$, l'annullatore $\operatorname{Ann}(S) = \{ r \in R : rS = 0 \}$ è un ideale bilatero: se $rS = 0$, allora $(ar)S = 0$ e $(ra)S \subseteq rS = 0$.

::: theorem thm:jrad-characterizations (Caratterizzazioni del radicale) {lean="none: this library has only the equivalence of conditions 1 and 3"}
Per $x$ in un anello $R$ le seguenti condizioni sono equivalenti.

1. $x \in J(R)$.
2. $xS = 0$ per ogni $R$-modulo sinistro semplice $S$.
3. $1 - rx$ ha un inverso sinistro per ogni $r \in R$.
4. $1 - rx$ è un elemento invertibile per ogni $r \in R$.
5. $1 - xr$ è un elemento invertibile per ogni $r \in R$.

Quindi $J(R) = \bigcap_S \operatorname{Ann}(S)$ è un ideale bilatero, ed è anche l'intersezione degli ideali destri massimali di $R$.
:::

::: proof
1 ⇔ 2. Per la @prop:ssm-simple-cyclic, ogni modulo semplice è $S \cong R/\mathfrak{m}$ con $\mathfrak{m}$ ideale sinistro massimale, e $\operatorname{Ann}(s)$ è un ideale sinistro massimale per ogni $s \neq 0$ in $S$. Quindi $\operatorname{Ann}(S) = \bigcap_{s \neq 0} \operatorname{Ann}(s)$ contiene $J(R)$. Viceversa, $\mathfrak{m} = \operatorname{Ann}(1 + \mathfrak{m})$ in $R/\mathfrak{m}$, quindi $\bigcap_S \operatorname{Ann}(S) \subseteq \bigcap_{\mathfrak{m}} \mathfrak{m} = J(R)$.

1 ⇒ 3. Supponiamo che $1 - rx$ non abbia inverso sinistro. Allora $R(1 - rx) \neq R$, e il modulo ciclico $R/R(1 - rx)$ ha un quoziente semplice $R/\mathfrak{m}$, con $\mathfrak{m} \supseteq R(1 - rx)$ massimale. Poiché $x \in \mathfrak{m}$, anche $rx \in \mathfrak{m}$, e $1 = (1 - rx) + rx \in \mathfrak{m}$. È assurdo.

3 ⇒ 1. Supponiamo $x \notin \mathfrak{m}$ per un ideale sinistro massimale $\mathfrak{m}$. Allora $\mathfrak{m} + Rx = R$, quindi $1 = m + rx$ con $m \in \mathfrak{m}$. Ora $1 - rx = m$ appartiene a $\mathfrak{m}$. Se fosse $y m = 1$, allora $1 \in \mathfrak{m}$. Dunque $1 - rx$ non ha inverso sinistro.

3 ⇒ 4. Sia $u = 1 - rx$ e $yu = 1$. Allora $y = 1 + yrx = 1 - (-yr)x$. Per il punto 3 applicato all'elemento $-yr$, $y$ ha un inverso sinistro $z$. Allora $z = z(yu) = (zy)u = u$, quindi $uy = zy = 1$. Dunque $u$ è un elemento invertibile di inverso $y$. Il punto 4 implica subito il punto 3.

4 ⇔ 5. Se $1 - rx$ ha inverso $v$, allora $1 - xr$ ha inverso $1 + xvr$:
$$ (1 - xr)(1 + xvr) = 1 - xr + x(1 - rx)vr = 1, \qquad (1 + xvr)(1 - xr) = 1 - xr + xv(1 - rx)r = 1 . $$
La stessa formula con le lettere $x$ e $r$ scambiate dà il viceversa.

Il punto 2 dà $J(R) = \bigcap_S \operatorname{Ann}(S)$, un'intersezione di ideali bilateri. Il punto 5 non nomina gli ideali sinistri. Applichiamo 1 ⇔ 4 all'anello opposto $R^{\mathrm{op}}$ (@def:lmod-opposite-ring), i cui ideali sinistri sono gli ideali destri di $R$. Si ottiene che $x$ sta in ogni ideale destro massimale esattamente quando vale il punto 5.
:::

In $\mathbb{Z}/72$ i moduli semplici sono $\mathbb{Z}/2$ e $\mathbb{Z}/3$, e $x$ li annulla entrambi esattamente quando $6 \mid x$. Il punto 4 dà un criterio che non richiede un elenco di ideali massimali. In $\mathbb{Z}$, l'elemento $x = 2$ non lo soddisfa, poiché $1 - 2 \cdot 2 = -3$ non è un elemento invertibile.

## Elementi invertibili e nilpotenti

::: proposition prop:jrad-unit-criterion (Elementi invertibili modulo il radicale) {lean="none: this library has not stated the test in the quotient by the radical yet"}
Sia $R$ un anello.

1. Se $x \in R$ è nilpotente, allora $1 - x$ è un elemento invertibile.
2. Un elemento $u \in R$ è invertibile esattamente quando la sua immagine $\bar u$ in $R/J(R)$ è invertibile.
:::

::: proof
1. Se $x^m = 0$, allora $(1 - x)(1 + x + \dots + x^{m-1}) = 1 - x^m = 1$, e lo stesso vale con i fattori nell'ordine opposto.

2. Un omomorfismo di anelli manda elementi invertibili in elementi invertibili. Viceversa, sia $\bar u \bar v = \bar v \bar u = 1$. Allora $uv = 1 - j$ e $vu = 1 - j'$ con $j, j' \in J(R)$. Per il @thm:jrad-characterizations, $uv$ e $vu$ sono elementi invertibili. Quindi $u$ ha un inverso destro $v(uv)^{-1}$ e un inverso sinistro $(vu)^{-1}v$, e $u$ è invertibile.
:::

In $\mathbb{Z}/72$ l'inverso di $1 + 6$ è $1 - 6 + 36 = 31$, poiché $6^3 = 0$. Verifichiamo: $7 \cdot 31 = 217 = 3 \cdot 72 + 1$.

::: proposition prop:jrad-quotient (Il radicale di un quoziente)
Sia $f : R \to R'$ un omomorfismo di anelli suriettivo. Allora $f(J(R)) \subseteq J(R')$. Se $I$ è un ideale bilatero con $I \subseteq J(R)$, allora $J(R/I) = J(R)/I$. In particolare $J(R/J(R)) = 0$.
:::

::: proof
Se $\mathfrak{m}'$ è un ideale sinistro massimale di $R'$, allora $R/f^{-1}(\mathfrak{m}') \cong R'/\mathfrak{m}'$ è semplice, quindi $f^{-1}(\mathfrak{m}')$ è un ideale sinistro massimale. Contiene $J(R)$, quindi $f(J(R)) \subseteq \mathfrak{m}'$. Per la seconda affermazione, gli ideali sinistri massimali di $R/I$ sono gli $\mathfrak{m}/I$ con $\mathfrak{m}$ massimale in $R$ (@thm:modh-isomorphism-theorems). Ciascun $\mathfrak{m}$ contiene $I$, quindi l'intersezione degli $\mathfrak{m}/I$ è $J(R)/I$.
:::

::: lean prop:jrad-quotient
:::

::: check chk:jrad-radical
1. Trova $J(\mathbb{Z}/12)$ a partire dagli ideali massimali di $\mathbb{Z}/12$.
2. Trova l'inverso di $1 + 12$ in $\mathbb{Z}/72$ con la serie geometrica.
3. Usa il punto 4 del @thm:jrad-characterizations per dimostrare che $3 \notin J(\mathbb{Z})$.
:::
