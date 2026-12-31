---
title: Il differenziale
source: content/G7-algebraic-varieties/05-tangent-spaces-of-varieties/03-tspc-differential.md
source_hash: "24fe9e87"
translator: agent
reviewed_by: ""
---

## Un'applicazione lineare per un morfismo

Sia $\varphi : X \to Y$ un morfismo di varietà quasi-proiettive con $\varphi(p) = q$. Il pullback $\varphi^* : \mathcal{O}_{Y,q} \to \mathcal{O}_{X,p}$ manda le funzioni che si annullano in $q$ in funzioni che si annullano in $p$. Così manda $\mathfrak{m}_q$ in $\mathfrak{m}_p$ e $\mathfrak{m}_q^2$ in $\mathfrak{m}_p^2$, e induce un'applicazione lineare $\mathfrak{m}_q/\mathfrak{m}_q^2 \to \mathfrak{m}_p/\mathfrak{m}_p^2$.

::: definition def:tspc-differential (Differenziale)
Il **differenziale di un morfismo** $\varphi : X \to Y$ in $p$ è l'applicazione lineare $d_p\varphi : T_pX \to T_{\varphi(p)}Y$ duale dell'applicazione $\mathfrak{m}_{\varphi(p)}/\mathfrak{m}_{\varphi(p)}^2 \to \mathfrak{m}_p/\mathfrak{m}_p^2$ indotta da $\varphi^*$. In termini di derivazioni è $D \mapsto D \circ \varphi^*$.
:::

::: lean def:tspc-differential
:::

