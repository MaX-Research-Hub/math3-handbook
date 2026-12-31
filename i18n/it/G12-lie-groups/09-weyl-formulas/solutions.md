---
title: Soluzioni
source: content/G12-lie-groups/09-weyl-formulas/solutions.md
source_hash: "80519714"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:wint-opening
1. Per $n = 1$ la traccia ha valore assoluto $1$, quindi tutte le medie sono $1$.
2. $\mathbb{C}^n$ è irriducibile rispetto a $U(n)$. Quindi un $m_V$ vale $1$ e gli altri valgono $0$, e $M_1(n) = 1$.
3. Sia $c \in U(1)$. La misura di Haar è invariante per $g \mapsto cg$. Quindi la media $m$ di $(\operatorname{tr} g)^k$ soddisfa $m = c^km$ per ogni $c$. Per $k = 1$ e $k = 2$ questo dà $m = 0$.
:::

::: answer chk:wint-integration
1. $J = |e^{i\theta_1} - e^{i\theta_2}|^2\,|e^{i\theta_1} - e^{i\theta_3}|^2\,|e^{i\theta_2} - e^{i\theta_3}|^2$. La condizione sulla somma degli angoli cambia solo il toro.
2. Vale $|\operatorname{tr} g|^2 = 2 + 2\cos\psi$. Scrivi $c = \cos\psi$. La media è la media di $4(1 + c)^2(1 - c) = 4(1 + c - c^2 - c^3)$ sulla circonferenza, e è $4(1 - \frac12) = 2$.
3. Allora $G/T$ è un punto, $|W| = 1$ e il prodotto è vuoto. La formula dice $\int_G f = \int_T f$.
:::

::: answer chk:wint-weights
1. I prodotti $e_ie_j$ con $i \le j$ hanno pesi $\theta_i + \theta_j$. Tutti e sei sono distinti. Il più grande è $2\theta_1$.
2. Per $U(2)$ si ha $\rho = \frac12(\theta_1 - \theta_2)$, che non appartiene a $X^*(T)$. Per $U(3)$ si ha $\rho = \theta_1 - \theta_3 \in X^*(T)$.
3. Il centro è formato dalle matrici $cI$ con $c^3 = 1$. Lì $e^{\omega_1} = c$ e $e^{\omega_2} = c^2 = c^{-1}$. Quindi la condizione è $c^{a - b} = 1$, il che significa che $a - b$ è divisibile per $3$. Questi sono i pesi in $\mathbb{Z}\Phi$.
:::

::: answer chk:wint-character
1. Vale $e^{\alpha/2}(d(t)) = e^{it}$. Quindi $\chi_V = \dfrac{e^{i(m+1)t} - e^{-i(m+1)t}}{e^{it} - e^{-it}} = e^{imt} + e^{i(m-2)t} + \dots + e^{-imt}$.
2. $V$ è una somma di rappresentazioni irriducibili e ogni componente con peso massimo $\lambda$ contribuisce con $A_{\lambda + \rho}$. Quindi $c_\nu$ è la moltiplicità della rappresentazione con peso massimo $\nu - \rho$.
3. No. Il prodotto con $A_\rho$ è $A_{\theta_1 + \rho} - A_\rho$ e una moltiplicità non può essere $-1$. La funzione è la differenza di due caratteri.
:::

::: answer chk:wint-highest-weight
1. Se $d_V = 1$, allora l'unico peso $\lambda$ è invariante rispetto a $W$. Quindi tutti i $\lambda_j$ sono uguali e $V(\lambda)$ è una potenza del determinante. Viceversa, queste potenze hanno dimensione $1$.
2. I pesi sono i $\theta_i + \theta_j$ con $i < j$, ognuno una volta. Su $SU(4)$ si ha $\theta_1 + \theta_2 + \theta_3 + \theta_4 = 0$, quindi $-(\theta_i + \theta_j) = \theta_k + \theta_l$ con gli altri due indici. Il duale ha gli stessi pesi, quindi le due rappresentazioni sono isomorfe.
3. $\rho = \alpha_1 + \alpha_2$ è la radice più grande, quindi questa è $V(1, 1) = \mathfrak{g}_{\mathbb{C}}$ con $\operatorname{Ad}$. Lo spazio dei pesi nulli è $\mathfrak{t}_{\mathbb{C}}$, di dimensione $2$.
:::

