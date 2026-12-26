---
title: Gli autovalori non bastano
source: content/N7-functional-analysis/08-spectrum/01-sptr-examples.md
source_hash: "76cc16fb"
translator: agent
reviewed_by: ""
---

Per una matrice $A$, i numeri $z$ per cui $z - A$ non è invertibile sono gli autovalori. Per gli operatori gli autovalori possono non dare tutti questi numeri, quindi serve un insieme più grande.

## Matrici

Sia $A$ una matrice complessa $n \times n$. Per il teorema della matrice invertibile (@thm:invertible-matrix), $z - A$ è invertibile esattamente quando $(z - A) x = 0$ solo per $x = 0$, cioè quando $z$ non è un [[eigenvalue|autovalore]] di $A$. Quindi $z - A$ non è invertibile solo negli autovalori, un insieme finito. Lontano dagli autovalori, gli elementi di $(z - A)^{-1}$ sono funzioni razionali di $z$, e la norma di $(z - A)^{-1}$ cresce senza limite vicino a ogni autovalore.

La @fig:sptr-matrix lo mostra per la matrice
$$ A = \begin{pmatrix} 0 & 1 & 0 \\ -1 & 0 & 1 \\ 0 & 0 & -1 \end{pmatrix} . $$
È triangolare superiore a blocchi, quindi i suoi autovalori sono quelli del blocco $\begin{pmatrix} 0 & 1 \\ -1 & 0 \end{pmatrix}$, cioè $\pm i$, e l'ultimo elemento diagonale $-1$.

::: figure fig:sptr-matrix {fig=n7-sptr-matrix width=0.6}
Gli autovalori $i$, $-i$ e $-1$ della matrice $A$ (punti), e le curve di livello della norma $\lVert (z - A)^{-1} \rVert$ per i livelli $1$, $2$, $4$ e $8$. Ogni curva racchiude i punti in cui la norma è maggiore, e queste regioni si restringono verso gli autovalori al crescere del livello.
:::

La norma nella figura è la norma operatore rispetto alla norma euclidea su $\mathbb{C}^3$, cioè il massimo valore singolare. L'algoritmo seguente la calcola su una griglia di punti $z$.

::: algorithm alg:sptr-resolvent (La norma della risolvente di una matrice)
1. in ingresso una matrice $n \times n$ complessa $A$ e dei punti $z_1, \dots, z_m$
2. per $k = 1, \dots, m$: calcola l'inversa di $z_k - A$ con l'eliminazione di Gauss-Jordan con pivot parziale
3. se un pivot ha modulo minore di $10^{-14}$, restituisci $r_k = \infty$
4. altrimenti restituisci $r_k = \lVert (z_k - A)^{-1} \rVert$, il massimo valore singolare, ottenuto con il metodo delle potenze su $B^* B$, dove $B$ è $(z_k - A)^{-1}$ diviso per il massimo modulo dei suoi elementi, per il quale si moltiplica alla fine
:::

```go file=examples/N7/spectrum/spectrum.go region=resolvent
r := make([]float64, len(zs))
for k, z := range zs {
    inv, ok := Inverse(shift(a, z))
    if !ok {
        r[k] = math.Inf(1)
        continue
    }
    r[k] = Norm(inv)
}
```

## Operatori senza autovalori

Tre dei quattro operatori del Capitolo 3 non hanno autovalori. Eppure per alcuni $z$ l'operatore $z - T$ non ha inverso limitato.

