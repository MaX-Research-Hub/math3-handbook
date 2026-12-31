---
title: Soluzioni
source: content/G17-geometric-group-theory/04-hyperbolic-groups/solutions.md
source_hash: "82bdc083"
translator: agent
reviewed_by: ""
---

## Controlla se hai capito

::: answer chk:hypg-opening
1. Qui $\sin\theta = \frac45$, quindi $\sinh s = \frac{1 - 3/5}{4/5} = \frac12$ e $s = \operatorname{arsinh} \frac12 = 0.4812$.
2. Un lato dista al più $0.05$ dagli altri due. Il punto medio del lato lungo ha questa distanza. In ognuno degli spazi i punti di un triangolo piccolo sono vicini tra loro, poiché il diametro è piccolo. Una condizione sui triangoli dice qualcosa solo se una maggiorazione vale per tutte le grandezze.
:::

::: answer chk:hypg-slim
1. Per $(n, 0)$ e $(0, n)$ la distanza è $2n$ e il prodotto è $\frac12(n + n - 2n) = 0$. Per $(n, n)$ e $(n, 0)$ la distanza è $n$ e il prodotto è $\frac12(2n + n - n) = n$.
2. Le due coppie di lati opposti danno ognuna $n + n = 2n$ e le diagonali danno $2n + 2n = 4n$. La somma maggiore meno la seconda maggiore è $2n$, quindi $\eta \geq n$.
3. Una circonferenza di lunghezza $1$ è limitata, quindi è iperbolica. Le circonferenze unite non lo sono. La circonferenza di lunghezza $n$ ha due geodetiche di lunghezza $\frac n2$ tra punti opposti e il punto medio di una ha distanza $\frac n4$ dall'altra. Questo è un triangolo con un lato di lunghezza $0$.
:::

::: answer chk:hypg-morse
1. Dice $D \leq \frac12$. Infatti $D = 0$: un cammino in un albero da $p$ a $q$ passa per ogni punto di $[p, q]$. Il numero $\frac12$ deriva dall'inizio dell'induzione nel @lem:hypg-exponential.
2. Per $\delta = 0$ ogni $k > 0$ è ammesso, e la parte 3 dà $d(c(s), c(t)) = |s - t|$. Quindi un cammino in un albero che è una geodetica localmente in ogni punto è una geodetica.
3. Per questa circonferenza nessun $\delta$ più piccolo di $\frac14$ è possibile, quindi il teorema richiede $k > 2$. Il cammino è una $k$-geodetica locale solo per $k \leq \frac12$. La conclusione è falsa per essa, poiché è chiusa.
:::

::: answer chk:hypg-dehn
1. No. La parola $w = a^2b^2a^{-2}b^{-2}$ è $1$ in $\mathbb{Z}^2$. Le parole di $R^{\pm}$ hanno $4$ lettere, quindi $u$ deve averne almeno $3$. Ogni parte di $3$ lettere di $w$ contiene $aa$, $bb$, $a^{-1}a^{-1}$ oppure $b^{-1}b^{-1}$, e nessuna parola di $R^{\pm}$ lo contiene.
2. Solo le parole che diventano vuote se cancelliamo parti della forma $ss^{-1}$ e $s^{-1}s$. Per il @lem:hypg-surface-dehn una parola ridotta che è $1$ e non è vuota ha almeno $6$ lettere.
3. La condizione riguarda tutte le parole ridotte che sono $1$ in $G$. La dimostrazione scrive ognuna di esse come prodotto di coniugati delle parole di $R^{\pm}$. Quindi il nucleo di $F(S) \to G$ è la chiusura normale di $R$.
:::

