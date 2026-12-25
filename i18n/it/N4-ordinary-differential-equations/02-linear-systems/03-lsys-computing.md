---
title: Calcolo dell'esponenziale
source: content/N4-ordinary-differential-equations/02-linear-systems/03-lsys-computing.md
source_hash: "d60f21ba"
translator: agent
reviewed_by: ""
---

La serie definisce $e^{tA}$, ma è un modo poco pratico per ricavarne una formula. Questa sezione presenta tre metodi che terminano dopo un numero finito di passi: tramite gli autovettori, tramite la forma di Jordan e tramite il teorema di Cayley-Hamilton. Il terzo richiede soltanto gli autovalori.

## Autovettori e autovalori complessi

Se $A$ ammette una base di autovettori $\mathbf{v}_1, \dots, \mathbf{v}_n$ con autovalori $\lambda_1, \dots, \lambda_n$, allora il @thm:exp-diagonal dà $e^{tA} = Pe^{tD}P^{-1}$, dove $P$ ha per colonne gli $\mathbf{v}_j$ e $D = \operatorname{diag}(\lambda_1, \dots, \lambda_n)$. In termini di soluzioni, la soluzione con $\mathbf{x}(0) = c_1 \mathbf{v}_1 + \dots + c_n \mathbf{v}_n$ è
$$ \mathbf{x}(t) = c_1 e^{\lambda_1 t} \mathbf{v}_1 + \dots + c_n e^{\lambda_n t} \mathbf{v}_n . $$ {#eq:lsys-eigen-solution}
Ogni autovettore genera una retta che le soluzioni non abbandonano, e su di essa la soluzione cresce o decade come $e^{\lambda_j t}$.

Una matrice reale può avere autovalori complessi. Essi compaiono a coppie $a \pm ib$, e la formula precedente vale allora con vettori complessi. Per ottenere soluzioni reali prendiamo le parti reale e immaginaria.

::: proposition prop:lsys-real-pair (Una coppia di autovalori complessi)
Sia $A$ reale e sia $A\mathbf{v} = \lambda\mathbf{v}$ con $\lambda = a + ib$, $b \ne 0$ e $\mathbf{v} = \mathbf{u} + i\mathbf{w}$ con vettori reali $\mathbf{u}$ e $\mathbf{w}$. Allora $\mathbf{u}$ e $\mathbf{w}$ sono indipendenti, il piano che generano è invariante per $A$, e nella base $(\mathbf{u}, \mathbf{w})$ di tale piano
$$ A \text{ agisce come } M = \begin{bmatrix} a & b \\ -b & a \end{bmatrix}, \qquad e^{tM} = e^{at} \begin{bmatrix} \cos bt & \sin bt \\ -\sin bt & \cos bt \end{bmatrix} . $$ {#eq:lsys-real-pair}
Le soluzioni reali in questo piano sono $e^{at}(\cos(bt)\mathbf{u} - \sin(bt)\mathbf{w})$ e $e^{at}(\sin(bt)\mathbf{u} + \cos(bt)\mathbf{w})$, e le loro combinazioni.
:::

::: proof
Le parti reale e immaginaria di $A(\mathbf{u} + i\mathbf{w}) = (a + ib)(\mathbf{u} + i\mathbf{w})$ danno $A\mathbf{u} = a\mathbf{u} - b\mathbf{w}$ e $A\mathbf{w} = b\mathbf{u} + a\mathbf{w}$, quindi il piano è invariante e $A[\mathbf{u} \ \mathbf{w}] = [\mathbf{u} \ \mathbf{w}]M$. Se $\mathbf{w} = c\mathbf{u}$ con $c$ reale, allora $\mathbf{v} = (1 + ic)\mathbf{u}$ e $\mathbf{u}$ sarebbe un autovettore reale con autovalore $\lambda$, che non è reale; e $\mathbf{u} = \mathbf{0}$ è escluso con lo stesso ragionamento. Quindi $\mathbf{u}$ e $\mathbf{w}$ sono indipendenti. Scriviamo $M = aI - bK$ con $K = \begin{bmatrix} 0 & -1 \\ 1 & 0 \end{bmatrix}$. Le matrici $aI$ e $K$ commutano, e $e^{-btK}$ è la rotazione di angolo $-bt$ per l'@ex:dyn-exp-examples, quindi il @lem:lsys-exp-commute dà l'@eq:lsys-real-pair. Le soluzioni sono le colonne di $[\mathbf{u} \ \mathbf{w}]e^{tM}$.
:::

Questa è la forma di Jordan reale di A2 (@thm:jor-real) per una coppia di autovalori semplici. Nelle coordinate di $(\mathbf{u}, \mathbf{w})$ ogni soluzione ruota con velocità angolare $b$ e la sua lunghezza varia per il fattore $e^{at}$.

::: example ex:lsys-spiral-exp (Una spirale)
Sia $A = \begin{bmatrix} -1 & -4 \\ 1 & -1 \end{bmatrix}$, con autovalori $-1 \pm 2i$. Per $\lambda = -1 + 2i$, $A - \lambda I = \begin{bmatrix} -2i & -4 \\ 1 & -2i \end{bmatrix}$ ha nucleo generato da $\mathbf{v} = (2i, 1)$, quindi $\mathbf{u} = (0, 1)$ e $\mathbf{w} = (2, 0)$. Con $P = [\mathbf{u} \ \mathbf{w}]$, $c = \cos 2t$ e $s = \sin 2t$,
$$ e^{tA} = P e^{tM} P^{-1} = e^{-t} \begin{bmatrix} 0 & 2 \\ 1 & 0 \end{bmatrix} \begin{bmatrix} c & s \\ -s & c \end{bmatrix} \begin{bmatrix} 0 & 1 \\ 1/2 & 0 \end{bmatrix} = e^{-t} \begin{bmatrix} c & -2s \\ s/2 & c \end{bmatrix} . $$
Per $t = 0$ si ottiene $I$, e la sua derivata in $t = 0$ è $-I + \begin{bmatrix} 0 & -4 \\ 1 & 0 \end{bmatrix} = A$, come deve essere.
:::

## La forma di Jordan

Se $A$ ha troppo pochi autovettori, A2 fornisce la forma di Jordan $A = PJP^{-1}$, con $J$ formata da blocchi $\lambda I + N$ in cui $N$ ha uni sopra la diagonale. Allora $e^{tA} = Pe^{tJ}P^{-1}$, e $e^{tJ}$ è composta dagli esponenziali dei blocchi. Per un blocco di dimensione $m$, il @thm:jor-exp-block dà
$$ e^{t(\lambda I + N)} = e^{\lambda t} \Big( I + tN + \frac{t^2}{2!} N^2 + \dots + \frac{t^{m - 1}}{(m - 1)!} N^{m - 1} \Big) , $$ {#eq:lsys-jordan-exp}
perché $\lambda I$ commuta con $N$ e $N^m = 0$. Quindi gli elementi di $e^{tA}$ sono combinazioni delle funzioni $t^k e^{\lambda t}$, con $k$ minore della dimensione del blocco più grande relativo a $\lambda$.

Quando $A$ ha un solo autovalore $\lambda$, non serve affatto conoscere $P$. La matrice $N = A - \lambda I$ è nilpotente per il teorema di Cayley-Hamilton, poiché il polinomio caratteristico è $(\lambda - x)^n$, e commuta con $\lambda I$. Quindi l'@eq:lsys-jordan-exp vale con $N = A - \lambda I$ e $m = n$.

::: example ex:lsys-double (Un autovalore doppio)
Sia $A = \begin{bmatrix} 3 & 1 \\ -1 & 1 \end{bmatrix}$. La traccia è $4$ e il determinante è $4$, quindi il polinomio caratteristico è $(x - 2)^2$. Qui $N = A - 2I = \begin{bmatrix} 1 & 1 \\ -1 & -1 \end{bmatrix}$ soddisfa $N^2 = 0$, e
$$ e^{tA} = e^{2t}(I + tN) = e^{2t} \begin{bmatrix} 1 + t & t \\ -t & 1 - t \end{bmatrix} . $$
Gli unici autovettori sono i multipli di $(1, -1)$. Le soluzioni fuori da questa retta contengono il termine $te^{2t}$.
:::

Il caso più semplice è $\lambda = 0$ e $N = \begin{bmatrix} 0 & 1 \\ 0 & 0 \end{bmatrix}$, con $e^{tN} = \begin{bmatrix} 1 & t \\ 0 & 1 \end{bmatrix}$. Le soluzioni sono $x_1 = x_1(0) + t x_2(0)$, $x_2 = x_2(0)$: ogni punto si muove lungo una retta orizzontale con velocità $x_2(0)$. Questo è uno scorrimento del piano, mostrato nella @fig:lsys-jordan-shear insieme al flusso di un blocco con $\lambda < 0$.

::: figure fig:lsys-jordan-shear {fig=n4-lsys-jordan-shear width=0.9}
(a) Il flusso di $N = \begin{bmatrix} 0 & 1 \\ 0 & 0 \end{bmatrix}$: il quadrato $[0, 1]^2$ e le sue immagini tramite $e^{tN}$ per $t = 1$ e $t = 2$. Le orbite sono rette orizzontali, e i punti sull'asse $x_2 = 0$ sono equilibri. (b) Soluzioni di $\mathbf{x}' = (-I + N)\mathbf{x}$. Tutte tendono a $\mathbf{0}$, e tutte, tranne quelle sulla retta degli autovettori (in evidenza), girano fino ad avvicinarsi a $\mathbf{0}$ lungo questa retta.
:::

## Il metodo di Putzer

La forma di Jordan richiede gli autovettori generalizzati. Il metodo successivo li evita e usa soltanto gli autovalori e il teorema di Cayley-Hamilton.

::: proposition prop:lsys-putzer (Metodo di Putzer)
Siano $\lambda_1, \dots, \lambda_n$ gli autovalori della matrice $n \times n$ $A$, ciascuno elencato tante volte quant'è la sua molteplicità, in qualsiasi ordine. Poniamo
$$ P_0 = I, \qquad P_k = (A - \lambda_k I) P_{k - 1} \quad (k = 1, \dots, n) , $$
e siano $r_1, \dots, r_n$ le soluzioni del sistema triangolare
$$ r_1' = \lambda_1 r_1, \quad r_1(0) = 1; \qquad r_k' = \lambda_k r_k + r_{k - 1}, \quad r_k(0) = 0 \quad (k = 2, \dots, n) . $$ {#eq:lsys-putzer-system}
Allora
$$ e^{tA} = \sum_{k = 0}^{n - 1} r_{k + 1}(t) P_k . $$ {#eq:lsys-putzer}
:::

::: proof
Le equazioni @eq:lsys-putzer-system sono lineari del primo ordine e si possono risolvere una dopo l'altra, con la formula del Capitolo 1. Sia $\Phi(t)$ il membro di destra dell'@eq:lsys-putzer. Allora $\Phi(0) = r_1(0)P_0 = I$. Dalla definizione di $P_{k + 1}$, $AP_k = P_{k + 1} + \lambda_{k + 1}P_k$. Poniamo $r_0 = 0$. Allora
$$ \Phi' - A\Phi = \sum_{k = 0}^{n - 1} (\lambda_{k + 1} r_{k + 1} + r_k) P_k - \sum_{k = 0}^{n - 1} r_{k + 1} (P_{k + 1} + \lambda_{k + 1} P_k) = \sum_{k = 0}^{n - 1} r_k P_k - \sum_{k = 1}^{n} r_k P_k = -r_n P_n . $$
Ora $P_n = (A - \lambda_n I) \cdots (A - \lambda_1 I)$ è il polinomio caratteristico di $A$ valutato in $A$, a meno del segno, quindi $P_n = 0$ per il teorema di Cayley-Hamilton (@thm:minp-cayley-hamilton). Quindi $\Phi' = A\Phi$ e $\Phi(0) = I$. Ogni colonna di $\Phi$ risolve $\mathbf{x}' = A\mathbf{x}$ con la stessa condizione iniziale della colonna corrispondente di $e^{tA}$, e per il @thm:lsys-exp-solution $\Phi = e^{tA}$.
:::

Gli autovalori possono essere complessi e allora gli $r_k$ e i $P_k$ sono complessi, ma la loro somma è reale. Per $n = 2$ il metodo fornisce una formula chiusa. Qui $r_1 = e^{\lambda_1 t}$, e $r_2$ risolve $r_2' = \lambda_2 r_2 + e^{\lambda_1 t}$ con $r_2(0) = 0$:
$$ r_2(t) = \frac{e^{\lambda_1 t} - e^{\lambda_2 t}}{\lambda_1 - \lambda_2} \ (\lambda_1 \ne \lambda_2), \qquad r_2(t) = t e^{\lambda_1 t} \ (\lambda_1 = \lambda_2) , $$
e $e^{tA} = e^{\lambda_1 t} I + r_2(t)(A - \lambda_1 I)$. Per $n = 3$ le tre funzioni $r_k$ relative agli autovalori $-\frac12$, $-1$ e $-2$ sono tracciate nella @fig:lsys-putzer.

::: figure fig:lsys-putzer {fig=n4-lsys-putzer width=0.75}
Le funzioni $r_1$, $r_2$ e $r_3$ del metodo di Putzer per gli autovalori $\lambda_1 = -\frac12$, $\lambda_2 = -1$ e $\lambda_3 = -2$. Ciascun $r_k$ parte da $r_k(0) = 0$ per $k \ge 2$, cresce mentre $r_{k - 1}$ lo alimenta, poi decade. Il programma risolve le @eq:lsys-putzer-system con il metodo di Runge-Kutta e le confronta con le formule chiuse.
:::

## Una forma chiusa per matrici $2 \times 2$

Per una matrice reale $2 \times 2$, una forma simmetrica della formula di Putzer evita i numeri complessi. Poni $\tau = \frac12 \operatorname{tr} A$ e $q = \tau^2 - \det A$, e poni $B = A - \tau I$. Gli autovalori di $A$ sono $\tau \pm \sqrt{q}$, e per il teorema di Cayley-Hamilton $B^2 = qI$, poiché $B$ ha traccia $0$ e determinante $-q$. La serie di $e^{tB}$ si separa allora nei suoi termini pari e dispari, e con $e^{tA} = e^{\tau t} e^{tB}$:

::: algorithm alg:lsys-expm2 (L'esponenziale di una matrice $2 \times 2$)
1. $\tau \gets \frac12 \operatorname{tr} A$, $q \gets \tau^2 - \det A$, $w \gets \sqrt{|q|}$
2. se $q > 0$: $c \gets \cosh wt$, $s \gets (\sinh wt)/w$
3. se $q < 0$: $c \gets \cos wt$, $s \gets (\sin wt)/w$
4. se $q = 0$: $c \gets 1$, $s \gets t$
5. restituisci $e^{\tau t}(cI + s(A - \tau I))$
:::

```go file=examples/N4/linear/linear.go region=expm2
tau := (a[0][0] + a[1][1]) / 2
q := tau*tau - (a[0][0]*a[1][1] - a[0][1]*a[1][0])
var c, s float64
switch w := math.Sqrt(math.Abs(q)); {
case w*math.Abs(t) < 1e-8:
    c, s = 1+q*t*t/2, t*(1+q*t*t/6) // the series, for small |q t^2|
case q > 0:
    c, s = math.Cosh(w*t), math.Sinh(w*t)/w
default:
    c, s = math.Cos(w*t), math.Sin(w*t)/w
}
e := math.Exp(tau * t)
return M2{
    {e * (c + s*(a[0][0]-tau)), e * s * a[0][1]},
    {e * s * a[1][0], e * (c + s*(a[1][1]-tau))},
}
```

Il programma sostituisce il caso $q = 0$ con i primi termini della serie quando $w|t|$ è molto piccolo, dove $\sinh(wt)/w$ perderebbe cifre. I suoi test lo confrontano con la serie e con il metodo di scalare ed elevare al quadrato di A1 (@alg:expm) su selle, nodi, spirali e blocchi di Jordan. La formula è esatta, ma non è sempre il metodo migliore per il calcolo: per $q > 0$ grande, $c$ e $s\,w$ sono entrambi vicini a $\frac12 e^{wt}$, e i due termini di un elemento possono quasi cancellarsi. La rassegna di Moler e Van Loan [@molervanloan2003] confronta molti metodi per $e^{tA}$ e i loro fallimenti.

::: check chk:lsys-computing
1. Usa la formula $2 \times 2$ per calcolare $e^{tA}$ con $A = \begin{bmatrix} 0 & 1 \\ -1 & 0 \end{bmatrix}$.
2. Per quali matrici $A$ si ha $P_1 = 0$ nel metodo di Putzer, e che cosa fornisce allora la formula?
3. Quali funzioni di $t$ compaiono in $e^{tA}$ se $A$ è $3 \times 3$ con un solo autovalore $-1$ e un solo autovettore linearmente indipendente?
:::
