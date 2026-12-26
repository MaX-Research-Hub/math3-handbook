---
title: Il calcolo funzionale continuo
source: content/N7-functional-analysis/11-banach-algebras/06-gelf-functional-calculus.md
source_hash: "3018aeae"
translator: agent
reviewed_by: ""
---

Una matrice normale $T$ è $\sum_j \lambda_j P_j$, con i suoi autovalori distinti $\lambda_j$ e le proiezioni ortogonali $P_j$ sugli autospazi (@thm:spec-complex). Per ogni funzione $f$ sugli autovalori, A2 pone allora $f(T) = \sum_j f(\lambda_j) P_j$. Questa sezione definisce $f(T)$ per un operatore normale $T$ su uno spazio di Hilbert $H \ne \{0\}$ e per ogni funzione continua $f$ su $\sigma(T)$. In questa sezione $\sigma(T)$ è lo spettro in $B(H)$, e $u(z) = z$ è la funzione identità.

## Lo spettro in una sottoalgebra

Lo spettro di $T$ in $C^*(T)$ potrebbe essere più grande del suo spettro in $B(H)$, come per $e_1$ in $\ell^1(\mathbb{N})$ e in $\ell^1(\mathbb{Z})$. Per le C\*-algebre questo non accade.

::: lemma lem:gelf-permanence (Lo spettro in una C*-sottoalgebra)
Sia $B$ una sottoalgebra chiusa di $B(H)$ che contiene $I$ e contiene $T^*$ per ogni $T \in B$. Se $b \in B$ ha un inverso in $B(H)$, allora $b^{-1} \in B$. Quindi lo spettro di $b$ in $B$ è $\sigma(b)$.
:::

::: proof
Supponi prima che $b$ sia autoaggiunto. $B$ è una C\*-algebra, quindi lo spettro di $b$ in $B$ è reale, per la @prop:gelf-self-adjoint-real. Dunque i punti $z_n = i / n$ hanno inversi $(z_n - b)^{-1}$ in $B$. Per $n \to \infty$ questi tendono a $(-b)^{-1}$ in $B(H)$, per la parte 3 della @prop:gelf-units-open. $B$ è chiusa, quindi $(-b)^{-1} \in B$ e $b^{-1} \in B$. Per un $b$ generico, l'operatore $b^* b$ è autoaggiunto e ha un inverso in $B(H)$, dunque $(b^* b)^{-1} \in B$. Allora $b^{-1} = (b^* b)^{-1} b^* \in B$.
:::

::: lean lem:gelf-permanence
:::

## Il teorema

::: theorem thm:gelf-functional-calculus (Calcolo funzionale continuo)
Sia $T \in B(H)$ normale. Esiste una sola applicazione $f \mapsto f(T)$ da $C(\sigma(T))$ a $B(H)$ lineare e moltiplicativa che soddisfa
$$ \overline{f}(T) = f(T)^* , \qquad \lVert f(T) \rVert = \max_{z \in \sigma(T)} |f(z)| , \qquad 1(T) = I , \qquad u(T) = T . $$
La sua immagine è $C^*(T)$. Per un polinomio $p(z) = \sum_{j, k} c_{j k} z^j \overline{z}^k$, $p(T) = \sum_{j, k} c_{j k} T^j (T^*)^k$.
:::

::: proof
Sia $B = C^*(T)$. È una C\*-algebra commutativa, e per il @thm:gelf-naimark la sua trasformata di Gelfand $\Gamma$ è una biiezione di $B$ su $C(\Delta(B))$ che conserva norme, prodotti e involuzione. Poni $\Phi(\varphi) = \varphi(T)$ per $\varphi \in \Delta(B)$. Questa è la trasformata di $T$, quindi $\Phi$ è continua, e la sua immagine è lo spettro di $T$ in $B$ (@thm:gelf-transform). Per il @lem:gelf-permanence questa immagine è $\sigma(T)$. Se $\varphi(T) = \psi(T)$, allora $\varphi(T^*) = \psi(T^*)$ per il @thm:gelf-naimark. Quindi $\varphi$ e $\psi$ coincidono sui polinomi in $T$ e $T^*$, che sono densi in $B$, e $\varphi = \psi$. Per il @thm:tcpt-homeomorphism, $\Phi$ è un omeomorfismo di $\Delta(B)$ su $\sigma(T)$.

