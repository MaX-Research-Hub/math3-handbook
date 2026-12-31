---
title: Teorema di Bonnet
source: content/G3-curves-and-surfaces/07-theorema-egregium/05-egr-bonnet.md
source_hash: "506e11f1"
translator: agent
reviewed_by: ""
---

Il teorema fondamentale delle curve (@thm:scv-fundamental) dice che la curvatura e la torsione determinano una curva a meno di un moto rigido, e che ogni coppia di funzioni con $\kappa > 0$ si realizza. Per le superfici i dati sono le sei funzioni $E$, $F$, $G$, $e$, $f$, $g$. Per la @sec:egr-compatibility devono soddisfare le equazioni di Gauss e di Codazzi-Mainardi. Il teorema di Bonnet dice che queste sono le uniche condizioni e che i dati determinano la superficie.

## L'enunciato

::: theorem thm:egr-bonnet (Teorema di Bonnet)
Sia $U \subseteq \mathbb{R}^2$ aperto e siano $E$, $F$, $G$, $e$, $f$, $g$ funzioni lisce su $U$ con $E > 0$ ed $EG - F^2 > 0$. Definisci i simboli di Christoffel con l'@eq:egr-christoffel-systems e poni $K = (eg - f^2)/(EG - F^2)$, e supponi che valgano l'@eq:egr-gauss e l'@eq:egr-codazzi su $U$. Allora ogni punto di $U$ ha un intorno aperto $V$ con una parametrizzazione regolare $\mathbf{x} \colon V \to \mathbb{R}^3$ in cui i coefficienti delle forme fondamentali sono $E$, $F$, $G$ ed $e$, $f$, $g$. Se $V$ è connesso per archi, due parametrizzazioni di questo tipo differiscono per un moto rigido. Quindi le sei funzioni fissano la superficie a meno di un moto rigido.
:::

Chiamiamo questo il **teorema di Bonnet** per le superfici. Le sue ultime due frasi sono il @thm:egr-bonnet-unique qui sotto. Non dimostriamo la parte di esistenza. Le equazioni di Gauss-Weingarten sono un sistema di equazioni alle derivate parziali per il triedro $\mathbf{x}_u$, $\mathbf{x}_v$, $\mathbf{N}$, con una derivata in $u$ e una in $v$. Un sistema di questo tipo ha soluzione esattamente quando le due derivate sono compatibili, e questo è un teorema di Frobenius sui sistemi del primo ordine. La condizione di compatibilità è l'uguaglianza delle derivate miste del triedro, e la @sec:egr-compatibility mostra che equivale alle equazioni di Gauss e di Codazzi-Mainardi. Quando $U$ è un disco, esiste un'unica applicazione $\mathbf{x}$ su tutto $U$, ma può non essere iniettiva. Il Capitolo 12 usa la parte di esistenza per costruire superfici con $K = -1$.

## Unicità

La parte di unicità usa solo i sistemi lineari del Capitolo 1. Un moto rigido qui è un'applicazione $T(\mathbf{p}) = Q\mathbf{p} + \mathbf{b}$ con una [[orthogonal-matrix|matrice ortogonale]] $Q$ di determinante $1$.

::: theorem thm:egr-bonnet-unique (Le forme determinano la superficie)
Sia $U \subseteq \mathbb{R}^2$ aperto e [[path-connected|connesso per archi]], e siano $\mathbf{x}, \bar{\mathbf{x}} \colon U \to \mathbb{R}^3$ parametrizzazioni regolari con le normali della carta. Supponi che abbiano gli stessi coefficienti $E$, $F$, $G$ ed $e$, $f$, $g$. Allora esiste un moto rigido $T$ con $\bar{\mathbf{x}} = T \circ \mathbf{x}$ su $U$.
:::

