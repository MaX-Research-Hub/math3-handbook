---
title: Forme simplettiche
source: content/G4-manifolds/08-forms-on-manifolds/08-dfm-symplectic.md
source_hash: "fc98d8d6"
translator: agent
reviewed_by: ""
---

Un pendolo di lunghezza $1$ con gravità $1$ forma con la verticale in basso un angolo $q$ e ha impulso $p = q'$. La sua energia è $H = \frac12 p^2 - \cos q$, e il suo moto è $q' = p$, $p' = -\sin q$. L'angolo vive su $S^1$, quindi gli stati formano il cilindro $S^1 \times \mathbb{R}$. La @fig:dfm-pendulum disegna il moto. Ogni orbita resta su una curva di livello di $H$, e il flusso conserva l'area di ogni regione di stati. I due fatti vengono da una $2$-forma sul cilindro.

::: figure fig:dfm-pendulum {fig=g4-dfm-pendulum width=1.0}
Il pendolo $H(q, p) = \frac12 p^2 - \cos q$. (a) Il piano delle fasi, tagliato lungo $q = \pi$. Il campo hamiltoniano $X_H = p \, \partial_q - \sin q \, \partial_p$ è tangente alle curve di livello di $H$. Le orbite chiuse con $H = -0.5$, $0$ e $0.5$ sono oscillazioni, della forma $q = 2 \arcsin(k \sin s)$, $p = 2k \cos s$ con $H = 2k^2 - 1$. La separatrice $p = \pm 2 \cos(q/2)$ con $H = 1$ le separa dalle orbite con $H = 1.6$ e $2.6$, che compiono giri completi, sopra e sotto. Le frecce seguono le curve nel verso del flusso. (b) Le stesse curve sul cilindro $S^1 \times \mathbb{R}$, con $q$ l'angolo attorno all'asse e $p$ l'altezza. Le orbite che compiono giri completi, la separatrice e l'oscillazione con $H = 0.5$ passano dietro il cilindro, e le loro parti sul retro sono tratteggiate.
:::

## La forma tautologica

Il cilindro è il fibrato cotangente $T^*S^1$ della @def:tgt-cotangent-bundle: uno stato è un punto $q$ della circonferenza e un covettore $p \, dq$ in $q$. Su ogni fibrato cotangente c'è una $1$-forma che non richiede scelte.

::: definition def:dfm-tautological-form (Forma tautologica) {lean="none: this library has no tautological one-form yet"}
Sia $\pi \colon T^*M \to M$ il fibrato cotangente. La **$1$-forma tautologica** $\lambda$ su $T^*M$ è
$$ \lambda_\xi(v) = \xi\big( d\pi_\xi(v) \big) , \qquad \xi \in T^*M , \quad v \in T_\xi(T^*M) . $$
:::

