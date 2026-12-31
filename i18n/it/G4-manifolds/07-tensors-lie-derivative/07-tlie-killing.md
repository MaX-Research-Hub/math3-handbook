---
title: Campi di Killing
source: content/G4-manifolds/07-tensors-lie-derivative/07-tlie-killing.md
source_hash: "87277eb6"
translator: agent
reviewed_by: ""
---

Quando le isometrie di una varietà riemanniana formano un flusso, la loro velocità è un campo vettoriale. I campi di questo tipo sono i campi di Killing. Questa sezione li trova tutti sul piano, sulla sfera rotonda e sui due tori della @sec:tlie-metrics. Il loro numero e i loro parentesi descrivono la simmetria di ogni metrica.

## L'equazione di Killing

::: definition def:tlie-killing (Campo di Killing) {lean="none: the definition uses the Lie derivative, which this library has not defined yet"}
Un **campo di Killing** su una varietà riemanniana $(M, g)$ è un campo vettoriale liscio $X$ tale che $\mathcal{L}_X g = 0$.
:::

Per il @thm:tlie-invariance, $X$ è un campo di Killing esattamente quando ogni applicazione $\theta_t$ del suo flusso è un'isometria del suo dominio sulla sua immagine. In una carta, l'@eq:tlie-lie-2-tensor trasforma la definizione nell'equazione di Killing, un sistema lineare di equazioni alle derivate parziali per le componenti $X^k$:
$$ \sum_k \Big( X^k \, \frac{\partial g_{ij}}{\partial x^k} + g_{kj} \, \frac{\partial X^k}{\partial x^i} + g_{ik} \, \frac{\partial X^k}{\partial x^j} \Big) = 0 \qquad \text{per ogni } i, j . $$ {#eq:tlie-killing-equation}
L'equazione è lineare in $X$, quindi i campi di Killing formano uno spazio vettoriale. L'@exr:tlie-killing-bracket mostra che la parentesi di due campi di Killing è un campo di Killing, quindi formano un'algebra di Lie.

Per la metrica euclidea $\bar{g} = \sum_i (dx^i)^2$ le componenti $g_{ij} = \delta_{ij}$ sono costanti, e l'equazione diventa
$$ \frac{\partial X^j}{\partial x^i} + \frac{\partial X^i}{\partial x^j} = 0 \qquad \text{per ogni } i, j . $$ {#eq:tlie-killing-euclid}
Quindi la matrice $DX$ è antisimmetrica in ogni punto.

::: proposition prop:tlie-killing-plane (Campi di Killing dello spazio euclideo) {lean="none: the statement uses the Lie derivative, which this library has not defined yet"}
Sia $U \subseteq \mathbb{R}^n$ un insieme aperto connesso munito della metrica euclidea. I campi di Killing su $U$ sono i campi $X(\mathbf{x}) = A\mathbf{x} + \mathbf{b}$, con una matrice antisimmetrica $A$, $n \times n$, e un vettore $\mathbf{b} \in \mathbb{R}^n$. Formano un'algebra di Lie di dimensione $n(n + 1)/2$.
:::

::: proof
Se $X = A\mathbf{x} + \mathbf{b}$, allora $DX = A$, e l'@eq:tlie-killing-euclid dà $A + A^{\mathsf T} = 0$. Viceversa, sia $X$ un campo di Killing e poni $T_{ijk} = \partial_i \partial_j X^k$. Allora $T_{ijk} = T_{jik}$, perché le derivate parziali miste coincidono. La derivata $\partial_i$ dell'@eq:tlie-killing-euclid dà $T_{ijk} = -T_{ikj}$. Usa le due regole a turno:
$$ T_{ijk} = -T_{ikj} = -T_{kij} = T_{kji} = T_{jki} = -T_{jik} = -T_{ijk} . $$
Quindi $T = 0$, e ogni elemento di $DX$ ha derivata $0$ su $U$. Poiché $U$ è connesso, $DX$ è una matrice costante $A$, che è antisimmetrica. Allora $X - A\mathbf{x}$ ha derivata $0$, quindi è un vettore costante $\mathbf{b}$. Le matrici antisimmetriche hanno dimensione $n(n - 1)/2$, e $n(n - 1)/2 + n = n(n + 1)/2$.
:::

Il flusso di $A\mathbf{x}$ è $\mathbf{x} \mapsto e^{tA}\mathbf{x}$, e $e^{tA}$ è una matrice ortogonale perché $(e^{tA})^{\mathsf T} = e^{-tA}$. Il flusso di $\mathbf{b}$ è la traslazione di $t\mathbf{b}$. Quindi i campi di Killing di $\mathbb{R}^n$ sono le velocità delle rotazioni e delle traslazioni. Per $n = 2$ lo spazio ha dimensione $3$, con base $\partial_x$, $\partial_y$ e $-y \, \partial_x + x \, \partial_y$.

## La sfera rotonda

Il campo di rotazione $V_{\mathbf{a}}(\mathbf{x}) = \mathbf{a} \times \mathbf{x}$ del Capitolo 5 è tangente a $S^2$. Il suo flusso è composto dalle rotazioni attorno all'asse $\mathbf{a}$, che sono isometrie della metrica rotonda per l'@ex:tlie-sphere-isometries. Quindi ogni $V_{\mathbf{a}}$ è un campo di Killing su $S^2$, per il @thm:tlie-invariance. La @fig:tlie-killing-sphere mostra i tre campi $L_x$, $L_y$ e $L_z$. Il teorema seguente afferma che non esistono altri campi di Killing.

::: theorem thm:tlie-killing-sphere (Campi di Killing della sfera rotonda) {lean="none: the statement uses the Lie derivative, which this library has not defined yet"}
I campi di Killing di $S^2$ con la metrica rotonda sono esattamente i campi $V_{\mathbf{a}}$ con $\mathbf{a} \in \mathbb{R}^3$. Formano un'algebra di Lie di dimensione $3$, con parentesi $[V_{\mathbf{a}}, V_{\mathbf{b}}] = -V_{\mathbf{a} \times \mathbf{b}}$.
:::

::: proof
Sia $X$ un campo di Killing su $S^2$. Poiché $S^2$ è compatta, il suo flusso $\theta$ è definito su $\mathbb{R} \times S^2$, per il @thm:vff-compact-complete. Ogni $\theta_t$ è un'isometria, per il @thm:tlie-invariance.

L'applicazione $\Phi(r, \mathbf{p}) = r\mathbf{p}$ è un diffeomorfismo da $(0, \infty) \times S^2$ a $\mathbb{R}^3 \setminus \{\mathbf{0}\}$, con inversa $\mathbf{x} \mapsto (|\mathbf{x}|, \mathbf{x}/|\mathbf{x}|)$. Il suo differenziale è $d\Phi(s, \mathbf{v}) = s\mathbf{p} + r\mathbf{v}$ per $\mathbf{v} \in T_{\mathbf{p}}S^2$, e $\mathbf{v} \perp \mathbf{p}$. Quindi $|s\mathbf{p} + r\mathbf{v}|^2 = s^2 + r^2|\mathbf{v}|^2$, e questo dà
$$ \Phi^* \bar{g} = dr^2 + r^2 g . $$
Poni $\Psi_t(r, \mathbf{p}) = (r, \theta_t(\mathbf{p}))$. Allora $\Psi_t^*(dr^2 + r^2 g) = dr^2 + r^2 \, \theta_t^* g = dr^2 + r^2 g$. Quindi le applicazioni $\Phi \circ \Psi_t \circ \Phi^{-1}$, che mandano $r\mathbf{p}$ in $r\theta_t(\mathbf{p})$, sono isometrie di $\bar{g}$ su $\mathbb{R}^3 \setminus \{\mathbf{0}\}$. Formano il flusso del campo $\tilde{X}(r\mathbf{p}) = r X(\mathbf{p})$, che è quindi un campo di Killing di $\bar{g}$.

L'insieme $\mathbb{R}^3 \setminus \{\mathbf{0}\}$ è connesso, quindi la @prop:tlie-killing-plane dà $\tilde{X}(\mathbf{x}) = A\mathbf{x} + \mathbf{b}$ con $A$ antisimmetrica. Per definizione, $\tilde{X}(2\mathbf{x}) = 2\tilde{X}(\mathbf{x})$, quindi $2A\mathbf{x} + \mathbf{b} = 2A\mathbf{x} + 2\mathbf{b}$, e $\mathbf{b} = \mathbf{0}$. Ogni matrice antisimmetrica $3 \times 3$ è della forma $A\mathbf{x} = \mathbf{a} \times \mathbf{x}$ per un vettore $\mathbf{a}$. Quindi $X(\mathbf{p}) = \tilde{X}(\mathbf{p}) = \mathbf{a} \times \mathbf{p}$ su $S^2$. L'applicazione $\mathbf{a} \mapsto V_{\mathbf{a}}$ è lineare e iniettiva, e la @prop:vff-rotation-brackets dà la parentesi.
:::

::: figure fig:tlie-killing-sphere {fig=g4-tlie-killing-sphere width=1.0}
I tre campi di Killing $L_x$, $L_y$ e $L_z$ della sfera rotonda. Ognuno fa ruotare la sfera attorno a un asse ed è $0$ nei due punti in cui l'asse incontra la sfera. Ogni campo di Killing di $S^2$ è una combinazione lineare di questi tre campi.
:::

L'algebra di Lie del @thm:tlie-killing-sphere è l'algebra di Lie del gruppo delle rotazioni $\mathrm{SO}(3)$, che il Capitolo 12 studia. La sfera ha la massima simmetria possibile per una superficie: l'@exr:tlie-killing mostra che i campi di Killing di una $n$-varietà connessa formano uno spazio di dimensione al più $n(n + 1)/2$, la dimensione per $\mathbb{R}^n$. Per $n = 2$ questo limite è $3$.

## I due tori

Le due metriche sul toro della @sec:tlie-metrics hanno algebre di Killing di dimensioni diverse. La @fig:tlie-killing-torus mostra i loro campi di Killing.

::: example ex:tlie-killing-tori (Campi di Killing dei due tori)
Siano $u$ e $v$ le coordinate angolari sul toro $T^2$.

1. Sul toro piatto, con $g = du^2 + dv^2$, i campi di Killing sono i campi $c_1 \, \partial_u + c_2 \, \partial_v$ con costanti $c_1$ e $c_2$. Formano uno spazio di dimensione $2$.
2. Sul toro di rotazione, con $g = (a + b\cos v)^2 \, du^2 + b^2 \, dv^2$ e $a > b > 0$, i campi di Killing sono i campi $c \, \partial_u$. Formano uno spazio di dimensione $1$.
:::

::: proof
1. I campi $\partial_u$ e $\partial_v$ hanno componenti costanti, e anche $g$ le ha. Per l'@eq:tlie-killing-equation sono campi di Killing. Viceversa, le componenti di un campo di Killing $X$ nelle coordinate $(u, v)$ sono funzioni lisce su $\mathbb{R}^2$ con periodo $2\pi$ in ogni variabile. Soddisfano l'@eq:tlie-killing-euclid su $\mathbb{R}^2$, quindi $X = A\mathbf{x} + \mathbf{b}$ per la @prop:tlie-killing-plane. Il periodo dà $A(2\pi\mathbf{e}_i) = \mathbf{0}$ per $i = 1, 2$, quindi $A = 0$.
2. Le componenti di $g$ non dipendono da $u$, quindi $\partial_u$ è un campo di Killing, per l'@eq:tlie-killing-equation. Viceversa, sia $X$ un campo di Killing. Il suo flusso è composto da isometrie della superficie in $\mathbb{R}^3$. Per il Theorema Egregium (@thm:egr-theorema-egregium) le isometrie conservano la curvatura gaussiana $K = \cos v/(b(a + b\cos v))$. Quindi $XK = 0$. La derivata è $dK/dv = -a\sin v/(b(a + b\cos v)^2)$, quindi $XK = X^v \, dK/dv$, e $X^v = 0$ dove $\sin v \ne 0$. Per continuità $X^v = 0$ ovunque, e $X = f \, \partial_u$. Ora l'@eq:tlie-killing-equation dà $2(a + b\cos v)^2 \, \partial_u f = 0$ per $(i, j) = (u, u)$, e $(a + b\cos v)^2 \, \partial_v f = 0$ per $(i, j) = (u, v)$. Quindi $f$ è costante.
:::

::: figure fig:tlie-killing-torus {fig=g4-tlie-killing-torus width=1.0}
Campi di Killing sui due tori. (a) Il toro piatto, disegnato come un quadrato con lati opposti incollati: i campi costanti $\partial_u$ e $\partial_v$ sono campi di Killing. (b) Il toro di rotazione: il campo $\partial_u$ fa ruotare il toro attorno al suo asse, ed è l'unico campo di Killing, a meno di un fattore costante.
:::

I flussi del toro piatto spostano ogni punto in due direzioni indipendenti. I flussi del toro di rotazione lo fanno ruotare soltanto attorno al suo asse, e conservano ogni circonferenza $v = \text{const}$. Questo si accorda con la curvatura: $K$ è negativa sulla circonferenza interna $v = \pi$ e positiva su quella esterna $v = 0$. Le dimensioni $3$, $2$ e $1$ delle algebre di Killing della sfera e dei due tori non cambiano con le isometrie. Questo fornisce una seconda dimostrazione che le due metriche sul toro non sono isometriche, che l'@exr:tlie-tori-not-isometric dimostra con la curvatura.

::: check chk:tlie-killing
1. Quali tra i campi $\partial_x$, $x \, \partial_x$, $-y \, \partial_x + x \, \partial_y$ e $y \, \partial_x + x \, \partial_y$ sono campi di Killing di $dx^2 + dy^2$ su $\mathbb{R}^2$?
2. Quali campi di Killing della sfera rotonda $S^2$ sono nulli al polo nord $(0, 0, 1)$?
3. Qual è la dimensione dello spazio dei campi di Killing di $\mathbb{R}^4$?
:::
