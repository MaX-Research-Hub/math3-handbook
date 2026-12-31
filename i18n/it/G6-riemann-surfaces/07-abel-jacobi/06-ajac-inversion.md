---
title: Inversione di Jacobi
source: content/G6-riemann-surfaces/07-abel-jacobi/06-ajac-inversion.md
source_hash: "b6492fb1"
translator: agent
reviewed_by: ""
---

Il teorema di Abel descrive il nucleo dell'applicazione $A$ sui divisori di grado $0$. L'immagine è tutta la jacobiana, e i divisori effettivi di grado $g$ bastano. Per prima cosa facciamo di questi divisori una varietà complessa.

## La potenza simmetrica

Sia $d \geq 1$. Il gruppo simmetrico $S_d$ agisce su $X^d$ permutando le coordinate. Un'orbita è la stessa cosa di un divisore effettivo $p_1 + \dots + p_d$ di grado $d$.

::: definition def:ajac-symmetric-power (Potenza simmetrica)
La **potenza simmetrica di ordine $d$** di una superficie $X$ è lo spazio $\operatorname{Sym}^d X = X^d / S_d$ con la topologia quoziente. I suoi punti sono i divisori effettivi di grado $d$ su $X$.
:::

::: lean def:ajac-symmetric-power
:::

In un punto con due coordinate uguali le coordinate di $X^d$ non danno carte. Per $X = \mathbb{C}$ e $d = 2$ la coppia non ordinata $\{z_1, z_2\}$ è nota quando sono noti $z_1 + z_2$ e $z_1 z_2$. Questa idea funziona in generale.

