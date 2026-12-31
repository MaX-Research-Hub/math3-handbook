---
title: La derivata di exp
source: content/G12-lie-groups/02-exponential-map/03-gexp-derivative.md
source_hash: "1df36bff"
translator: agent
reviewed_by: ""
---

Per una curva di matrici la regola della catena suggerisce $\frac{d}{dt} e^{X(t)} = e^{X(t)} X'(t)$. Questo in generale è falso, perché $X(t)$ e $X'(t)$ non necessariamente commutano. La formula corretta contiene le parentesi di Lie di $X$ con $X'$.

## La velocità a sinistra

La velocità $g'(t)$ di una curva in $G$ appartiene allo spazio tangente in $g(t)$. La riportiamo in $e$ con una traslazione a sinistra. La [velocità a sinistra]{.idx} di $g$ è la curva $g^{-1} g' = d(L_{g(t)^{-1}}) \, g'(t)$ in $\mathfrak{g}$. Per un gruppo di matrici è il prodotto delle matrici $g(t)^{-1}$ e $g'(t)$.

::: lemma lem:gexp-left-velocity (Regole per la velocità a sinistra) {lean="none: the statement uses the left velocity of a curve in a Lie group, which this library has not defined yet"}
Siano $g$ e $h$ curve lisce in $G$, definite sullo stesso intervallo.

