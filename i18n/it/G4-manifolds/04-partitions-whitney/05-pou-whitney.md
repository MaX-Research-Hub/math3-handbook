---
title: Il teorema di embedding di Whitney
source: content/G4-manifolds/04-partitions-whitney/05-pou-whitney.md
source_hash: "15cdab96"
translator: agent
reviewed_by: ""
---

Il Capitolo 1 ha definito una varietà con le sue carte, senza uno spazio ambiente, e si è chiesto se in fondo ogni varietà sia un sottoinsieme di qualche $\mathbb{R}^N$. G1 ha risposto alla domanda per le varietà topologiche e le applicazioni continue (@thm:ury-manifold-embedding). Questa sezione dà la risposta liscia per le varietà compatte, con una stima per $N$: ogni varietà compatta di dimensione $n$ è diffeomorfa a una sottovarietà di $\mathbb{R}^{2n+1}$.

## Un embedding in uno spazio euclideo

Ricorda dal Capitolo 3 che un embedding liscio è un'immersione iniettiva che è un omeomorfismo sulla sua immagine (@def:sie-smooth-embedding), e che la sua immagine è una sottovarietà regolare.

::: proposition prop:pou-compact-embedding (Embedding delle varietà compatte)
Sia $M$ una varietà liscia compatta di dimensione $n$. Allora esiste un embedding liscio $F \colon M \to \mathbb{R}^N$ per qualche $N$.
:::

