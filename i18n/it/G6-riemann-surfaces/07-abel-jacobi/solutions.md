---
title: Soluzioni
source: content/G6-riemann-surfaces/07-abel-jacobi/solutions.md
source_hash: "12e49f20"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:ajac-torus
1. La condizione è $\frac{1}{2} + \frac{i}{2} - 2a \in \Lambda$. Quindi $a \in \frac{1}{4}(1 + i) + \frac{1}{2}\Lambda$, che dà quattro punti del toro.
2. Un nuovo punto base $p_1$ aggiunge $\int_{p_1}^{p_0} dz$ a ogni integrale. La somma cambia di $\deg D$ volte questo numero. Quindi per grado $0$ non cambia niente, e per grado $1$ la somma cambia della costante $\int_{p_1}^{p_0} dz$.
3. Non esiste. Poiché $2q - 2p$ è principale, $5q - 5p$ è linearmente equivalente a $q - p$, e $q - p$ non è principale.
:::

::: answer chk:ajac-homology-basis
1. $2 \, a \cdot a + 2 \, a \cdot b + b \cdot a + b \cdot b = 2 - 1 = 1$. Formano una base, per la parte 2 della @prop:ajac-intersection.
2. $0$. I due incroci danno $1$ e $-1$ nella dimostrazione del lemma.
3. $a_1 = c_1$, $b_1 = c_2$, $a_2 = c_1 + c_3$, $b_2 = c_4$, $a_3 = c_1 + c_3 + c_5$, $b_3 = c_6$. Allora $a_3 \cdot b_2 = c_3 \cdot c_4 + c_5 \cdot c_4 = 1 - 1 = 0$.
:::

::: answer chk:ajac-bilinear
1. Il primo membro è $\int dz \wedge d\bar z = -2i \operatorname{Im} \tau$, poiché $dz \wedge d\bar z = -2i \, dx \wedge dy$. Il secondo membro è $1 \cdot \bar\tau - \tau \cdot 1 = -2i \operatorname{Im} \tau$.
2. Non può avere solo periodi reali, perché allora il primo membro dell'@eq:ajac-positivity sarebbe $0$. Gli A-periodi possono essere tutti reali: $\omega_1$ della base normalizzata ha gli A-periodi $1, 0, \dots, 0$.
3. $\operatorname{Im} Z$ ha l'elemento $-1$ sulla diagonale, quindi non è definita positiva.
:::

::: answer chk:ajac-jacobian
1. La relazione $\sum_i r_i \int_{c_i} \omega = 0$ si coniuga per ottenere la stessa relazione per $\bar\omega$. Per questo serve $\bar r_i = r_i$.
2. $\operatorname{Jac} X \cong (\mathbb{R}/\mathbb{Z})^{2g}$ come gruppo, quindi ci sono $2^{2g}$ punti di questo tipo.
3. Cambia di $-2 A(p_1)$, dove $A$ ha punto base $p_0$.
:::

::: answer chk:ajac-abel
1. $\wp$ è pari di grado $2$. Quindi $\wp^*[t] = [z] + [-z]$ per qualche $z$, e la somma di questi punti è $0$ per ogni $t$.
2. Gli integrali $\int_X \eta \wedge \omega$ sono $2 \pi i$ volte $\sum_{k \geq 1} \int_{\gamma_k} \omega$. Questi sono periodi, ma possono non essere $0$. Allora non esiste $G$ con $\bar\partial G = \eta$.
3. $f$ ha un polo, di ordine $2$, quindi il suo grado è $2$. Per $g \geq 2$ la superficie $X$ è iperellittica, e $p$ e $q$ sono punti di ramificazione di $f$.
:::