1. La velocità a sinistra di $gh$ è $\operatorname{Ad}(h^{-1})(g^{-1} g') + h^{-1} h'$.
2. La velocità a sinistra di $g^{-1}$ è $-\operatorname{Ad}(g)(g^{-1} g')$.
3. Se $g$ e $h$ hanno la stessa velocità a sinistra e $g(t_0) = h(t_0)$ per un dato $t_0$, allora $g = h$.
:::

::: proof
1. La derivata del prodotto dà $(gh)' = d(R_h) g' + d(L_g) h'$. Si applica $d(L_{(gh)^{-1}}) = d(L_{h^{-1}}) \, d(L_{g^{-1}})$. Il secondo termine diventa $h^{-1} h'$. Le traslazioni a sinistra e a destra commutano, quindi il primo termine diventa $d(L_{h^{-1}}) \, d(R_h) (g^{-1} g')$. Questo è $\operatorname{Ad}(h^{-1})(g^{-1} g')$.
2. La curva $g g^{-1}$ è costante. Per la parte 1, $0 = \operatorname{Ad}(g)(g^{-1} g') + u$, dove $u$ è la velocità a sinistra di $g^{-1}$.
3. Per le parti 1 e 2 la velocità a sinistra di $g h^{-1}$ è $\operatorname{Ad}(h)(g^{-1} g') - \operatorname{Ad}(h)(h^{-1} h') = 0$. Quindi $g h^{-1}$ è costante. Il suo valore in $t_0$ è $e$.
:::

## La formula

Sia $\beta$ la serie di potenze
$$ \beta(z) = \frac{1 - e^{-z}}{z} = \sum_{k \ge 0} \frac{(-1)^k z^k}{(k + 1)!} = 1 - \frac{z}{2} + \frac{z^2}{6} - \frac{z^3}{24} + \cdots . $$ {#eq:gexp-beta}
Converge per ogni $z \in \mathbb{C}$, con $\beta(0) = 1$. Per un'applicazione lineare $A \colon \mathfrak{g} \to \mathfrak{g}$ scriviamo $\beta(A)$ per la somma della serie in $A$. Il quoziente $(1 - e^{-A})/A$ è un modo di indicarla, e $A$ non deve essere invertibile.

::: theorem thm:gexp-derivative (La derivata dell'applicazione esponenziale) {lean="none: Mathlib has no exponential map of a Lie group"}
Sia $X(t)$ una curva liscia in $\mathfrak{g}$. La velocità a sinistra di $\exp X(t)$ è
$$ \beta(\operatorname{ad} X) \, X' = X' - \tfrac{1}{2} [X, X'] + \tfrac{1}{6} [X, [X, X']] - \cdots . $$ {#eq:gexp-derivative}
Quindi la **derivata dell'applicazione esponenziale** in $X \in \mathfrak{g}$ è $d\exp_X = d(L_{\exp X}) \circ \beta(\operatorname{ad} X)$.
:::

::: proof
Per $Z \in \mathfrak{g}$ sia $\Lambda(Z) = d(L_{\exp(-Z)}) \circ d\exp_Z$, un'applicazione lineare da $\mathfrak{g}$ a $\mathfrak{g}$. Dipende continuamente da $Z$, e $\Lambda(0) = 1$ per la @prop:lgp-exp-local. La velocità a sinistra di $\exp Z(t)$ è $\Lambda(Z) Z'$. Dobbiamo dimostrare che $\Lambda(X) = \beta(\operatorname{ad} X)$.

Fissa $t$ e un intero $m \ge 1$, e sia $h = \exp(X/m)$. La sua velocità a sinistra è $u = \Lambda(X/m) X'/m$. Ora $\exp X = h^m$. La parte 1 del @lem:gexp-left-velocity, usata $m - 1$ volte, dà la velocità a sinistra di $h^m$:
$$ \Lambda(X) X' = \sum_{i = 0}^{m - 1} \operatorname{Ad}(h^{-i}) u = \frac{1}{m} \sum_{i = 0}^{m - 1} e^{-(i/m) \operatorname{ad} X} \, \Lambda(X/m) X' , $$
poiché $\operatorname{Ad}(h^{-i}) = e^{-(i/m) \operatorname{ad} X}$ per l'@eq:gexp-ad. Si faccia tendere $m \to \infty$. Allora $\Lambda(X/m) X' \to X'$, e la somma è una somma di Riemann con termini limitati. Quindi
$$ \Lambda(X) X' = \int_0^1 e^{-s \operatorname{ad} X} X' \, ds = \sum_{k \ge 0} \frac{(-1)^k}{(k + 1)!} (\operatorname{ad} X)^k X' = \beta(\operatorname{ad} X) X' . $$
:::

Una variazione di $X$ agisce su ognuno dei $m$ fattori di $h^m$, i fattori alla sua destra lo coniugano, e l'integrale è la media di queste coniugate. Se riportiamo la velocità in $e$ con una traslazione a destra, dobbiamo applicare $\operatorname{Ad}(\exp X) = e^{\operatorname{ad} X}$ all'@eq:gexp-derivative. Il risultato è
$$ \frac{e^{\operatorname{ad} X} - 1}{\operatorname{ad} X} \, X' = X' + \tfrac{1}{2} [X, X'] + \tfrac{1}{6} [X, [X, X']] + \cdots . $$ {#eq:gexp-right-derivative}

::: pitfall pit:gexp-chain-rule (La regola della catena per exp)
La formula $\frac{d}{dt} e^{X(t)} = e^{X(t)} X'(t)$ vale se $[X(t), X'(t)] = 0$, per esempio per $X(t) = tA$. In generale c'è una correzione (@fig:gexp-derivative), e il suo segno dipende dal lato verso cui si riporta la velocità.
:::

::: figure fig:gexp-derivative {fig=g12-gexp-derivative width=1.0}
Una curva nell'algebra di Lie delle applicazioni $x \mapsto ax + b$ (a sinistra) e la sua immagine con $\exp$ (a destra). Le coordinate $x$ e $a$ puntano verso l'alto. Nel punto segnato la freccia piena a destra è la velocità di $\exp X(t)$. La freccia tratteggiata è $d(L_{\exp X}) X'$, che la regola della catena sbagliata darebbe.
:::

## Dove exp non è un diffeomorfismo locale

::: corollary cor:gexp-regular (Punti regolari dell'applicazione esponenziale) {lean="none: Mathlib has no exponential map of a Lie group"}
Sia $X \in \mathfrak{g}$. L'applicazione $\exp$ è un diffeomorfismo locale in $X$ esattamente quando nessun autovalore di $\operatorname{ad} X$ su $\mathfrak{g} \otimes \mathbb{C}$ è $2\pi i k$ con $k$ intero $k \ne 0$.
:::

::: proof
Per il teorema e il teorema della funzione inversa (@thm:tgt-inverse-function), $\exp$ è un diffeomorfismo locale in $X$ esattamente quando $\beta(\operatorname{ad} X)$ è invertibile. Su $\mathbb{C}$ esiste una base in cui $\operatorname{ad} X$ è triangolare superiore, con i suoi autovalori $\lambda_1, \dots, \lambda_n$ sulla diagonale. Allora $\beta(\operatorname{ad} X)$ è triangolare superiore con diagonale $\beta(\lambda_1), \dots, \beta(\lambda_n)$. Qui $\beta(0) = 1$, e per $\lambda \ne 0$ si ha $\beta(\lambda) = 0$ esattamente quando $e^{-\lambda} = 1$.
:::

::: example ex:gexp-axb (Le applicazioni $ax + b$)
Sia $G$ il gruppo delle applicazioni $x \mapsto ax + b$ con $a > 0$, e si scriva $(x, y)$ per l'elemento $x \, \partial/\partial a + y \, \partial/\partial b$ di $\mathfrak{g} = T_{(1, 0)} G$. Per l'@eq:lgp-affine il sottogruppo a un parametro $(a(t), b(t))$ di $(x, y)$ soddisfa $a' = ax$ e $b' = ay$. Quindi $a = e^{tx}$, e
$$ \exp(x, y) = \Big( e^x, \; y \, \frac{e^x - 1}{x} \Big) , $$ {#eq:gexp-axb}
dove il quoziente vale $1$ in $x = 0$. La parentesi è $[(x, y), (x', y')] = (0, xy' - yx')$ (@ex:gliea-ad-affine), quindi $\operatorname{ad}(x, y)$ ha autovalori $0$ e $x$. Sono reali, quindi $\exp$ è un diffeomorfismo locale dappertutto.
:::

::: example ex:gexp-su2 (Sfere in $\mathfrak{su}(2)$)
Si prenda la base $X_1, X_2, X_3$ di $\mathfrak{su}(2)$ con le parentesi @eq:lgp-so3-brackets, e sia $X = \sum a_i X_i$ con $\theta = |\mathbf{a}| > 0$. Allora $\operatorname{ad} X$ è l'applicazione $\mathbf{y} \mapsto \mathbf{a} \times \mathbf{y}$, con autovalori $0$ e $\pm i\theta$. Quindi $\exp$ non è un diffeomorfismo locale esattamente sulle sfere $\theta = 2\pi k$ con $k = 1, 2, \dots$. La matrice soddisfa $X^2 = -\frac{\theta^2}{4} I$, e la serie di $e^X$ dà
$$ \exp X = \cos\tfrac{\theta}{2} \, I + \tfrac{2}{\theta} \sin\tfrac{\theta}{2} \, X . $$ {#eq:gexp-su2}
L'intera sfera $\theta = 2\pi$ va nel punto $-I$ (@fig:gexp-singular). I vettori lungo la sfera stanno nel nucleo di $d\exp_X$. Il raggio per $X$ fa parte di un sottogruppo a un parametro, che ha velocità diversa da $0$. Quindi $d\exp_X$ ha rango $1$ lì. Sulla palla aperta $\theta < 2\pi$ l'applicazione è una biiezione su $SU(2) \setminus \{-I\}$. La traccia di $g = \exp X$ dà $\theta$. La matrice $g - \cos\tfrac{\theta}{2} \, I$ è antihermitiana con traccia $0$, e per l'@eq:gexp-su2 dà $X$. Poiché è un diffeomorfismo locale in ogni punto della palla, è un diffeomorfismo.
:::

::: figure fig:gexp-singular {fig=g12-gexp-singular width=1.0}
(a) Una sezione di $\mathfrak{su}(2)$ per $0$, con le sfere di raggio $2\pi$ e $4\pi$ su cui $\exp$ ha rango $1$. (b) La traccia di $\exp X$ su un raggio da $0$. La prima sfera va in $-I$ e la seconda in $I$.
:::

Il gruppo $SO(3)$ ha la stessa algebra di Lie, quindi la sua applicazione esponenziale ha le stesse sfere problematiche. Lì la sfera $\theta = 2\pi$ va in $I$. Sulla sfera $\theta = \pi$ l'applicazione $\exp \colon \mathfrak{so}(3) \to SO(3)$ è un diffeomorfismo locale, sebbene $\hat{\mathbf{a}}$ e $-\hat{\mathbf{a}}$ abbiano la stessa immagine.

::: check chk:gexp-derivative
1. Sia $X(t) = X_0 + tY$ con $[X_0, Y] = 0$. Qual è la velocità a sinistra di $\exp X(t)$?
2. Trova gli autovalori di $\operatorname{ad} H$ per $H = \operatorname{diag}(1, -1)$ in $\mathfrak{sl}(2, \mathbb{R})$. $\exp$ è un diffeomorfismo locale in $\pi(E - F)$?
3. Per quali $\theta > 0$ la sfera di raggio $\theta$ in $\mathfrak{su}(2)$ ha immagine un singolo punto?
:::