::: proof
Fissiamo $\mathbf{q}_0 \in U$. Sia $P$ la matrice con colonne $\mathbf{x}_u$, $\mathbf{x}_v$, $\mathbf{N}$ in $\mathbf{q}_0$, e $\bar P$ la stessa per $\bar{\mathbf{x}}$. Tutte e due hanno la matrice dei prodotti scalari
$$ P^{\mathsf T}P = \bar P^{\mathsf T}\bar P = \begin{pmatrix} E & F & 0 \\ F & G & 0 \\ 0 & 0 & 1 \end{pmatrix} , $$
e tutte e due hanno determinante $\langle \mathbf{x}_u \times \mathbf{x}_v, \mathbf{N} \rangle = \sqrt{EG - F^2} > 0$. Sia $Q = \bar P P^{-1}$. Allora $Q^{\mathsf T}Q = (P^{-1})^{\mathsf T}\bar P^{\mathsf T}\bar P P^{-1} = (P^{-1})^{\mathsf T}P^{\mathsf T}P\,P^{-1} = I$ e $\det Q = \det\bar P/\det P > 0$. Quindi $Q$ è ortogonale con $\det Q = 1$. Sia $T(\mathbf{p}) = Q\mathbf{p} + \bar{\mathbf{x}}(\mathbf{q}_0) - Q\mathbf{x}(\mathbf{q}_0)$.

La carta $T \circ \mathbf{x}$ ha derivate $Q\mathbf{x}_u$ e $Q\mathbf{x}_v$, quindi ha gli stessi $E$, $F$, $G$ di $\mathbf{x}$. Poiché $\det Q = 1$, $Q\mathbf{a} \times Q\mathbf{b} = Q(\mathbf{a} \times \mathbf{b})$, quindi la sua normale della carta è $Q\mathbf{N}$, e l'@eq:gmap-efg dà gli stessi $e$, $f$, $g$. In $\mathbf{q}_0$ ha lo stesso valore e lo stesso triedro di $\bar{\mathbf{x}}$. Quindi possiamo sostituire $\mathbf{x}$ con $T \circ \mathbf{x}$ e supporre che $\mathbf{x}$ e $\bar{\mathbf{x}}$ coincidano in $\mathbf{q}_0$ insieme ai loro triedri. Dimostriamo che allora $\mathbf{x} = \bar{\mathbf{x}}$ su $U$.

Sia $A$ l'insieme dei punti $\mathbf{q} \in U$ nei quali $\mathbf{x} = \bar{\mathbf{x}}$, $\mathbf{x}_u = \bar{\mathbf{x}}_u$, $\mathbf{x}_v = \bar{\mathbf{x}}_v$ e $\mathbf{N} = \bar{\mathbf{N}}$. Contiene $\mathbf{q}_0$ ed è chiuso in $U$, poiché tutte queste applicazioni sono continue. Mostriamo che è aperto. Sia $\mathbf{q}_1 \in A$ e sia $B \subseteq U$ un disco aperto di centro $\mathbf{q}_1$. Per $\mathbf{q} \in B$ poniamo $\mathbf{w} = \mathbf{q} - \mathbf{q}_1$ e $\mathbf{c}(s) = \mathbf{q}_1 + s\mathbf{w}$ per $s \in [0, 1]$. Sia $\Phi(s)$ la matrice $3 \times 3$ con righe $\mathbf{x}_u$, $\mathbf{x}_v$, $\mathbf{N}$ in $\mathbf{c}(s)$. Per l'@eq:egr-frame e l'@eq:gmap-weingarten,
$$ \Phi'(s) = \big( w_1 C_1(\mathbf{c}(s)) + w_2 C_2(\mathbf{c}(s)) \big)\,\Phi(s) , \quad C_1 = \begin{pmatrix} \Gamma^1_{11} & \Gamma^2_{11} & e \\ \Gamma^1_{12} & \Gamma^2_{12} & f \\ a_{11} & a_{21} & 0 \end{pmatrix} , \quad C_2 = \begin{pmatrix} \Gamma^1_{12} & \Gamma^2_{12} & f \\ \Gamma^1_{22} & \Gamma^2_{22} & g \\ a_{12} & a_{22} & 0 \end{pmatrix} . $$ {#eq:egr-frame-system}
Gli elementi di $C_1$ e $C_2$ sono funzioni dei sei coefficienti e delle loro derivate, per la @prop:egr-christoffel-formulas e il @thm:gmap-weingarten. Quindi la matrice $\bar\Phi(s)$ di $\bar{\mathbf{x}}$ soddisfa lo stesso sistema lineare, e $\bar\Phi(0) = \Phi(0)$. Ogni colonna di $\Phi$ risolve un sistema lineare come quello dell'@eq:scv-linear-system, quindi $\Phi = \bar\Phi$ su $[0, 1]$ per il @thm:scv-linear-ode. Allora $(\mathbf{x} - \bar{\mathbf{x}})(\mathbf{c}(s))$ ha derivata $w_1(\mathbf{x}_u - \bar{\mathbf{x}}_u) + w_2(\mathbf{x}_v - \bar{\mathbf{x}}_v) = \mathbf{0}$, quindi è costante, ed è $\mathbf{0}$ per $s = 0$. Quindi $\mathbf{q} \in A$, e $B \subseteq A$.

