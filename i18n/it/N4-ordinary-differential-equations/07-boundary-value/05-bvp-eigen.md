---
title: "Il problema agli autovalori y'' + λy = 0"
source: content/N4-ordinary-differential-equations/07-boundary-value/05-bvp-eigen.md
source_hash: "1febcbfb"
translator: agent
reviewed_by: ""
---

Una corda di lunghezza $L$ con estremi fissi vibra in modi: profili $y(t)$ che nel tempo mantengono la forma e cambiano solo ampiezza. Ogni modo risolve $y'' + \lambda y = 0$ con $y(0) = y(L) = 0$, dove $\lambda$ è legato alla frequenza. Una soluzione non nulla esiste solo per valori speciali di $\lambda$.

## Autovalori e autofunzioni

::: definition def:bvp-eigenvalue (Problema agli autovalori)
Sia $L y = y'' + p y' + q y$ con condizioni omogenee $B_1 y = B_2 y = 0$ su $[a, b]$. Il **problema agli autovalori** chiede di trovare i numeri $\lambda$ tali che
$$ L y + \lambda y = 0 , \qquad B_1 y = B_2 y = 0 $$ {#eq:bvp-eigen-problem}
abbia una soluzione $y \ne 0$. Un tale $\lambda$ è un autovalore del problema, e una tale $y$ è un'autofunzione relativa a $\lambda$.
:::

::: lean def:bvp-eigenvalue
:::

Con $L y = y''$ il problema è $-y'' = \lambda y$. L'operatore $y \mapsto -y''$ sulle funzioni che soddisfano le condizioni gioca il ruolo di una matrice, e la definizione è quella di un [[eigenvalue|autovalore]] in A1, con funzioni al posto dei vettori. Per il @thm:bvp-alternative, $\lambda$ è un autovalore esattamente quando il problema $L y + \lambda y = g$ con queste condizioni è nel secondo caso.

::: proposition prop:bvp-dirichlet-eigen (Autovalori di $-y'' = \lambda y$)
Su $[0, L]$ gli autovalori reali e le autofunzioni di $-y'' = \lambda y$ sono i seguenti.

1. Condizioni di Dirichlet $y(0) = y(L) = 0$: $\lambda_n = \big( \frac{n\pi}{L} \big)^2$ per $n \ge 1$, con le autofunzioni $\sin \frac{n\pi t}{L}$.
2. Condizioni di Neumann $y'(0) = y'(L) = 0$: $\lambda_n = \big( \frac{n\pi}{L} \big)^2$ per $n \ge 0$, con le autofunzioni $\cos \frac{n\pi t}{L}$.
3. Condizioni periodiche $y(0) = y(L)$, $y'(0) = y'(L)$: $\lambda_n = \big( \frac{2n\pi}{L} \big)^2$ per $n \ge 0$. Per $n = 0$ le autofunzioni sono le costanti, e per $n \ge 1$ sono tutte le funzioni $c_1 \cos \frac{2n\pi t}{L} + c_2 \sin \frac{2n\pi t}{L}$ con $(c_1, c_2) \ne (0, 0)$.

In ogni caso le autofunzioni sono uniche a meno di un fattore costante, tranne nel caso periodico con $n \ge 1$, dove formano uno spazio di dimensione $2$ privo della funzione nulla.
:::

::: proof
Per prima cosa, $\lambda \ge 0$. Sia $y \ne 0$ soluzione di $-y'' = \lambda y$ con una delle tre condizioni. Moltiplichiamo per $y$ e integriamo per parti:
$$ \lambda \int_0^L y^2 \, dt = -\int_0^L y'' y \, dt = \int_0^L y'^2 \, dt - \big[ y' y \big]_0^L . $$
Il termine di bordo è $0$ in ogni caso: nel primo $y$ si annulla agli estremi, nel secondo lo fa $y'$, e nel terzo i valori in $0$ e $L$ coincidono. Quindi $\lambda = \int y'^2 / \int y^2 \ge 0$. Se $\lambda = 0$, allora $y' = 0$ e $y$ è una costante, che soddisfa le condizioni di Neumann e quelle periodiche ma non quelle di Dirichlet, a meno che non sia $0$.

Ora sia $\lambda = \mu^2$ con $\mu > 0$, quindi $y = c_1 \cos \mu t + c_2 \sin \mu t$ e $y' = \mu (-c_1 \sin \mu t + c_2 \cos \mu t)$. Per le condizioni di Dirichlet $y(0) = 0$ dà $c_1 = 0$, e $y(L) = c_2 \sin \mu L = 0$ con $c_2 \ne 0$ richiede $\mu L = n\pi$. Per le condizioni di Neumann $y'(0) = 0$ dà $c_2 = 0$, e $y'(L) = -c_1 \mu \sin \mu L = 0$ richiede $\mu L = n \pi$. Per le condizioni periodiche le due equazioni sono
$$ c_1 (\cos \mu L - 1) + c_2 \sin \mu L = 0 , \qquad -c_1 \sin \mu L + c_2 (\cos \mu L - 1) = 0 . $$
Il determinante di questo sistema è $(\cos \mu L - 1)^2 + \sin^2 \mu L = 2 - 2 \cos \mu L$. È $0$ esattamente quando $\mu L = 2n\pi$, e allora tutti e quattro i coefficienti sono $0$, quindi ogni coppia $(c_1, c_2)$ è una soluzione.
:::

::: lean prop:bvp-dirichlet-eigen
:::