::: example ex:sptr-volterra-no-eigenvalue (L'operatore di Volterra)
Sia $V f = \lambda f$ con $f \in L^2[0, 1]$. Se $\lambda = 0$, allora $V f = 0$, e $f = 0$ poiché $V$ è iniettivo (@prop:bop-volterra-range). Se $\lambda \ne 0$, allora $f = V f / \lambda$ è continua, quindi $V f$ ha derivata $f$, e $f$ ha derivata $f/\lambda$. Inoltre $f(0) = V f(0)/\lambda = 0$. Quindi $(e^{-x/\lambda} f)' = 0$ e $f = 0$. Dunque $V$ non ha autovalori.

Ma $0 - V = -V$ non ha inverso limitato. Ogni $V f$ è continua con $V f(0) = 0$, e la costante $1$ non è di questa forma.
:::

::: example ex:sptr-shift-no-eigenvalue (Lo shift a destra)
Sia $S x = z x$ con $x \in \ell^2$. I primi termini danno $0 = z x_1$, e i termini successivi danno $x_k = z x_{k+1}$ per $k \ge 1$. Se $z = 0$, allora $S x = 0$ e $x = 0$, poiché $S$ conserva la norma. Se $z \ne 0$, allora $x_1 = 0$, poi $x_2 = x_1/z = 0$, e così via, quindi $x = 0$. Dunque $S$ non ha autovalori. Ma $S$ non è suriettivo, poiché ogni $S x$ ha primo termine $0$ (@prop:bop-shift-isometry). Quindi $0 - S$ non ha inverso.
:::

::: example ex:sptr-multiplication-no-eigenvalue (La moltiplicazione per $x$)
Sia $M f = z f$, quindi $(x - z) f(x) = 0$ per quasi ogni $x$. Il fattore $x - z$ è $0$ al più in un punto, quindi $f = 0$ quasi ovunque, e $M$ non ha autovalori. Ora sia $z \in [0, 1]$. Se $(z - M) f = 1$, allora $f(x) = 1/(z - x)$ per quasi ogni $x$. Ma $\int_0^1 |z - x|^{-2} \, dx = \infty$, quindi $f \notin L^2[0, 1]$. Dunque $z - M$ non è suriettivo per ogni $z \in [0, 1]$.
:::

Per i tre operatori, i numeri $z$ trovati qui appartengono agli insiemi della @fig:sptr-opening. La Sezione 8.3 dimostra che questi insiemi sono esattamente i numeri $z$ per cui $z - T$ non ha inverso limitato.

## Gli scalari reali non bastano

La rotazione di $\mathbb{R}^2$ di un angolo retto ha matrice $\begin{pmatrix} 0 & -1 \\ 1 & 0 \end{pmatrix}$. Per $t$ reale, la matrice $t I$ meno questa ha determinante $t^2 + 1 > 0$, quindi è invertibile. Con scalari reali nessun numero appartiene allo spettro di questa rotazione. Su $\mathbb{C}$ ha gli autovalori $\pm i$. La Sezione 8.4 dimostra che su $\mathbb{C}$ lo spettro di un operatore limitato non è mai vuoto. Quindi in questo capitolo gli scalari sono complessi.

## Il programma del capitolo

La Sezione 8.2 costruisce l'aggiunto $T^*$ di un operatore limitato su uno spazio di Hilbert, e l'applicazione duale $T'$ su uno spazio di Banach. La Sezione 8.3 definisce lo spettro $\sigma(T)$, lo suddivide in tre parti e lo calcola per gli shift e per $M$. La Sezione 8.4 dimostra che $\sigma(T)$ non è vuoto, e la Sezione 8.5 ne determina il modulo massimo. La Sezione 8.6 localizza lo spettro di un operatore autoaggiunto. La Sezione 8.7 vede lo shift come moltiplicazione per $z$ su uno spazio di funzioni olomorfe.

::: check chk:sptr-examples
1. Calcola $\lVert (z - A)^{-1} \rVert$ per la matrice diagonale $A$ con elementi $1$ e $-1$, in $z = 0$ e in $z = 2i$.
2. Dimostra che $z - M$ è iniettivo per ogni $z \in \mathbb{C}$. Trova l'inverso di $2 - M$ e la sua norma.
3. Trova un vettore di $\ell^2$ che non appartiene all'immagine di $S$, e dimostra che ha distanza $1$ da questa immagine.
:::
