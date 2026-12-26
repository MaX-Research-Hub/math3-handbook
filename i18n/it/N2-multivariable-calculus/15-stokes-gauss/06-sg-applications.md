---
title: La legge di Gauss e le leggi di conservazione
source: content/N2-multivariable-calculus/15-stokes-gauss/06-sg-applications.md
source_hash: "d53218a1"
translator: agent
reviewed_by: ""
---

Il teorema di Gauss trasforma un enunciato relativo a ogni superficie chiusa in un enunciato relativo a ogni punto. La fisica lo usa in entrambe le direzioni. In questa sezione deduciamo tre leggi in questo modo: la legge di Gauss per il campo elettrico, l'equazione di continuità per un fluido e l'equazione del calore.

Ci serve un lemma, che dice che una funzione continua è determinata dai suoi integrali su piccole scatole.

::: lemma lem:sg-zero-integral (Una funzione con integrali nulli)
Sia $g$ continua su un aperto $U \subseteq \mathbb{R}^3$ e supponiamo che $\iiint_Q g \, dV = 0$ per ogni scatola $Q$ contenuta in $U$. Allora $g = 0$ su $U$.
:::

::: proof
Supponiamo che $g(\mathbf{p}) > 0$ per un punto $\mathbf{p}$ di $U$. Per continuità esiste un piccolo cubo $Q$ in $U$ attorno a $\mathbf{p}$ su cui $g > g(\mathbf{p})/2$. Allora $\iiint_Q g \, dV \ge \frac{1}{2} g(\mathbf{p}) \operatorname{vol}(Q) > 0$, una contraddizione. Se $g(\mathbf{p}) < 0$, si applica lo stesso ragionamento a $-g$.
:::

::: lean lem:sg-zero-integral
:::

## La legge di Gauss

Usiamo unità in cui una carica puntiforme $q$ nel punto $\mathbf{p}$ produce il campo elettrico
$$ \mathbf{E}(\mathbf{x}) = q \, \frac{\mathbf{x} - \mathbf{p}}{\lVert \mathbf{x} - \mathbf{p} \rVert^3} , \quad \mathbf{x} \ne \mathbf{p} . $$
Questa è la legge di Coulomb. Nel Sistema Internazionale compare un fattore costante aggiuntivo. Il campo di più cariche è la somma dei loro campi. La @fig:sg-gauss-law mostra una superficie chiusa con una carica all'interno e una carica all'esterno.

::: figure fig:sg-gauss-law {fig=n2-gauss-law width=0.75}
Una sezione di una superficie chiusa $\partial W$, con una carica $q_1$ all'interno e una carica $q_2$ all'esterno, e le linee di campo di ciascuna carica. Ogni linea di campo di $q_1$ attraversa $\partial W$ verso l'esterno. Ogni linea di campo di $q_2$ che incontra $\partial W$ entra in $W$ e ne esce di nuovo. La circonferenza tratteggiata è una piccola sfera attorno a $q_1$, usata nella dimostrazione della @prop:sg-gauss-law.
:::

