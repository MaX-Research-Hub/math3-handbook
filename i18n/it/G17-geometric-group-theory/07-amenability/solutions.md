---
title: Soluzioni
source: content/G17-geometric-group-theory/07-amenability/solutions.md
source_hash: "21611328"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:amen-opening
1. Tre. Per la @prop:amen-tree-boundary si ha $16 = 2 \cdot 5 + 2c$, quindi $c = 3$.
2. Con $\pm 1$ escono due lati. Con $\pm 1$ e $\pm 2$ escono sei lati. A destra sono $n - 1 \to n$, $n - 1 \to n + 1$ e $n - 2 \to n$, e a sinistra ce ne sono altri tre.
3. Supponi che ogni punto riceva almeno due monete. Il quadrato $F$ con $n^2$ punti riceve allora $2n^2$ monete, che provengono dai punti del quadrato con $(n + 2k)^2$ punti che lo circonda. Per $n$ grande si ha $(n + 2k)^2 < 2n^2$, una contraddizione.
:::

::: answer chk:amen-isoperimetric
1. Sono uguali, perché $s = 1$ non fa uscire nessun lato da un insieme. Cambia solo il numero $|S|$, quindi $h(G, S)/|S|$ diventa più piccolo.
2. $F = \{ 0, 1, \dots, 2n - 1 \} \times \mathbb{Z}/2$ ha $4n$ elementi e quattro lati uscenti, due a destra e due a sinistra.
3. L'insieme $f^{-1}(F)$ può essere vuoto o piccolo, perché $f$ può non assumere i valori in $F$. L'insieme $E$ ha almeno $|F| / b_H(C)$ elementi.
:::

::: answer chk:amen-measures
1. $\frac13$, perché tre traslati dell'insieme dei multipli di $3$, disgiunti, coprono $\mathbb{Z}$. I numeri positivi e quelli negativi insieme sono tutti i numeri tranne $0$, e $\{ 0 \}$ ha misura $0$. Quindi la risposta è $1$.
2. Esattamente uno. Tutti gli elementi hanno la stessa misura, quindi $\mu(A) = |A| / |G|$.
3. La dimostrazione richiede $|\partial F| \leq \frac1n|F|$. Le palle di $F_2$ soddisfano $|\partial B(n)| > 2|B(n)|$, quindi il limite delle medie può non essere invariante. Per l'@ex:amen-first nessun altro insieme funziona.
:::

::: answer chk:amen-tarski
1. Supponi che ogni valore sia assunto almeno due volte. Gli $n$ valori $0, \dots, n - 1$ sono allora assunti in $2n$ o più punti, e tutti questi punti stanno tra $-k$ e $n - 1 + k$. Quindi $2n \leq n + 2k$, il che è falso per $n > 2k$.
2. L'insieme $N(1)$ non è finito. La conclusione non vale: le coppie $N(x)$ con $x \geq 2$ usano tutti i punti di $Y$, quindi per $1$ non resta niente. La condizione $|N(K)| \geq 2|K|$ vale per ogni $K$ finito.
3. Ci sono un insieme $A_w$ e un insieme $B_w$ per ogni $w \in B(k)$. Quindi ci sono al più $2b(k)$ pezzi.
:::

::: answer chk:amen-closure
1. È amenabile. È l'unione dei gruppi finiti delle permutazioni di $\{ 1, \dots, n \}$, quindi si applica la parte 4 del @thm:amen-closure. Non è finitamente generato, perché un numero finito di elementi sta già in uno di questi gruppi finiti.
2. Sì. Se $G$ fosse amenabile, allora tutti i suoi sottogruppi sarebbero amenabili per la parte 1.
3. $\frac14$. Sia $A = 4\mathbb{Z}$. Per $g = 0$ l'insieme $A \cap N$ è metà di $N$, quindi $f_A = \frac12$. Per $g = 1$ l'insieme $(A - 1) \cap N$ è vuoto, quindi $f_A = 0$. La media sulle due classi laterali è $\frac14$.
:::