::: answer chk:hypg-subgroups
1. Sia $v$ la parola ridotta al centro. Non è vuota e la sua prima lettera non è l'inverso dell'ultima. Quindi $u = xvx^{-1}$ e $u^{-1} = xv^{-1}x^{-1}$ hanno esattamente l'inizio comune $x$. Quindi $(u \mid u^{-1})_1 = |x|$ e $|u| = 2|x| + |v| > 2|x|$.
2. $E(a^2) = \langle a \rangle$. Il gruppo $E(a^2)$ contiene $a$ ed è libero, come sottogruppo di un gruppo libero. Poiché $\langle a^2 \rangle$ ha indice finito in esso, il suo rango è $1$. Quindi è $\langle c \rangle$ con $a = c^k$. In $\mathbb{Z}^2$, quoziente di $F(a, b)$ rispetto ai suoi commutatori, $a$ non è un multiplo di un altro elemento. Quindi $k = \pm 1$.
3. Le applicazioni commutano esattamente quando $(2^k - 1)e = (2^l - 1)d$. Un sottogruppo $\mathbb{Z}^2$ in cui tutti i $k$ sono $0$ starebbe in $\mathbb{Z}[\frac12]$. Questo è impossibile, poiché due qualsiasi dei suoi elementi hanno un multiplo comune diverso da $0$, a meno che uno di essi sia $0$. Se qualche applicazione ha $k \neq 0$, allora ha esattamente un punto fisso $u_0$. Ogni applicazione che commuta con essa fissa anche $u_0$, quindi è determinata dal suo numero $l$. Quindi il sottogruppo è isomorfo a un sottogruppo di $\mathbb{Z}$.
:::

::: answer chk:hypg-ping-pong
1. No. $ab^{-1}a = \begin{pmatrix} 0 & 1 \\ -1 & 0 \end{pmatrix}$. Il suo quadrato è $-1$ e la sua quarta potenza è $1$. Un gruppo libero non ha un elemento di questo tipo.
2. In $\mathbb{Z}/2 * \mathbb{Z}/2 = \langle s, u \rangle$ l'elemento $su$ genera un sottogruppo $\mathbb{Z}$ di indice $2$. $\pi_1(M_2)$ ha come quoziente $\mathbb{Z}^4$ rispetto ai suoi commutatori. Un gruppo con un sottogruppo ciclico di indice finito non ha come quoziente $\mathbb{Z}^2$. Quindi vale il terzo caso e $\pi_1(M_2)$ contiene un gruppo libero di rango $2$.
:::

::: answer chk:hypg-boundary
1. Uno spazio limitato non ha raggi, quindi il suo bordo è vuoto. $\mathbb{Z} \times \mathbb{Z}/2$ è quasi-isometrico a una retta, quindi il suo bordo ha due punti.
2. Due raggi diversi da $0$ si allontanano, quindi l'insieme è la circonferenza delle direzioni. Nessun raggio geodetico resta a distanza limitata dalla spirale, poiché la direzione della spirale non si assesta mai. Il corollario richiede uno spazio iperbolico, e il piano non lo è.
3. L'inizio comune è $ab$. Quindi la distanza è $0$ per $t \leq 2$ e $2(t - 2)$ per $t \geq 2$.
:::

::: answer chk:hypg-common
1. $P_1(\mathbb{Z})$ è la retta, con un lato tra $n$ e $n + 1$. I simplessi massimali di $P_r(\mathbb{Z})$ sono $\{ n, n + 1, \dots, n + r \}$, quindi la dimensione è $r$.
2. Il modello sceglie $3^5 = 243$ relatori. Ci sono $4 \cdot 3^9 = 78{,}732$ parole ridotte di lunghezza $10$.
:::

::: answer chk:hypg-computing
1. $\binom{65}{4} = 677\,040$.
2. Tutti e quattro. Le somme sono $2$, $2$ e $4$, e metà della differenza è $1$.
3. Restituisce la stessa parola e il numero $0$. Nessuna parte ha $5$ lettere e la parola è ridotta. Quindi $aca^{-1}c^{-1} \neq 1$, e $a$ e $c$ non commutano.
:::

## Esercizi

::: solution exr:hypg-cycle
Due punti della circonferenza hanno distanza al più $3$. Sia $p$ un punto del lato $[x, y]$ di un triangolo. Allora $d(p, x) + d(p, y) = d(x, y) \leq 3$, quindi $p$ dista al più $\frac32$ da $x$ oppure da $y$. Questi due punti appartengono agli altri lati. Quindi $\delta = \frac32$ basta.

Ora poni $x = 0$ e $y = z = 3$. Prendi una metà della circonferenza come $[x, y]$, l'altra metà come $[z, x]$ e il punto $3$ come $[y, z]$. Il punto medio di $[x, y]$ dista $\frac32$ dagli estremi di questo lato, mentre tutti gli altri punti dell'altra metà sono più lontani. Quindi nessun $\delta$ più piccolo è possibile.
:::

