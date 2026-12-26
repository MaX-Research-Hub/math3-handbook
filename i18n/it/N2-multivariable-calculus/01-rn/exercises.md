---
title: Esercizi
source: content/N2-multivariable-calculus/01-rn/exercises.md
source_hash: "5c2c657a"
translator: agent
reviewed_by: ""
---

::: exercise exr:rn-norms-practice {level=1}
Siano $\mathbf{x} = (1, -2, 0, 2)$ e $\mathbf{y} = (3, 0, -1, 1)$ in $\mathbb{R}^4$.

1. Calcola $\lVert \mathbf{x} \rVert$, $\lVert \mathbf{x} \rVert_1$ e $\lVert \mathbf{x} \rVert_\infty$, e lo stesso per $\mathbf{y}$.
2. Calcola la distanza $d(\mathbf{x}, \mathbf{y})$, e le distanze tra $\mathbf{x}$ e $\mathbf{y}$ nella norma 1 e nella norma del massimo.
3. Calcola $\mathbf{x} \cdot \mathbf{y}$ e l'angolo tra $\mathbf{x}$ e $\mathbf{y}$.
:::

::: exercise exr:rn-cauchy-schwarz-practice {level=1}
1. Verifica la disuguaglianza di Cauchy-Schwarz per $\mathbf{x} = (2, 1, -2)$ e $\mathbf{y} = (1, 3, 1)$.
2. Trova il valore massimo di $x + 2y + 2z$ sulla sfera $x^2 + y^2 + z^2 = 1$, e il punto in cui viene raggiunto.
3. Dimostra che $(a + b + c)^2 \le 3(a^2 + b^2 + c^2)$ per tutti i numeri reali $a$, $b$ e $c$.
:::

::: exercise exr:rn-lines-planes {level=1}
1. Dai un'equazione parametrica della retta passante per $(1, 2, 3)$ e $(2, 0, 4)$. Stabilisci se essa interseca il piano $x + y + z = 3$ e il piano $2x + y + z = 3$, e trova i punti di intersezione.
2. Trova un'equazione normale del piano passante per $(1, 1, 0)$, $(0, 1, 1)$ e $(1, 0, 1)$.
3. Trova la distanza dall'origine all'iperpiano $x_1 - x_2 + 2x_3 - 3x_4 + x_5 = 8$ di $\mathbb{R}^5$, e il piede della perpendicolare.
:::

::: exercise exr:rn-unit-spheres {level=1}
1. Disegna gli insiemi $\lVert \mathbf{x} \rVert_1 = 2$, $\lVert \mathbf{x} \rVert = 2$ e $\lVert \mathbf{x} \rVert_\infty = 2$ nel piano, in un unico disegno.
2. Disegna l'insieme dei punti del piano la cui distanza nella norma del massimo da $(1, 1)$ è al più $\tfrac12$.
3. Quali punti di $\mathbb{R}^2$ soddisfano $\lVert \mathbf{x} \rVert_\infty = \lVert \mathbf{x} \rVert$?
:::

::: exercise exr:rn-operator-practice {level=1}
Per ciascuna matrice, calcola le limitazioni dell'@eq:rn-entry-bounds per la norma operatore, poi calcola la norma.

1. $\begin{bmatrix} 0 & 2 \\ -3 & 0 \end{bmatrix}$. Trova dove manda $\mathbf{e}_1$ e $\mathbf{e}_2$.
2. $\begin{bmatrix} 1 & 1 \\ 1 & 1 \end{bmatrix}$.
3. La matrice $1 \times 3$ $\begin{bmatrix} 1 & 2 & 2 \end{bmatrix}$.
:::

::: exercise exr:rn-reverse-triangle {level=2}
Sia $\nu$ una norma su $\mathbb{R}^n$.

1. Dimostra la disuguaglianza triangolare inversa $|\nu(\mathbf{x}) - \nu(\mathbf{y})| \le \nu(\mathbf{x} - \mathbf{y})$ per tutti $\mathbf{x}$ e $\mathbf{y}$.
2. Deduci che se $\nu(\mathbf{x}_k - \mathbf{a}) \to 0$, allora $\nu(\mathbf{x}_k) \to \nu(\mathbf{a})$.
3. Per la norma euclidea, trova tutti gli $\mathbf{x}$ e $\mathbf{y}$ per cui il punto 1 è un'uguaglianza.
:::

