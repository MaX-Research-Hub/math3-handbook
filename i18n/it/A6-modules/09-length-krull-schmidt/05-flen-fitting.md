---
title: Il lemma di Fitting
source: content/A6-modules/09-length-krull-schmidt/05-flen-fitting.md
source_hash: "2b6bde61"
translator: agent
reviewed_by: ""
---

## La scomposizione di un endomorfismo

Sia $f$ un endomorfismo di un modulo $M$. Le sue potenze danno due catene:
$$ \ker f \subseteq \ker f^2 \subseteq \ker f^3 \subseteq \cdots , \qquad f(M) \supseteq f^2(M) \supseteq f^3(M) \supseteq \cdots . $$
Se $M$ ha lunghezza finita, entrambe le catene si arrestano, e Fitting dimostrò che allora $M$ si spezza in una parte dove $f$ è nilpotente e una parte dove $f$ è invertibile [@fitting1933].

::: theorem thm:flen-fitting (Il lemma di Fitting)
Sia $M$ di lunghezza finita e sia $f$ un endomorfismo di $M$. Esiste un $n \geq 0$ tale che
$$ M = \ker f^n \oplus f^n(M) . $$ {#eq:flen-fitting}
$f$ manda in sé ciascuno dei due addendi. Su $\ker f^n$, $f$ è nilpotente, e su $f^n(M)$, $f$ è un automorfismo.
:::

::: proof
Per il @thm:flen-finite-length, $M$ è noetheriano e artiniano. Esiste quindi un $n$ tale che $\ker f^m = \ker f^n$ e $f^m(M) = f^n(M)$ per ogni $m \geq n$. Sia $x \in \ker f^n \cap f^n(M)$, con $x = f^n(y)$. Allora $f^{2n}(y) = f^n(x) = 0$, quindi $y \in \ker f^{2n} = \ker f^n$, e $x = f^n(y) = 0$. Sia ora $m \in M$. Poiché $f^n(m) \in f^n(M) = f^{2n}(M)$, esiste un $y$ tale che $f^n(m) = f^{2n}(y)$. Allora
$$ m = \bigl(m - f^n(y)\bigr) + f^n(y) , $$
con il primo termine in $\ker f^n$ e il secondo in $f^n(M)$. Quindi la somma è diretta e uguale a $M$.

Se $f^n(x) = 0$, allora $f^n(f(x)) = 0$, e $f(f^n(M)) = f^{n+1}(M) \subseteq f^n(M)$. Quindi $f$ manda in sé ciascuno dei due addendi, e $f^n$ è $0$ su $\ker f^n$. Su $f^n(M)$, $f$ è suriettiva, poiché $f(f^n(M)) = f^{n+1}(M) = f^n(M)$, ed è iniettiva, poiché $\ker f \cap f^n(M) \subseteq \ker f^n \cap f^n(M) = 0$.
:::

::: lean thm:flen-fitting
:::

::: example ex:flen-fitting-matrix (Una matrice $3 \times 3$)
Sia $A = \begin{bmatrix} 2 & 1 & 1 \\ 0 & 0 & 1 \\ 0 & 0 & 0 \end{bmatrix}$ che agisce su $\mathbb{Q}^3$. Allora $A^2 = \begin{bmatrix} 4 & 2 & 3 \\ 0 & 0 & 0 \\ 0 & 0 & 0 \end{bmatrix}$ e $A^3 = 2A^2$. I ranghi di $A, A^2, A^3$ sono $2, 1, 1$, quindi le catene si arrestano per $n = 2$, e
$$ \ker A^2 = \{(a, b, c) : 4a + 2b + 3c = 0\} , \qquad A^2(\mathbb{Q}^3) = \mathbb{Q}e_1 . $$
Sul piano $\ker A^2$, con la base $u = (0, 3, -2)$ e $Au = (1, -2, 0)$, $A$ manda $u \mapsto Au \mapsto 0$. Sulla retta $\mathbb{Q}e_1$, $A$ è la moltiplicazione per $2$. Nella base $u, Au, e_1$ la matrice è la matrice a blocchi con $\begin{bmatrix} 0 & 0 \\ 1 & 0 \end{bmatrix}$ e $\begin{bmatrix} 2 \end{bmatrix}$.
:::

La @fig:flen-fitting mostra le due catene. Su un campo le catene si leggono dai ranghi: $\dim f^k(V)$ è il rango $r_k$ di $A^k$, e $\dim \ker f^k = d - r_k$.

::: figure fig:flen-fitting {fig=a6-flen-fitting width=0.9}
Le catene per la matrice $A$ dell'@ex:flen-fitting-matrix. A sinistra: le dimensioni $1, 2, 2, \dots$ di $\ker A^k$ crescono e si arrestano per $k = 2$. A destra: le dimensioni $2, 1, 1, \dots$ di $A^k(\mathbb{Q}^3)$ decrescono e si arrestano per $k = 2$. Da $k = 2$ in poi, il nucleo e l'immagine si intersecano solo in $0$, e insieme generano $\mathbb{Q}^3$.
:::

::: algorithm alg:flen-fitting (La scomposizione di Fitting con i ranghi) {lean="none: this library has not stated the loop on the ranks yet"}
Ingressi: una matrice $A$ di tipo $d \times d$ su $\mathbb{Q}$. Uscita: l'$n$ dell'@eq:flen-fitting, e basi di $\ker A^n$ e $A^n(\mathbb{Q}^d)$.

1. $P \gets I$, $r_0 \gets d$, $k \gets 0$
2. ripeti: $P \gets PA$, $k \gets k + 1$, $r_k \gets \operatorname{rank} P$, finché $r_k = r_{k-1}$
3. $n \gets k - 1$, e $P \gets A^n$
4. restituisci $n$, una base del nucleo di $P$ e una base dell'immagine di $P$
:::

Se $A^{k+1}(V) = A^k(V)$, allora $A^{k+2}(V) = A(A^{k+1}(V)) = A^{k+1}(V)$, quindi le immagini si arrestano appena due ranghi coincidono, e i nuclei si arrestano con esse. Poiché $r_k$ decresce a ogni passo prima di allora, $n \leq d$. La funzione `Fitting` in `examples/A6/length` segue l'algoritmo con numeri razionali esatti:

```go file=examples/A6/length/length.go region=fitting
p := identity(d)
rank := d
for {
    next := mul(p, a)
    r := Rank(next)
    if r == rank {
        break // the images stop, and p is A^n
    }
    n++
    p, rank = next, r
}
```

## Moduli indecomponibili

::: definition def:flen-indecomposable (Modulo indecomponibile)
Un modulo $M$ è **indecomponibile** quando $M \neq 0$ e $M = N \oplus K$ implica $N = 0$ oppure $K = 0$.
:::

::: lean def:flen-indecomposable
:::

Per il @thm:lmod-summands-idempotents, $M \neq 0$ è indecomponibile esattamente quando $0$ e $1$ sono i soli idempotenti di $\operatorname{End}_R(M)$. Un modulo semplice è indecomponibile. Lo è anche $\mathbb{Z}$, poiché due sottogruppi non nulli $a\mathbb{Z}$ e $b\mathbb{Z}$ hanno un'intersezione che contiene $ab \neq 0$. Il gruppo $\mathbb{Z}/6 \cong \mathbb{Z}/2 \oplus \mathbb{Z}/3$ non lo è, e la moltiplicazione per $3$ è un idempotente di $\operatorname{End}(\mathbb{Z}/6)$, poiché $9 = 3$ in $\mathbb{Z}/6$.

::: corollary cor:flen-nilpotent-or-unit (Nilpotente o invertibile)
Sia $M$ indecomponibile di lunghezza finita. Allora ogni endomorfismo di $M$ è nilpotente oppure è un automorfismo.
:::

::: proof
Nell'@eq:flen-fitting uno dei due addendi è $0$. Se $f^n(M) = 0$, allora $f$ è nilpotente. Se $\ker f^n = 0$, allora $M = f^n(M)$, e $f$ è un automorfismo.
:::

::: lean cor:flen-nilpotent-or-unit
:::

La lunghezza finita è necessaria. Sul modulo indecomponibile $\mathbb{Z}$, la moltiplicazione per $2$ non è né nilpotente né suriettiva. Le sue catene non si arrestano mai: $\ker 2^k = 0$ per ogni $k$, e le immagini $2^k\mathbb{Z}$ decrescono all'infinito.

::: check chk:flen-fitting
1. Trova la scomposizione di Fitting di $\mathbb{Z}/12$ per la moltiplicazione per $2$.
2. Sia $A = \begin{bmatrix} 0 & 1 \\ 0 & 1 \end{bmatrix}$ su $\mathbb{Q}$. Trova $n$, $\ker A^n$ e $A^n(\mathbb{Q}^2)$.
3. Dimostra che $\mathbb{Q}$, come $\mathbb{Z}$-modulo, è indecomponibile.
:::