::: solution exr:hypg-three-words
L'inizio comune di $abba^{-1}$ e $aba$ è $ab$, quindi $(g \mid h)_1 = 2$. La parola $k$ inizia con $b$, quindi $(h \mid k)_1 = (g \mid k)_1 = 0$. I prodotti nei due angoli $1$ e $g$ danno in totale $|g| = 4$, quindi $(1 \mid h)_g = 2$.

Per definizione, $g^{-1}h = ab^{-2}a^{-1}aba = ab^{-1}a$ ha lunghezza $3$. Quindi $(g \mid h)_1 = \frac12(4 + 3 - 3) = 2$ e $(1 \mid h)_g = \frac12(4 + 3 - 3) = 2$.
:::

::: solution exr:hypg-two-words
Le lettere da $2$ a $9$ della prima parola sono $b^{-1}cdc^{-1}d^{-1}aba^{-1}$. Questa è un coniugato ciclico di $aba^{-1}b^{-1}cdc^{-1}d^{-1}$: si parte dalla sua quarta lettera. Cancellala e ottieni $dd^{-1}$, che è vuota. Quindi la prima parola è $1$.

Nella seconda parola le lettere da $1$ a $7$ sono $aba^{-1}b^{-1}cdc^{-1}$. Il resto del relatore è $d^{-1}$, quindi sono uguali a $d$. Otteniamo $d\,d\,c^{-1}d^{-1}$. Questa parola è ridotta e ha solo $4$ lettere, quindi non contiene nessuna parte con $6$ lettere di un relatore. Per il @lem:hypg-surface-dehn la seconda parola non è $1$.
:::

::: solution exr:hypg-four-groups
$\mathbb{Z}$ è libero, quindi è iperbolico. $\mathbb{Z} \times \mathbb{Z}/2$ ha il sottogruppo $\mathbb{Z}$ di indice $2$. L'inclusione è una quasi-isometria (@prop:qiso-first), quindi questo gruppo è iperbolico per il @cor:hypg-invariant. $\mathbb{Z}^2$ non è iperbolico per l'@ex:hypg-lattice. Se $x$ è un elemento di una base di $F_2$ e $z$ genera $\mathbb{Z}$, allora $\langle x, z \rangle \cong \mathbb{Z}^2$ è un sottogruppo di $F_2 \times \mathbb{Z}$. Per il @cor:hypg-no-plane questo gruppo non è iperbolico.
:::

