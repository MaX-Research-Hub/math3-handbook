---
title: Soluzioni
source: content/G17-geometric-group-theory/03-growth/solutions.md
source_hash: "b5cb8c54"
translator: agent
reviewed_by: ""
---

## Controlla se hai capito

::: answer chk:grow-opening
1. Per $H(\mathbb{Z})$ ottieni $\log_2 \frac{1793}{135} = 3.73$, e per $F_2$ ottieni $\log_2 \frac{13121}{161} = 6.35$. Il numero per $F_2$ cresce senza limite, poiché $b(2n)/b(n)$ è circa $3^n$. Quello per $H(\mathbb{Z})$ tende a $4$.
2. Sì. Ogni elemento ha una parola ridotta di lunghezza al più $n$. Ci sono al più $4 \cdot 3^{k-1}$ parole ridotte di lunghezza $k \geq 1$, poiché una lettera non è seguita dal suo inverso.
:::

::: answer chk:grow-functions
1. $n^2$ e $5n^2 + 1$ hanno lo stesso tipo. Lo stesso vale per $2^n$ e $n^2 2^n$, poiché $n^2 2^n \leq 2^{3n}$. Il tipo di $n^2 \log(n + 1)$ è diverso da questi due: diviso per $n^2$ non è limitato, ed è minore di $2^n$.
2. Può essere minore, poiché il tasso è l'estremo inferiore dei numeri $b(n)^{1/n}$. Per questo motivo non può essere maggiore.
3. Sì, per la @prop:grow-invariant. Da $b_G(n) \leq C \, b_H(Cn)$ ottieni $\omega_G \leq \omega_H^C$, quindi $\omega_H > 1$.
:::

::: answer chk:grow-nilpotent
1. Due lettere $x$ spostano due lettere $y$. Ci sono quindi $4$ scambi, e $y^2x^2 = x^2y^2z^{-4}$.
2. Qui $r_1 = 3$ e $r_2 = 1$, quindi $D = 5$. Per la dimostrazione prendi i generatori di tutti e due i fattori. La palla di raggio $2n$ contiene tutti gli $(h, k)$ con $|h| \leq n$ e $|k| \leq n$, e la palla di raggio $n$ contiene solo questi elementi. Quindi $b(n) \leq b_H(n)(2n + 1)$ e $b(2n) \geq b_H(n)(2n + 1)$. Per la @prop:grow-heisenberg il tipo è $n^4 \cdot n = n^5$.
3. Le lettere di peso superiore a $c$ sono $1$, e le cancelliamo. In altri gruppi gli scambi producono nuove lettere di ogni peso, e l'ordinamento non termina con una potenza fissa di $n$.
:::

::: answer chk:grow-solvable
1. La dimostrazione usa $y_i = x^i y x^{-i} = yz^i$. Da $y_1 = y_0z$ e $y_2 = y_0z^2$ ottieni $y_2 = y_1 y_0^{-1} y_1$. Quindi $m = 2$, e $y_0, y_1$ generano tutti gli $y_i$ con $i \geq 0$.
2. Per il @lem:grow-kronecker $\lambda$ sarebbe una radice dell'unità. Allora $\lambda + \bar\lambda = \frac65$ sarebbe una somma di due radici dell'unità, quindi sarebbe una radice di un polinomio a coefficienti interi con coefficiente direttore $1$. Un numero razionale di questo tipo è un intero.
3. Sia $\pi$ che manda $t$ in $1$ e $a$ in $0$. Per la @prop:wmet-bs-normal il nucleo è formato dalle applicazioni $u \mapsto u + d$ con $d \in \mathbb{Z}[\frac12]$. Solo un numero finito di questi $d$ ha un denominatore comune $2^i$, quindi non generano il gruppo. Per il @lem:grow-milnor la crescita non è subesponenziale.
:::

::: answer chk:grow-harmonic
1. $p^2 + q^2$ non è armonica: la media dei quattro vicini è maggiore di $1$. $p^3 - 3pq^2$ è armonica. La media di $(p \pm 1)^3$ è $p^3 + 3p$, quindi il primo termine aumenta di $\frac12 \cdot 3p$, e il secondo varia di $-3p \cdot \frac12$.
2. Solo quelle costanti, per il @lem:grow-maximum, poiché i valori sono finiti.
3. No. Su $H(\mathbb{Z})$ la funzione $u = pr$ è armonica: i due vicini nella direzione di $x$ hanno media $pr$, e lo stesso vale per i due nella direzione di $y$. Ma $u(gy) = p(r + p) = pr + p^2$, e $p^2$ non è armonica. Per un gruppo abeliano la risposta è sì.
:::

