---
title: Isotopia
source: content/G9-differential-topology/05-tubular-neighbourhoods/03-tubn-isotopy.md
source_hash: "485df51b"
translator: agent
reviewed_by: ""
---

Una curva chiusa di filo sta nell'acqua. Quando muovi il filo, trascini con te l'acqua vicino a esso, mentre lontano l'acqua resta in quiete. Questa sezione dimostra che ogni moto liscio di una sottovarietà compatta può essere prolungato in questo modo a un moto della varietà intera.

## Due tipi di moto

Sia $M$ una varietà senza bordo e sia $S$ una varietà con o senza bordo.

::: definition def:tubn-isotopy (Isotopia di embedding) {lean="none: Mathlib has smooth embeddings as IsSmoothEmbedding, and no isotopies between them"}
Un'**isotopia di embedding** di $S$ in $M$ è un'applicazione liscia $F \colon S \times J \to M$, dove $J$ è un intervallo aperto con $[0, 1] \subseteq J$, tale che $F_t = F(\cdot, t)$ è un embedding liscio per ogni $t \in J$. Allora $F_0$ e $F_1$ sono *isotope*. Due sottovarietà sono *isotope* se sono immagini di embedding isotopi.
:::

La condizione ha due parti. Ogni applicazione $F_t$ è un embedding e $F$ è liscia in tutte e due le variabili contemporaneamente.

Se un'applicazione $F$ è data solo per $t \in [0, 1]$ ed è liscia lì, allora $F(x, h(t))$ con il passo $h$ del @lem:pou-step è un'isotopia su $S \times \mathbb{R}$ con gli stessi estremi. È costante in $t$ per $t \leq 0$ e per $t \geq 1$. Così due isotopie, da $F_0$ a $F_1$ e da $F_1$ a $F_2$, si combinano in una sola da $F_0$ a $F_2$. Quindi essere isotopi è una relazione di equivalenza.

::: definition def:tubn-ambient-isotopy (Isotopia ambiente) {lean="none: Mathlib has no isotopies between smooth embeddings"}
Un'**isotopia ambiente** di $M$ è un'applicazione liscia $\Phi \colon M \times \mathbb{R} \to M$ tale che ogni $\Phi_t$ è un diffeomorfismo di $M$ e $\Phi_0$ è l'identità. Ha *supporto compatto* se esiste un compatto $K \subseteq M$ con $\Phi_t(y) = y$ per ogni $t$ e ogni $y \notin K$. Allora diciamo che il suo supporto è contenuto in $K$.
:::

Se $\Phi$ è un'isotopia ambiente e $S \subseteq M$ è una sottovarietà, allora $\Phi_t|_S$ è un'isotopia di embedding. La domanda è se ogni isotopia abbia questa forma. Le isotopie ambiente si compongono: con $\Phi$ e $\Psi$, anche $\Psi_t \circ \Phi_t$ è un'isotopia ambiente, e termina con $\Psi_1 \circ \Phi_1$.

## Flussi dipendenti dal tempo

Troviamo isotopie ambiente come flussi di campi che variano nel tempo. Per uso successivo ammettiamo un bordo.

