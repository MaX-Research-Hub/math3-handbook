---
title: Autovalori complessi
source: content/A1-linear-algebra/08-eigenvalues/06-complex-eigenvalues.md
source_hash: "7349d820"
translator: agent
reviewed_by: ""
---

La rotazione $Q = \begin{bmatrix} 0 & -1 \\ 1 & 0 \end{bmatrix}$ ruota ogni vettore del piano di $90^\circ$, quindi nessun vettore reale conserva la propria direzione. Il suo polinomio caratteristico è $p_Q(\lambda) = \lambda^2 + 1$, senza radici reali. Ma $\lambda^2 + 1$ ha le due radici [complesse]{.idx} $i$ e $-i$. Proviamo con $\lambda = i$ e vettori complessi:
$$ Q\begin{bmatrix} 1 \\ -i \end{bmatrix} = \begin{bmatrix} i \\ 1 \end{bmatrix} = i\begin{bmatrix} 1 \\ -i \end{bmatrix} . $$
Quindi $(1, -i)$ è un autovettore di $Q$ relativo all'autovalore $i$, nello spazio $\mathbb{C}^2$ delle coppie di numeri complessi. Questa sezione mostra che gli autovalori complessi sono sempre disponibili e che descrivono una rotazione.

## Vettori e matrici complessi

I metodi dei Capitoli 2-7 usano solo le quattro operazioni dell'aritmetica sugli elementi. Funzionano con numeri complessi al posto di quelli reali. Lo spazio $\mathbb{C}^n$ è l'insieme delle liste di $n$ numeri complessi, con numeri complessi come [[scalar-multiple|scalari]], e una matrice complessa moltiplica questi vettori secondo la stessa regola di prima. Eliminazione, rango, spazi nulli, inverse e determinanti funzionano tutti allo stesso modo, così come i teoremi che li riguardano. Con le parole del Capitolo 4, $\mathbb{C}$ è un [[field|campo]], e l'algebra lineare dei capitoli precedenti vale su ogni campo.

Quindi la @def:eigenvector e la @def:eigenvalue hanno senso per una matrice complessa $n \times n$ $A$, con autovettori in $\mathbb{C}^n$ e autovalori in $\mathbb{C}$. Il @thm:eigenvalue-root vale con la stessa dimostrazione. Una matrice reale è una matrice complessa i cui elementi sono, per caso, reali. I suoi autovalori complessi sono tutte le radici complesse di $p_A$, e quelli reali tra questi sono gli autovalori delle sezioni precedenti.