::: answer chk:grow-kleiner
1. $m = 0$ e il primo membro è $1 + 0 + 1 = 2$. A destra $|\nabla f|^2 = 2$ in ogni punto, quindi il membro è $2 \cdot 1 \cdot \frac53 \cdot 10 = \frac{100}{3}$.
2. Prendi $f(x) = (-1)^x$ e $R = 1$. Il primo membro è $3 \cdot 8 = 24$, e quello di destra è $2 \cdot 7 = 14$. Questa $f$ non è armonica, poiché la media dei vicini di $x$ è $-f(x)$.
3. La funzione $b$ può crescere lentamente per un lungo periodo e poi rapidamente. L'ipotesi limita solo il prodotto di molti quozienti $b(8r)/b(r)$. Quindi limita la maggior parte di loro, non ognuno.
:::

::: answer chk:grow-unitary
1. Per $90°$ ottieni $\sin \frac{\gamma}{4} = \frac12$, quindi $\gamma = 120°$. Per $180°$ ottieni $\sin \frac{\gamma}{4} = 1$, quindi $\gamma = 360°$ e $[g, h] = 1$. Due mezzi giri attorno ad assi perpendicolari commutano.
2. $H(\mathbb{Z})$ ha crescita polinomiale, quindi per il @thm:grow-unitary un sottogruppo così sarebbe virtualmente abeliano. Ma $H(\mathbb{Z})$ non lo è. Un sottogruppo di indice finito contiene $x^m$ e $y^m$ per qualche $m \geq 1$, e $[x^m, y^m] = z^{m^2} \neq 1$.
3. $q = 2^2 - 1 = 3$, e ogni $\epsilon$ con $0 < \epsilon \leq \frac{1}{48}$. L'altra condizione è $\epsilon < 2 \sin \frac{\pi}{2} = 2$.
:::

::: answer chk:grow-gromov
1. Per l'@ex:grow-harmonic $V$ ha dimensione $2$, con le classi di $p$ e $q$ come base. Una traslazione le cambia di una costante, quindi $\Phi$ è banale e $G' = G$. Se $F = \alpha p + \beta q$, allora $c(g) = F(g)$.
2. L'esistenza di $F$: il @thm:grow-harmonic-exists richiede crescita subesponenziale. Il gruppo $F_2$ ha funzioni armoniche lipschitziane, per esempio i suoi omomorfismi in $\mathbb{R}$. Ma il @thm:grow-kleiner non si applica ad esse, poiché le palle crescono più in fretta di ogni potenza di $n$.
3. Nessun sottogruppo di indice finito di $G$ si proietta su tutto $\mathbb{Z}$, poiché il lemma richiede $d \geq 1$. Infatti $G$ è finito, poiché un gruppo infinito ha $b(n) \geq n + 1$.
:::

::: answer chk:grow-intermediate
1. $b(110) = 1\,c(10) = 11\,d(0) = 110$. Poi, $b(010) = 0\,a(10) = 000$, quindi $a(b(010)) = 100$. Infine, $abab = (c, a)(a, c) = (ca, ac)$.
2. La parola $adadadad$ ha un numero pari di lettere $a$. Poiché $ada \cdot d = (b, 1)(1, b)$, le sue parti sono $bb$ e $bb$. Tutte e due si riducono alla parola vuota, quindi la risposta è sì.
3. Per $b = (a, c)$ la somma è $2$, per $d = (1, b)$ è $1$, e per $abab = (ca, ac)$ è $4$. Le lunghezze sono $1$, $1$ e $4$. Una parola con sole lettere $a$ e $b$ non si accorcia in un passo, poiché ogni $b$ produce due lettere. Solo una lettera $d$ aiuta, e può arrivare tardi: $b$ produce $c$, poi $c$ produce $d$, e $d$ produce $1$ e $b$.
:::

