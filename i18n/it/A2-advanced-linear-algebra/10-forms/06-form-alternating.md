---
title: Forme alternanti
source: content/A2-advanced-linear-algebra/10-forms/06-form-alternating.md
source_hash: "68909dc1"
translator: agent
reviewed_by: ""
---

## Forme alternanti e antisimmetriche

L'area orientata $u_1v_2 - u_2v_1$ del piano dà 0 quando $u = v$. Le forme con questa proprietà non hanno basi ortogonali, ma hanno una loro forma normale, più semplice della legge di Sylvester.

::: definition def:form-alternating (Forma alternante)
Una forma bilineare $B$ su $V$ è una **forma alternante** quando $B(v, v) = 0$ per ogni $v$ in $V$.
:::

::: lean def:form-alternating
:::

Una forma alternante è antisimmetrica. Per vederlo, sviluppiamo $0 = B(u + v, u + v) = B(u, u) + B(u, v) + B(v, u) + B(v, v) = B(u, v) + B(v, u)$. Viceversa, una forma antisimmetrica soddisfa $B(v, v) = -B(v, v)$, quindi $2B(v, v) = 0$, ed è alternante quando $1 + 1 \neq 0$. In caratteristica 2 antisimmetrica significa simmetrica, e le forme alternanti sono le forme simmetriche con diagonale nulla. In termini di matrici, $B$ è alternante esattamente quando $A^{\mathsf T} = -A$ e ogni elemento diagonale è 0.

Ecco tre esempi.

- L'area orientata su $F^2$, con matrice $J_1 = \begin{pmatrix} 0 & 1 \\ -1 & 0 \end{pmatrix}$. È il determinante della matrice con colonne $u$ e $v$.
- La forma standard su $F^{2m}$, $\omega(x, y) = \sum_{k=1}^{m} (x_ky_{m+k} - x_{m+k}y_k)$, con matrice $J_m = \begin{pmatrix} 0 & I_m \\ -I_m & 0 \end{pmatrix}$. In meccanica $x_k$ è una posizione e $x_{m+k}$ è l'impulso corrispondente, e $\omega$ somma le aree orientate degli $m$ piani formati da queste coppie.
- Per un $a$ fissato in $\mathbb{R}^3$, la forma $B(u, v) = a \cdot (u \times v)$, il volume del parallelepipedo su $a$, $u$ e $v$. Poiché $B(u, v) = v \cdot (a \times u)$, il vettore $u$ sta nel radicale esattamente quando $a \times u = 0$. Quindi per $a \neq 0$ il radicale è la retta per $a$.

## Basi simplettiche

::: definition def:form-symplectic-basis (Base simplettica)
Sia $B$ una forma alternante su $V$. Una **base simplettica** per $B$ è una base $e_1, \dots, e_m, f_1, \dots, f_m, z_1, \dots, z_r$ di $V$ con $B(e_k, f_k) = 1$ per ogni $k$, e $B(x, y) = 0$ per ogni altra coppia di vettori di base $x$ e $y$ con $x$ elencato prima di $y$.
:::

::: lean def:form-symplectic-basis
:::

Poiché $B$ è antisimmetrica, $B(f_k, e_k) = -1$. In una base simplettica la matrice di $B$ è $J_m$ con $r$ righe e colonne nulle aggiunte, e i vettori $z_j$ generano il radicale.

::: theorem thm:form-symplectic-basis (Basi simplettiche) {lean="none: Mathlib has the symplectic group, but not the symplectic basis of an alternating form"}
Ogni forma alternante $B$ su uno spazio a dimensione finita $V$ su un campo qualsiasi ammette una base simplettica. Quindi il rango di $B$ è un numero pari $2m$, e due forme alternanti su $V$ hanno matrici congruenti esattamente quando hanno lo stesso rango.
:::

::: proof
Procediamo per induzione su $\dim V$. Se $B = 0$, ogni base è simplettica con $m = 0$. Altrimenti prendiamo $u$ e $w$ con $B(u, w) \neq 0$, e poniamo $e_1 = u$ e $f_1 = w/B(u, w)$. Allora $B(e_1, f_1) = 1$, e $e_1$ e $f_1$ sono indipendenti, perché $B(e_1, ce_1) = 0$ per ogni $c$. Sia $W$ l'insieme dei vettori $v$ con $B(e_1, v) = 0$ e $B(f_1, v) = 0$. Per ogni $v$ in $V$, il vettore
$$ v' = v - B(v, f_1)e_1 + B(v, e_1)f_1 $$ {#eq:form-symplectic-step}
sta in $W$. Infatti $B(e_1, v') = B(e_1, v) + B(v, e_1) = 0$ e $B(f_1, v') = B(f_1, v) + B(v, f_1) = 0$, per antisimmetria. Quindi $V = \operatorname{span}(e_1, f_1) + W$. La somma è diretta, perché $B(e_1, ae_1 + bf_1) = b$ e $B(f_1, ae_1 + bf_1) = -a$. Per induzione $W$ ha una base simplettica per $B$ ristretta a $W$, e aggiungendo $e_1$ e $f_1$ si ottiene una base per $V$. Il rango è il rango della matrice $J_m$ con righe e colonne nulle, che è $2m$. Due forme dello stesso rango hanno entrambe questa matrice in basi opportune, quindi le loro matrici sono congruenti.
:::

Quindi una forma alternante ha un solo invariante, il suo rango, e il campo non entra in gioco. In particolare, una forma alternante non degenere esiste solo su uno spazio di dimensione pari. Su un campo con $1 + 1 \neq 0$ ne segue un fatto semplice sulle matrici: una matrice antisimmetrica di ordine dispari è singolare (@exr:form-odd-skew).

