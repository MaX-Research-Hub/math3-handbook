---
title: Soluzioni
source: content/G17-geometric-group-theory/09-cat-zero-spaces/solutions.md
source_hash: "b2c1e8b4"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:catz-opening
1. Sia $p$ l'estremo del lato $4$. Gli altri due estremi hanno distanza $2$, e il punto medio tra loro è il vertice interno. Quindi la mediana è $4$. Il triangolo di confronto ha lati $5, 5, 2$ e la sua mediana è $\sqrt{25 - 1} = 4.899$.
2. Se $b, c$ sono gli altri due lati, allora l'@eq:catz-stewart dà $\frac{b^2 + c^2}{2} - \frac{a^2}{4} = \frac{a^2}{4}$, cioè $b^2 + c^2 = a^2$. Sono i triangoli con un angolo retto in $p$.
:::

::: answer chk:catz-definition
1. La differenza tra i due membri è $2ac$ con $a = d(p, o)$ e $c = d(y, o) \leq d(x, o)$, come nella dimostrazione della @prop:catz-examples. È $0$ esattamente quando $p = o$ oppure $y = o$, quindi se $p \in [x, y]$ oppure se $y \in [p, x]$. Se scambi $x$ e $y$, si aggiunge il caso $x \in [p, y]$. Quindi c'è uguaglianza esattamente quando i tre punti stanno su una geodetica.
2. Per l'@eq:catz-cn si ha $d(p, m)^2 \leq 1.21 - 1 = 0.21$, quindi $d(p, m) \leq 0.458$. Nel piano questo valore è raggiunto.
:::

::: answer chk:catz-centres
1. Il centro dei quattro vertici è il centro del quadrato e il raggio è metà della diagonale. Per il tripode la distanza massima è $5$, tra gli estremi delle gambe $2$ e $3$. Il loro punto medio sta sulla gamba $3$ a distanza $0.5$ dal vertice interno. L'estremo della gamba $1$ dista $1.5$ da questo punto. Quindi questo punto è il centro e il raggio è $2.5$.
2. Il cammino da $x$ a un punto qualsiasi di $C$ incontra $C$ per la prima volta sempre nello stesso punto, ed è $\pi(x)$. Per $y \in C$ si ha $d(x, y) = d(x, \pi(x)) + d(\pi(x), y)$. Il quadrato di questa somma è uguale alla somma dei quadrati solo per $y = \pi(x)$, poiché $x \neq \pi(x)$.
:::

::: answer chk:catz-link
1. Tre triangoli si incontrano in un vertice, quindi il link è un laccio di lunghezza $3 \cdot \frac\pi3 = \pi$. Per gli altri triangoli le quattro somme degli angoli valgono in tutto $4\pi$ e ci sono quattro vertici. Quindi il link di almeno un vertice ha lunghezza al più $\pi$, che è minore di $2\pi$.
2. La parola $taTAA$ ha gli angoli $t^+a^-$, $a^+t^+$, $t^-a^+$, $a^-a^+$ e $a^-t^-$. Il laccio $a^-, a^+, t^+, a^-$ ha tre lati. Ogni angolo di un pentagono regolare è $\frac{3\pi}{5}$, quindi la lunghezza è $\frac{9\pi}{5} < 2\pi$.
:::

::: answer chk:catz-isometries
1. La rotazione ha $\ell(g) = 0$ e $\operatorname{Min}(g) = \{ 0 \}$. Il moto elicoidale sposta un punto a distanza $\rho$ dall'asse $z$ di $\sqrt{2\rho^2 + 1}$. Quindi $\ell(g) = 1$ e $\operatorname{Min}(g)$ è l'asse $z$.
2. No. Vale $d((z, t), g(z, t))^2 = d(z, z + 1)^2 + 1$. L'estremo inferiore è $1$, per la parte 3 dell'@ex:catz-isometries. Nessun punto ha questo valore, poiché $z \mapsto z + 1$ non ha punti fissi.
:::