::: answer chk:ajac-inversion
1. $T^3 - 3T^2 + 3T - 1 = (T - 1)^3$, quindi è $3 \cdot 1$, il punto $1$ tre volte. L'applicazione non è iniettiva vicino a $(1, 1, 1)$, poiché $(1 + \varepsilon, 1, 1)$ e $(1, 1 + \varepsilon, 1)$ hanno la stessa immagine.
2. $E$ può non essere effettivo. Il teorema di Riemann-Roch lo sostituisce con un divisore effettivo nella stessa classe.
3. $A_2(D) = 0$ significa $D \sim 2 \infty$, per il @thm:ajac-abel. $2 \infty$ è un divisore canonico. Quindi le soluzioni sono i divisori $p + \sigma(p)$, tra cui $2 \infty$ e $2 w_k$ per i punti di ramificazione $w_k$.
:::

::: answer chk:ajac-theta
1. Per la @prop:ajac-theta-periodicity con $m = 2$, si ha $\theta(z + 1 + 2\tau, \tau) = e^{-4 \pi i \tau - 4 \pi i z} \, \theta(z, \tau)$.
2. Tutti i termini $e^{\pi i n^2 \tau}$ hanno valore assoluto $1$, quindi non tendono a $0$.
3. $e = \frac{1}{2}(1 + i)$, oppure questo numero più un elemento di $\Lambda$. Per la funzione prendi $a_1 = \frac{1}{2}$, $a_2 = \frac{1}{2} - 1$ e $b_1 = b_2 = 0$, così le somme sono uguali. Per il periodo $1$ i due fattori del numeratore nell'@eq:ajac-theta-quotient coincidono, e $f(z) = \big( \theta(z - \frac{i}{2}, i) / \theta(z - \frac{1}{2}(1 + i), i) \big)^2$.
:::

## Esercizi

::: solution exr:ajac-torus-matrix
1. L'applicazione $z \mapsto z/\omega_1$ è biolomorfa su $\mathbb{C}/(\mathbb{Z} + \tau\mathbb{Z})$ con $\tau = \omega_2/\omega_1$. Per la @prop:ajac-torus-period i cammini $t \mapsto [t\omega_1]$ e $t \mapsto [t\omega_2]$ formano una base canonica, $dz/\omega_1$ è normalizzata e $Z = (\omega_2/\omega_1)$.
2. I periodi di $dz$ lungo $a'$ e $b'$ sono $1 + i$ e $i$, quindi $\tau' = i/(1 + i) = \frac{1}{2}(1 + i)$. Questo è coerente con l'@eq:ajac-change per $p = q = s = 1$ e $r = 0$.
:::

::: solution exr:ajac-torus-intersection
1. $a \cdot a = b \cdot b = 0$ e $a \cdot b = 1 = - b \cdot a$, quindi la bilinearità dà $ps - qr$.
2. $3s - 5r = 1$ ha la soluzione $s = 2$, $r = 1$, quindi $d = a + 2b$.
3. Se $\gcd(p, q) = 1$, esistono $r, s$ con $ps - qr = 1$ e per la @prop:ajac-intersection le classi $pa + qb$ e $ra + sb$ formano una base. Se un primo divide $p$ e $q$, divide il determinante di $pa + qb$ e di ogni altra classe della base $a, b$, quindi il determinante non è $\pm 1$. Il caso $p = q = 0$ è chiaro.
:::

::: solution exr:ajac-sphere
1. $\Omega(\mathbb{P}^1) = 0$, quindi $\operatorname{Jac} \mathbb{P}^1 = \mathbb{C}^0$ è un punto e $A$ è costante.
2. $f(z) = z^2 (z - 1)/(z - i)^3$. All'infinito assume il valore $1$, quindi non ha né zero né polo lì. Tutte le altre soluzioni sono $cf$ con $c \neq 0$.
3. La funzione con divisore $p - q$ esiste, ed è $(z - p)/(z - q)$ per $p$ e $q$ finiti. Ha grado $1$ e per $\mathbb{P}^1$ questo non è una contraddizione. $A$ non è un'immersione nemmeno in questo caso, poiché nessun differenziale olomorfo è diverso da $0$ in $p$.
:::