L'insieme $A$ è aperto, chiuso in $U$ e non vuoto. Quindi la funzione che vale $1$ su $A$ e $0$ su $U \setminus A$ è continua su $U$, poiché tutti e due gli insiemi sono aperti. Per la @prop:path-connected-ivt non può assumere i due valori $0$ e $1$ senza assumere i valori intermedi. Quindi vale $1$ in tutti i punti, e $A = U$.
:::

La dimostrazione è quella del @thm:scv-fundamental, con le equazioni di Gauss-Weingarten al posto delle equazioni di Frenet. Il punto nuovo è che il triedro dipende da due variabili, e noi lo seguiamo lungo segmenti. Il triedro di Frenet ortonormale di quella dimostrazione diventa qui un triedro con la matrice dei prodotti scalari fissa.

## Uso del teorema

::: example ex:egr-bonnet-plane (Superfici con le forme del piano)
Sia $\bar{\mathbf{x}} \colon U \to \mathbb{R}^3$ una carta su un $U$ connesso per archi con $E = G = 1$, $F = 0$ ed $e = f = g = 0$. La carta $(u, v, 0)$ del piano ha le stesse sei funzioni. Quindi $\bar{\mathbf{x}}(u, v) = Q(u, v, 0) + \mathbf{b}$ per un moto rigido, e l'immagine di $\bar{\mathbf{x}}$ è un insieme aperto di un piano.
:::

::: example ex:egr-bonnet-sphere (Superfici con le forme di una sfera)
La carta $\mathbf{x}(\theta, \varphi) = r(\cos\varphi\cos\theta, \cos\varphi\sin\theta, \sin\varphi)$ della sfera ha $E = r^2\cos^2\varphi$, $F = 0$, $G = r^2$, e con la normale della carta $e = -r\cos^2\varphi$, $f = 0$, $g = -r$. Quindi $e = -E/r$, $f = -F/r$, $g = -G/r$. Una carta su un insieme connesso per archi con queste sei funzioni è un pezzo di sfera di raggio $r$, trasportato da un moto rigido.
:::

Di solito una superficie non è data con sei funzioni. Il teorema è importante per quello che dice sulle equazioni. Ogni soluzione delle equazioni è una superficie, quindi le domande sulle superfici con curvature date diventano domande su queste equazioni. Una superficie con $K = -1$ ha coordinate in cui $E = G = 1$, $F = \cos\theta$, $e = g = 0$ e $f = \sin\theta$ per un angolo $\theta(u, v)$. Allora l'equazione di Gauss diventa la singola equazione $\theta_{uv} = \sin\theta$. Il Capitolo 12 mostra questo, e usa il @thm:egr-bonnet per trasformare ogni soluzione $\theta$ in una superficie.

::: check chk:egr-bonnet
1. Due carte sullo stesso $U$ connesso per archi hanno gli stessi $E$, $F$, $G$ ma $e$, $f$, $g$ di segno opposto. Che relazione c'è tra le due?
2. Perché la dimostrazione del @thm:egr-bonnet-unique non funziona se $U$ è l'unione di due dischi disgiunti?
:::