La stessa integrazione per parti con il coniugato complesso $\bar y$ al posto di $y$ mostra che non esistono altri autovalori complessi. Per il problema di Dirichlet l'autofunzione $\sin \frac{n\pi t}{L}$ ha esattamente $n - 1$ zeri all'interno dell'intervallo, come mostra la @fig:bvp-eigenfunctions per $L = 1$.

::: figure fig:bvp-eigenfunctions {fig=n4-bvp-eigenfunctions width=1.0}
Le autofunzioni $\sin n\pi t$ di $-y'' = \lambda y$ su $[0, 1]$ con $y(0) = y(1) = 0$, per $n = 1$ (linea continua), $2$ (tratteggiato), $3$ (punteggiato) e $4$ (tratto-punto). Gli autovalori sono $\pi^2$, $4\pi^2$, $9\pi^2$ e $16\pi^2$. La funzione $n$-esima ha $n - 1$ zeri all'interno dell'intervallo.
:::

## Ortogonalità

Le autofunzioni relative ad autovalori diversi sono ortogonali. Siano $-y'' = \lambda y$ e $-z'' = \mu z$ con condizioni di Dirichlet. Per l'@eq:bvp-green-identity con $L y = y''$,
$$ (\lambda - \mu) \int_0^L y z \, dt = \int_0^L \big( -y'' z + y z'' \big) \, dt = 0 , $$
quindi $\int_0^L y z \, dt = 0$ quando $\lambda \ne \mu$. Lo stesso vale per le condizioni di Neumann e quelle periodiche, dove si annulla anche il termine di bordo dell'@eq:bvp-lagrange. Per $L = 1$ si ottiene
$$ \int_0^1 \sin (n\pi t) \sin (m\pi t) \, dt = \begin{cases} 0 , & n \ne m , \\ \frac12 , & n = m , \end{cases} $$ {#eq:bvp-sine-orthogonal}
dove il caso $n = m$ segue da $\sin^2 x = \frac12 (1 - \cos 2x)$. Le funzioni $\sqrt{2} \sin n\pi t$ formano un insieme ortonormale rispetto al prodotto interno $\langle f, g \rangle = \int_0^1 f g \, dt$ di A2.

## Una prima occhiata alle serie di Fourier

Se una funzione $f$ su $[0, 1]$ è una somma $f(t) = \sum_{n \ge 1} b_n \sin n\pi t$ convergente uniformemente, allora moltiplicando per $\sin m\pi t$, integrando termine a termine e usando l'@eq:bvp-sine-orthogonal si ottiene
$$ b_n = 2 \int_0^1 f(t) \sin n\pi t \, dt . $$ {#eq:bvp-sine-coefficient}
Questa è la serie di Fourier di seni di $f$, lo sviluppo di $f$ nelle autofunzioni del problema di Dirichlet. Il problema di Neumann dà la serie di coseni, e il problema periodico su $[0, 2\pi]$ dà la serie completa $\frac{a_0}{2} + \sum_n (a_n \cos nt + b_n \sin nt)$.

::: example ex:bvp-sine-series (La serie di seni della parabola)
Sia $f(t) = t (1 - t)$. Due integrazioni per parti nell'@eq:bvp-sine-coefficient danno
$$ b_n = \frac{4 \big( 1 - (-1)^n \big)}{n^3 \pi^3} , $$
che vale $\frac{8}{n^3 \pi^3}$ per $n$ dispari e $0$ per $n$ pari. Quindi la serie è
$$ \frac{8}{\pi^3} \Big( \sin \pi t + \frac{\sin 3\pi t}{27} + \frac{\sin 5\pi t}{125} + \cdots \Big) . $$
I suoi termini sono in valore assoluto al massimo $\frac{8}{\pi^3 n^3}$, quindi converge uniformemente su $[0, 1]$. Già il primo termine $\frac{8}{\pi^3} \sin \pi t$ differisce da $f$ meno di $0.011$.
:::

Che la serie converga a $f$, e non a un'altra funzione, è un enunciato di completezza: nessuna funzione continua non nulla è ortogonale a tutte le $\sin n\pi t$. Il Capitolo 8 lo dimostra per le autofunzioni di ogni problema regolare di Sturm-Liouville. L'@exr:bvp-fourier-tent lo usa in $t = \frac12$.

Le autofunzioni risolvono problemi al contorno. Se $g = \sum_n g_n \sin n\pi t$, allora $-y'' = g$ con $y(0) = y(1) = 0$ ha soluzione $y = \sum_n \frac{g_n}{n^2 \pi^2} \sin n\pi t$, poiché $-y''$ moltiplica l'$n$-esimo termine per $n^2 \pi^2$. Nel linguaggio della @sec:bvp-green, l'operatore $\mathcal{G}$ con il nucleo dell'@eq:bvp-green-tent soddisfa
$$ \int_0^1 G_0(t, s) \sin (n\pi s) \, ds = \frac{1}{n^2 \pi^2} \sin n\pi t . $$ {#eq:bvp-green-eigen}
Quindi $\sin n\pi t$ è un'autofunzione dell'operatore simmetrico compatto $\mathcal{G}$ con autovalore $1 / \lambda_n$, e questi autovalori tendono a $0$, come deve accadere per un operatore compatto.

::: check chk:bvp-eigen
1. Trova gli autovalori e le autofunzioni di $-y'' = \lambda y$ su $[0, 2]$ con $y(0) = y(2) = 0$.
2. Trova gli autovalori e le autofunzioni di $-y'' = \lambda y$ su $[0, 1]$ con $y(0) = 0$ e $y'(1) = 0$.
3. Calcola il coefficiente $b_1$ della serie di seni di $f = 1$ su $[0, 1]$.
:::
