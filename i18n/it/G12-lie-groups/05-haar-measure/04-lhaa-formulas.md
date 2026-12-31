---
title: Formule in coordinate
source: content/G12-lie-groups/05-haar-measure/04-lhaa-formulas.md
source_hash: "a244cacf"
translator: agent
reviewed_by: ""
---

Sia $\Phi \colon V \to G$ un diffeomorfismo da un insieme aperto $V \subseteq \mathbb{R}^n$ su un insieme aperto di $G$. La [velocità a sinistra]{.idx} della $i$-esima curva coordinata è $\Phi^{-1}\partial_i\Phi = d(L_{\Phi^{-1}})\partial_i\Phi \in \mathfrak{g}$. Per un gruppo di matrici è un prodotto di matrici. Sia $\omega$ una $n$-forma invariante a sinistra il cui valore su una base fissata di $\mathfrak{g}$ è $1$. Allora $\omega(\partial_1\Phi, \dots, \partial_n\Phi) = \det(\Phi^{-1}\partial_1\Phi, \dots, \Phi^{-1}\partial_n\Phi)$ in questa base. Quindi per il @lem:lhaa-density
$$ \int_{\Phi(V)} f \, d|\omega| = \int_V f(\Phi(t)) \, \big| \det(\Phi^{-1}\partial_1\Phi, \dots, \Phi^{-1}\partial_n\Phi) \big| \, dt . $$ {#eq:lhaa-velocities}
A volte non serve nessun calcolo.

::: example ex:lhaa-three-groups (Tre gruppi senza un calcolo)
**Matrici invertibili.** Su $GL(n, \mathbb{R})$ la misura $|\det x|^{-n} \, dx$ è una misura di Haar sia a sinistra che a destra (@prop:rmk-haar-examples). Il gruppo è aperto in $\mathbb{R}^{n^2}$, e l'applicazione $x \mapsto gx$ agisce su ognuna delle $n$ colonne come $g$. Quindi il suo determinante è $(\det g)^n$, e le righe danno lo stesso per $x \mapsto xg$.

**Il gruppo di Heisenberg.** Per l'@eq:gliea-heisenberg le traslazioni a sinistra e a destra di $\mathrm{Heis} = \mathbb{R}^3$ sono applicazioni affini, le cui parti lineari sono triangolari con tutti uno sulla diagonale. Quindi $dx \, dy \, dz$ è una misura di Haar sia a sinistra che a destra.

**Il gruppo $SU(2)$.** Come quaternioni unitari è $S^3$. La Sezione 5.1 ha mostrato che la misura di superficie $\sigma$ è invariante. Quindi $\mu_{SU(2)} = \sigma/(2\pi^2)$ per l'unicità.
:::

::: example ex:lhaa-euler (Angoli di Eulero)
Scrivi le rotazioni come $\Phi(\alpha, \beta, \gamma) = R_z(\alpha)R_y(\beta)R_z(\gamma)$ con $0 < \alpha, \gamma < 2\pi$ e $0 < \beta < \pi$, dove $R_y$ e $R_z$ sono rotazioni attorno a $\mathbf{e}_2$ e $\mathbf{e}_3$. Identifichiamo $\mathfrak{so}(3)$ con $\mathbb{R}^3$. Per il @lem:gexp-left-velocity le tre velocità a sinistra sono $R_z(\gamma)^{-1}R_y(\beta)^{-1}\mathbf{e}_3$, $R_z(\gamma)^{-1}\mathbf{e}_2$ e $\mathbf{e}_3$. Moltiplica tutte e tre per $R_z(\gamma)$: questo non cambia il determinante. Ora $R_y(\beta)^{-1}\mathbf{e}_3 = (-\sin\beta, 0, \cos\beta)$, quindi il valore assoluto del determinante è $\sin\beta$.

L'applicazione $\Phi$ è iniettiva qui. La sua immagine esclude solo i prodotti con $\beta \in \{0, \pi\}$ oppure $\alpha = 0$ oppure $\gamma = 0$, che sono immagini di superfici e curve e hanno misura nulla. L'integrale di $\sin\beta$ è $2\pi \cdot 2 \cdot 2\pi = 8\pi^2$. Quindi
$$ d\mu_{SO(3)} = \frac{\sin\beta}{8\pi^2} \, d\alpha \, d\beta \, d\gamma . $$ {#eq:lhaa-euler}
Quindi $\alpha$, $\gamma$ e $\cos\beta$ sono uniformi, ma $\beta$ no (@fig:lhaa-euler).
:::

::: figure fig:lhaa-euler {fig=g12-lhaa-euler width=1.0}
Misura di Haar di $SO(3)$ in angoli di Eulero. (a) La densità $\frac12\sin\beta$ dell'angolo $\beta$. Le sei fasce hanno la stessa probabilità, e sono larghe vicino a $0$ e $\pi$. (b) Il punto $R_z(\alpha)R_y(\beta)\mathbf{e}_3$ sulla sfera ha angolo $\beta$ rispetto a $\mathbf{e}_3$. I cinque valori di $\beta$ tra le fasce tagliano la sfera in sei zone della stessa altezza, quindi $\cos\beta$ è uniforme.
:::

## Coordinate di prima specie

Scegli una base di $\mathfrak{g}$, sia $dX$ la misura di Lebesgue nelle sue coordinate, e sia $\omega$ la $n$-forma invariante a sinistra con valore $1$ su questa base.

::: proposition prop:lhaa-exp-density (Misura di Haar nelle coordinate di prima specie) {lean="none: the statement uses the exponential map of a Lie group, which Mathlib does not have"}
Sia $V \subseteq \mathfrak{g}$ un insieme aperto su cui $\exp$ è iniettiva, tale che nessun autovalore di $\operatorname{ad} X$ per $X \in V$ sia $2\pi ik$ con $k \ne 0$ intero. Allora $\exp$ è un diffeomorfismo da $V$ su un insieme aperto e per ogni funzione di Borel $f \ge 0$
$$ \int_{\exp V} f \, d|\omega| = \int_V f(\exp X) \, j(X) \, dX , \qquad j(X) = \Big| \det\frac{1 - e^{-\operatorname{ad} X}}{\operatorname{ad} X} \Big| = \prod_\lambda \Big| \frac{1 - e^{-\lambda}}{\lambda} \Big| . $$ {#eq:lhaa-exp-density}
Il prodotto è sugli autovalori $\lambda$ di $\operatorname{ad} X$ su $\mathfrak{g} \otimes \mathbb{C}$ con le loro molteplicità, e un fattore con $\lambda = 0$ vale $1$. Per la misura di Haar a destra con la stessa densità in $e$ la densità è $j(-X)$. Se $G$ è connesso e unimodulare, allora
$$ j(X) = j(-X) = \prod_\lambda \Big| \frac{\sinh(\lambda/2)}{\lambda/2} \Big| . $$ {#eq:lhaa-exp-sinh}
:::

::: proof
Per il @cor:gexp-regular $\exp$ è un diffeomorfismo locale in ogni punto di $V$, ed è iniettiva. Quindi è un diffeomorfismo su un insieme aperto. Per il @thm:gexp-derivative le velocità a sinistra delle curve coordinate sono le colonne della matrice di $\beta(\operatorname{ad} X)$. Qui $\beta$ non è un angolo ma la funzione $\beta(z) = (1 - e^{-z})/z$ del Capitolo 2. Ora l'@eq:lhaa-velocities dà l'integrale con $j(X) = |\det\beta(\operatorname{ad} X)|$. Su $\mathbb{C}$ possiamo scrivere $\operatorname{ad} X$ come una matrice triangolare. Allora $\beta(\operatorname{ad} X)$ è triangolare con i numeri $\beta(\lambda)$ sulla diagonale.

Per la parte 2 della @prop:lhaa-modular la misura di Haar a destra ha densità $\Delta_G(\exp X)^{-1}j(X)$. Questa densità è $|\det e^{\operatorname{ad} X}| \, j(X)$, e $e^z\beta(z) = \beta(-z)$, quindi è $j(-X)$. Per un gruppo connesso unimodulare la somma dei $\lambda$ è $\operatorname{tr}\operatorname{ad} X = 0$, perché $1 = \det\operatorname{Ad}(\exp tX) = e^{t\operatorname{tr}\operatorname{ad} X}$ per ogni $t$. Quindi possiamo moltiplicare il prodotto per $\prod_\lambda e^{\lambda/2} = 1$.
:::

L'immagine $\exp V$ può escludere un insieme di misura positiva, come in $SL(2, \mathbb{R})$. Se $\mathfrak{g}$ è nilpotente, tutti i $\lambda$ sono $0$ e $j = 1$. Questo è coerente con il gruppo di Heisenberg.

::: example ex:lhaa-so3-exp (La palla dei vettori di rotazione)
Un vettore $X = \theta\mathbf{n} \in \mathbb{R}^3 = \mathfrak{so}(3)$ determina la rotazione $\exp X = R(\mathbf{n}, \theta)$. Sia $V$ la palla $\theta < \pi$. L'applicazione $\exp$ è iniettiva e $\operatorname{ad} X$ è l'applicazione $\mathbf{y} \mapsto X \times \mathbf{y}$ con autovalori $0$ e $\pm i\theta$. Quindi
$$ j(X) = \Big( \frac{\sin(\theta/2)}{\theta/2} \Big)^2 . $$ {#eq:lhaa-so3-density}
Questa funzione cala da $1$ al centro fino a $4/\pi^2 \approx 0.405$ sul bordo (@fig:lhaa-exp). L'immagine è tutto $SO(3)$ tranne le rotazioni di $180^\circ$. Queste formano l'immagine di una sfera, quindi hanno misura nulla. La massa totale è
$$ \int_0^\pi 4\pi\theta^2 \, \frac{4\sin^2(\theta/2)}{\theta^2} \, d\theta = 8\pi\int_0^\pi (1 - \cos\theta) \, d\theta = 8\pi^2 . $$
Quindi l'angolo ha densità $8\pi(1 - \cos\theta)/(8\pi^2) = (1 - \cos\theta)/\pi$, come nell'@eq:lhaa-angle.
:::

::: figure fig:lhaa-exp {fig=g12-lhaa-exp width=1.0}
Misura di Haar di $SO(3)$ nella palla dei vettori di rotazione. (a) Una sezione per il centro della palla di raggio $\pi$. Le fasce più scure hanno densità maggiore. (b) La densità come funzione dell'angolo $\theta$, con valore $4/\pi^2$ in $\theta = \pi$.
:::

::: check chk:lhaa-formulas
1. Un programma sceglie i tre angoli di Eulero uniformemente. Quali rotazioni vengono troppo spesso?
2. Nel gruppo delle applicazioni $ax + b$ sia $X = xv_1 + yv_2$. Gli autovalori di $\operatorname{ad} X$ sono $0$ e $x$. Trova $j(X)$ e la densità della misura di Haar a destra.
3. Perché l'@eq:lhaa-exp-density non vale per $SO(3)$ e la palla $\theta < 2\pi$?
:::
