---
title: Sistemi di equazioni differenziali
source: content/A1-linear-algebra/09-markov-graphs-odes/04-linear-odes.md
source_hash: "a1376d17"
translator: agent
reviewed_by: ""
---

Una catena di Markov si muove a passi. Molti processi si muovono in modo continuo: le quantità di due sostanze chimiche che si trasformano l'una nell'altra, le posizioni e le velocità di masse su molle, il numero di predatori e di prede vicino a un equilibrio. Le loro leggi danno i tassi di variazione delle quantità, e per variazioni piccole i tassi sono lineari nelle quantità. Si arriva così a un sistema di equazioni differenziali $\mathbf{x}' = A\mathbf{x}$. Questa sezione lo risolve con gli autovettori di $A$, come la @sec:recurrences risolveva $\mathbf{u}_{k+1} = A\mathbf{u}_k$.

Questa sezione e la successiva usano un po' di analisi. Se non hai ancora incontrato le derivate, puoi leggere gli enunciati e le figure, e tornare alle dimostrazioni più tardi. Usiamo questi fatti sulla derivata $f'$ di una funzione $f$ della variabile reale $t$:

- la derivata è lineare: $(af + bg)' = af' + bg'$ per numeri $a, b$;
- la regola del prodotto $(fg)' = f'g + fg'$;
- $(e^{at})' = ae^{at}$, $(\cos bt)' = -b\sin bt$ e $(\sin bt)' = b\cos bt$;
- una funzione con $f' = 0$ in ogni punto di un intervallo è costante sull'intervallo.

## Un'equazione

L'equazione $x' = ax$ dice che $x$ cresce a un tasso proporzionale alla sua grandezza, come il denaro a un tasso d'interesse fisso, o una popolazione senza limiti. La funzione $x(t) = ce^{at}$ la risolve per ogni numero $c$, per il terzo fatto. Non ci sono altre soluzioni.

::: proposition prop:dyn-scalar (L'equazione $x' = ax$)
Siano $a$ e $x_0$ numeri reali. L'unica funzione $x$ su $\mathbb{R}$ con $x' = ax$ e $x(0) = x_0$ è $x(t) = x_0e^{at}$.
:::

::: proof
La funzione $x_0e^{at}$ è una soluzione. Sia $x$ una soluzione qualsiasi e poniamo $y(t) = e^{-at}x(t)$. Per la regola del prodotto, $y' = -ae^{-at}x + e^{-at}x' = -ae^{-at}x + e^{-at}ax = 0$. Quindi $y$ è costante, e $y(t) = y(0) = x_0$. Allora $x(t) = e^{at}y(t) = x_0e^{at}$.
:::

::: lean prop:dyn-scalar
:::

Per $a > 0$ la soluzione cresce, per $a < 0$ decade a 0, e per $a = 0$ è costante. Il segno di $a$ decide il comportamento a lungo termine. Per un sistema, gli autovalori di $A$ svolgono il ruolo di $a$.

## Sistemi

Una funzione vettoriale $\mathbf{x}(t) = (x_1(t), \dots, x_n(t))$ ha derivata $\mathbf{x}'(t) = (x_1'(t), \dots, x_n'(t))$, componente per componente. Per una matrice costante $A$, la componente $i$ di $A\mathbf{x}$ è $\sum_j a_{ij}x_j$, e la sua derivata è $\sum_j a_{ij}x_j'$, quindi $(A\mathbf{x})' = A\mathbf{x}'$. Un [sistema lineare di equazioni differenziali]{.idx} a coefficienti costanti è
$$ \mathbf{x}' = A\mathbf{x}, \qquad \mathbf{x}(0) = \mathbf{x}_0 , $$ {#eq:dyn-system}
con una matrice reale $n \times n$ $A$ e una condizione iniziale $\mathbf{x}_0$. Una soluzione è una funzione vettoriale che soddisfa entrambe le equazioni per ogni $t$.

Se $\mathbf{x}$ e $\mathbf{y}$ risolvono $\mathbf{x}' = A\mathbf{x}$, allora lo risolve anche $a\mathbf{x} + b\mathbf{y}$, poiché $(a\mathbf{x} + b\mathbf{y})' = aA\mathbf{x} + bA\mathbf{y} = A(a\mathbf{x} + b\mathbf{y})$. Quindi le soluzioni formano un sottospazio dello spazio vettoriale delle funzioni vettoriali. Le soluzioni più semplici provengono dagli autovettori.

