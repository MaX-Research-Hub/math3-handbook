---
title: Lo spazio delle soluzioni
source: content/N4-ordinary-differential-equations/05-variable-coefficients/02-lvar-solution-space.md
source_hash: "6bd0bb76"
translator: agent
reviewed_by: ""
---

Per una matrice costante, nel Capitolo 2 abbiamo trovato che le soluzioni di $\mathbf{x}' = A\mathbf{x}$ sono le funzioni $e^{tA}\mathbf{c}$ e formano uno spazio di dimensione $n$ (@cor:lsys-solution-space). La dimostrazione usava l'esponenziale. Per una matrice variabile la stessa conclusione segue da esistenza e unicità, senza l'esponenziale.

## La dimensione

Sia $S$ l'insieme di tutte le soluzioni dell'@eq:lvar-homogeneous su $J$. Se $\mathbf{x}$ e $\mathbf{y}$ stanno in $S$ e $c$ è un numero, allora $(\mathbf{x} + c\mathbf{y})' = A(\mathbf{x} + c\mathbf{y})$, quindi $S$ è un sottospazio dello spazio vettoriale di tutte le funzioni $J \to \mathbb{R}^n$.

::: theorem thm:lvar-dimension (Le soluzioni formano uno spazio di dimensione n)
Per ogni $t_0 \in J$ l'applicazione $E_{t_0} \colon S \to \mathbb{R}^n$, $\mathbf{x} \mapsto \mathbf{x}(t_0)$, è un isomorfismo lineare. In particolare $\dim S = n$.
:::

::: proof
L'applicazione $E_{t_0}$ è lineare, poiché il valore di una somma in $t_0$ è la somma dei valori. Per il @thm:lvar-global, per ogni $\boldsymbol{\xi} \in \mathbb{R}^n$ esiste una soluzione su $J$ con $\mathbf{x}(t_0) = \boldsymbol{\xi}$, quindi $E_{t_0}$ è suriettiva. Se $E_{t_0}\mathbf{x} = \mathbf{0}$, allora $\mathbf{x}$ e la funzione nulla sono due soluzioni con lo stesso valore in $t_0$, e l'unicità nel @thm:lvar-global dà $\mathbf{x} = \mathbf{0}$. Quindi $E_{t_0}$ è iniettiva.
:::

Un isomorfismo porta vettori indipendenti in vettori indipendenti e viceversa. Quindi per le soluzioni $\mathbf{x}_1, \dots, \mathbf{x}_n$ le seguenti condizioni sono equivalenti: sono linearmente indipendenti come funzioni su $J$; i loro valori in un punto $t_0$ sono indipendenti; i loro valori in ogni punto di $J$ sono indipendenti. Per funzioni che non sono soluzioni di un unico sistema questo non vale. Le funzioni $(1, t)$ e $(t, t^2)$ sono indipendenti come funzioni, ma per ogni $t$ il secondo valore è $t$ volte il primo.

