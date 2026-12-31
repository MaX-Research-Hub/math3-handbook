---
title: Angoli
source: content/G9-differential-topology/05-tubular-neighbourhoods/07-tubn-corners.md
source_hash: "ec261188"
translator: agent
reviewed_by: ""
---

Il quadrato $[0, 1] \times [0, 1]$ è un prodotto di due varietà con bordo, ma non è una varietà con bordo nel nostro senso. Ha quattro angoli. Un disco non ne ha nessuno, e nondimeno vogliamo dire che il quadrato «è» un disco. Questa sezione spiega come.

## Da dove provengono gli angoli

Sia $\mathbb{R}^n_{++}$ l'insieme $[0, \infty)^2 \times \mathbb{R}^{n-2}$, per $n \geq 2$. Un'applicazione da un sottoinsieme aperto di esso è liscia se in ogni punto si prolunga a un'applicazione liscia su un sottoinsieme aperto di $\mathbb{R}^n$.

::: definition def:tubn-corners (Varietà con angoli) {lean="none: Mathlib has corners in the model EuclideanQuadrant, and no pair of sides"}
Una *varietà con angoli* in questo capitolo è uno spazio di Hausdorff con base numerabile che è un insieme $W$ munito di un atlante di carte su aperti di $\mathbb{R}^n_{++}$ con cambi di carte lisce. Ha due sottoinsiemi chiusi $\partial_0W$ e $\partial_1W$, i *lati*. Intorno a ogni punto esiste una carta $(x_1, \dots, x_n)$ tale che $\partial_0W$ è vuoto oppure è $\{ x_1 = 0 \}$, e $\partial_1W$ è vuoto oppure è $\{ x_2 = 0 \}$, e nessuna altra coordinata ha un bordo. L'insieme $C = \partial_0W \cap \partial_1W$ è l'*insieme degli angoli*.
:::

Un cambio di carte manda punti angolari in punti angolari. Le velocità in un punto di tutte le curve che partono da lì e restano nell'insieme formano un cono. È tutto $\mathbb{R}^n$ in un punto interno, un semispazio in un punto di un lato, e l'insieme $\{ v_1 \geq 0, v_2 \geq 0 \}$ in un angolo. Nessun isomorfismo lineare manda uno di questi coni nell'altro. Perciò $C$ è un sottoinsieme chiuso, ed è una varietà di dimensione $n - 2$ senza bordo. Ogni lato è una varietà con bordo $C$.

L'esempio principale è un prodotto. Se $X$ e $Y$ sono varietà con bordo, $W = X \times Y$ ha come lati $\partial X \times Y$ e $X \times \partial Y$ e come insieme degli angoli $\partial X \times \partial Y$. Qui in un angolo si incontrano solo due lati. Un cubo ha punti in cui si incontrano tre lati, e non li trattiamo. Escludiamo anche la goccia con un solo angolo, il cui bordo è un unico arco che va dall'angolo a se stesso: non ha due lati.

## Arrotondare un angolo