::: answer chk:amen-kesten
1. Qui $h = 0$, perché $F = G$ non ha bordo. Quindi $\kappa = 0$ e $\|A\| = 1$ in tutti e due i casi. Tutti i numeri nell'@eq:amen-cheeger sono $0$. Per $S = \{ s \}$ l'operatore $A$ scambia i due valori di $f$, quindi lo spettro è $\{ 1, -1 \}$ e contiene $-1$. Per $S = \{ 1, s \}$ è $\{ 1, 0 \}$.
2. Un insieme finito con $c$ componenti ha $2m|F| - 2(|F| - c)$ lati uscenti, quindi $h = 2m - 2$ e $\kappa = 1 - \frac1m$. La stima è $\sqrt{1 - \kappa^2} = \frac{\sqrt{2m - 1}}{m}$.
3. La funzione $1_G$ non sta in $\ell^2(G)$. I suoi valori soddisfano $A1_G = 1_G$ in ogni gruppo, amenabile oppure no.
:::

::: answer chk:amen-walks
1. Le parole $ss'$ con valore $1$ sono quelle con $s' = s^{-1}$. Ce ne sono $|S|$, quindi $p_2(1) = 1/|S|$.
2. Dopo ogni passo la posizione è distribuita uniformemente su $G$, perché $x \mapsto xs$ con $s$ uniforme dà ogni elemento una volta. Quindi $p_n(1) = 1/|G|$ per $n \geq 1$. Le radici $|G|^{-1/2n}$ tendono a $1$, e $\|A\| = 1$ per un gruppo finito.
3. Sono minorazioni: $\|A\| \geq 0.6197$. Un numero finito di radici non può dimostrare che $\|A\| < 1$, perché le radici successive possono essere più grandi.
:::

::: answer chk:amen-beyond
1. No. Un sottogruppo di un gruppo amenabile è amenabile.
2. Caso 1. Il gruppo è risolubile, con le matrici unipotenti come sottogruppo normale e un quoziente abeliano.
3. Per le $4 \cdot 3^{n-1}$ parole $w$ di lunghezza $n$ i punti $w0$ sono tutti distinti. Se ogni generatore sposta ogni punto al più di $k$, questi punti stanno tra $-kn$ e $kn$. Quindi $4 \cdot 3^{n-1} \leq 2kn + 1$ per ogni $n$, il che è falso.
:::

::: answer chk:amen-computing
1. Da $\|A\| \leq \sqrt{1 - \kappa^2}$ ottieni $\kappa \leq \sqrt{1 - 0.9604^2} = 0.2786\dots$, quindi $h = 4\kappa \leq 1.115$. La scatola dà $h \leq 4810/10000 = 0.481$, che è meglio.
2. $w_1$ vale $1$ in $1$ e in $-1$, quindi $c_2 = 2$. $w_2$ ha valori $1, 2, 1$ in $-2, 0, 2$, quindi $c_4 = 1 + 4 + 1 = 6$.
3. Sì. Il numero dice che $\|A\| \geq 0.97$, e la norma potrebbe essere $0.98$.
:::

## Esercizi

::: solution exr:amen-cube
Ogni faccia del cubo è attraversata da $n^2$ lati, uno per ogni punto della faccia. Quindi $|\partial F| = 6n^2$ e $|\partial F| / |F| = \frac6n$.
:::

::: solution exr:amen-product
Il gruppo ha il sottogruppo $F_2 \times \{ 0 \}$, che è libero di rango $2$. Per il @cor:amen-free-subgroup non è amenabile. Nella parte 3 del @thm:amen-closure anche il quoziente deve essere amenabile, e qui il quoziente è $F_2$.
:::

::: solution exr:amen-tree-balls
Ci sono $4 \cdot 3^{k-1}$ parole di lunghezza $k \geq 1$. Quindi
$$ |B(r)| = 1 + 4 \cdot \frac{3^r - 1}{2} = 2 \cdot 3^r - 1 . $$
La palla è connessa, quindi per la @prop:amen-tree-boundary si ha $|\partial B(r)| = 2|B(r)| + 2 = 4 \cdot 3^r$. Il rapporto è
$$ \frac{4 \cdot 3^r}{2 \cdot 3^r - 1} = 2 + \frac{2}{2 \cdot 3^r - 1} , $$
e tende a $2$. I lati uscenti dalla palla vanno dalle $4 \cdot 3^{r-1}$ parole di lunghezza $r$ a parole più lunghe, tre da ognuna. Questo dà di nuovo $4 \cdot 3^r$ per $r \geq 1$.
:::

::: solution exr:amen-squares
Sia $k \neq 0$. Se $x^2 = y^2 + k$ con $x, y \geq 0$, allora $(x - y)(x + y) = k$. C'è solo un numero finito di modi di scrivere $k$ come prodotto, quindi $Q \cap (Q + k)$ è finito. Per l'@ex:amen-integers gli insiemi finiti hanno misura $0$.

