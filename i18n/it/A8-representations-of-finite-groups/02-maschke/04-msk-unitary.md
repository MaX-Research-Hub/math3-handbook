---
title: Prodotti scalari invarianti
source: content/A8-representations-of-finite-groups/02-maschke/04-msk-unitary.md
source_hash: "9b90555b"
translator: agent
reviewed_by: ""
---

Su $\mathbb{C}$ e $\mathbb{R}$ esiste una seconda dimostrazione del teorema di Maschke. Invece che di una proiezione si fa la media di un prodotto scalare, e se ne ottiene di più: ogni rappresentazione di un gruppo finito ammette un **prodotto scalare invariante**.

::: theorem thm:msk-invariant-inner-product (Prodotto scalare invariante)
Sia $V$ una rappresentazione di dimensione finita di un gruppo finito $G$ su $\mathbb{C}$, e sia $\langle \cdot , \cdot \rangle$ un qualsiasi prodotto scalare su $V$ (@def:cip-hermitian-inner-product). Allora
$$ \langle u, v \rangle_G = \frac{1}{|G|}\sum_{g \in G} \langle \rho(g)u, \rho(g)v \rangle $$ {#eq:msk-invariant-inner-product}
è un prodotto scalare su $V$, e $\langle \rho(h)u, \rho(h)v \rangle_G = \langle u, v \rangle_G$ per ogni $h \in G$ e $u, v \in V$.
:::

::: proof
Ogni termine è lineare in $v$ e hermitiano, quindi lo è anche la media. Per $v \neq 0$ ogni $\rho(g)v$ non è $0$, quindi ogni termine $\langle \rho(g)v, \rho(g)v \rangle$ è positivo, e $\langle v, v \rangle_G > 0$. Per $h \in G$,
$$ \langle \rho(h)u, \rho(h)v \rangle_G = \frac{1}{|G|}\sum_{g \in G} \langle \rho(gh)u, \rho(gh)v \rangle = \langle u, v \rangle_G , $$
poiché $gh$ percorre $G$ al variare di $g$.
:::

::: lean thm:msk-invariant-inner-product
:::

La stessa dimostrazione su $\mathbb{R}$ dà un prodotto scalare reale invariante.

::: definition def:msk-unitary (Rappresentazione unitaria)
Una **rappresentazione unitaria** di $G$ è una rappresentazione $\rho$ su uno spazio con prodotto scalare complesso $V$ tale che ogni $\rho(g)$ è un operatore unitario (@def:cip-unitary), cosicché $\langle \rho(g)u, \rho(g)v \rangle = \langle u, v \rangle$. Una rappresentazione matriciale è unitaria quando $\rho(g)^*\rho(g) = I$ per ogni $g$.
:::

::: lean def:msk-unitary
:::

Per il @thm:msk-invariant-inner-product ogni rappresentazione su $\mathbb{C}$ è unitaria rispetto a $\langle \cdot , \cdot \rangle_G$. In una base ortonormale rispetto a $\langle \cdot , \cdot \rangle_G$ le matrici sono unitarie, per il @thm:cip-unitary-equivalent. Il procedimento di Gram-Schmidt (@alg:cip-gram-schmidt) trova una tale base. Quindi ogni rappresentazione matriciale di un gruppo finito su $\mathbb{C}$ è equivalente a una unitaria.

::: corollary cor:msk-unitary-complement (Complementi ortogonali)
Sia $V$ una rappresentazione unitaria e $W$ una sottorappresentazione. Allora il complemento ortogonale $W^{\perp}$ è una sottorappresentazione, e $V = W \oplus W^{\perp}$.
:::

::: proof
Sia $u \in W^{\perp}$, $w \in W$ e $g \in G$. Allora $\rho(g)^{-1}w \in W$, quindi $\langle w, \rho(g)u \rangle = \langle \rho(g)^{-1}w, u \rangle = 0$, usando che $\rho(g)^{-1}$ è unitaria. Dunque $\rho(g)u \in W^{\perp}$. La somma diretta $V = W \oplus W^{\perp}$ vale in ogni spazio con prodotto scalare.
:::

::: lean cor:msk-unitary-complement
:::

## Il triangolo reso unitario

Le matrici intere del triangolo nella base $v_1, v_2$ non sono ortogonali. La matrice $\rho(r) = \begin{pmatrix} 0 & -1 \\ 1 & -1 \end{pmatrix}$ manda $(0, 1)$ in $(-1, -1)$, un vettore più lungo. Con la media di $\rho(g)^{\mathsf{T}}\rho(g)$ sulle sei matrici si ottiene la matrice di $\langle \cdot , \cdot \rangle_G$ rispetto al prodotto scalare standard $u^*v$:
$$ H = \frac{1}{6}\sum_{g} \rho(g)^{\mathsf{T}}\rho(g) = \begin{pmatrix} 4/3 & -2/3 \\ -2/3 & 4/3 \end{pmatrix}, \qquad \langle u, v \rangle_G = u^* H v . $$
La @fig:msk-ellipse mostra la circonferenza goniometrica, che $\rho(r)$ trasforma, e l'ellisse $x^{\mathsf{T}}Hx = 4/3$, che tutte e sei le matrici lasciano invariata.

::: figure fig:msk-ellipse {fig=a8-msk-ellipse width=0.95}
Il piano del triangolo nelle coordinate di $v_1, v_2$. A sinistra: la circonferenza goniometrica e, tratteggiata, la sua immagine mediante $\rho(r)$. A destra: l'ellisse $x^{\mathsf{T}}Hx = 4/3$, fissata da tutte e sei le matrici.
:::

Per ottenere matrici unitarie, scrivi $H = LL^*$ con $L$ triangolare inferiore, $L = \begin{pmatrix} 2/\sqrt{3} & 0 \\ -1/\sqrt{3} & 1 \end{pmatrix}$, e poni $P = L^*$. Allora $u^*Hv = (Pu)^*(Pv)$, quindi $P$ trasforma $\langle \cdot , \cdot \rangle_G$ nel prodotto scalare standard, e $U(g) = P\rho(g)P^{-1}$ è unitaria. Per la rotazione $r$ si ottiene
$$ U(r) = \begin{pmatrix} -1/2 & -\sqrt{3}/2 \\ \sqrt{3}/2 & -1/2 \end{pmatrix} , $$
la rotazione di $120^\circ$.

## Autovalori

::: proposition prop:msk-diagonalizable (Diagonalizzabile con radici dell'unità)
Sia $\rho$ una rappresentazione di $G$ su $\mathbb{C}$ e sia $g \in G$ di ordine $n$. Allora $\rho(g)$ è diagonalizzabile e i suoi autovalori sono radici $n$-esime dell'unità.
:::

::: proof
Poiché $\rho(g)^n = \rho(g^n) = I$, il polinomio minimo di $\rho(g)$ divide $x^n - 1$. Questo polinomio ha le $n$ radici distinte $e^{2\pi i j/n}$ in $\mathbb{C}$. Quindi il polinomio minimo si spezza in radici distinte, e $\rho(g)$ è diagonalizzabile per il @thm:minp-diagonalizable. Ogni autovalore è una radice del polinomio minimo, quindi è una radice $n$-esima dell'unità.
:::

::: lean prop:msk-diagonalizable
:::

La @fig:msk-eigen mostra gli autovalori delle $24$ matrici di permutazione di $S_4$ su $\mathbb{C}^4$, un pannello per ogni tipo di ciclo. Ogni traccia è il numero di punti fissi: per un $3$-ciclo, $1 + 1 + \omega + \omega^2 = 1$. Lo scorrimento $\begin{pmatrix} 1 & 1 \\ 0 & 1 \end{pmatrix}$ non è diagonalizzabile, quindi su $\mathbb{C}$ non è $\rho(g)$ per alcun gruppo finito.

::: figure fig:msk-eigen {fig=a8-msk-eigen width=0.95}
Gli autovalori delle matrici di permutazione di $S_4$ sulla circonferenza goniometrica, per l'identità, uno scambio, una doppia trasposizione, un $3$-ciclo e un $4$-ciclo. I numeri piccoli sono le molteplicità. Tutti gli autovalori sono radici dell'unità.
:::

## Il trucco unitario

La dimostrazione del @thm:msk-invariant-inner-product richiede solo un modo di fare la media su $G$ che non cambi quando si trasla per $h$. Per un gruppo compatto come la circonferenza o $SU(2)$, un integrale invariante svolge questo ruolo, e Weyl lo usò nel 1925 per dimostrare che le rappresentazioni continue di tali gruppi sono completamente riducibili. Poi passò a $SL_2(\mathbb{C})$ e ad altri gruppi complessi, le cui rappresentazioni olomorfe sono determinate dalle loro restrizioni a un sottogruppo compatto. Questo passaggio è il **trucco unitario**. L'@exr:msk-weyl-compact tratta il gruppo della circonferenza.

## Calcolo di una forma unitaria

::: algorithm alg:msk-unitarize (Forma unitaria)
Ingressi: le matrici $\rho(g)$ su $\mathbb{C}$ per ogni $g \in G$. Output: $H$, una $P$ invertibile e le matrici unitarie $U(g) = P\rho(g)P^{-1}$.

1. Poni $H = \frac{1}{|G|}\sum_g \rho(g)^*\rho(g)$.
2. Scomponi $H = LL^*$ con $L$ triangolare inferiore e diagonale positiva.
3. Poni $P = L^*$, e restituisci $H$, $P$ e $U(g) = P\rho(g)P^{-1}$.
:::

La matrice $H$ è hermitiana e definita positiva per il @thm:msk-invariant-inner-product, quindi il passo 2 è la scomposizione di Cholesky del @thm:cholesky. La dimostrazione lì data è per matrici reali simmetriche, e funziona per quelle hermitiane aggiungendo i coniugati. L'invarianza dice $\rho(g)^*H\rho(g) = H$, e allora $U(g)^*U(g) = P^{-*}\rho(g)^*H\rho(g)P^{-1} = P^{-*}HP^{-1} = I$. Il costo è di $|G|$ prodotti di matrici, una scomposizione e altri $2|G|$ prodotti.

```go file=examples/A8/maschke/maschke.go region=unitarize
H = make(CMat, n)
for i := range H {
    H[i] = make([]complex128, n)
}
for _, M := range mats {
    MM := cmul(Adjoint(M), M)
    for i := range H {
        for j := range H[i] {
            H[i][j] += MM[i][j] / complex(float64(len(mats)), 0)
        }
    }
}
L := make(CMat, n) // Cholesky: H = L L*, L lower triangular
for i := range L {
    L[i] = make([]complex128, n)
}
for j := 0; j < n; j++ {
    s := H[j][j]
    for k := 0; k < j; k++ {
        s -= L[j][k] * cmplx.Conj(L[j][k])
    }
    L[j][j] = complex(math.Sqrt(real(s)), 0)
    for i := j + 1; i < n; i++ {
        t := H[i][j]
        for k := 0; k < j; k++ {
            t -= L[i][k] * cmplx.Conj(L[j][k])
        }
        L[i][j] = t / L[j][j]
    }
}
P = Adjoint(L)
Pinv := upperInverse(P)
for _, M := range mats {
    U = append(U, cmul(cmul(P, M), Pinv))
}
```

Il test esegue l'algoritmo sulle sei matrici del triangolo. Trova $H$ come sopra con precisione $10^{-12}$, verifica $U(g)^*U(g) = I$ con precisione $10^{-12}$, e controlla che $U(r)$ sia la rotazione di $120^\circ$.

::: check chk:msk-unitary
1. Il gruppo $C_2 = \{1, g\}$ agisce su $\mathbb{C}^2$ mediante $\rho(g) = \begin{pmatrix} 1 & 1 \\ 0 & -1 \end{pmatrix}$. Trova $H = \frac{1}{2}(I + \rho(g)^*\rho(g))$.
2. Quali autovalori può avere $\rho(g)$ se $g$ ha ordine $6$?
3. Su $\mathbb{R}$, perché lo scorrimento $\begin{pmatrix} 1 & 1 \\ 0 & 1 \end{pmatrix}$ non è $\rho(g)$ per una rappresentazione ortogonale?
:::