## Esercizi

::: solution exr:grow-line-dihedral
In $\mathbb{Z}$ la palla è formata dagli interi da $-n$ a $n$, quindi $b(n) = 2n + 1$. In $\mathbb{Z}/2 * \mathbb{Z}/2$ ogni elemento ha esattamente una parola in cui i due generatori si alternano. Per ogni lunghezza $k \geq 1$ ci sono due queste parole, poiché la prima lettera decide. Quindi di nuovo $b(n) = 1 + 2n$.
:::

::: solution exr:grow-free-times-z
Un elemento $(g, z^j)$ ha lunghezza $|g| + |j|$. Con $b_{F_2}(m) = 2 \cdot 3^m - 1$ si ottiene
$$ b(n) = \sum_{|j| \leq n} \big( 2 \cdot 3^{n - |j|} - 1 \big) = 2 \Big( 3^n + 2 \cdot \frac{3^n - 1}{2} \Big) - (2n + 1) = 4 \cdot 3^n - 2n - 3 . $$
Per $n = 1$ ottieni $7$, come deve essere. La radice $n$-esima tende a $3$, quindi il tasso è $3$.
:::

::: solution exr:grow-short-ball
Se esiste un elemento di lunghezza $k \geq 1$, allora una parola più corta per esso, senza l'ultima lettera, dà un elemento di lunghezza $k - 1$. Supponi che ogni sfera di raggio $0, 1, \dots, n$ contenga un elemento. Allora $b(n) \geq n + 1$, contro l'ipotesi. Quindi la sfera di qualche raggio $k \leq n$ è vuota. Allora anche tutte le sfere più grandi sono vuote, e $G = B(k)$ è finito.
:::

::: solution exr:grow-harmonic-line
Per $S = \{ \pm 1 \}$ l'equazione è $f(x + 1) - f(x) = f(x) - f(x - 1)$. Quindi la differenza è una costante $\beta$, e $f(x) = \alpha + \beta x$. Tutte queste funzioni sono lipschitziane.

Per $S = \{ \pm 1, \pm 2 \}$ l'equazione è $f(x + 2) + f(x + 1) - 4f(x) + f(x - 1) + f(x - 2) = 0$. Quattro valori contigui determinano $f$, quindi le soluzioni hanno dimensione $4$. La funzione $\mu^x$ è una soluzione esattamente quando
$$ \mu^4 + \mu^3 - 4\mu^2 + \mu + 1 = (\mu - 1)^2 (\mu^2 + 3\mu + 1) = 0 . $$
Quindi le funzioni armoniche sono $\alpha + \beta x + \gamma \mu^x + \delta \mu^{-x}$ con $\mu = \frac{-3 + \sqrt5}{2}$. Queste quattro funzioni sono soluzioni e sono linearmente indipendenti. Poiché $|\mu| < 1$, gli ultimi due termini non sono lipschitziani per $\gamma \neq 0$ o $\delta \neq 0$: uno di essi cresce come $|\mu|^{-|x|}$ in una direzione. Quindi quelle lipschitziane sono di nuovo le $\alpha + \beta x$.
:::

::: solution exr:grow-z3-spheres
Per un punto $(p, q, r)$ con $|p| + |q| + |r| = n$ fissa $r$. Se $|r| = n$, allora $p = q = 0$. Se $|r| = n - j$ con $1 \leq j \leq n$, ci sono $4j$ coppie $(p, q)$. Il valore $r = 0$ compare una volta, e gli altri due volte. Quindi il numero è
$$ 2 + 4n + 2 \sum_{j=1}^{n-1} 4j = 2 + 4n + 4n(n - 1) = 4n^2 + 2 . $$
La somma sulle sfere è
$$ b(n) = 1 + 2n + 4 \cdot \frac{n(n + 1)(2n + 1)}{6} = \frac{(2n + 1)(3 + 2n^2 + 2n)}{3} . $$
:::

::: solution exr:grow-free-subgroup
Sia $L \geq 1$ almeno $|x|$ e $|y|$. Ci sono $2^m$ parole di lunghezza $m$ in $x$ e $y$. Danno elementi distinti di lunghezza al più $Lm$, quindi $b(Lm) \geq 2^m$. La radice di ordine $Lm$ dà $\omega \geq 2^{1/L} > 1$. Se $x$ e $y$ sono generatori liberi di un sottogruppo libero, allora due parole diverse senza inversi sono due parole ridotte diverse. Quindi danno elementi distinti, e si applica la prima parte.
:::