::: answer chk:catz-strips
1. Sia $c'$ parallela a $c$. Le geodetiche in $T \times \mathbb{R}$ sono uniche, quindi tutte e due le coordinate di una retta hanno velocità costante (@prop:catz-examples, @prop:catz-geodesics). Quindi la seconda coordinata di $c'(t)$ è una funzione affine di $t$. È limitata, quindi è costante. La prima coordinata è allora una retta in $T$ che resta vicina a $c$. Due rette parallele in un albero hanno la stessa immagine. Quindi le rette parallele sono gli insiemi $c \times \{ s \}$ con $s \in \mathbb{R}$, e $X_c$ è il piano $c \times \mathbb{R}$.
2. Per $g = h$ l'insieme $\operatorname{Min}(h)$ è una retta. Quindi $Y$ è un punto, $h' = \mathrm{id}$ e $\tau(h) = 1$. Il quadrato $h^2$ è la traslazione di $2$, quindi $\operatorname{Min}(h^2)$ è tutto il piano e $Y = \mathbb{R}$. Qui $h'(y) = -y$ e $\tau(h) = 1$.
:::

::: answer chk:catz-torus
1. Il nucleo di $\tau$ è finito. Poiché $A$ non ha torsione, è banale.
2. Il gruppo agisce geometricamente su $\mathbb{H}^2$. Per il @cor:catz-flat-planes un sottogruppo $\mathbb{Z}^2$ darebbe un sottoinsieme di $\mathbb{H}^2$ isometrico a $E^2$. Ma $\mathbb{H}^2$ non contiene strisce piatte di larghezza positiva. Un altro motivo è il @cor:hypg-no-plane.
3. Per il teorema $E^m$ contiene un sottoinsieme isometrico a $E^n$, quindi $n \leq m$.
:::

::: answer chk:catz-groups
1. Il primo è possibile. Nel gruppo diedrale infinito, che agisce su $\mathbb{R}$, la traslazione $t \mapsto t + 1$ è coniugata alla sua inversa con $t \mapsto -t$. Il secondo non è possibile. Da $\ell(g) = \ell(g^3) = 3\ell(g)$ seguirebbe $\ell(g) = 0$, ma $\ell(g) > 0$ per la @prop:catz-geometric.
2. Contiene $\langle a, t \rangle \cong \mathbb{Z}^2$, e un gruppo iperbolico non ha un sottogruppo così (@cor:hypg-no-plane).
:::

::: answer chk:catz-computing
1. Ogni angolo, dei tre, unisce la fine di $a$ al suo inizio. Quindi il grafo ha due vertici e tre lati di lunghezza $\frac\pi3$ tra loro. Il laccio più breve ha due lati e lunghezza $\frac{2\pi}{3}$.
2. Il punto più lontano da $0$ è $1$, quindi $x_2 = \frac12$. Ora i due punti sono alla stessa distanza. Se prendiamo $0$, allora $x_3 = \frac12 - \frac13 \cdot \frac12 = \frac13$. Il punto più lontano da questo è $1$, e $x_4 = \frac13 + \frac14 \cdot \frac23 = \frac12$. Se prendiamo $1$, allora $x_3 = \frac23$ e di nuovo $x_4 = \frac12$.
:::

## Esercizi

::: solution exr:catz-tripod
Gli estremi hanno tra loro le distanze $3$, $4$ e $5$. Sia $o$ il vertice interno.

- Dall'estremo della gamba $1$: il punto medio del lato $5$ sta sulla gamba $3$ a distanza $0.5$ da $o$. La mediana è $1.5$. Nel piano è $\sqrt{\frac{9 + 16}{2} - \frac{25}{4}} = 2.5$.
- Dall'estremo della gamba $2$: il punto medio del lato $4$ sta sulla gamba $3$ a distanza $1$ da $o$. La mediana è $3$. Nel piano è $\sqrt{\frac{9 + 25}{2} - \frac{16}{4}} = \sqrt{13} = 3.606$.
- Dall'estremo della gamba $3$: il punto medio del lato $3$ sta sulla gamba $2$ a distanza $0.5$ da $o$. La mediana è $3.5$. Nel piano è $\sqrt{\frac{16 + 25}{2} - \frac94} = \sqrt{18.25} = 4.272$.

