---
title: Sistemi ed equazioni di ordine superiore
source: content/N4-ordinary-differential-equations/02-linear-systems/01-lsys-systems.md
source_hash: "01fa88ff"
translator: agent
reviewed_by: ""
---

Un sistema di equazioni differenziali del primo ordine ha più funzioni incognite $x_1, \dots, x_n$ di una variabile $t$, ed esprime la derivata di ciascuna come funzione di $t$ e di tutte le incognite. Raccogliamo le incognite in un vettore $\mathbf{x}(t) \in \mathbb{R}^n$ e scriviamo il sistema come $\mathbf{x}' = \mathbf{f}(t, \mathbf{x})$. La derivata di una funzione vettoriale si calcola componente per componente. In questo capitolo trattiamo i sistemi in cui $\mathbf{f}$ è affine in $\mathbf{x}$ con matrice costante.

::: definition def:lsys-linear-system (Sistema lineare a coefficienti costanti)
Sia $A$ una matrice reale $n \times n$ e sia $\mathbf{b}$ una funzione continua da un intervallo $J$ a $\mathbb{R}^n$. Il sistema
$$ \mathbf{x}'(t) = A\mathbf{x}(t) + \mathbf{b}(t) \qquad (t \in J) $$ {#eq:lsys-system}
è un **sistema lineare a coefficienti costanti**. Una soluzione è una funzione differenziabile $\mathbf{x} \colon J \to \mathbb{R}^n$ che soddisfa @eq:lsys-system per ogni $t \in J$. Il sistema è omogeneo se $\mathbf{b} = \mathbf{0}$, e $\mathbf{b}$ è il termine noto.
:::

::: lean def:lsys-linear-system
:::

Dalla linearità seguono due fatti. Le soluzioni del sistema omogeneo $\mathbf{x}' = A\mathbf{x}$ formano uno spazio vettoriale, poiché una combinazione $c\mathbf{x} + d\mathbf{y}$ di soluzioni è ancora una soluzione. Se $\mathbf{x}_p$ è una soluzione dell'@eq:lsys-system, allora le soluzioni dell'@eq:lsys-system sono esattamente le funzioni $\mathbf{x}_p + \mathbf{y}$ con $\mathbf{y}$ soluzione del sistema omogeneo: la differenza di due soluzioni dell'@eq:lsys-system soddisfa $\mathbf{y}' = A\mathbf{y}$. Quindi il lavoro si divide in due parti, il sistema omogeneo e una soluzione particolare. È la stessa divisione che si fa per un'equazione lineare del primo ordine nel Capitolo 1.

## Equazioni di ordine superiore