::: solution exr:grow-bs
Per $\epsilon_0, \dots, \epsilon_n \in \{ 0, 1 \}$ prendi l'elemento $a^{\epsilon_0} t \, a^{\epsilon_1} t \cdots a^{\epsilon_n} t$. La sua lunghezza è al più $2n + 2$. L'ultima lettera agisce per prima su $u$. Quindi la sua applicazione è
$$ u \mapsto \epsilon_0 + 2(\epsilon_1 + 2(\epsilon_2 + \dots + 2(\epsilon_n + 2u) \cdots )) = 2^{n+1}u + \sum_{i=0}^{n} \epsilon_i 2^i . $$
Un numero ha una sola espansione binaria, quindi le $2^{n+1}$ applicazioni sono diverse. Per la @prop:wmet-bs-normal gli elementi sono distinti. Quindi $b(2n + 2) \geq 2^{n+1}$.
:::

::: solution exr:grow-bounded-harmonic
Sia $s \in S$. La funzione $u(x) = f(x + s) - f(x)$ è armonica, poiché $\mathbb{Z}^2$ è abeliano, ed è limitata. Sia $M$ il suo estremo superiore, e scegli punti $x_k$ con $u(x_k) \to M$. Le funzioni $f_k(x) = f(x_k + x)$ sono armoniche con la stessa maggiorazione di $f$. Come nel Passo 3 della dimostrazione del @thm:grow-harmonic-exists, una sottosuccessione converge in ogni punto a una funzione armonica $F$, anch'essa limitata. Si ha $F(x + s) - F(x) \leq M$ per ogni $x$, e per $x = 0$ c'è uguaglianza. Per il @lem:grow-maximum la funzione armonica $F(x + s) - F(x)$ è costante, quindi è $M$. Allora $F(js) = F(0) + jM$ per ogni $j \geq 1$. Poiché $F$ è limitata, $M = 0$.

Quindi $f(x + s) \leq f(x)$ per ogni $x$ e ogni $s \in S$. Sostituendo $x + s$ e $-s$ al posto di $x$ e $s$ ottieni $f(x) \leq f(x + s)$. Quindi $f$ è costante.
:::

::: solution exr:grow-one-sequence
Di' che $G$ ha la proprietà $P(d)$ se esiste $C$ tale che $b(n) \leq Cn^d$ per infiniti $n$. Come prima possiamo supporre che $d$ sia un intero.

*La proprietà è ereditaria.* Sia $b_H(n) \leq c \, b_G(cn)$ per ogni $n \geq 1$, e sia $G$ con $P(d)$. Se $b_G(n) \leq Cn^d$ e $n \geq c$, poni $k = \lfloor n/c \rfloor$. Allora $n \leq 2ck$ e $b_H(k) \leq c \, b_G(n) \leq cC(2ck)^d$. Questi $k$ sono infiniti. Quindi per la @prop:grow-invariant $P(d)$ non dipende dai generatori, e passa ai sottogruppi finitamente generati e ai quozienti. Un gruppo con $P(d)$ ha crescita subesponenziale, poiché $b(n)^{1/n}$ ha un limite ed è $1$ lungo una sottosuccessione. Quindi il @thm:grow-harmonic-exists, il @lem:grow-milnor e il @thm:grow-milnor-wolf valgono per esso senza modifiche.

*Il teorema di Kleiner.* Solo il Passo 3 della sua dimostrazione usa la potenza. Sia $b(n) \leq Cn^d$ e $2^J \leq n < 2^{J+1}$. Allora $u_J \leq d(J + 1) + \log_2 C$, e la maggiorazione per gli elementi della matrice di $Q_R$ con $R = 2^J$ dà $v_J \leq (d + 2)J + c'$. Questo vale per infiniti $J$. Sia $w_j$ non decrescente con $w_J \leq eJ + c''$ per questi $J$. La somma di $w_{j+p} - w_j$ su $j_0 \leq j \leq J - p$ è al più $p(w_J - w_{j_0})$, quindi al più $peJ$ più una costante. Per $J$ grande la parte di questi $j$ con $w_{j+p} - w_j > 4p(e + 1)$ è di nuovo meno di $\frac14$. Quindi esiste una scala $j$ con le tre maggiorazioni, con le stesse costanti. Il resto non cambia.