::: lemma lem:tubn-time-flow (Campi a supporto compatto) {lean="none: Mathlib has local flows of time dependent fields on vector spaces, and no global statement for manifolds"}
Sia $X$ una varietà con o senza bordo e sia $K \subseteq X$ un compatto. Per ogni $t \in \mathbb{R}$ sia $V_t$ un campo vettoriale su $X$ nullo fuori da $K$ e tangente a $\partial X$ nei punti di $\partial X$, e sia $V_t(x)$ liscio in $(x, t)$. Esiste un'unica applicazione $\Phi \colon X \times \mathbb{R} \to X$ tale che
$$ \Phi_0(x) = x , \qquad \frac{\partial}{\partial t} \Phi_t(x) = V_t(\Phi_t(x)) . $$ {#eq:tubn-time-flow}
È liscia, ogni $\Phi_t$ è un diffeomorfismo di $X$ che manda $\partial X$ su $\partial X$, e $\Phi_t(x) = x$ per $x \notin K$.
:::

::: proof
Su $Y = X \times \mathbb{R}$ consideriamo il campo $(V_t(x), \partial/\partial t)$, che non varia nel tempo ed è tangente a $\partial Y = \partial X \times \mathbb{R}$.

*Curve locali.* In un punto di $Y$ fuori da $\partial Y$ esistono curve integrali per un breve intervallo di tempo, e dipendono in modo liscio dal punto iniziale (@thm:vff-fundamental-flows). In un punto di $\partial Y$ prendiamo una carta in un semispazio e prolunga il campo in modo liscio a un aperto di $\mathbb{R}^{n + 1}$. Il campo prolungato è tangente al bordo del semispazio, quindi ha curve integrali entro questo bordo. Le curve integrali sono uniche. Quindi una curva che parte nel semispazio aperto non raggiunge il bordo, e una curva che parte sul bordo vi resta. Perciò le curve del campo prolungato che partono nel semispazio vi restano per un breve tempo, e dipendono in modo liscio dal punto iniziale.

*Tutti i tempi.* Sia $T > 0$. Come nel @lem:vff-uniform-time, il compatto $K \times [-T, T]$ ammette un $\varepsilon > 0$ tale che la curva per ognuno dei suoi punti esiste per $|s| < \varepsilon$. Per $x \notin K$ la curva per $(x, t)$ è $(x, t + s)$ per ogni $s$. Quindi ogni punto di $X \times [-T, T]$ ha una curva per $|s| < \varepsilon$. Una curva massimale ha il tempo come seconda componente. Se avesse un estremo finito, scegli $T$ maggiore del valore assoluto del tempo in tale estremo. Un punto della curva a distanza minore di $\varepsilon$ dall'estremo darebbe una curva più lunga, una contraddizione. Quindi le curve esistono per tutti i tempi, e il flusso $\theta_s$ su $Y$ è liscio come composizione di flussi per tempi brevi.

Ora $\theta_t(x, 0) = (\Phi_t(x), t)$ definisce $\Phi$, e l'@eq:tubn-time-flow è l'equazione delle curve integrali. L'inversa di $\Phi_t$ è la prima componente di $x \mapsto \theta_{-t}(x, t)$, che è liscio. Le curve che partono in $\partial Y$ restano in $\partial Y$, per tempi positivi e negativi.
:::

Ogni isotopia ambiente a supporto compatto nasce così, dal campo $V_t(y) = \frac{\partial}{\partial t}\Phi_t(x)$ con $x = \Phi_t^{-1}(y)$.

## Il teorema di prolungamento

Un'isotopia $F$ di $S$ determina una velocità $\partial F/\partial t$ nei punti della sottovarietà mobile, e in nessun altro punto. La *traccia* di $F$ è l'immagine di $\widehat{F}(x, t) = (F(x, t), t)$ in $M \times J$. Nella traccia le sottovarietà a tempi diversi sono disgiunte, benché in $M$ possano incontrarsi. Quindi la velocità è una funzione ben definita sulla traccia. La prolunga.

::: lemma lem:tubn-extend (Prolungamento di funzioni da un'immersione iniettiva) {lean="none: Mathlib has the partitions of unity that the proof uses, and no statement in this form"}
Sia $P$ una varietà con o senza bordo, $Q$ una varietà senza bordo, $i \colon P \to Q$ un'immersione iniettiva e $C \subseteq P$ un compatto. Sia $g \colon P \to \mathbb{R}^K$ liscia. Esiste un'applicazione liscia $G \colon Q \to \mathbb{R}^K$ a supporto compatto con $G(i(p)) = g(p)$ per ogni $p \in C$.
:::

::: proof
Sia $p \in C$. Prendi una carta intorno a $p$, con valori in un semispazio se $p \in \partial P$. In essa le applicazioni $i$ e $g$ si prolungano in modo liscio a un aperto di $\mathbb{R}^m$, e il prolungamento di $i$ è ancora un'immersione vicino a $p$. Per il @cor:sie-local-forms esiste un'applicazione liscia $r$ da un intorno aperto $Q'$ di $i(p)$ a tale aperto con $r(i(p')) = p'$ per ogni $p'$ in un intorno $P_p$ di $p$ in $P$. Sia $G_p = g \circ r$ su $Q'$. Poiché $i$ è iniettiva, il compatto $i(C \setminus P_p)$ non contiene $i(p)$. Quindi $Q_p = Q' \setminus i(C \setminus P_p)$ è un intorno aperto di $i(p)$, e $G_p(i(p')) = g(p')$ per ogni $p' \in C$ con $i(p') \in Q_p$.