Un'equazione di ordine $n$ esprime la derivata $n$-esima di una funzione incognita:
$$ y^{(n)} = F(t, y, y', \dots, y^{(n-1)}) . $$ {#eq:lsys-order-n}
Essa diventa un sistema del primo ordine se si prendono le derivate di $y$ come nuove incognite. Poniamo $x_1 = y$, $x_2 = y'$, ..., $x_n = y^{(n-1)}$. Allora
$$ x_1' = x_2, \quad x_2' = x_3, \quad \dots, \quad x_{n-1}' = x_n, \quad x_n' = F(t, x_1, \dots, x_n) . $$ {#eq:lsys-reduction}
Se $y$ risolve @eq:lsys-order-n, allora $\mathbf{x} = (y, y', \dots, y^{(n-1)})$ risolve @eq:lsys-reduction. Se $\mathbf{x}$ risolve @eq:lsys-reduction, allora le prime $n - 1$ equazioni dicono che $x_k = x_1^{(k-1)}$, e l'ultima dice che $y = x_1$ risolve @eq:lsys-order-n. Quindi i due problemi hanno le stesse soluzioni. I valori iniziali $y(t_0), y'(t_0), \dots, y^{(n-1)}(t_0)$ dell'equazione sono il vettore iniziale $\mathbf{x}(t_0)$ del sistema.

Per un'equazione lineare a coefficienti costanti,
$$ y^{(n)} + a_{n-1} y^{(n-1)} + \dots + a_1 y' + a_0 y = g(t) , $$ {#eq:lsys-linear-order-n}
il sistema è lineare, $\mathbf{x}' = C\mathbf{x} + g(t)\mathbf{e}_n$, con la [matrice compagna]{.idx}
$$ C = \begin{bmatrix} 0 & 1 & 0 & \cdots & 0 \\ 0 & 0 & 1 & \cdots & 0 \\ \vdots & & & \ddots & \vdots \\ 0 & 0 & 0 & \cdots & 1 \\ -a_0 & -a_1 & -a_2 & \cdots & -a_{n-1} \end{bmatrix} . $$ {#eq:lsys-companion}
Quindi ogni risultato sui sistemi lineari dà un risultato sulle equazioni lineari di ordine $n$. La @sec:lsys-order-n usa questo fatto in dettaglio.

## Molle, circuiti e masse accoppiate

::: example ex:lsys-spring (La massa su una molla)
Una massa $m$ è appesa a una molla con costante $k > 0$. L'attrito viscoso è $c \ge 0$ volte la velocità, e una forza esterna $f(t)$ agisce sulla massa. Sia $y$ la distanza dalla posizione di quiete. La legge di Newton dà
$$ m y'' + c y' + k y = f(t) . $$ {#eq:lsys-spring}
Con $\mathbf{x} = (y, y')$ questo è il sistema
$$ \mathbf{x}' = \begin{bmatrix} 0 & 1 \\ -k/m & -c/m \end{bmatrix} \mathbf{x} + \begin{bmatrix} 0 \\ f(t)/m \end{bmatrix} . $$
La matrice ha traccia $-c/m$ e determinante $k/m$. A1 ha usato questo sistema nell'@ex:dyn-spring per mostrare che qualsiasi attrito porta la molla libera alla quiete.
:::

::: example ex:lsys-rlc (Il circuito RLC)
Una resistenza $R$, un'induttanza $L$ e un condensatore $C$ formano un anello con un generatore di tensione $E(t)$. Sia $q$ la carica sul condensatore, così che $i = q'$ è la corrente. Le tensioni ai tre elementi sono $Ri$, $Li'$ e $q/C$, e per la legge di Kirchhoff la loro somma è $E(t)$:
$$ L q'' + R q' + \frac{1}{C} q = E(t) . $$ {#eq:lsys-rlc}
Questa è l'@eq:lsys-spring con altri nomi. L'induttanza gioca il ruolo della massa, la resistenza quello dell'attrito, $1/C$ quello della costante della molla e la tensione quello della forza. Ogni enunciato sulle molle in questo capitolo è anche un enunciato sui circuiti.
:::

::: example ex:lsys-coupled (Due masse accoppiate)
Due masse $m$ sono appese a molle con costante $k$, e una terza molla con costante $\kappa$ le unisce. Siano $x_1$ e $x_2$ le loro distanze dalla posizione di quiete. La molla di accoppiamento è allungata di $x_2 - x_1$, ed esercita sulla prima massa la forza $\kappa(x_2 - x_1)$ e sulla seconda la forza opposta. Quindi
$$ m x_1'' = -k x_1 + \kappa (x_2 - x_1), \qquad m x_2'' = -k x_2 - \kappa (x_2 - x_1) . $$ {#eq:lsys-coupled}
Come sistema del primo ordine ha quattro incognite $(x_1, x_2, x_1', x_2')$. La somma $u = x_1 + x_2$ e la differenza $v = x_1 - x_2$ lo separano:
$$ m u'' = -k u, \qquad m v'' = -(k + 2\kappa) v . $$
Queste sono due molle senza accoppiamento, con frequenze angolari $\omega_1 = \sqrt{k/m}$ e $\omega_2 = \sqrt{(k + 2\kappa)/m}$. Le soluzioni con $v = 0$, in cui le masse si muovono insieme, e con $u = 0$, in cui si muovono in opposizione, sono i due [modi normali]{.idx} del sistema. Ogni soluzione è una somma dei due modi normali.
:::

Nella @fig:lsys-opening abbiamo $m = k = 1$ e $\kappa = 0.1$, quindi $\omega_1 = 1$ e $\omega_2 = \sqrt{1.2}$. I valori iniziali $x_1(0) = 1$, $x_2(0) = 0$ e velocità nulle danno $u = \cos t$ e $v = \cos \omega_2 t$. Con $\delta = (\omega_2 - 1)/2$ e $\sigma = (\omega_2 + 1)/2$, le formule di somma e differenza per il coseno danno
$$ x_1 = \frac{\cos t + \cos \omega_2 t}{2} = \cos(\delta t) \cos(\sigma t), \qquad x_2 = \frac{\cos t - \cos \omega_2 t}{2} = \sin(\delta t) \sin(\sigma t) . $$
Ogni massa oscilla con la frequenza angolare $\sigma \approx 1.05$, dentro un inviluppo lento. La prima massa si ferma quando $\delta t = \pi/2$, cioè a $t \approx 33$. Più debole è l'accoppiamento, più lento è lo scambio.

La separazione mediante $u$ e $v$ è un cambio di base che diagonalizza la matrice del sistema. Nelle sezioni seguenti lo facciamo per ogni matrice, e trattiamo anche le matrici che non si possono diagonalizzare.

::: pitfall pit:lsys-order-n-initial
Un'equazione di ordine $n$ richiede $n$ valori iniziali. Il valore $y(t_0)$ non determina una soluzione di $y'' = -y$: sia $\cos t$ sia $\cos t + \sin t$ partono da $1$. Nel linguaggio del sistema, il valore iniziale è il vettore $(y(t_0), y'(t_0))$, un punto del piano, non un numero.
:::

::: check chk:lsys-systems
1. Scrivi $y'' + t y' - y = \sin t$ come sistema del primo ordine. È lineare? Ha coefficienti costanti?
2. Qual è la matrice compagna di $y''' - 2y'' + y = 0$?
3. Nell'@ex:lsys-coupled, quali valori iniziali danno un modo normale puro in cui le masse si muovono in opposizione?
:::
