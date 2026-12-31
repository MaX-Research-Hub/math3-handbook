---
title: Soluzioni
source: content/G9-differential-topology/08-cobordism/solutions.md
source_hash: "b7aabd25"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:cobd-opening
1. Un esempio è una sfera privata di quattro dischi aperti, ed è connessa. Due cilindri sono un altro esempio, con due componenti. Un tubo cucito sulla prima superficie dà altri esempi.
2. Un intervallo unisce due dei tre punti. Un secondo intervallo va dal terzo punto al punto singolo. Così ci sono due componenti, e si possono aggiungere delle circonferenze.
3. Il suo bordo è una sola circonferenza, non due. Quindi è un cobordismo da $S^1$ a $\emptyset$, senza orientazione.
:::

::: answer chk:cobd-groups
1. Il diffeomorfismo conserva l'orientazione come applicazione $M \to -M$. Quindi $[M] = [-M] = -[M]$, e $2[M] = 0$.
2. Per $x = y$ di grado dispari $m$ il segno è $(-1)^{m \cdot m} = -1$. Quindi $x^2 = -x^2$, cioè $2x^2 = 0$.
3. Il toro e la bottiglia di Klein hanno classe $0$. La prima classe è $[\mathbb{R}P^2]$. La seconda è $5[\mathbb{R}P^2] = [\mathbb{R}P^2]$. Nessuna delle due superfici è bordo.
:::

::: answer chk:cobd-surgery
1. La bottiglia di Klein. Il tubo è cucito sulla sfera con un'estremità girata su se stessa. Il risultato ha $\chi = 0$ e non è orientabile.
2. Tre chirurgie con $\lambda = 3$, una su ogni sfera. Il cobordismo è formato da tre palle. Un altro modo consiste nell'unire prima le sfere con due chirurgie con $\lambda = 1$ e poi usare una chirurgia con $\lambda = 3$. Il suo cobordismo è una palla privata di due palle aperte più piccole.
3. Qui $\lambda = 2$ e $m = 4$, quindi il secondo membro è $(-1)^2 (1 + 1) = 2$. Il primo membro è $\chi(S^4) - \chi(S^1 \times S^3) = 2 - 0$.
:::

::: answer chk:cobd-framed
1. Un'applicazione costante di valore $c$ ha controimmagine vuota per ogni $y \neq c$, e $y$ è un valore regolare. Quindi l'insieme vuoto le corrisponde. Un altro è la circonferenza $(U, u_0)$, il cui riferimento si prolunga su un disco. Per questa circonferenza $\operatorname{lk}(U, U^+) = 0$.
2. Il numero è la somma su tutte le coppie: $\operatorname{lk}(K_1, K_1^+) + \operatorname{lk}(K_2, K_2^+) + 2 \operatorname{lk}(K_1, K_2) = -1 - 1 + 2 = 0$. Quindi $f$ è omotopa a un'applicazione costante.
3. Il vettore $\mathbf{x}$ e il vettore tangente compiono un giro nel piano, mentre $\mathbf{e}_3$ e $\mathbf{e}_4$ non si muovono. Quindi $\delta_1 = 1$ e $\delta = 1 + 1 = 0$. L'emisfero $\{ (t, \mathbf{x}) : t^2 + |\mathbf{x}|^2 = 1 , \ t \geq 0 \}$ in $[0, 2] \times \mathbb{R}^4$, con $\mathbf{x}$ nel piano, spiega questo fatto. Il suo riferimento è il vettore $(t, \mathbf{x})$ insieme a $\mathbf{e}_3$ e $\mathbf{e}_4$.
:::

::: answer chk:cobd-thom
1. Per il fibrato banale $D(E)$ è un cilindro, e tutte e due le circonferenze di bordo vanno in un unico punto. Quindi lo spazio di Thom è una sfera con due punti identificati. Per il fibrato di Möbius $D(E)$ è un nastro di Möbius con una sola circonferenza di bordo, e lo spazio di Thom è $\mathbb{R}P^2$.
2. Sì, purché anche $N \geq n + k + 1$. La sfera è bordo, quindi $c_M$ ha classe $0 \in \mathfrak{N}_n$. L'applicazione costante $\infty$ è buona con controimmagine vuota, quindi ha la stessa classe. La biiezione del @thm:cobd-thom rende le due applicazioni omotope.
3. La condizione su $k$ colloca il cobordismo $W$ di dimensione $n + 1$ nella dimensione $n + k + 1 \geq 2(n + 1) + 1$. Per $M$ stessa basta $k \geq n + 1$. La condizione su $N$ serve per le applicazioni $L_x$: le coppie $(x, u)$ formano una varietà di dimensione $n + k$, e questa deve essere minore di $N$.
:::

::: answer chk:cobd-numbers
1. $\sigma(M) = \sigma(-M) = -\sigma(M)$, quindi $\sigma(M) = 0$. Poiché $\sigma(\mathbb{C}P^2) = 1$, il piano $\mathbb{C}P^2$ non ha un diffeomorfismo di questo tipo.
2. $\sigma = 1 + 1 - 1 = 1$ e $\chi = 3 + 3 + 3 - 2 - 2 = 5$. Tutti e due i numeri mostrano che non è bordo orientato. Poiché $\chi$ è dispari, non è bordo nemmeno senza orientazione.
3. Nell'@eq:cobd-stokes, perché l'integrale su $W$ richiede un'orientazione. L'esempio $\mathbb{C}P^2 \sqcup \mathbb{C}P^2$ mostra che la condizione è necessaria. È il bordo di $[0, 1] \times \mathbb{C}P^2$ con l'orientazione sbagliata a un estremo, e ha segnatura $2$.
:::

::: answer chk:cobd-computing
1. La diagonale è $0$. Aggiungi il secondo vettore di base al primo. La matrice diventa $\begin{pmatrix} 2 & 1 & 1 \\ 1 & 0 & 1 \\ 1 & 1 & 0 \end{pmatrix}$ con il pivot $2$. Il resto è $\frac{1}{2} \begin{pmatrix} -1 & 1 \\ 1 & -1 \end{pmatrix}$ con il pivot $-\frac{1}{2}$, e poi resta $0$. La segnatura è $0$. La forma è degenere: $(1, 0, -1)$ è ortogonale a tutti i vettori.
2. $x_8$, $x_6x_2$, $x_4^2$, $x_4x_2^2$ e $x_2^4$. Il generatore $x_5$ richiede un compagno di grado $3$, e non ce n'è nessuno.
3. Sì. $\mathbb{C}P^1 = S^2$ è il bordo di $D^3$. Quindi il prodotto è il bordo di $D^3 \times \mathbb{C}P^3$.
:::