In coordinate si ottiene la solita matrice. Siano $X \subseteq \mathbb{A}^m$ e $Y \subseteq \mathbb{A}^n$ affini, e sia $\varphi = (\varphi_1, \dots, \varphi_n)$ con polinomi $\varphi_j$. La derivazione $D_v$ manda il pullback $\varphi_j$ della coordinata $y_j$ in $d_p\varphi_j(v)$. Quindi
$$ d_p\varphi(v) = \big( d_p\varphi_1(v), \dots, d_p\varphi_n(v) \big) = \left( \frac{\partial \varphi_j}{\partial x_i}(p) \right) v . $$ {#eq:tspc-jacobian}
La definizione mostra che questo vettore appartiene a $T_{\varphi(p)}Y$, e che un'altra scelta dei polinomi $\varphi_j$ dà la stessa applicazione su $T_pX$. Per $Y = \mathbb{A}^1$ e un polinomio $f$ si ritrova $d_pf$ dall'@eq:tspc-linear-part.

::: proposition prop:tspc-chain (Regola della catena) {lean="none: the Lean files define the differential of a list of polynomials, but Mathlib has no differential of a morphism of varieties on tangent spaces, which the chain rule needs"}
Siano $\varphi : X \to Y$ e $\psi : Y \to Z$ morfismi e sia $p \in X$. Allora
$$ d_p(\psi \circ \varphi) = d_{\varphi(p)}\psi \circ d_p\varphi . $$
Il differenziale dell'identità di $X$ è l'identità di $T_pX$. Se $\varphi$ è un isomorfismo, allora $d_p\varphi$ è un isomorfismo. Il differenziale di un'applicazione costante è $0$.
:::

La dimostrazione è breve, ed è l'@exr:tspc-chain. Per l'inclusione di un sottoinsieme chiuso il differenziale è l'inclusione $T_pY \subseteq T_pX$ della sezione precedente.

::: proposition prop:tspc-product (Spazio tangente di un prodotto) {lean="none: Mathlib has no product of affine varieties with its ideal, so the tangent space of a product has no statement there"}
Siano $p \in X$ e $q \in Y$. I differenziali delle due proiezioni inducono un isomorfismo
$$ T_{(p,q)}(X \times Y) \cong T_pX \times T_qY . $$
:::

Per $X \subseteq \mathbb{A}^m$ e $Y \subseteq \mathbb{A}^n$ questo isomorfismo è un'uguaglianza di sottospazi di $k^{m + n}$. La dimostrazione è l'@exr:tspc-product.

## Fibre

Sia $F = \varphi^{-1}(q)$ la fibra per $p$. Su $F$ l'applicazione è costante. Che cosa fa il suo differenziale su $T_pF$?

::: proposition prop:tspc-fibre (Spazio tangente di una fibra) {lean="none: Mathlib has no differential of a morphism of varieties and no ideal of a fibre, so this inclusion has no statement there"}
Sia $\varphi : X \to Y$ un morfismo, $p \in X$ e $F = \varphi^{-1}(\varphi(p))$. Allora $T_pF \subseteq \ker d_p\varphi$.
:::

::: proof
Sia $i : F \to X$ l'inclusione. L'applicazione $\varphi \circ i$ è costante. Quindi per la @prop:tspc-chain il suo differenziale $d_p\varphi \circ d_pi$ è $0$, e l'immagine dell'inclusione $d_pi$ è $T_pF$.
:::

I due spazi possono non coincidere. La fibra è una varietà, quindi tutte le funzioni che si annullano su di essa appartengono al suo ideale, non solo i pullback delle funzioni su $Y$.

::: example ex:tspc-fibre (Fibre e nuclei)
- Sia $\varphi : \mathbb{A}^1 \to \mathbb{A}^1$, $t \mapsto t^2$. La fibra sopra $0$ è il punto $0$, quindi $T_0F = 0$. La matrice di $d_0\varphi$ è $(2t)$ in $t = 0$, cioè $0$. Quindi il nucleo è $k$.
- Sia $\operatorname{char} k = p > 0$. L'applicazione di Frobenius $\mathbb{A}^1 \to \mathbb{A}^1$, $t \mapsto t^p$, è una biiezione. Tutte le sue fibre sono punti. Ma $d(t^p) = pt^{p - 1} = 0$, quindi il suo differenziale è $0$ in ogni punto. Questa è un'altra dimostrazione che non è un isomorfismo (confronta l'@ex:avar-frobenius).
- Sia $\varphi : \mathbb{A}^2 \to \mathbb{A}^1$, $(x, y) \mapsto xy$. La fibra sopra $0$ è l'unione dei due assi. Nell'origine il suo spazio tangente è $k^2$, e $d_0\varphi = 0$. Qui i due spazi coincidono.
:::

In caratteristica $0$ il primo caso è speciale: sopra un punto generico $q$ la fibra e il nucleo coincidono (@thm:tspc-generic-smooth).

Il differenziale dice anche come è parametrizzata una curva. Sia $\operatorname{char} k \ne 2$. L'applicazione $t \mapsto (t^2 - 1, t^3 - t)$ ricopre il nodo $y^2 = x^2 + x^3$, e sia $t = 1$ sia $t = -1$ vanno nell'origine. Il suo differenziale in $t$ è la colonna $(2t, 3t^2 - 1)$. In $t = 1$ è $(2, 2)$, e in $t = -1$ è $(-2, 2)$. Queste sono le direzioni dei due archi che si incontrano nell'@ex:tspc-orders, e insieme generano $T_0X = k^2$.

::: check chk:tspc-differential
1. Calcola il differenziale di $\mathbb{A}^2 \to \mathbb{A}^2$, $(x, y) \mapsto (x, xy)$, in ogni punto. Confronta il suo nucleo con lo spazio tangente della fibra.
2. Sia $\varphi : X \to Y$ un morfismo e sia $p \in X$ tale che $d_p\varphi$ non sia iniettivo. Può $\varphi$ essere un isomorfismo su un sottoinsieme chiuso di $Y$?
3. L'applicazione $\mathrm{SL}_n(k) \to \mathrm{SL}_n(k)$, $A \mapsto A^2$, ha un differenziale nella matrice identità $E$. Trovalo.
:::