::: solution exr:ajac-bilinear-check
$\theta \wedge \eta = (ps - qr) \, dz \wedge d\bar z$, quindi il primo membro è $-2i (ps - qr) \operatorname{Im} \tau$. I periodi sono $A(\theta) = p + q$, $B(\theta) = p\tau + q\bar\tau$, $A(\eta) = r + s$ e $B(\eta) = r\tau + s\bar\tau$. Quindi
$$ (p + q)(r\tau + s\bar\tau) - (p\tau + q\bar\tau)(r + s) = ps \, (\bar\tau - \tau) + qr \, (\tau - \bar\tau) = -2i \, (ps - qr) \operatorname{Im} \tau . $$
:::

::: solution exr:ajac-symmetric
1. La parte 2 del @thm:ajac-bilinear per $\omega'_i$ e $\omega'_j$ dice che $\sum_k (\mathcal{A}_{ki} \mathcal{B}_{kj} - \mathcal{B}_{ki} \mathcal{A}_{kj}) = 0$, cioè $\mathcal{A}^{\mathsf T} \mathcal{B} = \mathcal{B}^{\mathsf T} \mathcal{A} = (\mathcal{A}^{\mathsf T} \mathcal{B})^{\mathsf T}$. La matrice $\mathcal{A}$ è invertibile per la @prop:ajac-normalized. Per $M = \mathcal{A}^{-1}$ la matrice $M^{\mathsf T} (\mathcal{A}^{\mathsf T} \mathcal{B}) M = \mathcal{B} \mathcal{A}^{-1}$ è simmetrica.
2. $a'_k \cdot b'_l = - b_k \cdot a_l = \delta_{kl}$ e gli altri prodotti sono $0$. Le classi formano una base. Per i differenziali normalizzati vecchi le nuove matrici sono $\mathcal{A}' = Z$ e $\mathcal{B}' = -I$. Quindi la nuova matrice dei periodi è $\mathcal{B}' \mathcal{A}'^{-1} = -Z^{-1}$.
:::

::: solution exr:ajac-torus-inverse
1. Un cammino chiuso su $X$ corrisponde a un cammino chiuso su $\mathbb{C}/\Lambda$, e l'integrale di $\omega$ è l'integrale di $dz$. Quindi i periodi di $\omega$ sono gli elementi di $\Lambda$. Per $p = \psi([z])$ prendi l'immagine di un cammino da $[0]$ a $[z]$. Allora $A(p) = [z]$, quindi $A = \psi^{-1}$.
2. La funzione $f = y - mx - c$ ha un solo polo, in $\infty$, di ordine $3$. I suoi zeri sono $p, q, r$ con la loro molteplicità, quindi $\operatorname{div} f = p + q + r - 3 \infty$. Per il @thm:ajac-abel, $A(p) + A(q) + A(r) = 3 A(\infty) = 0$.
:::

::: solution exr:ajac-sym-sphere
1. I tre numeri sono i coefficienti di $(aS + bT)(cS + dT)$. Ogni forma non nulla $\alpha S^2 + \beta ST + \gamma T^2$ su $\mathbb{C}$ è un prodotto di due forme lineari, unico a meno dell'ordine e di fattori costanti. Quindi l'applicazione è ben definita e biiettiva. Sulle coppie di punti finiti $(z_1 : 1), (z_2 : 1)$ è $(z_1 z_2 : z_1 + z_2 : 1)$. I numeri $s_1 = z_1 + z_2$ e $s_2 = z_1 z_2$ sono le coordinate della carta @eq:ajac-symmetric-chart e anche le coordinate affini di $\mathbb{P}^2$, quindi l'applicazione è biolomorfa lì. Per un'altra coppia scegli un'applicazione lineare invertibile di $\mathbb{C}^2$ che renda tutti e due i punti finiti. Agisce sui coefficienti delle forme quadratiche mediante un'applicazione lineare invertibile, quindi agisce su $\mathbb{P}^2$ mediante un'applicazione biolomorfa, e si applica il primo caso.
2. La diagonale va nelle forme che sono quadrati. Questa è la conica $\beta^2 = 4 \alpha\gamma$. Per un punto fissato $(a : b)$ l'immagine è lineare in $(c, d)$, quindi è una retta. Incontra la conica solo nell'immagine di $2 (a : b)$, quindi è una retta tangente.
:::