*Il teorema unitario.* Sia $\Gamma$ con $P(d)$ per un intero $d \geq 1$. Per la prima osservazione $\Gamma_\epsilon$ e i suoi quozienti nel Passo 2 la hanno. Nel Passo 5 ci sono infiniti $k$ con $b(k) \leq C'k^d$ per i generatori $S'$. Per $k$ grandi di questo tipo scegli $m$ con $3q \cdot 2^m \leq k < 6q \cdot 2^m$. Allora $2^{(d+1)m} \leq b(k) \leq C'(6q \cdot 2^m)^d$, quindi $2^m \leq C'(6q)^d$. Questo è falso per $m$ grande.

*Il nucleo.* Nel @lem:grow-kernel sia $b_G(k) \leq Ck^d$ con $k \geq 2$, e sia $n = \lfloor k/2 \rfloor$. Allora $(n + 1) \, b_K(n) \leq b_G(2n) \leq b_G(k) \leq C(2n + 1)^d \leq 3^d Cn^d$. Quindi $b_K(n) \leq 3^d C n^{d-1}$ per infiniti $n$, e $K$ ha $P(d - 1)$.

*Il teorema di Gromov.* L'affermazione dell'induzione è che un gruppo finitamente generato con $P(d)$ è virtualmente nilpotente. Per $d = 0$ la funzione $b$ è al più $C$ in infiniti punti. È non decrescente, quindi $G$ è finito. Per $d \geq 1$ i tre passi sono gli stessi, con le quattro parti di cui sopra.
:::

::: solution exr:grow-square-root
*Le parti.* Vale $aca = (d, a)$, $d = (1, b)$, $b = (a, c)$ e $c = (a, d)$. Queste sono le immagini di $a, b, c, d$. Quindi $\sigma$ rispetta i prodotti in tutte e due le parti. La seconda parte di $\sigma(w)$ è $w$, e la prima parte è la parola in cui $a, b, c, d$ sono sostituite da $d, 1, a, a$. Appartiene a $\langle a, d \rangle$. Questo gruppo ha al più $8$ elementi, poiché $a^2 = d^2 = (ad)^4 = 1$, e ne ha $8$ poiché $ad$ ha ordine $4$ e $a$ non è una potenza di $ad$.

*Le lunghezze.* Sia $w$ una parola ridotta di lunghezza al più $n$. Ha al più $\frac12(n + 1)$ lettere $a$, e ognuna di esse diventa tre lettere. Quindi $\sigma(w)$ ha al più $n + (n + 1) = 2n + 1$ lettere.

*La disuguaglianza.* Per ogni $u \in B(n)$ scegli una parola ridotta di lunghezza al più $n$, e sia $\sigma(u) = (x_u, u)$ l'elemento della sua immagine. Per $u, v \in B(n)$ poni
$$ g = \sigma(u) \cdot a \, \sigma(v) \, a = (x_u, u)(v, x_v) = (x_u v, \, u x_v) . $$
La sua lunghezza è al più $2(2n + 1) + 2 = 4n + 4$. Se conosciamo $g$, $x_u$ e $x_v$, allora conosciamo $u$ e $v$. Ci sono $64$ coppie $(x_u, x_v)$. Quindi al più $64$ coppie $(u, v)$ danno lo stesso $g$, e $b(n)^2 \leq 64 \, b(4n + 4)$.

*Il limite.* Sia $\beta(n) = b(n)/64$. Allora $\beta(4n + 4) \geq \beta(n)^2$. Dalla tabella nella @sec:grow-opening $b(7) = 176$, quindi $\beta(7) \geq 2$. Poni $n_0 = 7$ e $n_{i+1} = 4n_i + 4$. Allora $\beta(n_i) \geq 2^{2^i}$, e $n_i + \frac43 = 4^i \cdot \frac{25}{3}$. Per $n \geq 7$ scegli $i$ con $n_i \leq n < n_{i+1}$. Allora $n < 4^{i+1} \cdot \frac{25}{3}$, quindi $2^i > \frac{\sqrt{3n}}{10}$ e
$$ b(n) \geq b(n_i) \geq 2^{2^i} \geq 2^{0.17 \sqrt n} . $$
:::

