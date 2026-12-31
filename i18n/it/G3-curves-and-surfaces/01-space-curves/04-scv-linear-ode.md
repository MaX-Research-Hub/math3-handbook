---
title: Equazioni differenziali lineari
source: content/G3-curves-and-surfaces/01-space-curves/04-scv-linear-ode.md
source_hash: "c52f3ff6"
translator: agent
reviewed_by: ""
---

Le equazioni di Frenet dicono come cambia il triedro quando $\kappa$ e $\tau$ sono note. Per costruire una curva con $\kappa$ e $\tau$ assegnate, dobbiamo risolverle rispetto al triedro. Formano un sistema lineare di nove equazioni, una per ogni coordinata di $\mathbf{T}$, $\mathbf{N}$ e $\mathbf{B}$. N1 ha dimostrato esistenza e unicità per una sola equazione $y' = f(x, y)$ su un intervallo breve (@thm:picard-lindelof). Per un sistema lineare lo stesso metodo dà di più: una soluzione su tutto l'intervallo in cui i coefficienti sono definiti. Questa sezione lo dimostra.

## Vettori e matrici di funzioni

Una funzione $X : [a, b] \to \mathbb{R}^n$ è continua, derivabile o integrabile quando ogni coordinata lo è, e la sua derivata e il suo integrale si calcolano coordinata per coordinata. Servono due fatti sulle lunghezze. Primo, per un $\mathbf{f}$ continuo su $[a, b]$,
$$ \Big\lVert \int_a^b \mathbf{f}(u)\,du \Big\rVert \le \int_a^b \lVert \mathbf{f}(u) \rVert\,du . $$ {#eq:scv-integral-norm}
Per vederlo, sia $\mathbf{w}$ l'integrale a sinistra. Allora $\lVert \mathbf{w} \rVert^2 = \int_a^b \mathbf{f}(u) \cdot \mathbf{w}\,du \le \lVert \mathbf{w} \rVert \int_a^b \lVert \mathbf{f}(u) \rVert\,du$ per la disuguaglianza di Cauchy-Schwarz, e dividiamo per $\lVert \mathbf{w} \rVert$ se non è $0$. Secondo, per una matrice $A = (a_{ij})$ poniamo $\lVert A \rVert = (\sum_{i,j} a_{ij}^2)^{1/2}$. La disuguaglianza di Cauchy-Schwarz, applicata a ogni riga, dà $\lVert A\mathbf{x} \rVert \le \lVert A \rVert\,\lVert \mathbf{x} \rVert$.

## Esistenza e unicità

::: theorem thm:scv-linear-ode (Sistemi lineari)
Siano $A : [a, b] \to \mathbb{R}^{n \times n}$ e $\mathbf{c} : [a, b] \to \mathbb{R}^n$ continue, sia $s_0 \in [a, b]$ e $X_0 \in \mathbb{R}^n$. Esiste esattamente una funzione derivabile $X : [a, b] \to \mathbb{R}^n$ tale che
$$ X'(s) = A(s)X(s) + \mathbf{c}(s) \quad\text{per ogni } s \in [a, b] , \qquad X(s_0) = X_0 . $$ {#eq:scv-linear-system}
La soluzione è di classe $C^1$, e se $A$ e $\mathbf{c}$ sono di classe $C^k$, allora $X$ è di classe $C^{k+1}$.
:::

::: proof
*Passo 1: la forma integrale.* Una $X$ continua risolve l'@eq:scv-linear-system se e solo se
$$ X(s) = X_0 + \int_{s_0}^s \big(A(u)X(u) + \mathbf{c}(u)\big)\,du \quad\text{per ogni } s \in [a, b] . $$ {#eq:scv-integral-form}
Se $X$ risolve il sistema, allora $X'$ è continua e la integriamo con il @thm:ftc-second. Se $X$ soddisfa l'@eq:scv-integral-form, allora la funzione integranda è continua, quindi $X$ è derivabile con $X' = AX + \mathbf{c}$ per il @thm:ftc-first, e $X(s_0) = X_0$.

*Passo 2: le iterate.* Poniamo $X_0(s) = X_0$ per ogni $s$, e
$$ X_{k+1}(s) = X_0 + \int_{s_0}^s \big(A(u)X_k(u) + \mathbf{c}(u)\big)\,du . $$
Ogni $X_k$ è continua su $[a, b]$, per induzione. Sia $M$ il valore massimo di $\lVert A(s) \rVert$ su $[a, b]$ e $C$ il valore massimo di $\lVert X_1(s) - X_0(s) \rVert$.

*Passo 3: le differenze diventano piccole.* Dimostriamo per induzione su $k$ che per ogni $s \in [a, b]$,
$$ \lVert X_{k+1}(s) - X_k(s) \rVert \le C\,\frac{M^k |s - s_0|^k}{k!} . $$ {#eq:scv-picard-bound}
Per $k = 0$ è la definizione di $C$. Se vale per $k - 1$, allora $X_{k+1}(s) - X_k(s) = \int_{s_0}^s A(u)\big(X_k(u) - X_{k-1}(u)\big)\,du$, e per l'@eq:scv-integral-norm, con $s \ge s_0$,
$$ \lVert X_{k+1}(s) - X_k(s) \rVert \le \int_{s_0}^s M \cdot C\,\frac{M^{k-1}(u - s_0)^{k-1}}{(k-1)!}\,du = C\,\frac{M^k (s - s_0)^k}{k!} . $$
Il caso $s < s_0$ è identico con gli estremi di integrazione scambiati.

*Passo 4: le iterate convergono.* Per l'@eq:scv-picard-bound ogni coordinata di $X_{k+1} - X_k$ ha modulo al più $C(M(b - a))^k/k!$ su $[a, b]$, e questi numeri formano una serie convergente, di somma $Ce^{M(b - a)}$. Per il criterio di Weierstrass (@thm:weierstrass-m-test) le somme $X_k = X_0 + \sum_{j<k}(X_{j+1} - X_j)$ convergono uniformemente su $[a, b]$ a una funzione continua $X$.

*Passo 5: il limite è una soluzione.* Poiché $\lVert A(X_k - X) \rVert \le M \lVert X_k - X \rVert$, le funzioni integrande $AX_k + \mathbf{c}$ convergono uniformemente ad $AX + \mathbf{c}$. Per il @thm:uniform-limit-integral possiamo passare al limite sotto l'integrale nella definizione di $X_{k+1}$, e $X$ soddisfa l'@eq:scv-integral-form. Per il Passo 1 risolve il sistema.

*Passo 6: unicità.* Sia $Y$ una seconda soluzione e $D$ il valore massimo di $\lVert X(s) - Y(s) \rVert$. Tutte e due soddisfano l'@eq:scv-integral-form, quindi $X - Y = \int_{s_0}^s A(X - Y)$. L'induzione del Passo 3 dà $\lVert X(s) - Y(s) \rVert \le D M^k|s - s_0|^k/k!$ per ogni $k$, e il secondo membro tende a $0$. Quindi $X = Y$.

*Passo 7: regolarità.* $X' = AX + \mathbf{c}$ è continua. Se $A$ e $\mathbf{c}$ sono di classe $C^k$ e $X$ è di classe $C^j$ con $j \le k$, allora $AX + \mathbf{c}$ è di classe $C^j$, quindi $X$ è di classe $C^{j+1}$. Partendo da $j = 1$ si arriva a $j = k + 1$.
:::

Lo stesso teorema vale per un'incognita matriciale, come in $F' = K(s)F$ con $F(s) \in \mathbb{R}^{3 \times 3}$. Leggiamo $F$ come un vettore di nove numeri: i prodotti $K F$ dipendono da lui in modo lineare. La prossima sezione usa il teorema così.

Due caratteristiche separano il caso lineare dal caso generale. La soluzione esiste su tutto l'intervallo $[a, b]$, per lungo che sia, perché la stima @eq:scv-picard-bound non richiede alcun vincolo su $X_0$. E la costante $M$ limita $A$, mentre N1 richiedeva una costante di Lipschitz del secondo membro; per un secondo membro lineare le due cose coincidono.

::: example ex:scv-picard-exponential (Iterate per una matrice costante)
Sia $A$ una matrice costante, $\mathbf{c} = \mathbf{0}$ e $s_0 = 0$. Allora $X_1(s) = X_0 + sAX_0$, $X_2(s) = X_0 + sAX_0 + \frac{s^2}{2}A^2X_0$, e per induzione
$$ X_k(s) = \Big(I + sA + \frac{s^2A^2}{2!} + \dots + \frac{s^kA^k}{k!}\Big)X_0 . $$
Queste sono le somme parziali della serie dell'[[matrix-exponential|esponenziale di una matrice]] (@def:matrix-exponential), e la soluzione è $X(s) = e^{sA}X_0$. Per $A = \begin{pmatrix} 0 & -1 \\ 1 & 0 \end{pmatrix}$ e $X_0 = (1, 0)$ la soluzione è $(\cos s, \sin s)$, la circonferenza unitaria percorsa a velocità unitaria.
:::

## Il teorema generale

Per un secondo membro non lineare la soluzione può finire prima della fine dell'intervallo: la soluzione $y = 1/(1 - x)$ di $y' = y^2$, $y(0) = 1$, tende all'infinito per $x \to 1$. Il teorema generale è locale.

::: theorem thm:scv-picard-lindelof (Picard-Lindelöf per sistemi)
Sia $U \subseteq \mathbb{R}^n$ aperto, $J$ un intervallo aperto e $\mathbf{f} : J \times U \to \mathbb{R}^n$ continua, con $\lVert \mathbf{f}(s, \mathbf{x}) - \mathbf{f}(s, \mathbf{y}) \rVert \le L \lVert \mathbf{x} - \mathbf{y} \rVert$ per ogni $s \in J$ e $\mathbf{x}, \mathbf{y} \in U$. Per ogni $s_0 \in J$ e $X_0 \in U$ esiste un intervallo $[s_0 - h, s_0 + h]$ con $h > 0$ su cui $X' = \mathbf{f}(s, X)$, $X(s_0) = X_0$ ha esattamente una soluzione. Se $\mathbf{f}$ è di classe $C^k$ con $k \ge 1$, la soluzione è una funzione di classe $C^k$ di $s$, $s_0$ e $X_0$ insieme.
:::

::: lean thm:scv-picard-lindelof
:::

La prima parte si dimostra come il @thm:picard-lindelof, con le lunghezze dei vettori al posto dei valori assoluti, e le stime del Passo 3 qui sopra. La seconda parte, la dipendenza regolare dai valori iniziali, richiede più lavoro; N4 la dimostra. Questo libro usa il teorema nel Capitolo 8, dove le geodetiche risolvono un sistema non lineare, e la dipendenza regolare rende l'applicazione esponenziale liscia. In Mathlib l'ipotesi del teorema è la struttura `IsPicardLindelof`.

::: check chk:scv-linear-ode
1. Calcola le prime tre iterate di Picard per $y' = 2sy$, $y(0) = 1$, e indovina la soluzione.
2. Perché il sistema $X' = A(s)X$, $X(s_0) = \mathbf{0}$ ha solo la soluzione $X = \mathbf{0}$?
3. Siano $X$ e $Y$ soluzioni di $X' = A(s)X$. Dimostra che se $X(s_1) = Y(s_1)$ per un $s_1 \in [a, b]$, allora $X = Y$ su $[a, b]$.
:::