::: answer chk:wint-dimension
1. Per $\lambda = \rho$ ogni fattore è $(2\rho, \alpha)/(\rho, \alpha) = 2$.
2. Tutti e due valgono $8$. La formula contiene solo differenze dei $\lambda_j$, e $V(5, 4, 3) = V(2, 1, 0) \otimes \det^3$.
3. Prendi $(\alpha, \alpha) = 1$. Allora $(\rho, \alpha) = \frac12$ e $(\lambda + \rho, \alpha) = \frac{m + 1}2$. Con $t = \frac s4$ ottieni $\frac{\sin(m+1)t}{\sin t}$. Per un toro di dimensione $1$ la curva è l'intero toro, quindi questo è il carattere completo.
:::

::: answer chk:wint-unitary
1. La seconda riga $(p, q)$ soddisfa $1 \ge p \ge 0 \ge q \ge -1$. Questo dà $V(1, 0)$, $V(1, -1)$, $V(0, 0)$ e $V(0, -1)$ con le dimensioni $2, 3, 1, 2$. Poiché $V(1, 0, -1) = V(2, 1, 0) \otimes \det^{-1}$, tutti gli elementi degli schemi sono minori di $1$.
2. La seconda riga è $(1, 1, 0)$ oppure $(1, 0, 0)$. Ognuna di esse ha $3$ schemi, quindi ce ne sono $6$. La rappresentazione è $\Lambda^2\mathbb{C}^4$, che ha peso massimo $\theta_1 + \theta_2$ e dimensione $6$.
3. I pesi dominanti con $|\lambda| = 3$ e $\lambda_2 \ge 0$ sono $(3, 0)$ con $f = 1$ e $(2, 1)$ con $f = 2$. Quindi $M_3(2) = 1 + 4 = 5$.
:::

::: answer chk:wint-laplacian
1. $\lambda = l\alpha$ e $\rho = \frac\alpha2$ danno $c_\lambda = (l + \frac12)^2 - \frac14 = l(l + 1)$ con moltiplicità $(2l + 1)^2$.
2. $\Gamma(0) \cong V(0)$ ha dimensione $1$. Contiene le costanti, quindi è formato dalle costanti.
3. I vettori $X_k/\sqrt s$ costituiscono una base ortonormale rispetto al nuovo prodotto scalare. Quindi $\Omega$ e tutti i $c_\lambda$ vengono divisi per $s$.
:::

::: answer chk:wint-computing
1. La tabella $n$ ha valore $1$ in $m\frac\alpha2$ e $-1$ in $-(m + 2)\frac\alpha2$. Le somme lungo la riga sono $1$ in $m\frac\alpha2, (m - 2)\frac\alpha2, \dots, -m\frac\alpha2$, e poi $0$.
2. I pesi di $V(1, 0)$ sono $(1, 0)$, $(-1, 1)$ e $(0, -1)$ nelle coordinate del programma. Con $\mu + \rho = (2, 1)$ ottieni $x = (3, 1)$, $(1, 2)$ e $(2, 0)$. Quest'ultima non dà nulla. Le parti sono $V(2, 0)$ e $V(0, 1)$.
3. Il ciclo scorre i pesi del primo fattore, quindi una tabella piccola è più veloce. Il risultato non dipende dall'ordine dei fattori.
:::

## Esercizi

::: solution exr:wint-so3-means
Per l'@ex:wint-so3 la media di una funzione di classe è $\frac1\pi\int_0^\pi f(R(\theta))(1 - \cos\theta) \, d\theta$, e $\operatorname{tr} R(\theta) = 1 + 2c$ con $c = \cos\theta$. Le medie di $c$, $c^2$, $c^3$, $c^4$ su $[0, \pi]$ sono $0$, $\frac12$, $0$, $\frac38$. Quindi
$$ (1 + 2c)(1 - c) = 1 + c - 2c^2 , \quad (1 + 2c)^2(1 - c) = 1 + 3c - 4c^3 , \quad (1 + 2c)^3(1 - c) = 1 + 5c + 6c^2 - 4c^3 - 8c^4 $$
hanno medie $0$, $1$ e $1 + 3 - 3 = 1$. Per il @cor:pewe-characters la media di $(\operatorname{tr} g)^k$ è la molteplicità della rappresentazione banale in $(\mathbb{C}^3)^{\otimes k}$. Per $k = 2$ l'elemento invariante è il prodotto scalare, e per $k = 3$ è il determinante.
:::