::: solution exr:hypg-tree-morse
Se $p$ appartiene all'immagine di $\gamma$, non c'è niente da dimostrare. Altrimenti $T \setminus \{ p \}$ non è connesso, e $\gamma(a)$ e $\gamma(b)$ stanno in componenti diverse, poiché l'unica geodetica tra loro passa per $p$. Sia $U$ la componente di $\gamma(a)$ e sia $s$ l'estremo superiore di tutti i $t$ con $\gamma(t) \in U$. Sia $\epsilon > 0$. Allora esistono $t \leq s \leq t'$ con $t' - t \leq \frac{\epsilon}{L}$, $\gamma(t) \in U$ e $\gamma(t') \notin U$. Se $\gamma(s) \in U$, prendi $t = s$ e $t'$ un po' più grande. Altrimenti prendi $t' = s$ e $t$ un po' più piccolo. La geodetica da $\gamma(t)$ a $\gamma(t')$ passa per $p$, quindi
$$ d(\gamma(t), p) + d(p, \gamma(t')) = d(\gamma(t), \gamma(t')) \leq L(t' - t) + C \leq C + \epsilon . $$
Uno dei due numeri a sinistra è al più $\frac12(C + \epsilon)$.

*Esempio.* Sia $C > 0$ e $T = \mathbb{R}$. Sia $\gamma \colon [0, C] \to T$ uguale a $0$ su $[0, \frac C2)$ e a $C$ su $[\frac C2, C]$. Tutte le distanze in $[0, C]$ e nell'immagine sono comprese tra $0$ e $C$, quindi $\gamma$ è una quasi-geodetica con le costanti $(1, C)$. Il punto $p = \frac C2$ ha distanza $\frac C2$ dall'immagine.
:::

::: solution exr:hypg-finite-index
Sia $H$ un sottogruppo di indice finito. Per la @prop:qiso-first, $H$ è finitamente generato e l'inclusione $H \to G$ è una quasi-isometria. Un grafo di Cayley è quasi-isometrico al suo gruppo con la metrica delle parole, quindi i grafi di Cayley di $H$ e di $G$ sono spazi geodetici quasi-isometrici. Per il @cor:hypg-invariant uno è iperbolico esattamente quando lo è l'altro. La proiezione $G \to G/N$ è anch'essa una quasi-isometria per la @prop:qiso-first, e la stessa dimostrazione funziona.
:::

::: solution exr:hypg-bs
Le due applicazioni soddisfano la relazione, poiché $\frac nm \bigl( \frac mn u + m \bigr) = u + n$. Quindi $BS(m, n)$ agisce su $\mathbb{R}$, e $a^k$ agisce con $u \mapsto u + k$. Quindi $a$ ha ordine infinito. Supponi che $BS(m, n)$ sia un sottogruppo di un gruppo iperbolico.

Se $m \neq n$, allora $ta^mt^{-1} = a^n$ contraddice la parte 3 del @thm:hypg-centralizer.

Se $m = n$, allora $a^m$ e $t$ commutano. Inoltre $a \mapsto (1, 0)$ e $t \mapsto (0, 1)$ rispettano la relazione, quindi definiscono un omomorfismo $BS(m, m) \to \mathbb{Z}^2$. Manda $a^{mi}t^j$ in $(mi, j)$. Quindi $a^{mi}t^j = 1$ solo per $i = j = 0$, e $\langle a^m, t \rangle \cong \mathbb{Z}^2$. Questo contraddice il @cor:hypg-no-plane.
:::

::: solution exr:hypg-index
Qui $a^n(x, y) = (x + 3ny, y)$ e $b^n(x, y) = (x, y + 3nx)$. Sia $A$ l'insieme con $|x| > 1.4|y|$ e $B$ l'insieme con $|y| > 1.4|x|$. Sono disgiunti. Sia $(x, y) \neq (0, 0)$ un punto che non appartiene ad $A$, e sia $n \neq 0$. Allora $y \neq 0$ e $|x + 3ny| \geq 3|y| - 1.4|y| > 1.4|y|$, quindi $a^n(x, y) \in A$. Allo stesso modo $b^n$ con $n \neq 0$ manda ogni vettore $\neq 0$ fuori da $B$ dentro $B$. In particolare il lemma del ping-pong è applicabile, e $a$ e $b$ formano una base di un gruppo libero $F$.

L'indice è infinito. Sia $C$ l'insieme dei vettori $\neq 0$ esterni a $A \cup B$. Sia $w \neq 1$ una parola ridotta in $a$ e $b$. La sua ultima potenza manda $C$ in $A$ oppure in $B$, e ogni potenza precedente manda l'insieme raggiunto fin lì nell'altro. Quindi $w(C) \subseteq A \cup B$, e $w(C)$ è disgiunto da $C$. Per $n \geq 3$ il vettore $v_n = (n, n + 1)$ appartiene a $C$, poiché $\frac{n+1}{n} \leq \frac43 < 1.4$. Quindi $w(v_n) \neq v_m$ per ogni $w \in F \setminus \{ 1 \}$ e ogni $m, n \geq 3$.

La matrice $g_n = \begin{pmatrix} n & -1 \\ n + 1 & -1 \end{pmatrix}$ ha determinante $1$ e manda $(1, 0)$ in $v_n$. Se l'indice fosse finito, due di queste matrici starebbero nella stessa classe laterale, quindi $g_m = wg_n$ con $w \in F$ e $m \neq n$. Allora $w(v_n) = v_m \neq v_n$, quindi $w \neq 1$, una contraddizione.
:::

::: solution exr:hypg-fixed-points
Per il @thm:hypg-centralizer l'applicazione $s \mapsto g^{\lfloor s \rfloor}$ è una quasi-geodetica su $\mathbb{R}$. Sia $R$ il numero del @thm:hypg-morse per essa. Per il @cor:hypg-rays esistono raggi $c_+$ e $c_-$ da $1$ tali che ogni punto di $c_{\pm}$ è entro $R + 1$ da qualche $g^{\pm n}$ con $n \geq 0$, e viceversa. Siano $\xi_+$ e $\xi_-$ le loro classi.

*Sono diverse.* Supponi che $c_+$ e $c_-$ siano equivalenti. Allora sono a distanza al più $4\delta$ l'una dall'altra, per il @lem:hypg-rays. Quindi ogni $g^n$ con $n \geq 0$ è a distanza al più $2R + 2 + 4\delta$ da qualche $g^{-k}$ con $k \geq 0$, e $|g^{n + k}|$ è limitato per ogni $n$. Questo contraddice la parte 1 del @thm:hypg-centralizer.

*Sono fissi.* Ogni punto di $c_+$ dista al più $R + 1$ da qualche $g^n$. Quindi lo stesso punto di $gc_+$ dista al più $R + 1$ da $g^{n+1}$, che ha distanza $|g|$ da $g^n$. Quindi $d(gc_+(t), c_+(t)) \leq 2R + 2 + |g|$ per ogni $t$. Lo stesso vale per $c_-$.

*Non esiste un terzo.* Sia $\xi$ un punto fisso con $\xi \neq \xi_{\pm}$, e sia $r$ un raggio da $1$ nella classe $\xi$. Affermiamo che i numeri $(r(s) \mid g^N)_1$ per $s \geq 0$ e $N \in \mathbb{Z}$ sono limitati. In caso contrario, sono illimitati per gli $N$ di un solo segno, diciamo per $N > 0$. Per ogni $t \geq 0$ scegli $s$ e $N$ in modo che il prodotto sia almeno $t$. Per il @lem:hypg-product $r(t)$ dista al più $4\delta$ da un punto di $[1, g^N]$. Questo punto dista al più $R$ da una potenza $g^n$ con $n \geq 0$, che dista al più $R + 1$ da un punto di $c_+$. La maggiorazione non dipende da $t$. Per il @lem:hypg-rays, $r$ e $c_+$ sono equivalenti, quindi $\xi = \xi_+$, una contraddizione.

Sia $m$ una maggiorazione per questi prodotti, sia $\eta = 3\delta$ e fissa $N$ con $|g^N| > 2m + 2\eta$. Sia $s > 2m + 2\eta$. Applica il @lem:hypg-broken ai punti $r(s)$, $1$, $g^N$, $g^Nr(s)$. Il prodotto in $1$ è $(r(s) \mid g^N)_1 \leq m$. Il prodotto in $g^N$ è $(1 \mid g^Nr(s))_{g^N} = (g^{-N} \mid r(s))_1 \leq m$. Quindi
$$ d(r(s), g^Nr(s)) \geq 2s + |g^N| - 4(m + \eta) . $$
Questa quantità tende a $\infty$ per $s \to \infty$. Ma $g^N\xi = \xi$, quindi i raggi $r$ e $g^Nr$ sono equivalenti e questa distanza è limitata. Questa è una contraddizione.
:::

::: solution exr:hypg-free-product
Sia $G = A * B$ con l'insieme di generatori $S$ formato da tutti gli elementi $\neq 1$ di $A$ e $B$. Usiamo il grafo di Cayley semplice (Sezione 1.3), con un lato tra due vicini. Le distanze tra gli elementi sono le stesse, quindi è quasi-isometrico al grafo di Cayley e ha lo stesso bordo. Ogni $g \in G$ si scrive in un unico modo come prodotto $s_1s_2 \cdots s_n$ di elementi di $S$ che appartengono a $A$ e $B$ a turno, e $|g| = n$.

*$G$ è iperbolico.* Per $g, h \in G$ sia $p$ il numero di fattori nel prefisso comune più lungo. In $g^{-1}h$ questi fattori si cancellano. I due fattori successivi appartengono a gruppi diversi, oppure uno di essi manca, oppure tutti e due appartengono a uno stesso gruppo e danno un singolo fattore di $g^{-1}h$. Quindi $|g^{-1}h|$ vale $|g| + |h| - 2p$ oppure $|g| + |h| - 2p - 1$, e $(g \mid h)_1$ vale $p$ oppure $p + \frac12$. Se $g, h$ hanno un prefisso comune con $p$ fattori e $h, k$ uno con $q$ fattori, allora $g, k$ hanno un prefisso comune con $\min(p, q)$ fattori. Così l'@eq:hypg-four-points vale con $1$ e con $\eta = \frac12$ per tutti gli elementi di $G$, e per moltiplicazione a sinistra vale per ogni elemento. Ogni punto del grafo di Cayley dista al più $\frac12$ da un elemento. Se spostiamo i punti al più di $\frac12$, ogni distanza cambia al più di $1$ e ogni prodotto al più di $\frac32$. Quindi l'@eq:hypg-four-points vale nel grafo di Cayley con $\eta = \frac12 + 3$. Per la @prop:hypg-four-points esso è iperbolico.

*I raggi.* Un raggio $c$ da $1$ passa per gli elementi $c(n)$ con $|c(n)| = n$. Quindi $c$ coincide con una successione infinita $s_1, s_2, \dots$ in $S$ con elementi di $A$ e $B$ a turno. Se due successioni concordano in esattamente $p$ termini iniziali, allora la distanza tra $c(n)$ e $c'(n)$ è almeno $2n - 2p - 1$, quindi i raggi non sono equivalenti. Quindi $\pi \colon \mathcal{R}_1 \to \partial G$ è una biiezione continua da uno spazio compatto a uno spazio di Hausdorff, ed è un omeomorfismo (@thm:tcpt-homeomorphism). In $\mathcal{R}_1$ le successioni convergono esattamente quando ogni termine è costante da un certo punto in poi.

*L'insieme di Cantor.* Sia $q = (|A| - 1)(|B| - 1)$. Per ipotesi $q \geq 2$. In una successione che inizia con un elemento di $A$ prendiamo i termini a coppie. Ci sono $q$ coppie possibili e ogni successione di coppie compare. Codifichiamo le coppie con $0, 10, 110, \dots, 1 \cdots 10, 1 \cdots 11$. Come nell'@ex:hypg-boundaries questo dà un omeomorfismo con $\{ 0, 1 \}^{\mathbb{N}}$. Lo stesso vale per le successioni che iniziano con un elemento di $B$. Scrivi un ulteriore $0$ o $1$ all'inizio per i due casi. Quindi $\partial G \cong \{ 0, 1 \}^{\mathbb{N}}$, che è un insieme di Cantor (@thm:tych-cantor-cube).
:::

::: solution exr:hypg-conjugacy
Sia $x$ un elemento più corto con $u = x^{-1}vx$, sia $n = |x|$ e sia $M = \max(|u|, |v|)$. Sia $t \mapsto x(t)$ una geodetica da $1$ a $x$. Allora $t \mapsto vx(t)$ è una geodetica da $v$ a $vx = xu$.

*Le due geodetiche restano insieme.* Mostriamo che $d(x(t), vx(t)) \leq c$ per $0 \leq t \leq n$. Nel quadrilatero $1, x, xu, v$ il punto $x(t)$ si trova entro $2\delta$ da un punto $w$ su un altro lato.

- Sia $w = vx(t')$. Poiché $|x(t)| = t$ e $|vx(t')|$ differisce da $t'$ al più di $|v|$, si ha $|t - t'| \leq |v| + 2\delta$. Quindi $d(x(t), vx(t)) \leq 2\delta + |v| + 2\delta \leq c$.
- Sia $w \in [1, v]$. Allora $t \leq |v| + 2\delta$, e $d(x(t), vx(t)) \leq t + |v| + t \leq 3|v| + 4\delta \leq c$.
- Sia $w \in [x, xu]$. Allora $n - t \leq |u| + 2\delta$, e nello stesso modo la distanza è al più $2(n - t) + |u| \leq c$.

*Conteggio.* Per $t = 0, 1, \dots, n$ gli elementi $x(t)^{-1}vx(t)$ appartengono a $B(c)$. Supponi che due di essi siano uguali, cioè $y = x(t)$ e $z = x(t')$ con $t < t'$. Allora $x' = yz^{-1}x$ soddisfa
$$ x'^{-1}vx' = x^{-1}z(y^{-1}vy)z^{-1}x = x^{-1}z(z^{-1}vz)z^{-1}x = u , $$
e $|x'| \leq t + (n - t') < n$, una contraddizione. Quindi $n + 1$ è al più il numero di elementi di $B(c)$.

*L'algoritmo.* Il gruppo, $\delta$ e una presentazione di Dehn sono fissati. Siano dati due elementi, e sia $M$ il numero maggiore di lettere. La palla $B(4\delta + 3M)$ ha al più $N = \sum_{i \leq 4\delta + 3M} (2|S|)^i$ elementi. Per ogni parola $x$ di al più $N$ lettere verifica con l'@alg:hypg-dehn-algorithm se $x^{-1}vxu^{-1} = 1$. Se nessun $x$ va bene, gli elementi non sono coniugati. Se $u$ e $v$ non hanno la lunghezza minima per i loro elementi, la maggiorazione resta giusta, poiché $M$ è più grande.
:::

::: solution exr:hypg-cone-types
1. Sia $T(g)$ l'insieme di tutti gli $h \in B(k)$ con $|gh| < |g|$, e sia $T(g) = T(g')$. Dimostriamo per induzione su $|h|$: se $h$ appartiene al tipo di cono di $g$, allora appartiene al tipo di cono di $g'$. Per simmetria, i tipi di cono sono allora uguali. Per $h = 1$ è vero. Sia $h = h_1s$ con $|h_1| = |h| - 1$ e $s \in S^{\pm1}$. Da $|gh| = |g| + |h|$ ottieni $|gh_1| = |g| + |h_1|$. Quindi per induzione $|g'h_1| = |g'| + |h_1|$. Supponi che $h$ non appartenga al tipo di cono di $g'$. Allora $|g'h| \leq |g'| + |h| - 1$, e $|g'h| \geq |g'h_1| - 1 \geq |g'| - 1$.