::: solution exr:grow-abac
Per l'@eq:grow-parts e l'@ex:grow-orders
$$ \begin{aligned} abac &= (c, a)(a, d) = (ca, ad) , \\ abad &= (c, a)(1, b) = (c, ab) , \\ acad &= (d, a)(1, b) = (d, ab) . \end{aligned} $$
L'ordine di una coppia è il minimo comune multiplo dei due ordini. $ca$ è l'inverso di $ac$, quindi ha ordine $8$, e $ad$ ha ordine $4$. Quindi $abac$ ha ordine $8$. Gli ordini di $c$ e $d$ sono $2$, e l'ordine di $ab$ è $16$. Quindi $abad$ e $acad$ hanno ordine $16$.
:::

::: solution exr:grow-linear
Sia $s(j)$ il numero di elementi di lunghezza $j$.

*Una sfera corta.* Ci sono almeno $\frac{n}{2}$ interi $k$ con $\frac{n}{2} < k \leq n$, e la somma dei loro $s(k)$ è al più $b(n) \leq Cn$. Quindi uno di questi $k$ ha $s(k) \leq 2C$. Inoltre $k > \frac{n}{2} \geq 4C^2 \geq 2C$, quindi $s(k) \leq k$.

*Una parola infinita.* Ordina l'insieme $S$. Per ogni $g \in G$ sia $w(g)$ la prima tra le parole più corte per $g$ nell'ordine lessicografico. Se una parte di $w(g)$ potesse essere sostituita da una parola della stessa lunghezza per lo stesso elemento che viene prima, allora $w(g)$ non sarebbe la prima. Quindi ogni parte di $w(g)$ è a sua volta una parola $w(h)$. Ci sono infinite parole $w(g)$, e $S$ è finito. Quindi una qualche prima lettera $s_1$ compare infinite volte, tra queste parole una qualche seconda lettera $s_2$ compare infinite volte, e così via. Questo dà una parola infinita $\xi = s_1s_2s_3 \cdots$ tale che ogni sua parte finita è una parola $w(h)$.

*La parola diventa periodica.* Sia $p(j)$ il numero di parti distinte di lunghezza $j$ in $\xi$. Parti distinte sono parole $w(h)$ di elementi distinti $h$ di lunghezza $j$, quindi $p(k) \leq s(k) \leq k$. Ogni parte può essere prolungata a destra, quindi $p$ è non decrescente. Se $p(1) = 1$, allora $\xi$ ha una sola lettera, ed è periodica con periodo di lunghezza $1$. Se $p(1) \geq 2$, allora $p(j) = p(j + 1)$ per qualche $j < k$, altrimenti $p(k) \geq k + 1$. Per questo $j$ ogni parte di lunghezza $j$ ha una sola lettera che la può seguire. Due delle prime $p(j) + 1$ posizioni in $\xi$ iniziano con la stessa parte di lunghezza $j$, e da lì $\xi$ prosegue allo stesso modo. Quindi $\xi$ termina con $vvv \cdots$ con una parola $v$ di lunghezza $l \leq p(j) \leq p(k) \leq 2C$.

*Il sottogruppo.* Ogni parte di $\xi$ è una parola più corta, quindi $|v^i| = il$ per $i \geq 1$. Quindi $v$ ha ordine infinito. Sia $Z = \langle v \rangle$, e sia $m$ il numero delle classi laterali $Zg$, oppure $m = \infty$. Il grafo con le classi laterali come vertici e i lati da $Zg$ a $Zgs$ è connesso. Quindi c'è una classe laterale per ogni distanza da $Z$ fino alla massima, e almeno $\min(m, \lfloor \frac{n}{2} \rfloor + 1)$ classi laterali hanno distanza al più $\frac{n}{2}$. In ognuna di esse prendi un elemento $g$ con $|g| \leq \frac{n}{2}$. Gli elementi $v^ig$ con $|i| \, l \leq \frac{n}{2}$ sono distinti per $i$ e classi laterali diverse, e appartengono a $B(n)$. Il numero di questi $i$ è $2 \lfloor \frac{n}{2l} \rfloor + 1 \geq \frac{n}{2l} \geq \frac{n}{4C}$. Quindi
$$ \frac{n}{4C} \cdot \min \Big( m, \Big\lfloor \frac{n}{2} \Big\rfloor + 1 \Big) \leq b(n) \leq Cn , $$
e il minimo è al più $4C^2$. Poiché $\lfloor \frac{n}{2} \rfloor + 1 > \frac{n}{2} \geq 4C^2$, il minimo è $m$. Quindi $m \leq 4C^2$.