::: solution exr:ajac-theta-heat
1. Per $\operatorname{Im} \tau \geq \lambda > 0$ il termine di indice $n$ ha valore assoluto al più $e^{- \pi \lambda n^2 + 2 \pi |n| |\operatorname{Im} z|}$. La somma di questi numeri è finita. Quindi la serie converge uniformemente su ogni semipiano $\operatorname{Im} \tau \geq \lambda$ e il limite è olomorfo.
2. I limiti uniformi locali di funzioni olomorfe possono essere derivati termine per termine. Sul termine $e^{\pi i n^2 \tau + 2 \pi i n z}$ l'operatore $\partial/\partial\tau$ è la moltiplicazione per $\pi i n^2$, e $\partial^2/\partial z^2$ è la moltiplicazione per $-4 \pi^2 n^2 = 4 \pi i \cdot \pi i n^2$.
:::

::: solution exr:ajac-involution
1. Per $c \in \mathbb{C}$ la funzione $x - c$ ha divisore $p + \sigma(p) - \infty_1 - \infty_2$, dove $p$ è un punto sopra $c$. Per il @thm:ajac-abel, $A(p) + A(\sigma(p)) = A(\infty_1) + A(\infty_2)$ per ogni $p$ con $x$ finito. Per $p = \infty_1$ vale poiché $\sigma(\infty_1) = \infty_2$.
2. Sia $w$ il punto base. Allora $A(w) + A(\sigma(w)) = 0$, quindi la costante è $0$. Un punto di ramificazione $w_k$ è fisso per $\sigma$, quindi $2A(w_k) = 0$. Le immagini sono diverse per il @thm:ajac-embedding. La funzione $y$ ha divisore $\sum_k w_k - (g + 1)(\infty_1 + \infty_2)$, e $A(\infty_1) + A(\infty_2) = 0$, quindi $\sum_k A(w_k) = 0$.
:::

::: solution exr:ajac-fibres
1. La funzione $x - c$ ha divisore $p + \sigma(p) - 2\infty$, quindi $A(p) + A(\sigma(p)) = 0$. Viceversa, $A(p) + A(q) = 0$ dà $A(q) = A(\sigma(p))$ e $A$ è iniettiva.
2. Per il @thm:ajac-inversion esiste un $D$ di questo tipo. Sia $D \neq D'$ con la stessa immagine. Per la @prop:ajac-classes un $\omega \in \Omega(X)$ non nullo si annulla su $D$. Poiché $\deg D = 2 = \deg K$, $D = \operatorname{div} \omega$ è canonico. Lo è anche $2\infty = \operatorname{div}(dx/y)$ e $A_2(D) = A_2(2\infty) = 0$. Questo è escluso per $x \neq 0$. Il divisore di $-x$ è $\sigma(p) + \sigma(q)$.
:::

