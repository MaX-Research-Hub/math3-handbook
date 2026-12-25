---
title: Esercizi
source: content/N4-ordinary-differential-equations/02-linear-systems/exercises.md
source_hash: "f0ab5397"
translator: agent
reviewed_by: ""
---

::: exercise exr:lsys-third-order {level=1}
Scrivi $y''' + y = 0$ come sistema $\mathbf{x}' = C\mathbf{x}$. Trova gli autovalori di $C$ e dai una base delle soluzioni reali dell'equazione.
:::

::: exercise exr:lsys-exp-simple {level=1}
Calcola $e^{tA}$ per
$$ A = \begin{bmatrix} 2 & 0 & 0 \\ 0 & -1 & 0 \\ 0 & 0 & 0 \end{bmatrix} \quad \text{e} \quad A = \begin{bmatrix} 0 & 1 & 0 \\ 0 & 0 & 1 \\ 0 & 0 & 0 \end{bmatrix} , $$
e scrivi la soluzione di $\mathbf{x}' = A\mathbf{x}$ con $\mathbf{x}(0) = (1, 1, 1)$ in ciascun caso.
:::

::: exercise exr:lsys-classify-five {level=1}
Classifica l'equilibrio $\mathbf{0}$ di $\mathbf{x}' = A\mathbf{x}$ mediante il @thm:lsys-classification e di' se è stabile:
$$ \begin{bmatrix} 2 & 1 \\ 1 & 2 \end{bmatrix}, \quad \begin{bmatrix} 0 & -3 \\ 3 & 0 \end{bmatrix}, \quad \begin{bmatrix} 1 & -5 \\ 1 & -3 \end{bmatrix}, \quad \begin{bmatrix} 2 & 3 \\ 1 & 0 \end{bmatrix}, \quad \begin{bmatrix} -3 & 1 \\ -1 & -1 \end{bmatrix} . $$
Per ogni fuoco o centro, indica la direzione di rotazione.
:::

::: exercise exr:lsys-order-n-solve {level=1}
Risolvi $y'' - 3y' + 2y = 0$ con $y(0) = 1$, $y'(0) = 0$, e $y'' + 4y = 0$ con $y(0) = 0$, $y'(0) = 2$.
:::

::: exercise exr:lsys-putzer-compute {level=2}
Calcola $e^{tA}$ con il metodo di Putzer per
$$ A = \begin{bmatrix} 1 & 1 & 0 \\ 0 & 1 & 0 \\ 0 & 0 & 2 \end{bmatrix} , $$
con gli autovalori nell'ordine $1, 1, 2$. Verifica il risultato confrontandolo con la struttura a blocchi di $A$.
:::

::: exercise exr:lsys-real-form {level=2}
Sia $A = \begin{bmatrix} 3 & -2 \\ 4 & -1 \end{bmatrix}$. Dimostra che gli autovalori sono $1 \pm 2i$, trova la base reale $(\mathbf{u}, \mathbf{w})$ della @prop:lsys-real-pair e scrivi $e^{tA}$ in forma chiusa. Verifica la risposta con l'@alg:lsys-expm2.
:::

::: exercise exr:lsys-steady {level=2}
Trova il regime permanente di $x'' + x' + x = \cos \omega t$ come funzione di $\omega$, nella forma $a(\omega)\cos(\omega t - \varphi(\omega))$. Per quale $\omega$ l'ampiezza è massima, e qual è lo sfasamento $\varphi$ per $\omega = 1$?
:::

::: exercise exr:lsys-laplace-tsin {level=2}
Dimostra che $\mathcal{L}\{tf(t)\}(s) = -F'(s)$ per $f$ di ordine esponenziale, derivando sotto il segno di integrale, e usa il risultato per calcolare $\mathcal{L}\{t\sin t\}$ e $\mathcal{L}\{t\cos t\}$.
:::

::: exercise exr:lsys-undetermined-solve {level=2}
Trova la soluzione generale di $y'' + 2y' + y = e^{-t}$ e di $y'' + y = t^2$.
:::

::: exercise exr:lsys-laplace-resonance {level=2}
Risolvi $y'' + y = \sin t$ con $y(0) = y'(0) = 0$ mediante la trasformata di Laplace. Usa l'@exr:lsys-laplace-tsin per la trasformata inversa di $1/(s^2 + 1)^2$.
:::

::: exercise exr:lsys-picard-series {level=3}
Dimostra la parte di esistenza del @thm:lsys-exp-solution in un altro modo. Dimostra che le iterate di Picard $\mathbf{x}_0(t) = \mathbf{x}_0$, $\mathbf{x}_{k+1}(t) = \mathbf{x}_0 + \int_0^t A\mathbf{x}_k(s) \, ds$ sono le somme parziali $\sum_{j=0}^{k} \frac{t^j A^j}{j!}\mathbf{x}_0$, e concludi che convergono a $e^{tA}\mathbf{x}_0$ uniformemente su ogni intervallo limitato.
:::

::: exercise exr:lsys-node-proof {level=3}
Completa la dimostrazione del caso nodo del @thm:lsys-classification. Sia $\lambda_1 < \lambda_2 < 0$. Dimostra che ogni orbita, eccetto le due semirette della retta di $\mathbf{v}_1$ e il punto $\mathbf{0}$, tende a $\mathbf{0}$ tangente alla retta di $\mathbf{v}_2$. Dimostra inoltre che per $t \to -\infty$ un'orbita fuori dalla retta di $\mathbf{v}_2$ diventa parallela a $\mathbf{v}_1$.
:::

::: exercise exr:lsys-companion {level=3}
Dimostra che il polinomio caratteristico $\det(xI - C)$ della matrice compagna @eq:lsys-companion è $p(x) = x^n + a_{n-1}x^{n-1} + \dots + a_0$. Dimostra inoltre che ogni autovalore di $C$ ha un solo autovettore linearmente indipendente, e deduci che $C$ è diagonalizzabile esattamente quando $p$ ha $n$ radici distinte.
:::

::: exercise exr:lsys-bounded {level=3}
Dimostra che tutte le soluzioni di $\mathbf{x}' = A\mathbf{x}$ sono limitate su $[0, \infty)$ se e solo se valgono due condizioni. Ogni autovalore di $A$ ha parte reale $\le 0$, e ogni autovalore con parte reale $0$ ha solo blocchi di Jordan di dimensione $1$.
:::

::: exercise exr:lsys-putzer-general {level=4 source=putzer1966}
L'articolo di Putzer [@putzer1966] descrive il metodo della @prop:lsys-putzer. Dimostra che la funzione $r_k$ del metodo è la differenza divisa di $\lambda \mapsto e^{\lambda t}$ nei punti $\lambda_1, \dots, \lambda_k$: per punti distinti,
$$ r_k(t) = \sum_{j=1}^{k} \frac{e^{\lambda_j t}}{\prod_{i \le k, \, i \ne j}(\lambda_j - \lambda_i)} . $$
Che cosa succede quando due punti coincidono?
:::

::: exercise exr:lsys-dubious {level=4 source=molervanloan2003}
La rassegna [@molervanloan2003] spiega perché le somme parziali della serie sono un metodo scadente per calcolare $e^A$ in virgola mobile. Prendi $A = \begin{bmatrix} -49 & 24 \\ -64 & 31 \end{bmatrix}$. Trova i suoi autovalori e $e^A$ esattamente, stima la grandezza del termine più grande $A^k/k!$ della serie, e spiega quante cifre corrette può avere una somma della serie in doppia precisione. Poi spiega perché il metodo di scalare ed elevare al quadrato (@alg:expm) evita il problema.
:::

::: exercise exr:lsys-atlas {level=2 compute=true}
Scrivi un programma che generi $25$ matrici $2 \times 2$ casuali con elementi uniformi in $[-2, 2]$, le classifichi mediante l'@alg:lsys-classify e le rappresenti come punti nel piano traccia-determinante con il relativo tipo. Quali tipi non appaiono mai in pratica, e perché?
:::

::: exercise exr:lsys-lean {level=2 lean=true}
In Lean con Mathlib, l'esponenziale di una matrice è `NormedSpace.exp`. Dimostra che l'esponenziale della matrice nulla $2 \times 2$ è l'identità, e che l'esponenziale di una matrice diagonale è la matrice diagonale degli esponenziali, con `Matrix.exp_diagonal`. Poi enuncia il caso $\operatorname{diag}(a, b)$ con `Real.exp`.
:::

::: lean exr:lsys-lean
:::
