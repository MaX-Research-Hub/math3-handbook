---
title: Le forme in coordinate
source: content/G3-curves-and-surfaces/05-gauss-map/06-gmap-coordinates.md
source_hash: "bb904d2c"
translator: agent
reviewed_by: ""
---

L'operatore di forma è definito senza coordinate, ma lo calcoliamo in una carta. Questa sezione scrive la sua matrice con $E$, $F$, $G$ ed $e$, $f$, $g$. Trova le curvature principali come radici di un'equazione quadratica e studia le superfici di rotazione e il toro.

## Le equazioni di Weingarten

In una carta $\mathbf{x}$, i vettori $\mathbf{N}_u$ e $\mathbf{N}_v$ stanno nel piano tangente, quindi sono combinazioni di $\mathbf{x}_u$ e $\mathbf{x}_v$:
$$ \mathbf{N}_u = a_{11}\,\mathbf{x}_u + a_{21}\,\mathbf{x}_v , \qquad \mathbf{N}_v = a_{12}\,\mathbf{x}_u + a_{22}\,\mathbf{x}_v . $$ {#eq:gmap-weingarten}
La matrice $A = (a_{ij})$ è la matrice di $d\mathbf{N}_{\mathbf{p}}$ nella base $\mathbf{x}_u$, $\mathbf{x}_v$, e $-A$ è la matrice di $W_{\mathbf{p}}$.

::: theorem thm:gmap-weingarten (Le equazioni di Weingarten)
Con le matrici $M$ dell'@eq:ffm-matrix e $B$ dell'@eq:gmap-matrix,
$$ A = -M^{-1} B , $$
cioè
$$ a_{11} = \frac{fF - eG}{EG - F^2} , \quad a_{12} = \frac{gF - fG}{EG - F^2} , \quad a_{21} = \frac{eF - fE}{EG - F^2} , \quad a_{22} = \frac{fF - gE}{EG - F^2} . $$
:::

::: proof
Prendiamo i prodotti scalari dell'@eq:gmap-weingarten con $\mathbf{x}_u$ e $\mathbf{x}_v$ e usiamo il @lem:gmap-second-form-coefficients:
$$ -e = \langle \mathbf{N}_u, \mathbf{x}_u \rangle = a_{11}E + a_{21}F , \qquad -f = \langle \mathbf{N}_u, \mathbf{x}_v \rangle = a_{11}F + a_{21}G , $$
$$ -f = \langle \mathbf{N}_v, \mathbf{x}_u \rangle = a_{12}E + a_{22}F , \qquad -g = \langle \mathbf{N}_v, \mathbf{x}_v \rangle = a_{12}F + a_{22}G . $$
Queste quattro equazioni dicono che $MA = -B$. La matrice $M$ è invertibile, con $M^{-1} = \frac{1}{EG - F^2}\begin{pmatrix} G & -F \\ -F & E \end{pmatrix}$, e moltiplicando $-M^{-1}B$ si ottengono i quattro elementi.
:::

::: lean thm:gmap-weingarten
:::

La matrice $M^{-1}B$ di $W_{\mathbf{p}}$ non è necessariamente simmetrica. L'applicazione è comunque autoaggiunta rispetto al prodotto scalare $M$ delle coordinate, come afferma il @thm:gmap-self-adjoint.

## Le curvature principali in una carta

Un numero $k$ è autovalore di $M^{-1}B$ esattamente quando $\det(M^{-1}B - kI) = 0$, cioè quando $\det(B - kM) = 0$. Scritta per esteso, questa è l'equazione quadratica
$$ (EG - F^2)\,k^2 - (eG - 2fF + gE)\,k + (eg - f^2) = 0 . $$ {#eq:gmap-principal-equation}
Le sue radici sono $k_1$ e $k_2$, quindi per le formule di Viète
$$ k_1 k_2 = \frac{eg - f^2}{EG - F^2} , \qquad k_1 + k_2 = \frac{eG - 2fF + gE}{EG - F^2} . $$ {#eq:gmap-det-trace}
Questi sono il [[determinant|determinante]] e la [[trace|traccia]] di $W_{\mathbf{p}}$, e il Capitolo 6 li prende come i due invarianti principali di una superficie. Poiché $EG - F^2 > 0$, il punto è ellittico, iperbolico o parabolico quando $eg - f^2$ è positivo, negativo o nullo, purché $B \ne 0$.

Un vettore tangente $\mathbf{w} = a\,\mathbf{x}_u + b\,\mathbf{x}_v \ne \mathbf{0}$ è principale quando $B\binom{a}{b} = k\,M\binom{a}{b}$ per un certo $k$. Poiché $M\binom{a}{b} \ne \mathbf{0}$, questo vale quando i due vettori $M\binom{a}{b}$ e $B\binom{a}{b}$ sono paralleli, cioè
$$ (fE - eF)\,a^2 + (gE - eG)\,ab + (gF - fG)\,b^2 = 0 . $$ {#eq:gmap-lines-equation}
Una curva $t \mapsto \mathbf{x}(u(t), v(t))$ è una linea di curvatura quando $(a, b) = (u', v')$ soddisfa l'@eq:gmap-lines-equation in ogni $t$. Nello stesso modo è una curva asintotica quando
$$ e\,u'^2 + 2f\,u'v' + g\,v'^2 = 0 . $$ {#eq:gmap-asymptotic-equation}
Quando $F = f = 0$, l'@eq:gmap-lines-equation diventa $(gE - eG)\,ab = 0$. Quindi le curve coordinate sono linee di curvatura, con curvature principali $e/E$ lungo $\mathbf{x}_u$ e $g/G$ lungo $\mathbf{x}_v$.

## Superfici di rotazione e il toro

Qui $e$, $f$, $g$ indicano i coefficienti della seconda forma fondamentale, quindi scriviamo la curva meridiana dell'@eq:rsf-revolution come $(\varphi(v), \psi(v))$, con $\varphi > 0$ e velocità unitaria, $\varphi'^2 + \psi'^2 = 1$.

::: example ex:gmap-revolution (Una superficie di rotazione)
La carta $\mathbf{x}(u, v) = (\varphi(v)\cos u, \ \varphi(v)\sin u, \ \psi(v))$ ha $E = \varphi^2$, $F = 0$, $G = 1$ per la @prop:ffm-revolution. Le sue derivate parziali sono $\mathbf{x}_u = (-\varphi\sin u, \varphi\cos u, 0)$ e $\mathbf{x}_v = (\varphi'\cos u, \varphi'\sin u, \psi')$, con
$$ \mathbf{x}_u \times \mathbf{x}_v = \varphi\,(\psi'\cos u, \ \psi'\sin u, \ -\varphi') , \qquad \mathbf{N} = (\psi'\cos u, \ \psi'\sin u, \ -\varphi') . $$
Da $\mathbf{x}_{uu} = (-\varphi\cos u, -\varphi\sin u, 0)$, $\mathbf{x}_{uv} = (-\varphi'\sin u, \varphi'\cos u, 0)$ e $\mathbf{x}_{vv} = (\varphi''\cos u, \varphi''\sin u, \psi'')$,
$$ e = -\varphi\,\psi' , \qquad f = 0 , \qquad g = \varphi''\psi' - \varphi'\psi'' . $$
Quindi le curvature principali sono $-\psi'/\varphi$ lungo i paralleli e $\varphi''\psi' - \varphi'\psi''$ lungo i meridiani. La seconda è meno la curvatura orientata della curva meridiana nel piano $xz$.
:::

Il toro con $\varphi = A + R\cos v$ e $\psi = R\sin v$, $A > R > 0$, non ha una curva meridiana a velocità unitaria, quindi facciamo il calcolo direttamente. La normale della sua carta è $\mathbf{N} = (\cos v\cos u, \ \cos v\sin u, \ \sin v)$, la normale esterna, e
$$ E = (A + R\cos v)^2 , \quad F = 0 , \quad G = R^2 , \qquad e = -\cos v\,(A + R\cos v) , \quad f = 0 , \quad g = -R . $$ {#eq:gmap-torus}
Le curvature principali sono $-\cos v/(A + R\cos v)$ lungo i paralleli e $-1/R$ lungo i meridiani. Il loro prodotto $\cos v / (R(A + R\cos v))$ ha il segno di $\cos v$. Quindi la metà esterna del toro è ellittica, la metà interna è iperbolica, e le due circonferenze $v = \pm\pi/2$ in cima e in fondo sono formate da punti parabolici, come mostra la @fig:gmap-point-types. Le curve asintotiche della @fig:gmap-asymptotic soddisfano l'@eq:gmap-asymptotic-equation, che qui diventa $\cos v\,(A + R\cos v)\,u'^2 + R\,v'^2 = 0$.

::: figure fig:gmap-point-types {fig=g3-gmap-point-types width=0.7}
Il toro con $A = 2$ e $R = 0.8$. La metà esterna, scura, è ellittica; la metà interna, chiara, è iperbolica; le due circonferenze in cui si incontrano sono formate da punti parabolici.
:::

## Le curvature principali al computer

::: algorithm alg:gmap-principal (Le curvature principali in una carta)
Input: una carta $\mathbf{x}$, un punto $(u, v)$ e un passo $h$.

1. Calcola $E$, $F$, $G$ come nell'@alg:ffm-coefficients, e la normale della carta $\mathbf{N}$.
2. Calcola $\mathbf{x}_{uu}$, $\mathbf{x}_{uv}$, $\mathbf{x}_{vv}$ con differenze centrali di passo $h$, ed $e$, $f$, $g$ con l'@eq:gmap-efg.
3. Sia $m = (eG - 2fF + gE)/(2(EG - F^2))$ e $d = (eg - f^2)/(EG - F^2)$, la metà della traccia e il determinante di $M^{-1}B$. Restituisci $k_{1,2} = m \pm \sqrt{\max(m^2 - d, 0)}$.
4. Per la direzione di $k_1$, prendi la riga $(r, s)$ più lunga di $B - k_1 M$; la soluzione di $(B - k_1M)\binom{a}{b} = \mathbf{0}$ è $(a, b) = (s, -r)$. In un ombelico tutte e due le righe si annullano e ogni direzione è principale. Restituisci $a\,\mathbf{x}_u + b\,\mathbf{x}_v$ normalizzato a lunghezza $1$, e il suo prodotto vettoriale con $\mathbf{N}$.
:::

::: lean alg:gmap-principal
:::

```go file=examples/G3/surface/shape.go region=second
// SecondForm returns the coefficients e = <N, x_uu>, f = <N, x_uv> and g = <N, x_vv> of the second fundamental
// form at (u, v), with the unit normal N = x_u x x_v / |x_u x x_v| and the second partial derivatives by central
// differences with the step h. The errors are of order h^2 plus rounding errors of order 1e-16 / h^2, so h near
// 1e-4 is a good choice.
func SecondForm(x Patch, u, v, h float64) (e, f, g float64) {
    n, _, _ := Normal(x, u, v, h, 0)
    c := x(u, v)
    xuu := x(u+h, v).Add(x(u-h, v)).Sub(c.Scale(2)).Scale(1 / (h * h))
    xvv := x(u, v+h).Add(x(u, v-h)).Sub(c.Scale(2)).Scale(1 / (h * h))
    xuv := x(u+h, v+h).Sub(x(u+h, v-h)).Sub(x(u-h, v+h)).Add(x(u-h, v-h)).Scale(1 / (4 * h * h))
    return n.Dot(xuu), n.Dot(xuv), n.Dot(xvv)
}
```

```go file=examples/G3/surface/shape.go region=principal
// Principal returns the principal curvatures k1 >= k2 of x at (u, v) for the normal x_u x x_v, and unit principal
// directions d1 and d2 in R^3. The curvatures are the eigenvalues of M^{-1}B, where M and B are the matrices of
// the first and the second fundamental form, and a direction for k is a nonzero solution of (B - kM)c = 0. At an
// umbilic, where B = kM, every direction is principal, and d1 is x_u / |x_u|.
func Principal(x Patch, u, v, h float64) (k1, k2 float64, d1, d2 Vec) {
    E, F, G := FirstForm(x, u, v, h)
    e, f, g := SecondForm(x, u, v, h)
    det := E*G - F*F
    H := (e*G - 2*f*F + g*E) / (2 * det) // half the trace of M^{-1}B
    K := (e*g - f*f) / det               // the determinant of M^{-1}B
    r := math.Sqrt(math.Max(H*H-K, 0))
    k1, k2 = H+r, H-r
    xu, xv := Partials(x, u, v, h)
    n, _, _ := Normal(x, u, v, h, 0)
    // The two rows of B - k1 M. Each is orthogonal to the solution c, so c is the row turned by a right angle.
    a1, b1 := e-k1*E, f-k1*F
    a2, b2 := f-k1*F, g-k1*G
    if a2*a2+b2*b2 > a1*a1+b1*b1 {
        a1, b1 = a2, b2
    }
    if a1*a1+b1*b1 < 1e-18*(e*e+f*f+g*g+1) {
        d1 = xu.Scale(1 / xu.Norm())
    } else {
        w := xu.Scale(b1).Sub(xv.Scale(a1))
        d1 = w.Scale(1 / w.Norm())
    }
    return k1, k2, d1, n.Cross(d1)
}
```

Il termine $\max(m^2 - d, 0)$ protegge da un piccolo numero negativo dovuto all'arrotondamento vicino a un ombelico, dove $m^2 - d = ((k_1 - k_2)/2)^2$ è vicino a $0$. Le seconde differenze hanno errori dell'ordine di $h^2$ dalla formula e dell'ordine di $10^{-16}/h^2$ dall'arrotondamento, quindi $h = 10^{-4}$ le bilancia intorno a $10^{-8}$. I test del pacchetto verificano la sfera unitaria ($k_1 = k_2 = -1$) e il cilindro di raggio $2$ ($0$ e $-1/2$, con la generatrice come prima direzione). Verificano anche il toro dell'@eq:gmap-torus in cinque valori di $v$, la sella $z = xy$ ($\pm 1$) e un ombelico dell'ellissoide con semiassi $3$, $2$, $1$. In tutti i casi l'accordo è di $10^{-5}$ o migliore.

::: check chk:gmap-coordinates
1. Usa l'@eq:gmap-principal-equation per trovare le curvature principali del cilindro $\mathbf{x}(u, v) = (r\cos u, r\sin u, v)$ a partire da $E$, $F$, $G$ ed $e$, $f$, $g$.
2. Sul toro dell'@eq:gmap-torus, in quali punti la curvatura normale del parallelo è uguale a quella del meridiano?
:::