Ogni mediana del tripode è più corta.
:::

::: solution exr:catz-circle
Siano $x$ e $y$ due punti opposti, e siano $m$ e $p$ i punti medi dei due archi che li collegano. Tutti e due gli archi sono geodetiche di lunghezza $\frac L2$, e $m$ è il punto medio di uno di essi. Vale $d(p, x) = d(p, y) = \frac L4$. Quindi il secondo membro dell'@eq:catz-cn è $\frac{L^2}{16} - \frac14 \cdot \frac{L^2}{4} = 0$, mentre $d(p, m) = \frac L2$.
:::

::: solution exr:catz-max-norm
Un punto medio $(u, s)$ di $(0, 0)$ e $(2, 0)$ soddisfa $\max(|u|, |s|) \leq 1$ e $\max(|2 - u|, |s|) \leq 1$. Quindi $u = 1$ e $|s| \leq 1$, e tutti questi punti sono punti medi. I due segmenti da $(0, 0)$ a $(1, s)$ e da lì a $(2, 0)$ formano una geodetica per ogni $s$ con $|s| \leq 1$. Quindi le geodetiche tra i due punti non sono uniche e lo spazio non è CAT(0) per la @prop:catz-geodesics.
:::

::: solution exr:catz-tree-lengths
L'elemento $a$ sposta i vertici $a^n$ lungo una retta, ognuno verso quello successivo. Quindi $\ell(a) = 1$ per la @prop:catz-axis, e questa retta è l'asse.

L'elemento $ab$ ha asse passante per i vertici $\dots, b^{-1}, 1, a, ab, aba, abab, \dots$. Porta $1$ in $ab$, quindi $\ell(ab) = 2$.

L'elemento $aba^{-1}$ è coniugato a $b$. Per l'@eq:catz-conjugate si ha $\ell(aba^{-1}) = \ell(b) = 1$, e l'asse è l'immagine con $a$ dell'asse di $b$. Passa per i vertici $ab^n$ con $n \in \mathbb{Z}$.
:::

::: solution exr:catz-convex-subset
Sia $C \subseteq X$ convesso. Per $x, y \in C$ la geodetica $[x, y]$ di $X$ sta in $C$. Quindi $C$ è uno spazio geodetico e i suoi triangoli sono triangoli di $X$ con le stesse distanze e gli stessi triangoli di confronto. Quindi sono sottili.

Il piano privato di un disco aperto di raggio $r$ non è uno spazio CAT(0). Siano $x$ e $y$ due punti opposti della circonferenza di bordo. Ogni cammino da $x$ a $y$ esterno al disco ha lunghezza almeno $\pi r$, poiché l'applicazione di proiezione sul disco chiuso non allunga i cammini. Le due semicirconferenze hanno questa lunghezza. Quindi esistono due geodetiche da $x$ a $y$.
:::

::: solution exr:catz-limit
Sia $a_n = d(x, g^nx)$. Allora $a_{n+k} \leq a_n + a_k$, poiché $d(g^nx, g^{n+k}x) = a_k$. Fissa $k \geq 1$ e scrivi $n = qk + r$ con $0 \leq r < k$. Allora $a_n \leq qa_k + a_r$. Dividi per $n$ e fai tendere $n$ all'infinito. Vedi che nessun punto limite dei numeri $\frac{a_n}{n}$ è maggiore di $\frac{a_k}{k}$. Questo vale per ogni $k$, quindi il limite $L = \inf_k \frac{a_k}{k}$ esiste.