::: proof
Ogni punto $p$ ha una carta $(U, \varphi)$ e un intorno aperto $V$ con $\bar{V} \subseteq U$, per esempio la controimmagine di una palla piccola. Per compattezza un numero finito di queste coppie $(U_i, \varphi_i)$, $V_i$, $i = 1, \dots, k$, copre $M$ con le $V_i$. Per la @prop:pou-cutoff esistono funzioni a gobba $\rho_i$ per $\bar{V}_i$ con supporto in $U_i$. Sia
$$ F = \big( \rho_1 \varphi_1, \ \dots, \ \rho_k \varphi_k, \ \rho_1, \ \dots, \ \rho_k \big) \colon M \to \mathbb{R}^{kn + k} , $$ {#eq:pou-compact-embedding}
dove $\rho_i \varphi_i$ è posta uguale a $0$ fuori da $U_i$. Ogni componente è liscia, per la regola di incollamento dei supporti.

$F$ è iniettiva. Sia $F(p) = F(q)$ e prendi $i$ con $p \in V_i$. Allora $\rho_i(q) = \rho_i(p) = 1$, quindi $q \in U_i$, e $\varphi_i(q) = \rho_i \varphi_i(q) = \rho_i \varphi_i(p) = \varphi_i(p)$. Poiché $\varphi_i$ è iniettiva, $q = p$.

$F$ è un'immersione. Sia $p \in V_i$. Intorno a $p$ la funzione $\rho_i$ vale $1$, quindi le componenti $\rho_i \varphi_i$ di $F$ coincidono con $\varphi_i$ intorno a $p$. Il differenziale $d(\varphi_i)_p$ è un isomorfismo, quindi $dF_p$ è iniettiva.

Infine, $M$ è compatta e $\mathbb{R}^N$ è di Hausdorff, quindi l'iniezione continua $F$ è un omeomorfismo sulla sua immagine per il @thm:tcpt-homeomorphism. Quindi $F$ è un embedding liscio.
:::

::: lean prop:pou-compact-embedding
:::

Questa è la dimostrazione del @thm:ury-manifold-embedding in G1, con funzioni a gobba lisce. Il valore $N = k(n + 1)$ dipende dal numero delle carte. Per $S^2$ con le sue due carte stereografiche dà $N = 6$, mentre $S^2$ sta in $\mathbb{R}^3$.

## Proiezioni che conservano un embedding

Sia $M \subseteq \mathbb{R}^N$ una varietà compatta di dimensione $n$, sottovarietà regolare. Per un versore $\mathbf{a} \in S^{N-1}$, sia $\pi_{\mathbf{a}}(\mathbf{x}) = \mathbf{x} - (\mathbf{x} \cdot \mathbf{a}) \mathbf{a}$ la proiezione ortogonale sull'iperpiano $\mathbf{a}^\perp \cong \mathbb{R}^{N-1}$. Quando la restrizione di $\pi_{\mathbf{a}}$ a $M$ è ancora un embedding?

1. È iniettiva quando $\pi_{\mathbf{a}}(\mathbf{x}) \ne \pi_{\mathbf{a}}(\mathbf{y})$ per $\mathbf{x} \ne \mathbf{y}$ in $M$, cioè quando $\mathbf{a}$ non è parallelo a nessuna secante $\mathbf{x} - \mathbf{y}$.
2. È un'immersione quando il suo differenziale in ogni $\mathbf{x}$, cioè la proiezione $\pi_{\mathbf{a}}$ sullo spazio tangente $T_{\mathbf{x}}M \subseteq \mathbb{R}^N$, è iniettiva. Il nucleo di $\pi_{\mathbf{a}}$ è la retta generata da $\mathbf{a}$, quindi questo vale quando $\mathbf{a} \notin T_{\mathbf{x}}M$ per ogni $\mathbf{x}$.

Ogni condizione esclude un insieme di direzioni, e un conto di dimensioni mostra che gli insiemi esclusi sono piccoli quando $N$ è grande. Le direzioni secanti sono i valori dell'applicazione
$$ \sigma \colon (M \times M \setminus \Delta) \times \mathbb{R} \to \mathbb{R}^N , \qquad \sigma(\mathbf{x}, \mathbf{y}, t) = t (\mathbf{x} - \mathbf{y}) , $$
dove $\Delta$ è la diagonale. Il suo dominio è una varietà di dimensione $2n + 1$, un sottoinsieme aperto del prodotto (@prop:smf-product, @prop:smf-open-subset). Le direzioni tangenti sono i valori dell'applicazione
$$ \tau \colon TM \to \mathbb{R}^N , \qquad \tau(\mathbf{x}, v) = d\iota_{\mathbf{x}}(v) , $$
dove $\iota$ è l'inclusione. Il suo dominio è il fibrato tangente, di dimensione $2n$ (@thm:tgt-tangent-bundle), e $\tau$ è liscia nelle carte naturali. Un vettore $\mathbf{a}$ è parallelo a una secante esattamente quando $\mathbf{a}$ è un valore di $\sigma$, e $\mathbf{a}$ appartiene a uno spazio tangente esattamente quando $\mathbf{a}$ è un valore di $\tau$.

::: theorem thm:pou-whitney (Teorema di embedding di Whitney, forma compatta) {lean="none: Mathlib has an embedding of each compact manifold in some Euclidean space, but not in dimension 2n plus 1"}
Sia $M$ una varietà liscia compatta di dimensione $n$. Allora esiste un embedding liscio di $M$ in $\mathbb{R}^{2n+1}$ e un'immersione liscia di $M$ in $\mathbb{R}^{2n}$.
:::

::: proof
Per la @prop:pou-compact-embedding possiamo supporre che $M$ sia una sottovarietà regolare di $\mathbb{R}^N$. Supponi che $N > 2n + 1$. Allora $2n + 1 < N$, quindi le immagini di $\sigma$ e $\tau$ hanno misura nulla in $\mathbb{R}^N$, per la @prop:pou-mini-sard. La loro unione ha misura nulla anch'essa, quindi non è tutto $\mathbb{R}^N \setminus \{ \mathbf{0} \}$. Scegli un vettore fuori da tutte e due le immagini e diverso da $\mathbf{0}$, e sia $\mathbf{a}$ il suo multiplo di lunghezza $1$. Poiché tutte e due le immagini sono chiuse rispetto alla dilatazione, $\mathbf{a}$ non è un valore di $\sigma$ né di $\tau$. Quindi la restrizione di $\pi_{\mathbf{a}}$ a $M$ è un'immersione iniettiva in $\mathbf{a}^\perp \cong \mathbb{R}^{N-1}$. Per il @thm:tcpt-homeomorphism è un omeomorfismo sulla sua immagine, poiché $M$ è compatta. Quindi è un embedding di $M$ in $\mathbb{R}^{N-1}$. Ripeti fino a $N = 2n + 1$.

Per l'immersione, parti da $M \subseteq \mathbb{R}^{2n+1}$. L'applicazione $\tau$ ha un dominio di dimensione $2n < 2n + 1$, quindi la sua immagine ha misura nulla. Un versore $\mathbf{a}$ fuori da essa dà un'immersione $\pi_{\mathbf{a}}$ di $M$ in $\mathbb{R}^{2n}$.
:::

Questo è il **teorema di embedding di Whitney** per le varietà compatte. La risposta alla domanda del Capitolo 1 è sì: una varietà compatta definita con carte è diffeomorfa a una sottovarietà di $\mathbb{R}^{2n+1}$, e la definizione astratta non produce nuove varietà compatte. La definizione astratta serve lo stesso: $\mathbb{R}P^2$ e $SO(3)$ non hanno un posto naturale in uno spazio euclideo, e quella definizione ci permette di lavorarci senza doverlo scegliere.

Per una curva, $n = 1$, il teorema dà un embedding in $\mathbb{R}^3$ e un'immersione in $\mathbb{R}^2$. Le direzioni secanti di una curva in $\mathbb{R}^3$ possono riempire un insieme aperto della sfera delle direzioni, poiché $\sigma$ ha un dominio di dimensione $3$. Quindi una proiezione sul piano di solito ha degli incroci. Le direzioni tangenti formano la curva $\pm \gamma'(t)/\lVert \gamma'(t) \rVert$ su $S^2$, un insieme di misura nulla, e la proiezione lungo qualsiasi altra direzione è un'immersione. La @fig:pou-whitney-projection lo mostra per un nodo trifoglio.

::: figure fig:pou-whitney-projection {fig=g4-pou-whitney-projection width=1.0}
(a) Un nodo trifoglio $\gamma$ in $\mathbb{R}^3$. (b) La sfera delle direzioni con le due curve $\pm \gamma'/\lVert \gamma' \rVert$ delle direzioni tangenti, un insieme di misura nulla. La proiezione lungo una direzione fuori da queste curve è un'immersione. (c) La proiezione del nodo su un piano lungo una direzione fuori dalle curve: una curva chiusa immersa con tre incroci. Nessuna proiezione del trifoglio su un piano è iniettiva.
:::

La dimostrazione dà molto di più: quasi ogni direzione funziona. Quindi una piccola variazione di una proiezione basta per ottenere un embedding. L'@exr:pou-compute stima la misura delle direzioni cattive del trifoglio su una griglia di $S^2$.

## Il teorema in generale

Due miglioramenti del @thm:pou-whitney sono veri, e li enunciamo senza dimostrazione.

Il primo elimina la compattezza. Sia $M$ una $n$-varietà liscia, non compatta. Un argomento dello stesso tipo, con funzioni a gobba su una quantità numerabile di pezzi compatti di $M$, dà un'immersione iniettiva in $\mathbb{R}^{2n+1}$. Potrebbe non essere un omeomorfismo sulla sua immagine. Per rimediare, aggiungi una funzione di esaustione liscia $f$ (@prop:pou-exhaustion) come coordinata in più: l'applicazione $(F, f)$ è propria, e un'immersione iniettiva propria è un embedding con immagine chiusa. Con più cura nella scelta delle proiezioni, ogni $n$-varietà liscia ammette un embedding liscio in $\mathbb{R}^{2n+1}$ come sottoinsieme chiuso [@whitney1936], [@lee2013, Teorema 6.15].

Il secondo abbassa la dimensione. Whitney dimostrò nel 1944 che ogni $n$-varietà liscia ha un embedding in $\mathbb{R}^{2n}$ [@whitney1944]. È il teorema di embedding di Whitney forte. In un secondo articolo dello stesso anno mostrò che ha un'immersione in $\mathbb{R}^{2n-1}$ quando $n > 1$. La dimostrazione del teorema forte elimina i punti doppi di un'immersione in $\mathbb{R}^{2n}$ uno alla volta, con un artificio che oggi si chiama trucco di Whitney. Per $n = 2$ e $\mathbb{R}P^2$ il limite $2n = 4$ è ottimale, come vedremo ora.

## Il piano proiettivo in quattro dimensioni

::: proposition prop:pou-rp2-r4 (Un embedding del piano proiettivo) {lean="none: the statement uses the smooth structure of the projective plane, which this library has not defined yet"}
L'applicazione $G \colon S^2 \to \mathbb{R}^4$, $G(x, y, z) = (x^2 - y^2, \ xy, \ xz, \ yz)$, soddisfa $G(-\mathbf{p}) = G(\mathbf{p})$. L'applicazione $F \colon \mathbb{R}P^2 \to \mathbb{R}^4$ con $F([\mathbf{p}]) = G(\mathbf{p})$ è un embedding liscio.
:::

::: proof
Ogni componente di $G$ è una forma quadratica, quindi $G(-\mathbf{p}) = G(\mathbf{p})$ e $F$ è ben definita. Poiché l'applicazione quoziente $\pi \colon S^2 \to \mathbb{R}P^2$ è un diffeomorfismo locale (@prop:tgt-double-cover) e $F \circ \pi = G$, l'applicazione $F$ è liscia, ed è un'immersione quando lo è $G$.

$F$ è iniettiva. Sia $G(\mathbf{p}) = G(\mathbf{q})$, con $\mathbf{p} = (x, y, z)$. In notazione complessa, $(x + iy)^2 = (x^2 - y^2) + 2ixy$, quindi $G(\mathbf{p})$ determina $(x + iy)^2$. Questo dà $x + iy$ a meno di segno, e $x^2 + y^2$, e quindi $z^2 = 1 - x^2 - y^2$. Se $z = 0$, allora $\mathbf{p} = (x, y, 0)$ è noto a meno di segno. Se $z \ne 0$, scegli il segno di $z$; allora $x = xz/z$ e $y = yz/z$ sono noti dalle ultime due componenti. In tutti e due i casi $\mathbf{q} = \pm \mathbf{p}$, quindi $[\mathbf{q}] = [\mathbf{p}]$.

$G$ è un'immersione. Sia $\mathbf{v} = (v^1, v^2, v^3)$ tangente a $S^2$ in $\mathbf{p}$, quindi $\mathbf{p} \cdot \mathbf{v} = 0$, e supponi che $dG_{\mathbf{p}}(\mathbf{v}) = 0$:
$$ 2(x v^1 - y v^2) = 0 , \quad y v^1 + x v^2 = 0 , \quad z v^1 + x v^3 = 0 , \quad z v^2 + y v^3 = 0 . $$
Le prime due equazioni dicono che $(x + iy)(v^1 + iv^2) = 0$. Se $x + iy \ne 0$, allora $v^1 = v^2 = 0$, e le ultime due equazioni danno $x v^3 = y v^3 = 0$, quindi $v^3 = 0$. Se $x = y = 0$, allora $z = \pm 1$, le ultime due equazioni danno $v^1 = v^2 = 0$, e $\mathbf{p} \cdot \mathbf{v} = z v^3 = 0$ dà $v^3 = 0$. Quindi $dG_{\mathbf{p}}$ è iniettiva su $T_{\mathbf{p}}S^2$.

$\mathbb{R}P^2$ è compatta, come immagine di $S^2$. Quindi l'immersione iniettiva $F$ è un embedding per il @thm:tcpt-homeomorphism.
:::

$\mathbb{R}P^2$ non ha embedding in $\mathbb{R}^3$. Il Capitolo 9 dimostra che ogni ipersuperficie compatta di $\mathbb{R}^{n+1}$ è orientabile, e $\mathbb{R}P^2$ non è orientabile. Ha però un'immersione in $\mathbb{R}^3$. Il @thm:pou-whitney dà un'immersione solo in $\mathbb{R}^{2n} = \mathbb{R}^4$, ma il teorema forte ne dà una in $\mathbb{R}^{2n-1} = \mathbb{R}^3$. Boy ne trovò una nel 1901, da studente di Hilbert [@boy1903]. La @fig:pou-boy la disegna. La superficie incontra se stessa lungo una curva chiusa con tre lacci, che passano tutti per un punto triplo.

::: figure fig:pou-boy {fig=g4-pou-boy width=1.0}
La superficie di Boy, un'immersione di $\mathbb{R}P^2$ in $\mathbb{R}^3$, disegnata dalla parametrizzazione di Bryant e Kusner, vista da due direzioni. (a) Vista lungo il suo asse di simmetria di ordine tre. (b) Vista di lato. Non ha bordo né punti singolari, ma incontra se stessa lungo delle curve.
:::

::: check chk:pou-whitney
1. Per $S^1$ con le due carte stereografiche, scrivi l'applicazione @eq:pou-compact-embedding. In quale $\mathbb{R}^N$ ha valori?
2. Quali proiezioni della circonferenza $x^2 + y^2 = 1$, $z = 0$ in $\mathbb{R}^3$ su un piano sono iniettive? Quali sono immersioni?
3. Calcola $G(\mathbf{p})$ nella @prop:pou-rp2-r4 per $\mathbf{p} = (1, 0, 0)$, $(0, 1, 0)$ e $(0, 0, 1)$.
:::