Sia $D = m_1 p_1 + \dots + m_r p_r$ con punti $p_i$ distinti e $m_i \geq 1$. Scegli dischi di carta disgiunti $U_i$ attorno a ogni $p_i$, con carte $z_i$. Sia $\mathcal{U}$ l'insieme dei divisori di $\operatorname{Sym}^d X$ che hanno esattamente $m_i$ punti in $U_i$ per ogni $i$. Se $x_1, \dots, x_{m_i}$ sono i punti in $U_i$ di un divisore $E$ di questo tipo, poni
$$ P_i(T) = \prod_{k=1}^{m_i} \big( T - z_i(x_k) \big) = T^{m_i} - s_{i1} T^{m_i - 1} + \dots + (-1)^{m_i} s_{i m_i} . $$ {#eq:ajac-symmetric-chart}
I numeri $s_{i1}, \dots, s_{i m_i}$ sono le funzioni simmetriche elementari delle coordinate. Considerando tutti gli $i$ insieme si ottengono $d$ numeri.

::: proposition prop:ajac-symmetric-power (La potenza simmetrica è una varietà) {lean="none: Mathlib has no manifold structure on the quotient of a manifold by a finite group with fixed points"}
1. $\operatorname{Sym}^d X$ è uno spazio di Hausdorff, compatto e connesso. Le applicazioni $E \mapsto (s_{ik})$ sugli insiemi $\mathcal{U}$ sono carte che lo rendono una varietà complessa di dimensione $d$. L'applicazione quoziente $X^d \to \operatorname{Sym}^d X$ è olomorfa.
2. L'applicazione $A_d \colon \operatorname{Sym}^d X \to \operatorname{Jac} X$, $A_d(p_1 + \dots + p_d) = A(p_1) + \dots + A(p_d)$, è olomorfa.
:::

::: proof
*Lo spazio.* Il quoziente $\operatorname{Sym}^d X$ è compatto e connesso, come $X^d$. Due orbite distinte sono insiemi finiti disgiunti nello spazio di Hausdorff $X^d$. Hanno intorni aperti disgiunti, e le intersezioni delle immagini di questi intorni per tutte le permutazioni sono disgiunte, aperte e invarianti. Quindi il quoziente è di Hausdorff.

*Le carte sono omeomorfismi.* L'insieme dei punti di $X^d$ con $m_i$ coordinate in $U_i$ è aperto, quindi $\mathcal{U}$ è aperto. È identificato con il prodotto degli spazi $U_i^{m_i}/S_{m_i}$. Consideriamo quindi un disco $U = \{ |z| < 1 \}$ e un numero $m$. L'applicazione $s \colon \mathbb{C}^m \to \mathbb{C}^m$ che manda $(z_1, \dots, z_m)$ nelle sue funzioni simmetriche elementari è continua. È suriettiva, poiché ogni polinomio monico è prodotto di fattori lineari, e le sue fibre sono le orbite di $S_m$. I coefficienti di un polinomio danno una maggiorazione per le sue radici, quindi la controimmagine di un insieme compatto è compatta. Quindi $s$ è un'applicazione chiusa e induce un omeomorfismo $\mathbb{C}^m/S_m \to \mathbb{C}^m$. L'insieme $U^m$ è aperto e invariante, quindi la sua immagine è aperta, e $s$ si restringe a un omeomorfismo da $U^m/S_m$ su questa immagine.

*I cambi sono olomorfi.* Sia $F$ una funzione olomorfa in un intorno di un punto $q \in U_i$, e sia $V \subset U_i$ un piccolo disco attorno a $q$ sulla cui chiusura $F$ è olomorfa. Per ogni divisore $E'$ vicino a un dato $E$, senza punti di $E$ sulla circonferenza $\partial V$, il teorema dei residui dà
$$ \sum_{x \in E', \, x \in V} F(x) = \frac{1}{2 \pi i} \int_{\partial V} F(z) \, \frac{P_i'(z)}{P_i(z)} \, dz , $$ {#eq:ajac-power-sum}
dove un punto compare tante volte quante dice la sua molteplicità, e $z = z_i$. I coefficienti di $P_i$ sono le coordinate $\pm s_{ik}$ di $E'$, e $P_i$ non ha zeri su $\partial V$. Quindi il secondo membro è una funzione olomorfa di queste coordinate. Sia ora $z'_j$ una carta di un secondo sistema su $U'_j$. Sia $E$ un divisore che appartiene a tutti e due i sistemi e prendi piccoli dischi $V$ attorno ai punti di $E$ in $U'_j$. La somma dell'@eq:ajac-power-sum su questi $V$, con $F = (z'_j)^n$, mostra che le somme di potenze delle coordinate $z'_j$ dei punti in $U'_j$ sono funzioni olomorfe delle coordinate vecchie vicino a $E$. Per le identità di Newton le funzioni simmetriche elementari sono polinomi nelle somme di potenze. Quindi il cambio di carte è olomorfo.

*Le due applicazioni.* Nelle carte l'applicazione quoziente è data dai polinomi $s_{ik}$. Per $A_d$, sia $H_i$ il vettore delle primitive di $\omega_1, \dots, \omega_g$ su $U_i$, con $A = H_i \bmod \Lambda$. Allora $A_d(E') = \sum_i \sum_{x \in E', \, x \in U_i} H_i(x) \bmod \Lambda$ vicino a $E$, e la somma è olomorfa per l'@eq:ajac-power-sum.
:::

La @fig:ajac-symmetric-square mostra il caso $d = 2$. Se i punti di $D$ sono distinti, tutti gli $m_i$ valgono $1$ e le coordinate della carta sono proprio i numeri $z_i(x_i)$.

::: figure fig:ajac-symmetric-square {fig=g6-ajac-symmetric-square width=0.9}
Il quadrato simmetrico. (a) Il prodotto di una curva con se stesso, disegnato come un quadrato con coordinate reali. Le coppie $(x_1, x_2)$ e $(x_2, x_1)$ occupano posizioni simmetriche rispetto alla diagonale, che è fissa. (b) L'immagine nelle coordinate $s_1 = x_1 + x_2$ e $s_2 = x_1 x_2$. La diagonale va sulla parabola $s_1^2 = 4 s_2$. L'immagine delle coppie reali termina lì. Oltre la parabola stanno le coppie di numeri complessi coniugati.
:::

## Il teorema

::: theorem thm:ajac-inversion (Teorema di inversione di Jacobi) {lean="none: the proof uses the symmetric power as a manifold and the theorem of Abel, which Mathlib does not have"}
Sia $X$ una superficie di Riemann compatta di genere $g \geq 1$. L'applicazione $A_g \colon \operatorname{Sym}^g X \to \operatorname{Jac} X$ è suriettiva. Quindi per ogni $x \in \operatorname{Jac} X$ esistono punti $p_1, \dots, p_g \in X$ tali che
$$ A(p_1) + \dots + A(p_g) = x . $$ {#eq:ajac-inversion}
:::

Questo è il **teorema di inversione di Jacobi**.

::: proof
*Passo 1. Punti generali.* Scegli punti $p_1, \dots, p_g$ tali che nessuna forma $\omega \in \Omega(X)$ non nulla si annulli in tutti questi punti. Sia $\Omega_k$ lo spazio di tutte le $\omega \in \Omega(X)$ che si annullano in $p_1, \dots, p_k$, con $\Omega_0 = \Omega(X)$. Se $\Omega_k \neq 0$, scegli in questo spazio una forma non nulla e un punto $p_{k+1}$ dove non vale $0$. I valori in $p_{k+1}$ in una carta danno un'applicazione lineare non nulla $\Omega_k \to \mathbb{C}$, quindi $\dim \Omega_{k+1} = \dim \Omega_k - 1$. Quindi $\Omega_g = 0$. I punti sono distinti, poiché la forma scelta per $p_{k+1}$ si annulla nei punti precedenti.

*Passo 2. Un insieme aperto nell'immagine.* Sia $D_0 = p_1 + \dots + p_g$. Vicino a $D_0$ le coordinate di $\operatorname{Sym}^g X$ sono $(z_1, \dots, z_g)$, con carte $z_i$ in $p_i$. Sia $\omega_j = h_{ij}(z_i) \, dz_i$ vicino a $p_i$. Per l'@eq:ajac-derivative la derivata della componente $j$ di $A_g$ rispetto a $z_i$ in $D_0$ è $h_{ij}(p_i)$. Un vettore $t$ con $\sum_j h_{ij}(p_i) \, t_j = 0$ per ogni $i$ dà una forma $\sum_j t_j \omega_j \in \Omega_g = 0$, quindi $t = 0$. Quindi la matrice è invertibile e, per il @thm:inverse-function, l'immagine di $A_g$ contiene un insieme aperto $W$ con $A_g(D_0) \in W$.

*Passo 3. Tutti i punti.* Sia $x \in \operatorname{Jac} X$ la classe di un $v \in \mathbb{C}^g$. Per un intero grande $N$ il punto $A_g(D_0) + (v/N \bmod \Lambda)$ appartiene a $W$. È quindi $A_g(D_1)$ per un divisore effettivo $D_1$ di grado $g$. Il divisore $E = N (D_1 - D_0) + g \, p_0$ ha grado $g$, e $A(E) = N \cdot (v/N \bmod \Lambda) = x$, poiché $A(p_0) = 0$. Per il @thm:rroc-riemann-roch, $l(E) \geq g + 1 - g = 1$. Una funzione non nulla $f \in L(E)$ dà il divisore effettivo $D = E + \operatorname{div} f$ di grado $g$. Per il @thm:ajac-abel, $A(\operatorname{div} f) = 0$, quindi $A_g(D) = A(E) = x$.
:::

::: proposition prop:ajac-classes (Classi di divisori e jacobiana) {lean="none: the proof uses the theorem of Abel and the Jacobi inversion theorem, which Mathlib does not have"}
Sia $X$ una superficie di Riemann compatta. L'applicazione $A$ induce un isomorfismo di gruppi $\operatorname{Cl}^0(X) \cong \operatorname{Jac} X$. Per $g \geq 1$ e un divisore effettivo $D$ di grado $g$, la fibra di $A_g$ che contiene $D$ è il sistema lineare $|D|$. Ha più di un punto esattamente quando qualche $\omega \in \Omega(X)$ non nullo si annulla su $D$, cioè $\operatorname{div} \omega \geq D$.
:::

::: proof
Per il @thm:ajac-abel, $A$ è ben definita e iniettiva su $\operatorname{Cl}^0(X)$. Per $g = 0$ tutti e due i gruppi sono banali. Per $g \geq 1$ e $x \in \operatorname{Jac} X$ prendi $D$ con $A_g(D) = x$. Allora $D - g \, p_0$ ha grado $0$ e immagine $x$. Due divisori effettivi di grado $g$ hanno la stessa immagine mediante $A_g$ esattamente quando sono linearmente equivalenti. Se $l(D) = 1$, allora $|D| = \{D\}$. Se $l(D) \geq 2$, allora $|D|$ ha più di un punto, poiché due funzioni con lo stesso divisore differiscono per un fattore costante. Per il @thm:rroc-riemann-roch, $l(D) = 1 + l(K - D)$, e $l(K - D)$ è la dimensione dello spazio degli $\omega \in \Omega(X)$ con $\operatorname{div} \omega \geq D$, insieme a $0$.
:::

L'applicazione $A_g$ può non essere iniettiva. Per $g = 2$ i divisori canonici effettivi formano il sistema $|K|$, una copia di $\mathbb{P}^1$ in $\operatorname{Sym}^2 X$, poiché $l(K) = 2$. L'applicazione $A_2$ manda tutto $|K|$ in un solo punto. Su $y^2 = x^5 - 1$ questa copia è formata dalle coppie $p + \sigma(p)$.

## Genere 1

::: theorem thm:ajac-genus-one (Le superfici di genere 1 sono tori) {lean="none: the proof uses the theorem of Abel and the Jacobi inversion theorem, which Mathlib does not have"}
Sia $X$ una superficie di Riemann compatta di genere $1$, con un $\omega \in \Omega(X)$ non nullo e il suo reticolo $\Lambda$ dei periodi. L'applicazione di Abel-Jacobi $A \colon X \to \mathbb{C}/\Lambda$ è biolomorfa.
:::

::: proof
$A$ è olomorfa e iniettiva per il @thm:ajac-embedding. Non è costante, quindi è suriettiva per la @prop:rsurf-onto. La sua derivata non è mai $0$, quindi l'applicazione inversa è olomorfa.
:::

Per l'@eq:ajac-change i numeri $\tau$ di tutte le basi canoniche di $X$ formano un'orbita di $\operatorname{SL}_2(\mathbb{Z})$. Un'applicazione biolomorfa manda basi canoniche in basi canoniche, quindi questa orbita è la stessa per superfici biolomorfe. Poiché $X \cong \mathbb{C}/(\mathbb{Z} + \tau\mathbb{Z})$, due superfici di genere $1$ sono biolomorfe esattamente quando hanno la stessa orbita. Il teorema dà anche un reticolo per ogni cubica.

::: example ex:ajac-cubic (Il reticolo di una cubica)
Siano $a, b \in \mathbb{C}$ tali che $4x^3 - ax - b$ abbia radici distinte, sia $X$ la superficie compatta $y^2 = 4x^3 - ax - b$ e poni $\omega = dx/y$ e $p_0 = \infty$. Sia $\Lambda$ il reticolo dei periodi di $\omega$ e sia $z$ la coordinata di $\mathbb{C}/\Lambda$. Per il @thm:ajac-genus-one, $x$ e $y$ sono funzioni di $z$ su $\mathbb{C}/\Lambda$, e $A^* dz = \omega$ dà $x'(z) = y$. Quindi $x'^2 = 4x^3 - ax - b$. La funzione $x$ ha un solo polo, di ordine $2$, in $z = 0$. È pari, poiché $\sigma(x, y) = (x, -y)$ soddisfa $\sigma^* \omega = - \omega$ e fissa $\infty$. Sostituisci $x = c z^{-2} + k + O(z^2)$ con $c \neq 0$ nell'equazione. I termini in $z^{-6}$ danno $4c^2 = 4c^3$, quindi $c = 1$. I termini in $z^{-4}$ danno $0 = 12 k$. Quindi $x - \wp$ non ha poli e vale $0$ in $z = 0$. È $0$, e $x = \wp(z)$, $y = \wp'(z)$, $a = g_2(\Lambda)$ e $b = g_3(\Lambda)$ per il @thm:ell-differential-equation. L'inversa della parametrizzazione è l'integrale ellittico $z = \int_\infty^{(x, y)} dx/y$, a meno dei periodi.
:::

::: check chk:ajac-inversion
1. Quale divisore di $\operatorname{Sym}^3 \mathbb{C}$ ha coordinate $s_1 = 3$, $s_2 = 3$, $s_3 = 1$? L'applicazione quoziente $\mathbb{C}^3 \to \operatorname{Sym}^3 \mathbb{C}$ è iniettiva vicino a un punto sopra questo divisore?
2. Nel Passo 3 della dimostrazione del @thm:ajac-inversion, perché non si prende $D = E$?
3. Su $y^2 = x^5 - 1$ con $p_0 = \infty$, trova tutti i divisori effettivi $D$ di grado $2$ con $A_2(D) = 0$.
:::
