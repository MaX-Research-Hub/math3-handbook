---
title: Soluzioni
source: content/G9-differential-topology/05-tubular-neighbourhoods/solutions.md
source_hash: "c80326fd"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:tubn-opening
1. Nessuna. Il toro è orientabile, quindi ogni curva chiusa in esso è a due lati.
2. La striscia è un nastro di Möbius, poiché $C \cdot C = 1$ per una retta in $\mathbb{R}P^2$. Il resto è un disco. La parte di $S^2$ esterna a una striscia attorno all'equatore è fatto di due calotte, e l'applicazione antipodale le scambia.
3. Un anello dà due pezzi. Il nastro di Möbius ne dà uno: i vettori $v \neq 0$ di $\nu_C$ formano un insieme connesso, perché $v$ diventa $-v$ dopo un giro.
:::

::: answer chk:tubn-tubes
1. Due volte. Nel Passo 3 limita la distanza tra $z$ e $z'$ se $E(z, v) = E(z', v')$, e quindi tutte e due le coppie stanno in un insieme su cui $E$ è iniettiva. Per la proprietà 2 mantiene i punti $z_j$ limitati. Un limite per $|v|$ limita la distanza da $z + v$ a $z$. Ma $E(z, v)$ è $\rho(z + v)$, e la retrazione $\rho$ sposta ulteriormente il punto, di una distanza non nota.
2. Prendi $e((x, 0), v) = (x, v)$ per un vettore verticale $v$. L'immagine è $(0, 1) \times \mathbb{R}$, e il tubo chiuso $(0, 1) \times [-c, c]$ non è chiuso in $\mathbb{R}^2$. Mancano i punti limite con $x = 0$ oppure $x = 1$.
3. $f(z, w) = w$, con il valore regolare $1$.
4. No. Il gradiente della funzione sarebbe un campo normale privo di zeri, quindi il fibrato normale sarebbe banale. Ma è il nastro di Möbius.
:::