Sia $p$ l'elemento con $|p| = |g'| - 1$ su una geodetica $\sigma$ da $1$ a $g'h$. (Se $g' = 1$, tutti gli $h$ sono dello stesso tipo di cono.) Allora $d(p, g'h) \leq |h|$. L'elemento $g'$ giace su una geodetica da $1$ a $g'h_1$. È un lato di un triangolo i cui altri lati sono $\sigma$ e un lato da $g'h_1$ a $g'h$. Quindi $g'$ dista al più $\delta + 1$ da un punto $q \in \sigma$. Allora $|q|$ e $|g'|$ differiscono al più di $\delta + 1$, quindi $d(q, p) \leq \delta + 2$ e $d(g', p) \leq 2\delta + 3 \leq k$. Così $f = g'^{-1}p$ appartiene a $T(g') = T(g)$. Quindi $|gf| < |g|$ e
$$ |gh| \leq |gf| + |f^{-1}h| < |g| + d(p, g'h) \leq |g| + |h| . $$
Ciò contraddice $|gh| = |g| + |h|$. La palla $B(k)$ è finita, quindi c'è solo un numero finito di insiemi $T(g)$ e di tipi di cono.

2. *Parole minime.* Aggiungi alle lettere $S^{\pm1}$ una lettera $e$ di valore $1$. Ordina le lettere in modo che $e$ sia la prima e ordina le parole della stessa lunghezza come in un dizionario. Scrivi $w'$ per le parole con tutte le lettere, e $w$ per le parole senza $e$. Chiama $w$ minima se non esiste $w' < w$ con la stessa lunghezza e lo stesso valore. Se $w$ non è geodetica, allora possiamo scrivere alcune lettere $e$ davanti a una parola più corta, e $w$ non è minima. Quindi le parole minime sono le parole geodetiche che sono le prime tra tutte le parole geodetiche con il loro valore. Ogni elemento $g$ ha esattamente una parola minima, e la sua lunghezza è $|g|$. Ogni inizio di una parola minima è minimo, poiché potremmo sostituire l'inizio. Quindi $s_n$ è il numero di parole minime di lunghezza $n$.

*Gli stati.* Scrivi $w(i)$ per il valore delle prime $i$ lettere di $w$. Sia $K \geq 4\delta + 6$ un intero. Per una parola $w$ di lunghezza $n$, sia $E(w)$ l'insieme di tutti gli $h \in B(K)$ per cui esiste una parola $w' < w$ di lunghezza $n$ con valore $w(n)h$ e con $d(w(i), w'(i)) \leq K$ per ogni $i \leq n$. Per la parola vuota questo insieme è vuoto. Vale $w's' < ws$ esattamente quando $w' < w$, oppure $w' = w$ e $s' < s$. Quindi
$$ E(ws) = B(K) \cap \bigl( \{ s^{-1}hs' : h \in E(w), \; s' \text{ una lettera} \} \cup \{ s^{-1}s' : s' < s \} \bigr) . $$
Quindi $E(ws)$ dipende solo da $E(w)$ e da $s$.

*Affermazione: sia $w$ minima di lunghezza $n$ e sia $s \neq e$ una lettera. Allora $ws$ è minima esattamente quando $1 \notin E(ws)$.* Se $1 \in E(ws)$, allora $ws$ non è minima per definizione. Supponi che $ws$ non sia minima e sia $v$ la parola minima con lo stesso valore di $ws$. Allora $n - 1 \leq \ell(v) \leq n + 1$. Scrivi $j = n + 1 - \ell(v)$ lettere $e$ davanti a $v$ per ottenere una parola $w'$ di lunghezza $n + 1$. Vale $w' < ws$: per $j > 0$ perché la prima lettera di $ws$ non è $e$, e per $j = 0$ perché allora $ws$ è geodetica e $v$ è la prima parola geodetica. Dobbiamo mostrare che i due cammini restano entro $K$. Le parole $w$ e $v$ sono geodetiche e i loro estremi hanno distanza $1$. Quindi $(w(n) \mid v(\ell(v)))_1 \geq \frac12(n + n - 1 - 1) = n - 1$. Per il @lem:hypg-product $d(w(i), v(i)) \leq 4\delta$ per $i \leq n - 1$. Per $i = n$ e $n + 1$ ogni cammino compie al più due passi in più, e le lettere $e$ spostano il tempo al più di $2$. Quindi $d((ws)(i), w'(i)) \leq 4\delta + 4 + 2 \leq K$ per ogni $i$, e $1 \in E(ws)$.

*La serie.* La macchina parte dallo stato $\emptyset$. Nello stato $E$ legge una lettera $s \neq e$ e calcola l'insieme successivo $E'$ mediante la formula. Se $1 \in E'$, si ferma. Per l'affermazione legge esattamente le parole minime fino alla fine. Gli stati sono sottoinsiemi di $B(K)$, quindi sono finiti. Sia $M$ la matrice il cui elemento per gli stati $E$ ed $E'$ è il numero di lettere che conducono da $E$ ad $E'$. Allora $s_n$ è la somma degli elementi di $M^n$ nella riga di $\emptyset$. Quindi $\sum_n s_nt^n$ è la somma degli elementi di $(1 - tM)^{-1}$ in questa riga. Per la regola di Cramer ogni elemento è una funzione razionale con denominatore $\det(1 - tM)$, che vale $1$ per $t = 0$.

Per $F_2$ e una base abbiamo $s_n = 4 \cdot 3^{n-1}$ per $n \geq 1$, e la serie è $\frac{1 + t}{1 - 3t}$.
:::

::: solution exr:hypg-octagon-constant
Il programma dà $0$ per $B(1)$ con $9$ punti e per $B(2)$ con $65$ punti. Quindi ogni quattro punti lo danno. Queste palle hanno le distanze di un albero: una parola ridotta con al più $4$ lettere è geodetica, poiché nessuna parola ridotta con meno di $8$ lettere è $1$, tranne quella vuota.

Per $B(3)$ il programma dà $\eta = 2$. Esamina $\binom{457}{4} \approx 1.8 \cdot 10^9$ quaterne di punti, in pochi minuti. Prendi gli otto ottagoni attorno a un angolo della tassellazione. I loro centri formano un ciclo di lunghezza $8$ nel grafo di Cayley. Numerali con $-3, -2, \dots, 4$ in modo che il numero $0$ sia l'elemento $1$. I punti $-3, -1, 1, 3$ appartengono a $B(3)$. I vicini tra loro hanno distanza $2$, e le due coppie opposte hanno distanza $4$. Le tre somme sono $4$, $4$ e $8$, quindi $\eta \geq 2$.

Per il gruppo intero $\Gamma$ questi numeri danno solo la minorazione $\eta \geq 2$. Nessuna palla finita dà una maggiorazione. Che un certo $\eta$ funzioni per tutto $\Gamma$ segue dal @thm:qiso-octagon e dal @cor:hypg-invariant.
:::

::: solution exr:hypg-lean-sinh
Per definizione $\sinh x = \frac12(e^x - e^{-x})$. Per $x = \log(1 + \sqrt2)$ ottieni $\frac12 \bigl( 1 + \sqrt2 - \frac{1}{1 + \sqrt2} \bigr)$, e $\frac{1}{1 + \sqrt2} = \sqrt2 - 1$.

```lean
import Mathlib

example : Real.sinh (Real.log (1 + √2)) = 1 := by
  have h : (0 : ℝ) < 1 + √2 := by positivity
  have h2 : √2 * √2 = (2 : ℝ) := Real.mul_self_sqrt (by norm_num)
  rw [Real.sinh_eq, Real.exp_neg, Real.exp_log h]
  field_simp
  linarith
```
:::
