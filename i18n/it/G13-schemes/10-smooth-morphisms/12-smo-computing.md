---
title: Primi cattivi al calcolatore
source: content/G13-schemes/10-smooth-morphisms/12-smo-computing.md
source_hash: "2d90e92b"
translator: agent
reviewed_by: ""
---

## Una curva sugli interi

Sia $g \in \mathbb{Z}[x, y]$ e $X = \operatorname{Spec}\mathbb{Z}[x, y]/(g)$. La fibra sopra un primo $p$ è la curva $g = 0$ sopra $\mathbb{F}_p$, se $g$ non è costante modulo $p$. Chiamiamo un primo $p$ *cattivo* per $g$ se la fibra $X_p$ non è liscia di dimensione relativa $1$ sopra $\mathbb{F}_p$. Per il @thm:smo-regular e il @lem:smo-minor, $p$ è cattivo esattamente quando $g$, $\partial g/\partial x$ e $\partial g/\partial y$ hanno uno zero comune in $\overline{\mathbb{F}}_p$. Questo include il caso in cui $p$ divide $g$. In ogni punto sopra un primo buono $X$ è liscio sopra $\mathbb{Z}$. Se la curva sopra $\mathbb{Q}$ è pure liscia, allora l'ideale generato da $g$, $\partial g/\partial x$ e $\partial g/\partial y$ contiene un intero diverso da $0$. Quindi ci sono solo un numero finito di primi cattivi, e $X$ è liscio di dimensione relativa $1$ sull'aperto degli altri punti di $\operatorname{Spec}\mathbb{Z}$.

Lo zero può avere coordinate in un campo più grande di $\mathbb{F}_p$. Quindi non basta provare tutti i punti con coordinate in $\mathbb{F}_p$. Usiamo l'algebra lineare. Sia $g$ monico in $y$ di grado $e \ge 1$. Per un anello $K$, l'anello $K[x, y]/(g)$ è libero su $K[x]$ con base $1, y, \dots, y^{e - 1}$. Per $h \in K[x, y]$, sia $M(h)$ la matrice $e \times e$ della moltiplicazione per $h$. Il suo determinante è il risultante $\operatorname{Res}_y(g, h)$. Per l'@eq:talg-adjugate è un multiplo di $h$ in $K[x, y]/(g)$, quindi appartiene all'ideale $(g, h)$.

::: algorithm alg:smo-bad-primes (Primi cattivi di una curva affine del piano)
*Input:* $g \in \mathbb{Z}[x, y]$, monico in $y$. *Output:* i primi cattivi di $g$, ciascuno con le coordinate $x$ dei punti singolari sopra $\overline{\mathbb{F}}_p$, come radici di un polinomio; oppure «nessuna risposta».

1. Calcola $R_1 = \det M(\partial g/\partial y)$ e $R_2 = \det M(\partial g/\partial x)$ in $\mathbb{Z}[x]$.
2. Calcola $N = \operatorname{Res}_x(R_1, R_2) \in \mathbb{Z}$. Se uno degli $R_i$ è una costante $c \neq 0$, prendi $N = c$. Altrimenti, se uno di essi è $0$, prendi $N = 0$. Se $N = 0$, fermati con «nessuna risposta».
3. Per ogni primo $p$ che divide $N$: riduci la matrice $e \times 2e$ $(M(\partial g/\partial y) \mid M(\partial g/\partial x))$ sopra $\mathbb{F}_p[x]$ con operazioni sulle colonne a una matrice triangolare. Sia $D_p$ il prodotto della sua diagonale. Se $D_p$ non è un'unità di $\mathbb{F}_p[x]$, allora $p$ è cattivo, e le radici di $D_p$ sono le coordinate $x$. Per $D_p = 0$ ogni $x$ è radice.
:::

*Perché è corretto.* Il numero $N$ appartiene all'ideale $(R_1, R_2)$ di $\mathbb{Z}[x]$, quindi appartiene a $(g, \partial g/\partial y, \partial g/\partial x)$. Se $p$ è cattivo, allora $N$ è $0$ nello zero comune, e $p$ divide $N$. Ora fissa $p$. Le colonne della matrice generano l'ideale di $\partial g/\partial x$ e $\partial g/\partial y$ in $\mathbb{F}_p[x, y]/(g)$. Quindi il conucleo è $Q = \mathbb{F}_p[x, y]/(g, \partial g/\partial x, \partial g/\partial y)$. Le operazioni sulle colonne non lo cambiano. I punti di $\operatorname{Spec} Q$ sono i punti singolari. La fibra di $Q$ sopra un valore di $x$ non è $0$ esattamente quando la matrice triangolare non è invertibile lì, cioè quando $D_p = 0$ lì.

In `examples/G13/smooth/` il passo 3 è la funzione `Singular`, e i passi da 1 a 3 sono questa funzione:

