---
title: Quando la linearizzazione fallisce
source: content/N4-ordinary-differential-equations/09-linearization/06-lzn-nonhyperbolic.md
source_hash: "3221675b"
translator: agent
reviewed_by: ""
---

I teoremi delle tre sezioni precedenti richiedono un equilibrio iperbolico. Questa sezione mostra che l'ipotesi non si può eliminare. Quando la linearizzazione ha autovalori sull'asse immaginario, sono i termini di ordine superiore a decidere ciò che accade, e la stessa matrice $A$ è compatibile con comportamenti diversi.

## Un centro che non è un centro

::: proposition prop:lzn-center-fails (La linearizzazione non decide in un centro)
Per ogni $\varepsilon \in \mathbb{R}$ il sistema
$$ x' = -y + \varepsilon x (x^2 + y^2) , \qquad y' = x + \varepsilon y (x^2 + y^2) $$ {#eq:lzn-center-family}
ha in $\mathbf{0}$ la linearizzazione $\mathbf{y}' = \begin{pmatrix} 0 & -1 \\ 1 & 0 \end{pmatrix} \mathbf{y}$, un centro. In coordinate polari si scrive $r' = \varepsilon r^3$, $\theta' = 1$, e la soluzione di raggio iniziale $r_0 > 0$ vale
$$ r(t) = \frac{r_0}{\sqrt{1 - 2 \varepsilon r_0^2 t}} . $$ {#eq:lzn-center-radius}
Quindi per $\varepsilon < 0$ ogni soluzione tende a $\mathbf{0}$ quando $t \to \infty$. Per $\varepsilon > 0$ ogni soluzione diversa da $\mathbf{0}$ tende a $\mathbf{0}$ quando $t \to -\infty$ ed è illimitata nel futuro, e per $\varepsilon = 0$ ogni orbita è una circonferenza.
:::

::: proof
I termini $\varepsilon x(x^2 + y^2)$ e $\varepsilon y(x^2 + y^2)$ hanno grado $3$, quindi le loro derivate si annullano in $\mathbf{0}$ e la matrice jacobiana in quel punto è quella indicata. Sia $r^2 = x^2 + y^2$. Allora
$$ r r' = x x' + y y' = \varepsilon r^2 (x^2 + y^2) = \varepsilon r^4 , \qquad r^2 \theta' = x y' - y x' = x^2 + y^2 = r^2 , $$
quindi $r' = \varepsilon r^3$ e $\theta' = 1$ dove $r > 0$. L'equazione $r' = \varepsilon r^3$ è a variabili separabili: $(r^{-2})' = -2 r^{-3} r' = -2\varepsilon$, quindi $r(t)^{-2} = r_0^{-2} - 2\varepsilon t$, che è l'@eq:lzn-center-radius. Per $\varepsilon < 0$ è definita per ogni $t \ge 0$ e tende a $0$. Per $\varepsilon > 0$ è definita per ogni $t \le 0$, tende a $0$ per $t \to -\infty$ e tende a $\infty$ per $t \to 1/(2\varepsilon r_0^2)$. Per $\varepsilon = 0$ è costante.
:::

::: lean prop:lzn-center-fails
:::

Quindi l'origine è attrattiva per $\varepsilon < 0$, repulsiva per $\varepsilon > 0$ e un centro per $\varepsilon = 0$. Questi tre comportamenti sono a due a due non coniugati: una coniugazione manda soluzioni che tendono all'equilibrio in soluzioni che non lo fanno. La @fig:lzn-center-spiral mostra le due spirali. Sono lente: per $\varepsilon < 0$ la distanza decresce come $t^{-1/2}$, più lentamente di qualsiasi esponenziale, quindi il @thm:lzn-attracting non potrebbe valere qui con alcun tasso $\mu > 0$.

::: figure fig:lzn-center-spiral {fig=n4-lzn-center-spiral width=0.8}
Il sistema @eq:lzn-center-family con $\varepsilon = -0.1$ (a sinistra), da $(1.2, 0)$ per $0 \le t \le 60$, e con $\varepsilon = 0.1$ (a destra), da $(0.3, 0)$ per $0 \le t \le 54$. Le circonferenze tratteggiate hanno i raggi iniziali. La linearizzazione è lo stesso centro in entrambi i pannelli. A sinistra il raggio è sceso a $0.28$ in $t = 60$. A destra cresce fino a $1.8$ in $t = 54$, e la soluzione esplode in $t = 1/(2 \cdot 0.1 \cdot 0.09) \approx 55.6$.
:::

La funzione $V(x, y) = x^2 + y^2$ rileva la differenza. Lungo le soluzioni $V' = 2 r r' = 2\varepsilon r^4$, che ha il segno di $\varepsilon$. Una funzione che decresce lungo le soluzioni e ha un minimo stretto nell'equilibrio dimostra che l'equilibrio attrae, anche dove la linearizzazione non dice nulla. Il Capitolo 10 trasforma questa idea nel metodo delle funzioni di Ljapunov, che tratta molti equilibri non iperbolici.

## Un autovalore nullo

Un autovalore nullo crea gli stessi problemi. In una dimensione le equazioni $x' = -x^3$, $x' = x^3$ e $x' = x^2$ hanno tutte la linearizzazione $y' = 0$ in $0$. Nella prima $0$ attrae, nella seconda respinge, e per la terza le soluzioni si avvicinano da sinistra e si allontanano verso destra. Nel modello SIR dell'@ex:lzn-sir ogni punto $(S_0, 0)$ è un equilibrio, con autovalori $0$ e $\beta S_0 - \gamma$. L'autovalore $0$ ha come retta degli autovettori la retta degli equilibri. Sotto la soglia, $S_0 < \rho$, ogni soluzione vicina tende a un equilibrio della retta, ma in generale non a $(S_0, 0)$ stesso. Quindi l'equilibrio non è attrattivo, benché nessun autovalore abbia parte reale positiva. Le soluzioni che partono vicino a $(S_0, 0)$ arrivano in altri punti vicini della retta.

In un equilibrio non iperbolico una piccola variazione del sistema può anche cambiare il numero degli equilibri o creare orbite periodiche. Queste variazioni sono le biforcazioni della sezione successiva.

::: check chk:lzn-nonhyperbolic
1. L'origine di $x' = -y - x^3$, $y' = x - y^3$ è attrattiva? Usa $V = x^2 + y^2$.
2. Per l'@eq:lzn-center-family con $\varepsilon = 1$ e $r_0 = 1$, quando esplode la soluzione?
3. Dai un sistema nel piano con linearizzazione $\begin{pmatrix} 0 & 0 \\ 0 & -1 \end{pmatrix}$ in $\mathbf{0}$ per cui $\mathbf{0}$ sia attrattivo.
:::