*$L \leq \ell(g)$.* Per $y \in X$ i numeri $d(y, g^ny)$ e $a_n$ differiscono al più di $2d(x, y)$. Quindi $y$ dà lo stesso limite $L$, e $L \leq d(y, gy)$. Prendi l'estremo inferiore rispetto a $y$.

*$\ell(g) \leq L$.* Sia $m$ il punto medio di $[x, gx]$. Allora $gm$ è il punto medio di $[gx, g^2x]$. Le due geodetiche hanno in comune l'estremo $gx$, quindi l'@eq:catz-convex dà $d(m, gm) \leq \frac12 d(x, g^2x)$. Quindi $\ell(g) \leq \frac12 d(x, g^2x)$ per ogni $x$, e quindi $\ell(g) \leq \frac12 \ell(g^2)$. Per induzione
$$ \ell(g) \leq 2^{-k}\ell(g^{2^k}) \leq 2^{-k}d(x, g^{2^k}x) . $$
Il secondo membro tende a $L$ per $k \to \infty$.
:::

::: solution exr:catz-convex-distance
Sia $w$ il punto che si trova alla frazione $t$ della diagonale $[x, y']$. Le geodetiche $[x, y]$ e $[x, y']$ partono dallo stesso punto, quindi $d(z, w) \leq t\,d(y, y')$ per la prima parte della dimostrazione della @prop:catz-geodesics. Le geodetiche $[x, y']$ e $[x', y']$ arrivano nello stesso punto. Se le percorri al contrario, ottieni $d(w, z') \leq (1 - t)\,d(x, x')$. La somma delle due disuguaglianze dà l'@eq:catz-convex.