```go file=examples/G13/smooth/smooth.go region=bad
// Bad returns D_p for each bad prime p of the curve g = 0, where g is monic in y. The answer false means "no answer".
func Bad(g Curve) (map[int][]int, bool) {
    N := resultant(det(g.matrix(g.dy())), det(g.matrix(g.dx())))
    if N.Sign() == 0 {
        return nil, false
    }
    bad := map[int][]int{}
    for _, p := range primes(N) {
        if D := Singular(g, p); len(D) != 1 { // D is not a constant, or it is 0 and has length 0
            bad[p] = D
        }
    }
    return bad, true
}
```

La risposta «nessuna risposta» può arrivare anche se la fibra generica è liscia, se $R_1$ e $R_2$ hanno una radice comune che appartiene a due valori diversi di $y$. Un cambio di coordinate di solito aiuta.

## Due curve cubiche

::: example ex:smo-bad-primes (I primi $2$ e $37$)
1. Sia $g = y^2 - x^3 + x$. Allora $M(2y) = \begin{pmatrix} 0 & 2(x^3 - x) \\ 2 & 0 \end{pmatrix}$ e $M(1 - 3x^2)$ è un multiplo della matrice unità. Quindi $R_1 = -4(x^3 - x)$ e $R_2 = (3x^2 - 1)^2$. Il programma trova $\lvert N \rvert = 4096 = 2^{12}$. Per $p = 2$ la matrice ha le colonne $0$, $0$ e quelle di $(x + 1)^2$ volte la matrice unità. Quindi $D_2 = (x + 1)^4$, e $2$ è cattivo con il punto $(1, 0)$, come nell'@ex:smo-good-reduction.
2. Sia $g = y^2 + y - x^3 + x$. Ora $\partial g/\partial y = 2y + 1$ e $R_1 = -(4x^3 - 4x + 1)$. Il valore di $4x^3 - 4x + 1$ negli zeri di $3x^2 - 1$ è $1 \pm 8/(3\sqrt{3})$, con prodotto $1 - 64/27 = -37/27$. Questo spiega il risultato $\lvert N \rvert = 37^2$ del programma. Quindi $37$ è l'unico candidato, e $D_{37}$ ha l'unica radice $5$. Per $x = 5$我们需要 $2y + 1 = 0$, quindi $y = 18$. Infatti $3 \cdot 5^2 - 1 = 74$, $2 \cdot 18 + 1 = 37$ e $18^2 + 18 - 5^3 + 5 = 222 = 6 \cdot 37$ sono tutti $0$ modulo $37$. Il primo $2$ è buono, poiché $2y + 1 = 1$ modulo $2$ (@fig:smo-bad-primes).
:::

::: figure fig:smo-bad-primes {fig=g13-smo-bad-primes width=0.95}
I punti di $y^2 + y = x^3 - x$ con coordinate in $\mathbb{F}_p$ per cinque primi. La curva è liscia per $p = 2, 3, 5, 7$. Per $p = 37$ il programma trova il punto singolare $(5, 18)$.
:::

L'algoritmo tratta la curva affine. E i punti all'infinito? La chiusura proiettiva della seconda curva è $y^2z + yz^2 = x^3 - xz^2$. Per $z = 0$ ottieni $x = 0$, quindi c'è un punto $(0 : 1 : 0)$ sopra ogni primo. Nella carta $y = 1$ l'equazione è $z + z^2 - x^3 + xz^2 = 0$, e la derivata rispetto a $z$ è $1$ in $(0, 0)$. Quindi questo punto è liscio sopra ogni primo. Lo stesso ragionamento funziona per ogni equazione $y^2 + a_1xy + a_3y = x^3 + a_2x^2 + a_4x + a_6$, poiché i termini con $a_1, \dots, a_6$ non cambiano la parte lineare $z$. Per queste curve, i primi cattivi della curva proiettiva sono quelli della curva affine. Per altre curve devi verificare le carte che contengono i punti all'infinito.

::: check chk:smo-computing
1. Trova a mano i primi cattivi di $y^2 = x^3 + 1$.
2. Che cosa dà l'algoritmo per $g = y - x^5$?
3. Trova i primi cattivi di $x^2 + y^2 = 1$ nel piano affine, e quelli della sua chiusura proiettiva.
4. Sopra $\mathbb{Q}$ poni $x = 4X$ e $y = 8Y$ in $y^2 = x^3 - x$. Trova un'equazione sopra $\mathbb{Z}$ nelle nuove coordinate che sia liscia sopra $\mathbb{F}_2$. Che cosa succede alla sua chiusura proiettiva sopra $\mathbb{F}_2$? Un'altra forma cubica sopra $\mathbb{Z}$ può dare la stessa curva proiettiva sopra $\mathbb{Q}$ e una liscia sopra $\mathbb{F}_2$? Che cosa servirebbe per dimostrare un «no»?
:::