::: solution exr:ajac-cut-open
1. $P$ è convesso e $\kappa^* \theta$ è chiusa in un intorno di $P$, che possiamo supporre convesso, quindi lì $\kappa^* \theta = dF$. Le curve hanno area $0$ in $X$, quindi $\int_X \theta \wedge \eta$ è l'integrale di $dF \wedge \kappa^* \eta = d(F \kappa^* \eta)$ su $P$. Il teorema di Stokes sul poligono dà l'integrale su $\partial P$, in senso antiorario.
2. Sia $x$ su $a_i$ e $x'$ su $a_i^{-1}$ con la stessa immagine. Allora $F(x') - F(x)$ è l'integrale di $\kappa^* \theta$ lungo il bordo da $x$ a $x'$. Il resto di $a_i$ dopo $x$ e la parte di $a_i^{-1}$ prima di $x'$ si cancellano, quindi $F(x') - F(x) = B_i(\theta)$. I due lati danno
$$ \int_{a_i} F \eta - \int_{a_i} (F + B_i(\theta)) \, \eta = - B_i(\theta) A_i(\eta) . $$
Per $y$ su $b_i$ e $y'$ su $b_i^{-1}$ il cammino da $y$ a $y'$ contiene tutto $a_i^{-1}$, quindi $F(y') - F(y) = - A_i(\theta)$. I due lati danno $A_i(\theta) B_i(\eta)$. Somma su $i$.
:::

::: solution exr:ajac-reciprocity
1. Per il @thm:hodg-singularities esiste un differenziale con questi poli e questi residui. Sottrai $\sum_i r_i \omega_i$, dove $r_i$ è il suo integrale lungo $a_i$. La differenza di due soluzioni è olomorfa con tutti gli $A$-periodi nulli, quindi è $0$ per la @prop:ajac-normalized.
2. Sia $\kappa^* \omega_i = dF_i$ su $P$, e scrivi $\theta = \theta_{pq}$. Sul bordo $\theta$ è liscia, e il calcolo nella parte 2 dell'@exr:ajac-cut-open usa solo il bordo. Per la coppia $\omega_i, \theta$ dà
$$ \int_{\partial P} F_i \, \kappa^* \theta = \sum_j \Big( \delta_{ij} \int_{b_j} \theta - Z_{ji} \int_{a_j} \theta \Big) = \int_{b_i} \theta . $$
All'interno $F_i \theta$ è un differenziale meromorfo con i poli $p$ e $q$ e i residui $F_i(p)$ e $-F_i(q)$. Per il teorema di Stokes l'integrale sul bordo è $2 \pi i (F_i(p) - F_i(q)) = 2 \pi i \int_q^p \omega_i$.
3. Sia $\Theta = \sum_k \theta_{p_k q_k}$. Poiché $A(D) = 0$, esistono interi $m_i, n_i$ tali che $\sum_k \int_{q_k}^{p_k} \omega_i = m_i + \sum_j Z_{ij} n_j$ per ogni $i$. Poni $\Theta' = \Theta - 2 \pi i \sum_j n_j \omega_j$. Allora
$$ \int_{a_i} \Theta' = - 2 \pi i \, n_i , \qquad \int_{b_i} \Theta' = 2 \pi i \Big( m_i + \sum_j Z_{ij} n_j \Big) - 2 \pi i \sum_j n_j Z_{ij} = 2 \pi i \, m_i . $$
Il poligono $P$ privato dei poli si può deformare nel suo bordo insieme a piccole circonferenze attorno ai poli, unite al bordo mediante segmenti. Quindi ogni cammino chiuso che evita i poli è omologo a una somma di curve $a_i, b_i$ e piccole circonferenze. I residui di $\Theta'$ sono interi, quindi il suo integrale lungo ogni cammino chiuso sta in $2 \pi i \mathbb{Z}$. Allora $f = \exp \int \Theta'$ è ben definito lontano dai poli, e $df/f = \Theta'$. Vicino a un polo con residuo $n$ e una carta $z$, $f = z^n u$ con $u$ olomorfa e non nulla. In tutti gli altri punti $f$ è olomorfa e non nulla. Quindi $\operatorname{div} f = D$.
:::

::: solution exr:ajac-necessity
1. Vicino a un punto $p$ sia $f$ sia $\psi$ sono uguali a $z^{D(p)}$ per una funzione liscia senza zeri. Quindi $u$ si estende. Localmente $du/u = d \log u$ è chiusa. Per un cammino chiuso $c$ l'integrale $\int_c du/u = \int_{u \circ c} dw/w$ è $2 \pi i$ per un numero di avvolgimento attorno a $0$.
2. $\omega$ ha tipo $(1, 0)$, quindi conta solo la parte di tipo $(0, 1)$ di $du/u$. Poiché $\bar\partial f = 0$, questa parte è $-\bar\partial\psi/\psi$. Ora usa l'@eq:ajac-weak-integral.
3. La forma $\theta = \frac{1}{2 \pi i} du/u$ ha periodi interi. Poni $c = \sum_j (A_j(\theta) \, b_j - B_j(\theta) \, a_j)$. Per il @thm:ajac-bilinear, $\int_X \theta \wedge \omega = \int_c \omega$. Con la parte 2, $\sum_k \int_{\gamma_k} \omega = - \int_c \omega$ per ogni $\omega$, quindi $A(D) = 0$ per l'@eq:ajac-chain.
:::

::: solution exr:ajac-inversion-two
1. Sia $p = (x_1, y_1)$ e $q = (x_2, y_2)$ con $x_1 \neq x_2$ e $y_1 y_2 \neq 0$. Usando $x$ come carta in tutti e due i punti, la derivata di $A_2$ per $\omega_1 = dx/y$, $\omega_2 = x \, dx/y$ ha righe $(1/y_1, x_1/y_1)$ e $(1/y_2, x_2/y_2)$. Il suo determinante è $(x_2 - x_1)/(y_1 y_2) \neq 0$. Per il @thm:inverse-function, $H$ contiene un insieme aperto. Poiché $\sigma^* \omega_j = - \omega_j$ e $\sigma(\infty) = \infty$, si ha $-A(p) = A(\sigma(p))$, quindi $-H = H$.
2. Sia $u$ il polinomio di grado al più $3$ tale che $u(x(p_i)) = y(p_i)$ per $i = 1, \dots, 4$. La funzione $y - u(x)$ non è $0$. Il suo unico polo è $\infty$, di ordine al più $6$, poiché $y$ ha ordine $5$ e $x$ ha ordine $2$ in quel punto. Quindi il suo divisore è $p_1 + \dots + p_4 + r_1 + r_2 - 6\infty$, dove $r_1, r_2$ possono essere $\infty$. Per la necessità nel @thm:ajac-abel, $A(p_1) + \dots + A(p_4) = - A(r_1) - A(r_2) = A_2(\sigma(r_1) + \sigma(r_2)) \in H$.
3. Gli elenchi $(p_1, \dots, p_4)$ della parte 2 sono densi in $X^4$, la somma è continua e $H$ è compatto, quindi è chiuso. Quindi $A(p_1) + \dots + A(p_4) \in H$ per tutti gli elenchi, cioè $H + H \subseteq H$. Inoltre $0 = A_2(2\infty) \in H$ e $-H = H$. Quindi $H$ è un sottogruppo. Contiene un insieme aperto, quindi è aperto, e anche le sue classi laterali sono aperte. $\operatorname{Jac} X$ è connesso, quindi $H = \operatorname{Jac} X$.
:::

::: solution exr:ajac-jacobi
1. Le $(N + 1)^3$ somme $\sum_i n_i v_i$ con $0 \leq n_i \leq N$ sono diverse e stanno in un disco di raggio $CN$, dove $C = \sum_i |v_i|$. Copri il disco con $4N^2$ quadrati di lato $C$ e dividi ognuno in $M^2$ quadrati uguali, dove $M^2 \leq N/5 < (M + 1)^2$. Sono meno di $(N + 1)^3$ quadrati, quindi due somme stanno in uno di essi. La loro differenza è un periodo non nullo di lunghezza al più $2C/M$, che tende a $0$. Quindi esistono periodi non nulli $w_n \to 0$. Se $f$ è olomorfa in $z_0$, allora $f(z_0 + w_n) = f(z_0)$ per ogni $n$ abbastanza grande, e $f$ è costante per il teorema d'identità.
2. Per l'@ex:ajac-fifth-periods i periodi sono $P_1 \mathbb{Z}[\zeta]$ con $P_1 \neq 0$. L'anello $\mathbb{Z}[\zeta]$ contiene $\zeta + \zeta^{-1} = \frac{1}{2}(\sqrt{5} - 1)$, che è irrazionale. Quindi contiene un sottoinsieme denso $S$ di $\mathbb{R}$, e $S + \zeta S$ è denso in $\mathbb{R} + \zeta\mathbb{R} = \mathbb{C}$.
3. $U$ è aperto, poiché $A(X)$ è compatto e quindi chiuso. Sia $(u, v) \in U$ e $D = p_1 + p_2$. Questo divisore è unico per l'@exr:ajac-fibres, poiché $0 = A(\infty)$ è escluso. Nessuno dei due punti è $\infty$, e $p_2 \neq \sigma(p_1)$. Mostriamo che $A_2$ ha una derivata invertibile in $D$. Se $p_1 \neq p_2$, un vettore nel nucleo, come nel Passo 2 del @thm:ajac-inversion, è una forma $\omega = t_1 \omega_1 + t_2 \omega_2$ con zeri in $p_1$ e $p_2$. Se $p_1 = p_2$, sia $\omega_j = (h_{j0} + h_{j1} z + \cdots) \, dz$ in una carta $z$. Nelle coordinate $s_1, s_2$ la componente $j$ di $A_2$ è $h_{j0} s_1 + \frac{1}{2} h_{j1} (s_1^2 - 2s_2) + \cdots$, e i termini omessi hanno derivata $0$ in $s = 0$. Quindi la derivata ha righe $(h_{j0}, -h_{j1})$, e una relazione tra loro è una forma $\omega$ con uno zero di ordine almeno $2$ in $p_1$. In tutti e due i casi $\omega \neq 0$ darebbe $D = \operatorname{div} \omega$, un divisore canonico con $A_2(D) = 0$. Questo è escluso. Quindi $A_2$ ha un'inversa olomorfa vicino a $(u, v) \bmod \Lambda$ (@thm:inverse-function), che dà i divisori vicino a $D$. Per l'@eq:ajac-power-sum con $F = x$ e $F = x^2$ le somme $x(p_1) + x(p_2)$ e $x(p_1)^2 + x(p_2)^2$ sono funzioni olomorfe del divisore, e lo è anche il prodotto $x(p_1) \, x(p_2)$. Le funzioni dipendono solo dalla classe di $(u, v)$, quindi sono invarianti per $\Lambda$.
:::

::: solution exr:ajac-riemann-zeros
Siano $\varepsilon_i$ i versori di $\mathbb{C}^g$ e poni $d\Theta/\Theta = \beta$.

1. Per l'@exr:ajac-cut-open con $\theta = \omega_j$: se $x$ su $a_i$ e $x'$ su $a_i^{-1}$ hanno la stessa immagine, allora $F(x') = F(x) + Z\varepsilon_i$. Se $y$ su $b_i$ e $y'$ su $b_i^{-1}$ hanno la stessa immagine, allora $F(y') = F(y) - \varepsilon_i$. Per la @prop:ajac-theta-periodicity,
$$ \Theta(x') = e^{- \pi i Z_{ii} - 2 \pi i (F_i(x) - e_i)} \, \Theta(x) , \qquad \Theta(y') = \Theta(y) . $$
Quindi $\beta(x') = \beta(x) - 2 \pi i \, dF_i(x)$ e $\beta(y') = \beta(y)$.
2. $\Theta$ è olomorfa rispetto alla struttura complessa di $X$, e $\beta$ ha un polo semplice in ogni zero, con l'ordine come residuo. Quindi $\int_{\partial P} \beta$ è $2 \pi i$ volte il numero degli zeri. I lati $b_i$ e $b_i^{-1}$ si cancellano. I lati $a_i$ e $a_i^{-1}$ danno $2 \pi i \int_{a_i} dF_i = 2 \pi i$. La somma su $i$ è $2 \pi i g$.
3. Per i residui di $F_j \beta$, $2 \pi i \sum_k F_j(w_k) = \int_{\partial P} F_j \beta$. Poni $n_i = \frac{1}{2 \pi i} \int_{a_i} \beta$. Questo è un numero intero, poiché $F$ varia di $\varepsilon_i$ lungo $a_i$, così che $\Theta$ assume lo stesso valore alle due estremità. I lati $a_i$ e $a_i^{-1}$ danno
$$ \int_{a_i} \big( F_j \beta - (F_j + Z_{ij})(\beta - 2 \pi i \, dF_i) \big) = 2 \pi i \Big( \int_{a_i} F_j \, dF_i - Z_{ij} n_i + Z_{ij} \Big) . $$
I lati $b_i$ e $b_i^{-1}$ danno $\delta_{ij} \int_{b_i} \beta$. Sia $y_j$ il primo punto del lato $b_j$. Lungo $b_j$ il vettore $F$ varia di $Z\varepsilon_j$, quindi $\int_{b_j} \beta = - \pi i Z_{jj} - 2 \pi i (F_j(y_j) - e_j) + 2 \pi i \, n'_j$ con un intero $n'_j$. Quindi
$$ \sum_k F_j(w_k) = e_j + \kappa_{0, j} + n'_j + \sum_i Z_{ji} (1 - n_i) , \qquad \kappa_{0, j} = \sum_i \int_{a_i} F_j \, dF_i - \tfrac{1}{2} Z_{jj} - F_j(y_j) . $$
Gli ultimi due termini della prima formula formano un vettore in $\Lambda$, e $\kappa_0$ non dipende da $e$.
:::

::: solution exr:ajac-compute
1. Con sei cifre
$$ Z = \begin{pmatrix} -0.333333 + 0.942809 \, i & -0.333333 - 0.471405 \, i \\ -0.333333 - 0.471405 \, i & 0.666667 + 0.942809 \, i \end{pmatrix} , $$
il che suggerisce $\frac{1}{3} \left( \begin{smallmatrix} -1 + 2\sqrt{2} \, i & -1 - \sqrt{2} \, i \\ -1 - \sqrt{2} \, i & 2 + 2\sqrt{2} \, i \end{smallmatrix} \right)$. La matrice è simmetrica e $\operatorname{Im} Z$ ha autovalori $\frac{1}{3}\sqrt{2}$ e $\sqrt{2}$.
2. L'errore più grande su un elemento è circa $7 \cdot 10^{-4}$, $4 \cdot 10^{-7}$, $3 \cdot 10^{-10}$ e $2 \cdot 10^{-13}$. Otto nodi in più lo dividono per più di $1000$, quindi l'errore decresce geometricamente.
3. Sei valori sono $0$, entro l'arrotondamento. Sono i punti per cui $p^{\mathsf T} q$ è dispari. L'accoppiamento di $n$ con $-q - n$ mostra, come nella @prop:ajac-theta-zero, che questi sei valori sono esattamente $0$.
:::

::: solution exr:ajac-lean
Il primo lemma sostituisce la derivata di $\wp$ con la funzione che Mathlib chiama `derivWeierstrassP`, e il secondo è l'equazione differenziale.

```lean
import Mathlib.Analysis.SpecialFunctions.Elliptic.Weierstrass

example (L : PeriodPair) (z : ℂ) (hz : z ∉ L.lattice) :
    deriv L.weierstrassP z ^ 2 =
      4 * L.weierstrassP z ^ 3 - L.g₂ * L.weierstrassP z - L.g₃ := by
  rw [L.deriv_weierstrassP, L.derivWeierstrassP_sq z hz]
```
:::