Poni $f(T) = \Gamma^{-1}(f \circ \Phi)$. L'applicazione $f \mapsto f \circ \Phi$ è una biiezione di $C(\sigma(T))$ su $C(\Delta(B))$ che conserva norme, prodotti e coniugio. Quindi $f \mapsto f(T)$ ha tutte le proprietà enunciate, con immagine $B$. Poiché $u \circ \Phi = \Gamma(T)$, si ha $u(T) = T$, e $\overline{u}(T) = T^*$ dà la formula per $p(T)$.

Due applicazioni con queste proprietà coincidono su ogni polinomio $p$ in $z$ e $\overline{z}$. Questi polinomi formano una sottoalgebra autoaggiunta di $C(\sigma(T))$ che contiene le costanti e separa i punti, poiché contiene $u$. Per il @lem:gelf-complex-sw sono densi. Le due applicazioni conservano le norme, quindi coincidono su $C(\sigma(T))$.
:::

::: lean thm:gelf-functional-calculus
:::

L'applicazione $f \mapsto f(T)$ è il **calcolo funzionale continuo** di $T$. Per un polinomio $p$ solo in $z$, $p(T)$ è l'operatore della @prop:sptr-polynomial-mapping. Per un $T$ compatto autoaggiunto, il Capitolo 10 ha definito $f(T)$ con l'@eq:cst-function. Quell'applicazione è lineare e moltiplicativa, poiché $f(T) g(T)$ e $(f g)(T)$ coincidono su ogni $e_n$ e su $\ker T$. Manda $1$ in $I$ e $u$ in $T$, e soddisfa $\lVert f(T) \rVert \le \max |f|$. Quindi coincide con la nostra sui polinomi, e poi su $C(\sigma(T))$ per il @lem:gelf-complex-sw.

::: proposition prop:gelf-spectral-mapping (Applicazione spettrale)
Sia $T \in B(H)$ normale, e sia $f \in C(\sigma(T))$.

1. $f(T)$ è normale, e $\sigma(f(T)) = f(\sigma(T))$.
2. Per ogni $g \in C(f(\sigma(T)))$, $(g \circ f)(T) = g(f(T))$.
:::

::: proof
Per la parte 1, $f(T)$ commuta con $f(T)^* = \overline{f}(T)$, poiché $f \overline{f} = \overline{f} f$. Per il @lem:gelf-permanence lo spettro di $f(T)$ è il suo spettro in $C^*(T)$. L'applicazione del @thm:gelf-functional-calculus è un isomorfismo di algebre da $C(\sigma(T))$ su $C^*(T)$, quindi $z - f(T)$ è invertibile in $C^*(T)$ esattamente quando $z - f$ è invertibile in $C(\sigma(T))$. Questo vale esattamente quando $z - f$ non ha zeri, cioè quando $z \notin f(\sigma(T))$.

Per la parte 2, il secondo membro è il calcolo funzionale dell'operatore normale $f(T)$, il cui spettro è $f(\sigma(T))$ per la parte 1. Il primo membro, come applicazione in $g$, è lineare e moltiplicativa, manda $\overline{g}$ nell'aggiunto, $1$ in $I$ e $u$ in $f(T)$, e ha la norma $\max_{\sigma(T)} |g \circ f| = \max_{f(\sigma(T))} |g|$. Per l'unicità nel @thm:gelf-functional-calculus, le due applicazioni coincidono.
:::

::: lean prop:gelf-spectral-mapping
:::

## Radici quadrate

Un operatore autoaggiunto $T \in B(H)$ è [[positive-operator|positivo]] se $\langle x, T x \rangle \ge 0$ per ogni $x \in H$. Per il @thm:sptr-self-adjoint, il suo spettro è allora contenuto in $[0, \infty)$, poiché l'estremo inferiore di $\langle x, T x \rangle$ sui vettori unitari è il suo punto minimo. Viceversa, un operatore autoaggiunto con spettro in $[0, \infty)$ è positivo, per lo stesso teorema. Per le matrici, il @thm:spec-square-root ha dato un'unica radice quadrata positiva. Il calcolo funzionale la dà per ogni operatore positivo.

