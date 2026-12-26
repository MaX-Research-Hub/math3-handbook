---
title: Il reticolo dei pesi
source: content/A9-lie-algebras/11-highest-weight-modules/02-hwm-weights.md
source_hash: "07f2cb94"
translator: agent
reviewed_by: ""
---

I pesi di tutti i moduli di dimensione finita appartengono a un unico reticolo in $H^*$.

## Pesi a valori interi

Per $\lambda \in H^*$ e $\alpha \in \Phi$ scriviamo $\langle\lambda, \alpha\rangle = \lambda(h_\alpha)$. Quando $\lambda$ è una radice, questo è l'intero $\langle\lambda, \alpha\rangle$ del Capitolo 7, per l'@eq:rtsp-cartan-integer. Dunque, per linearità, si tratta dell'accoppiamento del Capitolo 7 sullo spazio reale $E$ generato dalle radici. La riflessione $s_\alpha(\lambda) = \lambda - \langle\lambda, \alpha\rangle\alpha$ si estende a $H^*$, così come l'azione di $W$.

::: definition def:hwm-weight-lattice (Reticolo dei pesi)
Il **reticolo dei pesi** di $\Phi$ è $\Lambda = \{\lambda \in H^* : \langle\lambda, \alpha\rangle \in \mathbb{Z} \text{ per ogni } \alpha \in \Phi\}$.
:::

::: lean def:hwm-weight-lattice
:::

Il reticolo $\Lambda$ è un sottogruppo di $H^*$. Contiene il [[root-lattice|reticolo delle radici]] $Q$ (per il @thm:rtsp-euclidean).

Le coradici $h_{\alpha_1}, \dots, h_{\alpha_\ell}$ delle radici semplici formano una base di $H$. L'isomorfismo $H \cong H^*$ dato dalla forma di Killing manda $h_{\alpha_i}$ in $2\alpha_i/(\alpha_i, \alpha_i)$, e $\Delta$ è una base di $H^*$. Esiste quindi la base duale.

::: definition def:hwm-fundamental-weight (Pesi fondamentali)
I **pesi fondamentali** $\omega_1, \dots, \omega_\ell \in H^*$ sono gli elementi tali che $\langle\omega_i, \alpha_j\rangle = \delta_{ij}$ per $1 \leq i, j \leq \ell$.
:::

::: lean def:hwm-fundamental-weight
:::

::: proposition prop:hwm-lattice-basis (Una base del reticolo dei pesi) {lean="none: needs the existence of the fundamental weights, which Mathlib does not give"}
Un elemento $\lambda \in H^*$ appartiene a $\Lambda$ se e solo se $\langle\lambda, \alpha_i\rangle \in \mathbb{Z}$ per ogni $i$. Dunque $\Lambda$ è un gruppo abeliano libero con base $\omega_1, \dots, \omega_\ell$. È contenuto in $E$, e $W$ lo manda su sé stesso.
:::

::: proof
Sia $\Lambda'$ l'insieme dei $\lambda$ tali che $\langle\lambda, \alpha_i\rangle \in \mathbb{Z}$ per ogni $i$. Per ogni $\lambda \in H^*$ si ha $\lambda = \sum_i \langle\lambda, \alpha_i\rangle\omega_i$, quindi gli $\omega_i$ sono una base del gruppo $\Lambda'$. In particolare $\alpha_i = \sum_j \langle\alpha_i, \alpha_j\rangle\omega_j$. La matrice di questi interi è invertibile, poiché anche $\Delta$ è una base di $H^*$. Dunque ogni $\omega_i$ è una combinazione di $\Delta$ a coefficienti razionali, e $\Lambda' \subseteq E$.

Se $\lambda \in \Lambda'$, allora $s_i\lambda = \lambda - \langle\lambda, \alpha_i\rangle\alpha_i$ appartiene a $\Lambda'$, perché $\alpha_i \in \Lambda'$. Perciò $w\Lambda' = \Lambda'$ per ogni $w \in W$ (@thm:wgrp-generated). Sia $\beta$ una radice positiva. Per la @prop:rsys-add-simple, $\beta = w\alpha_i$ per un certo $w \in W$ e un certo $i$. Per la @prop:wgrp-finite, $\langle\lambda, \beta\rangle = \langle w^{-1}\lambda, \alpha_i\rangle \in \mathbb{Z}$. Poiché $\langle\lambda, -\beta\rangle = -\langle\lambda, \beta\rangle$, questo dà $\Lambda' = \Lambda$.
:::