::: solution exr:wint-torus
Qui $W$ è banale, $\Phi$ è vuoto e $\rho = 0$. Quindi $A_\nu = e^\nu$, e la formula del carattere dice $\chi_V = e^\lambda$. Ogni $\lambda \in X^*(T)$ è dominante, quindi le rappresentazioni irriducibili sono gli omomorfismi $e^\lambda \colon T \to U(1)$, uno per ogni $\lambda \in X^*(T)$. La dimensione è il prodotto vuoto $1$.
:::

::: solution exr:wint-su3-dimensions
Dall'@eq:wint-su3-dimension: $\frac12 \cdot 4 \cdot 1 \cdot 5 = 10$, $\frac12 \cdot 3 \cdot 2 \cdot 5 = 15$ e $\frac12 \cdot 3 \cdot 3 \cdot 6 = 27$.
:::

::: solution exr:wint-dominant-lists
*$SO(3)$.* $\lambda = l\alpha$ con interi $l \ge 0$ (@ex:wint-lattices), e $\dim = (l + \frac12)/\frac12 = 2l + 1$.

*$SO(4)$.* Le radici positive sono $\theta_1 - \theta_2$ e $\theta_1 + \theta_2$ (@prop:mtor-classical), e $X^*(T)$ è costituito dagli $m_1\theta_1 + m_2\theta_2$ con $m_1, m_2 \in \mathbb{Z}$. I valori sui due coradici sono $m_1 - m_2$ e $m_1 + m_2$. Quindi la condizione è $m_1 \ge |m_2|$, e $\dim = (m_1 - m_2 + 1)(m_1 + m_2 + 1)$, poiché $\rho = \theta_1$ ha valori $1$ e $1$.

*$U(2)$.* Gli interi $m_1 \ge m_2$, con $\dim = m_1 - m_2 + 1$.
:::

::: solution exr:wint-fourth-moment
Usa l'@eq:wint-paths per $k = 2$. Per $n \ge 2$ i pesi sono $(2, 0, \dots)$ e $(1, 1, 0, \dots)$, ognuno con $f^\lambda = 1$. Quindi la media è $2$. Per $n = 1$ c'è solo $(2)$ e la media è $1$. Questo è coerente con l'@exr:lhaa-unitary-moments.

Sia $n \ge 2$. Per $\lambda = 2\theta_1$ solo le coppie $(1, k)$ nell'@eq:wint-un-dimension danno fattori diversi da $1$, e $\dim V(\lambda) = \prod_{k=2}^n \frac{k + 1}{k - 1} = \frac{n(n + 1)}2$. Questo è $\dim S^2\mathbb{C}^n$. Per $\lambda = \theta_1 + \theta_2$ le coppie $(1, k)$ e $(2, k)$ con $k \ge 3$ danno
$$ \prod_{k=3}^n \frac{k}{k - 1} \cdot \prod_{k=3}^n \frac{k - 1}{k - 2} = \frac n2\,(n - 1) = \dim\Lambda^2\mathbb{C}^n . $$
I due spazi hanno i pesi massimi $2\theta_1$ e $\theta_1 + \theta_2$. Quindi contengono $V(2\theta_1)$ e $V(\theta_1 + \theta_2)$, e per le dimensioni coincidono con essi.
:::

::: solution exr:wint-angle-densities
*$Sp(1)$* è isomorfo a $SU(2)$ e l'@ex:wint-so3 dà $\frac2\pi\sin^2t$ su $[0, \pi]$. *$SO(3)$* si trova nello stesso esempio: $\frac1\pi(1 - \cos\theta)$ su $[0, \pi]$.