L'idea sta nel piano. In coordinate polari il quadrante è dato dagli angoli $\alpha$ compresi tra $0$ e $\pi/2$. Raddoppia l'angolo:
$$ q(\rho \cos \alpha, \rho \sin \alpha) = (\rho \cos 2\alpha, \rho \sin 2\alpha) , \qquad q(s, t) = \frac{1}{\sqrt{s^2 + t^2}} \, (s^2 - t^2, \ 2st) . $$ {#eq:tubn-doubling}
Questo è un omeomorfismo dal quadrante $[0, \infty)^2$ al semipiano $\{ (a, b) : b \geq 0 \}$, come nella @fig:tubn-corner. Fuori dall'angolo è un diffeomorfismo. All'angolo non è liscio: il bordo piega di un angolo retto davanti a $q$ e prosegue diritto dietro di essa.

::: figure fig:tubn-corner {fig=g9-tubn-corner width=0.95}
L'applicazione $q$ dell'@eq:tubn-doubling. (a) Il quadrante con circonferenze e raggi attorno all'angolo. (b) Le loro immagini nel semipiano. Tutti gli angoli con vertice in quel punto vengono raddoppiati, e le distanze dall'angolo restano le stesse.
:::

Per il caso generale ci serve un collare dell'insieme degli angoli. È un diffeomorfismo $c$ da $C \times [0, 1)^2$ su un intorno aperto di $C$ in $W$ tale che $c(y, 0, 0) = y$. I punti $c(y, 0, t)$ stanno in $\partial_0W$ e i punti $c(y, s, 0)$ in $\partial_1W$.

::: proposition prop:tubn-corners (Smussatura degli angoli) {lean="none: Mathlib has no smoothing of corners"}
Sia $W$ una varietà con angoli, con insieme degli angoli $C$.

1. L'insieme degli angoli ha un collare $c$. Esiste una sola struttura di varietà liscia con bordo sullo spazio $W$ con due proprietà. Coincide con quella data su $W \setminus C$, e $(\mathrm{id} \times q) \circ c^{-1}$ è un diffeomorfismo dall'immagine di $c$ su un aperto di $C \times \{ (a, b) : b \geq 0 \}$. Indichiamo con $W_c$ questa varietà. Il suo bordo è $\partial_0W \cup \partial_1W$.
2. Sia $C$ compatto, sia $c'$ un altro collare di $C$ e sia $U$ un intorno di $C$. Esiste un omeomorfismo $\Theta \colon W \to W$ che è un diffeomorfismo da $W_c$ a $W_{c'}$. Manda ogni lato in se stesso, ed è l'identità su $C$ e fuori da $U$.
:::

::: proof
*Parte 1, il collare.* Ripetiamo la dimostrazione della parte 1 del @thm:tubn-collar. Come lì, l'inclusione di $C$ in un certo $\mathbb{R}^K$ e una retrazione danno un'applicazione liscia $r$ da un intorno di $C$ a $C$ con $r(y) = y$ su $C$. Con una partizione dell'unità, che qui esiste per lo stesso motivo che su una varietà con bordo, aggiungiamo le funzioni locali $x_1$, oppure $1$ nelle carte che non incontrano $\partial_0W$. Questo dà una funzione liscia $b_0 \geq 0$ su $W$ che è nulla esattamente su $\partial_0W$. Allo stesso modo otteniamo $b_1$ per $\partial_1W$. Vicino a un punto angolare $b_0 = x_1 g_0$ e $b_1 = x_2 g_1$ con $g_0, g_1 > 0$ lisci.

Quindi il differenziale di $G = (r, b_0, b_1)$ in un punto di $C$ è l'identità su $TC$, e manda $\partial/\partial x_1$ e $\partial/\partial x_2$ in vettori con ultime componenti $(g_0, 0)$ e $(0, g_1)$. È un isomorfismo. Prolunga $g_0$, $g_1$ e $r$ a un aperto di $\mathbb{R}^n$. Le prolungamenti di $b_0$ e $b_1$ hanno i segni di $x_1$ e $x_2$. Perciò per il teorema della funzione inversa $G$ manda in modo diffeomorfo un intorno del punto in $W$ su un aperto di $C \times [0, \infty)^2$. Il resto della dimostrazione è lo stesso: $G$ è iniettiva su un intorno di $C$, la sua immagine contiene tutti i $(y, s, t)$ con $s, t < \varepsilon(y)$, e $c(y, s, t) = G^{-1}(y, \varepsilon(y)s, \varepsilon(y)t)$.

*Parte 1, la struttura liscia.* Gli aperti $W \setminus C$ e $c(C \times [0, 1)^2)$ coprono $W$. Il primo è una varietà con bordo. Il secondo prende la struttura per cui $(\mathrm{id} \times q) \circ c^{-1}$ è un diffeomorfismo. Sull'intersezione le due strutture coincidono, perché $c$ è un diffeomorfismo e $q$ lo è fuori dall'angolo.

