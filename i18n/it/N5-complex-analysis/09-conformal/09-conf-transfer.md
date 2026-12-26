---
title: Trasferire i problemi
source: content/N5-complex-analysis/09-conformal/09-conf-transfer.md
source_hash: "e7e4811b"
translator: agent
reviewed_by: ""
---

Un'applicazione conforme trasforma una regione in un'altra regione. Questa sezione mostra che trasforma anche le funzioni armoniche e così trasferisce i problemi al contorno per l'equazione di Laplace in regioni dove la soluzione è nota.

## Funzioni armoniche e applicazioni olomorfe

::: proposition prop:conf-harmonic-composition (Funzioni armoniche tramite applicazioni olomorfe)
Sia $f \colon U \to V$ olomorfa e sia $u \colon V \to \mathbb{R}$ di classe $C^2$. Allora
$$ \Delta (u \circ f) = |f'|^2 \, (\Delta u) \circ f . $$ {#eq:conf-laplacian-chain}
In particolare, se $u$ è una [[harmonic-function|funzione armonica]] su $V$, allora $u \circ f$ è armonica su $U$.
:::

::: proof
Usiamo le derivate di Wirtinger della @def:hol-wirtinger, con $\Delta = 4 \frac{\partial^2}{\partial z \, \partial \bar z}$. Per queste derivate la regola della catena è $\frac{\partial}{\partial z} (u \circ f) = \big( \frac{\partial u}{\partial w} \circ f \big) \frac{\partial f}{\partial z} + \big( \frac{\partial u}{\partial \bar w} \circ f \big) \frac{\partial \bar f}{\partial z}$. Poiché $f$ è olomorfa, $\frac{\partial f}{\partial z} = f'$ e $\frac{\partial \bar f}{\partial z} = \overline{\partial f / \partial \bar z} = 0$, quindi
$$ \frac{\partial}{\partial z} (u \circ f) = \Big( \frac{\partial u}{\partial w} \circ f \Big) f' . $$
Applichiamo ora $\frac{\partial}{\partial \bar z}$. Il fattore $f'$ è olomorfo, quindi $\frac{\partial f'}{\partial \bar z} = 0$, e la regola della catena dà $\frac{\partial}{\partial \bar z} \big( \frac{\partial u}{\partial w} \circ f \big) = \big( \frac{\partial^2 u}{\partial w \, \partial \bar w} \circ f \big) \overline{f'}$. Moltiplichiamo per $4$.
:::

::: lean prop:conf-harmonic-composition
:::

Il [[laplacian|laplaciano]] raccoglie il fattore $|f'|^2$, che è il [[determinant|determinante]] della matrice jacobiana di $f$. Le funzioni armoniche non hanno bisogno del fattore: il loro laplaciano è $0$ sia prima che dopo.

## Il problema di Dirichlet

Il problema di Dirichlet su una regione $V$ consiste nel trovare una funzione $u$ armonica su $V$, continua su $\overline V$ e uguale a una data funzione $\varphi$ sul bordo $\partial V$. Su una regione limitata ha al più una soluzione, per il principio di massimo delle funzioni armoniche, che N2 deduce dalla @prop:hder-no-interior-max. Il Capitolo 8 lo risolve sul disco con l'integrale di Poisson.

::: corollary cor:conf-dirichlet-transfer (Trasferimento del problema di Dirichlet)
Sia $f$ un'applicazione conforme di $U$ su $V$ che si estende a un omeomorfismo di $\overline U$ su $\overline V$. Se $u$ risolve il problema di Dirichlet su $V$ con valori al bordo $\varphi$, allora $u \circ f$ lo risolve su $U$ con valori al bordo $\varphi \circ f$.
:::

::: proof
La funzione $u \circ f$ è armonica su $U$ per la @prop:conf-harmonic-composition, continua su $\overline U$ e uguale a $\varphi \circ f$ su $\partial U$, poiché $f$ manda $\partial U$ su $\partial V$.
:::

::: lean cor:conf-dirichlet-transfer
:::

Lo stesso funziona per regioni non limitate e per valori al bordo con salti, quando chiediamo che $u$ sia limitata e continua fino al bordo tranne nei punti di salto. Gli esempi partono da soluzioni semplici su $\mathbb{H}$. La funzione $\operatorname{Im} w$ è armonica, e lo è anche $\arg w = \operatorname{Im} \operatorname{Log} w$ su $\mathbb{H}$, con valori in $(0, \pi)$. La funzione $\frac{1}{\pi} \arg w$ vale $0$ sull'asse reale positivo e $1$ sull'asse reale negativo.

::: example ex:conf-dirichlet-regions (Strisce, settori e semidischi)
1. Sulla striscia $\{ 0 < \operatorname{Im} z < \pi \}$, con valori $0$ su $\mathbb{R}$ e $1$ su $\mathbb{R} + i\pi$, la soluzione è $u(z) = \frac{1}{\pi} \arg e^z = \frac{\operatorname{Im} z}{\pi}$.
2. Sul settore $\{ 0 < \arg z < \theta \}$, con valori $0$ e $1$ sui due bordi, l'applicazione $z^{\pi/\theta}$ dà $u(z) = \frac{1}{\pi} \arg z^{\pi/\theta} = \frac{\arg z}{\theta}$.
3. Sul semidisco superiore, con valori $0$ su $(-1, 1)$ e $1$ sull'arco, l'@ex:conf-half-disc dà
$$ u(z) = \frac{1}{\pi} \arg \Big( \frac{1 + z}{1 - z} \Big)^2 = \frac{2}{\pi} \arg \frac{1 + z}{1 - z} . $$ {#eq:conf-half-disc-solution}
In $z = \frac{i}{2}$ ciò dà $\frac{2}{\pi} \arg \frac{(1 + i/2)^2}{5/4} = \frac{4}{\pi} \arctan \frac12 \approx 0.590$.
:::

## Il flusso attorno a un'ala

Nel flusso piano di un fluido ideale senza vortici, il campo di velocità è $\overline{F'(z)}$ per una funzione olomorfa $F$, il potenziale complesso. Le linee di corrente sono le curve di livello di $\operatorname{Im} F$, e una parete solida deve essere una linea di corrente. Il potenziale $F(z) = z + \frac1z$ ha $\operatorname{Im} F = 0$ sulla circonferenza unitaria e $F'(z) \to 1$ all'infinito, quindi descrive un flusso uniforme attorno al disco unitario. Se $g$ manda conformemente l'esterno di un profilo alare sull'esterno del disco, allora $F \circ g$ è il flusso attorno all'ala. Kutta e Joukowski aggiunsero un termine di vortice a $F$ per rendere finita la velocità sul bordo tagliente e ne ricavarono la portanza dell'ala.

::: check chk:conf-transfer
1. Trova la funzione armonica limitata sul quadrante $\{ \operatorname{Re} z > 0, \operatorname{Im} z > 0 \}$ con valore $0$ sull'asse reale positivo e $1$ sull'asse immaginario positivo.
2. Verifica l'@eq:conf-laplacian-chain per $u(w) = |w|^2$ e $f(z) = z^2$.
3. Dimostra che le parti $|x| \ge 1$ dell'asse reale sono linee di corrente di $F(z) = z + \frac1z$, e trova il modulo della velocità $|F'(z)|$ del flusso in $\pm i$.
:::
