---
title: Teorema di Schauder
source: content/N7-functional-analysis/09-compact-fredholm/03-fred-schauder.md
source_hash: "0149dadf"
translator: agent
reviewed_by: ""
---

Nella Sezione 9.1 la condizione per risolvere $f - 3 A f = g$ usava l'equazione omogenea per il nucleo trasposto. In uno spazio di Banach al posto del trasposto c'è l'aggiunto nello spazio di Banach $T' \colon Y^* \to X^*$, con $(T' g)(x) = g(T x)$ (@def:sptr-banach-adjoint). Questa sezione dimostra che $T'$ è compatto quando $T$ è compatto. La Sezione 9.5 applica poi la teoria degli operatori compatti sia a $T'$ sia a $T$.

::: example ex:fred-adjoint-a (L'aggiunto di $A$ su $C[0, 1]$)
Prendiamo scalari reali. Per il @thm:rmk-dual, il duale di $C[0, 1]$ è formato dalle misure di Radon con segno $\nu$ su $[0, 1]$, con $\nu(f) = \int f \, d\nu$. Per l'operatore $A$ della Sezione 9.1,
$$ (A' \nu)(f) = \nu(A f) = \int_0^1 x \, d\nu(x) \cdot \int_0^1 y \, f(y) \, dy . $$
Quindi $A' \nu$ è la misura con densità $c \, y$, dove $c = \int_0^1 x \, d\nu(x)$. L'aggiunto $A'$ ha rango $1$ e manda le misure, anche la misura di Dirac $\delta_{1/2}$, in misure con densità continua.
:::

::: theorem thm:fred-schauder (Teorema di Schauder sull'aggiunto)
Siano $X$ e $Y$ spazi di Banach e sia $T \in B(X, Y)$. Allora $T$ è compatto esattamente quando $T'$ è compatto.
:::

::: lean thm:fred-schauder
:::

Questo è il **teorema di Schauder sull'aggiunto**. La dimostrazione del primo verso trasforma i funzionali nella palla unitaria di $Y^*$ in funzioni continue su uno spazio metrico compatto e usa il teorema di Arzelà-Ascoli.

::: proof
Sia $T$ compatto e sia $L$ la chiusura di $T(B_X)$, dove $B_X$ è la palla unitaria chiusa di $X$. Allora $L$ è uno spazio metrico compatto e $\lVert y \rVert \le \lVert T \rVert$ per $y \in L$. Sia $(g_n)$ una successione nella palla unitaria chiusa di $Y^*$ e sia $u_n$ la restrizione di $g_n$ a $L$. Allora $|u_n(y)| \le \lVert T \rVert$ e $|u_n(y) - u_n(y')| \le \lVert y - y' \rVert$ per $y, y' \in L$. Quindi $\{ u_n \}$ è limitata ed equicontinua in $C(L)$. Per il @thm:asc-arzela-ascoli, applicato alla parte reale e alla parte immaginaria nel caso di scalari complessi, una sottosuccessione $(u_{n_k})$ converge uniformemente su $L$, quindi è una successione di Cauchy rispetto alla norma del sup su $L$. Ora
$$ \lVert T' g_{n_k} - T' g_{n_j} \rVert = \sup_{\lVert x \rVert \le 1} | g_{n_k}(T x) - g_{n_j}(T x) | \le \sup_{y \in L} | u_{n_k}(y) - u_{n_j}(y) | . $$
Quindi $(T' g_{n_k})$ è una successione di Cauchy nello spazio di Banach $X^*$ e converge. Dunque $T'$ è compatto.

Viceversa, sia $T'$ compatto. Per la prima parte, $T'' \colon X^{**} \to Y^{**}$ è compatto. Siano $J_X$ e $J_Y$ le immersioni canoniche (@def:hahn-bidual). Per $x \in X$ e $g \in Y^*$,
$$ (T'' J_X x)(g) = (J_X x)(T' g) = (T' g)(x) = g(T x) = (J_Y T x)(g) . $$
Quindi $J_Y(T(B_X)) = T''(J_X(B_X))$ è contenuto nell'immagine della palla unitaria di $X^{**}$ tramite $T''$, ed è totalmente limitato. Poiché $J_Y$ è un'isometria (@prop:hahn-bidual-isometry), $T(B_X)$ è totalmente limitato in $Y$. Poiché $Y$ è completo, la sua chiusura è compatta (@cor:cpt-closed-totally-bounded).
:::

Su uno spazio di Hilbert $H$, l'aggiunto di Hilbert $T^*$ del Capitolo 8 (@def:sptr-hilbert-adjoint) è $T'$ letto attraverso il teorema di Riesz-Fréchet: $T^* = R^{-1} T' R$, dove $R y = \langle y, \cdot \rangle$ è l'isometria di $H$ su $H^*$ (@thm:hilb-riesz-frechet). $R$ è semilineare, ma manda successioni limitate in successioni limitate e successioni convergenti in successioni convergenti. Quindi $T$ è compatto esattamente quando $T^*$ è compatto. Per esempio $V^*$, con $(V^* f)(x) = \int_x^1 f(y) \, dy$, è compatto su $L^2[0, 1]$.

::: check chk:fred-schauder
1. Sia $D$ l'operatore diagonale su $c_0$ con elementi $1/n$. Trova $D'$ su $\ell^1 = c_0^*$. È compatto?
2. Trova $A' \delta_{1/2}$ per l'operatore $A$ dell'@ex:fred-adjoint-a.
3. Lo shift a destra $S$ su $\ell^2$ non è compatto. Che cosa dice il @thm:fred-schauder riguardo a $S^*$?
:::