*$SO(4)$.* Le radici positive sono $\theta_1 \pm \theta_2$, e $|1 - e^{-ix}|^2 = 4\sin^2\frac x2$. Quindi
$$ J = 16\sin^2\tfrac{\theta_1 - \theta_2}2\,\sin^2\tfrac{\theta_1 + \theta_2}2 = 4(\cos\theta_1 - \cos\theta_2)^2 . $$
Il gruppo di Weyl ha $4$ elementi. Quindi la densità su $(-\pi, \pi]^2$ è $\frac14 \cdot \frac{1}{4\pi^2}J = \frac{1}{4\pi^2}(\cos\theta_1 - \cos\theta_2)^2$. Qui la coppia di angoli viene scelta a caso nella sua orbita rispetto a $W$. Come verifica, la media di $(\cos\theta_1 - \cos\theta_2)^2$ sul toro è $\frac12 + \frac12 = 1$.
:::

::: solution exr:wint-eight-eight
I pesi $\nu$ di $V(1, 1)$ sono $(2, -1)$, $(-1, 2)$, $(1, 1)$, i loro opposti e $(0, 0)$ due volte. Aggiungiamo $\mu + \rho = (2, 2)$ e otteniamo
$$ (4, 1), \; (1, 4), \; (3, 3), \; (0, 3), \; (3, 0), \; (1, 1), \; (2, 2) \text{ due volte} . $$
Due di essi hanno una coordinata $0$ e non danno nulla. Dopo la sottrazione di $\rho = (1, 1)$ le parti sono $V(3, 0)$, $V(0, 3)$, $V(2, 2)$, $V(0, 0)$ e due volte $V(1, 1)$. Le dimensioni sono $10 + 10 + 27 + 1 + 8 + 8 = 64$.
:::

::: solution exr:wint-powers
Sia $e_1, \dots, e_n$ la base standard.

*$\Lambda^k\mathbb{C}^n$ con $1 \le k \le n$.* I prodotti $e_{i_1} \wedge \dots \wedge e_{i_k}$ hanno pesi $\theta_{i_1} + \dots + \theta_{i_k}$ con indici diversi, ognuno una sola volta. Il gruppo $S_n$ li permuta transitivamente, quindi solo uno di essi è dominante, $\theta_1 + \dots + \theta_k$. Ogni parte irriducibile ha un peso dominante. Questo peso compare una sola volta, quindi c'è una sola parte.

*$S^k\mathbb{C}^n$.* I monomi di grado $k$ negli $e_i$ hanno pesi $m_1\theta_1 + \dots + m_n\theta_n$ con $m_i \ge 0$ e $m_1 + \dots + m_n = k$, ognuno una volta sola. Quello massimale è $k\theta_1$. Quindi $S^k\mathbb{C}^n$ contiene $V(k\theta_1)$. In uno schema con la riga superiore $(k, 0, \dots, 0)$ ogni riga è $(p, 0, \dots, 0)$, e i primi elementi soddisfano $k \ge p_{n-1} \ge \dots \ge p_1 \ge 0$. Le differenze tra elementi consecutivi sono $n$ numeri $\ge 0$ con somma $k$. Quindi ci sono $\binom{n + k - 1}k$ schemi. Questo è il numero dei monomi, quindi $S^k\mathbb{C}^n = V(k\theta_1)$.
:::

::: solution exr:wint-sp2
Per la @prop:mtor-classical le radici positive sono $\theta_1 - \theta_2$, $\theta_1 + \theta_2$, $2\theta_1$ e $2\theta_2$. La metà della somma è $\rho = 2\theta_1 + \theta_2$. Usiamo il prodotto scalare rispetto alla base ortonormale $\theta_1, \theta_2$, che $W$ lascia invariata. Per $\lambda + \rho = (\lambda_1 + 2, \lambda_2 + 1)$ i quattro quozienti sono
$$ \frac{\lambda_1 - \lambda_2 + 1}1 , \quad \frac{\lambda_1 + \lambda_2 + 3}3 , \quad \frac{\lambda_1 + 2}2 , \quad \frac{\lambda_2 + 1}1 . $$
Il prodotto dà la formula. Vale $4$ per $(1, 0)$, $5$ per $(1, 1)$, $10$ per $(2, 0)$, $14$ per $(2, 2)$ e $16$ per $(2, 1)$. Il primo è $\mathbb{C}^4 = \mathbb{H}^2$, mentre quello di dimensione $10$ è $\mathfrak{g}_{\mathbb{C}}$, la cui radice massima è $2\theta_1$.
:::