Ora siano $x, y \in X$, sia $z$ il punto alla frazione $t$ di $[x, y]$ e sia $\epsilon > 0$. Indichiamo con $d(\cdot, C)$ la distanza da $C$. Scegli $x', y' \in C$ tali che $d(x, x') \leq d(x, C) + \epsilon$ e $d(y, y') \leq d(y, C) + \epsilon$. Il punto $z'$ alla frazione $t$ di $[x', y']$ appartiene a $C$. Quindi
$$ d(z, C) \leq d(z, z') \leq (1 - t)\,d(x, C) + t\,d(y, C) + \epsilon . $$
Questo vale per ogni $\epsilon > 0$.
:::

::: solution exr:catz-genus-two
La prima parola dà $p = aba^{-1}$ e la terza $q = cdc^{-1}$. Incolla i tre quadrati lungo $p$ e $q$. Il risultato è un ottagono con la parola
$$ aba^{-1}b^{-1}cdc^{-1}d^{-1} . $$
Per la @prop:svk-surfaces questa è la superficie di genere $2$, e tutti gli angoli dell'ottagono diventano un unico punto. Anche gli estremi di $p$ e $q$ sono angoli dell'ottagono, quindi la superficie ha un solo vertice. I tre quadrati hanno $12$ angoli in quel punto. Quindi il link è un solo laccio di lunghezza $12 \cdot \frac\pi2 = 6\pi$.

Supponi che una superficie chiusa di genere $g$ abbia $F$ quadrati, $V$ vertici ed $E = 2F$ lati. Allora $V - E + F = V - F = 2 - 2g$. Se in ogni vertice si incontrano almeno cinque quadrati, allora $4F \geq 5V$. Quindi $4(V + 2g - 2) \geq 5V$, cioè $V \leq 8(g - 1)$. Per il genere $2$ ci sono al più $8$ vertici.

Il numero è raggiunto. Per il genere $2$ incolla dieci quadrati lungo le parole $abcd$, $AeCf$, $ghij$, $kHIl$, $mnop$, $FLqr$, $RMNs$, $OtGD$, $PEJT$ e $KBSQ$, dove una lettera maiuscola è l'inversa di quella minuscola. Ci sono $8$ vertici con cinque quadrati ognuno. Un rivestimento connesso con $g - 1$ fogli è una superficie di genere $g$ con $8(g - 1)$ vertici.
:::

::: solution exr:catz-two-trees
L'azione di $F$ su $T$ è geometrica. Per un compatto $K$ con $FK = T$, l'insieme $K \times K$ è compatto e le sue immagini coprono $T \times T$. Una palla di $T \times T$ è contenuta in un prodotto $B \times B'$ di palle. Se $(u, v)$ manda $B \times B'$ in un insieme che lo incontra, allora $uB \cap B \neq \emptyset$ e $vB' \cap B' \neq \emptyset$. Questo vale solo per un numero finito di coppie $(u, v)$.

Un sottogruppo così esiste esattamente quando $c$ e $c'$ sono assi di elementi $w, w' \in F$.

- Se lo sono, allora $\langle w \rangle \times \langle w' \rangle \cong \mathbb{Z}^2$ agisce su $c \times c'$ con traslazioni nelle due direzioni. Il quoziente è un toro.
- Ora $A$ agisca su $c \times c'$ con quoziente compatto, e sia $U$ la proiezione di $A$ sul primo fattore. Ogni $u \in U$ manda $c$ in sé e $U$ ha quoziente compatto su $c$. Quindi $U$ contiene qualche $u \neq 1$. Poiché $F$ agisce liberamente su $T$, $u$ non ha punti fissi su $c$. Quindi non è una riflessione di $c$ ma una traslazione, e $c$ è l'asse di $u$. Lo stesso vale per $c'$.

Il gruppo $F$ è numerabile, quindi solo un numero numerabile di rette sono assi. Ma le rette per il vertice $1$ sono un'infinità non numerabile. Quindi la maggior parte dei piani $c \times c'$ non corrisponde a nessun sottogruppo $\mathbb{Z}^2$.
:::

::: solution exr:catz-central
$G$ agisca geometricamente sullo spazio CAT(0) $X$. Per la @prop:catz-geometric $z$ è iperbolico. Tutti gli elementi $g \in G$ commutano con $z$. Per il @cor:catz-min $\operatorname{Min}(z) = Y \times \mathbb{R}$ e $g(y, t) = (g'(y), t + \tau(g))$ per ogni $g \in G$. Quindi $\tau \colon G \to \mathbb{R}$ è un omomorfismo con $\tau(z) = \ell(z) > 0$.

Il gruppo $G$ è finitamente generato, quindi $\tau(G)$ è un sottogruppo finitamente generato di $\mathbb{R}$. Non ha torsione, quindi è isomorfo a $\mathbb{Z}^m$ (@thm:fab-structure). Una delle $m$ coordinate di $\tau(z)$ non è $0$. Questa coordinata è un omomorfismo $\varphi \colon G \to \mathbb{Z}$ con $k = \varphi(z) \neq 0$.

Sia $N$ il nucleo di $\varphi$ e $H = \varphi^{-1}(k\mathbb{Z})$. L'indice di $H$ in $G$ è al più $|k|$. Se $h \in H$ con $\varphi(h) = jk$, allora $hz^{-j} \in N$. Inoltre $N \cap \langle z \rangle = 1$ e $z$ commuta con $N$. Quindi $H = N \times \langle z \rangle$.

Nel gruppo di Heisenberg $z = [x, y]$ è centrale di ordine infinito. Ogni omomorfismo in $\mathbb{Z}$ manda un commutatore in $0$. Quindi questo gruppo non è un gruppo CAT(0).
:::

::: solution exr:catz-braids
*La presentazione.* In $B_3$ siano $x = \sigma_1\sigma_2\sigma_1$ e $y = \sigma_1\sigma_2$. Allora
$$ y^3 = \sigma_1\sigma_2\sigma_1(\sigma_2\sigma_1\sigma_2) = \sigma_1\sigma_2\sigma_1(\sigma_1\sigma_2\sigma_1) = x^2 . $$
Viceversa, nel gruppo $\langle x, y \mid x^2 = y^3 \rangle$ poni $\sigma_1 = y^{-1}x$ e $\sigma_2 = x^{-1}y^2$. Allora $\sigma_1\sigma_2 = y$ e $\sigma_1\sigma_2\sigma_1 = x$, e inoltre $\sigma_2\sigma_1\sigma_2 = x^{-1}y^2 \cdot y = x^{-1}x^2 = x$. Quindi le due applicazioni sono omomorfismi e sono inverse l'una dell'altra.

*Il complesso.* Prendi sei quadrati unitari in fila e incolla il primo all'ultimo per ottenere una striscia di lunghezza $6$ e larghezza $1$. Incolla il suo lato inferiore due volte attorno a una circonferenza con $3$ lati, e il suo lato superiore tre volte attorno a una circonferenza con $2$ lati. Chiama il risultato $K$. Per il @thm:svk-van-kampen, applicato agli intorni delle due circonferenze, $\pi_1(K) = \langle x, y \mid x^2 = y^3 \rangle = B_3$.

In un vertice della circonferenza inferiore si incontrano due lati orizzontali e due verticali, e nel link ogni lato orizzontale è unito a ognuno di quelli verticali. In un vertice della circonferenza superiore ci sono due lati orizzontali e tre verticali, uniti nello stesso modo. Tutti i lati dei link hanno lunghezza $\frac\pi2$, e ogni laccio iniettivo ne contiene almeno quattro. Quindi $K$ soddisfa la condizione sul link. Per il @cor:catz-complexes $B_3$ agisce geometricamente sullo spazio CAT(0) $\widetilde K$.

*Il prodotto.* L'elemento $z = x^2 = y^3$ commuta con $x$ e con $y$, quindi è centrale. Ogni punto di $K$ sta su un cammino chiuso orizzontale di lunghezza $6$, che percorre la striscia una volta, oppure due volte attorno alla circonferenza inferiore, oppure tre volte attorno a quella superiore. Tutti questi cammini sono omotopi tra loro. Quindi $z$ sposta ogni punto di $\widetilde K$ lungo un cammino orizzontale di lunghezza $6$, e $d(p, zp) \leq 6$ per ogni $p$. La retta orizzontale in mezzo a una striscia è una geodetica locale, quindi è una geodetica per la @prop:catz-geodesics. Per la @prop:catz-axis si ha $\ell(z) = 6$. Quindi $\operatorname{Min}(z) = \widetilde K$ e il @cor:catz-min dà $\widetilde K = Y \times \mathbb{R}$, dove le rette $\{ y \} \times \mathbb{R}$ sono le rette orizzontali.

Ogni striscia di $\widetilde K$ dà un lato di lunghezza $1$ in $Y$, e ogni retta su una circonferenza dà un vertice. Quindi $Y$ è un grafo. È uno spazio CAT(0), quindi è contraibile, e un grafo contraibile è un albero.
:::

::: solution exr:catz-solvable
$G$ agisca geometricamente sullo spazio CAT(0) $X$, e sia $K$ un insieme compatto con $GK = X$. Chiamiamo *virtualmente abeliano* un gruppo che ha un sottogruppo abeliano di indice finito. Un gruppo finitamente generato di questo tipo ha un sottogruppo $\mathbb{Z}^n$ di indice finito, per il @thm:wmet-finite-index e il @thm:fab-structure. Il numero $n$ è il suo *rango*. Seguiamo [@bridsonhaefliger1999, Sezione II.7].

*1. Il rango è limitato.* Sia $\mathbb{Z}^n \subseteq G$. Per il @cor:catz-flat-planes $X$ contiene un insieme isometrico a $E^n$, e possiamo spostarlo in modo che la sua origine stia in $K$. I $2n$ punti $\pm e_i$ distano tra loro almeno $\sqrt2$ e stanno in una palla che non dipende da $n$. Questa palla è compatta, quindi $n$ è limitato.

*2. Successioni crescenti.* Siano $H_1 \subseteq H_2 \subseteq \dots$ sottogruppi virtualmente abeliani finitamente generati di $G$. I ranghi crescono e sono limitati, quindi possiamo supporre che siano tutti uguali a $n$. Sia $A \cong \mathbb{Z}^n$ di indice finito in $H_1$. Se $A_i \cong \mathbb{Z}^n$ ha indice finito in $H_i$, allora $A \cap A_i$ ha indice finito in $A$. Quindi ha rango $n$ e indice finito in $A_i$. Quindi $A$ ha indice finito in ogni $H_i$. Dimostriamo che questi indici sono limitati. Allora la successione si ferma.

Fissa $i$. Il sottogruppo $A$ ha solo un numero finito di coniugati in $H_i$. La loro intersezione $N$ è normale in $H_i$ e ha indice finito. Per il @thm:catz-flat-torus l'intersezione $M$ degli insiemi $\operatorname{Min}(a)$ per $a \in N$ è $Y \times E^n$, e $N$ agisce su $E^n$ come un reticolo. (Per $n = 0$ sia $M = Y = X$.) Per l'@eq:catz-conjugate ogni $h \in H_i$ manda $M$ in se stesso. L'insieme $\{ y \} \times E^n$ è il più piccolo insieme convesso che contiene una data orbita di $N$ al suo interno, e $h$ manda orbite di $N$ in orbite di $N$. Quindi $h$ manda gli insiemi $\{ y \} \times E^n$ gli uni negli altri, e $H_i$ agisce per isometrie sullo spazio $Y$ di questi insiemi. Il sottogruppo $N$ fissa ogni punto di $Y$, quindi il gruppo finito $H_i/N$ agisce. Per il @thm:catz-fixed-point fissa qualche $y$. Quindi $H_i$ conserva lo spazio piatto $\Phi = \{ y \} \times E^n$.

Ogni $a \in A$ commuta con il reticolo $N$ delle traslazioni di $\Phi$. Quindi la parte lineare di $a$ su $\Phi$ fissa una base, e $a$ è una traslazione, di un vettore di lunghezza $\ell(a)$ (@prop:catz-axis). Sia $a_1, \dots, a_n$ una base di $A$ e $D = \ell(a_1) + \dots + \ell(a_n)$. Sia $p \in \Phi$. Ogni punto di $\Phi$ dista al più $D$ dall'orbita $Ap$. Quindi per ogni $h \in H_i$ esiste $a \in A$ con $d(p, a^{-1}hp) \leq D$. Quindi ogni classe laterale $Ah$ contiene un elemento che sposta $p$ di al più $D$. Il numero $D$ non dipende da $i$. Per $p \in K$ il numero di $g \in G$ con $d(p, gp) \leq D$ è al più una costante $C$, poiché l'azione è geometrica. Ogni $p \in X$ ha la forma $gq$ con $q \in K$, quindi per $p$ va bene la stessa $C$. Quindi l'indice di $A$ in $H_i$ è al più $C$.

*3. Una conseguenza.* Sia $S \subseteq G$ un sottogruppo tale che tutti i suoi sottogruppi finitamente generati siano virtualmente abeliani. Il gruppo $G$ è numerabile, quindi $S$ è l'unione di una successione crescente di sottogruppi finitamente generati. La successione si ferma, quindi $S$ stesso è finitamente generato e virtualmente abeliano. In particolare tutti i sottogruppi virtualmente abeliani di $G$ sono finitamente generati, e il passo 2 vale per essi.

*4. Gruppi risolubili.* Usiamo l'induzione sulla lunghezza derivata di $S$. Per il gruppo banale non c'è niente da dimostrare. Per la parte 3 possiamo supporre che $S$ sia finitamente generato. Per induzione il sottogruppo dei commutatori $S'$ è finitamente generato e virtualmente abeliano. Sia $\mathbb{Z}^n$ di indice $k$ in $S'$ e sia $A$ l'intersezione di tutti i sottogruppi di indice $k$ in $S'$. Sono in numero finito (@lem:wmet-finitely-many). Quindi $A \cong \mathbb{Z}^n$ ha indice finito in $S'$ e ogni automorfismo di $S'$ manda $A$ in se stesso. Quindi $A$ è normale in $S$.

Per $s \in S$ e $a \in A$ si ha $\ell(sas^{-1}) = \ell(a) = |\tau(a)|$ con il reticolo $\tau(A)$ del @thm:catz-flat-torus. Solo un numero finito di elementi di $A$ ha una data lunghezza di traslazione. Quindi la coniugazione manda una base di $A$ solo in un numero finito di altre, e il centralizzatore $S_0$ di $A$ in $S$ ha indice finito. Come nel passo 2, $S_0$ manda $Y \times E^n$ in sé e permuta gli insiemi $\{ y \} \times E^n$. Il punto più vicino a $(y, w)$ in $\{ y' \} \times E^n$ è $(y', w)$. Quindi ogni $s \in S_0$ agisce su $E^n$ nello stesso modo per ogni $y$, e questa applicazione è una traslazione, poiché commuta con un reticolo. Ottieni un omomorfismo $S_0 \to \mathbb{R}^n$ che è iniettivo su $A$. Il sottogruppo dei commutatori $S_0'$ sta nel suo nucleo, quindi $S_0' \cap A = 1$. Ma $S_0' \subseteq S'$, e $A$ ha indice finito in $S'$. Quindi $S_0'$ è finito.

Per $x, s \in S_0$ si ha $sxs^{-1} \in S_0'x$. Quindi $x$ ha solo un numero finito di coniugati in $S_0$ e il suo centralizzatore ha indice finito. Il gruppo $S_0$ è finitamente generato (@thm:wmet-finite-index) e il suo centro è l'intersezione dei centralizzatori di un numero finito di generatori. Quindi il centro è un sottogruppo abeliano di indice finito in $S_0$ e in $S$.
:::

::: solution exr:catz-random-centre
Il file `centre.go` in `examples/G17/catzero` contiene tutti e due gli spazi, e il test `TestCentre` calcola questi numeri.

| Spazio | Raggio circoscritto | Metà della distanza massima |
|---|---|---|
| albero casuale | $15$ | $15$ |
| $\mathbb{H}^2$ | $2.998$ | $2.996$ |

Nell'albero i due numeri sono uguali, come mostrato nella Sezione 9.9. In $\mathbb{H}^2$ il punto $x$ viene dall'@alg:catz-centre con $10{,}000$ passi per i punti vicini al bordo, e $R(x) = 2.9981$. Il raggio è almeno la metà della distanza massima, che è $2.9963$. Quindi il raggio circoscritto è compreso tra questi due numeri. Con $10^6$ passi $R(x) = 2.9979$.
:::

::: solution exr:catz-lean-cn
La legge del parallelogramma per i vettori $p - x$ e $p - y$ dà l'enunciato: la loro somma è $2(p - m)$ e la loro differenza è $-(x - y)$.

```lean
example {E : Type*} [NormedAddCommGroup E] [InnerProductSpace ℝ E] (p x y : E) :
    ‖p - midpoint ℝ x y‖ ^ 2 = ‖p - x‖ ^ 2 / 2 + ‖p - y‖ ^ 2 / 2 - ‖x - y‖ ^ 2 / 4 := by
  have h := parallelogram_law_with_norm ℝ (p - x) (p - y)
  have h1 : (p - x) + (p - y) = (2 : ℝ) • (p - midpoint ℝ x y) := by
    rw [midpoint_eq_smul_add, smul_sub, smul_smul]
    norm_num [two_smul]
    abel
  have h2 : (p - x) - (p - y) = -(x - y) := by abel
  rw [h1, h2, norm_smul, norm_neg, Real.norm_ofNat] at h
  linarith
```
:::
