---
title: Soluzioni
source: content/G9-differential-topology/09-h-cobordism-theorem/solutions.md
source_hash: "d652e50d"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:hcob-opening
1. Il bordo superiore dopo la striscia è formato da due circonferenze e il coperchio ne chiude una. Questa circonferenza percorre la striscia una volta. Quindi $D_2 = (1)$ oppure $D_2 = (-1)$, secondo l'orientazione dell'anima.
2. Lo spazio $S^2 \times D^4$ privato di una piccola palla è, rispetto al suo bordo interno, una decomposizione con un manico di indice $2$. Il complesso $C$ è $\mathbb{Z}$ in grado $2$ e $0$ altrove, quindi $H_2(W, V) = \mathbb{Z}$.
3. Sì. La successione esatta dà $\chi(W) = \chi(V)$. I gruppi con coefficienti in $\mathbb{Z}/2$ si annullano anch'essi e per il @thm:hndl-duality anche $H_*(W, V'; \mathbb{Z}/2)$ si annulla. Quindi $\chi(W) = \chi(V')$.
:::

::: answer chk:hcob-statement
1. $W$ è compatto, poiché $V$ è chiuso. È semplicemente connesso, poiché ha lo stesso tipo di omotopia di $V$, e tutti e due gli estremi sono copie di $V$. L'insieme $V \times 0$ è un retratto per deformazione, quindi $H_*(W, V) = 0$. La dimensione deve essere almeno $6$, quindi $\dim V \geq 5$.
2. Sì. È diffeomorfo a $S^{n-1} \times [\frac12, 1]$ con $x \mapsto (x/|x|, |x|)$, se la palla ha centro $\mathbf{0}$ e raggio $\frac12$. Quindi è un h-cobordismo da $S^{n-1}$ a $S^{n-1}$.
3. La riga «connesso». Se $W$ è un h-cobordismo e $V$ ha due componenti, allora $W$ ha due componenti a sua volta, e $V'$ ne ha una in ognuna. Quindi applica il teorema a ogni componente.
:::

::: answer chk:hcob-first
1. Lo 0-manico è il disco e la sua sfera di cintura è tutta la circonferenza di bordo. La striscia unisce questa circonferenza alla regione a sinistra. Quindi la sfera di attaccamento dell'1-manico è composta da due punti, e uno di essi è il punto della circonferenza dove la striscia termina.
2. La sfera di cintura dello 0-manico è tutta la sfera $\partial D^n$. La sfera di attaccamento ha due punti. Se uno sta su $V$ e l'altro su $\partial D^n$, allora l'intersezione è esattamente un punto, e i punti sono trasversali a una parte aperta del livello.
3. Per il grafico. Poiché $S$ è trasversale a $B = \{ x = 0 \}$, la proiezione di $S$ su $x$ è un diffeomorfismo locale nel punto comune. Quindi vicino a $B$ la sfera $S$ è il grafico di una funzione di $x$.
4. Il teorema richiede che $h_\beta$ sia attaccato a $Y \cup h_\alpha$. Poiché tutti i manici dello stesso indice sono attaccati contemporaneamente con immagini disgiunte, possiamo scegliere qualsiasi ordine. Gli altri arrivano dopo e vengono trascinati dal diffeomorfismo.
:::

::: answer chk:hcob-whitney
1. La dimensione $5$ serve quando il disco diventa un embedding (@prop:trnv-discs). La codimensione $3$ di $M$ è $s \geq 3$. Serve quando il disco viene allontanato da $M$, poiché un disco di dimensione $2$ in posizione generale non incontra una sottovarietà di codimensione almeno $3$.
2. Il rango di $\xi$ è $r - 1 = 1$ e quello di $\zeta$ è $s - 1 = 2$. Quindi un vettore $\mathbf{v}_1$ in un fibrato di rango $3$ deve essere prolungato dal bordo al disco.
3. La curva appartiene ai punti con $x \neq 0$. Il foglio $N$ ha solo punti con $x = 0$ in queste coordinate.
4. Il riferimento $\mathbf{v}$ ritorna in $q$ lungo tutti e due i lati della lente. Le due versioni combaciano solo se hanno la stessa orientazione, e l'@eq:hcob-sign-frame dice che questo significa segni opposti. Senza il riferimento non esistono coordinate in cui tutti e due i fogli siano diritti.
:::

::: answer chk:hcob-second
1. Abbiamo bisogno di $2 \leq \lambda$ e $\lambda + 1 \leq 3$. Quindi solo $\lambda = 2$.
2. Per $\lambda = n - 2$ la sfera di attaccamento ha codimensione $2$ in $N$, e il suo complementare non è per forza semplicemente connesso. Per $n = 4$ e $\lambda = 2$ si attacca un 2-manico a $D^4$ lungo una circonferenza banale in $S^3$ con il framing $0$. Il nuovo bordo è $S^2 \times S^1$, e il suo gruppo è $\mathbb{Z}$.
3. Per $n = 4$ i livelli hanno dimensione $3$. Lì due circonferenze omotope possono non essere isotope, poiché esistono i nodi, quindi il @lem:hcob-circles non vale. Nel Passo 2 i manici duali hanno indice $2$ e $3$, e una cella di dimensione $2$ può cambiare il gruppo fondamentale. Quindi $N_2$ non è per forza semplicemente connesso.
4. $c_1$ cala di uno e $c_3$ cresce di uno. I segni di tutti e due sono $-1$, quindi la somma alternata non cambia.
:::

::: answer chk:hcob-matrix
1. La matrice è $I - 3E_{21}$. Il primo manico scorre tre volte sopra il secondo, ogni volta con segno $-1$.
2. Le sue colonne formano una base del gruppo abeliano libero $C_{\lambda+1}$. Quindi ogni vettore della base standard è una combinazione intera di queste. I coefficienti formano una matrice inversa intera.
3. Il turno successivo non usa la vecchia forma. Riparte dal fatto che il nuovo complesso è esatto, sceglie nuovi elementi $b_\alpha$ e scorre di nuovo. Conta solo il numero di $\lambda$-manici, e diminuisce a ogni turno.
4. Nel Passo 3. La decomposizione si legge da $V'$, e il @thm:hcob-second-cancellation richiede che l'estremo inferiore sia semplicemente connesso.
:::

::: answer chk:hcob-spheres
1. Il gruppo $H_3(W, V) \cong H_3(M, B) = \mathbb{Z}^2$ non è $0$. Quindi il @thm:hcob-h-cobordism non si applica. Gli estremi semplicemente connesse non sono un problema.
2. Un'applicazione lineare che lascia invariata la sfera unitaria è ortogonale. Per un'applicazione di questo tipo la formula $\rho u \mapsto \rho \varphi^{-1}(u)$ è un'applicazione lineare del disco, quindi è un diffeomorfismo.
3. L'h-cobordismo $W$ ha dimensione $\dim V + 1$, e il teorema richiede che questa sia almeno $6$.
4. Il teorema di van Kampen usa i pezzi $S^2 \times D^k$ e $S^2 \times S^{k-1}$. Per $k \geq 3$ la sfera $S^{k-1}$ è semplicemente connessa, quindi tutti e due i pezzi lo sono. Per $k = 2$ il pezzo $P^\circ \times S^1$ ha il gruppo aggiuntivo $\mathbb{Z}$, e l'incollaggio lo elimina. Quindi il risultato è lo stesso, ma l'argomentazione è più lunga.
:::

::: answer chk:hcob-limits
1. Tutte hanno torsione $0$, quindi per il @thm:hcob-s-cobordism ognuna di esse è un cilindro $V \times [0, 1]$. In particolare ogni varietà h-cobordante a $V$ è diffeomorfa a $V$.
2. Per il @lem:hcob-elementary ogni matrice a coefficienti interi con determinante $\pm 1$ è un prodotto di matrici elementari e di una matrice diagonale con elementi $\pm 1$. Quest'ultima è una matrice $(\pm 1)$ di dimensione $1$, ingrandita, coniugata con una matrice che scambia due coordinate. Il gruppo è commutativo, quindi anche la sua classe è $0$.
3. Incolla un disco $D^4$ a ogni estremo di $W$. Il risultato $\Sigma$ è semplicemente connesso e ha l'omologia di $S^4$. Per ipotesi è diffeomorfo a $S^4$. Per il @thm:tubn-disc possiamo spostare un disco su un emisfero, e poi l'altro su un piccolo disco tondo nell'emisfero opposto. Quindi il complementare dei due dischi è $S^3 \times [0, 1]$. Un diffeomorfismo dell'estremo $V$ si prolunga al cilindro come prodotto, così possiamo renderlo l'identità su $V$.
:::

::: answer chk:hcob-computing
1. Sottrai due volte la colonna $2$ alla colonna $1$: $\begin{pmatrix} 1 & 2 \\ 1 & 3 \end{pmatrix}$. Sottrai due volte la colonna $1$ alla colonna $2$: $\begin{pmatrix} 1 & 0 \\ 1 & 1 \end{pmatrix}$. Sottrai la colonna $2$ dalla colonna $1$. Sono tre righe e cinque scorrimenti.
2. Uno scorrimento non cambia il determinante, e un cambio di orientazione ne cambia il segno. Quindi la diagonale ha prodotto $2$, e la matrice identità è fuori portata. Il conucleo ha due elementi.
3. No. Dimostra che esiste un elenco di scorrimenti per la matrice. Il movimento dei manici richiede inoltre un arco per ogni scorrimento, e un disco di Whitney per ogni coppia di punti che devono coincidere. La matrice non li conosce.
:::

::: answer chk:hcob-g28-link
1. Una chirurgia su una sfera di dimensione $\lambda - 1$ in una varietà di dimensione $m = n - 1$ è ciò che un $\lambda$-manico fa al bordo. Il cobordismo è la sua traccia. Per l'ultimo passo abbiamo bisogno che la traccia, dopo ulteriori chirurgie sul suo interno, soddisfi $H_*(W, V) = 0$. Allora il @thm:hcob-h-cobordism trasforma l'omologia in un diffeomorfismo.
:::

## Esercizi

::: solution exr:hcob-count
1. Per un complesso di gruppi abeliani liberi di rango finito, la somma alternata dei ranghi è quella dell'omologia. Il complesso $C$ ha i ranghi $c_\lambda$ e l'omologia $H_*(W, V) = 0$. Quindi la somma è $0$.
2. Il complesso $0 \to C_4 \to C_3 \to C_2 \to 0$ è esatto. Quindi $D_3$ è suriettiva e ha rango $c_2$, e $D_4$ è iniettiva e ha rango $c_4$. Inoltre $c_3 = c_2 + c_4$.
3. Il complesso $0 \to C_4 \to C_3 \to 0$ è esatto, quindi $D_4$ è un isomorfismo. Perciò $c_3 = c_4$ e $\det D_4 = \pm 1$.
:::

::: solution exr:hcob-one-five
1. Il manico $h_2$ scorre cinque volte sopra $h_1$ con il segno $-1$. Ogni scorrimento sottrae la colonna $1$ dalla colonna $2$, quindi l'elemento $5$ diventa $0$.
2. $P = \begin{pmatrix} 1 & -5 \\ 0 & 1 \end{pmatrix}$ e $P^{-1} = \begin{pmatrix} 1 & 5 \\ 0 & 1 \end{pmatrix}$. La seconda è proprio $D_{\lambda+1}$, come deve essere quando $D_{\lambda+1} P = I$.
3. Sia $\mathbf{x}$ la colonna. Poiché $D_{\lambda+1} D_{\lambda+2} = 0$, si ha $D_{\lambda+1}\mathbf{x} = \mathbf{0}$. La matrice $D_{\lambda+1}$ è invertibile, quindi $\mathbf{x} = \mathbf{0}$.
:::

::: solution exr:hcob-dimensions
1. Per $r = 1$, $s = 5$ il teorema non dice niente. Per $r = 2$, $s = 4$ serve la condizione 2: il complementare della sfera di dimensione $4$ è semplicemente connesso. Per $r = s = 3$ la condizione 1 basta: la varietà ambiente è semplicemente connessa, quindi ogni laccio $C \cup C'$ è contraibile.
2. Il livello ha dimensione $5$. Le sfere di attaccamento dei 3-manici hanno dimensione $2$, e le sfere di cintura dei 2-manici hanno dimensione $6 - 2 - 1 = 3$.
3. Il livello ha di nuovo dimensione $5$. Ora le sfere di attaccamento dei 4-manici hanno dimensione $3$, e le sfere di cintura dei 3-manici hanno dimensione $2$. Quindi $s = 2$, ma il teorema richiede $s \geq 3$. Possiamo scambiare i nomi delle due sfere. Allora $r = 2$ e $s = 3$, e la condizione 2 chiede se il complementare della sfera di attaccamento è semplicemente connesso. Questo è ciò che vediamo da $V'$.
:::

::: solution exr:hcob-cylinder-pair
*Indici $0$ e $1$.* Si comincia con un collare di $V$ e un disco separato, lo 0-manico. Una striscia unisce il bordo esterno del collare al disco. La sfera di cintura è la circonferenza di bordo del disco. La sfera di attaccamento è formata dai due estremi dell'anima della striscia, uno sul collare e uno sul disco. Il punto comune è l'estremo sul disco, e $D_1 = (1)$ oppure $(-1)$.

*Indici $1$ e $2$.* Incolla una striscia con tutti e due i piedi al bordo esterno del collare, senza girarla. Il bordo superiore ora ha due circonferenze, una piccola dentro e una grande fuori. La sfera di cintura è costituita dai due punti medi dei lati lunghi della striscia. Un coperchio sulla circonferenza piccola dà l'anello. La sfera di attaccamento è la circonferenza piccola, e contiene esattamente uno dei due punti. Quindi $D_2 = (1)$ oppure $(-1)$.
:::

::: solution exr:hcob-three-slides
1. Fai scorrere $h_1$ su $h_2$ con segno $+$, poi $h_2$ su $h_1$ con segno $-$, poi $h_1$ su $h_2$ con segno $+$:
$$ \begin{pmatrix} 0 & 1 \\ -1 & 0 \end{pmatrix} \to \begin{pmatrix} 1 & 1 \\ -1 & 0 \end{pmatrix} \to \begin{pmatrix} 1 & 0 \\ -1 & 1 \end{pmatrix} \to \begin{pmatrix} 1 & 0 \\ 0 & 1 \end{pmatrix} . $$
2. Uno scorrimento moltiplica la matrice per $I + mE_{ji}$, il cui determinante è $1$. Quindi gli scorrimenti conservano il determinante, che qui è $-1$. Un cambio di orientazione dell'anima di $h_1$ dà la matrice della parte 1. Seguono poi i tre scorrimenti.
3. La base passa da $(e_1, e_2)$ a $(e_1 + e_2, e_2)$, poi a $(e_1 + e_2, -e_1)$, infine a $(e_2, -e_1)$. Quindi i tre scorrimenti scambiano i due manici e ne girano uno.
:::

::: solution exr:hcob-other-side
1. Per il @thm:coh-uct tutti i gruppi $H^j(W, V)$ sono nulli, poiché tutti i $H_i(W, V)$ lo sono. La dualità dà $H_k(W, V') \cong H^{n-k}(W, V) = 0$, con $V$ e $V'$ scambiati di ruolo.
2. Sia $C$ il complesso di una decomposizione relativa a $V$. È esatto e è fatto di gruppi liberi di rango finito. Quindi ogni $C_\lambda$ è $\ker D_\lambda \oplus C_\lambda'$, e $D_\lambda$ manda $C_\lambda'$ isomorficamente su $\ker D_{\lambda-1}$. Qui usiamo che $\ker D_{\lambda-1}$ è libero. Quindi in basi opportune ogni matrice è $\begin{pmatrix} 0 & I \\ 0 & 0 \end{pmatrix}$. Le matrici trasposte hanno anch'esse questa forma, con i blocchi in ordine opposto, e formano un complesso esatto. Per l'@eq:hndl-dual-matrix esse sono le matrici della decomposizione duale a meno di segni, e i segni non cambiano né nuclei né immagini.
3. Nella proposizione $W$ è semplicemente connesso, quindi è orientabile per la parte 4 della @prop:pdual-orientation-cover, applicata all'interno. Quindi la parte 1 mostra che la condizione 2 implica la condizione 3. Capovolgi $W$: lo stesso ragionamento con $V$ e $V'$ scambiati dà l'altro verso.
:::

::: solution exr:hcob-contractible
1. Se $\partial M = \emptyset$, allora $M$ è una varietà orientabile chiusa e connessa e $H_n(M) \cong \mathbb{Z}$ (@thm:pdual-closed). Ma $n \geq 2$, e $M$ ha l'omologia di un punto.
2. Per il @thm:hndl-duality con $V = \emptyset$ e $V' = \partial M$ si ha $H_k(M, \partial M) \cong H^{n-k}(M)$. Questo è $\mathbb{Z}$ per $k = n$ e $0$ per tutti gli altri $k$. La successione esatta della coppia con gruppi ridotti dà $\tilde{H}_{k}(\partial M) \cong H_{k+1}(M, \partial M)$ per ogni $k$, poiché $\tilde{H}_*(M) = 0$. Quindi $\tilde{H}_{n-1}(\partial M) \cong \mathbb{Z}$, e tutti gli altri gruppi ridotti sono $0$. Questa è l'omologia di $S^{n-1}$.
3. Per la parte 2, $H_0(\partial M) = \mathbb{Z}$ e $H_1(\partial M) = 0$. Quindi $\partial M$ è una superficie orientabile chiusa di genere $0$, una sfera (@thm:cw-classification).
:::

::: solution exr:hcob-minus-disc
Sia $B = f(D^n)$ e sia $c$ il suo centro. L'insieme $B \setminus c$ si può spingere lungo i raggi verso $\partial B$, quindi $M$ è un retratto per deformazione di $\Sigma \setminus c$. Un punto ha codimensione $n \geq 3$. Per la parte 2 della @prop:trnv-complement si ha $\pi_1(M) \cong \pi_1(\Sigma \setminus c) \cong \pi_1(\Sigma) = 1$, e $M$ è connesso.

Per l'escissione si ha $H_k(M, \partial M) \cong H_k(\Sigma, B)$. Poiché $B$ è contraibile, questo coincide con $\tilde{H}_k(\Sigma)$. Quindi è $\mathbb{Z}$ per $k = n$ e $0$ per tutti gli altri $k$. La varietà $M$ è orientata come parte di $\Sigma$. Per la dualità $H^{j}(M) \cong H_{n-j}(M, \partial M)$, e questo è $0$ per $j \geq 1$. I gruppi $H_j(M)$ sono finitamente generati. Per il @thm:coh-uct si ha $\operatorname{Hom}(H_j(M), \mathbb{Z}) = 0$ e $\operatorname{Ext}(H_{j}(M), \mathbb{Z}) = 0$ per ogni $j \geq 1$. La prima uguaglianza dice che $H_j(M)$ è finito, e quindi la seconda che è $0$.
:::

::: solution exr:hcob-linear-gluing
1. Un'applicazione ortogonale di $S^{n-1}$ è la restrizione di un diffeomorfismo lineare di $D^n$. Quindi questo è un caso della parte 2.
2. Sia $\varphi = \Phi|_{S^{n-1}}$ con un diffeomorfismo $\Phi$ di $D^n$. Usiamo la parte 2 della @prop:tubn-isotopic-gluing con la prima applicazione di incollaggio $\varphi$, la seconda $\varphi' = \mathrm{id}$, $\alpha = \mathrm{id}$ sul primo disco e $\beta = \Phi^{-1}$ sul secondo. La condizione è $\varphi' \circ \alpha = \beta \circ \varphi$ sulla sfera, e tutti e due i membri sono l'identità. Quindi $D^n \cup_\varphi D^n \cong D^n \cup_{\mathrm{id}} D^n$. Quest'ultimo è $S^n$ con i suoi due emisferi.
3. Sia $\psi_t$ un'isotopia da $\mathrm{id}$ a $\psi$ con diffeomorfismi. Allora $\varphi \circ \psi_t$ è un'isotopia da $\varphi$ a $\varphi\psi$. Per la parte 1 della stessa proposizione le due varietà sono diffeomorfe.
:::

::: solution exr:hcob-four-handles
*Il cobordismo.* Prendi due dischi chiusi disgiunti $B_1$ e $B_2$ in $M$, e sia $W$ il resto privato dei loro interni. È un cobordismo da $V = \partial B_1$ a $V' = \partial B_2$, tutti e due sfere $S^5$. Come nell'@exr:hcob-minus-disc $W$ è semplicemente connesso. Sia $M_2 = M \setminus \operatorname{int} B_2$. Il gruppo $H_k(M, M_2) \cong H_k(B_2, \partial B_2)$ è $\mathbb{Z}$ per $k = 6$ e $0$ per tutti gli altri $k$, e $H_6(M) \to H_6(M, M_2)$ è un isomorfismo. Quindi $H_k(M_2) \cong H_k(M)$ per $k \leq 5$, e $H_6(M_2) = 0$. Per escissione $H_k(W, V) \cong H_k(M_2, B_1) = \tilde{H}_k(M_2)$. Questo è $\mathbb{Z}^2$ per $k = 3$ e $0$ per tutti gli altri $k$.

*Indice $2$.* Per la @prop:hcob-index-0-1 $W$ ha una decomposizione con soli indici $2$, $3$, $4$. Poiché $H_2(W, V) = 0$, l'applicazione $D_3$ è suriettiva. Il Passo 2 della dimostrazione del teorema dell'h-cobordismo non usa altro per $\lambda = 2 = n - 4$. Quindi rimuove tutti i 2-manici, ognuno con un 3-manico.

*Indice $4$.* Capovolgi $W$. I 4-manici sono ora 2-manici. Per il @thm:hndl-duality e il @thm:coh-uct si ha $H_2(W, V') \cong H^4(W, V) \cong \operatorname{Hom}(H_4(W, V), \mathbb{Z}) \oplus \operatorname{Ext}(H_3(W, V), \mathbb{Z}) = 0$, poiché $H_3(W, V)$ è libero. Quindi lo stesso passo li elimina. Non entrano manici di un nuovo indice.

*Fine.* Restano solo 3-manici. Tutte le matrici sono $0$, quindi il loro numero è il rango di $H_3(W, V)$, che è $2$. Ora $B_1$ è uno 0-manico, mentre $B_2$, attaccato alla fine lungo tutto il bordo, è un 6-manico. Quindi $M$ ha quattro manici.
:::

::: solution exr:hcob-slice-exterior
Sia $D = D^{n+3}$ e sia $T \cong \Delta \times D^2$ il tubo chiuso. Il fibrato normale di $\Delta$ è banale, poiché $\Delta$ è contraibile.

1. Per escissione $H_k(D, X) \cong H_k(T, \Delta \times S^1) \cong H_k(D^2, S^1)$. Questo è $\mathbb{Z}$ per $k = 2$ e $0$ per tutti gli altri $k$. Poiché $D$ è contraibile, $\tilde{H}_{k-1}(X) \cong H_k(D, X)$. Quindi $H_1(X) = \mathbb{Z}$, e tutti i gruppi di grado superiore sono $0$. Il generatore è il bordo del generatore di $H_2(D^2, S^1)$: una piccola circonferenza $x \times S^1$ attorno a $\Delta$.
2. In $S = S^{n+2}$ si ottiene $H_k(S, Y) \cong H_k(K \times D^2, K \times S^1)$. È $\mathbb{Z}$ per $k = 2$ e per $k = n + 2$, e $0$ per tutti gli altri $k$, poiché $K \cong S^n$. (Per $k = 2$ e $k = n+2$ le classi sono $\text{punto} \times D^2$ e $K \times D^2$.) Nella successione di $(S, Y)$ l'applicazione $H_{n+2}(S) \to H_{n+2}(S, Y)$ manda la classe fondamentale nel generatore $[K \times D^2]$. Quindi è un isomorfismo. Gli altri gruppi $\tilde{H}_k(S)$ sono $0$. Quindi $\tilde{H}_1(Y) \cong H_2(S, Y) = \mathbb{Z}$, e tutti gli altri gruppi ridotti sono $0$. Il generatore è una piccola circonferenza attorno a $K$, e in $X$ è anch'essa una piccola circonferenza attorno a $\Delta$. Quindi $H_*(Y) \to H_*(X)$ è un isomorfismo, e $H_*(X, Y) = 0$.
:::

::: solution exr:hcob-surface-curves
*La circonferenza.* Prendi una circonferenza $a_1$ in $F_1$ che non separi $F_1$, e una circonferenza $a_2$ in $F_2$. Uniscile con una striscia stretta che incontra $M$ una volta. Le due circonferenze private degli estremi della striscia, insieme ai due lati lunghi della striscia, formano una circonferenza $N$. Interseca $M$ in due punti, uno su ogni lato della striscia. Poiché $M$ è il bordo di $F_1$, la sua classe è $0$, e $I(M, N) = 0$. Quindi i segni sono opposti. Con orientazioni opportune $[N] = [a_1] + [a_2]$, poiché la striscia è una regione tra $N$ e le due circonferenze.

*Nessuna isotopia.* Supponi che $\Phi_1(M) \cap N = \emptyset$ per un'isotopia $\Phi$ di $F$. Allora $N' = \Phi_1^{-1}(N)$ non incontra $M$. È connessa, quindi sta in $F_1$ oppure in $F_2$. La sua classe è uguale a $[N]$, poiché $\Phi_1$ è omotopa all'identità. Ma $H_1(F) = H_1(F_1) \oplus H_1(F_2)$, e $[N]$ ha le componenti $[a_1] \neq 0$ e $[a_2] \neq 0$. Quindi $[N]$ non sta in nessuno dei due addendi. Questa è una contraddizione.

*L'ipotesi.* I due punti dividono $N$ in un arco in $F_1$ e un arco in $F_2$. Chiudi uno di essi con un arco $C$ di $M$. Il laccio è omologo a $\pm a_1$ oppure a $\pm a_2$, poiché $[M] = 0$. Quindi non è contraibile in $F$, e non esiste un disco tra gli archi.
:::

::: solution exr:hcob-schoenflies
*Due parti.* Sia $\tau$ un arco breve che incontra $S$ una volta, in modo trasversale. Supponi che un cammino in $S^n \setminus S$ colleghi i suoi due estremi. Insieme formano un laccio che incontra $S$ in un punto. Ma il laccio è contraibile in $S^n$, quindi il suo numero di intersezione con $S$ modulo $2$ è $0$. Questa è una contraddizione. Quindi i due lati di $S$ vicino a ogni punto stanno in componenti diverse di $S^n \setminus S$. Il fibrato normale di $S$ è un fibrato in rette su uno spazio semplicemente connesso, quindi è banale, e $S$ ha due lati. Ogni componente del complementare ha punti vicini a $S$. Quindi ci sono esattamente due componenti. Siano $M_1$ e $M_2$ le loro chiusure, varietà compatte con bordo $S$.

*Il gruppo.* La sfera $S$ è semplicemente connessa. Per il @thm:svk-van-kampen, con collari piccoli, $\pi_1(M_1) * \pi_1(M_2) \cong \pi_1(S^n) = 1$. Quindi tutti e due i gruppi sono banali.

*Omologia.* La successione di Mayer e Vietoris contiene la parte
$$ H_{k+1}(S^n) \to H_k(S) \to H_k(M_1) \oplus H_k(M_2) \to H_k(S^n) . $$
Per $1 \leq k \leq n - 2$ il secondo e il quarto gruppo sono $0$, quindi $H_k(M_i) = 0$. Per $k = n - 1$ l'ultimo gruppo è $0$, quindi $H_{n-1}(S)$ si manda in modo suriettivo sulla somma. Ma la classe fondamentale di $S = \partial M_i$ è il bordo della classe fondamentale di $M_i$. Quindi va a $0$ in tutti e due i gruppi, e $H_{n-1}(M_i) = 0$. Infine $H_n(M_i) = 0$, poiché $M_i$ ha un bordo. Quindi $M_i$ ha l'omologia di un punto.

*Fine.* $M_i$ e $\partial M_i \cong S^{n-1}$ sono semplicemente connessi, e $n \geq 6$. Per il @thm:hcob-disc si ha $M_i \cong D^n$.
:::

::: solution exr:hcob-no-one-handles
1. Prendi due dischi disgiunti $B_1$ e $B_2$ in $M$, e sia $W$ il resto privato dei loro interni. Come nell'@exr:hcob-minus-disc $W$ è semplicemente connesso. I suoi estremi sono sfere di dimensione $n - 1 \geq 4$, quindi sono connessi. Per la @prop:hcob-index-0-1 $W$ ammette una decomposizione con indici compresi tra $2$ e $n - 2$. Con $B_1$ come 0-manico e $B_2$ come $n$-manico si ottiene una delle decomposizioni di $M$.
2. I numeri sono $c_0 = 1$, $c_2$, $c_3$, $c_5 = 1$. Una varietà chiusa di dimensione dispari ha caratteristica di Eulero $0$ (@prop:pdual-odd-euler). Quindi $1 + c_2 - c_3 - 1 = 0$, e $c_2 = c_3$. Poiché $C_1 = 0$, si ha $H_2(M) = C_2 / D_3 C_3$. È il conucleo della matrice quadrata $D_3$.
3. A meno di omotopia $M$ è un punto con celle di dimensione almeno $2$ (@lem:hndl-core). Uno spazio che si ottiene da un punto con celle di dimensione almeno $2$ è connesso, e il suo gruppo fondamentale è un quoziente del gruppo banale (@thm:svk-attach-cell, @prop:svk-higher-cells).
:::

::: solution exr:hcob-with-boundary
Indichiamo ciò che cambia da un passo al successivo. Un *livello* è ora una varietà compatta con bordo $\partial V$, e nulla accade vicino a questo bordo.

*Scomposizione.* Prendi una funzione di Morse $f \colon W \to [0, 1]$ che vale $0$ su $V$ e $1$ su $V'$ e che coincide con la seconda coordinata su $Q$. Per ottenerla parti da questa funzione in un intorno di $Q$, prolungala e rendila una funzione di Morse modificandola lontano dal bordo. Il campo di tipo gradiente è tangente a $Q$. Quindi $W$ è $V \times [0, 1]$ con manici attaccati nell'interno dei livelli, e $Q$ è parte del collare.

*Topologia.* L'interno di un livello è una varietà senza bordo con lo stesso gruppo fondamentale. Quindi la @prop:trnv-complement, il @lem:hcob-levels, il trucco di Whitney e il @lem:hcob-circles sono usati negli interni. Tutte le isotopie hanno supporto compatto lì. Il primo teorema di cancellazione modifica solo un intorno di una sfera nell'interno.

*Omologia.* Le matrici danno $H_*(W, V)$ come prima. Per la decomposizione duale la dualità dà di nuovo $H_k(W, V') \cong H^{n-k}(W, V)$. La dimostrazione con le matrici @eq:hndl-dual-matrix non cambia, poiché tutti i manici si attaccano nell'interno. Per un controllo con il teorema generale: $V \cup Q$ ha $V$ come retratto per deformazione.

*Fine.* I Passi da 1 a 4 della dimostrazione del teorema dell'h-cobordismo danno ora una decomposizione senza manici. Il flusso del campo dà un diffeomorfismo $W \cong V \times [0, 1]$, e su $Q$ segue le rette $x \times [0, 1]$. Quindi prolunga il diffeomorfismo dato di $Q$. Il bordo $\partial V$ può avere un numero qualsiasi di componenti. La dimostrazione non usa mai cammini in $\partial V$.

Per i dettagli vedi [@kosinski1993, Capitolo 8].
:::

::: solution exr:hcob-mazur
1. $S^1 \times D^3$ è una circonferenza a meno di omotopia. Per il @lem:hndl-core $M$ è, a meno di omotopia, questa circonferenza con una 2-cella. L'applicazione di attaccamento $K \to S^1 \times D^3$ è omotopa all'identità della circonferenza. Quindi $M$ è omotopicamente equivalente a $D^2$ ed è contraibile. In particolare $M$ è orientabile. Per l'@exr:hcob-contractible $\partial M$ ha l'omologia di $S^3$.
2. $S^1 \times D^3$ è $D^4$ con un 1-manico, e la sfera di cintura del manico è $\mathrm{pt} \times S^2$. La circonferenza $S^1 \times \mathrm{pt}$ la incontra in un punto, in modo trasversale. Per il @thm:hcob-first-cancellation $M \cong D^4$, qualunque sia il framing.
3. La circonferenza $K$ di [@mazur1961] percorre l'1-manico tre volte, due volte in un verso e una volta nell'altro, ed è allacciata con se stessa. Mazur mostra che per un certo framing il gruppo di $\partial M$ non è banale. Laudenbach dimostra di più [@laudenbach1979]. Se $K$ incontra qualche sfera $\mathrm{pt} \times S^2$ in al più tre punti e non è isotopa a $S^1 \times \mathrm{pt}$, allora il gruppo non è banale, qualunque sia il framing. Mostra che la circonferenza di Mazur è di questo tipo. Non ripetiamo queste dimostrazioni. Il bordo di $D^4$ è $S^3$, che è semplicemente connesso. Un omeomorfismo tra varietà manda il bordo nel bordo (@cor:exc-boundary), quindi $M$ non è omeomorfo a $D^4$.
4. $M \times [0, 1]$, con gli spigoli resi lisci, è $S^1 \times D^4$ con un 2-manico lungo $K$, ora nel bordo $S^1 \times S^3$ di dimensione $4$. Per il @lem:hcob-circles $K$ è isotopa a $S^1 \times \mathrm{pt}$ in questa varietà. Come nella parte 2 i manici si cancellano, e il risultato è $D^5$. La dimensione di $M \times [0, 1]$ è $5$, quindi il @thm:hcob-disc non si applica. Ma c'è una sola coppia di manici, e il primo teorema di cancellazione non ha condizioni sulla dimensione.
:::

::: solution exr:hcob-random-matrices
Tutte le 500 matrici raggiungono l'identità e ogni elenco supera il controllo @alg:hcob-check. Nella tabella della @sec:hcob-computing trovi i nostri valori. Il numero medio di righe passa da $3.5$ per dimensione $2$ a $67.1$ per dimensione $8$, crescendo circa come $c^2$.

All'inizio gli elementi più grandi hanno due o tre cifre. Poi crescono con la dimensione: per dimensione $4$ fino a quattro cifre, per dimensione $8$ fino a dieci. Il motivo è il Passo 4. Sottrae un multiplo grande della colonna $k$, e le righe sotto la riga $k$ ricevono questo multiplo degli elementi della colonna $k$. I tuoi numeri dipendono dai numeri casuali. La dimensione degli elementi dovrebbe essere simile.

La funzione `TestRandom` in `examples/G9/hcobordism` realizza questo esperimento.
:::

::: solution exr:hcob-lean-matrices
La matrice $S$ è un prodotto di tre matrici elementari, e $T$ è una di esse. Quindi la chiusura contiene tutti e due i generatori che Mathlib conosce. L'equazione per $S$ è l'elenco di tre scorrimenti per la matrice $\begin{pmatrix} 0 & -1 \\ 1 & 0 \end{pmatrix}$. Tutte le matrici qui hanno elementi interi fissi, quindi `decide` dimostra le equazioni fra loro.

```lean
import Mathlib.LinearAlgebra.Matrix.FixedDetMatrices

open Matrix ModularGroup Subgroup
open scoped MatrixGroups

def upper (m : ℤ) : SL(2, ℤ) := ⟨!![1, m; 0, 1], by simp [Matrix.det_fin_two]⟩

def lower (m : ℤ) : SL(2, ℤ) := ⟨!![1, 0; m, 1], by simp [Matrix.det_fin_two]⟩

theorem S_eq : S = upper (-1) * lower 1 * upper (-1) := by
  decide

theorem slides_generate :
    closure {upper 1, lower 1} = (⊤ : Subgroup SL(2, ℤ)) := by
  have hU : upper 1 ∈ closure {upper 1, lower 1} := subset_closure (by simp)
  have hL : lower 1 ∈ closure {upper 1, lower 1} := subset_closure (by simp)
  have hi : upper (-1) = (upper 1)⁻¹ := eq_inv_of_mul_eq_one_left (by decide)
  have hT : T = upper 1 := by decide
  rw [eq_top_iff, ← SpecialLinearGroup.SL2Z_generators, closure_le]
  rintro A (rfl | rfl)
  · rw [S_eq, hi]
    exact mul_mem (mul_mem (inv_mem hU) hL) (inv_mem hU)
  · rw [hT]
    exact hU
```
:::
