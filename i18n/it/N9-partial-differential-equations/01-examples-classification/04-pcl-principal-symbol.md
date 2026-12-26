---
title: Più variabili
source: content/N9-partial-differential-equations/01-examples-classification/04-pcl-principal-symbol.md
source_hash: "e1b96fd0"
translator: agent
reviewed_by: ""
---

In $n$ variabili un'equazione lineare di ordine $2$ è
$$ Lu = \sum_{i,j=1}^{n} a_{ij}(x) u_{x_i x_j} + \sum_{i=1}^{n} b_i(x) u_{x_i} + c(x) u = f(x) , \qquad x \in U \subseteq \mathbb{R}^n . $$ {#eq:pcl-linear-n}
Per $u \in C^2$ l'ordine delle derivate non conta, quindi possiamo sostituire $a_{ij}$ con $\frac12 (a_{ij} + a_{ji})$. D'ora in poi $a_{ij} = a_{ji}$. Il tempo può essere una delle variabili.

## Il simbolo principale

::: definition def:pcl-symbol (Simbolo principale)
Sia $L = \sum_{|\alpha| \le m} a_\alpha(x) D^\alpha$ un operatore lineare di ordine $m$ su $U$. Il suo **simbolo principale** è la funzione
$$ \sigma(x, \xi) = \sum_{|\alpha| = m} a_\alpha(x) \xi^\alpha , \qquad x \in U , \ \xi \in \mathbb{R}^n , \quad \xi^\alpha = \xi_1^{\alpha_1} \cdots \xi_n^{\alpha_n} . $$
:::

::: lean def:pcl-symbol
:::

Il simbolo sostituisce $\partial_{x_j}$ con il numero $\xi_j$ nei termini di ordine massimo. Alcuni testi usano $i \xi_j$, e questo moltiplica $\sigma$ per $i^m$. Per l'@eq:pcl-linear-n il simbolo è la forma quadratica $\sigma(x, \xi) = \sum a_{ij}(x) \xi_i \xi_j$ con matrice $M(x) = (a_{ij}(x))$. Poiché $M(x)$ è reale e simmetrica, i suoi autovalori sono reali.

::: definition def:pcl-types-n (Tipi in $n$ variabili)
Sia $n \ge 2$. In un punto $x$ siano $n_+$, $n_-$ e $n_0$ il numero di autovalori positivi, negativi e nulli di $M(x)$, contati con moltiplicità. L'@eq:pcl-linear-n è

1. ellittica in $x$ se $n_+ = n$ oppure $n_- = n$;
2. iperbolica in $x$ se $n_0 = 0$ e uno tra $n_+$ e $n_-$ vale $1$ e l'altro vale $n - 1$;
3. parabolica in $x$ se $n_0 = 1$ e gli altri $n - 1$ autovalori hanno lo stesso segno.
:::

::: lean def:pcl-types-n
:::

Per $n = 2$ il prodotto dei due autovalori è $\det M = ac - b^2$, quindi la definizione coincide con la @def:pcl-types. Per $n \ge 3$ esistono equazioni di nessuno dei tre tipi, per esempio con i segni $(+, +, -, -)$. Un operatore di ordine qualsiasi $m$ si dice ellittico in $x$ se $\sigma(x, \xi) \ne 0$ per ogni $\xi \ne 0$ reale. Per $m = 2$ e $n \ge 2$ ritrovi la parte 1, poiché una forma quadratica senza zeri reali diversi da $0$ ha segno costante.

::: remark rem:pcl-parabolic (Il termine di ordine 1 nel caso parabolico)
L'equazione del calore $k \Delta u - u_t = 0$ ha autovalori $k, \dots, k, 0$. L'equazione $u_{xx} = 0$ nelle variabili $(x, t)$ ha anch'essa i segni $(+, 0)$. Per escluderla, molti testi chiedono anche che compaia la derivata di ordine $1$ nella direzione dell'autovalore nullo.
:::

::: proposition prop:pcl-sylvester (I numeri dei segni e le forme normali) {lean="none: Mathlib has no Sylvester law of inertia for real quadratic forms with the numbers of positive and negative eigenvalues"}
1. Un cambio di variabili $y = y(x)$ di classe $C^2$ con matrice jacobiana invertibile non cambia $n_+$, $n_-$ e $n_0$ in un punto.
2. Se gli $a_{ij}$ sono costanti, esiste un cambio di variabili lineare invertibile che porta l'@eq:pcl-linear-n nella forma
$$ v_{y_1 y_1} + \dots + v_{y_p y_p} - v_{y_{p+1} y_{p+1}} - \dots - v_{y_{p+q} y_{p+q}} + \text{termini di ordine al più } 1 = f , $$
con $p = n_+$ e $q = n_-$.
:::

::: proof
Parte 1. Come nella Sezione 1.3, la regola della catena dà la nuova matrice $J M J^{\mathsf T}$, dove $J = (\partial y_k / \partial x_i)$. Questa è la matrice della stessa forma quadratica in un'altra base. Per il teorema d'inerzia di Sylvester (@thm:form-sylvester) i numeri di quadrati positivi, negativi e nulli non dipendono dalla base. In una base ortonormale di autovettori sono $n_+$, $n_-$ e $n_0$.

Parte 2. Per il @thm:spectral-real, $M = O \Lambda O^{\mathsf T}$ con $O$ matrice ortogonale e $\Lambda = \operatorname{diag}(\lambda_1, \dots, \lambda_n)$. Ordina gli autovalori con i positivi per primi e i nulli per ultimi. Sia $s_k = |\lambda_k|^{-1/2}$ se $\lambda_k \ne 0$ e $s_k = 1$ se $\lambda_k = 0$. Con $S = \operatorname{diag}(s_k)$ e $y = S O^{\mathsf T} x$ la nuova matrice è $S O^{\mathsf T} M O S = S \Lambda S$, che ha elementi $1$, $-1$ e $0$ sulla diagonale. Le derivate seconde di $y$ sono $0$.
:::

Quando i coefficienti dipendono da $x$, la parte 2 funziona solo in un punto. Per $n \ge 3$ in generale nessun cambio di variabili dà la forma normale in tutto un intorno di un punto.

::: example ex:pcl-three (Un simbolo in tre variabili)
Moltiplica $u_{xy} + u_{yz} + u_{zx} = 0$ in $\mathbb{R}^3$ per $2$. Allora
$$ M = \begin{bmatrix} 0 & 1 & 1 \\ 1 & 0 & 1 \\ 1 & 1 & 0 \end{bmatrix} . $$
La matrice $M + I$ ha tutti gli elementi uguali a $1$, quindi ha l'autovalore $3$ con autovettore $(1, 1, 1)$ e l'autovalore $0$ con moltiplicità $2$. Quindi $M$ ha autovalori $2, -1, -1$ e l'equazione è iperbolica. Nelle coordinate $(\tau, y_2, y_3)$ di una base ortonormale con primo vettore $\frac{1}{\sqrt 3}(1, 1, 1)$ l'equazione diventa $2 v_{\tau\tau} - v_{y_2 y_2} - v_{y_3 y_3} = 0$. È un'equazione delle onde con il tempo $\tau$ e la velocità $1/\sqrt 2$.
:::

## Superfici caratteristiche

Sia $S = \{ x \in U : \varphi(x) = 0 \}$ con $\varphi \in C^2(U)$ e $\nabla \varphi \ne 0$ su $S$. La normale a $S$ in un punto $x$ è $\nu = \nabla \varphi(x) / |\nabla \varphi(x)|$.

::: definition def:pcl-characteristic-surface (Superficie caratteristica)
Sia $L$ un operatore lineare di ordine $m$ con simbolo principale $\sigma$. La superficie $S$ è caratteristica per $L$ in un punto $x \in S$ se $\sigma(x, \nabla \varphi(x)) = 0$. È una **superficie caratteristica** se questo vale in ogni punto di $S$, e non caratteristica se non vale in nessun punto.
:::

::: lean def:pcl-characteristic-surface
:::

Poiché $\sigma(x, s\xi) = s^m \sigma(x, \xi)$, conta solo la direzione della normale, non la funzione $\varphi$.

::: example ex:pcl-characteristic-models (Le equazioni modello)
Un operatore ellittico non ha superfici caratteristiche, per definizione. Per l'operatore del calore $\partial_t - k\Delta$ il simbolo è $-k |\xi|^2$ dove $\xi$ è la parte della normale nelle direzioni dello spazio. È $0$ solo per $\xi = 0$, quindi le superfici caratteristiche sono i pezzi dei piani $t = \text{const}$. Per l'operatore delle onde $\partial_t^2 - c^2 \Delta$ la condizione è $\varphi_t^2 = c^2 |\nabla \varphi|^2$. I piani $\omega \cdot x - ct = \text{const}$ con $|\omega| = 1$ la soddisfano, e anche i coni $|x - x_0| = \pm c(t - t_0)$ senza il vertice.
:::

I dati di Cauchy di $u$ su $S$ sono $u$ e la sua derivata normale $\partial_\nu u = \nabla u \cdot \nu$ su $S$. Insieme all'equazione determinano le derivate seconde di $u$ su $S$?

::: proposition prop:pcl-cauchy-data (Dati di Cauchy e derivate seconde) {lean="none: Mathlib has no Cauchy data on a hypersurface and no computation of second derivatives from them"}
Siano i coefficienti dell'@eq:pcl-linear-n e $f$ continui vicino a un punto $P$ di $S$.

1. Sia $S$ non caratteristica in $P$, e siano $u$ e $w$ soluzioni di classe $C^2$ in un intorno di $P$ con gli stessi dati di Cauchy su $S$. Allora tutte le loro derivate seconde in $P$ sono uguali.
2. Se $S$ è caratteristica in $P$, esiste una funzione $z$ di classe $C^2$ con dati di Cauchy nulli su $S$ e $(Lz)(P) = 0$, ma con derivate seconde in $P$ non tutte nulle. Quindi i dati e l'equazione in $P$ non determinano le derivate seconde in questo punto.
:::

::: proof
Diamo la dimostrazione per il piano $S = \{ x_n = 0 \}$. L'@exr:pcl-cauchy-data tratta una superficie curva.

Parte 1. Sia $z = u - w$. Allora $z = 0$ e $z_{x_n} = 0$ su $S$. Le derivate lungo $S$ di queste due funzioni sono $0$, quindi $z_{x_i} = 0$ su $S$ per ogni $i$. Inoltre $z_{x_i x_j} = 0$ su $S$ per ogni coppia $(i, j)$ eccetto $(n, n)$. L'equazione $Lz = 0$ in $P$ diventa $a_{nn}(P) z_{x_n x_n}(P) = 0$. Qui $a_{nn}(P) = \sigma(P, e_n) \ne 0$, dove $e_n$ è la normale a $S$. Quindi $z_{x_n x_n}(P) = 0$.

Parte 2. Sia $z = x_n^2$. Allora $z = z_{x_n} = 0$ su $S$, e $(Lz)(P) = 2 a_{nn}(P) = 2\sigma(P, e_n) = 0$, ma $z_{x_n x_n} = 2$.
:::

Nella parte 2 l'equazione è una condizione sui dati. Per l'equazione del calore su $t = 0$ i dati $u(x, 0) = g(x)$ e $u_t(x, 0) = h(x)$ devono soddisfare $h = k \Delta g$. Per l'equazione delle onde su $t = 0$ entrambi i dati sono liberi.

::: check chk:pcl-symbol
1. Trova il tipo di $u_{xx} + u_{yy} + 2 u_{zz} + 4 u_{xy} = 0$ in $\mathbb{R}^3$.
2. La retta $y = 0$ è caratteristica per l'equazione di Tricomi $y u_{xx} + u_{yy} = 0$?
3. Qual è il simbolo principale dell'operatore della piastra $\partial_t^2 + \Delta^2$? Quali piani sono caratteristici?
:::