::: solution exr:wint-so5-so4
I due gruppi hanno lo stesso toro massimale. Per $SO(5)$ le radici positive sono $\theta_1 \pm \theta_2$, $\theta_1$ e $\theta_2$, e $\rho = \frac12(3\theta_1 + \theta_2)$. La formula dimensionale dà $\frac21 \cdot \frac32 \cdot \frac53 \cdot 1 = 5$ per $\lambda = \theta_1$ e $1 \cdot \frac42 \cdot \frac53 \cdot 3 = 10$ per $\theta_1 + \theta_2$. Questi sono i pesi massimi di $\mathbb{C}^5$ e $\Lambda^2\mathbb{C}^5$, quindi $\mathbb{C}^5 = V(\theta_1)$ e $\Lambda^2\mathbb{C}^5 = V(\theta_1 + \theta_2)$.

Sotto $SO(4)$ si ha $\mathbb{C}^5 = \mathbb{C}^4 \oplus \mathbb{C}$, quindi $5 = 4 + 1$. Inoltre $\Lambda^2(\mathbb{C}^4 \oplus \mathbb{C}) = \Lambda^2\mathbb{C}^4 \oplus \mathbb{C}^4$. I pesi di $\Lambda^2\mathbb{C}^4$ sono $\pm\theta_1 \pm \theta_2$ e due volte $0$. Per $SO(4)$ sia $\theta_1 + \theta_2$ che $\theta_1 - \theta_2$ sono pesi massimali, e per l'@exr:wint-dominant-lists tutte e due le rappresentazioni hanno dimensione $3$. Quindi $10 = 3 + 3 + 4$.
:::

::: solution exr:wint-zero-weight
Sia $\lambda = (a + b, b, 0)$, un peso di $U(3)$. Su $SU(3)$ è $a\omega_1 + b\omega_2$. Un peso $\mu$ di $U(3)$ è $0$ sul toro di $SU(3)$ esattamente quando $\mu = (m, m, m)$, e allora $3m = |\lambda| = a + 2b$. Quindi la molteplicità è $0$ se $a - b$ non è divisibile per $3$.

Ora sia $m = \frac13(a + 2b)$ un intero e supponi dapprima $a \ge b$. Contiamo i configurationi con le righe $(a + b, b, 0)$, $(p, q)$, $(m)$ e $p + q = 2m$. Le condizioni sono $a + b \ge p \ge b \ge q \ge 0$ e $p \ge m \ge q$. Con $p = 2m - q$ tutte esse discendono da $0 \le q \le b$: si ha $q \le b \le m$, quindi $p \ge m \ge b$, e $p \le 2m \le a + b$, perché $a + b - 2m = \frac13(a - b) \ge 0$. Quindi ci sono $b + 1$ configurationi. Il duale di $V(a, b)$ è $V(b, a)$, e il peso $0$ ha la stessa molteplicità anche lì. Quindi in generale la molteplicità è $\min(a, b) + 1$.
:::

::: solution exr:wint-quotient-group
Una rappresentazione di $G/Z$ è la stessa cosa di una rappresentazione di $G$ in cui $Z$ agisce come identità, con gli stessi sottospazi invarianti. Per il lemma di Schur $z \in Z$ agisce su $V(\lambda)$ come un numero. Per il @cor:mtor-center $Z \subseteq T$, e su un vettore di peso $\lambda$ il numero è $e^\lambda(z)$. Quindi la condizione è $e^\lambda = 1$ su $Z$. Per il centro di $SU(3)$ questa è la terza domanda del controllo della Sezione 9.3: $a - b$ è divisibile per $3$. Gli esempi più piccoli hanno dimensioni $1$, $8$, $10$, $10$ e $27$.
:::

::: solution exr:wint-cartan-product
*Parte 1.* I pesi del prodotto sono le somme $\kappa + \kappa'$ di un peso $\kappa \le \lambda$ e un peso $\kappa' \le \mu$. Quindi tutti sono $\le \lambda + \mu$, e $\lambda + \mu$ compare solo per $\kappa = \lambda$ e $\kappa' = \mu$, con molteplicità $1 \cdot 1$. Il peso massimo $\nu$ di una parte è un peso del prodotto, quindi $\nu \le \lambda + \mu$. Il vettore di peso $\lambda + \mu$ appartiene a una sola parte. Il peso massimo di questa parte è $\ge \lambda + \mu$, quindi è $\lambda + \mu$. Ogni parte $V(\lambda + \mu)$ usa questo peso, quindi ce n'è una sola.