## Esercizi

::: solution exr:cobd-three-two
Una sfera privata di cinque dischi aperti ha cinque circonferenze di bordo. Chiama iniziali tre di esse e finali due, e assegna alle circonferenze le orientazioni che richiede la definizione. In generale sia $W$ un cobordismo di questo tipo. Chiudi le cinque circonferenze con dei dischi. Si ottiene una superficie chiusa, connessa e orientata di un certo genere $g \geq 0$, quindi
$$ \chi(W) = 2 - 2g - 5 = -3 - 2g . $$
Ogni $g \geq 0$ si realizza. Perciò i numeri sono $-3, -5, -7, \dots$ e la sfera privata di cinque dischi ha $\chi = -3$.
:::

::: solution exr:cobd-zero
(a) $[M] = 1 + 1 + 1 - 1 = 2$ e $[M'] = 2$. Quindi i due sono cobordanti.

(b) Un intervallo ha due estremi di segni opposti in $\partial W = M' - M$. Se tutti e due gli estremi stanno in $M$, i loro segni in $M$ sono opposti. Se uno sta in $M$ e l'altro in $M'$, hanno lo stesso segno. Se tutti e due stanno in $M'$, i segni in $M'$ sono opposti. Qui $M'$ ha solo punti positivi, quindi nessun intervallo ha tutti e due gli estremi in $M'$. Così tutti e due i punti di $M'$ sono uniti a punti positivi di $M$, e il punto positivo rimanente di $M$ è unito a quello negativo. I numeri sono $1$, $2$ e $0$.

(c) Guarda il punto negativo di $M'$. O è unito al punto negativo di $M$. Allora restano solo punti positivi, e i numeri sono $0$, $4$ e $0$. Oppure è unito a un punto positivo di $M'$. Allora il punto negativo di $M$ è unito a un punto positivo di $M$. Restano due punti positivi su ogni lato, e i numeri sono $1$, $2$ e $1$.
:::

::: solution exr:cobd-sphere-two
La palla $D^{n+1}$ è una. Per l'altra prendi la varietà chiusa $S^1 \times S^n$ e rimuovi una palla aperta. Il suo bordo è $S^n$, ed è connessa e orientabile. La palla è contraibile. In $S^1 \times S^n$ la circonferenza $S^1 \times \{w\}$ non incontra una certa palla piccola. La proiezione su $S^1$ la manda con grado $1$, anche dopo la rimozione della palla. Quindi il primo gruppo di omologia della seconda varietà non è $0$, e le due non sono diffeomorfe.

Sono infinite. Prendi una varietà compatta connessa orientabile $X_g$, la somma connessa di $g$ copie di $S^1 \times S^n$, e rimuovi una palla aperta. Per la @prop:tubn-sum-homology la dimensione di $H^1(X_g; \mathbb{R})$ è $g$ per $n \geq 2$ e $2g$ per $n = 1$. Rimuovere una palla non cambia $H^1$, poiché la palla si rincolla come cella di dimensione $n + 1$ lungo una sfera di dimensione $n$, e per $n = 1$ questa circonferenza è un bordo.
:::

::: solution exr:cobd-sphere-signature
*Dalla definizione.* $H^{2k}(S^{4k}; \mathbb{R}) = 0$ per $k \geq 1$, quindi la forma vive sullo spazio nullo e ha segnatura $0$. Per $S^{2k} \times S^{2k}$ siano $x$ e $y$ le classi che provengono da generatori dei due fattori. Allora $x^2 = y^2 = 0$ e $x \smile y = y \smile x$ è un generatore nel grado massimo. La matrice è $\begin{pmatrix} 0 & 1 \\ 1 & 0 \end{pmatrix}$, a meno di un segno che dipende dall'orientazione. Ha il vettore positivo $(1, 1)$ e il vettore negativo ortogonale $(1, -1)$. Quindi $\sigma = 0$.

*Dal teorema.* $S^{4k} = \partial D^{4k+1}$ e $S^{2k} \times S^{2k} = \partial(D^{2k+1} \times S^{2k})$. Tutti e due sono bordi di varietà compatte orientate, quindi la parte 2 dà $\sigma = 0$. Per il prodotto la parte 3 dà lo stesso, poiché $\sigma(S^{2k}) \sigma(S^{2k}) = 0$.
:::

::: solution exr:cobd-one
(a) Questa è la parte 2 della @prop:cobd-low. Una 1-varietà chiusa è un'unione finita di circonferenze, e ogni circonferenza delimita un disco con l'orientazione giusta.

(b) Sia $W$ una superficie compatta connessa con due circonferenze di bordo. Incolla su di essi due dischi. Il risultato $\Sigma$ è una superficie chiusa connessa, e $W$ è $\Sigma$ privato di due dischi aperti. Per il @cor:tubn-disc-complement, usato due volte, $W$ dipende solo da $\Sigma$, a meno di diffeomorfismo. Per il secondo disco lo usiamo nell'interno di $\Sigma$ privato del primo disco chiuso. Perciò l'elenco è: $\#^g \, T^2$ privato di due dischi per $g \geq 0$, e $\#^h \, \mathbb{R}P^2$ privato di due dischi per $h \geq 1$. Le superfici $\Sigma$ non sono diffeomorfe due a due. Anche le superfici $W$ non sono diffeomorfe due a due. Un diffeomorfismo di $W$ su $W'$ si prolunga alle superfici chiuse, poiché un diffeomorfismo di una circonferenza si prolunga al disco.

$W$ è orientabile esattamente quando lo è $\Sigma$, quindi esattamente per la prima famiglia. Vale $\chi(W) = \chi(\Sigma) - 2$. Il valore massimo di $\chi(\Sigma)$ è $2$, per la sfera. Quindi il cilindro ha la caratteristica di Eulero più grande, $\chi = 0$. Viene poi $\chi = -1$, un nastro di Möbius privato di un disco aperto.
:::

::: solution exr:cobd-handlebody
Il bordo di $D^3$ è una sfera. Un manico di indice $1$ toglie due dischi aperti dalla superficie di bordo e inserisce un tubo $D^1 \times S^1$. Una superficie connessa privata di due dischi disgiunti resta connessa, e il tubo è connesso e la tocca. Quindi $\partial V_g$ resta connessa. $V_g$ è orientabile, quindi il suo bordo è orientabile. Per $\chi$ usiamo l'@eq:hndl-euler-boundary. La palla ha $\chi = 1$, e ogni manico di indice $1$ la cambia di $-1$. Quindi $\chi(\partial V_g) = 2\chi(V_g) = 2(1 - g)$.

Sia $\Sigma$ una superficie orientabile connessa e chiusa. Per il @thm:hndl-surfaces essa è determinata a meno di un diffeomorfismo dalla sua caratteristica di Eulero $2 - 2g$. Quindi $\Sigma \cong \partial V_g$. Se questo diffeomorfismo inverte l'orientazione, usa $-V_g$. Per una superficie con più componenti prendi l'unione disgiunta.
:::

::: solution exr:cobd-rp-odd
(a) Su $M \times [-1, 1]$ sia $\hat\tau(x, t) = (\tau(x), -t)$. Questo è un diffeomorfismo senza punti fissi, e $\hat\tau \circ \hat\tau = \mathrm{id}$. Sia $W$ il quoziente, in cui $(x, t)$ e $\hat\tau(x, t)$ sono un unico punto. Ogni punto ha un intorno $V$ con $V \cap \hat\tau(V) = \emptyset$, e $V$ si manda in modo iniettivo in $W$. Quindi $W$ è una varietà con bordo, e la proiezione è un rivestimento a due fogli. È Hausdorff, poiché due orbite distinte di due punti hanno intorni disgiunti. $W$ è compatta come immagine di uno spazio compatto. Il suo bordo è il quoziente di $M \times \{-1, 1\}$. In ogni orbita c'è esattamente un punto $(x, 1)$. Quindi $\partial W \cong M$.

(b) Sia $\tau([z]) = [iz]$ per $z \in \mathbb{C}^k$, $|z| = 1$. È ben definita, poiché $i(-z) = -(iz)$, ed è un diffeomorfismo. Vale $\tau(\tau([z])) = [-z] = [z]$. Un punto fisso avrebbe $iz = z$ oppure $iz = -z$, il che è impossibile per $z \neq 0$. Quindi $\mathbb{R}P^{2k-1}$ è bordo.
:::

::: solution exr:cobd-double
Il doppio $D(W)$ è una varietà chiusa di dimensione dispari $\dim M + 1$. Quindi $\chi(D(W)) = 0$ per la @prop:pdual-odd-euler. È l'unione di due copie di $W$ con intersezione $M$. Ingrandiamo le copie con collari. Allora la successione di Mayer e Vietoris (il @thm:exc-mayer-vietoris) dà
$$ 0 = \chi(D(W)) = 2\chi(W) - \chi(M) . $$
Quindi $\chi(M) = 2\chi(W)$ è pari.
:::

::: solution exr:cobd-sum-signature
(a) Per l'@eq:cobd-sum $[M \mathbin{\#} N] = [M] + [N]$ in $\Omega_{4k}$. Per il @thm:cobd-signature $\sigma$ è un omomorfismo su questo gruppo.

(b) Sia $M$ una varietà di questo tipo. Diagonalizza la forma: ha $p$ quadrati positivi e $q$ quadrati negativi, e $p + q = b$ poiché è non degenere. Quindi $s = p - q$ soddisfa $|s| \leq b$, e $b - s = 2q$ è pari.

Sia ora $|s| \leq b$ e $s \equiv b$ modulo $2$. Allora $p = (b + s)/2$ e $q = (b - s)/2$ sono interi non negativi. Per $b = 0$ prendi $S^4$. Altrimenti prendi la somma connessa di $p$ copie di $\mathbb{C}P^2$ e $q$ copie di $-\mathbb{C}P^2$. Per la @prop:tubn-sum-homology le dimensioni di $H^2$ si sommano a $p + q = b$. Per (a) la segnatura è $p - q = s$.
:::

::: solution exr:cobd-cp-signature
Siano $a$ e $b$ i generatori di $H^2$ dei due fattori. In $\mathbb{C}P^2 \times \mathbb{C}P^2$ si ha $a^3 = b^3 = 0$ e $\langle a^2b^2, [M] \rangle = 1$. Le classi $a^2, ab, b^2$ formano una base di $H^4$ per il teorema di Künneth. I prodotti sono $a^2 \cdot b^2 = 1$, $ab \cdot ab = 1$, e tutti gli altri sono $0$. Le matrici sono
$$ \begin{pmatrix} 0 & 0 & 1 \\ 0 & 1 & 0 \\ 1 & 0 & 0 \end{pmatrix} \quad \text{e} \quad \begin{pmatrix} 1 \end{pmatrix} . $$
La prima è la somma ortogonale di $(1)$ su $ab$ e di $\begin{pmatrix} 0 & 1 \\ 1 & 0 \end{pmatrix}$ su $a^2, b^2$. Quindi la sua segnatura è $1 + 0 = 1$. La seconda è la forma di $\mathbb{C}P^4$ su $H^4$, che è generata da $a^2$, e la sua segnatura è $1$. La parte 3 del @thm:cobd-signature dà $1 \cdot 1 = 1$ per il prodotto, in accordo.

L'unione disgiunta ha segnatura $1 - 1 = 0$. Quindi la segnatura non vieta che sia bordo. Non permette di concludere che sia bordo. Infatti non è bordo di una varietà compatta orientata: per il @thm:cobd-ring le classi di $\mathbb{C}P^2 \times \mathbb{C}P^2$ e $\mathbb{C}P^4$ sono linearmente indipendenti.
:::

::: solution exr:cobd-cube
(a) Le controimmagini di $1$ sono $\zeta^j$ per $j = 0, 1, 2$ con $\zeta = e^{2\pi i/3}$. La derivata è la moltiplicazione per $3z^2$. Quindi il riferimento in $z$ è $(1/(3z^2), \ i/(3z^2))$. In $z = \zeta^j$ si ha $\zeta^{-2j} = \zeta^j$, per cui il primo vettore è $\frac{1}{3} \zeta^j$. Punta verso l'esterno rispetto a $0$, e il secondo vettore è il primo ruotato di $90$ gradi in senso antiorario. I tre punti hanno segno $+$, e il grado è $3$. Nel disegno i tre riferimenti si ottengono l'uno dall'altro con una rotazione di $120$ gradi.

(b) Il cobordismo è $W = \{ (s, z) : z^3 = e^{is} \}$. È fatto dei tre archi $z = e^{i(s + 2\pi j)/3}$. L'arco numero $j$ comincia in $\zeta^j$ e finisce in $\zeta^{j+1}$, con $\zeta^3 = \zeta^0$. Quindi i punti si scambiano in un ciclo. (Per ottenere prodotti vicini alle estremità, tieni $s$ fermo lì.) Il primo vettore del riferimento è $\frac{1}{3} z^{-2} = \frac{1}{3} e^{-2i(s + 2\pi j)/3}$. Mentre il punto si muove di $120$ gradi in senso antiorario, il riferimento ruota di $240$ gradi in senso orario. Rispetto alla direzione del raggio, si tratta di un giro completo in senso orario. Quindi alla fine il primo vettore punta di nuovo verso l'esterno rispetto a $0$, come deve essere.
:::

::: solution exr:cobd-sphere-bundle
(a) La funzione $q(v) = |v|^2$ è liscia sulla varietà $E$. In un punto $v$ con $|v| = 1$ la derivata nella direzione di $v$ nella fibra è $2$. Quindi $1$ è un valore regolare e $D(E) = \{ q \leq 1 \}$ è una varietà con bordo $S(E)$. È compatta, poiché $B$ è compatta e le fibre sono palle chiuse. Più in dettaglio, un numero finito di insiemi compatti copre $B$ in modo che $E$ sia banale su ognuno di essi, e lì $D(E)$ è un prodotto a meno di un omeomorfismo.

(b) Prendi $E = TB$ per una varietà compatta $B$. Per $B = S^2$ il fibrato tangente unitario è $SO(3) \cong \mathbb{R}P^3$ per l'@ex:cobd-rp3.

(c) Sia $\tau \colon M \to M$ lo scambio dei due punti di ogni fibra. È un diffeomorfismo senza punti fissi. Sia $E$ il quoziente di $M \times \mathbb{R}$ in cui $(x, t)$ e $(\tau(x), -t)$ sono un unico punto. Su un aperto $V$ di $B$ su cui $M$ è banale si ha $M = V \times \{ \pm 1 \}$, e $E$ è $V \times \mathbb{R}$ con i punti $(x, 1, t)$. Quindi $E$ è un fibrato in rette su $B$, e $|t|$ è una lunghezza. Ogni vettore di lunghezza $1$ è la classe di $(x, 1)$ per un unico $x \in M$. Quindi $S(E) \cong M$. La varietà $D(E)$ è $M \times [-1, 1]$ modulo $(x, t) \sim (\tau(x), -t)$. Questa è la varietà $W$ dell'@exr:cobd-rp-odd.
:::

::: solution exr:cobd-points
(a) Prendi $c \colon [0, 1] \to M$ liscia, costante vicino a $0$ e vicino a $1$. Il fibrato $c^*TM$ su $[0, 1]$ è banale. Quindi una base in $x$ si prolunga a basi $b(t)$ di $T_{c(t)}M$, costante vicino agli estremi. Sia $W = \{ (t, c(t)) \} \subset [0, 1] \times M$. La retta tangente a $W$ contiene un vettore con componente in $t$ uguale a $1$. I vettori $b_i(t)$ hanno componente in $t$ uguale a $0$, quindi formano un riferimento di $W$. Così $(W, b)$ è un cobordismo con framing da $(x, b(0))$ a $(y, b(1))$. Due basi in $y$ con la stessa orientazione sono collegate da un cammino di basi, poiché le matrici con determinante positivo sono connesse. Un'omotopia di riferimenti è un cobordismo con framing. Quindi per un dato cammino $c$ la classe dipende solo dall'orientazione. Se ci sono altri punti con framing, scegli $c$ nel loro complementare. Questo è possibile, poiché $M$ privato di un numero finito di punti è connesso per $n \geq 2$.

(b) Prendi una carta la cui immagine contenga una palla. Per (a) possiamo portare i punti all'interno della carta in $(\varepsilon, 0, \dots, 0)$ e $(-\varepsilon, 0, \dots, 0)$, e questo non cambia l'orientazione nella carta. In $[0, 1] \times \mathbb{R}^n$ sia $A$ la semicirconferenza $t^2 + y_1^2 = \varepsilon^2$, $t \geq 0$, $y_2 = \dots = y_n = 0$. Il suo riferimento è $\frac{1}{\varepsilon}(t, y_1, 0, \dots, 0), \mathbf{e}_2, \dots, \mathbf{e}_n$. Nel punto $y_1 = \varepsilon$ questo è $\mathbf{e}_1, \mathbf{e}_2, \dots, \mathbf{e}_n$. In $y_1 = -\varepsilon$ è $-\mathbf{e}_1, \mathbf{e}_2, \dots, \mathbf{e}_n$. La semicirconferenza incontra il livello $t = 0$ in modo ortogonale, e lì lo rendiamo un prodotto. Quindi è un cobordismo con framing da due punti con orientazioni opposte a $\emptyset$. Per (a) le basi possono essere due qualsiasi con queste orientazioni.

(c) Sia $(W, w)$ un cobordismo con framing in $[0, 1] \times M$. Questa varietà è orientata, quindi il riferimento orienta $W$. La somma dei segni su $\partial W$ è $0$ (@eq:oint-sum-zero). In un punto con $t = 1$ il segno è il segno $\epsilon$ del riferimento, a meno di un fattore comune. In un punto con $t = 0$ è $-\epsilon$ con lo stesso fattore, poiché il vettore uscente è opposto. Così tutti e due gli estremi hanno la stessa somma dei segni $d$.

Sia $d$ la somma dei segni di un insieme con framing. Se contiene due punti di segno opposto, porta uno di essi in una carta dell'altro con (a). Il segno non cambia, poiché $M$ è orientabile. Rimuovi tutti e due con (b). Alla fine restano $|d|$ punti dello stesso segno. Due insiemi di $|d|$ punti dello stesso segno sono cobordanti per (a), un punto dopo l'altro. Quindi le classi sono $\mathbb{Z}$. Per $M = S^n$ il @thm:cobd-pontryagin dà una biiezione di $\pi_n(S^n)$ con $\mathbb{Z}$. La somma dei segni delle controimmagini di un valore regolare è il grado.

(d) Un cobordismo con framing è una 1-varietà compatta, quindi il numero dei suoi punti di bordo è pari. Quindi il numero dei punti modulo $2$ è un invariante, e $\emptyset$ e un punto stanno in classi diverse. Poiché $M$ è connessa e non orientabile, esiste un laccio in $x$ che inverte l'orientazione. Può evitare un numero finito di altri punti. Per la (a) il punto $x$ con una base $b$ è cobordante a $x$ con una base dell'altra orientazione. Quindi due punti qualunque con framing sono insieme un bordo: porta uno in una carta dell'altro, cambiagli l'orientazione se serve, e usa la (b). Perciò ogni insieme con framing è cobordante a $\emptyset$ o a un punto, e tutti i punti con framing sono cobordanti tra loro.
:::

::: solution exr:cobd-mapping-torus
(a) Il bordo di $M \times D^2$ è $(-1)^m M \times S^1$ con $m = \dim M$, come nella dimostrazione del @thm:cobd-group. Quindi $M \times S^1$ è il bordo orientato di $(-1)^m (M \times D^2)$.

(b) Tutta la coomologia ha coefficienti reali. Scrivi $T = T_\varphi$. È orientata, poiché $\varphi$ conserva l'orientazione. Sia $F \subset T$ la fibra in $t = 0$. Allora $H^j(T, F) \cong H^j([0, 1] \times F, \{0, 1\} \times F) \cong H^{j-1}(F)$. La classe di $a \in H^{j-1}(F)$ è rappresentata da $\rho'(t) \, dt \wedge \alpha$. Qui $\alpha$ è una forma chiusa nella classe $a$, e $\rho \colon [0, 1] \to [0, 1]$ è liscia, uguale a $0$ vicino a $0$ e a $1$ vicino a $1$. La successione esatta di $(T, F)$ è
$$ H^{2k-1}(F) \xrightarrow{\ \psi\ } H^{2k-1}(F) \xrightarrow{\ \Delta\ } H^{2k}(T) \xrightarrow{\ i^*\ } H^{2k}(F) \xrightarrow{\ \psi\ } H^{2k}(F) . $$
L'applicazione $\psi$ confronta i due estremi di $[0, 1] \times F$, quindi è $\pm (1 - \varphi^*)$. Sia $L$ l'immagine di $\Delta$.

*$L$ è isotropo.* Due classi di $L$ sono rappresentate da $\rho' dt \wedge \alpha$ e $\rho' dt \wedge \alpha'$. Il prodotto è $0$ poiché $dt \wedge dt = 0$.

*$L$ ha metà della dimensione.* Per esattezza
$$ \dim L = \dim \operatorname{coker}(1 - \varphi^* | H^{2k-1}(F)) , \qquad \dim H^{2k}(T) - \dim L = \dim \ker(1 - \varphi^* | H^{2k}(F)) . $$
L'accoppiamento $(a, b) \mapsto \langle a \smile b, [F] \rangle$ di $H^{2k-1}(F)$ con $H^{2k}(F)$ è non degenere, e $\varphi^*$ lo conserva. Sia $\varphi_*$ l'inverso di $\varphi^*$. Allora
$$ \langle (a - \varphi^* a) \smile b, [F] \rangle = \langle a \smile (b - \varphi_* b), [F] \rangle . $$
Quindi le classi $b$ ortogonali all'immagine di $1 - \varphi^*$ sono il nucleo di $1 - \varphi_*$ su $H^{2k}(F)$. Questo è lo stesso spazio del nucleo di $1 - \varphi^*$. La dimensione dello spazio ortogonale è la dimensione del conucleo. Quindi i due numeri sono uguali, e $\dim H^{2k}(T) = 2 \dim L$. Per il @lem:cobd-half si ha $\sigma(T) = 0$.
:::

::: solution exr:cobd-rp4
(a) Sia $M = \partial W$ con l'inclusione $i$. Lungo $M$ si ha $TW = \mathbb{R} \oplus TM$ con il vettore uscente in prima posizione. Quindi un laccio in $M$ inverte l'orientazione di $M$ esattamente quando lo fa in $W$. Questo significa che $w_1(M) = i^* w_1(W)$. La classe fondamentale $[M]$ modulo $2$ è il bordo della classe di $(W, M)$, quindi $i_*[M] = 0$. Quindi
$$ \langle w_1(M)^n, [M] \rangle = \langle i^* (w_1(W)^n), [M] \rangle = \langle w_1(W)^n, i_*[M] \rangle = 0 . $$
Il numero è additivo rispetto alle unioni disgiunte. Se $M$ e $M'$ sono cobordanti, $M \sqcup M'$ è bordo e quindi i due numeri sono uguali.

(b) $\mathbb{R}P^4$ non è orientabile, quindi $w_1(\mathbb{R}P^4)$ non è $0$. È il generatore $a$ di $H^1(\mathbb{R}P^4; \mathbb{Z}/2) = \mathbb{Z}/2$. Poiché $a^4 \neq 0$, il numero è $1$. Per il prodotto siano $a$ e $b$ i generatori dei due fattori, con $a^3 = b^3 = 0$. Allora $w_1 = a + b$ e
$$ (a + b)^4 = \tbinom{4}{2} a^2b^2 = 6a^2b^2 = 0 \pmod 2 . $$
Quindi il numero è $0$. Qui abbiamo usato la regola indicata per il prodotto.

Prendi le coppie $(\chi \bmod 2, \ w_1^4)$. Sono $(1, 1)$ per $\mathbb{R}P^4$ e $(1, 0)$ per $\mathbb{R}P^2 \times \mathbb{R}P^2$. Per l'unione disgiunta otteniamo $(0, 1)$ e per $\emptyset$ otteniamo $(0, 0)$. Le quattro coppie sono diverse, quindi questi sono quattro elementi di $\mathfrak{N}_4$.
:::

::: solution exr:cobd-arf
Usiamo $\delta$ per le circonferenze in $S^{n+2}$, quindi con $n + 1$ vettori di riferimento. Il riferimento $v$ e l'orientazione di $S^{n+2}$ orientano $S$. Così una circonferenza in $S$ ammette un campo normale. Assegna a ogni circonferenza la direzione $\tau$ per cui $(v, \nu, \tau)$ è positivo. Se sostituiamo $\nu$ con $-\nu$, allora $\tau$ diventa $-\tau$. Il laccio $(v, \nu, \tau)$ viene modificato da una rotazione costante, quindi la sua classe $\delta_j$ non cambia. Perciò $q(C)$ non dipende da $\nu$.

Nella parte (e) abbiamo bisogno di $q$ in un caso leggermente più generale. Sia $(W, w)$ una 3-varietà con framing in $[0, 1] \times S^{n+2}$. Non contiene un certo punto della sfera, quindi è contenuta in $[0, 1] \times \mathbb{R}^{n+2} \subset \mathbb{R}^{n+3}$. Sia $N \subset W$ una superficie chiusa con un campo normale $o$ in $W$. Per un'unione $C$ di $r$ circonferenze in $N$ sia $q_N(C) = \sum_j \delta_j + r$, dove $\delta_j \in \pi_1(SO(n+3))$ è la classe del laccio $(w, o, \nu, \tau)$. Alla fine $N = S$ si ha $o = \partial_t$, e questo vettore è costante. Quindi $q_N = q$ lì per il @lem:cobd-rotations. Le dimostrazioni di (a) e (b) valgono per $q_N$ con i vettori $(w, o)$ al posto di $v$.

(a) Possiamo eliminare le componenti di $F$ senza bordo. Sia $r$ il numero di circonferenze di $C = \partial F$. Usiamo il conteggio della parte 2 della dimostrazione del @thm:cobd-hopf-classes, con $F$ al posto di $P$ e il campo uscente $\nu$ al posto di $o$. La regione $F$ ha una base positiva $(a_1, a_2)$ dei suoi piani tangenti, e i lacci di $(v, a_1, a_2)$ su $\partial F$ hanno somma $0$. Con i numeri $\rho_j$ di giri questo dà $\sum \delta_j = \sum \rho_j$ modulo $2$. Gli zeri sulla superficie chiusa $\hat F$ danno $r + \sum_j \rho_j = \chi(\hat F)$, e questo è pari. Quindi $q(C) = \sum_j \delta_j + r = 0$.

(b) *La somma dei lacci.* In un incrocio siano $\tau$ e $\tau'$ le direzioni di $C$ e $C'$. Generano il piano tangente, quindi l'angolo $\theta$ fra loro è minore di $180$ gradi. Per prima cosa rendiamo il campo $v$ e la metrica costanti vicino all'incrocio con un'omotopia. L'arrotondamento taglia tutte e due le circonferenze nell'incrocio. Aggiunge un breve cammino su cui la direzione ruota da $\tau$ a $\tau'$ di un angolo $\theta$, e un breve cammino su cui essa ruota da $\tau'$ a $\tau$ di un angolo $-\theta$. I due cammini di riferimenti sono lo stesso cammino a senso opposto. Perciò in $H_1(SO(n+2)) = \pi_1(SO(n+2))$ la somma dei lacci di $C''$ è la somma dei lacci di $C$ e $C'$.

*Il numero di circonferenze.* Considera gli incroci uno dopo l'altro. Se i due archi stanno in un'unica circonferenza, il raccordo la taglia in due. Se stanno in due circonferenze, le unisce in una sola. Qui si usa che le direzioni combaciano. Così il numero di circonferenze cambia di $\#(C \cap C')$ modulo $2$. Tutti e due i fatti insieme danno la formula per $q(C'')$.

*La funzione sull'omologia.* Modulo $2$ la classe di $C''$ è $[C] + [C']$, poiché $C''$ differisce da $C \cup C'$ per i bordi di piccoli triangoli. Le circonferenze standard generano $H_1(S; \mathbb{Z}/2)$, quindi raccordando gli incroci ogni classe è rappresentata da un certo $C$. Siano $C$ e $C'$ rappresentanti della stessa classe $x$. Sposta leggermente $C'$ in modo che sia trasversale a $C$. Questo non cambia $q(C')$. Il numero $\#(C \cap C')$ è $x \cdot x = 0$ modulo $2$, poiché $C$ può essere allontanata da sé lungo $\nu$. Il raccordo $C''$ ha classe $0$. Quindi ogni curva chiusa in $S$ trasversale a $C''$ la incontra un numero pari di volte. Colora i punti di ogni componente di $S \setminus C''$ secondo la parità del numero di intersezioni lungo un cammino da un punto base nella stessa componente di $S$. Il colore cambia a ogni circonferenza di $C''$. Quindi $C''$ è il bordo della regione $F$ di un dato colore, e $q(C'') = 0$ per la (a). Quindi $q(C) + q(C') + 0 = 0$, cioè $q(C) = q(C')$. Quindi $q$ è una funzione su $H_1(S; \mathbb{Z}/2)$ e la formula per i raccordi è quella dell'esercizio.

