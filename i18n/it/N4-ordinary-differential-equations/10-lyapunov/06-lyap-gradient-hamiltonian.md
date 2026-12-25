---
title: Sistemi gradiente e hamiltoniani
source: content/N4-ordinary-differential-equations/10-lyapunov/06-lyap-gradient-hamiltonian.md
source_hash: "c57f2bbc"
translator: agent
reviewed_by: ""
---

Due grandi classi di sistemi hanno una funzione di Ljapunov naturale. In un sistema gradiente il campo punta nella direzione in cui una funzione $V$ scende, quindi $V$ decresce lungo ogni soluzione. In un sistema hamiltoniano il campo scorre lungo gli insiemi di livello di una funzione $H$, quindi $H$ resta costante. Il pendolo appartiene alla seconda classe, e l'attrito lo porta verso la prima.

## Sistemi gradiente

::: definition def:lyap-gradient-system (Sistema gradiente)
Sia $V \colon W \to \mathbb{R}$ di classe $C^2$ su un insieme aperto $W \subseteq \mathbb{R}^n$. Il sistema
$$ \mathbf{x}' = -\nabla V(\mathbf{x}) $$ {#eq:lyap-gradient}
è il **sistema gradiente** di $V$.
:::

::: lean def:lyap-gradient-system
:::

