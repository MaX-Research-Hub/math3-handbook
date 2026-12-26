---
title: Rappresentazioni e moduli
source: content/A9-lie-algebras/01-lie-algebras/07-lalg-representations.md
source_hash: "aa76d78a"
translator: agent
reviewed_by: ""
---

## Rappresentazioni

::: definition def:lalg-representation (Rappresentazione)
Una **rappresentazione di un'algebra di Lie** $L$ su uno spazio vettoriale $V$ è un omomorfismo di algebre di Lie $\rho : L \to \mathfrak{gl}(V)$.
:::

::: lean def:lalg-representation
:::

Così $\rho([x, y]) = \rho(x)\rho(y) - \rho(y)\rho(x)$ per ogni $x, y \in L$. L'inclusione di $\mathfrak{sl}_n$, $\mathfrak{so}_n$ o $\mathfrak{sp}_{2n}$ in $\mathfrak{gl}_n$ o $\mathfrak{gl}_{2n}$ è una rappresentazione, la rappresentazione naturale. Lo è anche l'applicazione identità di $\mathfrak{gl}(V)$ su $V$. L'applicazione nulla è la rappresentazione banale.

::: proposition prop:lalg-adjoint (La rappresentazione aggiunta)
Per ogni algebra di Lie $L$, l'applicazione $\operatorname{ad} : L \to \mathfrak{gl}(L)$, $x \mapsto \operatorname{ad} x$, è una rappresentazione, la **rappresentazione aggiunta**. Il suo nucleo è il centro $Z(L)$.
:::

::: proof
L'applicazione è lineare. La forma @eq:lalg-jacobi-leibniz dell'identità di Jacobi dà $[x, [y, z]] = [[x, y], z] + [y, [x, z]]$, che riorganizzata diventa
$$ (\operatorname{ad}[x, y])(z) = [x, [y, z]] - [y, [x, z]] = (\operatorname{ad} x \operatorname{ad} y - \operatorname{ad} y \operatorname{ad} x)(z) . $$
Quindi $\operatorname{ad}[x, y] = [\operatorname{ad} x, \operatorname{ad} y]$, e il nucleo è $Z(L)$ per definizione.
:::

::: lean prop:lalg-adjoint
:::