Prendi gli $n$ traslati $Q, Q + 1, \dots, Q + n - 1$. Due qualsiasi si incontrano in un insieme finito. Da ognuno togli i punti, in numero finito, che stanno in un altro. Gli insiemi rimanenti sono disgiunti e hanno ancora misura $\mu(Q)$. Quindi $n\mu(Q) \leq 1$ per ogni $n$, e $\mu(Q) = 0$.
:::

::: solution exr:amen-two-normal
Il prodotto $MN$ è un sottogruppo perché $N$ è normale, e $N$ è normale in esso. L'applicazione $M \to MN/N$, $m \mapsto mN$, è suriettiva con nucleo $M \cap N$. Quindi $MN/N \cong M/(M \cap N)$ è un quoziente del gruppo amenabile $M$, ed è amenabile per la parte 2 del @thm:amen-closure. Poiché $N$ è amenabile, $MN$ è amenabile per la parte 3. Abbiamo usato solo che $N$ è normale.
:::

::: solution exr:amen-return-integers
Una parola di lunghezza $2n$ in $1$ e $-1$ ha valore $0$ esattamente quando $n$ lettere sono $1$. Quindi $p_{2n}(1) = \binom{2n}{n} 4^{-n}$. Per il @thm:stirling $n!$ diviso per $\sqrt{2\pi n} \, (n/e)^n$ tende a $1$. Quindi il numero
$$ \binom{2n}{n} 4^{-n} = \frac{(2n)!}{(n!)^2 \, 4^n} \quad \text{diviso per} \quad \frac{\sqrt{4\pi n} \, (2n/e)^{2n}}{2\pi n \, (n/e)^{2n} \, 4^n} = \frac{1}{\sqrt{\pi n}} $$
tende anch'esso a $1$. Questa è l'affermazione.

Per il @thm:amen-return si ha $\|A\| = \lim p_{2n}(1)^{1/2n}$. La radice di ordine $2n$ di $1/\sqrt{\pi n}$ tende a $1$, quindi $\|A\| = 1$. Questo è coerente con il @thm:amen-kesten, poiché $\mathbb{Z}$ è amenabile.
:::

::: solution exr:amen-sl2
*Prima dimostrazione.* Le matrici dell'@ex:hypg-sanov stanno in $SL(2, \mathbb{Z})$ e generano un gruppo libero di rango $2$. Usa il @cor:amen-free-subgroup.

*Seconda dimostrazione.* Sia $G = SL(2, \mathbb{Z})$ e supponi che $\mu$ sia una misura invariante su $G$. Sia $v = (1, 0)$ e sia $X = Gv$ la sua orbita. Per $E \subseteq X$ poni
$$ \nu(E) = \mu(\{ g \in G : gv \in E \}) . $$
Questa è una misura finitamente additiva su $X$ con $\nu(X) = 1$. Per $u \in G$ l'insieme $\{ g : gv \in uE \}$ è $u\{ g : gv \in E \}$, quindi $\nu(uE) = \nu(E)$.

Sia $U$ l'insieme dei punti $(x, y) \in X$ con $|x| > |y|$, e $V$ quello dei punti con $|x| < |y|$. Sia $a^n(x, y) = (x + 2ny, y)$ e $b^n(x, y) = (x, y + 2nx)$. Per $(x, y) \in V$ e $n \neq 0$ si ha $|x + 2ny| \geq 2|y| - |x| > |y|$, quindi $a^nV \subseteq U$. In particolare $a^nV$ e $V$ sono disgiunti. Quindi gli insiemi $a^nV$ con $n \in \mathbb{Z}$ sono a due a due disgiunti: un punto comune di $a^mV$ e $a^nV$ darebbe un punto comune di $V$ e $a^{n-m}V$. Tutti questi insiemi hanno misura $\nu(V)$. Quindi $n\nu(V) \leq 1$ per ogni $n$, e $\nu(V) = 0$. Allo stesso modo gli insiemi $b^nU$ mostrano che $\nu(U) = 0$.

I punti rimanenti di $X$ hanno $|x| = |y|$. Un vettore in $X$ è la prima colonna di una matrice di determinante $1$, quindi $x$ e $y$ non hanno divisori comuni. Quindi questi punti sono al più quattro, $(\pm 1, \pm 1)$. L'orbita $X$ è infinita, perché contiene tutti i $(1, 2n)$. Il gruppo $G$ manda ogni punto di $X$ in ogni altro, quindi tutti i punti hanno la stessa misura, e questa è $0$. In tutto $\nu(X) = 0$, una contraddizione.
:::