Il campo $-\nabla V$ è di classe $C^1$, quindi le soluzioni esistono e sono uniche. Gli equilibri sono i punti critici di $V$, dove il [[gradient|gradiente]] si annulla. Per l'@eq:lyap-vdot,
$$ \dot V = \nabla V \cdot (-\nabla V) = -\lVert \nabla V \rVert^2 , $$ {#eq:lyap-gradient-vdot}
e questa quantità è negativa in ogni punto che non è un equilibrio. In un punto regolare il campo è ortogonale all'insieme di livello di $V$ per quel punto e punta verso i valori minori.

::: proposition prop:lyap-gradient (Proprietà di un sistema gradiente)
Sia $\mathbf{x}' = -\nabla V(\mathbf{x})$ un sistema gradiente su $W$.

1. Lungo ogni soluzione che non è un equilibrio, $V$ è strettamente decrescente. In particolare, il sistema non ha soluzioni periodiche diverse dagli equilibri.
2. Se $\mathbf{p}$ è un minimo locale stretto di $V$ e nessun altro punto critico di $V$ si trova vicino a $\mathbf{p}$, allora $\mathbf{p}$ è asintoticamente stabile.
3. Se una soluzione resta in un compatto di $W$ per ogni $t \ge 0$, allora ciascuno dei suoi punti limite è un equilibrio.
:::

::: proof
1. Una soluzione per un punto con $\nabla V \ne \mathbf{0}$ non raggiunge mai un equilibrio, per il teorema di unicità. Quindi l'@eq:lyap-gradient-vdot è negativa in ogni istante, e $V(\mathbf{x}(t))$ è strettamente decrescente. Una soluzione periodica di periodo $T > 0$ avrebbe $V(\mathbf{x}(T)) = V(\mathbf{x}(0))$.

2. Scegliamo una palla $B_r$ attorno a $\mathbf{p}$ in $W$ su cui $V(\mathbf{x}) > V(\mathbf{p})$ per $\mathbf{x} \ne \mathbf{p}$ e $\nabla V(\mathbf{x}) \ne \mathbf{0}$ per $\mathbf{x} \ne \mathbf{p}$. Allora $V - V(\mathbf{p})$ è una funzione di Ljapunov stretta in $\mathbf{p}$ su $B_r$, per l'@eq:lyap-gradient-vdot. Applichiamo il @thm:lyap-asymptotic.

3. Sia $\mathbf{x}(t)$ una soluzione che resta nel compatto $K$. Come nella dimostrazione del @thm:lyap-lasalle, $V(\mathbf{x}(t))$ decresce verso un limite $L$, $V = L$ su $\omega(\boldsymbol{\xi})$, e $\dot V = 0$ in ogni punto di $\omega(\boldsymbol{\xi})$, poiché $\omega(\boldsymbol{\xi})$ è invariante (@lem:lyap-limit-set). Per l'@eq:lyap-gradient-vdot, lì $\nabla V = \mathbf{0}$.
:::

::: lean prop:lyap-gradient
:::

La linearizzazione in un equilibrio $\mathbf{p}$ è $A = -D^2 V(\mathbf{p})$, meno la [[hessian-matrix|matrice hessiana]] di $V$. È simmetrica (@prop:hessian-symmetric), quindi i suoi autovalori sono reali. Quindi un sistema gradiente non ha spirali né centri vicino a un equilibrio in cui la matrice hessiana è invertibile. Quando la matrice hessiana è definita positiva, $\mathbf{p}$ è un minimo locale stretto (@thm:second-derivative-test-rn) e tutti gli autovalori di $A$ sono negativi.

::: example ex:lyap-gradient-two-wells (Due pozzi)
Prendiamo $V = x_1^4 - 2 x_1^2 + x_2^2$ su $\mathbb{R}^2$. Il sistema gradiente è
$$ x_1' = 4 x_1 - 4 x_1^3 , \qquad x_2' = -2 x_2 . $$
I punti critici sono $\mathbf{0}$ e $(\pm 1, 0)$. In $(\pm 1, 0)$ la matrice hessiana è $\operatorname{diag}(8, 2)$, quindi questi punti sono minimi stretti con $V = -1$, e sono asintoticamente stabili. In $\mathbf{0}$ la matrice hessiana è $\operatorname{diag}(-4, 2)$, e la linearizzazione $\operatorname{diag}(4, -2)$ è un punto di sella.

Qui le due equazioni non sono accoppiate, e possiamo determinare esattamente i bacini di attrazione. La retta di fase di $x_1' = 4 x_1 (1 - x_1^2)$ (@thm:foe-phase-line) mostra che $x_1(t) \to 1$ quando $x_1(0) > 0$ e $x_1(t) \to -1$ quando $x_1(0) < 0$. Inoltre $x_2(t) = x_2(0) e^{-2t} \to 0$. Quindi il bacino di attrazione di $(1, 0)$ è il semipiano $x_1 > 0$, e quello di $(-1, 0)$ è il semipiano $x_1 < 0$. Le soluzioni sull'asse $x_2$ tendono alla sella. La @fig:lyap-gradient mostra le orbite.
:::

::: figure fig:lyap-gradient {fig=n4-lyap-gradient width=1.0}
Il sistema gradiente di $V = x_1^4 - 2 x_1^2 + x_2^2$. Le curve di livello di $V$ sono disegnate per $V = -0.75, -0.4, 0, 0.6, 1.6$, e la curva $V = 0$ è una figura a otto che passa per la sella in $\mathbf{0}$. Le orbite (in evidenza) attraversano le curve di livello in modo ortogonale e scendono verso il minimo del loro lato. L'asse $x_2$ separa i due bacini di attrazione.
:::

## Sistemi hamiltoniani

Sia $n = 2m$, e scriviamo $\mathbf{x} = (\mathbf{u}, \mathbf{v})$ con $\mathbf{u}, \mathbf{v} \in \mathbb{R}^m$. Sia
$$ J = \begin{pmatrix} 0 & I \\ -I & 0 \end{pmatrix} , $$
con i blocchi $0$ e $I$ di tipo $m \times m$. Allora $J^{\mathsf T} = -J$.

::: definition def:lyap-hamiltonian (Sistema hamiltoniano)
Sia $H \colon W \to \mathbb{R}$ di classe $C^2$ su un insieme aperto $W \subseteq \mathbb{R}^{2m}$. Il sistema
$$ \mathbf{x}' = J \nabla H(\mathbf{x}) , \qquad \text{that is,} \qquad \mathbf{u}' = \frac{\partial H}{\partial \mathbf{v}} , \quad \mathbf{v}' = -\frac{\partial H}{\partial \mathbf{u}} , $$ {#eq:lyap-hamiltonian}
è il **sistema hamiltoniano** di $H$. La funzione $H$ è la sua hamiltoniana.
:::

::: lean def:lyap-hamiltonian
:::

Il pendolo $x_1' = x_2$, $x_2' = -\sin x_1$ è il sistema hamiltoniano dell'energia $H = \frac12 x_2^2 + 1 - \cos x_1$, con $m = 1$. Nel piano, $J \nabla H$ è il gradiente ruotato di un angolo retto, quindi il campo è tangente alle curve di livello di $H$.

::: proposition prop:lyap-hamiltonian (Proprietà di un sistema hamiltoniano)
Sia $\mathbf{x}' = J \nabla H(\mathbf{x})$ un sistema hamiltoniano su $W$.

1. $H$ è un [[first-integral|primo integrale]]: è costante lungo ogni soluzione.
2. Se $\mathbf{p}$ è un minimo locale stretto o un massimo locale stretto di $H$, allora $\mathbf{p}$ è un equilibrio, ed è stabile ma non asintoticamente stabile.
:::

::: proof
1. Per l'@eq:lyap-vdot, $\dot H = \nabla H \cdot J \nabla H = \nabla H^{\mathsf T} J \nabla H$. Questo numero coincide con la sua trasposta $\nabla H^{\mathsf T} J^{\mathsf T} \nabla H = -\dot H$, quindi $\dot H = 0$.

2. In un estremo locale $\nabla H(\mathbf{p}) = \mathbf{0}$, quindi $\mathbf{p}$ è un equilibrio. Sia $\mathbf{p}$ un minimo locale stretto. Su una palla $B_r$ attorno a $\mathbf{p}$ la funzione $H - H(\mathbf{p})$ è positiva tranne che in $\mathbf{p}$, e la sua derivata lungo le soluzioni è $0$. Quindi è una funzione di Ljapunov, e $\mathbf{p}$ è stabile per il @thm:lyap-stability. Per un massimo stretto usiamo $H(\mathbf{p}) - H$, che è anch'essa costante lungo le soluzioni.

Supponiamo che $\mathbf{p}$ sia asintoticamente stabile, con ogni soluzione da $B_\eta$ che tende a $\mathbf{p}$. Per $\boldsymbol{\xi} \in B_\eta$, $H(\boldsymbol{\xi}) = H(\varphi_t(\boldsymbol{\xi})) \to H(\mathbf{p})$, quindi $H(\boldsymbol{\xi}) = H(\mathbf{p})$. Per $\boldsymbol{\xi} \ne \mathbf{p}$ vicino a $\mathbf{p}$ questo contraddice l'ipotesi di estremo stretto.
:::

::: lean prop:lyap-hamiltonian
:::

La proposizione dice più della linearizzazione. In un equilibrio la linearizzazione è $A = J \, D^2 H(\mathbf{p})$. Per $m = 1$ la sua traccia è $0$, quindi i suoi autovalori sono $\pm \lambda$ con $\lambda$ reale o immaginario puro. Quando la matrice hessiana è definito, gli autovalori sono immaginari puri, e la linearizzazione non decide (sezione 10.1). Anche la divergenza di $J \nabla H$ è $0$, quindi per il @thm:dep-liouville ogni applicazione al tempo $t$ ha derivata con determinante $1$: il flusso conserva l'area.

::: example ex:lyap-double-well (Una particella in una doppia buca)
Prendiamo $H = \frac12 x_2^2 + \frac14 x_1^4 - \frac12 x_1^2$. Il sistema hamiltoniano è
$$ x_1' = x_2 , \qquad x_2' = x_1 - x_1^3 . $$
Descrive una particella nel potenziale $\frac14 x_1^4 - \frac12 x_1^2$, che ha due buche in $x_1 = \pm 1$. Gli equilibri sono $\mathbf{0}$ e $(\pm 1, 0)$. In $(\pm 1, 0)$ la matrice hessiana di $H$ è $\operatorname{diag}(2, 1)$, quindi questi punti sono minimi stretti con $H = -\frac14$. Per la @prop:lyap-hamiltonian sono stabili e non asintoticamente stabili. Le loro linearizzazioni hanno autovalori $\pm i\sqrt2$.

In $\mathbf{0}$ la linearizzazione è $x_1' = x_2$, $x_2' = x_1$, con autovalori $\pm 1$, quindi $\mathbf{0}$ è instabile. Ogni orbita sta in un insieme di livello di $H$. Per $-\frac14 < c < 0$ l'insieme di livello $H = c$ è formato da due curve chiuse, una in ciascuna buca, e per $c > 0$ è una curva chiusa attorno a entrambe le buche. Il campo non si annulla su queste curve, quindi ciascuna di esse è un'orbita periodica. La @fig:lyap-hamiltonian le mostra. Confrontala con la @fig:lyap-gradient: nel sistema gradiente di una funzione dello stesso tipo le orbite attraversano le curve di livello, mentre nel sistema hamiltoniano le seguono.
:::

::: figure fig:lyap-hamiltonian {fig=n4-lyap-hamiltonian width=1.0}
Il sistema hamiltoniano di $H = \frac12 x_2^2 + \frac14 x_1^4 - \frac12 x_1^2$. Le orbite sono le curve di livello $H = -0.2$ e $-0.1$ dentro le due buche e $H = 0.15$ e $0.6$ attorno a entrambe. Si percorrono in senso orario. La figura a otto $H = 0$ (in evidenza) è formata dalla sella in $\mathbf{0}$ e di due orbite che vi tendono sia per $t \to \infty$ sia per $t \to -\infty$.
:::

::: pitfall pit:lyap-euler-energy (Un metodo numerico può cambiare la stabilità)
Un'orbita calcolata di un sistema hamiltoniano non mantiene per forza $H$ costante. Per $x_1' = x_2$, $x_2' = -x_1$, un passo del metodo di Eulero di ampiezza $h$ manda $(x_1, x_2)$ in $(x_1 + h x_2, x_2 - h x_1)$. Un breve calcolo dà $(x_1 + h x_2)^2 + (x_2 - h x_1)^2 = (1 + h^2)(x_1^2 + x_2^2)$. Quindi i punti calcolati si allontanano a spirale, e il centro stabile sembra instabile. Il metodo classico di Runge-Kutta (@alg:foe-rk4) cambia $H$ molto meno, ma nemmeno questo la conserva esattamente. Controlla il valore di $H$ lungo un'orbita calcolata prima di fidarti del suo disegno.
:::

::: check chk:lyap-gradient-hamiltonian
1. $x_1' = -2 x_1$, $x_2' = -4 x_2$ è un sistema gradiente? E $x_1' = x_2$, $x_2' = -x_1$?
2. Trova un'hamiltoniana $H$ per $x_1' = x_2$, $x_2' = -x_1 + x_1^2$. Quali equilibri sono stabili?
3. La linearizzazione di un sistema gradiente in un equilibrio può avere autovalori $\pm i$?
:::
