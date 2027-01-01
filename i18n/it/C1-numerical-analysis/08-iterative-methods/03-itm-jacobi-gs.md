---
title: Jacobi e Gauss-Seidel
source: content/C1-numerical-analysis/08-iterative-methods/03-itm-jacobi-gs.md
source_hash: "412f6d79"
translator: agent
reviewed_by: ""
---

Guarda un'equazione del problema modello, nel punto della griglia $(i, j)$:
$$ 4 u_{ij} - u_{i - 1, j} - u_{i + 1, j} - u_{i, j - 1} - u_{i, j + 1} = h^{2} f_{ij} . $$
Il metodo più semplice risolve ogni equazione rispetto alla propria incognita, usando le stime correnti al posto dei vicini. Il secondo metodo usa ogni nuovo valore appena lo conosce.

## L'iterazione di Jacobi

Scrivi $A = D - L - U$, dove $D$ è la diagonale di $A$, $-L$ è la parte sotto la diagonale e $-U$ quella sopra. Per il problema modello, $D = (4/h^{2}) I$, e $L$ e $U$ contengono gli elementi $1/h^{2}$ che collegano un punto ai suoi vicini prima e dopo di esso nell'ordine riga per riga.

::: definition def:itm-jacobi (Iterazione di Jacobi)
Sia $A$ con diagonale non nulla. L'**iterazione di Jacobi** è l'iterazione dello splitting $M = D$, $N = L + U$:
$$ x_{k + 1} = D^{-1} \bigl( (L + U) x_k + b \bigr) , \qquad (x_{k + 1})_i = \frac{1}{a_{ii}} \Bigl( b_i - \sum_{j \ne i} a_{ij} (x_k)_j \Bigr) . $$ {#eq:itm-jacobi}
La sua matrice di iterazione è $G_J = D^{-1}(L + U) = I - D^{-1} A$.
:::

::: lean def:itm-jacobi
:::

Ogni nuovo elemento usa solo il vecchio vettore, quindi tutti gli elementi si possono calcolare contemporaneamente. Per il problema modello, il nuovo valore è la media dei quattro vecchi vicini più $h^{2} f_{ij}/4$:

```go file=examples/C1/iterative/iterative.go region=jacobi
for i := 0; i < m; i++ {
    for j := 0; j < m; j++ {
        k := i*m + j
        s := h2 * b[k]
        if i > 0 {
            s += old[k-m]
        }
        if i < m-1 {
            s += old[k+m]
        }
        if j > 0 {
            s += old[k-1]
        }
        if j < m-1 {
            s += old[k+1]
        }
        x[k] = s / 4 // all four neighbours from the previous step
    }
}
```

Esempio: per
$$ A = \begin{pmatrix} 4 & -1 & 0 \\ -1 & 4 & -1 \\ 0 & -1 & 4 \end{pmatrix} , \qquad b = \begin{pmatrix} 3 \\ 2 \\ 3 \end{pmatrix} , \qquad x_0 = 0 , $$
la soluzione è $(1, 1, 1)$. Jacobi dà $x_1 = (0.75, 0.5, 0.75)$, poi $x_2 = (0.875, 0.875, 0.875)$, poi $x_3 = (0.96875, 0.9375, 0.96875)$. L'errore diminuisce di un fattore circa $\rho(G_J) = \sqrt{2}/4 \approx 0.35$ per passo.

Un caso contrario: la matrice $\begin{pmatrix} 0 & 1 \\ 1 & 0 \end{pmatrix}$ è invertibile, ma l'iterazione di Jacobi non è definita per essa, perché $D = 0$ non è invertibile. Scambia prima le due righe.

Quando Jacobi converge? Un caso facile sono le matrici [diagonalmente dominanti]{.idx} del Capitolo 7 (@def:dls-diagonally-dominant).

::: theorem thm:itm-jacobi-dominant (Jacobi converge per matrici diagonalmente dominanti)
Se $A$ è strettamente diagonalmente dominante per righe, allora $\lVert G_J \rVert_\infty < 1$, e l'iterazione di Jacobi converge per ogni punto di partenza, con $\lVert e_k \rVert_\infty \le \lVert G_J \rVert_\infty^{k} \lVert e_0 \rVert_\infty$.
:::

::: proof
Gli elementi di $G_J = I - D^{-1} A$ sono $0$ sulla diagonale e $-a_{ij}/a_{ii}$ fuori da essa. La norma $\infty$ è la massima somma di riga dei valori assoluti (@prop:man-norm-formulas):
$$ \lVert G_J \rVert_\infty = \max_i \sum_{j \ne i} \frac{\lvert a_{ij} \rvert}{\lvert a_{ii} \rvert} < 1 , $$
per la dominanza stretta. Allora $\lVert e_k \rVert_\infty = \lVert G_J^{k} e_0 \rVert_\infty \le \lVert G_J \rVert_\infty^{k} \lVert e_0 \rVert_\infty$.
:::

::: lean thm:itm-jacobi-dominant
:::

::: pitfall pit:itm-weak-dominance
Attenzione: il problema modello non è strettamente diagonalmente dominante. In un punto con quattro vicini interni, $\lvert a_{ii} \rvert = 4/h^{2}$ è uguale alla somma degli altri elementi, e il teorema dà solo $\lVert G_J \rVert_\infty = 1$. In realtà Jacobi converge sul problema modello, ma servono gli autovalori per vederlo. Le matrici definite positive non aiutano in generale: Jacobi può divergere su una matrice simmetrica definita positiva (@exr:itm-jacobi-spd-diverges).
:::

## L'iterazione di Gauss-Seidel

La passata di Jacobi spreca informazioni. Quando raggiunge l'incognita $x_i$, ha già calcolato i nuovi valori di $x_1, \dots, x_{i - 1}$, ma usa quelli vecchi.

::: definition def:itm-gauss-seidel (Iterazione di Gauss-Seidel)
Sia $A$ con diagonale non nulla. L'**iterazione di Gauss-Seidel** è l'iterazione dello splitting $M = D - L$, $N = U$:
$$ (x_{k + 1})_i = \frac{1}{a_{ii}} \Bigl( b_i - \sum_{j < i} a_{ij} (x_{k + 1})_j - \sum_{j > i} a_{ij} (x_k)_j \Bigr) , \qquad i = 1, \dots, n . $$ {#eq:itm-gauss-seidel}
La sua matrice di iterazione è $G_{GS} = (D - L)^{-1} U$.
:::

::: lean def:itm-gauss-seidel
:::

In forma matriciale, $(D - L) x_{k + 1} = U x_k + b$, un sistema triangolare inferiore. In pratica si sovrascrive $x$ sul posto e serve un solo vettore. Il risultato dipende dall'ordine delle incognite. Il codice Go della sezione seguente con $\omega = 1$ è Gauss-Seidel nell'ordine riga per riga.

Esempio: sul sistema $3 \times 3$ di prima, Gauss-Seidel dà $x_1 = (0.75, 0.6875, 0.921875)$ e $x_2 = (0.921875, 0.9609375, 0.990234375)$. L'errore dopo due passi è circa $0.08$, contro $0.125$ per Jacobi.

Un caso contrario: Gauss-Seidel non è un metodo simmetrico. Per $A$ simmetrica la sua $M = D - L$ non è simmetrica, e una passata nell'ordine inverso dà un risultato diverso. Una passata in avanti seguita da una passata all'indietro è il metodo del [Gauss-Seidel simmetrico]{.idx}.

::: proposition prop:itm-gauss-seidel-spd (Gauss-Seidel converge per matrici definite positive) {lean="none: the proof needs the energy norm of a positive definite matrix and the spectral radius of a matrix, and it is long"}
Se $A$ è reale simmetrica definita positiva, allora $\rho(G_{GS}) < 1$, e l'iterazione di Gauss-Seidel converge per ogni punto di partenza.
:::

::: proof
Poiché $A$ è simmetrica, $U = L^{\mathsf T}$. Gli elementi diagonali $a_{ii} = e_i^{\mathsf T} A e_i$ sono positivi. Sia $\lambda$ un autovalore di $G_{GS} = (D - L)^{-1} L^{\mathsf T}$ con un autovettore complesso $v \ne 0$. Allora $L^{\mathsf T} v = \lambda (D - L) v$. Moltiplica a sinistra per $v^{*}$ e poni
$$ \delta = v^{*} D v > 0 , \qquad \alpha = v^{*} L v = a + \mathrm{i} c . $$
Poiché $L$ è reale, $v^{*} L^{\mathsf T} v = \overline{v^{*} L v} = \bar{\alpha}$, e quindi $\bar{\alpha} = \lambda (\delta - \alpha)$. Inoltre
$$ v^{*} A v = v^{*} (D - L - L^{\mathsf T}) v = \delta - \alpha - \bar{\alpha} = \delta - 2a > 0 , $$
perché $A$ è definita positiva. In particolare $\delta - a > a$, e $\delta - \alpha \ne 0$, poiché $\delta - \alpha = 0$ significherebbe $a = \delta$ e $\delta - 2a = -\delta < 0$. Quindi $\lambda = \bar{\alpha} / (\delta - \alpha)$, e
$$ \lvert \lambda \rvert^{2} = \frac{a^{2} + c^{2}}{(\delta - a)^{2} + c^{2}} . $$
Il numeratore è minore del denominatore se e solo se $a^{2} < (\delta - a)^{2}$, cioè $\delta(\delta - 2a) > 0$. Entrambi i fattori sono positivi, quindi $\lvert \lambda \rvert < 1$.
:::

## Tassi di convergenza sul problema modello

Per il problema modello possiamo calcolare esattamente entrambi i raggi spettrali, da una proprietà dell'ordine riga per riga. Dai al punto $(i, j)$ il [livello]{.idx} $s = i + j$. Un vicino che viene prima di $(i, j)$ nell'ordine, $(i - 1, j)$ o $(i, j - 1)$, ha livello $s - 1$, e un vicino che viene dopo ha livello $s + 1$. Quindi $L$ collega ogni livello a quello inferiore, e $U$ lo collega a quello superiore.

::: proposition prop:itm-model-rates (Jacobi e Gauss-Seidel sul problema modello) {lean="none: the proof needs all the eigenvalues of the model problem, and this library has only some of them"}
Per il problema modello con $h = 1/(m + 1)$, nell'ordine riga per riga,
$$ \rho(G_J) = \cos \pi h , \qquad \rho(G_{GS}) = \cos^{2} \pi h . $$
Più precisamente, ogni autovalore non nullo di $G_{GS}$ è il quadrato di un autovalore di $G_J$.
:::

::: proof
Jacobi: $G_J = I - \frac{h^{2}}{4} A_2$ ha gli autovettori $v_{kl}$ della @prop:itm-laplacian-eigen e gli autovalori
$$ 1 - \sin^{2} \frac{k\pi h}{2} - \sin^{2} \frac{l\pi h}{2} = \frac{\cos k\pi h + \cos l\pi h}{2} , $$
per $2 \sin^{2} t = 1 - \cos 2t$. Il valore assoluto massimo è in $k = l = 1$ e in $k = l = m$, dove vale $\cos \pi h$, poiché $\cos m\pi h = -\cos \pi h$.

Gauss-Seidel: poni $B_L = D^{-1} L$ e $B_U = D^{-1} U$, così che $G_J = B_L + B_U$. Per un numero $t \ne 0$ sia $S_t$ la matrice diagonale con elemento $t^{s}$ in un punto di livello $s$. L'elemento $(p, q)$ di $S_t^{-1} B_L S_t$ è $t^{-s_p} (B_L)_{pq} t^{s_q}$. Non è zero solo se $s_q = s_p - 1$, e allora vale $t^{-1} (B_L)_{pq}$. Allo stesso modo $S_t^{-1} B_U S_t = t B_U$, quindi
$$ S_t^{-1} (B_L + B_U) S_t = t^{-1} B_L + t B_U . $$
Quindi $t^{-1} B_L + t B_U$ ha gli stessi autovalori di $G_J$ per ogni $t \ne 0$.

Ora sia $\lambda \ne 0$ e scegli $t$ con $t^{2} = \lambda$. Poiché $\lambda I - G_{GS} = (D - L)^{-1} \bigl( \lambda (D - L) - U \bigr)$, il numero $\lambda$ è un autovalore di $G_{GS}$ esattamente quando $\lambda I - \lambda B_L - B_U$ è singolare. La formula sopra con $t^{-1}$ al posto di $t$ mostra che
$$ \lambda B_L + B_U = t \, (t B_L + t^{-1} B_U) = t \, S_{1/t}^{-1} G_J S_{1/t} , $$
quindi $\lambda I - \lambda B_L - B_U$ è simile a $t (t I - G_J)$. Quindi $\lambda \ne 0$ è un autovalore di $G_{GS}$ esattamente quando $t$ è un autovalore di $G_J$. Con $t = -1$ la formula mostra che $-G_J$ è simile a $G_J$, quindi gli autovalori di $G_J$ vengono a coppie $\pm \mu$, e la scelta della radice quadrata non conta. Così gli autovalori non nulli di $G_{GS}$ sono i numeri $\mu^{2}$, e il più grande è $\cos^{2} \pi h$.
:::

Le matrici con la proprietà del livello sono dette [ordinate in modo coerente]{.idx}. L'ordine rosso-nero, che numera prima tutti i punti con $i + j$ pari, è anch'esso ordinato in modo coerente, e il risultato vale anche per esso.

Per $h$ piccolo, $\cos \pi h \approx 1 - \frac{\pi^{2} h^{2}}{2}$ e $\cos^{2} \pi h \approx 1 - \pi^{2} h^{2}$. Un passo di Gauss-Seidel vale due passi di Jacobi. Per l'@eq:itm-steps, otto cifre richiedono circa $3.7/h^{2}$ passi di Jacobi. Per $m = 16$, $h = 1/17$, la formula dà 1073 passi, e il codice Go esegue 1064 passi di Jacobi e 533 passi di Gauss-Seidel per ridurre il residuo di un fattore $10^{8}$.

Perché i metodi sono lenti? La @fig:itm-smoothing mostra Jacobi sul problema monodimensionale, dove $G_J = I - \frac{h^{2}}{2} A_1$ moltiplica il modo $\sin k\pi x$ per $\cos k\pi h$. Le oscillazioni rapide si spengono in pochi passi. La parte liscia dell'errore, con $k = 1$, ha il fattore $\cos \pi h \approx 1 - \pi^{2} h^{2}/2$, e si riduce appena.

::: figure fig:itm-smoothing {fig=c1-itm-smoothing width=0.95}
L'iterazione di Jacobi sul problema modello monodimensionale con $m = 63$ e $b = 0$, così che $x_k$ è l'errore. Il punto di partenza è $\sin \pi x + 0.5 \sin 10\pi x + 0.4 \sin 25\pi x$; la curva grigia è $\sin \pi x$. Dopo 5 passi il modo $k = 25$ ha il fattore $\cos^{5}(25\pi/64) < 0.01$, e dopo 50 passi il modo $k = 10$ è scomparso, ma il modo liscio conserva una frazione $\cos^{50}(\pi/64) > 0.94$ della sua ampiezza.
:::

Un metodo che rimuove rapidamente la parte ruvida dell'errore è detto [lisciatore]{.idx}. I metodi [multigrid]{.idx} correggono l'errore liscio che resta su una griglia più larga, dove appare ruvido.

::: pitfall pit:itm-jacobi-high-modes
Attenzione: Jacobi non smorza tutti i modi ruvidi. Nella @fig:itm-smoothing i modi con $k$ vicino a $m$ hanno il fattore $\cos k\pi h \approx -1$, e cambiano segno a ogni passo ma conservano la loro ampiezza. Per l'uso come lisciatore si prende il metodo di [Jacobi smorzato]{.idx} $x_{k + 1} = x_k + \frac{2}{3} D^{-1}(b - A x_k)$, i cui fattori $1 - \frac{2}{3}(1 - \cos k\pi h)$ stanno in $[-\frac{1}{3}, \frac{1}{3}]$ per tutti $k > m/2$.
:::

::: check chk:itm-jacobi-gs
1. Esegui un passo di Jacobi e un passo di Gauss-Seidel per $\begin{pmatrix} 2 & 1 \\ 1 & 2 \end{pmatrix} x = \begin{pmatrix} 3 \\ 3 \end{pmatrix}$ partendo da $x_0 = 0$.
2. Perché la passata di Jacobi può essere eseguita in parallelo mentre quella di Gauss-Seidel nell'ordine riga per riga non può?
3. Quanti passi di Gauss-Seidel richiede all'incirca il problema modello con $h = 1/101$ per otto cifre?
:::