Il [teorema fondamentale dell'algebra]{.idx} (@thm:fta-fundamental) dice che ogni polinomio di grado $n \ge 1$ a coefficienti complessi è un prodotto di $n$ fattori di grado uno (@cor:fta-linear-factors). Per $p_A$, che ha coefficiente direttore 1,
$$ p_A(\lambda) = (\lambda - \lambda_1)(\lambda - \lambda_2) \cdots (\lambda - \lambda_n) $$ {#eq:eig-factor-complex}
per numeri complessi $\lambda_1, \dots, \lambda_n$, elencati con le loro molteplicità algebriche. Quindi ogni matrice $n \times n$ ha esattamente $n$ autovalori complessi, contati con molteplicità. Il teorema successivo estende le verifiche dell'@ex:eig-three-by-three.

::: theorem thm:trace-det-eigenvalues (Traccia e determinante dagli autovalori)
Sia $A$ una matrice $n \times n$ con autovalori complessi $\lambda_1, \dots, \lambda_n$, elencati con le loro molteplicità algebriche. Allora
$$ \lambda_1 + \lambda_2 + \dots + \lambda_n = \operatorname{tr} A \qquad\text{e}\qquad \lambda_1\lambda_2 \cdots \lambda_n = \det A . $$ {#eq:eig-trace-det}
:::

::: proof
Svolgiamo il prodotto dell'@eq:eig-factor-complex. Il termine con $\lambda^{n-1}$ si ottiene scegliendo $\lambda$ in $n - 1$ parentesi e $-\lambda_j$ in quella rimanente, quindi il suo coefficiente è $-(\lambda_1 + \dots + \lambda_n)$. Il termine costante si ottiene scegliendo $-\lambda_j$ in ogni parentesi, quindi è $(-1)^n\lambda_1 \cdots \lambda_n$. Queste sono le formule di Viète (@thm:fta-vieta). Per la @prop:eig-charpoly-coefficients, la cui dimostrazione vale anche per matrici complesse, gli stessi coefficienti sono $-\operatorname{tr} A$ e $(-1)^n\det A$. Confrontiamo.
:::

::: lean thm:trace-det-eigenvalues
:::

Per la rotazione $Q$, gli autovalori $i$ e $-i$ hanno somma $0 = \operatorname{tr} Q$ e prodotto $1 = \det Q$.

## Coppie coniugate

Il [coniugato]{.idx} di un vettore complesso $\mathbf{v}$ è il vettore $\bar{\mathbf{v}}$ dei coniugati dei suoi elementi. Per una matrice reale $A$, le regole $\overline{zw} = \bar{z}\bar{w}$ e $\overline{z + w} = \bar{z} + \bar{w}$ danno $\overline{A\mathbf{v}} = A\bar{\mathbf{v}}$.

::: proposition prop:eig-conjugate (Coppie coniugate)
Sia $A$ una matrice reale $n \times n$. Se $A\mathbf{v} = \lambda\mathbf{v}$ con $\mathbf{v} \neq \mathbf{0}$, allora $A\bar{\mathbf{v}} = \bar{\lambda}\bar{\mathbf{v}}$. Quindi gli autovalori non reali di $A$ si presentano a coppie $\lambda, \bar{\lambda}$, con autovettori coniugati.
:::

::: proof
Prendiamo il coniugato di entrambi i membri di $A\mathbf{v} = \lambda\mathbf{v}$. Il membro di sinistra dà $\overline{A\mathbf{v}} = A\bar{\mathbf{v}}$ perché $A$ è reale. Il membro di destra dà $\bar{\lambda}\bar{\mathbf{v}}$. E $\bar{\mathbf{v}} \neq \mathbf{0}$.
:::

Per il @thm:fta-conjugate-roots le coppie hanno anche la stessa molteplicità algebrica. Una matrice reale $3 \times 3$ ha tre autovalori reali oppure un autovalore reale e una coppia coniugata. In entrambi i casi ha almeno un autovalore reale, quindi ha un autovettore reale. Un'applicazione reale dello spazio ha sempre una retta che va in sé stessa, e una rotazione dello spazio ruota attorno a una retta di questo tipo.

## Rotazione e dilatazione

Gli autovalori complessi di una matrice reale $2 \times 2$ hanno una rappresentazione grafica. Partiamo dalle matrici
$$ C = \begin{bmatrix} a & -b \\ b & a \end{bmatrix} = r\begin{bmatrix} \cos\theta & -\sin\theta \\ \sin\theta & \cos\theta \end{bmatrix} , $$ {#eq:eig-rotation-scaling}
dove $r = \sqrt{a^2 + b^2}$ e $(a, b) = (r\cos\theta, r\sin\theta)$. La matrice $C$ ruota ogni vettore dell'angolo $\theta$ e moltiplica la sua lunghezza per $r$. È una [matrice rotazione-dilatazione]{.idx}. La sua traccia è $2a$ e il suo determinante è $a^2 + b^2$, quindi $p_C(\lambda) = \lambda^2 - 2a\lambda + a^2 + b^2$, con radici $\lambda = a \pm bi$. Il [modulo]{.idx} di ogni autovalore è $r$, il fattore di dilatazione, e il suo [argomento]{.idx} è $\pm\theta$, l'angolo della rotazione. Se identifichiamo il vettore $(x, y)$ con il numero complesso $x + iy$, allora $C$ è la moltiplicazione per $a + bi$.

La proposizione successiva mostra che ogni matrice reale $2 \times 2$ con autovalori non reali è una matrice rotazione-dilatazione in una base opportuna.

::: proposition prop:eig-real-form (La forma reale)
Sia $A$ una matrice reale $2 \times 2$ con un autovalore $\lambda = a - bi$, dove $a, b$ sono reali e $b \neq 0$. Sia $\mathbf{v} = \mathbf{x} + i\mathbf{y}$ un autovettore per $\lambda$, con $\mathbf{x}, \mathbf{y}$ in $\mathbb{R}^2$. Allora la matrice reale $P = [\mathbf{x} \; \mathbf{y}]$ è invertibile, e
$$ A = PCP^{-1} , \qquad C = \begin{bmatrix} a & -b \\ b & a \end{bmatrix} . $$
:::

::: proof
Scomponiamo $A\mathbf{v} = \lambda\mathbf{v}$ in parte reale e parte immaginaria:
$$ A\mathbf{x} + iA\mathbf{y} = (a - bi)(\mathbf{x} + i\mathbf{y}) = (a\mathbf{x} + b\mathbf{y}) + i(-b\mathbf{x} + a\mathbf{y}) . $$
Poiché $A\mathbf{x}$ e $A\mathbf{y}$ sono reali, $A\mathbf{x} = a\mathbf{x} + b\mathbf{y}$ e $A\mathbf{y} = -b\mathbf{x} + a\mathbf{y}$. Le colonne di $PC$ sono $a\mathbf{x} + b\mathbf{y}$ e $-b\mathbf{x} + a\mathbf{y}$, quindi $AP = PC$.

Resta da mostrare che $\mathbf{x}$ e $\mathbf{y}$ sono indipendenti. Supponiamo il contrario. Allora entrambi sono multipli di un vettore reale $\mathbf{u} \neq \mathbf{0}$, diciamo $\mathbf{x} = s\mathbf{u}$ e $\mathbf{y} = t\mathbf{u}$, e $\mathbf{v} = (s + it)\mathbf{u}$ con $s + it \neq 0$. Dividiamo $A\mathbf{v} = \lambda\mathbf{v}$ per $s + it$ e otteniamo $A\mathbf{u} = \lambda\mathbf{u}$. Il membro di sinistra è reale. La parte immaginaria del membro di destra è $-b\mathbf{u} \neq \mathbf{0}$. Questa è una contraddizione, quindi $P$ è invertibile e $A = PCP^{-1}$.
:::

::: example ex:eig-real-form (Una spirale)
Sia $A = \begin{bmatrix} 3 & -2 \\ 4 & -1 \end{bmatrix}$. La sua traccia è 2 e il suo determinante è $-3 + 8 = 5$, quindi $p_A(\lambda) = \lambda^2 - 2\lambda + 5$ e $\lambda = 1 \pm 2i$. Per $\lambda = 1 - 2i$,
$$ A - \lambda I = \begin{bmatrix} 2 + 2i & -2 \\ 4 & -2 + 2i \end{bmatrix} . $$
La prima riga dà $(2 + 2i)v_1 = 2v_2$, quindi $\mathbf{v} = (1, 1 + i)$. La seconda riga è coerente: $4 + (-2 + 2i)(1 + i) = 4 - 4 = 0$. Quindi $\mathbf{x} = (1, 1)$ e $\mathbf{y} = (0, 1)$ e, con $a = 1$, $b = 2$,
$$ \begin{bmatrix} 3 & -2 \\ 4 & -1 \end{bmatrix} = \begin{bmatrix} 1 & 0 \\ 1 & 1 \end{bmatrix} \begin{bmatrix} 1 & -2 \\ 2 & 1 \end{bmatrix} \begin{bmatrix} 1 & 0 \\ -1 & 1 \end{bmatrix} . $$
Verifica $AP = PC$: entrambi i membri danno $\begin{bmatrix} 1 & -2 \\ 3 & -1 \end{bmatrix}$. Nella base $\mathbf{x}, \mathbf{y}$ la matrice $A$ ruota di $\theta = \arctan 2 \approx 63.4^\circ$ e dilata del fattore $r = |1 + 2i| = \sqrt{5}$. Nella base usuale le circonferenze di questa rotazione diventano ellissi e i punti $A^k\mathbf{x}_0$ si muovono lungo una spirale. La @fig:rotation-scaling usa la matrice $0.42A$, con $r = 0.42\sqrt{5} \approx 0.94 < 1$, quindi la spirale si avvolge verso l'interno.
:::

::: figure fig:rotation-scaling {fig=a1-rotation-scaling}
I punti $\mathbf{x}_k = (0.42A)^k\mathbf{x}_0$ con $A = \begin{bmatrix} 3 & -2 \\ 4 & -1 \end{bmatrix}$, $\mathbf{x}_0 = (1, 0)$ e $k = 0, \dots, 30$. (a) Nelle coordinate abituali i punti seguono una successione di ellissi decrescenti. (b) Nelle coordinate della base $\mathbf{x} = (1, 1)$, $\mathbf{y} = (0, 1)$ gli stessi punti ruotano di $63.4^\circ$ a ogni passo su circonferenze decrescenti, con fattore $0.94$.
:::

::: pitfall pit:eig-complex-not-none
«Nessun autovalore reale» non significa «nessun autovalore». Ogni matrice quadrata ha autovalori complessi. Una matrice reale senza autovalori reali non ha autovettori reali, e la sua azione ruota un po' ogni direzione.
:::

::: pitfall pit:eig-real-form-order
Nella @prop:eig-real-form il segno conta. Se prendi l'autovettore per $a + bi$ invece di $a - bi$, la stessa costruzione dà $C$ con $b$ sostituito da $-b$, una rotazione di $-\theta$. Entrambe le risposte sono corrette per la propria base, ma non devi mescolare l'autovalore di una con l'autovettore dell'altra.
:::

::: check chk:eig-complex
1. Trova gli autovalori complessi di $\begin{bmatrix} 1 & -1 \\ 1 & 1 \end{bmatrix}$, il loro modulo e il loro argomento.
2. Una matrice reale $3 \times 3$ ha autovalori $2$ e $1 + i$. Trova il suo terzo autovalore, la sua traccia e il suo determinante.
3. Spiega perché una matrice reale $2 \times 2$ con $\det A < 0$ ha due autovalori reali.
:::