*Parte 2.* La molteplicità della rappresentazione banale è $\int \chi_\lambda\chi_\mu \, dg = \int \overline{\chi_{V(\lambda)^*}}\,\chi_\mu \, dg$. Per il @cor:pewe-characters essa vale $1$ se $V(\mu) \cong V(\lambda)^*$ e $0$ altrimenti. Per la Sezione 9.5 il primo caso significa che $\mu$ è l'elemento dominante dell'orbita di $-\lambda$.
:::

::: solution exr:wint-multiplicity
Scrivi $m(\kappa) = \dim V(\lambda)_\kappa$. La funzione $\chi_\lambda A_{\mu + \rho} = \sum_\nu n_\nu A_{\nu + \rho}$ è alternante e per il @lem:wint-alternating $n_\nu$ è il suo coefficiente in $e^{\nu + \rho}$. Il prodotto è $\sum_{w, \kappa} \det(w)\,m(\kappa)\,e^{\kappa + w(\mu + \rho)}$. Quindi
$$ n_\nu = \sum_{w \in W} \det(w)\,m\big( \nu + \rho - w(\mu + \rho) \big) = \sum_{w \in W} \det(w)\,m\big( w^{-1}(\nu + \rho) - (\mu + \rho) \big) , $$
perché $W$ conserva le multiplicabilità. Ora scrivi $w$ al posto di $w^{-1}$, che ha lo stesso determinante.

Se tutti i $\mu + \kappa$ sono dominanti, allora nell'@eq:wint-tensor ogni termine $A_{\mu + \kappa + \rho}$ appartiene a un peso dominante, e $\kappa$ diversi danno pesi diversi. Quindi $n_{\mu + \kappa} = m(\kappa)$.
:::

::: solution exr:wint-permutations
*Parte 1.* Per $n \ge k$ i pesi nell'@eq:wint-paths sono tutte le partizioni di $k$, perché una partizione di $k$ ha al massimo $k$ parti. Considera le somme formali finite di partizioni di tutti i numeri. Sia $U\lambda$ la somma delle partizioni che si ottengono da $\lambda$ aggiungendo $1$ a una parte, dove è permessa una nuova parte $1$. Sia $D\lambda$ la somma di quelle che si ottengono togliendo $1$ da una parte. Allora $U^k(0) = \sum_{|\lambda| = k} f^\lambda\lambda$.

Confronta $DU\lambda$ e $UD\lambda$. Se $\mu \ne \lambda$ compare in una di esse, allora $\mu$ è $\lambda$ con $1$ aggiunto a una parte e $1$ tolto da un'altra parte. Sia $e_i$ la successione con $1$ nella posizione $i$ e $0$ altrove, così $\mu = \lambda + e_i - e_j$ con $i \ne j$. Tutti e due gli ordini dei due passaggi passano solo per partizioni. Infatti se $\lambda + e_i$ non è una partizione, allora $\lambda_{i-1} = \lambda_i$, e in $\mu$ l'elemento $i$ sarebbe maggiore dell'elemento $i - 1$. Se $\lambda - e_j$ non è una partizione, allora $\lambda_{j+1} = \lambda_j$, e in $\mu$ l'elemento $j + 1$ sarebbe maggiore dell'elemento $j$. Quindi ogni $\mu \ne \lambda$ ha coefficiente $1$ in tutte e due le somme. Il coefficiente di $\lambda$ in $DU\lambda$ è il numero di posizioni in cui possiamo aggiungere $1$. Se $\lambda$ ha $r$ valori distinti tra le sue parti positive, questo è $r + 1$: all'inizio di ogni valore e come nuova parte. Il coefficiente in $UD\lambda$ è $r$: alla fine di ogni valore. Quindi $DU - UD = 1$.