*Osservazione.* La fonte [@wilkievandendries1984] ha una condizione su una singola sfera e un'altra maggiorazione per l'indice.
:::

::: solution exr:grow-harmonic-dimension
Il numero $E_n(f)$ è il quadrato di una norma derivante da un prodotto scalare su $\mathcal{H}_n$, poiché una funzione con $E_n(f) = 0$ è costante. Per $|y| \leq 2$ l'applicazione lineare $f \mapsto f(y) - f(1)$ su $\mathcal{H}_n$ è il prodotto con un elemento $u_y \in \mathcal{H}_n$. Sia $M$ la matrice simmetrica con elementi $u_y(x) - u_y(1)$, che sono i prodotti di $u_x$ e $u_y$. L'applicazione da $\mathcal{H}_n$ a $\mathbb{R}^{B(2)}$ con coordinate $f(y) - f(1)$ ha come prodotto con la sua aggiunta la matrice $M$. Quindi gli autovalori di $M$ sono i valori di $\sum_{|x| \leq 2}(f(x) - f(1))^2$ lungo direzioni ortogonali con $E_n(f) = 1$, e l'autovalore massimo è il massimo. Una funzione su $B(n)$ che è $0$ sulla sfera è ortogonale a $\mathcal{H}_n$ rispetto a $E_n$. Quindi $u_y$ è la differenza di due soluzioni di equazioni lineari, una sulla palla intera e una con valori $0$ sulla sfera. Il programma trova tutte e due con il metodo del gradiente coniugato.

| | $n = 3$ | $n = 5$ | $n = 9$ |
| --- | --- | --- | --- |
| $\mathbb{Z}^2$, prima e seconda | $20.34$ | $18.30$ | $16.99$ |
| $\mathbb{Z}^2$, terza | $8.10$ | $2.86$ | $0.86$ |
| $H(\mathbb{Z})$, prima e seconda | $232.4$ | $137.9$ | $115.4$ |
| $H(\mathbb{Z})$, terza | $232.4$ | $50.9$ | $15.1$ |

In tutti e due i gruppi due autovalori restano grandi e il terzo diventa piccolo. Una funzione armonica $f$ con $\operatorname{Lip}(f) \leq 1$ ha $E_n(f) \leq |S|$ per ogni $n$. Se tre di esse avessero restrizioni indipendenti a $B(2)$, a meno di costanti, allora tre autovalori resterebbero sopra un numero positivo fissato. Quindi i numeri suggeriscono che le funzioni armoniche lipschitziane hanno dimensione $2$ a meno di costanti in tutti e due i gruppi. Per $\mathbb{Z}^2$ lo abbiamo dimostrato nell'@ex:grow-harmonic. Sono le combinazioni di $p$ e $q$.
:::

::: solution exr:grow-lean-submultiplicative
Usiamo l'induzione su $n$. Il passo usa la disuguaglianza per $n$ e per $1$.

```lean
example (b : ℕ → ℕ) (k : ℕ) (h0 : b 0 = 1) (h1 : b 1 = 2 * k + 1)
    (hb : ∀ m n, b (m + n) ≤ b m * b n) (n : ℕ) :
    b n ≤ (2 * k + 1) ^ n := by
  induction n with
  | zero => simp [h0]
  | succ n ih =>
    calc b (n + 1) ≤ b n * b 1 := hb n 1
      _ ≤ (2 * k + 1) ^ n * (2 * k + 1) := by
        rw [h1]
        exact Nat.mul_le_mul_right _ ih
      _ = (2 * k + 1) ^ (n + 1) := (pow_succ _ n).symm
```
:::