Dunque un punto di $\Lambda$ è un elenco di $\ell$ interi $p_i = \langle\lambda, \alpha_i\rangle$. Scriviamo spesso $(p_1, \dots, p_\ell)$ per $p_1\omega_1 + \dots + p_\ell\omega_\ell$. In $\mathfrak{sl}_n$ si ha $\langle\varepsilon_k, \alpha_i\rangle = \delta_{ki} - \delta_{k,i+1}$, quindi $\omega_k = \varepsilon_1 + \dots + \varepsilon_k$ per $1 \leq k \leq n - 1$.

::: proposition prop:hwm-index (L'indice del reticolo delle radici) {lean="none: the index of the root lattice in the weight lattice is a determinant; Mathlib does not state it"}
Sia $A = (\langle\alpha_i, \alpha_j\rangle)$. Allora $\Lambda/Q$ è un gruppo finito di ordine $\det A$.
:::

::: proof
Le righe di $A$ sono le coordinate degli $\alpha_i$ nella base $(\omega_j)$. Per il @thm:fab-smith esistono basi di $\Lambda$ e di $Q$ nelle quali la matrice è $\operatorname{diag}(d_1, \dots, d_\ell)$ con interi $d_i \geq 0$, e $\det A = \pm d_1 \cdots d_\ell$. Poiché $\det A \neq 0$, il quoziente $\Lambda/Q$ è la somma diretta dei gruppi $\mathbb{Z}/d_i$, di ordine $\lvert\det A\rvert$. La matrice $A$ è la matrice di Gramma $((\alpha_i, \alpha_j))$ moltiplicata per la matrice diagonale con elementi $2/(\alpha_j, \alpha_j) > 0$. La matrice di Gramma di una base ha determinante positivo, quindi $\det A > 0$.
:::

::: example ex:hwm-lattice-rank-two (Rango due)
Per $A_2$ le righe di $A$ sono $(2, -1)$ e $(-1, 2)$, quindi l'indice è $3$. Qui $\omega_1 = \tfrac13(2\alpha_1 + \alpha_2)$ e $\omega_2 = \tfrac13(\alpha_1 + 2\alpha_2)$. La @fig:hwm-lattice-a2 mostra entrambi i reticoli.

Per $B_2$ prendiamo $\alpha_1 = \varepsilon_1 - \varepsilon_2$ e $\alpha_2 = \varepsilon_2$ (@ex:rsys-b2-base). Le righe sono $(2, -2)$ e $(-1, 2)$, e l'indice è $2$. Qui $\omega_1 = \varepsilon_1$ e $\omega_2 = \tfrac12(\varepsilon_1 + \varepsilon_2)$ (@fig:hwm-fundamental-b2).

Per $G_2$, con la radice corta $\alpha_1$, le righe sono $(2, -1)$ e $(-3, 2)$. L'indice è $1$, quindi $\Lambda = Q$, con $\omega_1 = 2\alpha_1 + \alpha_2$ e $\omega_2 = 3\alpha_1 + 2\alpha_2$.
:::

::: figure fig:hwm-lattice-a2 {fig=a9-hwm-lattice-a2 width=0.72}
Il reticolo dei pesi di $A_2$. I punti grandi sono il reticolo delle radici $Q$. I punti piccoli e i cerchietti piccoli sono le altre due classi laterali in $\Lambda$, quelle di $\omega_1$ e di $\omega_2$. Le frecce sono le radici semplici e i pesi fondamentali.
:::

::: figure fig:hwm-fundamental-b2 {fig=a9-hwm-fundamental-b2 width=0.62}
Le radici e i pesi fondamentali di $B_2$. La regione colorata è la camera fondamentale. I punti sono i punti di $\Lambda$, e quelli grandi appartengono a $Q$.
:::

## Pesi dei moduli di dimensione finita

::: proposition prop:hwm-weights-integral (Pesi dei moduli di dimensione finita) {lean="none: needs Weyl's theorem and the modules of sl2, which Mathlib does not have"}
Sia $V$ un $\mathfrak{g}$-modulo di dimensione finita, $\mu$ un peso di $V$ e $\alpha \in \Phi$.

1. $\mu \in \Lambda$.
2. $\dim V_{w\mu} = \dim V_\mu$ per ogni $w \in W$. Quindi $W$ permuta i pesi di $V$, e conserva le loro molteplicità.
3. Se $m = \langle\mu, \alpha\rangle \geq 0$, allora $\dim V_{\mu - k\alpha} \geq \dim V_\mu$ per $0 \leq k \leq m$. Dunque $\mu, \mu - \alpha, \dots, \mu - m\alpha$ sono pesi.
:::

::: proof
Sia $S_\alpha$ il sottospazio generato dalla terna $e_\alpha, h_\alpha, f_\alpha$ dell'@eq:rtsp-triple, una copia di $\mathfrak{sl}_2$. Lo spazio $U = \sum_{k \in \mathbb{Z}} V_{\mu + k\alpha}$ è un $S_\alpha$-modulo di dimensione finita, perché $e_\alpha$ e $f_\alpha$ cambiano il peso di $\pm\alpha$. L'elemento $h_\alpha$ agisce su $V_{\mu + k\alpha}$ come il numero $m + 2k$, dove $m = \langle\mu, \alpha\rangle$. Questi numeri sono distinti al variare di $k$, quindi $V_{\mu + k\alpha}$ è lo spazio di peso di $U$ relativo al peso $m + 2k$ di $\mathfrak{sl}_2$.

Per la @prop:sltw-symmetric, $m$ è un intero, il che dimostra il punto 1. I pesi $m$ e $-m$ di $U$ hanno molteplicità uguali, e $-m$ appartiene a $\mu - m\alpha = s_\alpha(\mu)$. Le riflessioni generano $W$, quindi ne segue il punto 2. Per il punto 3, sia $0 \leq k \leq m$. Le molteplicità di $U$ crescono dal peso $-m$ a passi di $2$ fino a $0$ o $1$ e poi decrescono. Dunque la molteplicità di $m - 2k$ è almeno quella di $m$.
:::

::: definition def:hwm-dominant (Pesi dominanti)
Un **peso dominante**, detto anche peso dominante intero, è un $\lambda \in \Lambda$ con $\langle\lambda, \alpha_i\rangle \geq 0$ per $1 \leq i \leq \ell$. L'insieme dei pesi dominanti è $\Lambda^+$.
:::

::: lean def:hwm-dominant
:::

Quindi i pesi dominanti sono i punti di $\Lambda$ nella [[weyl-chamber|camera fondamentale]] chiusa $\overline{C}$ dell'@eq:wgrp-closed-chamber.

## Orbite dei pesi

Per la @prop:wgrp-fundamental-domain ogni orbita di $W$ in $\Lambda$ contiene esattamente un peso dominante. La dimensione dell'orbita di un $\lambda$ dominante è $\lvert W\rvert$ diviso per l'ordine dello stabilizzatore. Per la @prop:wgrp-stabilizer, gli $s_i$ con $\langle\lambda, \alpha_i\rangle = 0$ generano lo stabilizzatore. In $A_2$, dove $\lvert W\rvert = 6$, l'orbita di $(a, b)$ ha $6$ punti per $a, b > 0$. Ne ha $3$ quando uno dei due numeri è $0$, e l'orbita di $0$ è formata da un solo punto.

L'algoritmo seguente trova prima il peso dominante e poi da lì scende soltanto nell'ordine @eq:hwm-order, dove $\mu \leq \lambda$ significa che $\lambda - \mu$ è una somma di radici semplici. Calcola $s_i\mu$ con l'@eq:wgrp-point.

::: algorithm alg:hwm-orbit (L'orbita di un peso)
Ingressi: gli interi $\langle\alpha_i, \alpha_j\rangle$ e un peso $\mu \in \Lambda$ tramite i suoi numeri $p_j$. Uscita: l'orbita $W\mu$, con il peso dominante per primo.

1. Finché qualche $p_i$ è negativo, sostituisci $\mu$ con $s_i\mu$.
2. Inizia un elenco con il risultato. Per ogni $\nu$ dell'elenco, in ordine, e per ogni $i$ con $\langle\nu, \alpha_i\rangle > 0$, aggiungi $s_i\nu$ se è nuovo.
:::

Se $p_i < 0$, allora $s_i\mu = \mu - p_i\alpha_i > \mu$. L'orbita è finita, quindi il passo 1 termina, e termina nel peso dominante $\mu^+$ dell'orbita. In particolare $\mu \leq \mu^+$. Ora sia $\nu$ un punto qualsiasi dell'orbita. Il passo 1 conduce da $\nu$ a $\mu^+$. Un passo da $\kappa$ a $s_i\kappa$ in questo cammino ha $\langle\kappa, \alpha_i\rangle < 0$, quindi $\langle s_i\kappa, \alpha_i\rangle > 0$. Perciò il passo 2 può risalire il cammino, e trova $\nu$. La funzione `Orbit` in `examples/A9/weights` è questo algoritmo.

::: check chk:hwm-weights
1. Scrivi $\varepsilon_1$, $\varepsilon_2$ e $\varepsilon_3$ per $\mathfrak{sl}_3$ nella forma $p_1\omega_1 + p_2\omega_2$. Quali di essi sono dominanti?
2. Trova il peso dominante nell'orbita di $-\omega_1$ per $A_2$, $B_2$ e $G_2$.
3. Può $\mu = \tfrac12\alpha_1$ essere un peso di un modulo di dimensione finita per $\mathfrak{sl}_2$, e per $\mathfrak{sl}_3$?
:::
