---
title: La funzione theta di Riemann
source: content/G6-riemann-surfaces/07-abel-jacobi/07-ajac-theta.md
source_hash: "15818c59"
translator: agent
reviewed_by: ""
---

Una funzione olomorfa su un toro $\mathbb{C}^g/\Lambda$ è costante. Questa sezione costruisce a partire dalla matrice dei periodi una funzione su $\mathbb{C}^g$ che per traslazioni di $\Lambda$ cambia solo per fattori semplici.

## La serie

::: definition def:ajac-theta (Funzione theta di Riemann)
Sia $Z$ una matrice simmetrica complessa $g \times g$ con parte immaginaria definita positiva. La **funzione theta di Riemann** di $Z$ è
$$ \theta(z, Z) = \sum_{n \in \mathbb{Z}^g} \exp\big( \pi i \, n^{\mathsf T} Z n + 2 \pi i \, n^{\mathsf T} z \big) \qquad (z \in \mathbb{C}^g) . $$ {#eq:ajac-theta}
:::

::: lean def:ajac-theta
:::

Per la @prop:ajac-symmetric e la @prop:ajac-positive va bene ogni matrice dei periodi di una superficie di genere $g \geq 1$. Per $g = 1$, con $Z = (\tau)$ e $z = 0$ ottieni $\theta(0, \tau) = \sum_n e^{\pi i n^2 \tau}$. La funzione theta di N5 (@def:gz-theta) ha un argomento reale $t > 0$ ed è il valore sull'asse immaginario: $\sum_n e^{- \pi n^2 t} = \theta(0, it)$. Quindi il $t$ di N5 corrisponde qui a $-i\tau$.

::: proposition prop:ajac-theta-converges (Convergenza) {lean="none: this library has only the case of genus 1"}
La serie @eq:ajac-theta converge assolutamente e uniformemente su ogni sottoinsieme compatto di $\mathbb{C}^g$. Quindi $\theta(z, Z)$ è una funzione olomorfa di $z \in \mathbb{C}^g$.
:::

::: proof
Sia $\lambda > 0$ il più piccolo autovalore di $\operatorname{Im} Z$, e sia $|\operatorname{Im} z_i| \leq \eta$ per ogni $i$. Il valore assoluto di un termine è $\exp( - \pi \, n^{\mathsf T} (\operatorname{Im} Z) \, n - 2 \pi \, n^{\mathsf T} \operatorname{Im} z )$. È al più $\prod_{i=1}^g t(|n_i|)$ con $t(m) = e^{- \pi \lambda m^2 + 2 \pi \eta m}$, poiché $n^{\mathsf T} (\operatorname{Im} Z) \, n \geq \lambda \sum_i n_i^2$. Il rapporto $t(m + 1)/t(m) = e^{- \pi \lambda (2m + 1) + 2 \pi \eta}$ tende a $0$, quindi $\sum_m t(m)$ converge. La somma dei prodotti su $n \in \mathbb{Z}^g$ è $\big( \sum_{m \in \mathbb{Z}} t(|m|) \big)^g < \infty$. Questa maggiorazione non dipende da $z$, e il limite uniforme di funzioni olomorfe è olomorfo in ogni variabile e continuo.
:::

La dimostrazione dà anche una stima dell'errore di una somma finita. I termini con qualche $|n_i| > N$ hanno una somma di valore assoluto al più
$$ 2 g \, T \Big( 1 + 2 \sum_{m=1}^N t(m) + 2T \Big)^{g-1} , \qquad T = \frac{t(N+1)}{1 - r} , \quad r = \frac{t(N+2)}{t(N+1)} , $$ {#eq:ajac-theta-tail}
se $r < 1$. Infatti i rapporti $t(m+1)/t(m)$ decrescono, quindi $\sum_{m > N} t(m) \leq T$. Ci sono $g$ scelte per un indice $i$ con $|n_i| > N$, e il fattore $2$ conta i due segni di $n_i$.

::: algorithm alg:ajac-theta (Serie theta troncata) {lean="none: the error bound for the truncated sum needs a Gaussian tail bound in terms of the least eigenvalue of the imaginary part of the period matrix, which Mathlib does not have"}
In ingresso: $Z$ e $z$ come nell'@eq:ajac-theta, un numero $\lambda > 0$ non maggiore del più piccolo autovalore di $\operatorname{Im} Z$, e $N \geq 0$.

In uscita: la somma su $|n_i| \leq N$, e una stima della distanza da $\theta(z, Z)$, oppure $\infty$ se $N$ è troppo piccolo perché la stima sia valida.

1. Poni $S = 0$. Per ogni $n \in \{-N, \dots, N\}^g$ aggiungi a $S$ il numero $\exp(\pi i \, n^{\mathsf T} Z n + 2 \pi i \, n^{\mathsf T} z)$.
2. Poni $\eta = \max_i |\operatorname{Im} z_i|$ e calcola $r$ dall'@eq:ajac-theta-tail.
3. Se $r \geq 1$, restituisci $S$ e $\infty$. Altrimenti restituisci $S$ e il numero @eq:ajac-theta-tail.
:::

Per $Z = i$, $z = 0$ e $N = 3$ la funzione `Theta` del pacchetto `periodmatrix` dà $\theta(0, i) = 1 + 2 e^{-\pi} + 2 e^{-4\pi} + 2 e^{-9\pi} + \cdots = 1.0864348112\ldots$ con una stima inferiore a $10^{-21}$ per i termini tralasciati. Il valore esatto è $\pi^{1/4}/\Gamma(3/4)$. Non lo dimostriamo, ma il test del pacchetto confronta i due numeri.

## Il comportamento rispetto al reticolo

::: proposition prop:ajac-theta-periodicity (Quasi-periodicità)
Per $m \in \mathbb{Z}^g$ e $z \in \mathbb{C}^g$, $\theta(-z, Z) = \theta(z, Z)$, $\theta(z + m, Z) = \theta(z, Z)$ e
$$ \theta(z + Zm, Z) = \exp\big( - \pi i \, m^{\mathsf T} Z m - 2 \pi i \, m^{\mathsf T} z \big) \, \theta(z, Z) . $$ {#eq:ajac-quasi-periodicity}
La funzione $\theta(\cdot, Z)$ non è identicamente $0$.
:::

::: proof
Sostituisci $n$ con $-n$ per la prima formula. La seconda vale poiché $e^{2 \pi i \, n^{\mathsf T} m} = 1$. Per la terza, la simmetria di $Z$ dà $n^{\mathsf T} Z n + 2 n^{\mathsf T} (z + Zm) = (n + m)^{\mathsf T} Z (n + m) + 2 (n + m)^{\mathsf T} z - m^{\mathsf T} Z m - 2 m^{\mathsf T} z$. Moltiplica per $\pi i$, prendi l'esponenziale e somma su $n + m$ al posto di $n$. Per l'ultimo enunciato, integra l'@eq:ajac-theta termine per termine su $z \in [0, 1]^g$. Resta solo il termine $n = 0$, e l'integrale è $1$.
:::

::: lean prop:ajac-theta-periodicity
:::

Il fattore nell'@eq:ajac-quasi-periodicity non è mai $0$. Quindi l'insieme degli zeri di $\theta(\cdot, Z)$ è invariante per $\Lambda = \mathbb{Z}^g + Z\mathbb{Z}^g$, ed è ben definito in $\mathbb{C}^g/\Lambda$.

## Genere 1

::: proposition prop:ajac-theta-zero (Lo zero in genere 1) {lean="none: the proof needs the argument principle on a period parallelogram, which Mathlib does not have"}
Sia $\operatorname{Im} \tau > 0$. Gli zeri di $\theta(z, \tau)$ sono i punti di $\frac{1}{2}(1 + \tau) + \mathbb{Z} + \tau\mathbb{Z}$, e sono semplici.
:::

::: proof
*Uno zero.* In $z = \frac{1}{2}(1 + \tau)$ il termine con indice $n$ è $\exp(\pi i n^2 \tau + \pi i n (1 + \tau)) = (-1)^n e^{\pi i \tau n(n + 1)}$. L'indice $-1-n$ dà lo stesso numero con segno opposto. Quindi la somma è $0$.

*Il numero degli zeri.* Sia $P$ un parallelogramma con vertici $c$, $c + 1$, $c + 1 + \tau$, $c + \tau$ e nessuno zero sul suo bordo. Un $c$ di questo tipo esiste, poiché $\theta$ non è identicamente $0$ e ha solo un numero finito di zeri in un insieme limitato. Sia $\Theta(z) = \theta'(z, \tau)/\theta(z, \tau)$, dove l'apice indica la derivata rispetto a $z$. Per la @prop:ajac-theta-periodicity, $\Theta(z + 1) = \Theta(z)$ e $\Theta(z + \tau) = \Theta(z) - 2 \pi i$. Nell'integrale $\int_{\partial P} \Theta \, dz$ i due lati nella direzione $\tau$ si cancellano, e gli altri due danno $\int_c^{c+1} (\Theta(z) - \Theta(z + \tau)) \, dz = 2 \pi i$. Per il principio dell'argomento (@thm:argp-argument-principle) $\theta$ ha esattamente uno zero in $P$, ed è semplice. Ogni classe modulo $\mathbb{Z} + \tau\mathbb{Z}$ contiene un punto nel parallelogramma semiaperto, quindi tutti gli zeri formano una sola classe.
:::

La @fig:ajac-theta mostra lo zero per $\tau = i$. Ora la funzione $z \mapsto \theta(z - a - \frac{1}{2}(1 + \tau), \tau)$ ha i suoi zeri in $a + \Lambda$. Siano $a_1, \dots, a_n$ e $b_1, \dots, b_n$ numeri complessi con $\sum_k a_k = \sum_k b_k$. Allora
$$ f(z) = \prod_{k=1}^n \frac{\theta(z - a_k - \frac{1}{2}(1 + \tau), \tau)}{\theta(z - b_k - \frac{1}{2}(1 + \tau), \tau)} $$ {#eq:ajac-theta-quotient}
non cambia per $z \mapsto z + 1$, e per $z \mapsto z + \tau$ si moltiplica per il fattore $\exp(2 \pi i \sum_k (a_k - b_k)) = 1$. Quindi $f$ è una funzione ellittica con divisore $\sum_k ([a_k] - [b_k])$, purché i punti $[a_k]$ siano diversi dai punti $[b_k]$. Questa è la funzione del teorema di Abel in genere $1$. Se una somma $\sum_k (a_k - b_k)$ è un elemento non nullo di $\Lambda$, cambia prima $a_1$ di questo elemento.

::: figure fig:ajac-theta {fig=g6-ajac-theta width=0.72}
La funzione $|\theta(z, i)|$ su due rette orizzontali. Sulla retta $z = s$ (tratteggiata) non ha zeri. Sulla retta $z = s + \frac{i}{2}$ (linea continua) ha uno zero in $s = \frac{1}{2}$, il punto $\frac{1}{2}(1 + i)$, e uno in ogni traslazione di questo punto di un numero intero.
:::

## Il teorema di Riemann sugli zeri

Sia $X$ di genere $g \geq 1$, con una base canonica di omologia con la base normalizzata $\omega_1, \dots, \omega_g$, la matrice dei periodi $Z$ e il punto base $p_0$. Per $e \in \mathbb{C}^g$ considera $\theta(A(p) - e, Z)$ come funzione di $p \in X$. Ha molti valori, poiché $A(p)$ è definito a meno di $\Lambda$. I suoi zeri e le loro molteplicità sono ben definiti per l'@eq:ajac-quasi-periodicity. Enunciamo il seguente risultato di Riemann senza dimostrazione [@riemann1857; @mumford1983].

*Teorema di annullamento di Riemann.* Esiste un $\kappa \in \mathbb{C}^g$, che dipende dalla base di omologia e da $p_0$, con questa proprietà. Per ogni $e \in \mathbb{C}^g$ oppure $\theta(A(p) - e, Z) = 0$ per ogni $p \in X$, oppure $\theta(A(p) - e, Z)$ ha esattamente $g$ zeri $p_1, \dots, p_g$, contati con molteplicità, e
$$ A(p_1) + \dots + A(p_g) = e + \kappa \bmod \Lambda . $$ {#eq:ajac-riemann-vanishing}

Quindi gli zeri di una funzione risolvono il problema dell'inversione @eq:ajac-inversion per $x = e + \kappa$, tranne per i valori $e$ del primo tipo. In genere $1$ questo segue dalla @prop:ajac-theta-zero. Lì $X = \mathbb{C}/\Lambda$ e $A(p) = p - p_0$, il primo caso non si verifica, e l'unico zero ha $A(p) = e + \frac{1}{2}(1 + \tau)$, quindi $\kappa = \frac{1}{2}(1 + \tau)$. L'@exr:ajac-riemann-zeros ricava il numero degli zeri e l'@eq:ajac-riemann-vanishing per una superficie tagliata lungo curve lisce, purché nessuno zero stia su queste curve.

::: check chk:ajac-theta
1. Calcola il fattore per cui $\theta(z, \tau)$ cambia quando $z$ viene sostituito con $z + 1 + 2\tau$.
2. Perché la serie @eq:ajac-theta diverge in $z = 0$ per $g = 1$ e $\tau$ reale?
3. Sia $\tau = i$. Trova $e$ tale che $\theta(z - e, i)$ sia $0$ in $z = 0$, e scrivi una funzione su $\mathbb{C}/(\mathbb{Z} + i\mathbb{Z})$ con divisore $2[\frac{1}{2}] - 2[0]$ come quoziente di funzioni theta.
:::