::: solution exr:amen-finite-normal
Se $G$ è amenabile, allora lo è anche $G/N$, per la parte 2 del @thm:amen-closure. Un gruppo finito $N$ è amenabile, con la misura $|A| / |N|$. Quindi se $G/N$ è amenabile, allora lo è anche $G$, per la parte 3.
:::

::: solution exr:amen-solvable-sets
Sia $g(u) = 2^ku + d$. Allora $ga(u) = 2^ku + d + 2^k$ e $gt(u) = 2^{k+1}u + d$. Quindi la moltiplicazione a destra per $a^{\pm 1}$ cambia $d$ di $\pm 2^k$, e la moltiplicazione a destra per $t^{\pm 1}$ cambia $k$ di $\pm 1$. Sia $F_n$ l'insieme delle coppie
$$ (k, d) , \qquad 0 \leq k < n , \qquad d \in \mathbb{Z} , \ 0 \leq d < 2^n . $$
L'insieme ha $n2^n$ elementi. Il generatore $t$ fa uscire da $F_n$ solo da $k = n - 1$, e $t^{-1}$ solo da $k = 0$. Questi sono $2 \cdot 2^n$ lati. Per $k$ fisso il generatore $a$ fa uscire da $F_n$ esattamente i $2^k$ numeri $d$ con $2^n - 2^k \leq d < 2^n$, e $a^{-1}$ i $2^k$ numeri con $0 \leq d < 2^k$. Questi sono $2 \sum_{k=0}^{n-1} 2^k = 2(2^n - 1)$ lati. Quindi
$$ \frac{|\partial F_n|}{|F_n|} = \frac{4 \cdot 2^n - 2}{n2^n} = \frac{4 - 2^{1-n}}{n} \leq \frac4n . $$
:::

::: solution exr:amen-compact
*La misura.* Sia $\mu$ una misura invariante finitamente additiva su $G$, e scegli $x_0 \in X$. Per una funzione continua $f \colon X \to \mathbb{R}$ la funzione $g \mapsto f(gx_0)$ è limitata, perché $X$ è compatta. Poni
$$ \Lambda(f) = \int_G f(gx_0) \, d\mu(g) , $$
l'integrale del @lem:amen-integral. Allora $\Lambda$ è lineare, $\Lambda(1) = 1$, e $\Lambda(f) \geq 0$ se $f \geq 0$, perché $\Lambda(-f) \leq \sup(-f) \leq 0$. Per il @thm:rmk-riesz esiste esattamente una misura di Radon $\nu$ su $X$ con $\Lambda(f) = \int f \, d\nu$ per ogni $f$ continua, e $\nu(X) = \Lambda(1) = 1$.

Per $u \in G$ poni $f_u(x) = f(ux)$. La funzione $g \mapsto f_u(gx_0) = f(ugx_0)$ ha lo stesso integrale di $g \mapsto f(gx_0)$ per il @lem:amen-integral. Quindi $\Lambda(f_u) = \Lambda(f)$. Poni $\nu_u(E) = \nu(u^{-1}E)$. Anche questa è una misura di Radon, perché $u$ è un omeomorfismo, e $\int f \, d\nu_u = \int f_u \, d\nu = \Lambda(f)$. Per l'unicità $\nu_u = \nu$ per ogni $u$. Quindi $\nu(u^{-1}E) = \nu(E)$ per ogni $u \in G$ e ogni insieme di Borel $E$.

*Il gruppo libero.* Sia $X$ l'insieme delle parole ridotte infinite $x = s_1s_2s_3 \cdots$ in $a^{\pm 1}, b^{\pm 1}$. È un sottoinsieme chiuso dello spazio compatto di tutte le successioni di lettere, e questo spazio ha una metrica. Una parola ridotta agisce per moltiplicazione a sinistra e cancellazione. Un generatore cambia solo l'inizio della parola, quindi agisce in modo continuo, e lo stesso vale per il suo inverso. Sia $C(s)$ l'insieme delle parole che iniziano con $s$. Questi insiemi sono aperti e chiusi, e i quattro formano una partizione di $X$.

Supponi che $\nu$ sia una misura di probabilità su $X$ invariante per $F_2$. L'insieme $aC(a^{-1})$ contiene esattamente le parole che non iniziano con $a$. Quindi $\nu(C(a^{-1})) = 1 - \nu(C(a))$. Allo stesso modo $\nu(C(b^{-1})) = 1 - \nu(C(b))$. La somma di tutti e quattro i numeri è allora $2$, ma deve essere $1$. Questa è una contraddizione.
:::