::: example ex:lalg-adjoint-sl2 (La rappresentazione aggiunta di $\mathfrak{sl}_2$)
Nella base $e, h, f$, per l'@eq:lalg-sl2-table, $\operatorname{ad} e$ manda $e, h, f$ in $0, -2e, h$, e $\operatorname{ad} f$ le manda in $-h, 2f, 0$. Quindi
$$ \operatorname{ad} e = \begin{bmatrix} 0 & -2 & 0 \\ 0 & 0 & 1 \\ 0 & 0 & 0 \end{bmatrix}, \qquad \operatorname{ad} h = \begin{bmatrix} 2 & 0 & 0 \\ 0 & 0 & 0 \\ 0 & 0 & -2 \end{bmatrix}, \qquad \operatorname{ad} f = \begin{bmatrix} 0 & 0 & 0 \\ -1 & 0 & 0 \\ 0 & 2 & 0 \end{bmatrix} . $$ {#eq:lalg-ad-sl2}
Allora $\operatorname{ad} e \operatorname{ad} f - \operatorname{ad} f \operatorname{ad} e = \operatorname{diag}(2, 2, 0) - \operatorname{diag}(0, 2, 2) = \operatorname{ad} h$, come promette la @prop:lalg-adjoint per $[e, f] = h$ (@fig:lalg-adjoint).
:::

::: figure fig:lalg-adjoint {fig=a9-lalg-adjoint width=0.95}
Le matrici @eq:lalg-ad-sl2 sopra la loro azione sulla retta di $f$, $h$, $e$. Qui $\operatorname{ad} e$ sposta di un passo a destra, $\operatorname{ad} f$ di un passo a sinistra, e $\operatorname{ad} h$ scala per $-2$, $0$, $2$.
:::

Quando $Z(L) = 0$, la rappresentazione aggiunta è iniettiva, quindi $L$ è un'algebra di Lie di matrici. Il teorema di Ado, enunciato nel Capitolo 5, afferma che ciò vale per ogni algebra di Lie di dimensione finita.

## Moduli

::: definition def:lalg-module (Modulo di Lie)
Un **modulo di Lie** su un'algebra di Lie $L$ è uno spazio vettoriale $V$ dotato di un'applicazione bilineare $L \times V \to V$, $(x, v) \mapsto x \cdot v$, tale che $[x, y] \cdot v = x \cdot (y \cdot v) - y \cdot (x \cdot v)$ per ogni $x, y \in L$ e $v \in V$.
:::

::: lean def:lalg-module
:::

Diciamo anche $L$-modulo, e scriviamo $xv$ per $x \cdot v$. Una rappresentazione $\rho$ su $V$ e un modulo su $V$ sono la stessa cosa, con $xv = \rho(x)v$. Un sottomodulo di $V$ è un sottospazio $W$ con $xW \subseteq W$ per ogni $x \in L$. Un omomorfismo di moduli è un'applicazione lineare $\varphi : V \to W$ con $\varphi(xv) = x\varphi(v)$.

::: definition def:lalg-irreducible (Modulo di Lie irriducibile)
Un **modulo di Lie irriducibile** su $L$ è un modulo di Lie non nullo $V$ i cui unici sottomoduli sono $0$ e $V$.
:::

::: lean def:lalg-irreducible
:::

I sottomoduli del modulo aggiunto sono i sottospazi $I$ con $[L, I] \subseteq I$, che sono gli ideali. Quindi il modulo aggiunto di un'algebra di Lie semplice, come $\mathfrak{sl}_2$ per il @thm:lalg-sl2-simple, è irriducibile. Il modulo naturale $k^2$ di $\mathfrak{sl}_2$ è irriducibile su ogni campo. Per $v = (a, b) \ne 0$ in un sottomodulo $W$, $ev = (b, 0)$ e $fv = (0, a)$ appartengono a $W$, quindi $W$ contiene $\mathbf{e}_1$ oppure $\mathbf{e}_2$. Poiché $f\mathbf{e}_1 = \mathbf{e}_2$ ed $e\mathbf{e}_2 = \mathbf{e}_1$, si ha $W = k^2$. Il Capitolo 2 trova tutti i moduli irriducibili di dimensione finita di $\mathfrak{sl}_2$ su $\mathbb{C}$, uno per ogni dimensione.

## Nuovi moduli da quelli esistenti

::: proposition prop:lalg-new-modules (Costruzioni di moduli)
Siano $V$ e $W$ moduli su un'algebra di Lie $L$. Ciascuno dei seguenti è un modulo su $L$.

1. Un sottomodulo $U$ di $V$, e lo spazio quoziente $V/U$ con $x(v + U) = xv + U$.
2. La somma diretta $V \oplus W$ con $x(v, w) = (xv, xw)$.
3. Lo spazio duale $V^*$ con $(x\varphi)(v) = -\varphi(xv)$.
4. Il prodotto tensoriale $V \otimes W$ con $x(v \otimes w) = xv \otimes w + v \otimes xw$.
:::

::: proof
Nel punto 1, l'azione su $V/U$ è ben definita poiché $xU \subseteq U$. La regola del modulo vale nei punti 1 e 2 perché vale in $V$ e in $W$.

Per il punto 3, l'azione è bilineare. Per $x, y \in L$ e $v \in V$, $(x(y\varphi))(v) = -(y\varphi)(xv) = \varphi(yxv)$. Quindi
$$ (x(y\varphi) - y(x\varphi))(v) = \varphi(yxv - xyv) = -\varphi([x, y]v) = ([x, y]\varphi)(v) . $$

Per il punto 4, l'applicazione $(v, w) \mapsto xv \otimes w + v \otimes xw$ è bilineare, quindi il @thm:tp-universal dà l'azione di $x$ su $V \otimes W$. Applichiamo $x$ dopo $y$:
$$ x(y(v \otimes w)) = xyv \otimes w + yv \otimes xw + xv \otimes yw + v \otimes xyw . $$
In $x(y(v \otimes w)) - y(x(v \otimes w))$ i due termini centrali si cancellano, e ciò che resta è $[x, y]v \otimes w + v \otimes [x, y]w = [x, y](v \otimes w)$. I tensori puri generano $V \otimes W$, quindi la regola vale su tutto.
:::

::: lean prop:lalg-new-modules
:::

Per $V = k^n$, nella base duale, $x$ agisce su $(k^n)^*$ tramite la matrice $-x^{\mathsf T}$ (@exr:lalg-dual-module).

Il Capitolo 10 costruisce un'algebra associativa $U(L)$ i cui moduli sinistri, nel senso della @def:lmod-left-module, sono i moduli di Lie su $L$.

::: check chk:lalg-representations
1. Scrivi la matrice di $\operatorname{ad} x$ e $\operatorname{ad} y$ per l'algebra con $[x, y] = y$, nella base $x, y$.
2. Il modulo banale di dimensione $2$ è irriducibile?
3. Supponiamo che $L$ agisca su $V \otimes W$ tramite $x(v \otimes w) = xv \otimes xw$. Quale parte della regola del modulo non è soddisfatta?
:::