::: proposition prop:gelf-square-root (Radici quadrate e decomposizione polare)
1. Sia $T \in B(H)$ positivo. Esiste un unico $R \in B(H)$ positivo con $R^2 = T$, cioè $R = f(T)$ con $f(t) = \sqrt{t}$. Scriviamo $R = \sqrt{T}$.
2. Sia $T \in B(H)$, e sia $|T| = \sqrt{T^* T}$. Allora $\lVert |T| x \rVert = \lVert T x \rVert$ per ogni $x$, e $T = U |T|$ per un operatore $U$ che conserva la norma sulla chiusura dell'immagine di $|T|$ e vale $0$ sul suo complemento ortogonale.
3. Se $T$ nella parte 2 ha un inverso in $B(H)$, allora $U = T |T|^{-1}$ è unitario.
:::

::: proof
Per la parte 1, $f$ è reale e continua su $\sigma(T) \subseteq [0, \infty)$, quindi $R = f(T)$ è autoaggiunto e $R^2 = (f^2)(T) = u(T) = T$. Per la @prop:gelf-spectral-mapping, $\sigma(R) = f(\sigma(T)) \subseteq [0, \infty)$, quindi $R$ è positivo. Sia $Q$ positivo con $Q^2 = T$. Allora $T = g(Q)$ con $g(s) = s^2$, e $f \circ g$ è l'identità su $\sigma(Q) \subseteq [0, \infty)$. La parte 2 della @prop:gelf-spectral-mapping dà $\sqrt{T} = f(g(Q)) = (f \circ g)(Q) = Q$.

Per la parte 2, $T^* T$ è autoaggiunto e positivo, poiché $\langle x, T^* T x \rangle = \lVert T x \rVert^2$. Allora
$$ \lVert |T| x \rVert^2 = \langle |T| x, |T| x \rangle = \langle x, |T|^2 x \rangle = \langle x, T^* T x \rangle = \lVert T x \rVert^2 . $$
Quindi $U(|T| x) = T x$ è ben definito sull'immagine di $|T|$ e lì conserva la norma. Si estende per continuità alla chiusura $L$ dell'immagine. Poni $U = 0$ su $L^\perp$. Allora $U |T| = T$.

Per la parte 3, $T^* T$ ha un inverso, quindi $0 \notin \sigma(T^* T)$ e $0 \notin \sigma(|T|) = f(\sigma(T^* T))$. Quindi $|T|$ ha un inverso, $L = H$, e $U = T |T|^{-1}$ conserva la norma su $H$. Quindi $U^* U = I$. Poiché $U$ ha un inverso, $U^* = U^{-1}$, e $U$ è unitario.
:::

::: lean prop:gelf-square-root
:::

Questa è la decomposizione polare $T = U |T|$ del @thm:spec-polar, ora per operatori. Se $T$ non ha inverso, $U$ può non essere unitario: per lo shift a destra $S$ su $\ell^2$ (con gli indici da $1$, come nel Capitolo 3), $S^* S = I$ per la @prop:bop-shift-isometry, quindi $|S| = I$ e $U = S$.

::: example ex:gelf-matrix-root (Una radice quadrata tramite il calcolo funzionale)
Sia $T$ la matrice reale simmetrica con righe $(5, 2)$ e $(2, 2)$. I suoi autovalori sono $6$ e $1$, con autovettori unitari $\frac{1}{\sqrt5}(2, 1)$ e $\frac{1}{\sqrt5}(1, -2)$. Quindi $\sigma(T) = \{1, 6\}$, e $f(T) = f(6) P_1 + f(1) P_2$ con le proiezioni $P_1 = \frac15 \begin{pmatrix} 4 & 2 \\ 2 & 1 \end{pmatrix}$ e $P_2 = \frac15 \begin{pmatrix} 1 & -2 \\ -2 & 4 \end{pmatrix}$. Per $f(t) = \sqrt{t}$,
$$ \sqrt{T} = \frac15 \begin{pmatrix} 4 \sqrt6 + 1 & 2 \sqrt6 - 2 \\ 2 \sqrt6 - 2 & \sqrt6 + 4 \end{pmatrix} \approx \begin{pmatrix} 2.1596 & 0.5798 \\ 0.5798 & 1.2899 \end{pmatrix} . $$
:::