*Parte 2.* Come nella parte 2 del @thm:tubn-collar, osserviamo $f = c'^{-1} \circ c = (p, u, v)$ vicino a $C \times \{(0, 0)\}$ al microscopio. Qui $p(y, 0, 0) = y$, e $u = 0$ esattamente per $s = 0$, e $v = 0$ esattamente per $t = 0$. Perciò le derivate prime di $(u, v)$ in $(y, 0, 0)$ formano una matrice diagonale con elementi positivi $u_s(y)$ e $v_t(y)$. Le applicazioni
$$ f_\tau(y, s, t) = \bigl( p(y, \tau s, \tau t), \ \tfrac1\tau u(y, \tau s, \tau t), \ \tfrac1\tau v(y, \tau s, \tau t) \bigr) , \qquad f_0(y, s, t) = (y, \ u_s(y) s, \ v_t(y) t) $$ {#eq:tubn-corner-microscope}
sono lisce in tutte le variabili insieme a $\tau \in [0, 1]$. Dopo $f_0$ si arriva all'identità per combinazioni convesse dei due fattori positivi con $1$. Tutte le applicazioni così ottenute sono diffeomorfismi da un intorno di $C \times \{(0,0)\}$ in $C \times [0,1)^2$ su aperti, e mandano ognuno degli insiemi $s = 0$ e $t = 0$ in se stesso. Prendi questo intorno abbastanza piccolo che tutte le immagini stiano in $C \times [0, 1)^2$.

La velocità dei punti $c'(f_\tau(y, s, t))$ è un campo dipendente dal tempo vicino a $C$. È nullo su $C$ e tangente a tutti e due i lati. Moltiplicalo per una funzione a supporto compatto in $U$ che vale $1$ vicino a $C$. La dimostrazione del @lem:tubn-time-flow funziona per un tale campo su $W$: una curva che parte da un lato vi resta, poiché il campo si restringe a un campo sul lato. Perciò il campo ha un flusso per diffeomorfismi di $W$ come varietà con angoli. Come nel @thm:tubn-collar la sua applicazione finale $\Theta$ soddisfa $\Theta \circ c = c'$ vicino a $C \times \{(0, 0)\}$. Quindi $\Theta$ è l'identità su $C \times \{ b \geq 0 \}$ nelle nuove carte vicino a $C$. Fuori da $C$ è un diffeomorfismo per la struttura comune.
:::

La funzione $2\alpha$ è una scelta fra molte. Sia $\lambda$ un diffeomorfismo da $[0, \pi/2]$ a $[0, \pi]$ con $\lambda(0) = 0$. Dà un risultato diffeomorfo. Per vederlo, manda il punto $(\rho, \alpha)$ del quadrante in $(\rho, \mu_\rho(\alpha))$. Qui $\mu_\rho(\alpha)$ è $\lambda^{-1}(2\alpha)$ per $\rho$ piccolo, è $\alpha$ per $\rho \geq 1/2$, e fra i due valori è una combinazione convessa. Questa applicazione è un diffeomorfismo fuori dall'angolo, e vicino all'angolo trasporta una carta nuova nell'altra.

Esiste anche la via del ritorno. Sia $Y$ una varietà liscia con bordo, e sia una sottovarietà chiusa $C$ di $\partial Y$ di codimensione $1$ che divide $\partial Y$ in due lati. Un collare di $\partial Y$ e un tubo di $C$ in $\partial Y$ danno coordinate $(y, a, b)$ vicino a $C$, e $q^{-1}$ crea un angolo lungo $C$.

## Il prodotto di due dischi

::: example ex:tubn-disc-product (Il prodotto di due dischi è un disco)
Siano $k, l \geq 1$ e $W = D^k \times D^l$. Con $b_0 = 1 - |x|^2$ e $b_1 = 1 - |y|^2$ l'applicazione
$$ c(u, w, s, t) = \bigl( \sqrt{1 - s} \, u, \ \sqrt{1 - t} \, w \bigr) , \qquad u \in S^{k-1}, \ w \in S^{l-1}, \ s, t \in [0, 1) $$ {#eq:tubn-disc-corner}
è un collare dell'insieme degli angoli $S^{k-1} \times S^{l-1}$. In essa $b_0 = s$ e $b_1 = t$. Mostriamo che $W_c$ è diffeomorfo a $D^{k+l}$.

*Una funzione altezza.* Sia $b = 2b_0b_1 / \sqrt{b_0^2 + b_1^2}$, e $b = 0$ sull'insieme degli angoli. Per l'@eq:tubn-doubling questa è la seconda coordinata di $q$, quindi $b$ è liscia su $W_c$, e $db \neq 0$ sull'insieme degli angoli. Negli altri punti $b$ è una funzione liscia di $b_0$ e $b_1$ con
$$ \frac{\partial b}{\partial b_0} = \frac{2b_1^3}{(b_0^2 + b_1^2)^{3/2}} , \qquad \frac{\partial b}{\partial b_1} = \frac{2b_0^3}{(b_0^2 + b_1^2)^{3/2}} . $$ {#eq:tubn-height-derivatives}
Poiché $\sqrt{b_0^2 + b_1^2} \leq \sqrt2 \max(b_0, b_1)$, si ha $b \geq \sqrt2 \min(b_0, b_1)$. Perciò dove $b \leq 1$, una fra $b_0$ e $b_1$ è minore di $1$. Se $b_0 < 1$ e $b_1 > 0$, allora $db_0 \neq 0$ e $db \neq 0$. Se $b_1 = 0 < b_0$, allora $db_1 \neq 0$ e $db \neq 0$. Gli altri casi sono analoghi con $b_0$ e $b_1$ scambiati. Quindi $b$ non ha punti critici dove $b \leq 1$.

*Spingere dentro.* Scegli una metrica su $W_c$. Il campo $\operatorname{grad} b / |\operatorname{grad} b|^2$, moltiplicato per una funzione di taglio, ha un flusso che aumenta $b$ con velocità $1$ nella regione $b \leq 3/4$. Parte dal bordo e dà un diffeomorfismo da $\partial W_c \times [0, 3/4]$ su questa regione. Cambia l'altezza con un diffeomorfismo da $[0, 3/4]$ a $[1/2, 3/4]$ che è l'identità vicino a $3/4$. Così $W_c$ è diffeomorfa a $Y = \{ b \geq 1/2 \}$, e $Y$ sta all'interno di $W$, dove la struttura liscia è quella di $\mathbb{R}^{k+l}$.

*La regione è stellata.* Lungo un raggio dall'origine $b_0$ e $b_1$ non crescono, e una di esse ha derivata negativa. Per l'@eq:tubn-height-derivatives $b$ decresce con derivata non nulla. Nell'origine $b = \sqrt2$. Perciò ogni raggio nella direzione $e \in S^{k+l-1}$ incontra $b = 1/2$ in un solo punto $R(e)e$, e $R$ è liscia e positiva per il teorema della funzione implicita. Quindi $Y = \{ \lambda e : 0 \leq \lambda \leq R(e) \}$.

*Da una stella a una palla.* Sia $0 < \delta < \min(1, \min R)$, e sia $\chi \colon [0, \infty) \to [0, 1]$ liscia con $\chi = 1$ vicino a $0$ e $\chi = 0$ per $\lambda \geq \delta$. Sia $g(\cdot, e)$ la funzione con $g(0, e) = 0$ e derivata $\chi + a(e)(1 - \chi)$. Qui $a(e) > 0$ è il numero per cui $g(R(e), e) = 1$. L'applicazione $\lambda e \mapsto g(\lambda, e)e$ è un diffeomorfismo da $Y$ a $D^{k+l}$, ed è l'identità vicino all'origine.
:::

Per $k = l = 1$ questo è l'enunciato sul quadrato e sul disco. Ci serve il caso generale nel capitolo successivo: lì $D^k \times D^l$ è il pezzo che si incolla a una varietà.

L'ultimo passo dell'esempio è utile di per sé. Una regione compatta in $\mathbb{R}^n$ stellata, con una funzione raggio liscia e positiva $R$, è diffeomorfa a $D^n$.

::: check chk:tubn-corners
1. Di' i due lati e l'insieme degli angoli di $[0, 1] \times [0, 1]$, e di $D^2 \times [0, 1]$.
2. Calcola $q(1, 1)$ e $q(3, 4)$. Quanto è lungo l'immagine di un vettore $(s, t)$?
3. Quale curva liscia del semipiano è l'immagine con $q$ del bordo del quadrante? Perché $q^{-1}$ non è liscio lungo di essa?
4. Nella parte 2 della @prop:tubn-corners, perché la matrice delle derivate prime di $(u, v)$ è diagonale?
:::