(c) Sia $W$ il prodotto $[0, 1] \times S$ con un manico $D^2 \times D^1$ di indice $2$ attaccato all'estremità superiore lungo $C$ con la striscia data da $\nu$. Questa è la traccia della chirurgia.

*$W$ è contenuto in $[0, 1] \times S^{n+2}$.* La proiezione su $S$ si prolunga a un'applicazione $W \to S^{n+2}$, poiché $S^{n+2}$ è semplicemente connessa. Insieme a una funzione verso $[0, 1]$ che vale $0$ e $1$ sui due estremi si ottiene un'applicazione di $W$ in $[0, 1] \times S^{n+2}$. Poiché $n + 2 \geq 2 \cdot 2 + 1$, la rendiamo un embedding sul bordo superiore, e poi un prodotto vicino agli estremi. Poiché $n + 3 \geq 7 = 2 \cdot 3 + 1$, la rendiamo un embedding di $W$ senza modifiche vicino agli estremi. Questo è il metodo della @prop:trnv-discs, come nella dimostrazione del @lem:cobd-one-circle. Qui si usa che $n \geq 4$.

*Il riferimento si prolunga.* Il manico si può comprimere alla sua anima insieme alla regione di attaccamento. Così basta prolungare $v$ da $C$ al disco anima $D$. Il fibrato normale di $W$ su $D$ è banale. Sia $u$ un suo riferimento, e sia $\nu$ anche il campo su $D$ normale a $D$ in $W$ che prolunga $\nu$ da $C$. Su $C$ si ha $v = u \cdot g$ per un laccio $g$ in $SO(n)$. Il riferimento $(u, \nu)$ di $D$ fa di $(C, (u, \nu))$ un bordo con framing, così il suo numero $\delta$ è $0$. Il numero di $(C, (v, \nu))$ è $q(C) = 0$. I due numeri differiscono per la classe di $g$ in $\pi_1(SO(n+1))$. Così questa classe è $0$, e $g$ è banale in $\pi_1(SO(n))$ per il @lem:cobd-rotations. Quindi $v$ è omotopo a $u$ su $C$, e si prolunga su $D$.