::: proposition prop:sg-gauss-law (Legge di Gauss) {lean="none: the proof needs Gauss's theorem in general, which this library has not stated yet"}
Sia $W$ un solido come nel @thm:gauss-general, siano $\mathbf{p}_1, \dots, \mathbf{p}_k$ punti che non appartengono a $\partial W$, con le cariche $q_1, \dots, q_k$, e sia $\mathbf{E}$ il loro campo. Allora
$$ \iint_{\partial W} \mathbf{E} \cdot \mathbf{n} \, dS = 4\pi \sum_{\mathbf{p}_i \in W} q_i . $$ {#eq:sg-gauss-law}
:::

::: proof
Entrambi i membri sono somme sulle cariche, quindi basta dimostrare la formula per una singola carica $q$ in un punto $\mathbf{p}$. Per l'@ex:sg-radial, spostato nel punto $\mathbf{p}$, il campo ha divergenza 0 in ogni punto $\mathbf{x} \ne \mathbf{p}$.

Se $\mathbf{p}$ non appartiene a $W$, il campo è di classe $C^1$ su un aperto che contiene $W$, e il @thm:gauss-general dà il flusso 0. Se $\mathbf{p}$ appartiene a $W$, allora è un punto interno di $W$, poiché non sta su $\partial W$. Scegliamo $\varepsilon > 0$ abbastanza piccolo perché la palla chiusa $B$ di raggio $\varepsilon$ attorno a $\mathbf{p}$ sia contenuta in $W$. Sia $W'$ l'insieme $W$ privato dell'interno di $B$. Il suo bordo è dato da $\partial W$ insieme alla sfera $\partial B$, e su $\partial B$ la normale esterna di $W'$ è orientata verso $\mathbf{p}$. Il campo è di classe $C^1$ in un intorno di $W'$, quindi il flusso uscente da $W'$ è 0:
$$ \iint_{\partial W} \mathbf{E} \cdot \mathbf{n} \, dS - \iint_{\partial B} \mathbf{E} \cdot \frac{\mathbf{x} - \mathbf{p}}{\varepsilon} \, dS = 0 . $$
Il secondo integrale è il flusso uscente da una sfera attorno alla carica, che vale $4\pi q$ per l'@ex:surf-inverse-square.
:::

Questo enunciato è la **legge di Gauss**. Il flusso dipende solo dalle cariche interne, non dalla forma della superficie né dalle posizioni delle cariche. Una carica esterna non contribuisce, perché ogni linea di campo che entra nel solido ne esce anche.

Supponiamo ora che la carica sia distribuita con una densità continua $\rho$, in carica per unità di volume. La legge di Gauss si scrive allora $\iint_{\partial W} \mathbf{E} \cdot \mathbf{n} \, dS = 4\pi \iiint_W \rho \, dV$. Se $\mathbf{E}$ è di classe $C^1$, il teorema di Gauss trasforma il primo membro in $\iiint_W \operatorname{div} \mathbf{E} \, dV$. Questo vale per ogni scatola $W$, quindi il @lem:sg-zero-integral dà
$$ \operatorname{div} \mathbf{E} = 4\pi \rho . $$ {#eq:sg-gauss-law-local}
Questa è la forma puntuale della legge, la prima delle equazioni di Maxwell. Lo stesso vale per la gravità, con la densità di massa al posto di $\rho$ e con un segno meno, perché le masse si attraggono.

## L'equazione di continuità

Consideriamo un fluido con densità $\rho(\mathbf{x}, t)$ e campo di velocità $\mathbf{u}(\mathbf{x}, t)$ nel punto $\mathbf{x}$ e al tempo $t$. Il vettore $\rho \mathbf{u}$ è il [flusso di massa]{.idx}: per la @sec:surf-flux, la massa che attraversa una piccola superficie nell'unità di tempo è $\rho \mathbf{u} \cdot \mathbf{n} \, dS$. La @fig:sg-continuity-equation mostra il bilancio per una piccola scatola.

::: figure fig:sg-continuity-equation {fig=n2-continuity-equation width=0.7}
Il bilancio di massa per una piccola scatola di spigoli $\Delta x$, $\Delta y$ e $\Delta z$, visto dall'alto. Il fluido entra dalla faccia sinistra con flusso di massa $\rho u_1$ in $x$ ed esce dalla faccia destra con flusso di massa $\rho u_1$ in $x + \Delta x$. La differenza, moltiplicata per l'area della faccia, è approssimativamente $\partial(\rho u_1)/\partial x \, \Delta x \, \Delta y \, \Delta z$. Le altre due coppie di facce danno gli altri due termini della divergenza.
:::

Fissiamo una scatola $Q$. La massa del fluido in $Q$ al tempo $t$ è $M(t) = \iiint_Q \rho \, dV$. La massa non si crea né si distrugge, quindi $M$ decresce alla velocità con cui la massa esce attraverso $\partial Q$:
$$ M'(t) = -\iint_{\partial Q} \rho \mathbf{u} \cdot \mathbf{n} \, dS = -\iiint_Q \operatorname{div}(\rho \mathbf{u}) \, dV , $$
per il @thm:gauss-box. Siano $\rho$ e $\mathbf{u}$ di classe $C^2$. Allora possiamo derivare sotto il segno di integrale: $M'(t) = \iiint_Q \partial \rho / \partial t \, dV$, come nella dimostrazione del @lem:tech-differentiate-under, che vale senza cambiamenti per un integrale triplo. Quindi $\iiint_Q \big( \partial \rho / \partial t + \operatorname{div}(\rho \mathbf{u}) \big) dV = 0$ per ogni scatola $Q$, e il @lem:sg-zero-integral dà l'**equazione di continuità**
$$ \frac{\partial \rho}{\partial t} + \operatorname{div}(\rho \mathbf{u}) = 0 . $$ {#eq:sg-continuity}
Se il fluido non è comprimibile, come quasi non lo è l'acqua, allora $\rho$ è costante e l'equazione diventa $\operatorname{div} \mathbf{u} = 0$. Il campo di velocità di questo fluido è a divergenza nulla, e il flusso di $\mathbf{u}$ attraverso ogni superficie chiusa è 0: da ogni regione esce tanta acqua quanta ne entra.

Lo stesso ragionamento si applica a ogni grandezza conservata: massa, carica elettrica, energia. Se $c$ è la sua densità e $\mathbf{J}$ è il suo flusso, allora $\partial c / \partial t + \operatorname{div} \mathbf{J} = 0$. Un'equazione di questo tipo è una [legge di conservazione]{.idx}.

## L'equazione del calore

Sia $T(\mathbf{x}, t)$ la temperatura in un corpo solido. L'energia termica per unità di volume è $\kappa T$, dove la costante $\kappa > 0$ è la capacità termica del materiale per unità di volume. Il calore fluisce dal caldo verso il freddo, e la legge di Fourier afferma che il suo flusso è $\mathbf{J} = -k \nabla T$, con una costante $k > 0$, la conducibilità termica. La legge di conservazione $\kappa \, \partial T / \partial t + \operatorname{div} \mathbf{J} = 0$ diventa
$$ \kappa \frac{\partial T}{\partial t} = k \operatorname{div} \nabla T = k \, \Delta T , $$ {#eq:sg-heat}
poiché $\operatorname{div} \nabla T = T_{xx} + T_{yy} + T_{zz}$ è il laplaciano della @def:harmonic. Questa è l'**equazione del calore**. Una temperatura che non varia nel tempo soddisfa $\Delta T = 0$: è una funzione armonica. Ostrogradskij trovò la sua forma del teorema di Gauss mentre lavorava su questa equazione, come raccontano le note di questo capitolo.

::: check chk:sg-applications
1. Una carica $q$ è posta nel centro del cubo $[-1, 1]^3$. Usa la simmetria e la legge di Gauss per trovare il flusso del suo campo attraverso una faccia del cubo.
2. Un fluido ha velocità $\mathbf{u} = (x, y, -2z)$. Questo moto è compatibile con una densità costante?
:::
