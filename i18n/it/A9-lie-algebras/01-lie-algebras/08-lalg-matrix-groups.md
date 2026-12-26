---
title: Algebre di Lie dai gruppi di matrici
source: content/A9-lie-algebras/01-lie-algebras/08-lalg-matrix-groups.md
source_hash: "789c8c57"
translator: agent
reviewed_by: ""
---

Questa sezione rende preciso il quadro della Sezione 1.1. Le curve $e^{tX}$ passanti per l'identità hanno vettori tangenti $X$, e questi vettori tangenti formano le algebre di Lie classiche della Sezione 1.3.

## Curve nei gruppi di matrici

Usiamo le matrici invertibili $GL_n(\mathbb{R})$, le matrici $SL_n(\mathbb{R})$ di determinante $1$, le matrici ortogonali $O_n$ con $g^{\mathsf T} g = I$ e le rotazioni $SO(3)$ in $O_3$. Usiamo anche il gruppo simplettico $Sp_{2n}(\mathbb{R})$ di A2, con $g^{\mathsf T} J_n g = J_n$.

L'esponenziale di matrice della @def:matrix-exponential dà curve in questi gruppi. Gli elementi di $e^{tX}$ sono serie di potenze in $t$ che convergono per ogni $t$. La derivata di $e^{tX}$ è $X e^{tX}$, e $e^{tX} e^{-tX} = I$ (@thm:linear-ode). Quindi $t \mapsto e^{tX}$ è una curva in $GL_n(\mathbb{R})$ con valore $I$ e vettore tangente $X$ in $t = 0$. Inoltre $(e^{X})^{\mathsf T} = e^{X^{\mathsf T}}$.

Se $X \in \mathfrak{so}_n$, allora $X^{\mathsf T} = -X$, e $(e^{tX})^{\mathsf T} = e^{-tX} = (e^{tX})^{-1}$. Quindi $e^{tX} \in O_n$. Se $X \in \mathfrak{sp}_{2n}$, allora $X^{\mathsf T} J_n = J_n(-X)$. Per induzione si ottiene $(X^{\mathsf T})^k J_n = J_n (-X)^k$, e sommando le serie si ha $e^{tX^{\mathsf T}} J_n = J_n e^{-tX}$. Quindi $(e^{tX})^{\mathsf T} J_n e^{tX} = J_n e^{-tX} e^{tX} = J_n$, e $e^{tX} \in Sp_{2n}(\mathbb{R})$.