Così $W$ è un cobordismo con framing da $S$ alla superficie $S'$ dopo la chirurgia. La sua caratteristica di Eulero è più grande di $2$. È connessa, poiché $S \setminus C$ è connessa. Quindi il suo genere è più piccolo di $1$.

(d) *Connessa.* Un manico di indice $1$, attaccato con l'orientazione giusta, unisce due componenti. La costruzione della (c) lo colloca, e il riferimento si prolunga perché $SO(n)$ è connesso. Quindi sia $S$ connessa.

*Genere 0.* Allora $S$ è una sfera e $W = [0, 1] \times S \cup D^3$ si può collocare come in (c), poiché $S^2 \to S^{n+2}$ è omotopa a un'applicazione costante. Il riferimento si prolunga su $D^3$ se $\pi_2(SO(n)) = 0$, cioè se ogni applicazione $S^2 \to SO(n)$ è omotopa a un'applicazione costante. Per $n = 3$ una tale applicazione si solleva a $S^3$, il rivestimento doppio di $SO(3)$. Un'applicazione liscia $S^2 \to S^3$ non prende un certo valore, quindi è omotopa a un'applicazione costante. Il passo da $n$ a $n + 1$ è quello del @lem:cobd-rotations: l'insieme $Z$ lì ha codimensione $n \geq 3$. Quindi un'applicazione $S^2 \to SO(n + 1)$ si può spostare via da $Z$, e poi portare in $SO(n)$. Quindi una sfera con framing è cobordante a $\emptyset$.

