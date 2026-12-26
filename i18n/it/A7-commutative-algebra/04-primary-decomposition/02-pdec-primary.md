---
title: Gli ideali primari, di nuovo
source: content/A7-commutative-algebra/04-primary-decomposition/02-pdec-primary.md
source_hash: "47b955ea"
translator: agent
reviewed_by: ""
---

Richiamiamo le definizioni della @sec:noeth-primary, nella notazione di questo libro. Sia $A$ un anello. Un ideale $\mathfrak{q} \neq A$ è **primario** quando $ab \in \mathfrak{q}$ e $a \notin \mathfrak{q}$ implicano $b^n \in \mathfrak{q}$ per un certo $n \ge 1$ (@def:noeth-primary). In altre parole, ogni divisore dello zero di $A/\mathfrak{q}$ è nilpotente. Il radicale $\mathfrak{p} = \operatorname{rad}(\mathfrak{q})$ è allora primo, ed è il più piccolo primo che contiene $\mathfrak{q}$ (@prop:noeth-primary-radical). Diciamo che $\mathfrak{q}$ è **$\mathfrak{p}$-primario**. A4 scrive $\sqrt{I}$ per il radicale, e noi continuiamo a scrivere $\operatorname{rad}(I)$, come nella @def:prsp-radical.

## Due strumenti