Gli insiemi $Q_p$ e $Q \setminus i(C)$ coprono $Q$. Con una partizione dell'unità subordinata $(\psi_p)$, $\psi$ poni $G = \sum_p \psi_p G_p$. In un punto $i(p')$ con $p' \in C$ tutte le funzioni $G_p$ che compaiono hanno valore $g(p')$, e $\psi = 0$. Quindi $G(i(p')) = g(p')$. Moltiplica $G$ per una funzione liscia a supporto compatto che vale $1$ su $i(C)$.
:::

::: theorem thm:tubn-isotopy-extension (Teorema di prolungamento dell'isotopia) {lean="none: Mathlib has no isotopies between smooth embeddings"}
Sia $M$ una varietà senza bordo, $S$ una varietà compatta con o senza bordo, di dimensione qualsiasi fino a $\dim M$, e $F \colon S \times J \to M$ un'isotopia di embedding.

1. Esiste un'isotopia ambiente $\Phi$ di $M$ a supporto compatto tale che $\Phi_t \circ F_0 = F_t$ per ogni $t \in [0, 1]$.
2. Se $U \subseteq M$ è aperto e $F_t(S) \subseteq U$ per ogni $t \in [0, 1]$, allora il supporto di $\Phi$ può essere scelto in $U$.
3. Sia $A \subseteq M$ chiuso e $O \supseteq A$ aperto. Supponi che per ogni $x \in S$ valga o che $F_t(x)$ sia lo stesso punto per ogni $t \in J$, oppure che $F_t(x) \notin O$ per ogni $t \in J$. Allora $\Phi$ può essere scelto con $\Phi_t(y) = y$ per ogni $t$ e ogni $y$ in un intorno di $A$.
:::

Questo è il **teorema di prolungamento dell'isotopia**. La @fig:tubn-isotopy mostra una curva chiusa che si muove e il campo che costruiamo.

::: figure fig:tubn-isotopy {fig=g9-tubn-isotopy width=1.0}
Un'isotopia di una circonferenza nel piano. (a) Le posizioni $F_t(S)$ per cinque valori di $t$. (b) A un dato istante la curva ha velocità $\partial F/\partial t$ lungo se stessa. (c) Il campo $V_t$ prolunga questa velocità. È nullo fuori dalla curva tratteggiata, e il suo flusso trascina l'intero piano.
:::

::: proof
*Parte 1.* Sia $M \subseteq \mathbb{R}^K$. L'applicazione $\widehat{F}(x, t) = (F(x, t), t)$ da $S \times J$ a $M \times J$ è iniettiva. È un'immersione: un vettore $(u, a)$ nel nucleo del suo differenziale ha $a = 0$, allora $d(F_t)(u) = \mathbf{0}$, quindi $u = \mathbf{0}$. Applica il @lem:tubn-extend a $\widehat{F}$, al compatto $S \times [0, 1]$ e alla funzione $\partial F/\partial t$ con valori in $\mathbb{R}^K$. Otteniamo un'applicazione liscia $G \colon M \times J \to \mathbb{R}^K$ a supporto compatto, e la prolunga per $\mathbf{0}$ a $M \times \mathbb{R}$. Sia $V_t(y)$ la proiezione ortogonale di $G(y, t)$ su $T_yM$. Questo è un campo liscio nullo fuori da $K \times \mathbb{R}$ per un compatto $K \subseteq M$, e
$$ V_t(F_t(x)) = \frac{\partial F}{\partial t}(x, t) \qquad \text{per } x \in S , \ 0 \leq t \leq 1 , $$ {#eq:tubn-track-field}
poiché questa velocità è già un vettore tangente a $M$. Sia $\Phi$ il flusso del @lem:tubn-time-flow. Per $x \in S$ le curve $\Phi_t(F_0(x))$ e $F_t(x)$ tutte e due risolvono @eq:tubn-time-flow per $0 \leq t \leq 1$, con la stessa condizione iniziale. Quindi sono uguali.

*Parte 2.* L'insieme dei $t \in J$ con $F_t(S) \subseteq U$ è aperto, poiché $S$ è compatta. Quindi $F$ è un'isotopia nella varietà $U$ dopo aver ristretto $J$. La Parte 1 in $U$ dà un'isotopia ambiente di $U$ a supporto compatto, e lo prolunga per l'identità.

*Parte 3.* Scegli una funzione liscia $\chi \colon M \to [0, 1]$ che vale $0$ in un intorno di $A$ e $1$ fuori da $O$. Il campo $\chi V_t$ soddisfa ancora @eq:tubn-track-field. Se $F_t(x) \notin O$, allora $\chi = 1$ lì, e se $F_t(x)$ non si muove, tutti e due i membri sono $\mathbf{0}$. Il flusso di $\chi V_t$ è costante dove $\chi = 0$.
:::

Il teorema include il caso $\dim S = \dim M$, per esempio una palla chiusa che si muove in $M$. Le parti 2 e 3 possono essere usate insieme. Se $M$ è l'interno di una varietà $X$ con bordo, allora $\Phi$ si prolunga a $X$ per l'identità.

::: corollary cor:tubn-complements (Complementi) {lean="none: Mathlib has no isotopies between smooth embeddings"}
Siano $S_0$ e $S_1$ sottovarietà compatte isotope di $M$, con o senza bordo. Esiste un diffeomorfismo di $M$ a supporto compatto che manda $S_0$ su $S_1$. In particolare $M \setminus S_0$ e $M \setminus S_1$ sono diffeomorfe.
:::

Quindi un invariante del complementare, per esempio il suo [[fundamental-group|gruppo fondamentale]], può dimostrare che due sottovarietà non sono isotope.

::: example ex:tubn-two-knots (La circonferenza e il nodo trifoglio)
Il complementare di una circonferenza piana in $\mathbb{R}^3$ ha gruppo $\mathbb{Z}$ (@prop:svk-circle-complement). Il complementare di un nodo trifoglio ha gruppo $\langle x, y \mid x^2 = y^3 \rangle$ (@prop:svk-trefoil), che non è abeliano (@ex:svk-amalgam-23). Quindi nessun'isotopia conduce dalla circonferenza al trifoglio. Tutte e due le curve sono immagini di $S^1$, e le due embedding sono omotope, poiché ogni applicazione in $\mathbb{R}^3$ è omotopa a un'applicazione costante.
:::

## Due modi di barare

Tutte e due le ipotesi sono necessarie: $S$ è compatta e $F$ è liscia in tutte e due le variabili. Per gli esempi ci serve un *nodo lungo*, un embedding liscio $k \colon \mathbb{R} \to \mathbb{R}^3$ con $k(u) = (u, 0, 0)$ per $|u| \geq 1$ e $|k(u)| \leq 1$ per $|u| \leq 1$, il cui complementare ha il gruppo del trifoglio.

Un tale $k$ esiste. Prendi un trifoglio in $\mathbb{R}^3$ e sostituisci un arco breve intorno a uno dei suoi punti $p$ con un pezzo della retta tangente in quel punto. Se l'arco è abbastanza breve, ciò modifica la curva e la sua derivata di poco, e per il @thm:trnv-stability tutte le curve sulla strada rettilinea dalla vecchia alla nuova sono embedding. Quindi la nuova curva è isotopa al trifoglio, e il suo complementare in $S^3 = \mathbb{R}^3 \cup \{\infty\}$ ha lo stesso gruppo. L'inversione $x \mapsto p + (x - p)/|x - p|^2$ è un diffeomorfismo di $S^3$ che scambia $p$ e $\infty$. Manda la curva in una curva per $\infty$ che è una retta fuori da una palla. Dopo una similitudine e una nuova parametrizzazione ottieni $k$ in $\mathbb{R}^3$, e
$$ \mathbb{R}^3 \setminus k(\mathbb{R}) = S^3 \setminus (k(\mathbb{R}) \cup \{\infty\}) . $$ {#eq:tubn-long-knot}

::: example ex:tubn-long-knot (Un nodo che fugge)
Per $t > 0$ sia $F_t(u) = k(u - \tfrac1t) + (\tfrac1t, 0, 0)$, e sia $F_t(u) = (u, 0, 0)$ per $t \leq 0$. Per $t > 0$ l'immagine è il nodo lungo, con la sua parte annodata intorno al punto $(\tfrac1t, 0, 0)$. Vicino a un punto $(u_0, 0) \in \mathbb{R} \times \mathbb{R}$ la parte annodata è lontana per $t$ piccolo: se $|u| \leq |u_0| + 1$ e $\tfrac1t > |u_0| + 2$, allora $F_t(u) = (u, 0, 0)$. Quindi $F$ è liscia su $\mathbb{R} \times \mathbb{R}$, e ogni $F_t$ è un embedding con immagine chiusa. Questa è un'isotopia dalla retta al nodo lungo.

Il complementare della retta ha gruppo $\mathbb{Z}$, poiché $\mathbb{R}^3$ privato dell'asse $x$ è il prodotto di una retta e di un piano privato di un punto. Il complementare di $k(\mathbb{R})$ ha un gruppo che non è abeliano. Quindi nessun diffeomorfismo di $\mathbb{R}^3$ manda una immagine sull'altra, e nessun'isotopia ambiente conduce $F_0$ a $F_1$. Il teorema non si applica, poiché $S = \mathbb{R}$ non è compatta. La velocità dei punti della traccia cresce senza limite per $t \to 0$.
:::

::: example ex:tubn-pulled-knot (Un nodo stretto)
Ora sia $G_t(u) = t \, k(u/t)$ per $0 < t \leq 1$, e sia $G_0(u) = (u, 0, 0)$. La parte annodata sta nella palla di raggio $t$ intorno a $\mathbf{0}$, come nella @fig:tubn-shrink. Poiché $|G_t(u) - (u, 0, 0)| \leq 2t$, l'applicazione $G$ è continua su $\mathbb{R} \times [0, 1]$. Ogni $G_t$ è un embedding liscio. Fuori dalla palla unitaria nulla si muove, quindi possiamo aggiungere il punto $\infty$ e ottenere una famiglia di embedding della circonferenza in $S^3$. Per $t = 1$ è un trifoglio, e per $t = 0$ è una circonferenza massima. Nessun diffeomorfismo di $S^3$ manda una sull'altra, poiché i gruppi dei complementari sono diversi.

Quindi una famiglia continua di embedding lisci di un compatto $S$ non è per forza un'isotopia. Ciò che manca è la differenziabilità di $G$ in tutte e due le variabili in $(0, 0)$. La derivata $\partial G_t/\partial u = k'(u/t)$ assume per ogni $t > 0$ tutti i valori che $k'$ assume. Quindi non ha limite in $(0, 0)$.
:::

::: figure fig:tubn-shrink {fig=g9-tubn-shrink width=1.0}
Un nodo viene stretto in un punto. La curva $G_t$ è una copia riscalata del nodo lungo, per $t = 1$, $t = 1/2$, $t = 1/4$ e $t = 0$. Ogni curva è liscia, e la retta finale è anch'essa liscia. La circonferenza ha raggio $t$.
:::

In dimensione $2$ la figura nasconde questo. Una curva nel piano che riduce le sue oscillazioni nello stesso modo termina anch'essa come una retta, ma lì le due curve sono isotope per un altro moto.

::: check chk:tubn-isotopy
1. Sia $F_t(x) = x + t(y - x)$ che muove un punto $x$ di $\mathbb{R}^n$ in $y$. Quale campo su $\mathbb{R}^n$ prolunga la parte 1 del @thm:tubn-isotopy-extension, e da dove?
2. Perché i punti $F_0(x)$ e $F_1(x')$ possono essere uguali per $x \neq x'$ senza una contraddizione con l'unicità della velocità?
3. Due circonferenze disgiunte in $\mathbb{R}^3$ hanno numero di allacciamento $1$. Un'altra coppia ha numero di allacciamento $0$. Esiste un'isotopia di $S^1 \sqcup S^1$ da una coppia all'altra?
4. Nell'@ex:tubn-long-knot, qual è la velocità $\partial F/\partial t$ nel punto in mezzo alla parte annodata?
:::