La @fig:gelf-functional-calculus mostra l'esempio. Le matrici $T$ e $\sqrt{T}$ hanno gli stessi autovettori, e gli autovalori di $\sqrt{T}$ sono i valori di $\sqrt{t}$ su $\sigma(T)$.

::: figure fig:gelf-functional-calculus {fig=n7-gelf-functional-calculus width=0.95}
A sinistra: il grafico di $\sqrt{t}$, con lo spettro $\{1, 6\}$ della matrice $T$ dell'@ex:gelf-matrix-root sull'asse e, sopra, i valori $1$ e $\sqrt6$. A destra: la circonferenza unitaria e le sue immagini tramite $T$ e tramite $\sqrt{T}$, due ellissi con gli stessi assi lungo gli autovettori di $T$.
:::

Per una matrice simmetrica $2 \times 2$ positiva, il procedimento dell'@ex:gelf-matrix-root è un algoritmo.

::: algorithm alg:gelf-sqrt (La radice quadrata di una matrice $2 \times 2$ positiva)
1. in ingresso una matrice reale simmetrica $T$ con righe $(p, b)$ e $(b, q)$
2. calcola gli autovalori $\lambda_{1, 2} = \frac{p + q}{2} \pm \sqrt{(p - q)^2/4 + b^2}$; se $\lambda_2 < 0$, segnala che $T$ non è positiva
3. calcola un autovettore unitario $v = (\cos \theta, \sin \theta)$ per $\lambda_1$, con $\theta = \frac12 \operatorname{atan2}(2 b, p - q)$
4. restituisci $\sqrt{\lambda_1} \, v v^{T} + \sqrt{\lambda_2} \, (I - v v^{T})$
:::

```go file=examples/N7/gelfand/gelfand.go region=sqrt
p, q, b := t[0][0], t[1][1], t[0][1]
m, d := (p+q)/2, math.Hypot((p-q)/2, b)
l1, l2 := m+d, m-d
if l2 < 0 {
    return Mat2{}, ErrNotPositive
}
// a unit eigenvector (c, s) for l1
theta := 0.5 * math.Atan2(2*b, p-q)
c, s := math.Cos(theta), math.Sin(theta)
f1, f2 := math.Sqrt(l1), math.Sqrt(l2)
// f(T) = f(l1) P1 + f(l2) P2 with P1 = v v^T and P2 = I - P1
return Mat2{
    {f1*c*c + f2*s*s, (f1 - f2) * c * s},
    {(f1 - f2) * c * s, f1*s*s + f2*c*c},
}, nil
```

Il pacchetto calcola anche $\sqrt{T}$ tramite l'iterazione $X \mapsto \frac12 (X + X^{-1} T)$ a partire da $X = I$. Dopo $8$ passi, per la matrice dell'@ex:gelf-matrix-root, i due risultati coincidono con gli elementi esatti a meno di $10^{-14}$.

## Il teorema spettrale

Per una matrice, $f(T) = \sum_j f(\lambda_j) P_j$ usa solo i valori di $f$ sullo spettro e le proiezioni $P_j$. Per un operatore come la moltiplicazione $M$ su $L^2[0, 1]$, lo spettro $[0, 1]$ non ha autovalori, e la somma diventa un integrale. Il teorema spettrale scrive un operatore autoaggiunto limitato come $T = \int_{\sigma(T)} \lambda \, dE(\lambda)$, con una misura $E$ sugli insiemi di Borel di $\sigma(T)$ i cui valori sono proiezioni ortogonali. Così $f(T)$ si estende alle funzioni di Borel limitate $f$. N12 lo dimostra, e poi il teorema per operatori autoaggiunti non limitati.

::: check chk:gelf-functional-calculus
1. Per la matrice $T$ dell'@ex:gelf-matrix-root, trova $f(T)$ per $f(t) = 1/t$, e verifica che è $T^{-1}$.
2. Sia $T$ normale con $\sigma(T) \subseteq \mathbb{R}$. Usa il @thm:gelf-functional-calculus per dimostrare che $T$ è autoaggiunto.
3. Trova $|T|$ e $U$ nella parte 2 della @prop:gelf-square-root per lo shift a sinistra $S^*$ su $\ell^2$.
:::