::: proposition prop:lalg-det-exp (Il determinante di un'esponenziale) {lean="none: the proof triangularizes the matrix over ℂ and takes the exponential of a triangular matrix; the proof is long"}
Per ogni matrice $n \times n$ reale o complessa $X$, $\det e^{X} = e^{\operatorname{tr} X}$.
:::

::: proof
Per il @thm:inv-triangularization su $\mathbb{C}$, $X = PTP^{-1}$ con $T$ triangolare superiore con gli autovalori $\lambda_1, \dots, \lambda_n$ sulla diagonale. Il ragionamento del @thm:exp-diagonal, con $T$ al posto della matrice diagonale, dà $e^{X} = Pe^{T}P^{-1}$. Poiché $T^k$ è triangolare superiore con elementi diagonali $\lambda_i^k$, $e^{T}$ è triangolare superiore con elementi diagonali $e^{\lambda_i}$. Per la @prop:triangular-det, $\det e^{X} = \det e^{T} = e^{\lambda_1 + \dots + \lambda_n} = e^{\operatorname{tr} X}$, poiché matrici simili hanno lo stesso determinante e la stessa traccia.
:::

Quindi $\det e^{tX} = e^{t \operatorname{tr} X}$, e le curve $e^{tX}$ con $X \in \mathfrak{sl}_n$ restano in $SL_n(\mathbb{R})$.

::: example ex:lalg-exp-sl2 (Curve in $SL_2$)
Per la base dell'@eq:lalg-efh, $e^2 = 0$ dà $e^{te} = I + te$, lo scorrimento con righe $(1, t)$ e $(0, 1)$. La matrice diagonale $h$ dà $e^{th} = \operatorname{diag}(e^{t}, e^{-t})$. Entrambe hanno determinante $1$. Per una matrice con traccia diversa da $0$, prendiamo $X$ con righe $(1, 1)$ e $(0, 2)$. I suoi autovalori sono $1$ e $2$, e $e^{X}$ ha righe $(e, e^2 - e)$ e $(0, e^2)$, dove $e$ negli elementi è il numero di Nepero. Il suo determinante è $e^3 = e^{\operatorname{tr} X}$.
:::

## Vettori tangenti nell'identità

Viceversa, sia $g(t)$ una curva differenziabile di matrici con $g(0) = I$, e poni $X = g'(0)$. La regola del prodotto vale per funzioni a valori matriciali, mantenendo l'ordine dei fattori.

1. Se $g(t) \in O_n$ per ogni $t$, la derivata di $g(t)^{\mathsf T} g(t) = I$ in $t = 0$ è $X^{\mathsf T} + X = 0$. Quindi $X \in \mathfrak{so}_n$.
2. Se $g(t) \in Sp_{2n}(\mathbb{R})$ per ogni $t$, la derivata di $g(t)^{\mathsf T} J_n g(t) = J_n$ in $t = 0$ è $X^{\mathsf T} J_n + J_n X = 0$. Quindi $X \in \mathfrak{sp}_{2n}$.
3. Se $g(t) \in SL_n(\mathbb{R})$ per ogni $t$, scrivi $\det g(t)$ come somma sulle permutazioni $\sigma$ di $\operatorname{sgn}(\sigma) \prod_i g_{i\sigma(i)}(t)$. Per $\sigma \ne \mathrm{id}$ il prodotto ha due fattori che si annullano in $t = 0$, quindi la sua derivata lì è $0$. Il prodotto degli elementi diagonali ha derivata $\operatorname{tr} X$ in $0$. Quindi $0 = (\det g)'(0) = \operatorname{tr} X$, e $X \in \mathfrak{sl}_n$.

Con le curve $e^{tX}$, i vettori tangenti in $I$ di $O_n$, $SL_n(\mathbb{R})$ e $Sp_{2n}(\mathbb{R})$ sono esattamente $\mathfrak{so}_n$, $\mathfrak{sl}_n(\mathbb{R})$ e $\mathfrak{sp}_{2n}(\mathbb{R})$, e quelli di $GL_n(\mathbb{R})$ sono tutti $\mathfrak{gl}_n(\mathbb{R})$. Per $X \in \mathfrak{so}_3$, $\det e^{tX} = e^{t \operatorname{tr} X} = 1$, quindi $SO(3)$ ha gli stessi vettori tangenti di $O_3$ (@fig:lalg-tangent).

::: figure fig:lalg-tangent {fig=a9-lalg-tangent width=0.8}
Le matrici simmetriche di $SL_2(\mathbb{R})$ con righe $(1 + a, b)$ e $(b, 1 + d)$ formano la superficie $(1 + a)(1 + d) - b^2 = 1$. Il suo piano tangente in $I$, l'origine, è $a + d = 0$. La curva $e^{th}$ giace sulla superficie e tocca la retta diretta da $h$.
:::

## Il commutatore di gruppo

::: proposition prop:lalg-group-commutator (Il commutatore di gruppo) {lean="none: an expansion of exponentials to second order; the analysis of the error terms is long"}
Siano $X$ e $Y$ matrici reali $n \times n$, e poni $C(t) = e^{tX} e^{tY} e^{-tX} e^{-tY}$. Allora
$$ C(t) = I + t^2 [X, Y] + t^3 R(t) , $$ {#eq:lalg-group-commutator}
dove ogni elemento di $R(t)$ è una serie di potenze in $t$ che converge per ogni $t$. In particolare $R(t)$ è limitata per $|t| \le 1$.
:::

::: proof
Ogni elemento dei quattro fattori è una serie di potenze in $t$ che converge per ogni $t$, e per la @prop:ps-product lo è anche ogni elemento del prodotto. Quindi $C(t) = \sum_{k \ge 0} t^k C_k$ per opportune matrici $C_k$. Scriviamo i quattro fattori come $I + tA_m + \frac12 t^2 A_m^2 + \dots$ per $m = 1, 2, 3, 4$, con $A_1 = X$, $A_2 = Y$, $A_3 = -X$ e $A_4 = -Y$. Allora $C_0 = I$ e $C_1 = A_1 + A_2 + A_3 + A_4 = 0$. Il termine di grado $2$ prende la parte in $t^2$ di un fattore, oppure le parti in $t$ di due fattori $m < m'$ nel loro ordine:
$$ C_2 = \tfrac12 \sum_m A_m^2 + \sum_{m < m'} A_m A_{m'} = (X^2 + Y^2) + (XY - X^2 - XY - YX - Y^2 + XY) = XY - YX . $$
Poniamo $R(t) = \sum_{k \ge 3} t^{k - 3} C_k$. I suoi elementi convergono per ogni $t$, come quelle di $C(t)$, quindi sono continue e limitate su $[-1, 1]$.
:::

Quindi i quattro passi lungo $X$, $Y$, $-X$ e $-Y$ non si chiudono. Lo scarto è $t^2 [X, Y]$ a meno di termini d'ordine $t^3$ (@fig:lalg-group-commutator). Se $X$ e $Y$ sono vettori tangenti di uno dei gruppi $G$ visti sopra, allora $C(t) \in G$, e la curva $s \mapsto C(\sqrt{s})$, $s \ge 0$, ha la derivata unilaterale $[X, Y]$ in $s = 0$. I calcoli precedenti richiedono solo una derivata unilaterale. Quindi la parentesi di due vettori tangenti è di nuovo un vettore tangente.

::: figure fig:lalg-group-commutator {fig=a9-lalg-group-commutator width=0.85}
Il punto $\mathbf{e}_1$ mosso da $e^{-tY}$, $e^{-tX}$, $e^{tY}$ e $e^{tX}$ in quest'ordine, con $X = L_1$, $Y = L_2$ e $t = 0{,}5$, visto dall'asse $x$ positivo. Termina in $C(t)\mathbf{e}_1 = (0.972, 0.226, 0.065)$, con uno scarto di $0.237$, vicino al valore previsto $t^2 L_3 \mathbf{e}_1 = 0{,}25\,\mathbf{e}_2$.
:::

::: check chk:lalg-matrix-groups
1. Calcola $e^{tL_3}$ e verifica che appartiene a $SO(3)$.
2. Usa la @prop:lalg-det-exp per dimostrare che $e^{X}$ è invertibile per ogni matrice quadrata $X$.
3. Per $X = e$ e $Y = f$ in $\mathfrak{sl}_2$, qual è il termine in $t^2$ di $C(t)$?
:::