::: exercise exr:rn-diagonal-norm {level=2}
1. Sia $D$ la matrice diagonale $n \times n$ con elementi diagonali $d_1, \dots, d_n$. Dimostra che $\lVert D \rVert = \max_i |d_i|$, senza valori singolari.
2. Dimostra che $\lVert Q \rVert = 1$ per ogni matrice ortogonale $Q$, e che $\lVert QA \rVert = \lVert A \rVert$ per ogni matrice $A$ di tipo $n \times m$.
3. Deduci la norma operatore di $Q D$ per una $Q$ ortogonale e una $D$ diagonale.
:::

::: exercise exr:rn-is-it-a-norm {level=2}
Stabilisci quali di queste funzioni su $\mathbb{R}^2$ sono norme. Dimostra le regole, oppure mostra una regola che non vale.

1. $\nu(x, y) = 2|x| + 3|y|$.
2. $\nu(x, y) = \sqrt{x^2 + 4y^2}$.
3. $\nu(x, y) = |x - y|$.
4. $\nu(x, y) = \big(\sqrt{|x|} + \sqrt{|y|}\big)^2$.
5. $\nu(x, y) = \max(|x|, |x + y|)$.
:::

::: exercise exr:rn-norm-constants {level=2}
1. Trova le migliori costanti $c$ e $C$ tali che $c \lVert \mathbf{x} \rVert \le \nu(\mathbf{x}) \le C \lVert \mathbf{x} \rVert$ per la norma $\nu(x, y) = \sqrt{x^2 + 4y^2}$ del piano. Disegna le due palle unitarie.
2. Dimostra che $\lVert \mathbf{x} \rVert_1 \le n \lVert \mathbf{x} \rVert_\infty$ per ogni $\mathbf{x}$ in $\mathbb{R}^n$, e che la costante $n$ non si può rendere più piccola.
3. Per quali $\mathbf{x}$ in $\mathbb{R}^n$ vale $\lVert \mathbf{x} \rVert_1 = \sqrt n \, \lVert \mathbf{x} \rVert$?
:::

::: exercise exr:rn-distance-sets {level=2}
1. Siano $\mathbf{p}$ e $\mathbf{q}$ due punti distinti di $\mathbb{R}^n$. Dimostra che i punti $\mathbf{x}$ con $d(\mathbf{x}, \mathbf{p}) = d(\mathbf{x}, \mathbf{q})$ formano un iperpiano, e dai il suo vettore normale e un suo punto.
2. Trova la distanza tra i due iperpiani paralleli $\mathbf{a} \cdot \mathbf{x} = b_1$ e $\mathbf{a} \cdot \mathbf{x} = b_2$, cioè la distanza minima tra un punto del primo e un punto del secondo.
:::

::: exercise exr:rn-operator-compute {level=2 compute=true}
Scrivi un programma che stimi la norma operatore di $A = \begin{bmatrix} 2 & 1 \\ 1 & 3 \end{bmatrix}$. Calcola $\lVert A\mathbf{u}_k \rVert$ per i vettori unitari $\mathbf{u}_k = (\cos(\pi k/m), \sin(\pi k/m))$ con $k = 0, 1, \dots, m - 1$, e prendi il valore massimo.

1. Stampa la stima per $m = 4, 16, 64, 256$, e confrontala con il valore esatto ottenuto dagli autovalori di $A$.
2. Perché gli angoli da 0 a $\pi$ sono sufficienti, e non da 0 a $2\pi$?
3. Dimostra che l'errore della stima decresce come $1/m^2$, non come $1/m$. Scrivi $\lVert A\mathbf{u} \rVert^2$ come funzione dell'angolo ed esaminala vicino al suo massimo.
:::

::: exercise exr:rn-max-row-sum {level=3}
Una norma $\nu$ su $\mathbb{R}^n$ e una norma $\mu$ su $\mathbb{R}^m$ definiscono una norma operatore $\lVert A \rVert_{\nu, \mu} = \sup \{ \mu(A\mathbf{x}) : \nu(\mathbf{x}) \le 1 \}$ per una matrice $m \times n$.

1. Dimostra che la norma operatore per la norma del massimo da entrambe le parti è la massima somma di riga: $\lVert A \rVert_{\infty, \infty} = \max_i \sum_j |a_{ij}|$.
2. Dimostra che la norma operatore per la norma 1 da entrambe le parti è la massima somma di colonna: $\lVert A \rVert_{1, 1} = \max_j \sum_i |a_{ij}|$.
3. Calcola entrambe per la matrice di taglio $S$ dell'@ex:rn-shear-norm e confronta con $\lVert S \rVert$.
:::

