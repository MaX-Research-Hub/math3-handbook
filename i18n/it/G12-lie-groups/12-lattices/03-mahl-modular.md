---
title: Il gruppo modulare
source: content/G12-lie-groups/12-lattices/03-mahl-modular.md
source_hash: "93280875"
translator: agent
reviewed_by: ""
---

Sia $G = SL(n, \mathbb{R})$ e $\Gamma = SL(n, \mathbb{Z})$. Questa sezione descrive $G/\Gamma$ per $n = 2$ e calcola il covolume. Per prima cosa ci servono coordinate su $G$ in cui la misura di Haar sia semplice, e le introduciamo subito per ogni $n$. Sia $K = SO(n)$, sia $A$ il gruppo delle matrici diagonali $a = \operatorname{diag}(a_1, \dots, a_n)$ con $a_i > 0$ e $\det a = 1$, e sia $N$ il gruppo delle matrici triangolari superiori con tutti $1$ sulla diagonale.

::: lemma lem:mahl-kan (La misura di Haar nelle coordinate $KAN$) {lean="none: the proof is long and is left to a later pass"}
Ogni $g \in SL(n, \mathbb{R})$ si scrive in modo unico come $g = kan$, con $k \in K$, $a \in A$, $n \in N$. L'applicazione $(k, a, n) \mapsto kan$ è un omeomorfismo da $K \times A \times N$ a $G$. Una misura di Haar di $G$ è
$$ d\mu_G(kan) = \rho(a) \, dk \, da \, dn , \qquad \rho(a) = \prod_{i < j} \frac{a_i}{a_j} , $$ {#eq:mahl-kan}
dove $dk$ e $da$ sono misure di Haar di $K$ e $A$, e $dn = \prod_{i < j} dn_{ij}$.
:::

::: proof
Siano $v_1, \dots, v_n$ le colonne di $g$. Il procedimento di Gram e Schmidt dà i vettori ortonormali $k_1, \dots, k_n$ e i numeri $a_i > 0$, $n_{ij}$ tali che
$$ v_j = a_jk_j + \sum_{i < j} a_in_{ij}k_i . $$ {#eq:mahl-gram}
Questa è la fattorizzazione $g = kan$. I fattori sono unici e dipendono in modo continuo da $g$. Inoltre $\det k = \pm 1$ ha il segno di $\det g = 1$, quindi $k \in K$ e $\det a = 1$.

Sia $B = AN$. Il gruppo $K \times B$ agisce su $G$ con $(k, b)\cdot g = kgb^{-1}$. Per la prima parte questa azione è transitiva e solo l'elemento neutro ha un punto fisso, quindi esiste una sola misura di Radon invariante su $G$ a meno di un fattore. Il gruppo $G$ è unimodulare (@prop:lhaa-unimodular), quindi $\mu_G$ è una di queste misure. Mostriamo che $\rho(a) \, dk \, da \, dn$ è un'altra. È invariante rispetto a $K$. La moltiplicazione a destra per $n' \in N$ sostituisce $n$ con $nn'$. Il nuovo elemento $n_{ij} + n'_{ij} + \sum_{i < l < j} n_{il}n'_{lj}$ è $n_{ij}$ più una funzione degli elementi più vicini alla diagonale nella stessa riga, quindi $dn$ non cambia. La moltiplicazione a destra per $a' \in A$ dà $kana' = k(aa')(a'^{-1}na')$. L'elemento $n_{ij}$ viene moltiplicato per $a'_j/a'_i$, quindi $dn$ viene moltiplicata per $\rho(a')^{-1}$, e $\rho(aa') = \rho(a)\rho(a')$ lo compensa.
:::

I numeri $t_i = a_i/a_{i + 1}$ per $1 \le i < n$ sono coordinate su $A$. Identificano $A$ con il prodotto di $n - 1$ gruppi $(0, \infty)$, quindi possiamo prendere $da = \prod_i dt_i/t_i$. In $\rho$ il numero $t_l$ compare una volta per ogni coppia $i \le l < j$, quindi $\rho(a) = \prod_l t_l^{l(n - l)}$.

Ora sia $n = 2$. Scrivi $x = n_{12}$ e $y = a_2/a_1 = 1/t_1$. Poiché $a_1a_2 = 1$, si ha $a_1 = y^{-1/2}$ e $a_2 = y^{1/2}$. Quindi
$$ d\mu_G = t_1 \, dk \, \frac{dt_1}{t_1} \, dx = dk \, \frac{dx \, dy}{y^2} , $$ {#eq:mahl-hyperbolic}
dove $K$ ha massa $1$. La base è $v_1 = y^{-1/2}k_1$, $v_2 = y^{-1/2}(xk_1 + yk_2)$. Se leggi i vettori come numeri complessi, allora $v_2/v_1 = x + iy$. Quindi il punto $\tau(g) = v_2/v_1$ del semipiano superiore è la *forma* della base, e $K$ ruota soltanto la base.

Sia $\gamma = \begin{pmatrix} p & q \\ r & s \end{pmatrix} \in \Gamma$. Le colonne di $g\gamma$ sono $pv_1 + rv_2$ e $qv_1 + sv_2$, quindi
$$ \tau(g\gamma) = \frac{s\,\tau(g) + q}{r\,\tau(g) + p} . $$ {#eq:mahl-moebius}
Le orbite delle applicazioni $\tau \mapsto (s\tau + q)/(r\tau + p)$ sul semipiano sono quindi le forme dei reticoli $g\mathbb{Z}^2$. Ogni $\Lambda$ di questo tipo ha un'orbita, e il problema è scegliere un punto in ogni orbita. La @fig:mahl-modular mostra la scelta.

::: theorem thm:mahl-modular (Il gruppo modulare è un reticolo) {lean="none: Mathlib has the fundamental domain, but not its finite measure"}
Sia $\mathcal{F} = \{ \tau : \operatorname{Im}\tau > 0, \; |\tau| \ge 1, \; |\operatorname{Re}\tau| \le \frac12 \}$.

1. Ogni orbita di $SL(2, \mathbb{Z})$ nel semipiano superiore incontra $\mathcal{F}$.
2. Se $\tau$ è un punto interno di $\mathcal{F}$ e la sua immagine per $\gamma \in SL(2, \mathbb{Z})$ sta in $\mathcal{F}$, allora $\gamma = \pm I$.
3. L'area di $\mathcal{F}$ rispetto a $dx \, dy/y^2$ è $\pi/3$.
4. $SL(2, \mathbb{Z})$ è un reticolo in $SL(2, \mathbb{R})$. Con la misura dell'@eq:mahl-hyperbolic il suo covolume è $\pi/6$. Il reticolo non è cocompatto.
:::

::: figure fig:mahl-modular {fig=g12-mahl-modular width=0.86}
Il dominio $\mathcal{F}$ (scuro) e alcune delle sue immagini per $SL(2, \mathbb{Z})$. Le frecce mostrano come è incollato il bordo di $\mathcal{F}$: $\tau \mapsto \tau + 1$ sui lati e $\tau \mapsto -1/\tau$ sull'arco.
:::

::: proof
1\. Sia $\Lambda = g\mathbb{Z}^2$ e sia $w_1$ un vettore non nullo di lunghezza minima di $\Lambda$. È primitivo, quindi è il primo vettore di una base $w_1, w_2$ di $\Lambda$ (questo è nella dimostrazione del @lem:gexp-discrete). Cambia il segno di $w_2$ se l'orientamento è negativo. Poi aggiungi un multiplo di $w_1$ a $w_2$ in modo che $\tau' = w_2/w_1$ abbia $|\operatorname{Re}\tau'| \le \frac12$. Poiché $|w_2| \ge |w_1|$, si ha $|\tau'| \ge 1$, quindi $\tau' \in \mathcal{F}$. Due basi positive di $\Lambda$ differiscono per un elemento di $SL(2, \mathbb{Z})$.

2\. Sia $v_1 = 1$ e $v_2 = \tau$. Poiché $|\tau| > 1$ e $|\operatorname{Re}\tau| < \frac12$, per i numeri interi $m$ e $k \ne 0$ si ha
$$ |m + k\tau|^2 = m^2 + 2mk\operatorname{Re}\tau + k^2|\tau|^2 > m^2 - |mk| + k^2 \ge 1 . $$ {#eq:mahl-form-bound}
Quindi $\pm 1$ sono gli unici vettori di lunghezza minima del reticolo $\mathbb{Z} + \mathbb{Z}\tau$. Sia $w_1, w_2$ la base che dà $\gamma$, con $\tau' = w_2/w_1 \in \mathcal{F}$. Con lo stesso calcolo, con $\ge$ al posto di $>$, il vettore $w_1$ è un vettore di lunghezza minima per la forma $\tau'$. Quindi $w_1 = \pm 1$. Allora $w_2 = \pm(\tau + m)$ con $m \in \mathbb{Z}$, e $\tau' = \tau + m$. Poiché $|\operatorname{Re}\tau| < \frac12$ e $|\operatorname{Re}\tau'| \le \frac12$, ottieni $m = 0$. Quindi $\gamma = \pm I$.

3\. L'area è
$$ \int_{-1/2}^{1/2} \int_{\sqrt{1 - x^2}}^\infty \frac{dy}{y^2} \, dx = \int_{-1/2}^{1/2} \frac{dx}{\sqrt{1 - x^2}} = 2\arcsin\tfrac12 = \frac\pi3 . $$ {#eq:mahl-area}

4\. Sia $F = \{ g : \tau(g) \in \mathcal{F} \}$. Per la parte 1 $F$ incontra ogni classe laterale. Per la parte 2 una classe laterale la cui forma non sta sul bordo di $\mathcal{F}$ o delle sue immagini incontra $F$ in esattamente due punti $\pm g$. Il bordo e le sue immagini, che sono un'infinità numerabile, hanno misura $0$. Quindi il @lem:mahl-count dà $\operatorname{covol}(\Gamma) = \mu_G(F)/2 = \pi/6$.

Se $G/\Gamma$ fosse compatto, esisterebbe un insieme compatto $C$ con $C\Gamma = G$. (Un numero finito di immagini di aperti di chiusura compatta ricopre il quoziente.) I numeri $|gv|$ con $g \in C$ e $v \in \mathbb{Z}^2 \setminus \{0\}$ avrebbero un limite inferiore $c > 0$, poiché $|gv| \ge |v|/\lVert g^{-1} \rVert$. Allora ogni reticolo di covolume $1$ avrebbe tutti i suoi vettori non nulli di lunghezza $\ge c$. Ma $\operatorname{diag}(1/t, t)\mathbb{Z}^2$ ha un vettore di lunghezza $1/t$.
:::

::: example ex:mahl-special-points (Due forme speciali)
Il reticolo quadrato $\mathbb{Z}^2$ ha forma $\tau = i$. La sua rotazione di $90°$ dà un elemento di ordine $4$ in $SL(2, \mathbb{Z})$ che fissa $i$. Il *reticolo esagonale* ha forma $\tau = \frac12 + \frac{\sqrt3}{2}i$, il vertice di $\mathcal{F}$. La sua rotazione di $60°$ dà un elemento di ordine $6$. L'altro vertice $-\frac12 + \frac{\sqrt3}{2}i$ è lo stesso reticolo con un'altra base. In tutti gli altri punti di $\mathcal{F}$ solo $\pm I$ fissa il punto (@exr:mahl-hexagonal).
:::

Il reticolo casuale della Sezione 12.1 ha ora un significato preciso. La misura di probabilità invariante su $X_2$ è $6/\pi$ volte la misura $\lambda$. La sua forma ha su $\mathcal{F}$ densità $\frac{3}{\pi} \, dx \, dy/y^2$, e la sua direzione è uniforme e indipendente dalla forma.

::: check chk:mahl-modular
1. Nell'@eq:mahl-moebius trova le matrici per $\tau \mapsto \tau + 1$ e $\tau \mapsto -1/\tau$.
2. Quale frazione di tutti i reticoli ha forma con $\operatorname{Im}\tau > 2$?
3. In quale punto della dimostrazione della parte 2 serve $|\tau| > 1$ e non soltanto $|\tau| \ge 1$?
:::