Due fatti sugli ideali primari tornano spesso. Il primo usa l'*ideale quoziente*
$$ (I : x) = \{ a \in A : ax \in I \} $$ {#eq:pdec-colon}
di un ideale $I$ per un elemento $x$. È un ideale che contiene $I$, e $(I : x) = A$ esattamente quando $x \in I$. In $A/I$ è l'annullatore della classe di $x$, come ideale di $A$.

::: lemma lem:pdec-colon-primary (Quozienti di un ideale primario)
Sia $\mathfrak{q}$ $\mathfrak{p}$-primario e $x \in A$.

1. Se $x \in \mathfrak{q}$, allora $(\mathfrak{q} : x) = A$.
2. Se $x \notin \mathfrak{q}$, allora $(\mathfrak{q} : x)$ è $\mathfrak{p}$-primario.
3. Se $x \notin \mathfrak{p}$, allora $(\mathfrak{q} : x) = \mathfrak{q}$.
:::

::: proof
Il punto 1 segue dalla definizione. Per il punto 2, sia $x \notin \mathfrak{q}$. Se $a \in (\mathfrak{q} : x)$, allora $ax \in \mathfrak{q}$ con $x \notin \mathfrak{q}$, quindi $a^n \in \mathfrak{q}$ per un certo $n$, e $a \in \mathfrak{p}$. Così $\mathfrak{q} \subseteq (\mathfrak{q} : x) \subseteq \mathfrak{p}$, e prendendo i radicali si ottiene $\operatorname{rad}(\mathfrak{q} : x) = \mathfrak{p}$. Ora sia $ab \in (\mathfrak{q} : x)$ con $b \notin \mathfrak{p}$. Allora $(ax) b \in \mathfrak{q}$, e nessuna potenza di $b$ appartiene a $\mathfrak{q}$. Quindi $ax \in \mathfrak{q}$ e $a \in (\mathfrak{q} : x)$. Ciò mostra che $(\mathfrak{q} : x)$ è primario. Per il punto 3, sia $ax \in \mathfrak{q}$. Nessuna potenza di $x$ appartiene a $\mathfrak{q}$, quindi $a \in \mathfrak{q}$.
:::

::: lean lem:pdec-colon-primary
:::

::: lemma lem:pdec-intersection (Ideali primari con lo stesso radicale)
Se $\mathfrak{q}_1, \dots, \mathfrak{q}_r$ sono $\mathfrak{p}$-primari, allora anche $\mathfrak{q} = \mathfrak{q}_1 \cap \dots \cap \mathfrak{q}_r$ lo è.
:::

::: proof
Il radicale di un'intersezione finita è l'intersezione dei radicali, quindi $\operatorname{rad}(\mathfrak{q}) = \mathfrak{p}$. Sia $ab \in \mathfrak{q}$ con $a \notin \mathfrak{q}$. Allora $a \notin \mathfrak{q}_j$ per un certo $j$, quindi $b^n \in \mathfrak{q}_j$ per un certo $n$, e $b \in \mathfrak{p} = \operatorname{rad}(\mathfrak{q})$.
:::

::: lean lem:pdec-intersection
:::

Qui l'ipotesi sui radicali è necessaria. Gli ideali $(x)$ e $(y)$ di $k[x, y]$ sono primi, ma $(x) \cap (y) = (xy)$ non è primario.

## Un radicale massimale

Nel Capitolo 3 abbiamo visto che l'ideale $(x^2, xy, y^3)$ sta tra $(x, y)^3$ e $(x, y)$ (@ex:nart-staircase). Un tale ideale è sempre primario.

::: proposition prop:pdec-maximal-radical (Un radicale massimale dà un ideale primario)
Sia $\mathfrak{q}$ un ideale di $A$ il cui radicale $\mathfrak{m}$ è un ideale massimale. Allora $\mathfrak{q}$ è $\mathfrak{m}$-primario. In particolare ogni potenza $\mathfrak{m}^n$ di un ideale massimale è $\mathfrak{m}$-primario.
:::

::: proof
I primi di $A/\mathfrak{q}$ corrispondono ai primi di $A$ che contengono $\mathfrak{q}$. Ciascuno di questi contiene $\operatorname{rad}(\mathfrak{q}) = \mathfrak{m}$, quindi coincide con $\mathfrak{m}$. Dunque $A/\mathfrak{q}$ ha esattamente un primo $\mathfrak{m}/\mathfrak{q}$, che è il suo nilradicale per il @cor:prsp-radical-primes. Un elemento fuori da $\mathfrak{m}/\mathfrak{q}$ non appartiene a nessun ideale massimale, quindi è invertibile. Un divisore dello zero non è invertibile, quindi sta in $\mathfrak{m}/\mathfrak{q}$ ed è nilpotente. Inoltre $\mathfrak{q} \neq A$, poiché $\operatorname{rad}(\mathfrak{q}) \neq A$. Per l'affermazione finale, $\operatorname{rad}(\mathfrak{m}^n) = \mathfrak{m}$, poiché un primo contiene $\mathfrak{m}^n$ esattamente quando contiene $\mathfrak{m}$.
:::

::: lean prop:pdec-maximal-radical
:::

L'@exr:pdec-maximal-radical chiede i dettagli. Così $(x^2, xy, y^3)$, $(x^2, y)$ e $(x, y)^n$ sono $(x, y)$-primari, e $(p^n, x)$ è $(p, x)$-primario in $\mathbb{Z}[x]$ per un primo $p$.

Il radicale deve essere massimale, non solo primo. In $k[x, y]$ l'ideale $(x^2, xy)$ ha il radicale primo $(x)$, ma non è primario: $x \cdot y \in (x^2, xy)$, mentre $x \notin (x^2, xy)$ e nessuna potenza di $y$ sta in $(x)$.

## Potenze di primi

Il @pit:noeth-prime-power ha trovato un primo il cui quadrato non è primario. Ecco il quadro completo, sul cono $xy = z^2$ (@fig:pdec-cone).

::: proposition prop:pdec-power-not-primary (Un quadrato che non è primario)
Sia $A = k[x, y, z]/(xy - z^2)$, e indichiamo ancora con $x, y, z$ le classi delle variabili. Sia $\mathfrak{p} = (x, z)$ e $\mathfrak{m} = (x, y, z)$.

1. L'ideale $\mathfrak{p}$ è primo, e $\mathfrak{m}$ è massimale.
2. L'ideale $\mathfrak{p}^2$ non è primario.
3. $\mathfrak{p}^2 = (x) \cap \mathfrak{m}^2$, dove $(x)$ è $\mathfrak{p}$-primario e $\mathfrak{m}^2$ è $\mathfrak{m}$-primario.
:::

::: proof
La relazione $xy - z^2$ è omogenea di grado $2$, quindi $A$ è graduato, con $x, y, z$ base della sua componente di grado $1$. Il punto 1 vale poiché $A/\mathfrak{p} \cong k[y]$ e $A/\mathfrak{m} \cong k$. Per il punto 2, $xy = z^2 \in \mathfrak{p}^2$. Ma $x \notin \mathfrak{p}^2$, poiché ogni elemento di $\mathfrak{p}^2$ ha i suoi termini in grado almeno $2$, e nessuna potenza di $y$ sta in $\operatorname{rad}(\mathfrak{p}^2) = \mathfrak{p}$.

Per il punto 3, $\mathfrak{p}^2 = (x^2, xz, z^2) = (x^2, xz, xy) = x \mathfrak{m}$, poiché $z^2 = xy$. Il quoziente $A/(x) \cong k[y, z]/(z^2)$ ha nilradicale $(z)$. Un elemento fuori da $(z)$ ha la forma $f + zg$ con $f, g \in k[y]$ e $f \neq 0$. Se $(f + zg)(u + zv) = 0$ con $u, v \in k[y]$, allora $fu = 0$ e $fv + gu = 0$, quindi $u = v = 0$. Dunque ogni divisore dello zero appartiene a $(z)$, e $(x)$ è primario, con radicale $(x, z) = \mathfrak{p}$. L'ideale $\mathfrak{m}^2$ è $\mathfrak{m}$-primario per la @prop:pdec-maximal-radical. Ora $x \mathfrak{m}$ è contenuto in entrambi. Viceversa, sia $xg \in \mathfrak{m}^2$ e scriviamo $g = c + h$ con $c \in k$ e $h \in \mathfrak{m}$. Allora $xh \in \mathfrak{m}^2$, quindi $cx \in \mathfrak{m}^2$, e $c = 0$ per la graduazione. Dunque $xg = xh \in x \mathfrak{m}$.
:::

::: lean prop:pdec-power-not-primary
:::

L'@exr:pdec-power-not-primary completa i passaggi. Come nella @sec:pdec-opening, $\mathfrak{p}$ è una retta, qui $x = z = 0$ sul cono, e $\mathfrak{p}^2$ è la retta doppia con un punto immerso al vertice.

::: figure fig:pdec-cone {fig=a7-pdec-cone width=0.6}
Il cono reale $xy = z^2$ con la retta $x = z = 0$ sulla sua superficie, l'insieme degli zeri di $\mathfrak{p} = (x, z)$. Il quadrato $\mathfrak{p}^2$ è la retta doppia, con un punto immerso al vertice, dove il cono è singolare.
:::

## Potenze simboliche

La parte buona di $\mathfrak{p}^2$ qui sopra è $(x)$. Questa parte ha un nome.

::: definition def:pdec-symbolic-power (Potenza simbolica)
Sia $\mathfrak{p}$ un primo di $A$ e $n \ge 1$. La $n$-esima **potenza simbolica** di $\mathfrak{p}$ è
$$ \mathfrak{p}^{(n)} = \{ a \in A : sa \in \mathfrak{p}^n \text{ per un certo } s \notin \mathfrak{p} \} . $$
:::

::: lean def:pdec-symbolic-power
:::

Sia $\iota : A \to A_{\mathfrak{p}}$ l'applicazione nell'anello localizzato. Allora $\mathfrak{p}^{(n)} = \iota^{-1}(\mathfrak{p}^n A_{\mathfrak{p}})$. Infatti, se $sa \in \mathfrak{p}^n$, allora $a/1 = sa/s$ appartiene a $\mathfrak{p}^n A_{\mathfrak{p}}$. Se $a/1 = b/s$ con $b \in \mathfrak{p}^n$, allora $tsa = tb \in \mathfrak{p}^n$ per un certo $t \notin \mathfrak{p}$. Quindi $\mathfrak{p}^{(n)}$ contiene $\mathfrak{p}^n$ ed è contenuto in $\mathfrak{p}$.

::: proposition prop:pdec-symbolic (La potenza simbolica è primaria)
L'ideale $\mathfrak{p}^{(n)}$ è $\mathfrak{p}$-primario, ed è l'ideale $\mathfrak{p}$-primario più piccolo che contiene $\mathfrak{p}^n$. Così $\mathfrak{p}^{(n)} = \mathfrak{p}^n$ esattamente quando $\mathfrak{p}^n$ è primario.
:::

::: proof
Per la @prop:lclz-operations, punto 4, il radicale di $\mathfrak{p}^n A_{\mathfrak{p}}$ è $\mathfrak{p} A_{\mathfrak{p}}$, l'ideale massimale della @prop:lclz-local. Quindi $\mathfrak{p}^n A_{\mathfrak{p}}$ è primario per la @prop:pdec-maximal-radical. La contrazione di un ideale primario lungo un omomorfismo di anelli è primaria, con il radicale contratto. Infatti, per $\varphi : A \to B$ e $\mathfrak{Q}$ primario in $B$, l'anello $A/\varphi^{-1}(\mathfrak{Q})$ è isomorfo a un sottoanello non nullo di $B/\mathfrak{Q}$, quindi i suoi divisori dello zero sono nilpotenti. Inoltre $a^n \in \varphi^{-1}(\mathfrak{Q})$ esattamente quando $\varphi(a)^n \in \mathfrak{Q}$. La contrazione di $\mathfrak{p} A_{\mathfrak{p}}$ è $\mathfrak{p}$ per il @thm:lclz-prime-correspondence, quindi $\mathfrak{p}^{(n)}$ è $\mathfrak{p}$-primario. Sia $\mathfrak{q} \supseteq \mathfrak{p}^n$ un ideale $\mathfrak{p}$-primario e sia $a \in \mathfrak{p}^{(n)}$. Allora $sa \in \mathfrak{q}$ per un certo $s \notin \mathfrak{p}$. Nessuna potenza di $s$ appartiene a $\mathfrak{q}$, quindi $a \in \mathfrak{q}$.
:::

::: lean prop:pdec-symbolic
:::

Sul cono, $y \notin \mathfrak{p}$ e $yx = z^2 \in \mathfrak{p}^2$, quindi $x \in \mathfrak{p}^{(2)}$. Poiché $(x)$ è $\mathfrak{p}$-primario e contiene $\mathfrak{p}^2$, la proposizione dà $\mathfrak{p}^{(2)} \subseteq (x)$. Dunque $\mathfrak{p}^{(2)} = (x)$, che contiene strettamente $\mathfrak{p}^2$ (@exr:pdec-symbolic-square). In un anello di polinomi su $k$ le potenze di un primo generato da variabili sono primarie, quindi le loro potenze simboliche coincidono con quelle ordinarie (@exr:pdec-variables).

::: check chk:pdec-primary
1. $(x^3, y^2)$ è primario in $k[x, y]$? Qual è il suo radicale?
2. Calcola $((x^2, y) : x)$ e $((x^2, y) : y + 1)$ in $k[x, y]$.
3. $(4, 2x)$ è primario in $\mathbb{Z}[x]$?
:::