Lo stesso vale per un'equazione di ordine $n$. L'applicazione $y \mapsto (y, y', \dots, y^{(n-1)})$ è un isomorfismo lineare dalle soluzioni dell'@eq:lvar-order-n con $g = 0$ alle soluzioni del sistema associato. Quindi le soluzioni di un'equazione lineare omogenea di ordine $n$ su $J$ formano uno spazio di dimensione $n$, come nel caso a coefficienti costanti del @thm:lsys-order-n-basis.

## Matrici fondamentali

Una base di $S$ è il modo giusto di scrivere tutte le soluzioni in una volta.

::: definition def:lvar-fundamental-matrix (Sistema fondamentale e matrice fondamentale)
Una base $\mathbf{x}_1, \dots, \mathbf{x}_n$ dello spazio $S$ delle soluzioni dell'@eq:lvar-homogeneous è un **sistema fondamentale**. La funzione a valori matrici $X(t)$ con colonne $\mathbf{x}_1(t), \dots, \mathbf{x}_n(t)$ è una **matrice fondamentale**. Per $s \in J$, la matrice fondamentale con $X(s) = I$ è la **matrice principale** $\Phi(t, s)$.
:::

::: lean def:lvar-fundamental-matrix
:::

Una funzione a valori matrici $X$ risolve l'equazione matriciale $X' = A(t) X$ esattamente quando ciascuna delle sue colonne risolve l'@eq:lvar-homogeneous. Per il @thm:lvar-dimension una soluzione $X$ dell'equazione matriciale è una matrice fondamentale esattamente quando $X(t_0)$ è invertibile per un certo $t_0$, e allora $X(t)$ è invertibile per ogni $t \in J$. La $k$-esima colonna di $\Phi(t, s)$ è la soluzione con valore $\mathbf{e}_k$ in $t = s$, quindi $\Phi(t, s)$ esiste per il @thm:lvar-global, e la soluzione con $\mathbf{x}(s) = \boldsymbol{\xi}$ è
$$ \mathbf{x}(t) = \Phi(t, s) \boldsymbol{\xi} . $$ {#eq:lvar-principal-solution}
Quindi $\Phi(t, s)$ è l'applicazione lineare che porta lo stato al tempo $s$ allo stato al tempo $t$. Per una matrice costante, $\Phi(t, s) = e^{(t - s)A}$.

::: proposition prop:lvar-principal (Proprietà della matrice principale)
Sia $X$ una matrice fondamentale dell'@eq:lvar-homogeneous e siano $r, s, t \in J$. Allora:

1. $\Phi(t, s) = X(t) X(s)^{-1}$.
2. $\Phi(t, t) = I$, $\Phi(t, s) \Phi(s, r) = \Phi(t, r)$ e $\Phi(s, t) = \Phi(t, s)^{-1}$.
3. Le matrici fondamentali sono le funzioni $X(t) = \Phi(t, s) C$ con $C$ matrice costante invertibile.
:::

::: proof
Per il punto 1, $Y(t) = X(t) X(s)^{-1}$ risolve $Y' = X' X(s)^{-1} = A(t) Y$ e $Y(s) = I$. Ogni colonna di $Y$ e di $\Phi(\cdot, s)$ è una soluzione con lo stesso valore in $s$, quindi $Y = \Phi(\cdot, s)$ per unicità. Il punto 2 segue dal punto 1: $X(t) X(s)^{-1} X(s) X(r)^{-1} = X(t) X(r)^{-1}$, e l'inversa di $X(t) X(s)^{-1}$ è $X(s) X(t)^{-1}$. Per il punto 3, il punto 1 dà $X(t) = \Phi(t, s) X(s)$, con $C = X(s)$ invertibile. Viceversa $\Phi(t, s) C$ risolve l'equazione matriciale ed è invertibile in $t = s$.
:::

La regola $\Phi(t, s)\Phi(s, r) = \Phi(t, r)$ dice che andare da $r$ a $s$ e poi da $s$ a $t$ equivale ad andare da $r$ a $t$. Per un sistema autonomo questa era la legge di gruppo del flusso, $\varphi_t \circ \varphi_s = \varphi_{t + s}$ (@def:exu-flow). Per un sistema che dipende dal tempo, l'applicazione dipende dall'istante iniziale e da quello finale, e non solo dalla loro differenza.

## L'equazione di Airy

Per l'equazione di Airy $y'' = ty$ le due funzioni di Airy $\mathrm{Ai}$ e $\mathrm{Bi}$ sono le soluzioni con
$$ \mathrm{Ai}(0) = 0.35503, \quad \mathrm{Ai}'(0) = -0.25882, \quad \mathrm{Bi}(0) = 0.61493, \quad \mathrm{Bi}'(0) = 0.44829 , $$
con cinque cifre. Il Capitolo 6 dà i loro valori esatti e le loro serie. I vettori $(\mathrm{Ai}(0), \mathrm{Ai}'(0))$ e $(\mathrm{Bi}(0), \mathrm{Bi}'(0))$ sono indipendenti, quindi $\mathrm{Ai}, \mathrm{Bi}$ è un sistema fondamentale, e ogni soluzione è $c_1 \mathrm{Ai} + c_2 \mathrm{Bi}$. La @fig:lvar-basis le mostra. Per trovare le costanti dalle condizioni iniziali assegnate si risolve un sistema $2 \times 2$. Per $y(0) = 1$, $y'(0) = 0$, la regola di Cramer dà $c_1 = \pi \, \mathrm{Bi}'(0) = 1.40834$ e $c_2 = -\pi \, \mathrm{Ai}'(0) = 0.81311$. Il fattore $\pi$ viene dal determinante del sistema, che la @sec:lvar-wronskian calcola.

::: figure fig:lvar-basis {fig=n4-lvar-basis width=0.8}
Le funzioni di Airy $\mathrm{Ai}$ (linea continua) e $\mathrm{Bi}$ (linea tratteggiata) su $[-8, 2]$, un sistema fondamentale di $y'' = ty$. Per $t < 0$ l'equazione è $y'' + |t| y = 0$, una molla che diventa sempre più rigida quando $t$ diminuisce, ed entrambe le funzioni oscillano con zeri sempre più vicini. Per $t > 0$, $\mathrm{Ai}$ decade e $\mathrm{Bi}$ cresce. La curva punteggiata è la soluzione con $y(0) = 1$ e $y'(0) = 0$, che è $1.408 \, \mathrm{Ai} + 0.813 \, \mathrm{Bi}$.
:::

## Matrici variabili non commutano

Per $n = 1$ l'equazione $x' = a(t) x$ ha $\Phi(t, s) = \exp \int_s^t a$. La formula analoga per le matrici, $\exp \int_s^t A$, in generale è sbagliata.

::: example ex:lvar-noncommuting (L'esponenziale dell'integrale non funziona)
Sia $A(t) = \begin{bmatrix} 1 & t \\ 0 & 0 \end{bmatrix}$ e $s = 0$. La seconda coordinata di una soluzione è costante, $x_2 = c_2$, e la prima risolve $x_1' = x_1 + t c_2$. Da $\mathbf{x}(0) = \mathbf{e}_1$ si ottiene $x_1 = e^t$, e da $\mathbf{x}(0) = \mathbf{e}_2$ si ottiene $x_1 = e^t - t - 1$. Quindi
$$ \Phi(t, 0) = \begin{bmatrix} e^t & e^t - t - 1 \\ 0 & 1 \end{bmatrix} . $$
L'integrale $B = \int_0^t A = \begin{bmatrix} t & t^2/2 \\ 0 & 0 \end{bmatrix}$ soddisfa $B^2 = tB$, quindi $e^B = I + \frac{e^t - 1}{t} B$, e il suo elemento in alto a destra è $\frac{t}{2}(e^t - 1)$. Per $t = 1$ i due elementi sono $e - 2 = 0.718$ e $\frac12(e - 1) = 0.859$. La formula non funziona perché $A(t)A(s) \ne A(s)A(t)$ per $t \ne s$. Se tutti i valori $A(t)$ commutano tra loro, allora $\Phi(t, s) = \exp \int_s^t A$ (@exr:lvar-scalar-multiple).
:::

::: check chk:lvar-solution-space
1. Dimostra che $\mathbf{x}_1 = (e^t, 0)$ e $\mathbf{x}_2 = (t e^t, e^t)$ formano un sistema fondamentale di $\mathbf{x}' = \begin{bmatrix} 1 & 1 \\ 0 & 1 \end{bmatrix} \mathbf{x}$, e trova $\Phi(t, 0)$.
2. Le funzioni $(\cos t, \sin t)$ e $(-\sin t, \cos t)$ possono essere soluzioni di un unico sistema $\mathbf{x}' = A(t)\mathbf{x}$? E $(1, t)$ e $(t, t^2)$?
3. Esprimi $\Phi(t, s)$ tramite $\Phi(\cdot, 0)$.
:::