::: solution exr:amen-four-pieces
*Almeno quattro.* Sia $G = g_1A_1 \cup \dots \cup g_mA_m = h_1B_1 \cup \dots \cup h_nB_n$ con pezzi disgiunti. Se $m = 1$, allora $A_1 = g_1^{-1}G = G$, quindi tutti i $B_j$ sono vuoti e non possono coprire $G$. Quindi $m \geq 2$, e allo stesso modo $n \geq 2$.

*Esattamente quattro.* Ora $m = n = 2$. Moltiplica la prima equazione a sinistra per $g_1^{-1}$ e la seconda per $h_1^{-1}$. Con $a = g_1^{-1}g_2$ e $b = h_1^{-1}h_2$ si ottiene
$$ G = A_1 \cup aA_2 = B_1 \cup bB_2 . $$
Sia $x \notin A_1$. Allora $x \in aA_2$, quindi $a^{-1}x \in A_2$. Sia $x \notin A_2$. Allora $ax \notin aA_2$, quindi $ax \in A_1$. Quindi
$$ a(G \setminus A_2) \subseteq A_1 , \qquad a^{-1}(G \setminus A_1) \subseteq A_2 . $$
Sia $A = A_1 \cup A_2$ e $B = B_1 \cup B_2$. Questi insiemi sono disgiunti e non vuoti. Si ha $B \subseteq G \setminus A_2$, quindi $a(B) \subseteq A_1$. Anche l'insieme $A_1$ sta in $G \setminus A_2$, quindi $a(A_1) \subseteq A_1$. Per induzione $a^n(B) \subseteq A_1$ per ogni $n \geq 1$. Allo stesso modo $a^{-n}(B) \subseteq A_2$ per $n \geq 1$. Quindi $a^n(B) \subseteq A$ per ogni $n \neq 0$. Con $b$, $B_1$ e $B_2$ ottieni $b^n(A) \subseteq B$ per ogni $n \neq 0$. Per il @lem:hypg-ping-pong, nell'azione di $G$ su se stesso a sinistra, $a$ e $b$ sono una base di un gruppo libero di rango $2$.
:::

::: solution exr:amen-chou
Una *sezione* di un gruppo $G$ è un quoziente $K/L$ di un sottogruppo $K$ di $G$. Una sezione di una sezione di $G$ è isomorfa a una sezione di $G$. Sia $\mathcal{C}$ la classe di tutti i gruppi $G$ con questa proprietà: ogni sezione di $G$ che è finitamente generata e in cui ogni elemento ha ordine finito è finita. Dimostriamo che $\mathcal{C}$ è chiusa nel senso della @def:amen-elementary e contiene i gruppi finiti e quelli abeliani. Allora tutti i gruppi elementari amenabili stanno in $\mathcal{C}$. Il gruppo $G$ dell'esercizio è una sezione di se stesso, quindi è finito.

*Gruppi finiti e abeliani.* Una sezione di un gruppo finito è finita. Una sezione di un gruppo abeliano è abeliana. Se ha un numero finito di generatori di ordine finito, allora è finita.

*Sottogruppi e quozienti.* Le loro sezioni sono sezioni del gruppo.

*Unioni.* Sia $G$ l'unione di gruppi in $\mathcal{C}$ tali che due qualsiasi stiano sempre in un terzo. Sia $K/L$ una sezione finitamente generata in cui ogni elemento ha ordine finito. Scegli un numero finito di elementi di $K$ le cui classi generano $K/L$, e sia $K_0$ il sottogruppo che generano. Allora $K_0$ sta in un gruppo dell'unione, e $K_0/(K_0 \cap L) \cong K_0L/L = K/L$. Quindi $K/L$ è una sezione di un gruppo in $\mathcal{C}$, ed è finita.

*Estensioni.* Sia $N$ un sottogruppo normale di $G$ con $N$ e $G/N$ in $\mathcal{C}$. Sia $Q = K/L$ una sezione finitamente generata di $G$ in cui ogni elemento ha ordine finito. Sia $M$ l'immagine di $K \cap N$ in $Q$. È un sottogruppo normale di $Q$.