*Una circonferenza per ogni classe.* Sia $x \neq 0$ una classe in $H_1(S; \mathbb{Z}/2)$ e sia $C$ una rappresentazione con il minor numero possibile di circonferenze. Se $C$ ha due o più circonferenze, esiste un arco che unisce due circonferenze diverse e non incontra $C$ nel frattempo. Altrimenti ogni componente di $S \setminus C$ toccherebbe una sola circonferenza, e allora $S$ non sarebbe connesso. Taglia le due circonferenze e uniscile lungo i due lati dell'arco. La classe modulo $2$ resta la stessa, e c'è una circonferenza in meno. Questa è una contraddizione. Quindi $x$ è rappresentata da una circonferenza, e questa circonferenza non separa $S$, poiché $x \neq 0$.

*Riduzione.* Quindi se $q(x) = 0$ per un certo $x \neq 0$, la parte (c) riduce il genere di $1$. Se il genere è almeno $2$ e $q(x) = 1$ per ogni $x \neq 0$, allora $q(e_1 + e_2) = 1 + 1 + 0 = 0$, una contraddizione. Possiamo quindi procedere finché $S$ è una sfera, e allora $\emptyset$, oppure un toro con $q = 1$ sulle tre classi non nulle.

*Due questi tori sono cobordanti.* Poiché $n + 3 \geq 7 > 3 + 3$, possiamo spostare due cobordismi con framing in modo che siano disgiunti. Quindi l'unione disgiunta delle superfici con framing è una somma delle classi. Siano $T$ e $T'$ due tori con framing con $q = 1$ su tutte le classi non nulle, e uniamoli in una superficie $S$ di genere $2$ con base $e, f, e', f'$. Per $x = e + e'$ si ha $q(x) = 1 + 1 + 0 = 0$. Fai la chirurgia (c) lungo una circonferenza $C$ nella classe $x$. Sia $y = f + f'$. Allora $q(y) = 0$ e $x \cdot y = 1 + 1 = 0$. Quindi possiamo rappresentare $y$ con circonferenze disgiunte da $C$. Se incontrano $C$, prendi due intersezioni che sono vicine lungo $C$, taglia lì, e ricongiungi lungo i due lati dell'arco di $C$ tra loro. Lo stesso vale per $e$, poiché $x \cdot e = 0$. Queste circonferenze si trovano anche nel nuovo toro $S'$, con gli stessi riferimenti. Lì $e \cdot y = 1$, quindi $y$ non è $0$ in $S'$, e $q(y) = 0$. Per la riduzione $S'$ è cobordante a $\emptyset$. Quindi $[T] + [T'] = 0$ per tutti questi $T$ e $T'$. Con $T' = T$ questo dice $2[T] = 0$. Quindi $[T'] = [T'] + 2[T] = [T]$. Quindi ci sono al più due elementi.

(e) Sia $(W, w)$ un cobordismo con framing da $S$ a $S'$. Per il @cor:mrse-cobordism esiste una funzione di Morse $h \colon W \to [0, 1]$ con $S = h^{-1}(0)$ e $S' = h^{-1}(1)$, con un punto critico su ogni livello critico. Per un livello $c$ non critico sia $N_c = h^{-1}(c)$ con il campo normale $o$ nella direzione di crescita di $h$, e sia $q_c = q_{N_c}$ come all'inizio. Tra due livelli critici le superfici e le circonferenze si muovono senza salti, quindi l'invariante di Arf di $q_c$ non cambia. Ora $c$ attraversi un livello critico, da $N$ a $N'$.

*Indice 0 oppure 3.* Una piccola sfera appare o scompare. Questo non cambia $H_1$ né $q$.

*Indice 1.* Due dischi di $N$ vengono sostituiti da un tubo. Le circonferenze esterne ai dischi passano di livello senza salto, quindi $q$ non cambia su di esse. Se i dischi stanno in componenti diverse, le vecchie circonferenze della base sono ancora una base di $H_1(N'; \mathbb{Z}/2)$. Quindi l'invariante è lo stesso. Se stanno nella stessa componente, ci sono due elementi di base in più. Uno è la circonferenza $e$ attorno al tubo. Possiamo farla scorrere fino al bordo di uno dei due dischi in $N$, quindi $q(e) = 0$ per la (a). L'altro è una classe $f$ che attraversa il tubo una volta, quindi $e \cdot f = 1$. Aggiungi gli elementi vecchi della base a $f$ in modo che $f$ sia ortogonale a tutti loro. La nuova somma dell'esercizio ha un termine in più $q(e)q(f) = 0$. Quindi l'invariante di Arf è lo stesso.

*Indice 2.* Leggi il passo nel verso opposto, con $-h$. Allora ha indice $1$. Il campo $o$ diventa $-o$. Se sostituiamo anche $\nu$ con $-\nu$, i riferimenti cambiano di una rotazione costante, quindi $q$ è lo stesso.

Quindi $S$ e $S'$ hanno lo stesso invariante di Arf.

(f) In $\mathbb{R}^3$ sia $U$ la circonferenza con un riferimento $u$ di due vettori che compie un giro in più di $u_0$. Allora $\delta(U, u) = 1$, quindi $\delta_1 = 0$: il laccio $(u, \tau)$ in $SO(3)$ è banale. In $\mathbb{R}^3 \times \mathbb{R}^3 = \mathbb{R}^6$ prendi il toro $S = U \times U$ con il riferimento dei quattro vettori $u$ di tutti e due i fattori. Quindi $n = 4$. Per $n > 4$ aggiungi $n - 4$ vettori costanti. La circonferenza $e = U \times \{x\}$ ha il vettore normale $\nu = \tau(x)$ del secondo fattore. Lungo $e$ i vettori del secondo fattore sono costanti. Quindi il laccio $(v, \nu, \tau)$ è l'immagine di $(u, \tau)$ a meno di una rotazione costante, ed è banale. Perciò $q(e) = 0 + 1 = 1$. Allo stesso modo $q(f) = 1$ per $f = \{x\} \times U$, e $e \cdot f = 1$. L'invariante di Arf è $q(e)q(f) = 1$.

Per (e) questo toro non è cobordante a $\emptyset$. Quindi per (d) esistono esattamente due classi. L'invariante di Arf è additivo rispetto alle unioni disgiunte, e dà $\pi_{n+2}(S^n) \cong \mathbb{Z}/2$ per $n \geq 4$.
:::

::: solution exr:cobd-even
Il programma è il test `TestEven` in `examples/G9/cobordism/`.

(a) Con al massimo due addendi $\pm E_8$ e una copia da una a tre della forma precedente, le 1000 matrici hanno queste segnature.

| segnatura | $-16$ | $-8$ | $0$ | $8$ | $16$ |
|---|---|---|---|---|---|
| numero di forme | 77 | 175 | 496 | 170 | 82 |

Quindi l'unico resto modulo $8$ è $0$. Conosciamo la risposta per queste forme. Una trasvezione non cambia la segnatura, e la segnatura della somma è $8$ volte il numero di copie di $E_8$ meno $8$ volte il numero di copie di $-E_8$. Quindi il calcolo verifica l'@alg:cobd-signature. Un teorema aritmetico afferma che $8$ divide la segnatura di *ogni* forma a coefficienti interi, con diagonale pari e con determinante $\pm 1$. L'esperimento non lo dimostra.

(b) Per le somme di una a nove copie di $(\pm 1)$ tutti e otto i resti compaiono in 1000 forme.

| resto modulo $8$ | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 |
|---|---|---|---|---|---|---|---|---|
| numero di forme | 173 | 187 | 83 | 98 | 71 | 79 | 110 | 199 |

La differenza è la diagonale. Anche queste forme hanno determinante $\pm 1$, ma ammettono un vettore $x$ con $Q(x, x)$ dispari. Nessun cambio di base lo elimina.
:::

::: solution exr:cobd-lean
Un sottospazio su cui $Q(x, x) \neq 0$ per ogni $x \neq 0$ incontra $L$ solo in $0$. Quindi la sua dimensione è al più $2r - r = r$. Questo vale sia per $P$ che per $N$, e la somma delle due dimensioni è $2r$.

```lean
import Mathlib.Basic.Real.Basic
import Mathlib.LinearAlgebra.BilinearForm.Basic
import Mathlib.LinearAlgebra.FiniteDimensional.Lemmas

open Module

theorem half_isotropic {V : Type*} [AddCommGroup V] [Module ℝ V]
    [FiniteDimensional ℝ V] (B : LinearMap.BilinForm ℝ V)
    (L P N : Submodule ℝ V) (hL : ∀ x ∈ L, ∀ y ∈ L, B x y = 0)
    (hdim : 2 * finrank ℝ L = finrank ℝ V)
    (hP : ∀ x ∈ P, x ≠ 0 → 0 < B x x) (hN : ∀ x ∈ N, x ≠ 0 → B x x < 0)
    (h : IsCompl P N) : finrank ℝ P = finrank ℝ N := by
  have small : ∀ Q : Submodule ℝ V, (∀ x ∈ Q, x ≠ 0 → B x x ≠ 0) →
      finrank ℝ L + finrank ℝ Q ≤ finrank ℝ V := by
    intro Q hQ
    have hd : Disjoint L Q := by
      rw [Submodule.disjoint_def]
      intro x hx hy
      by_contra h0
      exact hQ x hy h0 (hL x hx x hx)
    exact Submodule.finrank_add_finrank_le_of_disjoint hd
  have h1 := small P fun x hx h0 => (hP x hx h0).ne'
  have h2 := small N fun x hx h0 => (hN x hx h0).ne
  have h3 := Submodule.finrank_add_eq_of_isCompl h
  omega
```

La simmetria non viene usata qui. Serve un passo prima: una forma simmetrica ammette una base in cui essa è diagonale, e questa base dà $P$ e $N$.
:::
