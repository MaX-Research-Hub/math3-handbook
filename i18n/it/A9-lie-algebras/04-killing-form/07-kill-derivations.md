---
title: Derivazioni
source: content/A9-lie-algebras/04-killing-form/07-kill-derivations.md
source_hash: "332e0a25"
translator: agent
reviewed_by: ""
---

Una derivazione di $L$ è un'applicazione lineare $D \colon L \to L$ tale che $D[x, y] = [Dx, y] + [x, Dy]$, e le derivazioni formano l'algebra di Lie $\operatorname{Der} L \subseteq \mathfrak{gl}(L)$ (@prop:lalg-der-subalgebra). Ogni $\operatorname{ad} x$ è una derivazione per l'identità di Jacobi, e queste sono quelle interne. Manteniamo $k \subseteq \mathbb{C}$.

## Le derivazioni interne formano un ideale

Per $D \in \operatorname{Der} L$ e $x, y \in L$,
$$ [D, \operatorname{ad} x](y) = D[x, y] - [x, Dy] = [Dx, y] . $$
Quindi
$$ [D, \operatorname{ad} x] = \operatorname{ad}(Dx), $$ {#eq:kill-der-ad}
e $\operatorname{ad} L$ è un ideale di $\operatorname{Der} L$. L'applicazione $x \mapsto \operatorname{ad} x$ è un omomorfismo su $\operatorname{ad} L$ con nucleo $Z(L)$. Quando $L$ è semisemplice, $Z(L)$ è un ideale abeliano e quindi è $0$. Allora $\operatorname{ad} L \cong L$.

::: theorem thm:kill-derivations-inner (Le derivazioni di un'algebra semisemplice sono interne)
Sia $L$ un'algebra di Lie semisemplice su $k \subseteq \mathbb{C}$. Allora ogni derivazione di $L$ è $\operatorname{ad} x$ per un unico $x \in L$. Quindi $\operatorname{Der} L = \operatorname{ad} L \cong L$.
:::

::: proof
Scriviamo $D = \operatorname{Der} L$ e $A = \operatorname{ad} L$. L'algebra $A$ è isomorfa a $L$, quindi è semisemplice, e la sua forma di Killing $\kappa_A$ è non degenere per il @thm:kill-cartan-semisimple. Poiché $A$ è un ideale di $D$, $\kappa_A$ è la restrizione di $\kappa_D$ ad $A$ (@prop:kill-ideal-restriction).

Sia $A^{\perp}$ lo spazio ortogonale di $A$ in $D$ rispetto a $\kappa_D$. È il nucleo dell'applicazione lineare da $D$ allo spazio duale $A^{*}$ che manda $\delta$ nella forma lineare $\kappa_D(\delta, \cdot)$ su $A$. Quindi $\dim A^{\perp} \ge \dim D - \dim A$. Un elemento di $A \cap A^{\perp}$ appartiene al radicale di $\kappa_A$, quindi $A \cap A^{\perp} = 0$. Di conseguenza, $D = A \oplus A^{\perp}$.

Sia $A$ sia $A^{\perp}$ sono ideali di $D$, il secondo per la @prop:kill-perp-ideal. Quindi $[A^{\perp}, A] \subseteq A \cap A^{\perp} = 0$. Sia $\delta \in A^{\perp}$. Per l'@eq:kill-der-ad, $\operatorname{ad}(\delta x) = [\delta, \operatorname{ad} x] = 0$ per ogni $x \in L$. Poiché $\operatorname{ad}$ è iniettiva, $\delta x = 0$ per ogni $x$, e quindi $\delta = 0$. Così $A^{\perp} = 0$ e $D = A$. Ogni derivazione è dunque $\operatorname{ad} x$ per un certo $x$, e $x$ è unico, poiché $\operatorname{ad}$ è iniettiva.
:::

::: lean thm:kill-derivations-inner
:::

La @fig:kill-derivations mostra i due ideali della dimostrazione, e l'@exr:kill-derivations-inner fornisce una seconda dimostrazione.

::: figure fig:kill-derivations {fig=a9-kill-derivations width=0.95}
La dimostrazione del @thm:kill-derivations-inner. Il rettangolo grande è $\operatorname{Der} L$, suddiviso nell'ideale $\operatorname{ad} L$ e nel suo spazio ortogonale rispetto alla forma di Killing di $\operatorname{Der} L$. Ogni $\delta$ nello spazio ortogonale soddisfa $\operatorname{ad}(\delta x) = 0$ per ogni $x$, quindi quel rettangolo ha dimensione $0$.
:::

## Esempi

::: example ex:kill-der-sl3 (Due algebre di dimensione 8 e 3)
Per $\mathfrak{sl}_3$ il teorema dà $\dim \operatorname{Der} \mathfrak{sl}_3 = \dim \mathfrak{sl}_3 = 8$. L'@alg:lalg-derivations trova lo stesso numero risolvendo un sistema lineare nelle $64$ componenti di $D$.

Per l'algebra di Heisenberg con $[x, y] = z$, il centro è la retta generata da $z$. Quindi le derivazioni interne hanno dimensione $3 - 1 = 2$. Una derivazione $D$ manda il centro in sé, quindi $Dz = cz$. Scriviamo $Dx = a_{11}x + a_{21}y + b_1z$ e $Dy = a_{12}x + a_{22}y + b_2z$. L'unica condizione è $Dz = [Dx, y] + [x, Dy] = (a_{11} + a_{22})z$. Le coppie $(x, z)$ e $(y, z)$ danno $0 = 0$. Quindi i sei numeri $a_{ij}$, $b_i$ sono liberi, e $\dim \operatorname{Der} \mathfrak{n}_3 = 6$. Le derivazioni interne sono quelle con $a_{ij} = 0$ per ogni $i$ e $j$. Quindi $\operatorname{Der} \mathfrak{n}_3$ è più grande di $\operatorname{ad} \mathfrak{n}_3$, e il teorema ha bisogno della sua ipotesi.
:::

Il converso del teorema è falso. L'algebra con $[x, y] = y$ è risolubile, e tutte le sue derivazioni sono interne (@exr:lalg-der-two).

::: check chk:kill-derivations
1. Dimostra che $D = \operatorname{ad} h$ su $\mathfrak{sl}_2$ è diagonalizzabile, e trova ogni derivazione di $\mathfrak{sl}_2$ diagonale nella base $e$, $h$, $f$.
2. Sia $L$ semisemplice. Dimostra che ogni derivazione di $L$ ha traccia $0$.
3. Trova una derivazione dell'algebra abeliana $k^2$ che non sia interna.
:::