::: proposition prop:dyn-eigen-solution (Soluzioni da autovettori)
Se $A\mathbf{v} = \lambda\mathbf{v}$, allora $\mathbf{x}(t) = e^{\lambda t}\mathbf{v}$ risolve $\mathbf{x}' = A\mathbf{x}$ con $\mathbf{x}(0) = \mathbf{v}$.
:::

::: proof
Ogni componente di $\mathbf{x}$ è $v_ie^{\lambda t}$, con derivata $\lambda v_ie^{\lambda t}$. Quindi $\mathbf{x}'(t) = \lambda e^{\lambda t}\mathbf{v} = e^{\lambda t}A\mathbf{v} = A\mathbf{x}(t)$.
:::

La soluzione $e^{\lambda t}\mathbf{v}$ resta sulla retta di $\mathbf{v}$, e si allontana per $\lambda > 0$ o si avvicina per $\lambda < 0$. È la soluzione rettilinea della @fig:dynamics-opening. Con una base di autovettori possiamo combinare soluzioni di questo tipo e soddisfare ogni condizione iniziale.

::: proposition prop:dyn-diagonalizable (Risolvere $\mathbf{x}' = A\mathbf{x}$ con gli autovettori)
Supponiamo che $A$ abbia una base di autovettori $\mathbf{v}_1, \dots, \mathbf{v}_n$ con autovalori $\lambda_1, \dots, \lambda_n$, e scriviamo $\mathbf{x}_0 = c_1\mathbf{v}_1 + \dots + c_n\mathbf{v}_n$. Allora l'unica soluzione dell'@eq:dyn-system è
$$ \mathbf{x}(t) = c_1e^{\lambda_1 t}\mathbf{v}_1 + c_2e^{\lambda_2 t}\mathbf{v}_2 + \dots + c_ne^{\lambda_n t}\mathbf{v}_n . $$ {#eq:dyn-solution}
:::

::: proof
Per la @prop:dyn-eigen-solution e la linearità, l'@eq:dyn-solution è una soluzione, e per $t = 0$ vale $\sum c_i\mathbf{v}_i = \mathbf{x}_0$. Per l'unicità, poniamo $P = [\mathbf{v}_1 \cdots \mathbf{v}_n]$ e $D = \operatorname{diag}(\lambda_1, \dots, \lambda_n)$, così che $A = PDP^{-1}$. Sia $\mathbf{x}$ una soluzione qualsiasi e poniamo $\mathbf{y} = P^{-1}\mathbf{x}$. Allora $\mathbf{y}' = P^{-1}\mathbf{x}' = P^{-1}PDP^{-1}\mathbf{x} = D\mathbf{y}$. Questo sistema dà $y_i' = \lambda_iy_i$ per ogni $i$ separatamente, e $y_i(0) = c_i$, poiché $\mathbf{y}(0) = P^{-1}\mathbf{x}_0 = (c_1, \dots, c_n)$. Per la @prop:dyn-scalar, $y_i(t) = c_ie^{\lambda_i t}$. Quindi $\mathbf{x} = P\mathbf{y}$ è l'@eq:dyn-solution.
:::

Il cambio di variabili $\mathbf{y} = P^{-1}\mathbf{x}$ è di nuovo l'idea della @sec:diagonalization: nella base degli autovettori il sistema si spezza in $n$ equazioni separate, una per ogni coordinata. Confronta l'@eq:dyn-solution con l'@eq:eig-recurrence: le potenze $\lambda^k$ di un passo diventano le esponenziali $e^{\lambda t}$ di un flusso.

::: example ex:dyn-saddle (Un punto di sella)
Sia $A = \begin{bmatrix} 1 & 1 \\ 4 & 1 \end{bmatrix}$, la matrice della @fig:dynamics-opening. La sua traccia è 2 e il suo determinante è $-3$, quindi i suoi autovalori sono 3 e $-1$, con autovettori $(1, 2)$ e $(1, -2)$. Per $\mathbf{x}_0 = (1, 0) = \tfrac12(1, 2) + \tfrac12(1, -2)$,
$$ \mathbf{x}(t) = \frac{e^{3t}}{2}\begin{bmatrix} 1 \\ 2 \end{bmatrix} + \frac{e^{-t}}{2}\begin{bmatrix} 1 \\ -2 \end{bmatrix} = \begin{bmatrix} (e^{3t} + e^{-t})/2 \\ e^{3t} - e^{-t} \end{bmatrix} . $$
Verifica: $x_1' = (3e^{3t} - e^{-t})/2$, e $x_1 + x_2 = (3e^{3t} - e^{-t})/2$. Per $t$ grande prevale il primo termine, e $\mathbf{x}(t)$ si allontana lungo la retta di $(1, 2)$. Per $t$ molto negativo prevale il secondo termine, e la soluzione si avvicina lungo la retta di $(1, -2)$.
:::

Un'equazione differenziale del secondo ordine diventa un sistema. L'equazione $y'' + 3y' + 2y = 0$ di una molla smorzata è il sistema $\mathbf{x}' = A\mathbf{x}$ con $\mathbf{x} = (y, y')$ e $A = \begin{bmatrix} 0 & 1 \\ -2 & -3 \end{bmatrix}$, poiché $(y)' = y'$ e $(y')' = -2y - 3y'$. Gli autovalori sono le radici di $\lambda^2 + 3\lambda + 2$, che sono $-1$ e $-2$, e quindi $y(t) = c_1e^{-t} + c_2e^{-2t}$.

## Autovalori complessi

Una matrice reale con autovalori complessi non ha autovettori reali, e l'@eq:dyn-solution userebbe numeri complessi. Per una matrice $2 \times 2$ possiamo restare reali. Per la @prop:eig-real-form, una matrice reale $2 \times 2$ con autovalori $a \pm bi$, $b \ne 0$, è $A = PCP^{-1}$ con
$$ C = \begin{bmatrix} a & -b \\ b & a \end{bmatrix} . $$
Poniamo $\mathbf{y} = P^{-1}\mathbf{x}$ come prima, così che $\mathbf{y}' = C\mathbf{y}$.

::: proposition prop:dyn-rotation (Il sistema rotazione-dilatazione)
Sia $C = \begin{bmatrix} a & -b \\ b & a \end{bmatrix}$. La funzione
$$ \mathbf{y}(t) = e^{at}\begin{bmatrix} \cos bt & -\sin bt \\ \sin bt & \cos bt \end{bmatrix}\mathbf{y}_0 $$
risolve $\mathbf{y}' = C\mathbf{y}$ con $\mathbf{y}(0) = \mathbf{y}_0$.
:::

::: proof
Sia $R(t)$ la matrice di rotazione, e $J = \begin{bmatrix} 0 & -1 \\ 1 & 0 \end{bmatrix}$, così che $C = aI + bJ$. La derivata di $R(t)$, componente per componente, è $b\begin{bmatrix} -\sin bt & -\cos bt \\ \cos bt & -\sin bt \end{bmatrix} = bJR(t)$. Per la regola del prodotto, $\mathbf{y}' = ae^{at}R(t)\mathbf{y}_0 + e^{at}bJR(t)\mathbf{y}_0 = (aI + bJ)\mathbf{y}$.
:::

La soluzione ruota con velocità angolare $b$ e la sua lunghezza si moltiplica per $e^{at}$. La @sec:matrix-exponential mostra che è l'unica soluzione. Nelle coordinate $\mathbf{x} = P\mathbf{y}$, le circonferenze di $\mathbf{y}$ diventano ellissi, e le curve di $\mathbf{x}$ sono ellissi o spirali.

## Ritratti di fase

Un [ritratto di fase]{.idx} di un sistema $2 \times 2$ disegna molte soluzioni $\mathbf{x}(t)$ come curve nel piano, con frecce nella direzione di $t$ crescente. Le curve non si intersecano mai, perché da ogni punto parte esattamente una soluzione. Gli autovalori decidono il tipo di ritratto, e la @fig:phase-gallery mostra i quattro tipi principali.

1. Un [punto di sella]{.idx} ha autovalori reali $\lambda_1 < 0 < \lambda_2$. Le soluzioni arrivano lungo la retta degli autovettori di $\lambda_1$ e si allontanano lungo la retta degli autovettori di $\lambda_2$, come nell'@ex:dyn-saddle. Solo le soluzioni sulla prima retta tendono a $\mathbf{0}$.
2. Un [nodo]{.idx} ha autovalori reali dello stesso segno. Se entrambi sono negativi, ogni soluzione tende a $\mathbf{0}$, e vicino a $\mathbf{0}$ si muove lungo la retta degli autovettori dell'autovalore di modulo minore, quello più lento. Se entrambi sono positivi, le soluzioni si allontanano da $\mathbf{0}$.
3. Una [spirale]{.idx} ha autovalori $a \pm bi$ con $a \ne 0$ e $b \ne 0$. Le soluzioni ruotano attorno a $\mathbf{0}$ e si avvicinano se $a < 0$, si allontanano se $a > 0$.
4. Un [centro]{.idx} ha autovalori $\pm bi$ con $b \ne 0$. Le soluzioni sono ellissi chiuse, e ciascuna ritorna al punto di partenza dopo il tempo $2\pi/b$.

::: figure fig:phase-gallery {fig=a1-phase-gallery width=1}
I quattro tipi di ritratto di fase, con le rette degli autovettori in colore. (a) Un punto di sella, $\begin{bmatrix} 1 & 1 \\ 4 & 1 \end{bmatrix}$ con autovalori 3 e $-1$. (b) Un nodo, $\begin{bmatrix} -2 & 1 \\ 1 & -2 \end{bmatrix}$ con $-1$ e $-3$; le soluzioni arrivano lungo la retta lenta, quella di $-1$. (c) Una spirale, $\begin{bmatrix} -1 & -4 \\ 1 & -1 \end{bmatrix}$ con $-1 \pm 2i$. (d) Un centro, $\begin{bmatrix} 0 & 1 \\ -4 & 0 \end{bmatrix}$ con $\pm 2i$.
:::

Per disegnare un ritratto a mano, trova gli autovalori dalla traccia e dal determinante. Per autovalori reali, disegna le rette degli autovettori con frecce uscenti per un autovalore positivo ed entranti per uno negativo. Poi riempi il piano con curve che seguono la retta più veloce in lontananza e quella più lenta vicino a $\mathbf{0}$. Per autovalori complessi, trova il verso della rotazione da una freccia: in $\mathbf{x} = (1, 0)$ la velocità è la prima colonna di $A$. Per la spirale della @fig:phase-gallery è $(-1, 1)$, che punta verso l'alto, quindi la rotazione è antioraria.

::: example ex:dyn-not-linear (Non è un sistema lineare)
L'equazione $x' = x^2$ non è lineare: il doppio di una soluzione non è una soluzione. La sua soluzione con $x(0) = 1$ è $x(t) = 1/(1 - t)$, che diventa infinita per $t = 1$. Nessuna soluzione di un sistema lineare fa questo: per l'@eq:dyn-solution, ciascuna è definita per ogni $t$. Il sistema $\mathbf{x}' = A\mathbf{x} + \mathbf{b}$ con $\mathbf{b} \ne \mathbf{0}$ costante non è lineare nemmeno lui, ma diventa lineare in $\mathbf{x} - \mathbf{x}^*$, dove $A\mathbf{x}^* = -\mathbf{b}$, se $A$ è invertibile.
:::

::: pitfall pit:dyn-signs (Segno, non modulo)
Per $\mathbf{x}' = A\mathbf{x}$ è il segno di un autovalore a decidere tra crescita e decrescita, non il suo modulo: $e^{-0.1t}$ decade e $e^{0.1t}$ cresce. Per $\mathbf{u}_{k+1} = A\mathbf{u}_k$ è il modulo: $0.9^k$ decade e $(-1.1)^k$ cresce. Non confondere le due regole.
:::

::: check chk:dyn-odes
1. Risolvi $\mathbf{x}' = \begin{bmatrix} 2 & 0 \\ 0 & -1 \end{bmatrix}\mathbf{x}$ con $\mathbf{x}(0) = (3, 4)$.
2. La matrice $A$ ha autovalori $-2$ e $-5$. Che tipo di ritratto ha $\mathbf{x}' = A\mathbf{x}$, e lungo quale retta degli autovettori le soluzioni arrivano a $\mathbf{0}$?
3. Scrivi $y'' + y = 0$ come sistema $\mathbf{x}' = A\mathbf{x}$. Che tipo di ritratto è?
:::