La dimostrazione è di nuovo un algoritmo. Ogni passo trova una coppia con $B(u, w) \neq 0$ tra i vettori rimasti e sposta gli altri vettori in $W$ tramite l'@eq:form-symplectic-step.

::: algorithm alg:form-symplectic-basis (Base simplettica)
1. ingressi: la matrice $A$ di una forma alternante su $F^n$
2. $R \leftarrow (e_1, \dots, e_n)$, la base canonica
3. finché esistono $u$, $w$ in $R$ con $B(u, w) \neq 0$:
4. | $e \leftarrow u$, $f \leftarrow w/B(u, w)$, e togli $u$ e $w$ da $R$
5. | per ogni $v$ in $R$: $v \leftarrow v - B(v, f)e + B(v, e)f$
6. | aggiungi $e$ alla lista degli $e$ e $f$ alla lista degli $f$
7. restituisci gli $e$, gli $f$ e $R$, che genera il radicale
:::

Così com'è scritto, la ricerca alla riga 3 può valutare $B$ su $O(n^2)$ coppie, con $O(n^2)$ operazioni ciascuna. Se si mantiene la matrice di $B$ sui vettori di $R$ e la si aggiorna dopo ogni passo, come nella riduzione per righe, il costo totale è di $O(n^3)$ operazioni in $F$. La funzione Go `SymplecticBasis` segue l'algoritmo su qualsiasi campo del pacchetto `field`.

```go file=examples/A2/forms/forms.go region=symplectic
for {
    i, j := -1, -1 // find a pair with B(v_i, v_j) != 0
    for x := 0; x < len(rest) && i < 0; x++ {
        for y := x + 1; y < len(rest); y++ {
            if !f.IsZero(form(f, a, rest[x], rest[y])) {
                i, j = x, y
                break
            }
        }
    }
    if i < 0 {
        break // B is zero on the span of the rest: the radical
    }
    e := rest[i]
    c := f.Inv(form(f, a, e, rest[j]))
    g := make([]E, n) // g = v_j / B(e, v_j), so B(e, g) = 1
    for k := range g {
        g[k] = f.Mul(c, rest[j][k])
    }
    es, fs = append(es, e), append(fs, g)
    var next [][]E
    for k, v := range rest {
        if k == i || k == j {
            continue
        }
        s, t := f.Neg(form(f, a, v, g)), form(f, a, v, e)
        w := make([]E, n) // w = v - B(v, g) e + B(v, e) g
        for l := range w {
            w[l] = f.Add(v[l], f.Add(f.Mul(s, e[l]), f.Mul(t, g[l])))
        }
        next = append(next, w)
    }
    rest = next
}
```

::: example ex:form-symplectic (Una base simplettica di $\mathbb{Q}^4$)
Sia $B$ la matrice
$$ A = \begin{pmatrix} 0 & 1 & 1 & 2 \\ -1 & 0 & 2 & 1 \\ -1 & -2 & 0 & 1 \\ -2 & -1 & -1 & 0 \end{pmatrix} . $$
Poiché $B(v_1, v_2) = 1$, la prima coppia è $e_1 = v_1$ e $f_1 = v_2$. Il passo 5 sostituisce $v_3$ con $v_3 + 2e_1 - f_1 = (2, -1, 1, 0)$ e $v_4$ con $v_4 + e_1 - 2f_1 = (1, -2, 0, 1)$. Questi due vettori danno $B = 4$, quindi $e_2 = (2, -1, 1, 0)$ e $f_2 = \frac14(1, -2, 0, 1)$. La forma ha rango 4 ed è non degenere.
:::

Il numero 4 nell'esempio non è casuale. Per una matrice alternante $4 \times 4$ il numero $\operatorname{Pf}(A) = a_{12}a_{34} - a_{13}a_{24} + a_{14}a_{23}$ è il [Pfaffiano]{.idx}, qui $1 - 1 + 4 = 4$, e $\det A = \operatorname{Pf}(A)^2 = 16$. Ogni matrice alternante di ordine pari $2m$ ha un Pfaffiano, un polinomio di grado $m$ nei suoi elementi tale che $\det A = \operatorname{Pf}(A)^2$ e $\operatorname{Pf}(P^{\mathsf T}AP) = \det P \cdot \operatorname{Pf}(A)$. Quindi il determinante di una matrice alternante è sempre un quadrato. Non dimostriamo qui questi fatti.

La @fig:form-symplectic mostra il caso $n = 2$.

::: figure fig:form-symplectic {fig=a2-form-symplectic width=0.95}
L'area orientata su $\mathbb{R}^2$. A sinistra: $B(u, v)$ è l'area del parallelogramma su $u$ e $v$ (colorato), positiva perché la rotazione da $u$ a $v$ è antioraria. La coppia $v$, $u$ dà la stessa area con segno $-$. A destra: tre basi simplettiche $e$, $f$ (a colori, in grigio e in nero). I loro parallelogrammi hanno forme diverse ma la stessa area 1, e ogni matrice $P$ che trasforma una di queste in un'altra ha $\det P = 1$.
:::

In dimensione 2 un cambio di base $P$ conserva l'area orientata esattamente quando $\det P = 1$. In dimensione $2m$ le matrici con $P^{\mathsf T}J_mP = J_m$ formano il [gruppo simplettico]{.idx}. Per $m \ge 2$ sono meno delle matrici di determinante 1: conservano la somma $\omega$ delle $m$ aree, e il flusso di un sistema meccanico senza attrito conserva anch'esso $\omega$.

::: check chk:form-alternating
Trova una base simplettica e il rango della forma $B(x, y) = x_1y_3 - x_3y_1 + 2x_2y_3 - 2x_3y_2$ su $\mathbb{Q}^3$.
:::