- Il quoziente $Q/M$ è $K/((K \cap N)L)$. È un quoziente di $K/(K \cap N) \cong KN/N$, che è un sottogruppo di $G/N$. Quindi $Q/M$ è una sezione di $G/N$. È finitamente generato e ogni elemento ha ordine finito. Quindi è finito.
- Quindi $M$ ha indice finito nel gruppo finitamente generato $Q$. Per la @prop:qiso-first un sottogruppo di indice finito è finitamente generato, quindi anche $M$ lo è.
- $M \cong (K \cap N)/(L \cap N)$ è una sezione di $N$, e ogni elemento ha ordine finito. Quindi è finito.

Quindi $Q$ è finito, e $G$ sta in $\mathcal{C}$.

*Il gruppo di Grigorchuk.* Per il @thm:grow-grigorchuk $\mathfrak{G}$ è infinito, e ogni elemento ha ordine finito. È generato da $a, b, c, d$. Quindi non è elementare amenabile. Per il @thm:grow-intermediate la sua crescita è subesponenziale, quindi è amenabile per la @prop:amen-growth.
:::

::: solution exr:amen-ball-norms
La funzione `BallNorm` del pacchetto `examples/G17/amenable` costruisce l'elenco degli elementi di $B(R)$ e itera $f \mapsto \frac12(f + Af)$ sulla palla, a partire da una funzione costante. La matrice di questa applicazione è simmetrica con autovalori in $[0, 1]$. Tutti i suoi elementi sono almeno $0$, e la palla è connessa. Quindi il suo autovalore massimo è semplice e ha un autovettore positivo, e il quoziente $\langle Af, f \rangle / \langle f, f \rangle$ tende a $\lambda_R$. Il quoziente è una minorazione per $\lambda_R$ a ogni passo.

Per $F_2$ tutte le rotazioni dell'albero che fissano $1$ conservano $A$ e la palla. L'autovettore positivo è unico a meno di un fattore, quindi dipende solo da $|x|$. Poni $f(x) = \phi_j$ per $|x| = j$. Allora
$$ (Af)_0 = \phi_1 , \qquad (Af)_j = \tfrac14 \phi_{j-1} + \tfrac34 \phi_{j+1} \quad (1 \leq j < R) , \qquad (Af)_R = \tfrac14 \phi_{R-1} . $$
Questa è una matrice con $R + 1$ righe. I risultati sono

| $R$ | Heisenberg | $F_2$ |
| --- | --- | --- |
| 1 | 0.5000 | 0.5000 |
| 2 | 0.6614 | 0.6614 |
| 3 | 0.7334 | 0.7334 |
| 4 | 0.8197 | 0.7722 |
| 5 | 0.8623 | 0.7958 |
| 6 | 0.9001 | 0.8114 |
| 7 | 0.9219 | 0.8222 |
| 8 | 0.9405 | 0.8300 |
| 9 | 0.9511 | 0.8359 |
| 10 | 0.9604 | 0.8404 |

Per $R \leq 3$ le due colonne sono uguali, perché la relazione più breve del gruppo di Heisenberg ha lunghezza $8$. I numeri $R^2(\|A\| - \lambda_R)$ per $R = 5$ e $R = 10$ sono $3.44$ e $3.96$ per il gruppo di Heisenberg, e $1.76$ e $2.56$ per $F_2$. Quindi la distanza da $\|A\|$ diminuisce circa come $1/R^2$ in tutti e due i gruppi, secondo questi numeri per il gruppo di Heisenberg e secondo le righe successive per $F_2$. Solo il limite è diverso. Per $F_2$ poni $\phi_j = 3^{-j/2}\psi_j$. L'equazione per $1 \leq j < R$ diventa $\frac{\sqrt3}{4}(\psi_{j-1} + \psi_{j+1}) = \lambda\psi_j$. L'ultima riga è la stessa equazione per $j = R$ con $\psi_{R+1} = 0$. Le soluzioni con $\lambda = \frac{\sqrt3}{2}\cos\theta$ sono allora $\psi_j = \sin(\theta(R + 1 - j))$ a meno di un fattore. Il più grande $\lambda$ ha $\theta$ dell'ordine di $\pi/R$, e $\frac{\sqrt3}{2}(1 - \cos\theta)$ è dell'ordine di $1/R^2$.
:::

::: solution exr:amen-lean-gap
La disuguaglianza è equivalente a $\sqrt3 \leq \frac74$, e questa vale perché $(\frac74)^2 = \frac{49}{16} > 3$.

```lean
theorem free_group_gap : (1 : ℝ) / 8 ≤ 1 - √3 / 2 := by
  have h : √3 ≤ 7 / 4 := Real.sqrt_le_iff.mpr ⟨by norm_num, by norm_num⟩
  linarith
```
:::