La definizione prende un vettore $v$ nel punto $\xi$ di $T^*M$, lo proietta su $M$ e passa il risultato a $\xi$ stesso. Una carta $(q^1, \dots, q^n)$ di $M$ dà la carta $(q^1, \dots, q^n, p_1, \dots, p_n)$ di $T^*M$, con $\xi = \sum_i p_i \, dq^i$. La proiezione $\pi$ dimentica $p$, quindi $d\pi(\partial_{q^i}) = \partial_{q^i}$ e $d\pi(\partial_{p_i}) = 0$. Allora $\lambda(\partial_{q^i}) = p_i$ e $\lambda(\partial_{p_i}) = 0$, cioè
$$ \lambda = \sum_{i=1}^n p_i \, dq^i . $$ {#eq:dfm-tautological}
Sul cilindro, $\lambda = p \, dq$. La formula sembra una scelta di coordinate, ma la definizione mostra che è la stessa in tutte le carte canoniche.

## Forme simplettiche

::: definition def:dfm-symplectic-form (Forma simplettica) {lean="none: the definition uses the exterior derivative on a manifold, which this library has not defined yet"}
Una **forma simplettica** su una varietà $M$ è una $2$-forma chiusa $\omega$ non degenere in ogni punto: se $\omega_p(v, w) = 0$ per ogni $w \in T_pM$, allora $v = 0$. La coppia $(M, \omega)$ è una varietà simplettica.
:::

In ogni punto, $\omega_p$ è una forma alternata non degenere, quindi per il @thm:form-symplectic-basis di A2 la dimensione di $M$ è pari. Una $2$-forma su una superficie è non degenere esattamente dove non è $0$, e ogni $2$-forma su una superficie è chiusa. Quindi la forma d'area $\omega$ di $S^2$ e la forma $d\theta \wedge d\varphi$ di $T^2$ sono simplettiche. Gli esempi principali sono i fibrati cotangenti.

::: theorem thm:dfm-symplectic-canonical (La forma simplettica canonica) {lean="none: the statement uses the exterior derivative on a manifold, which this library has not defined yet"}
Sul fibrato cotangente $T^*M$ di una varietà di dimensione $n$, $\omega = -d\lambda$ è una forma simplettica. In ogni carta canonica
$$ \omega = \sum_{i=1}^n dq^i \wedge dp_i , \qquad \omega^n = (-1)^{n(n-1)/2} \, n! \; dq^1 \wedge \dots \wedge dq^n \wedge dp_1 \wedge \dots \wedge dp_n . $$ {#eq:dfm-canonical}
:::

::: proof
La forma $\omega$ è esatta, quindi è chiusa. Per l'@eq:dfm-tautological, $d\lambda = \sum_i dp_i \wedge dq^i$, da cui la prima formula. Per un vettore $v = \sum_i (a^i \partial_{q^i} + b_i \partial_{p_i})$, l'@eq:dfm-interior-covectors dà $i_v \omega = \sum_i (a^i \, dp_i - b_i \, dq^i)$. Questa è $0$ solo per $v = 0$, quindi $\omega$ è non degenere. Per $\omega^n$, le $2$-forme $\tau_i = dq^i \wedge dp_i$ commutano, e $\tau_i \wedge \tau_i = 0$. In $(\tau_1 + \dots + \tau_n)^n$ sopravvivono solo i prodotti di fattori distinti, e ognuno dei $n!$ ordini dà $\tau_1 \wedge \dots \wedge \tau_n$. Spostare ogni $dp_i$ verso destra oltre $dq^{i+1}, \dots, dq^n$ costa $n - i$ scambi, e la somma di $n - i$ è $n(n-1)/2$.
:::

La forma $\omega^n$ è la forma di volume di Liouville di $T^*M$, e non è $0$ in nessun punto. Per $n = 2$ il teorema dà $\omega^2 = -2 \, dq^1 \wedge dq^2 \wedge dp_1 \wedge dp_2$. A2 ha dimostrato che ogni forma alternata non degenere ammette una base in cui assume la forma della prima formula dell'@eq:dfm-canonical. Il teorema di Darboux dice che lo stesso vale in una carta vicino a ogni punto di una varietà simplettica. È dimostrato in G16, *Geometria simplettica*.

## Campi vettoriali hamiltoniani

In ogni punto $p$, l'applicazione $v \mapsto i_v \omega$ da $T_pM$ a $T_p^*M$ è lineare e iniettiva, e i due spazi hanno la stessa dimensione. Quindi è un isomorfismo, e ogni covettore è $i_v \omega$ per un vettore $v$.

::: definition def:dfm-hamiltonian-field (Campo vettoriale hamiltoniano)
Sia $(M, \omega)$ una varietà simplettica e $H$ una funzione liscia su $M$. Il **campo vettoriale hamiltoniano** di $H$ è il campo vettoriale $X_H$ con
$$ i_{X_H} \omega = dH . $$ {#eq:dfm-hamiltonian}
:::

::: lean def:dfm-hamiltonian-field
:::

Il campo $X_H$ è liscio, poiché l'inverso dell'isomorfismo ha componenti lisce in una carta. In coordinate canoniche con $\omega = \sum_i dq^i \wedge dp_i$, la dimostrazione qui sopra mostra che $i_{X} \omega = dH$ significa
$$ X_H = \sum_{i=1}^n \Big( \frac{\partial H}{\partial p_i} \, \partial_{q^i} - \frac{\partial H}{\partial q^i} \, \partial_{p_i} \Big) , \qquad q^{i\prime} = \frac{\partial H}{\partial p_i} , \quad p_i' = -\frac{\partial H}{\partial q^i} . $$ {#eq:dfm-hamilton-equations}
Queste sono le equazioni di Hamilton. Per il pendolo, $X_H = p \, \partial_q - \sin q \, \partial_p$, il moto visto all'inizio. Su $S^2$ con la forma d'area, prendi l'altezza $H = z$. Allora $i_X \omega = dz$ per il campo di rotazione $X = -y \, \partial_x + x \, \partial_y$, per l'@eq:dfm-rotation-interior. Quindi il campo hamiltoniano dell'altezza è la rotazione attorno all'asse verticale, e le sue orbite sono i paralleli.

::: theorem thm:dfm-hamiltonian-flow (Flussi hamiltoniani) {lean="none: the statement uses the Lie derivative, which this library has not defined yet"}
Sia $(M, \omega)$ una varietà simplettica di dimensione $2n$, sia $H$ liscia e sia $\theta$ il flusso di $X_H$.

1. $X_H H = 0$, quindi $H$ è costante lungo ogni curva integrale.
2. $\mathcal{L}_{X_H} \omega = 0$, quindi $\theta_t^* \omega = \omega$ sul dominio di $\theta_t$.
3. $\mathcal{L}_{X_H} \omega^n = 0$, quindi il flusso conserva la forma di volume $\omega^n$.
:::

::: proof
Per 1, $X_H H = dH(X_H) = \omega(X_H, X_H) = 0$, poiché $\omega$ è alternata. Per il @thm:dfm-cartan e $d\omega = 0$,
$$ \mathcal{L}_{X_H} \omega = d(i_{X_H} \omega) + i_{X_H} d\omega = d(dH) = 0 , $$
e il @thm:tlie-invariance dà l'affermazione sul flusso. Per 3, la regola del prodotto della @sec:dfm-cartan dà $\mathcal{L}_{X_H} \omega^n = n \, \mathcal{L}_{X_H} \omega \wedge \omega^{n-1} = 0$.
:::

La parte 3 è il teorema di Liouville: il flusso di un sistema hamiltoniano conserva il volume di ogni regione di stati. Per il pendolo, $n = 1$ e $\omega^1$ è la forma d'area $dq \wedge dp$ del cilindro. Nelle coordinate di $\mathbb{R}^{2n}$, $X_H$ ha divergenza $\sum_i (\partial_{q^i} \partial_{p_i} H - \partial_{p_i} \partial_{q^i} H) = 0$, e la @prop:dfm-divergence-free dà di nuovo la parte 3. Il pacchetto verifica le parti 1 e 2 per $20$ funzioni polinomiali casuali $H$ su $\mathbb{R}^4$, dopo aver confermato $i_{X_H} \omega = dH$ dall'@eq:dfm-hamilton-equations.

Vale anche il viceversa. Sia $X$ un campo con $\mathcal{L}_X \omega = 0$. Per la formula di Cartan, $i_X \omega$ è chiusa. Se è esatta, $i_X \omega = dH$, allora $X = X_H$. Su $S^2$ ogni $1$-forma chiusa è esatta, come dimostra il Capitolo 10, quindi ogni campo il cui flusso conserva la forma d'area della sfera è hamiltoniano. Sul toro con $\omega = d\theta \wedge d\varphi$, il campo $\partial_\varphi$ conserva $\omega$. Ma $i_{\partial_\varphi} \omega = -d\theta$ non è esatta, per la @sec:dfm-closed-exact, quindi il campo non è hamiltoniano.

## Sistemi hamiltoniani {#sec:dfm-symplectic-link-n4 link=N4}

N4 ha scritto un [[hamiltonian-system|sistema hamiltoniano]] su un insieme aperto di $\mathbb{R}^{2m}$ come $\mathbf{x}' = J \nabla H$ (@def:lyap-hamiltonian), con $\mathbf{x} = (\mathbf{u}, \mathbf{v})$ e $\mathbf{u}' = \partial H / \partial \mathbf{v}$, $\mathbf{v}' = -\partial H / \partial \mathbf{u}$. Con $\mathbf{u} = q$ e $\mathbf{v} = p$, si riduce all'@eq:dfm-hamilton-equations. La matrice $J$ è la matrice di $\omega$ nella base $\partial_q$, $\partial_p$, a meno di segno, e il fatto di N4 che $H$ è costante lungo le soluzioni è la parte 1 del @thm:dfm-hamiltonian-flow. La versione con le forme funziona su qualsiasi varietà simplettica, come $S^2$ o $T^*S^1$, dove non esistono coordinate globali. C8, *Meccanica classica*, costruisce la meccanica in questo modo.

::: check chk:dfm-symplectic
1. Calcola $X_H$ per $H = \frac12 (q^2 + p^2)$ su $\mathbb{R}^2$ con $\omega = dq \wedge dp$, e descrivi il suo flusso.
2. Dimostra che $\omega = dx \wedge dy + dz \wedge dw$ su $\mathbb{R}^4$ è simplettica, e calcola $\omega \wedge \omega$.
3. Su $S^2$ con la forma d'area, quale campo è $X_H$ per $H = x$?
:::
