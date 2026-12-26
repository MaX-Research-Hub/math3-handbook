---
title: Il punto di bordo
source: content/N9-partial-differential-equations/03-laplace-equation/04-plp-hopf.md
source_hash: "2806dd1a"
translator: agent
reviewed_by: ""
---

## Il lemma di Hopf

Sia $u$ armonica su $U$ e non costante, e abbia il suo massimo su $\bar U$ in un punto di bordo $z$. Quando ci si muove da $z$ dentro $U$, la funzione decresce. Quindi la sua derivata nella direzione di $\nu$ è almeno $0$. Il lemma di Hopf dice di più: è positiva.

::: theorem thm:plp-hopf (Lemma del punto di bordo di Hopf) {lean="none: Mathlib has no Hopf boundary point lemma and no interior ball condition"}
Sia $B = B(c, R)$, sia $z \in \partial B$ e $\nu = (z - c)/R$. Sia $u$ di classe $C^2$ su $B$ e continua su $B \cup \{z\}$, con $\Delta u \ge 0$ su $B$ e
$$ u(x) < u(z) \quad \text{per ogni } x \in B . $$
Allora
$$ \liminf_{t \to 0^+} \frac{u(z) - u(z - t\nu)}{t} > 0 . $$ {#eq:plp-hopf}
In particolare, se $u$ ha la derivata $\partial_\nu u(z)$ dall'interno, è positiva.
:::

::: proof
Il piano prevede tre passi. Rendi la palla più piccola, in modo che $u$ sia continua fino a tutta la sfera. Costruisci una funzione $v$ su una corona che sia $0$ sulla sfera esterna, abbia $\Delta v > 0$ e decresca verso l'esterno con un tasso positivo. Poi confronta $u - u(z)$ con un multiplo di $-v$.

*Passo 1.* La palla di centro $\frac12(c + z)$ e raggio $\frac{R}{2}$ ha $z$ sul suo bordo, con la stessa $\nu$. La sua chiusura è contenuta in $B \cup \{z\}$. Quindi possiamo sostituire $B$ con questa palla. Allora $u$ è continua su $\bar B$, e $u < u(z)$ su $\bar B$ tranne in $z$. Indichiamo di nuovo con $R$ il nuovo raggio e spostiamo il centro in $0$.

*Passo 2.* Sia $A = \{ x : \frac{R}{2} < |x| < R \}$, e per $\alpha > 0$ sia
$$ v(x) = e^{-\alpha |x|^2} - e^{-\alpha R^2} . $$ {#eq:plp-barrier}
Allora $v = 0$ per $|x| = R$ e $v > 0$ in $A$. Da $\partial v/\partial x_j = -2\alpha x_j e^{-\alpha |x|^2}$ si ottiene
$$ \Delta v = e^{-\alpha |x|^2} \big( 4\alpha^2 |x|^2 - 2n\alpha \big) . $$
Su $A$ vale $4\alpha^2 |x|^2 \ge \alpha^2 R^2$. Quindi con $\alpha = 4n/R^2$ la parentesi è almeno $\alpha (\alpha R^2 - 2n) = 2n\alpha > 0$, e $\Delta v > 0$ su $A$.

*Passo 3.* La sfera $|x| = \frac{R}{2}$ è compatta, e $u < u(z)$ su di essa. Quindi esiste $m > 0$ tale che $u \le u(z) - m$ lì. Scegli $\eta > 0$ abbastanza piccolo che $\eta v \le m$ su questa sfera, e poni
$$ w = u - u(z) + \eta v $$
su $\bar A$. Sulla sfera interna $w \le -m + m = 0$. Sulla sfera esterna $v = 0$ e $w = u - u(z) \le 0$. Inoltre $\Delta w \ge \eta \Delta v > 0$ su $A$. Per il @lem:plp-weak-maximum, $w \le 0$ su $A$. Per $t > 0$ piccolo questo dà nel punto $z - t\nu \in A$
$$ \frac{u(z) - u(z - t\nu)}{t} \ge \eta \, \frac{v(z - t\nu)}{t} \longrightarrow -\eta \, \partial_\nu v(z) = 2\eta \alpha R e^{-\alpha R^2} > 0 \qquad (t \to 0^+) . $$
Quindi il limite inferiore è almeno $2 \eta \alpha R e^{-\alpha R^2}$.
:::

Questo è il **lemma del punto di bordo di Hopf**, e la @fig:plp-hopf mostra la sua dimostrazione. Una funzione come $v$, che controlla un'altra funzione vicino a un punto di bordo si chiama barriera. Il Capitolo 4 usa di nuovo le barriere. La corona è essenziale: nel centro della palla $\Delta v = -2n\alpha < 0$.

::: figure fig:plp-hopf {fig=n9-plp-hopf width=0.95}
La dimostrazione del lemma di Hopf. (a) La corona $A$ tra le sfere di raggio $\frac{R}{2}$ e $R$, e il punto di bordo $z$ con la normale $\nu$. (b) Lungo il raggio verso $z$, per $u = x_1$ nel piano con $R = 1$: il grafico di $u - u(z)$ resta sotto $-\eta v$, che arriva in $z$ con una pendenza positiva. Qui $\alpha = 4.5$ e $\eta = 1.59$. Ogni $\alpha > 4$ rende $\Delta v > 0$ su questa corona, quindi anche questo valore minore funziona.
:::

::: example ex:plp-hopf-hypotheses (A che cosa servono le ipotesi)
Per $u = x_1$ sulla palla unitaria, $z = (1, 0, \dots, 0)$ è il punto di massimo, e $\partial_\nu u(z) = 1$. Per la funzione $u = -(1 - x_1)^2$ sulla stessa palla la derivata in $z$ è $0$, benché $u < u(z)$ all'interno. Il lemma non si applica, poiché $\Delta u = -2 < 0$. In un punto angoloso di $U$ non esiste una palla in $U$ che lo tocchi. Lì una funzione armonica può avere un massimo con derivata $0$ (@exr:plp-corner).
:::

## Il problema di Neumann

::: definition def:plp-neumann (Problema di Neumann)
Sia $U$ limitato e aperto con bordo di classe $C^1$. Il **problema di Neumann per l'equazione di Laplace** con i dati $f$ su $U$ e $h$ su $\partial U$ consiste nel trovare $u$ con
$$ -\Delta u = f \ \text{ su } U , \qquad \partial_\nu u = h \ \text{ su } \partial U . $$ {#eq:plp-neumann}
Qui $u$ è di classe $C^2$ su $U$ e di classe $C^1$ fino al bordo: $u$ e le sue derivate prime si prolungano in modo continuo a $\bar U$. La derivata $\partial_\nu u$ è $\nabla u \cdot \nu$ con il gradiente prolungato.
:::

::: lean def:plp-neumann
:::

Per una temperatura stazionaria, $h = 0$ significa che il bordo non lascia passare calore. Se $u$ è una soluzione, $u + C$ è una soluzione per ogni costante $C$. E i dati devono essere compatibili. Se $\partial U$ è liscio e $u$ è liscia fino al bordo, il teorema della divergenza dà $\int_{\partial U} h \, dS = -\int_U f \, dx$ (@ex:pcl-neumann tratta il caso $f = 0$). Esistono soluzioni che differiscono per più di una costante?

Diremo che $U$ ha una palla interna in $z \in \partial U$ se esiste una palla $B \subseteq U$ con $z \in \partial B$. Se $\partial U$ è di classe $C^1$, i piani tangenti a $\partial B$ e $\partial U$ in $z$ coincidono. Quindi anche le normali esterne di $B$ e $U$ in $z$ coincidono. Un bordo di classe $C^2$ ha una palla interna in ogni punto [@gilbargtrudinger2001, Sezione 3.2].

::: corollary cor:plp-neumann (Unicità a meno di una costante) {lean="none: needs the Green identities on a domain with a normal derivative, which Mathlib does not have"}
Sia $U$ limitato, aperto e connesso, con bordo di classe $C^1$ e con una palla interna in ogni punto di bordo. Siano $u_1$ e $u_2$ soluzioni del problema di Neumann @eq:plp-neumann con gli stessi dati $f$ e $h$. Allora $u_1 - u_2$ è costante.
:::

::: proof
La funzione $w = u_1 - u_2$ è armonica su $U$ e di classe $C^1$ fino al bordo, con $\partial_\nu w = 0$. Supponi che $w$ non sia costante. Ha un massimo sul compatto $\bar U$, e per la parte 1 del @thm:plp-strong-maximum nessun punto di $U$ è un punto di massimo. Quindi esiste un punto di massimo $z \in \partial U$, e $w(x) < w(z)$ per ogni $x \in U$.

Sia $B \subseteq U$ una palla interna in $z$. Per il @thm:plp-hopf il limite inferiore di $\frac1t \big( w(z) - w(z - t\nu) \big)$ è positivo. Ma questo rapporto ha limite $\partial_\nu w(z)$. Infatti
$$ \frac{w(z) - w(z - t\nu)}{t} = \frac1t \int_0^t \nabla w(z - s\nu) \cdot \nu \, ds , $$
e $\nabla w$ è continua su $\bar U$. Quindi $\partial_\nu w(z) > 0$, e questo è assurdo.
:::

Se $U$ non è connesso, si ottiene una costante su ogni componente, e le costanti possono essere diverse.

Per dati lisci compatibili e un $U$ liscio e connesso esiste una soluzione. I metodi del Capitolo 8 portano alla dimostrazione.

::: check chk:plp-hopf
1. Sia $u$ armonica in un intorno della palla unitaria chiusa e non costante, con un minimo sulla palla nel punto di bordo $z$. Qual è il segno di $\partial_\nu u(z)$?
2. Per quali $f = \text{const}$ il problema $-\Delta u = f$ sulla palla unitaria di $\mathbb{R}^n$, $\partial_\nu u = 1$, può avere una soluzione? Trovane una.
3. Perché la dimostrazione del @thm:plp-hopf non usa $v$ su tutta la palla?
:::