Per induzione ottieni $DU^k = U^kD + kU^{k-1}$. Poiché $D(0) = 0$, si ha $DU^k(0) = kU^{k-1}(0)$ e $D^kU^k(0) = k!\,(0)$. Si prendano le partizioni come base ortonormale. Allora $D$ è la trasposta di $U$ e
$$ \sum_{|\lambda| = k} (f^\lambda)^2 = \langle U^k(0), U^k(0) \rangle = \langle (0), D^kU^k(0) \rangle = k! . $$

*Parte 2.* Per $k = n + 1$ solo una partizione di $k$ ha più di $n$ parti, namely $(1, \dots, 1)$, e $f^\lambda = 1$ per essa. Quindi la somma è $k! - 1$. Questo è in accordo con il teorema di Rains: solo l'identità ha una sottosuccessione crescente di lunghezza $k$.

*Parte 3.* L'applicazione $U(1) \times SU(2) \to U(2)$, $(c, u) \mapsto cu$, è un omomorfismo suriettivo, quindi trasporta la misura di Haar del prodotto nella misura di Haar di $U(2)$. Poiché $|\operatorname{tr} cu| = |\operatorname{tr} u|$ e $\operatorname{tr} u$ è reale, $M_k(2) = \int_{SU(2)} (\operatorname{tr} u)^{2k} \, du$. Per l'@exr:sutw-catalan questo è il numero di Catalan.
:::

::: solution exr:wint-power-traces
*Parte 1.* Su $T$ si ha $p_j = \sum_i e^{j\theta_i}$. Il gruppo $W$ permuta i $\theta_i$, quindi $p_jA_\rho = \sum_{w, i} \det(w)\,e^{w\rho + jw\theta_i} = \sum_i A_{\rho + j\theta_i}$. Come nella dimostrazione della @prop:wint-schur possiamo prendere $\delta = (n - 1, \dots, 1, 0)$ come $\rho$. In $\delta + j\theta_i$ la componente $n - i$ viene sostituita con $n - i + j$. Se $n - i + j \le n - 1$, allora questo numero è anche un'altra componente, una trasposizione fissa il vettore, e la somma alternata è $0$. Se $n - i + j \ge n$, allora tutte le componenti sono diverse, e la somma è $\pm A_\nu$ con le componenti di $\nu$ in ordine decrescente. Per $i$ diversi, le $\nu$ sono diverse, perché manca esattamente la componente di $\delta$ di valore $n - i$. La condizione $i \le j$ è soddisfatta per $\min(j, n)$ valori di $i$. Quindi per il @lem:wint-alternating
$$ \int_{U(n)} |p_j|^2 \, dg = \frac{1}{|W|}\int_T |p_jA_\rho|^2 \, dt = \min(j, n) . $$

*Parte 2.* Per $c \in U(1)$ si ha $p_j(cg) = c^jp_j(g)$. Quindi la media $m$ di $p_j\overline{p_k}$ soddisfa $m = c^{j - k}m$ per ogni $c \in U(1)$, e $m = 0$ per $j \ne k$.

*Parte 3.* La densità di $Z$ è $\frac1\pi e^{-|z|^2}$. In coordinate polari con $s = |z|^2$ la media di $|Z|^{2k}$ è $\int_0^\infty s^ke^{-s} \, ds = k!$. Per la parte 1 dell'@exr:wint-permutations questa è $M_k(n)$ per $n \ge k$.
:::

::: solution exr:wint-count
Ci sono $292$. La funzione `Count` di `examples/G12/weyl` esamina tutte le coppie $(a, b)$ con $\frac12(a + 1)(b + 1)(a + b + 2) \le 1000$. La dimensione cresce con $a$ e con $b$, quindi la ricerca termina. Per il limite $100$ il numero è $50$.
:::

::: solution exr:wint-even
Se $a$ oppure $b$ è dispari, allora $a + 1$ oppure $b + 1$ è pari. Se tutti e due sono pari, allora $a + b + 2$ è pari.

```lean
import Mathlib.Algebra.Group.Nat.Even
import Mathlib.Tactic.Tauto

example (a b : ℕ) : Even ((a + 1) * (b + 1) * (a + b + 2)) := by
  have h : Even 2 := ⟨1, rfl⟩
  simp only [Nat.even_mul, Nat.even_add, Nat.not_even_one, h]
  tauto
```
```
:::