::: exercise exr:rn-two-by-two {level=3}
Sia $A = \begin{bmatrix} a & b \\ c & d \end{bmatrix}$, poni $s = a^2 + b^2 + c^2 + d^2$, e sia $\Delta = ad - bc$.

1. Dimostra che
$$ \lVert A \rVert^2 = \frac{s + \sqrt{s^2 - 4\Delta^2}}{2} . $$
Usa gli autovalori di $A^{\mathsf T} A$, la sua traccia e il suo determinante.
2. Verifica la formula sulla matrice di taglio $S$ dell'@ex:rn-shear-norm.
3. Deduci che $\lVert A \rVert = \lVert A \rVert_F / \sqrt 2$ esattamente quando $A$ è un multiplo di una matrice ortogonale.
:::

::: exercise exr:rn-norms-compact {level=3}
Dai una seconda dimostrazione della disuguaglianza inferiore nel @thm:norms-equivalent. Usa il fatto che una funzione continua su un insieme chiuso e limitato di $\mathbb{R}^n$ ammette un minimo (@thm:extreme-value-rn nel Capitolo 2) sulla sfera unitaria $\{\mathbf{x} : \lVert \mathbf{x} \rVert = 1\}$. Dimostra prima che ogni norma $\nu$ è continua: $|\nu(\mathbf{x}) - \nu(\mathbf{y})| \le C \lVert \mathbf{x} - \mathbf{y} \rVert$.
:::

::: exercise exr:rn-equality-triangle {level=3}
1. Dimostra che $\lVert \mathbf{x} + \mathbf{y} \rVert = \lVert \mathbf{x} \rVert + \lVert \mathbf{y} \rVert$ per la norma euclidea solo quando un vettore è un multiplo non negativo dell'altro.
2. Mostra che ciò non vale per la norma del massimo e per la norma 1: dai vettori $\mathbf{x}$ e $\mathbf{y}$ del piano che non sono multipli l'uno dell'altro, con uguaglianza nella disuguaglianza triangolare.
3. Deduci che nessuna matrice invertibile $2 \times 2$ $B$ soddisfa $\lVert B\mathbf{x} \rVert = \lVert \mathbf{x} \rVert_\infty$ per tutti gli $\mathbf{x}$ in $\mathbb{R}^2$. Quindi la norma del massimo non è la norma euclidea in altre coordinate, benché le due siano equivalenti.
:::

::: exercise exr:rn-triangle-lean {level=2 lean=true}
In Mathlib, lo spazio $\mathbb{R}^3$ del libro è `EuclideanSpace ℝ (Fin 3)`, e la norma $\lVert \mathbf{x} \rVert$ è scritta `‖x‖`. Dimostra la disuguaglianza triangolare $\lVert \mathbf{x} + \mathbf{y} \rVert \le \lVert \mathbf{x} \rVert + \lVert \mathbf{y} \rVert$ per $\mathbf{x}$ e $\mathbf{y}$ in questo spazio. Poi dimostra nello stesso spazio la disuguaglianza triangolare inversa dell'@exr:rn-reverse-triangle.
:::

::: lean exr:rn-triangle-lean
:::

::: exercise exr:rn-minkowski {level=4 source=minkowski1896}
Sia $K$ un sottoinsieme di $\mathbb{R}^n$. Dimostra che $K$ è la palla unitaria $\{\nu \le 1\}$ di una norma $\nu$ se e solo se $K$ ha queste cinque proprietà:

1. $K$ è limitato;
2. $K$ contiene una palla $\lVert \mathbf{x} \rVert \le r$ con $r > 0$;
3. $K$ è simmetrico: $-\mathbf{x} \in K$ per ogni $\mathbf{x} \in K$;
4. $K$ è convesso: contiene il segmento tra due suoi punti qualsiasi;
5. $K$ contiene ogni punto $\mathbf{x}$ tale che $t\mathbf{x} \in K$ per ogni $0 < t < 1$.

Per il viceversa, poni $\nu(\mathbf{x}) = \inf \{ t > 0 : \mathbf{x} / t \in K \}$, il funzionale di Minkowski di $K$.
:::