::: answer chk:tubn-isotopy
1. La velocità è il vettore costante $y - x$, ed è data sulla traccia, il segmento dei punti $(x + t(y - x), t)$ in $\mathbb{R}^n \times \mathbb{R}$. Il teorema la prolunga a un campo a supporto compatto.
2. La velocità è una funzione sulla traccia in $M \times J$. Lì i due punti sono $(F_0(x), 0)$ e $(F_1(x'), 1)$, e sono diversi.
3. No. Per il @thm:tubn-isotopy-extension un'isotopia determina un'isotopia ambiente $\Phi$. L'applicazione $\Phi_t$ porta una coppia nell'altra, e il numero di allacciamento è un invariante di omotopia dell'applicazione che lo definisce (@def:oint-linking-number). Lungo l'isotopia le due circonferenze restano disgiunte, quindi il numero resta $1$.
4. Il punto medio della parte annodata corrisponde al parametro $u = \frac1t$. La derivata di $k(u - \frac1t) + (\frac1t, 0, 0)$ rispetto a $t$ è $\frac{1}{t^2} (k'(u - \frac1t) - \mathbf{e}_1)$. In questo parametro vale $\frac{1}{t^2} (k'(0) - \mathbf{e}_1)$.
:::

::: answer chk:tubn-uniqueness
1. $f_t(z, y) = (z + t^2y^2, \ \frac1t(ty + zt^2y^2)) = (z + t^2y^2, \ y + tzy^2)$, e $f_0(z, y) = (z, y)$.
2. L'applicazione $e_1^{-1} \circ e_0$ ha senso solo dove $e_0$ assume valori nell'immagine di $e_1$. Questo vale vicino a $S$ e non su tutto $\nu_S$. Il Passo 1 riduce $e_0$ a questa regione.
3. Il fibrato $\nu_S$ è lo spazio vettoriale $T_pM$. Il corollario afferma che due dischi chiusi attorno a $p$ che provengono da tubi differiscono per un'isotopia ambiente che fissa $p$.
4. Nel Passo 1, un unico numero $r$ deve funzionare per tutti gli $z \in S$. Alla fine, il teorema di prolungamento dell'isotopia richiede che $\overline{D}_c\nu_S$ sia compatto.
:::

::: answer chk:tubn-gluing
1. Per esempio $\kappa(y, s) = (1 - \frac{s}{2})y$ per $y \in S^{n-1}$ e $0 \leq s < 1$. La sua immagine è l'insieme $|x| > \frac12$. Una funzione altezza è $b(x) = 1 - |x|^2$, poiché $db(-y) = 2$ per $y \in S^{n-1}$.
2. Il primo è il toro, il secondo la bottiglia di Klein. Dai a $[0, 1] \times S^1$ l'orientazione prodotto. La direzione $\partial/\partial s$ è orientata verso l'esterno per $s = 1$ e verso l'interno per $s = 0$, quindi i due bordi hanno orientazioni opposte. L'applicazione $(1, w) \mapsto (0, w)$ le inverte, quindi rispetta la regola della parte 4 della @prop:tubn-gluing. La seconda applicazione non lo fa.
3. Qui $c = 2$ e $a = 7 \equiv 1$ modulo $2$. Quindi $M_A \cong L(2, 1) = \mathbb{R}P^3$.
4. Usa la parte 2 del @thm:tubn-collar, che richiede un bordo compatto.
:::

::: answer chk:tubn-discs
1. Nel Passo 1. Le classi di equivalenza sono unioni di componenti. Se $M$ ha diverse componenti, i centri dei due dischi possono trovarne in componenti diverse e nessuna isotopia ambiente le porta una nell'altra.
2. Non ce n'è da $f$ a $f_1$, poiché un'isotopia ambiente conserva l'orientazione mentre $R$ la inverte. Le immagini sono lo stesso insieme $D^2$, quindi per le immagini funziona l'isotopia costante.
3. La matrice diagonale con elementi $1, 1, 1, -1$.
4. Per il @cor:tubn-disc-complement possiamo rimuovere la palla unitaria. Il resto è $\{ |x| \geq 1 \} \cong S^{n-1} \times [0, \infty)$. Due copie di questo, incollate con un diffeomorfismo $\varphi$ di $S^{n-1}$, danno $S^{n-1} \times \mathbb{R}$. Per vedere questo, usa l'identità sulla prima copia e $\varphi^{-1} \times \mathrm{id}$ sulla seconda.
:::

::: answer chk:tubn-corners
1. Per il quadrato i lati sono $\{0, 1\} \times [0, 1]$ e $[0, 1] \times \{0, 1\}$, e $C$ consta dei quattro angoli. Per il cilindro sono $S^1 \times [0, 1]$ e $D^2 \times \{0, 1\}$, e $C = S^1 \times \{0, 1\}$.
2. $q(1, 1) = (0, \sqrt2)$ e $q(3, 4) = \frac15(-7, 24)$. La lunghezza di $q(s, t)$ è $\sqrt{s^2 + t^2}$, la stessa di prima.
3. L'immagine è la retta $b = 0$. L'applicazione $q^{-1}$ trasforma questa retta in una curva che piega di un angolo retto. Se $q^{-1}$ fosse liscia in $\mathbf{0}$, allora $a \mapsto q^{-1}(a, 0)$ avrebbe una derivata in $a = 0$. Ma le due derivate parziali sono $(0, -1)$ e $(1, 0)$.
4. La funzione $u$ è nulla per $s = 0$ e ogni $t$, quindi $\partial u/\partial t = 0$ in $(y, 0, 0)$. Allo stesso modo $\partial v/\partial s = 0$, poiché $v = 0$ per $t = 0$.
:::

::: answer chk:tubn-ehresmann
1. Il sollevamento dei campi. Se $p|_{\partial E}$ è critico in $x$, nessun vettore tangente a $\partial E$ in $x$ sta sopra un certo $\partial_i$. Un campo non tangente a $\partial E$ ha linee di flusso che lasciano $E$.
2. No. La sfera è semplicemente connessa, quindi un'applicazione $f \colon S^2 \to \mathbb{R}/\mathbb{Z}$ si solleva a $\tilde{f} \colon S^2 \to \mathbb{R}$ (@cor:covr-simply-connected-lift). Il sollevamento ha un massimo, e lì $d\tilde{f} = 0$, quindi $df = 0$.
3. Tutte le fibre sono diffeomorfe, quindi ognuna di esse è fatta di un solo punto, e $p$ è biiettiva. Poiché le dimensioni coincidono, ogni $dp$ è un isomorfismo, e l'inversa di $p$ è liscia.
:::

::: answer chk:tubn-computing
1. Sia il centro $\mathbf{0}$. Per $x, y$ sulla sfera vale $|y - x|^2 = 2r^2 - 2\langle x, y \rangle$. La componente normale di $y - x$ ha lunghezza $|\langle y - x, x/r \rangle| = (r^2 - \langle x, y \rangle)/r$. Quindi $\varrho(x, y) = r$ per tutte le coppie e il reach è $r$.
2. È $\frac12$. La curvatura dà $1$. Il collo di bottiglia più breve è l'intervallo tra le due circonferenze, di lunghezza $1$.
3. Il reach è al più $0.7$. Non esiste un limite inferiore: tra due punti campioni la curva può presentare una piega acuta o avvicinarsi a se stessa.
4. La curvatura. Il suo massimo è $a/b^2$ agli estremi dell'asse lungo, e $1/\kappa = b^2/a < b$. L'asse breve dà $\beta/2 = b$.
:::

## Esercizi

::: solution exr:tubn-circle-tube
Sia $\mathbf{0}$ il centro di $S$. Per $z \in S$ sia $n = z/r$ e sia $\mathbf{e}$ un versore ortogonale a $P$.

1. I vettori normali in $z$ sono $an$ con $a \in \mathbb{R}$, e $E(z, an) = (r + a)n$. Per $|a| < r$ il numero $r + a$ è positivo, quindi il punto $y = (r + a)n$ determina $n = y/|y|$ e $a = |y| - r$. Se $c > r$, il vettore $-rn$ è ammesso in ogni $z$, e tutti questi vettori vanno a $\mathbf{0}$. Quindi $E$ è iniettiva esattamente per $c \leq r$. Per $c = r$ l'immagine è $\{ y \in P : 0 < |y| < 2r \}$, un disco privo del centro.
2. I vettori normali sono $an + b\mathbf{e}$, e $E(z, an + b\mathbf{e}) = (r + a)n + b\mathbf{e}$. Se $a^2 + b^2 < r^2$, allora $r + a > 0$, e il punto determina $n$, $a$ e $b$ come prima. Per $c > r$ il punto $\mathbf{0}$ ha di nuovo molte controimmagini. Quindi anche il valore massimo di $c$ è $r$. L'immagine è l'insieme dei punti alla distanza minore di $r$ da $S$. È un toro solido aperto il cui buco è chiuso: esso non incontra l'asse $\mathbb{R}\mathbf{e}$, e solo il punto $\mathbf{0}$ dell'asse è un punto limite di esso.
3. In $P$ il centro e i punti con $|y| \geq 2r$. In $\mathbb{R}^3$ tutti i punti la cui distanza da $S$ è almeno $r$.
:::

::: solution exr:tubn-pullback-normal
1. Sia $k$ la codimensione di $Z$. Per il @thm:trnv-preimage-boundary $S$ è una sottovarietà di codimensione $k$ e $T_zS$ è la controimmagine di $T_{f(z)}Z$ con $df_z$. Per $v \in \nu_S$ in $z$ sia $b_z(v)$ la parte normale di $df_z(v)$ in $T_{f(z)}N$, rispetto a $T_{f(z)}Z$. Se $b_z(v) = \mathbf{0}$, allora $df_z(v) \in T_{f(z)}Z$, quindi $v \in T_zS$. Poiché $v$ è normale a $S$, si ha $v = \mathbf{0}$. Tutti e due gli spazi normali hanno dimensione $k$, quindi $b_z$ è un isomorfismo. L'applicazione $(z, v) \mapsto (z, b_z(v))$ è liscia, quindi è un isomorfismo da $\nu_S$ al pullback di $\nu_Z$ (@lem:vbd-fibrewise-iso).
2. Prendi $Z = \{c\}$. Il fibrato $\nu_Z$ è lo spazio vettoriale $T_cN$ su un singolo punto, e il suo tiratizzo indietro è $S \times T_cN$.
3. Il piano tangente a $S^2$ in $z \in C$ è lo spazio ortogonale a $z$. Il differenziale di $g|_{S^2}$ in $z$ è il prodotto con $\operatorname{grad} g(z)$ su questo piano. Non è $0$, poiché $\operatorname{grad} g(z)$ non è un multiplo di $z$. Quindi vicino a $C$ la curva è un insieme di livello regolare di $g|_{S^2}$, e si applica la parte 2. Per ogni curva chiusa in $S^2$ l'enunciato segue dalla @prop:mint-one-sided, perché $S^2$ è orientabile: la curva è a due lati, e un fibrato in linea con una sezione priva di zeri è banale.
:::

::: solution exr:tubn-klein-annulus
Le applicazioni dell'@ex:tubn-klein-curves generano il gruppo delle applicazioni
$$ g(x, y) = (x + k, \ (-1)^k y + l) , \qquad k, l \in \mathbb{Z} , $$ {#eq:tubn-klein-group}
e $\mathbb{R}^2 \to K$ è un rivestimento. Sia $\gamma \colon \mathbb{R} \to K$ una parametrizzazione di $C$ con periodo $1$ che è iniettiva su $[0, 1)$ e tale che $\gamma'(t) \neq \mathbf{0}$, e sia $\gamma(0) \notin A$. Questo è possibile, poiché $C \cap A$ è finito. Sia $\tilde{\gamma} = (x(t), y(t))$ un sollevamento. Allora $\tilde{\gamma}(t + 1) = g(\tilde{\gamma}(t))$ per ogni $t$, con una opportuna applicazione $g$ del gruppo.

*La striscia.* Sia $J$ la rotazione di $\mathbb{R}^2$ di un angolo retto e sia $n(t) = J\tilde{\gamma}'(t)$. Questo è un vettore normale alla curva sollevata. La parte lineare di $g$ è la matrice $G = \operatorname{diag}(1, (-1)^k)$, e $JG = (-1)^kGJ$. Quindi $n(t + 1) = JG\tilde{\gamma}'(t) = (-1)^k G n(t)$. Se $k$ è pari, $n$ dà un campo normale di $C$ privo di zeri, e la striscia è un anello. Se $k$ è dispari, ogni campo normale di $C$ ha la forma $\mu(t)n(t)$ con $\mu(t + 1) = -\mu(t)$. Quindi $\mu$ ha uno zero, il fibrato normale non è banale, e la striscia è un nastro di Möbius.

*Le intersezioni.* I punti comuni di $C$ e $A$ corrispondono ai valori $t \in (0, 1)$ con $x(t) \in \mathbb{Z}$. Per questi valori di $t$ si ha $x'(t) \neq 0$, poiché le curve sono in posizione trasversale. Quindi la parte intera di $x(t)$ cambia di $1$ oppure di $-1$ in quei punti, e da nessuna altra parte. Da $t = 0$ a $t = 1$ la variazione totale è $k$. Quindi il numero di punti comuni ha la stessa parità di $k$.

*Le quattro curve.* Le immagini di $y = 0$ e $y = \frac12$ incontrano $A$ una volta e le loro strisce sono nastri di Möbius. L'immagine di $y = \frac14$ incontra $A$ due volte, in $(0, \frac14)$ e nell'immagine di $(1, \frac14)$, che è $(0, -\frac14)$. La sua striscia è un anello. La quarta curva è $A$ stessa. Non è trasversale ad $A$, ma è il limite delle curve $x = s$ per $s \to 0$. Non incontrano $A$, quindi le loro strisce sono anelli, e lo stesso vale per la striscia di $A$ per la @prop:tubn-framed, con $g = x$.
:::

::: solution exr:tubn-move-point
1. Il segmento da $p$ a $q$ è un sottoinsieme compatto del convesso $B$. Sia $\lambda \colon \mathbb{R}^n \to [0, 1]$ liscia con supporto compatto in $B$ e $\lambda = 1$ sul segmento. Il flusso del campo $V(y) = \lambda(y)(q - p)$ è un'isotopia ambientale con supporto in $B$, per il @lem:tubn-time-flow. La curva $p + t(q - p)$ risolve l'equazione per $0 \leq t \leq 1$, quindi $\Phi_1(p) = q$.
2. Per il teorema del valor medio $|\lambda(y) - \lambda(y')| \cdot |q - p| \leq c|y - y'|$. Quindi $|\Phi_t(y) - \Phi_t(y')| \geq (1 - c)|y - y'|$, e $\Phi_t$ è iniettiva. Allo stesso modo $|d\Phi_t(w)| \geq (1 - c)|w|$, quindi il differenziale è invertibile e l'immagine di $\Phi_t$ è aperta. L'immagine è anche chiusa, poiché $\Phi_t$ è l'identità all'esterno di un compatto. Quindi $\Phi_t$ è suriettiva su $\mathbb{R}^n$, ed è un diffeomorfismo per il teorema della funzione inversa. Inoltre $\Phi_0 = \mathrm{id}$, perché $h(0) = 0$, e $\Phi_1(p) = p + (q - p) = q$.
3. Sia $d = |q - p| < R$, e scegli $c$ con $d/R < c < 1$. Allora $c/d > 1/R$. Esiste quindi una funzione liscia $\beta$ su $\mathbb{R}$ a valori in $[0, c/d]$, con supporto compatto in $(0, R)$ e con integrale $1$. Poni $\lambda(y) = 1 - \int_0^{|y - p|} \beta(s) \, ds$. Vale $1$ vicino a $p$ e $0$ vicino al bordo di $B$ ed esterno a $B$. Il suo gradiente ha lunghezza $\beta(|y - p|) \leq c/d$.
:::

::: solution exr:tubn-double-mobius
1. Definisci due applicazioni da $X$ a $K$ con
$$ i_1(x, v) = \bigl[ x, \tfrac{v}{4} \bigr] , \qquad i_2(x, v) = \bigl[ x, \tfrac12 - \tfrac{v}{4} \bigr] . $$ {#eq:tubn-double-klein}
Sono ben definite. Per la prima, $(x + 1, -\frac v4)$ è equivalente a $(x, \frac v4)$. Per la seconda, $(x + 1, \frac12 + \frac v4)$ è equivalente a $(x, -\frac12 - \frac v4)$ e a $(x, \frac12 - \frac v4)$. Un punto di $K$ ha un rappresentante con $-\frac14 \leq y < \frac34$, e $|y| \leq \frac14$ e $\frac14 \leq y \leq \frac34$ sono le immagini di $i_1$ e $i_2$. Le applicazioni $i_1$ e $i_2$ sono embedding su due regioni chiuse con un bordo comune, l'immagine di $y = \pm \frac14$. Per $v = 1$ tutte e due le applicazioni danno $y = \frac14$. Per $v = -1$ danno $y = -\frac14$ e $y = \frac34$, che sono equivalenti. Quindi $i_1 = i_2$ su $\partial X$, e insieme danno un omeomorfismo $D(X) \to K$. Prendi il collare $v = \pm(1 - s)$ di $X$. Nella carta $y$ di $K$ il bicollare vicino a $y = \frac14$ è $y = \frac14 + \frac s4$, e vicino a $y = -\frac14$ è $y = -\frac14 - \frac s4$. Quindi l'omeomorfismo è un diffeomorfismo. Gli assi sono le immagini di $y = 0$ e $y = \frac12$. La cucitura è l'immagine di $y = \frac14$, una curva chiusa di lunghezza $2$.
2. Sia $W$ il nastro di Möbius priv di un disco aperto. La sua caratteristica di Eulero è $0 - 1 = -1$, e quella di una circonferenza è $0$. Per il @thm:exc-mayer-vietoris $\chi(D(W)) = 2 \cdot (-1) - 0 = -2$. La superficie $D(W)$ è compatta, connessa e priva di bordo, e contiene un nastro di Möbius. Non è orientabile e per il @cor:cw-distinct-surfaces è omeomorfa alla superficie $N_4$, una somma di quattro piani proiettivi. È anche la bottiglia di Klein della parte 1 con due dischi rimossi e le due circonferenze di bordo incollate tra loro.
:::

::: solution exr:tubn-double-bounds
1. Sia $\chi \colon [0, 1) \to [0, 1]$ una funzione liscia con $\chi(s) = 1$ per $s \leq \frac13$ e $\chi(s) = 0$ per $s \geq \frac23$. Poni $b(\kappa(y, s)) = \chi(s)s + 1 - \chi(s)$, e $b = 1$ fuori dall'immagine di $\partial X \times [0, \frac23]$. Questa immagine è compatta, quindi è chiusa, e $b$ è liscio. È positiva fuori da $\partial X$, e coincide con $s$ per $s \leq \frac13$.
2. L'insieme $X'$ è chiuso in $X \times \mathbb{R}$ e limitato nel secondo fattore, quindi è compatto. Sia $(x, s) \in X'$. Se $x \notin \partial X$, allora $X \times \mathbb{R}$ è una varietà senza bordo intorno a $(x, s)$. La funzione $f = b(x) - s^2$ ha $0$ come valore regolare in quel punto: in uno zero si ha $s^2 = b(x) > 0$, quindi $\partial f/\partial s = -2s \neq 0$. Quindi $X' = \{ f \geq 0 \}$ è una varietà con bordo $f = 0$ intorno a $(x, s)$. Se $x = y \in \partial X$, allora $s = 0$. Intorno a $(y, 0)$ l'insieme $X'$ è $\{ (\kappa(y', \sigma), s) : \sigma \geq s^2 \}$. La condizione $\sigma \geq 0$ segue da $\sigma \geq s^2$. Quindi $(y', s, \sigma - s^2)$ sono coordinate in $\partial X \times \mathbb{R} \times [0, \infty)$, e $X'$ è una varietà con bordo $\sigma = s^2$ in quel punto.
3. Sia $g \colon [0, \frac13) \to [0, \frac13)$ una funzione liscia con $g(t) = t^2$ vicino a $0$, $g(t) = t$ per $t \geq \frac14$, e $g'(t) > 0$ per $t > 0$. Per esempio $g = \mu t^2 + (1 - \mu)t$ con una funzione liscia $\mu$ che cala da $1$ a $0$. Allora $g' = 2\mu t + (1 - \mu) + \mu'(t^2 - t)$, e nessun termine è negativo. Scrivi un punto di $D(X)$ vicino alla cucitura come $(y, t)$ con $|t| < \frac13$ nel bicollare @eq:tubn-bicollar con $t = -s$, cosicché $t \geq 0$ sia la prima copia. Sia
$$ \Theta(y, t) = \Bigl( \kappa(y, g(|t|)), \ \operatorname{sign}(t) \sqrt{g(|t|)} \Bigr) , $$ {#eq:tubn-double-boundary}
e $\Theta(x) = (x, \pm\sqrt{b(x)})$ negli altri punti, con il segno $+$ sulla prima copia. Per $|t| \geq \frac14$ tutte e due le definizioni coincidono. L'applicazione è una biiezione sull'insieme $s^2 = b(x)$. Dove $b > 0$ è un diffeomorfismo, poiché la radice è liscia e $g' > 0$. Vicino alla cucitura essa è $(y, t) \mapsto (\kappa(y, t^2), t)$, e $(y, s)$ sono coordinate su $\partial X'$ in quel punto. Quindi $\Theta$ è un diffeomorfismo.
4. Vale $S^n = D(D^n)$ per $n \geq 1$, il toro è il doppio dell'anello, e la bottiglia di Klein è il doppio del nastro di Möbius (@exr:tubn-double-mobius).
:::

::: solution exr:tubn-hopf-boundary
*Preparazione.* Sia $\kappa$ un collare di $\partial X$. Vicino a $\partial X$ il campo ha una componente lungo $\partial/\partial s$ e in $s = 0$ essa è negativa. Poiché $\partial X$ è compatto, questa componente è negativa per $s \leq \varepsilon$, con un opportuno $\varepsilon > 0$. Sia $\chi(s)$ una funzione uguale a $1$ per $s \leq \varepsilon/3$ e a $0$ per $s \geq 2\varepsilon/3$. Sostituisci $V$ con $(1 - \chi)V - \chi \, \partial/\partial s$ in tale regione. La componente lungo $\partial/\partial s$ resta negativa, quindi non compaiono nuovi zeri e i vecchi zeri mantengono i loro indici. Possiamo quindi supporre che $V = -\partial/\partial s$ vicino a $\partial X$.

1. Lo spazio $D(X)$ è una varietà compatta e $X$ è un suo retratto. Perciò l'omologia di $X$ è una somma diretta dell'omologia di $D(X)$ e tutti i numeri di Betti sono finiti. Le due copie di $X$ sono retratti di deformazione di intorni aperti, che si ottengono dal bicollare, e la loro intersezione è $\partial X$. Per il @thm:exc-mayer-vietoris la somma alternata dei ranghi è $\chi(\partial X) - 2\chi(X) + \chi(D(X)) = 0$.
2. Nel bicollare @eq:tubn-bicollar la prima copia è $s \leq 0$ e lì $V$ è $+\partial/\partial s$ nella coordinata del bicollare. Sulla seconda copia prendi $-V$, che è pure $+\partial/\partial s$. I due campi si incollano in un campo continuo su $D(X)$. Uno zero $p$ di $V$ dà due zeri, con indici $\operatorname{ind}_p(V)$ e $\operatorname{ind}_p(-V) = (-1)^n \operatorname{ind}_p(V)$, poiché l'applicazione antipodale di $S^{n-1}$ ha grado $(-1)^n$. Per il @thm:oint-poincare-hopf e la parte 1
$$ (1 + (-1)^n) \sum_p \operatorname{ind}_p(V) = 2\chi(X) - \chi(\partial X) . $$ {#eq:tubn-hopf-double}
Per $n$ pari la varietà $\partial X$ ha dimensione dispari e non ha bordo. Perciò $\chi(\partial X) = 0$ per la @prop:pdual-odd-euler, e la tesi segue. (Se $\partial X = \emptyset$, usa direttamente il @thm:oint-poincare-hopf.)
3. Sia $n$ dispari. La varietà $X'$ dell'@exr:tubn-double-bounds ha dimensione pari $n + 1$. Sia $U(x, s) = (V(x), cs)$ con $c > 0$.

*$U$ è uscente.* Vale $X' = \{ s^2 - b(x) \leq 0 \}$, quindi dobbiamo mostrare che la derivata di $s^2 - b$ nella direzione $U$ è positiva dove $s^2 = b(x)$. Vale $2cs^2 - db(V) = 2c \, b(x) - db(V(x))$. Vicino a $\partial X$ si ha $db(V) = -1$, quindi è almeno $1$. Sul resto di $X$ la funzione $b$ ha un minimo positivo e $db(V)$ è limitata, quindi è positiva per $c$ abbastanza grande.

*Gli zeri.* Sono i punti $(p, 0)$ con $V(p) = \mathbf{0}$. Mostriamo che $\operatorname{ind}_{(p, 0)}(U) = \operatorname{ind}_p(V)$. In una carta sia $B' \subset \mathbb{R}^{n+1}$ una palla chiusa attorno a $(p, 0)$ che non contiene altri zeri, e sia $B = B' \cap \mathbb{R}^n$. Come nella dimostrazione del @lem:oint-index-diffeo, esiste una funzione liscia $G$ vicina a $B$, prossima a $V$ quanto si vuole, i cui zeri $p_i$ in $B$ sono non degeneri. Allora $\operatorname{ind}_p(V)$ è la somma dei segni di $\det dG_{p_i}$. Se $G$ è abbastanza vicina a $V$, l'omotopia da $(V, cs)$ a $(G, cs)$ non ha zeri su $\partial B'$. Gli zeri di $(G, cs)$ in $B'$ sono i punti $(p_i, 0)$, e il determinante in questi punti è $c \det dG_{p_i}$. Quindi il @lem:oint-direction dà la stessa somma.

*Fine.* Per la parte 2, per $X'$ la somma degli indici è $\chi(X')$. Le applicazioni $(x, s) \mapsto (x, (1 - t)s)$ restano in $X'$ e la contraggono a $X \times \{0\}$. Quindi $\chi(X') = \chi(X)$.

4. Su $D^n$ il campo $V(x) = x$ punta verso l'esterno, e il suo unico zero ha indice $1 = \chi(D^n)$. Se $V$ punta verso l'interno, allora $-V$ punta verso l'esterno, e $\sum_p \operatorname{ind}_p(V) = (-1)^n \chi(X)$.
:::

::: solution exr:tubn-euler-sum
1. Sia $M^\circ$ la varietà $M$ privata di un disco aperto. La varietà $M$ è l'unione di $M^\circ$ e di un disco chiuso, e questi si incontrano in $S^{n-1}$. Per il @thm:exc-mayer-vietoris si ha $\chi(M) = \chi(M^\circ) + 1 - \chi(S^{n-1})$, e lo stesso vale per $N$. La somma $M \# N$ è l'unione di $M^\circ$ e $N^\circ$, che si incontrano in $S^{n-1}$. Quindi
$$ \chi(M \# N) = \chi(M^\circ) + \chi(N^\circ) - \chi(S^{n-1}) = \chi(M) + \chi(N) - 2 + \chi(S^{n-1}) . $$ {#eq:tubn-euler-sum}
Infine $\chi(S^{n-1}) + \chi(S^n) = 2$, poiché uno dei due numeri è $2$ e l'altro è $0$.
2. Per $k$ copie di $\mathbb{R}P^2$ ottieni $k - 2(k - 1) = 2 - k$. Per $k$ copie di $\mathbb{C}P^2$ ottieni $3k - 2(k - 1) = k + 2$.
3. In dimensione $4$ una somma con $\mathbb{C}P^2$ aumenta $\chi$ di $1$, mentre una somma con $S^1 \times S^3$ lo diminuisce di $2$, poiché $\chi(S^1 \times S^3) = 0$. Si parte da $S^4$, dove $\chi = 2$. Con $j$ copie di $\mathbb{C}P^2$ e $l$ copie di $S^1 \times S^3$ il numero è $2 + j - 2l$. Per $m \geq 2$ si prende $l = 0$ e $j = m - 2$. Per $m < 2$ si prende $j \in \{0, 1\}$ con $j \equiv m$ modulo $2$, e $l = (2 + j - m)/2$.
:::

::: solution exr:tubn-collar-field
1. Copri $X$ con carte $U_i$ dotate di una partizione dell'unità subordinata $(\psi_i)$. In una carta in un semispazio che incontra $\partial X$ sia $V_i = \partial/\partial x_n$, e nelle altre carte sia $V_i = \mathbf{0}$. Poni $V = \sum_i \psi_i V_i$. In un punto di $\partial X$ un vettore punta verso l'interno esattamente quando la sua ultima componente è positiva, in ogni carta. Una combinazione convessa di questi vettori è un vettore di questo tipo. Quindi $V$ punta verso l'interno lungo $\partial X$.
2. Sia $y \in \partial X$. In una carta intorno a $y$ prolunga $V$ a un campo liscio su un sottoinsieme aperto di $\mathbb{R}^n$. Il suo flusso $\theta_s(x)$ è definito ed è liscio per $x$ vicino a $y$ e $|s| < \varepsilon_y$, per il @thm:vff-fundamental-flows. Se rendiamo piccolo $\varepsilon_y$ e l'intorno, l'ultima componente di $V$ è positiva in tutti i punti $\theta_s(x)$. Quindi per $x \in \partial X$ l'ultima coordinata di $\theta_s(x)$ è positiva per $s > 0$ e negativa per $s < 0$. In particolare $\theta_s(x) \in X$ per $s \geq 0$. Le curve integrali di $V$ in $X$ con la stessa condizione iniziale coincidono, quindi le applicazioni locali si incollano. Un numero finito di questi intorni copre $\partial X$, e $\varepsilon$ è il più piccolo dei loro numeri $\varepsilon_y$.
3. Il differenziale di $\theta$ in $(y, 0)$ è l'identità su $T_y\partial X$ e manda $\partial/\partial s$ nel vettore uscente $V(y)$. Quindi è un isomorfismo. Per il teorema della funzione inversa l'applicazione prolungata è un diffeomorfismo tra intorni di $(y, 0)$ e di $y$ in $\mathbb{R}^n$. Per la parte 2 essa manda $s \geq 0$ in $X$ e $s < 0$ all'esterno. Quindi vicino a $(y, 0)$ l'applicazione $\theta \colon \partial X \times [0, \varepsilon) \to X$ è un diffeomorfismo su un sottoinsieme aperto di $X$.

Supponi che $\theta$ non sia iniettiva su $\partial X \times [0, \varepsilon')$ per ogni $\varepsilon' > 0$. Allora esistono punti $(y_j, s_j) \neq (y_j', s_j')$ con la stessa immagine e con $s_j, s_j' \to 0$. Scegli una sottosuccessione con $y_j \to y$ e $y_j' \to y'$. Nel limite $y = y'$. Quindi per $j$ abbastanza grande tutti e due i punti stanno in un intorno di $(y, 0)$ in cui $\theta$ è iniettiva, una contraddizione. Perciò per un $\varepsilon'$ abbastanza piccolo l'applicazione $\theta$ è un diffeomorfismo locale iniettivo su $\partial X \times [0, \varepsilon')$, e $\kappa(y, s) = \theta_{\varepsilon's}(y)$ è un collare.
:::

::: solution exr:tubn-proper-diffeo
1. Per $n = 0$ non c'è nulla da dimostrare. Per $n \geq 1$, per il @thm:tubn-ehresmann $p$ è suriettiva ed è un rivestimento con un numero finito di fogli. Lo spazio $\mathbb{R}^n$ è connesso e semplicemente connesso, quindi l'identità della base ammette un sollevamento $\sigma \colon \mathbb{R}^n \to \mathbb{R}^n$ con $p \circ \sigma = \mathrm{id}$ per un punto $x$ qualsiasi (per il @cor:covr-simply-connected-lift). Allora $\sigma \circ p$ e $\mathrm{id}$ sono due sollevamenti di $p$ che coincidono in $x$, quindi sono uguali. Quindi $p$ è biiettiva. Ogni $dp$ è un isomorfismo, quindi $p$ è un diffeomorfismo.
2. Supponi che $p \colon \mathbb{R}^n \to \mathbb{R}^m$ sia una submersione propria con $n > m \geq 1$. La fibra $F = p^{-1}(\mathbf{0})$ è una varietà compatta senza bordo di dimensione $n - m \geq 1$ e non è vuota. L'applicazione $H(x, t) = (1 - t)x$ contrae $F$ in $\mathbb{R}^n$ e l'immagine di $F \times [0, 1]$ è compatta. Quindi $p \circ H$ assume valori in un cubo $Q = (-R, R)^m$. La dimostrazione del @thm:tubn-ehresmann funziona per questo cubo, poiché la base è una singola carta: prendi $\chi = 1$ su $Q$. Esiste quindi un diffeomorfismo $\Psi \colon F \times Q \to p^{-1}(Q)$ con $\Psi(x, \mathbf{0}) = x$. Sia $\operatorname{pr}$ la proiezione da $F \times Q$ a $F$. Le applicazioni $\operatorname{pr} \circ \Psi^{-1} \circ H_t$ costituiscono un'omotopia dall'identità di $F$ a un'applicazione costante. Quindi $F$ è contraibile. Per la @prop:mint-contractible questo è impossibile per una varietà compatta di dimensione positiva senza bordo.
3. L'applicazione $(x, y) \mapsto (e^x \cos y, e^x \sin y)$ ha determinante $e^{2x} \neq 0$, e $(0, 0)$ e $(0, 2\pi)$ hanno la stessa immagine. Non è propria.
:::

::: solution exr:tubn-two-discs
1. Solleva $\varphi$ a una funzione liscia $g$ tale che $\varphi(e^{i\theta}) = e^{ig(\theta)}$. Allora $g' \neq 0$ ovunque e $g(\theta + 2\pi) = g(\theta) + 2\pi d$ con $d$ intero. Poiché $g$ è monotona, $d \neq 0$. Se $|d| \geq 2$, allora $g$ assume il valore $g(0) + 2\pi$ oppure $g(0) - 2\pi$ in un punto di $(0, 2\pi)$ e $\varphi$ non è iniettiva. Quindi $d = \pm 1$ e $g'$ ha il segno di $d$. Sia $g_t(\theta) = (1 - t)g(\theta) + t \, d\theta$. La sua derivata ha il segno di $d$ e $g_t(\theta + 2\pi) = g_t(\theta) + 2\pi d$. Quindi $g_t$ manda biiettivamente un intervallo di lunghezza $2\pi$ in un altro intervallo analogo e induce un diffeomorfismo $\varphi_t$ di $S^1$. Si ha $\varphi_0 = \varphi$ e $\varphi_1$ è $w \mapsto w$ oppure $w \mapsto \bar{w}$.
2. Per la parte 1 e la @prop:tubn-isotopic-gluing possiamo supporre che l'applicazione di incollaggio sia l'identità o la riflessione. La riflessione si prolunga a $D^2$. Quindi la parte 2 di quella proposizione, con $\alpha = \mathrm{id}$ e $\beta$ la riflessione, afferma che tutti e due i casi danno la stessa varietà. Nel caso dell'identità si ha $D(D^2) = S^2$.
3. Sia $\varphi_1$ l'estremo dell'omotopia della parte 1. Si prolunga a un'isometria $L$ di $D^2$. Le applicazioni $\varphi_t \circ \varphi_1^{-1}$ conducono da $\varphi \circ \varphi_1^{-1}$ all'identità. Come nell'@eq:tubn-collar-twist, un collare di $S^1$ in $D^2$ dà un diffeomorfismo $\Psi$ di $D^2$ che è $\varphi \circ \varphi_1^{-1}$ su $S^1$ e l'identità all'interno. Allora $\Psi \circ L$ prolunga $\varphi$.
:::

::: solution exr:tubn-one-form
1. Fissa $x_0 \in M$ e sia $f(x)$ la classe di $\int_{x_0}^x \alpha$ modulo $\mathbb{Z}$, lungo un cammino qualsiasi. Due cammini differiscono per una curva chiusa, quindi $f$ è ben definita. Intorno a ogni punto $\alpha = dg$ con una funzione liscia $g$, e $f$ è $g$ più una costante. Quindi $f$ è liscia e $f^*(dt) = \alpha$. Poiché $\alpha$ non ha zeri, $f$ è una submersione. La varietà $M$ è compatta, quindi $f$ è una fibrazione per il @thm:tubn-ehresmann.
2. Se tutti gli integrali fossero $0$, allora $\alpha = dg$ su $M$ con una funzione $g$, e in un massimo di $g$ la forma sarebbe nulla. Quindi il gruppo è $d\mathbb{Z}$ con $d \geq 1$.

*Caso $d = 1$.* Scegli una metrica su $M$. Il campo vettoriale $V$ che appartiene ad $\alpha$, diviso per $|\alpha|^2$, soddisfa $\alpha(V) = 1$. Il suo flusso $\theta_s$ esiste per tutti i tempi, e $f(\theta_s(x)) = f(x) + s$. Siano $x$ e $x'$ punti di una stessa fibra, e sia $\gamma$ un cammino in $M$ da $x$ a $x'$. Il numero $\int_\gamma \alpha$ è un intero $k$, perché $f(x) = f(x')$. Esiste una curva chiusa con integrale $-k$ che, con un cammino verso $x'$ e ritorno, parte da $x'$. Aggiungila a $\gamma$. Così possiamo supporre che $\int_\gamma \alpha = 0$. Sia $a(t)$ l'integrale di $\alpha$ lungo $\gamma$ da $0$ a $t$. Il cammino $t \mapsto \theta_{-a(t)}(\gamma(t))$ resta nella fibra, poiché $f(\gamma(t)) = f(x) + a(t)$. Va da $x$ a $x'$, poiché $a(0) = a(1) = 0$. Quindi la fibra è connessa.

*Caso generale.* La forma $\alpha/d$ dà un'applicazione $f_1$ con fibre connesse, e $f = m \circ f_1$ con $m(t) = d \cdot t$ su $\mathbb{R}/\mathbb{Z}$. Ogni punto ha $d$ controimmagini con $m$. Quindi una fibra di $f$ è l'unione di $d$ fibre di $f_1$, che sono chiuse, disgiunte e connesse.
3. Qui $f(x, y) = 2x + 4y$ modulo $1$. Un laccio della classe $(p, q)$ ha integrale $2p + 4q$, quindi $d = 2$, e $f_1(x, y) = x + 2y$. La fibra di $f$ sopra $c$ è composta dalle due curve chiuse $x + 2y = \frac c2$ e $x + 2y = \frac{c + 1}{2}$ modulo $1$. Tutte e due sono rette e vanno nella direzione $(-2, 1)$.
:::

::: solution exr:tubn-homology-spheres
1. Per una $n$-varietà compatta, connessa e orientata i gruppi $H_0$ e $H_n$ sono $\mathbb{Z}$. Per $0 < k < n$ il @thm:pdual-closed dà $H_k \cong H^{n-k}$. Quindi per la @prop:tubn-sum-homology si ha $H_k(M \# N) \cong H_k(M) \oplus H_k(N)$ per $0 < k < n$. La somma è $0$ esattamente se tutti e due i termini sono $0$.
2. Sia $M^\circ$ l'insieme $M$ privato di un disco aperto. È un retratto di deformazione di $M$ privato di un punto, quindi $\pi_1(M^\circ) \cong \pi_1(M)$ per la @prop:trnv-complement, poiché la codimensione di un punto è $n \geq 3$. Lo stesso vale per $N$. Ingrossa $M^\circ$ e $N^\circ$ in $M \# N$ a insiemi aperti con bicollare. La loro intersezione è $S^{n-1} \times (-1, 1)$, che è semplicemente connesso per $n \geq 3$. Quindi il @thm:svk-van-kampen dà il prodotto libero.
3. Sia $P_k$ la somma connessa di $k$ copie di $P$. Per la parte 1 è una sfera di omologia, e per la parte 2 il suo gruppo è il prodotto libero di $k$ copie di $G$. Un omomorfismo da questo prodotto a $G$ è una $k$-upla di omomorfismi $G \to G$. Quindi il loro numero è $h^k$, dove $h$ è il numero di omomorfismi $G \to G$. È finito, poiché $G$ è finito, e $h \geq 2$, perché l'identità e l'omomorfismo banale sono diversi. Quindi i gruppi $\pi_1(P_k)$ per $k = 1, 2, 3, \dots$ non sono isomorfi tra loro, e nessuna due delle varietà $P_k$ sono omeomorfe.
:::

::: solution exr:tubn-mapping-tori
1. Sia $I$ un intervallo aperto di lunghezza al più $1$ e sia $U$ la sua immagine in $\mathbb{R}/\mathbb{Z}$. Ogni orbita sopra $U$ ha esattamente un punto in $M \times I$. Quindi $M \times I \to p^{-1}(U)$ è una biiezione, dove $p([x, s]) = s$ modulo $1$, ed è un omeomorfismo, poiché lo sono anche le applicazioni del gruppo. Per due intervalli il passaggio da una descrizione all'altra è $(x, s) \mapsto (f^k(x), s - k)$ su ogni parte dell'intersezione, ed è liscia. Tre intervalli di questo tipo coprono la circonferenza, quindi $T_f$ è a base numerabile. Due punti sopra punti diversi della circonferenza hanno intorni disgiunti, e lo stesso vale per due punti sopra $U$. Quindi $T_f$ è una varietà, e le applicazioni $M \times I \to p^{-1}(U)$ mostrano che $p$ è un fibrato con fibra $M$.
2. Sia $f_t$ l'isotopia da $f_0 = f$ a $f_1 = g$, costante per $t \leq 0$ e per $t \geq 1$. Per $0 \leq s \leq 1$ sia $\psi_s = g^{-1} \circ f_{2 - 3s}$. È l'identità per $s \leq \frac13$ e $g^{-1} \circ f$ per $s \geq \frac23$. Prolunga questa famiglia a tutti gli $s \in \mathbb{R}$ ponendo
$$ \psi_s = g^{-1} \circ \psi_{s-1} \circ f . $$ {#eq:tubn-equivariant}
Per $s = 1$ la regola dà $g^{-1} \circ f$, che coincide con la prima definizione. La famiglia è costante vicino a ogni intero, quindi è liscia in $(x, s)$. Sia $\Psi(x, s) = (\psi_s(x), s)$ su $M \times \mathbb{R}$. È una biiezione con differenziale invertibile, quindi è un diffeomorfismo. Per questa regola vale $\psi_{s-1}(f(x)) = g(\psi_s(x))$. Quindi $\Psi$ manda la coppia $(f(x), s - 1)$ in $(g(\psi_s(x)), s - 1)$ e trasporta le orbite di $f$ nelle orbite di $g$. Induce un diffeomorfismo $T_f \to T_g$.
3. Per l'@exr:tubn-two-discs servono soltanto l'identità e la riflessione. L'identità dà il toro. Per la riflessione scrivi $w = e^{2\pi iy}$. I punti $(y, s)$, $(y + 1, s)$ e $(-y, s - 1)$ sono identificati, e questa è la bottiglia di Klein dell'@ex:tubn-klein-curves con $x = s$.
4. La varietà $E$ è compatta, poiché $p$ è propria. Come nella dimostrazione del @thm:tubn-ehresmann esiste un campo $V$ su $E$ con $dp(V) = \partial/\partial t$. Il suo flusso soddisfa $p(\theta_s(x)) = p(x) + s$. Sia $F = p^{-1}(0)$. Tutte le fibre sono diffeomorfe, quindi $F \cong M$. L'applicazione $f = \theta_1|_F$ è un diffeomorfismo di $F$. L'applicazione $F \times \mathbb{R} \to E$, $(x, s) \mapsto \theta_s(x)$, è suriettiva, perché $e = \theta_s(\theta_{-s}(e))$ per $s$ nella classe $p(e)$. Il suo differenziale è un isomorfismo, poiché $V$ non è tangente alle fibre. Se $\theta_s(x) = \theta_{s'}(x')$, allora $s' = s - k$ con $k \in \mathbb{Z}$, e $x' = \theta_k(x) = f^k(x)$. Quindi essa induce un diffeomorfismo $T_f \to E$.
:::

::: solution exr:tubn-rn-isotopic
1. Le applicazioni $f - tf(\mathbf{0})$ sono un'isotopia verso un diffeomorfismo che fissa $\mathbf{0}$, quindi poni $f(\mathbf{0}) = \mathbf{0}$. Per $0 < t \leq 1$ sia $f_t(x) = \frac1t f(tx)$, un diffeomorfismo di $\mathbb{R}^n$. Per il teorema fondamentale del calcolo $f(x) = B(x)x$ con una matrice liscia $B(x)$ e $B(\mathbf{0}) = df_{\mathbf{0}}$. Quindi $f_t(x) = B(tx)x$, che è liscio in $(x, t)$ anche per $t = 0$, e $f_0$ è l'applicazione lineare $df_{\mathbf{0}}$. Il suo determinante è positivo. Il @lem:tubn-gl dà un cammino liscio di matrici invertibili da essa a $I$. Unisci i tre pezzi con la funzione a gradini $h$.
2. Se un'isotopia ha supporto compatto, la sua estremità è l'identità all'esterno di un insieme compatto. Ma la traslazione non ha punti fissi. Per la palla $B$ sia $\lambda$ una funzione liscia a supporto compatto che vale $1$ su una palla che contiene $B$ e $B + \mathbf{e}_1$. Questa palla più grande è convessa. Quindi il flusso del campo $\lambda\mathbf{e}_1$ porta $x \in B$ in $x + t\mathbf{e}_1$ per $0 \leq t \leq 1$.
3. Sia $\overline{B}$ la palla chiusa. Dalla parte 1 esiste un'isotopia $f_t$ dall'identità a $f$ attraverso diffeomorfismi. La sua restrizione a $\overline{B}$ è un'isotopia di embedding della varietà compatta $\overline{B}$ in $\mathbb{R}^n$, dall'inclusione a $f|_{\overline{B}}$. Per il @thm:tubn-isotopy-extension esiste un'isotopia ambiente $\Phi$ a supporto compatto con $\Phi_1(x) = f(x)$ per ogni $x \in \overline{B}$.
:::

::: solution exr:tubn-tischler
*1 dà 2.* Sia $f \colon M \to \mathbb{R}/\mathbb{Z}$ una submersione e $\alpha = f^*(dt)$. Questa forma è chiusa, poiché $dt$ è chiusa, e non ha zeri, poiché $df_x$ è suriettiva per ogni $x$.

*2 dà 1.* Sia $\alpha$ chiusa senza zeri. L'omologia della varietà compatta $M$ è finitamente generata, come dice G5 nella @sec:pdual-consequences. Quindi $H_1(M)$ è la somma di un gruppo finito e di un gruppo libero con base $a_1, \dots, a_b$. Per il @thm:shom-hurewicz ogni $a_i$ è la classe di una curva chiusa $c_i$, e possiamo sceglierla liscia. Per il @thm:drc-de-rham esistono $1$-forme chiuse $\beta_1, \dots, \beta_b$ con $\int_{c_i} \beta_j = 1$ per $i = j$ e $0$ per $i \neq j$. Per numeri reali $\varepsilon_j$ la forma
$$ \alpha' = \alpha + \sum_{j=1}^b \varepsilon_j \beta_j $$ {#eq:tubn-rational-form}
è chiusa, e $\int_{c_i} \alpha' = \int_{c_i} \alpha + \varepsilon_i$. Scegli una metrica. Poiché $M$ è compatta, $|\alpha|$ ha un minimo positivo, e le $|\beta_j|$ sono limitate. Quindi per $\varepsilon_j$ abbastanza piccoli la forma $\alpha'$ non ha zeri. I numeri razionali sono densi, quindi possiamo scegliere gli $\varepsilon_i$ piccoli in modo che tutti i numeri $\int_{c_i} \alpha'$ siano razionali.

Sia $q \geq 1$ un denominatore comune. L'integrale della forma chiusa $q\alpha'$ lungo una curva chiusa dipende solo dalla classe della curva in $H_1(M)$, ed è un omomorfismo. È $0$ sulle classi di ordine finito e un intero su ogni $a_i$. Quindi tutti gli integrali di $q\alpha'$ lungo curve chiuse sono interi, e l'@exr:tubn-one-form dà una fibrazione $M \to \mathbb{R}/\mathbb{Z}$.
:::

::: solution exr:tubn-reach-curves
1. Il programma in `examples/G9/tubes` stampa i valori seguenti, qui con sei cifre.

| curva | output | $1/\kappa$ |
| --- | --- | --- |
| ellisse $(1, 1)$ | $1.000000$ | $1$ |
| ellisse $(2, 1)$ | $0.500004$ | $0.5$ |
| ellisse $(3, 1)$ | $0.333340$ | $0.333333$ |
| ellisse $(3, 2)$ | $1.333337$ | $1.333333$ |
| $r = 1 + 0.1 \cos 3t$ | $0.605001$ | $0.605$ |
| $r = 1 + 0.3 \cos 2t$ | $0.676001$ | $0.676$ |
| $r = 1 + 0.2 \cos 5t$ | $0.152405$ | $0.152381$ |
| nodo $(2, 3)$ | $0.831642$ | $1.430293$ |
| nodo $(2, 5)$ | $0.564406$ | $1.208041$ |
| nodo $(3, 5)$ | $0.534271$ | $1.380513$ |

Un collo di bottiglia decide per i tre nodi: l'output è molto minore di $1/\kappa$ e il programma indica due punti che sono lontani sulla curva. Per la circonferenza tutti e due i valori sono $1$. Per le altre sei curve decide la curvatura e la coppia migliore è formata da punti vicini.

2. Per una curva $r(t)$ in coordinate polari $\kappa = |r^2 + 2r'^2 - rr''| / (r^2 + r'^2)^{3/2}$. A $t = 0$ si ha $r = 1 + a$, $r' = 0$ e $r'' = -ak^2$. A $t = \pi/k$ si ha $r = 1 - a$, $r' = 0$ e $r'' = ak^2$. Quindi i valori sono
$$ \frac{1 + a + ak^2}{(1 + a)^2} \quad \text{e} \quad \frac{|1 - a - ak^2|}{(1 - a)^2} . $$ {#eq:tubn-flower-curvature}
La curva è simmetrica rispetto agli assi in questi due angoli. Quindi la curvatura è una funzione pari della distanza di $t$ da questi parametri, e la sua derivata è $0$ lì. Per $(0.1, 3)$ i valori sono $2/1.21$ e $0$. Il maggiore dà $1/\kappa = 0.605$. Per $(0.3, 2)$ sono $2.5/1.69$ e $0.5/0.49$, quindi $1/\kappa = 0.676$. Per $(0.2, 5)$ sono $6.2/1.44$ e $4.2/0.64$. Qui il secondo è maggiore, e $1/\kappa = 0.152381$: la curva si piega di più dove è scavata verso l'interno. Tutti e tre i numeri sono coerenti con la tabella.

3. Gli output sono $0.536708$ per $20$ punti, $0.500370$ per $200$ punti e $0.500004$ per $2000$ punti. Per l'@eq:tubn-ellipse-pair l'errore è $\frac34(1 - \cos\theta) \approx \frac38\theta^2$ con $\theta = 2\pi/m$ per $m$ punti. Quindi dieci volte più punti rendono l'errore circa $100$ volte più piccolo.
:::

::: solution exr:tubn-lean-flow
Una soluzione che parte dal punto $\Phi(a, b, x)$ al tempo $b$ è la soluzione attraverso $x$ al tempo $a$, per il principio di unicità. Quindi $\Phi(b, a, \cdot)$ e $\Phi(a, b, \cdot)$ sono inverse l'una dell'altra.

```lean
import Mathlib.Analysis.ODE.ExistUnique

open scoped NNReal

example {E : Type*} [NormedAddCommGroup E] [NormedSpace ℝ E] {K : ℝ≥0}
    {V : ℝ → E → E} (hV : ∀ t, LipschitzWith K (V t)) {Φ : ℝ → ℝ → E → E}
    (start : ∀ a x, Φ a a x = x)
    (flow : ∀ a x t, HasDerivAt (fun s => Φ a s x) (V t (Φ a t x)) t) (t : ℝ) :
    Function.Bijective (Φ 0 t) := by
  have back : ∀ a b x, Φ b a (Φ a b x) = x := by
    intro a b x
    have h : (fun s => Φ b s (Φ a b x)) = fun s => Φ a s x :=
      ODE_solution_unique_univ (s := fun _ => Set.univ) (t₀ := b)
        (fun s => (hV s).lipschitzOnWith)
        (fun s => ⟨flow b (Φ a b x) s, Set.mem_univ _⟩)
        (fun s => ⟨flow a x s, Set.mem_univ _⟩)
        (start b (Φ a b x))
    have h' := congrFun h a
    simpa [start] using h'
  exact Function.bijective_iff_has_inverse.mpr ⟨Φ t 0, back 0 t, back t 0⟩
```

La dimostrazione non richiede supporto compatto. L'ipotesi è che esista una soluzione per tutti i tempi, e la costante di Lipschitz garantisce l'unicità.
:::
