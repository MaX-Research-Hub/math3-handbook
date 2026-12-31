---
title: Complessi CW
source: content/G5-algebraic-topology/05-cw-complexes-surfaces/02-cw-complexes.md
source_hash: "03a2d20f"
translator: agent
reviewed_by: ""
---

Il toro e le sfere della @sec:cw-examples sono stati costruiti a stadi: prima i punti, poi le $1$-celle, poi le $2$-celle. Questa sezione trasforma gli stadi in una definizione. Poi dà agli spazi proiettivi una struttura con una cella in ogni dimensione, e costruisce due spazi con celle in tutte le dimensioni.

## La definizione

::: definition def:cw-complex (Complesso CW)
Un **complesso CW** è uno spazio $X$ dotato di una successione di sottospazi $X^0 \subseteq X^1 \subseteq X^2 \subseteq \cdots$, che soddisfa tre condizioni.

1. $X^0$ è uno spazio discreto.
2. Per ogni $n \ge 1$, lo spazio $X^n$ si ottiene da $X^{n-1}$ attaccando delle $n$-celle $D^n_\alpha$, con $\alpha$ in un insieme $J_n$, lungo applicazioni $\varphi_\alpha \colon S^{n-1} \to X^{n-1}$.
3. $X$ è l'unione degli $X^n$, e un insieme $F \subseteq X$ è chiuso esattamente quando $F \cap X^n$ è chiuso in $X^n$ per ogni $n$.

Lo spazio $X^n$ è lo *scheletro $n$-dimensionale* di $X$. Se $X = X^n$ per qualche $n$, il più piccolo $n$ così è la *dimensione* di $X$. Il complesso è *finito* se ha in tutto un numero finito di celle.
:::

La topologia della condizione 3 è la *topologia debole* degli scheletri. Se $X = X^n$, allora la condizione 3 vale sempre, poiché $F \cap X^n = F$. Quindi la condizione conta solo quando $X$ ha celle di ogni dimensione.

Per costruire un complesso CW, scegli gli insiemi $J_n$ e le applicazioni $\varphi_\alpha$ una dimensione alla volta, e poi dai all'unione la topologia debole. Il toro della @sec:cw-examples ha $J_0$, $J_1$ e $J_2$ con $1$, $2$ e $1$ elementi. La sfera $S^n$ ha due strutture: una $0$-cella e una $n$-cella, oppure due celle in ogni dimensione fino a $n$. Un grafo topologico (@def:svk-graph) è un complesso CW di dimensione al più $1$.

::: definition def:cw-characteristic-map (Applicazioni caratteristiche e di attaccamento)
Sia $X$ un complesso CW e sia $\alpha \in J_n$. L'**applicazione caratteristica** $\Phi_\alpha \colon D^n \to X$ della $\alpha$-cella è l'applicazione $D^n_\alpha \to X^n$ dell'attaccamento, seguita dall'inclusione di $X^n$ in $X$. La sua restrizione a $S^{n-1}$ è l'applicazione $\varphi_\alpha \colon S^{n-1} \to X^{n-1}$, l'**applicazione di attaccamento** della cella. L'immagine $e_\alpha = \Phi_\alpha(\operatorname{int} D^n)$ è la *cella aperta*, e $\Phi_\alpha(D^n)$ è la *cella chiusa*. Per una $0$-cella $x \in X^0$, la cella aperta, la cella chiusa e l'immagine di $\Phi_x \colon D^0 \to X$ sono il punto $x$.
:::

Per il @lem:cw-attach, l'applicazione $\Phi_\alpha$ manda $\operatorname{int} D^n$ omeomorficamente su $e_\alpha$, e $e_\alpha$ è aperto in $X^n$. Ma $e_\alpha$ non deve essere aperto in $X$, poiché celle di dimensione superiore vi si attaccano. Per esempio, la $1$-cella $a$ del toro non è aperta in $T^2$, poiché ogni disco intorno a un punto di $a$ incontra la $2$-cella. La cella chiusa è l'immagine di un insieme compatto, quindi è compatta (@thm:tcpt-image). Per continuità sta nella chiusura di $e_\alpha$.

::: lemma lem:cw-topology (La topologia di un complesso CW) {lean="none: this library has parts 2 and 3 in another form, but not part 1"}
Sia $X$ un complesso CW.

1. Ogni scheletro $X^n$ è un sottoinsieme chiuso di $X$, e la topologia di $X^n$ è quella indotta.
2. $X$ è l'unione disgiunta delle sue celle aperte, di tutte le dimensioni.
3. Un insieme $F \subseteq X$ è chiuso esattamente quando $\Phi_\alpha^{-1}(F)$ è chiuso in $D^n$ per ogni $\alpha$-cella, di ogni dimensione $n$. Quindi $X$ ha la topologia finale delle sue applicazioni caratteristiche (@def:tmap-final), e un'applicazione $f$ da $X$ a uno spazio è continua esattamente quando ogni $f \Phi_\alpha$ è continua.
:::

::: proof
Per la parte 1, il @lem:cw-attach dice che $X^{m-1}$ è un sottospazio chiuso di $X^m$. Per induzione, $X^n$ è un sottospazio chiuso di $X^m$ per $n \le m$. Sia $C \subseteq X^n$ chiuso in $X^n$. Per $m \le n$, l'insieme $C \cap X^m$ è chiuso nel sottospazio $X^m$ di $X^n$. Per $m > n$, l'insieme $C$ è chiuso in $X^n$, che è chiuso in $X^m$, quindi $C$ è chiuso in $X^m$. Per la condizione 3 della @def:cw-complex, $C$ è chiuso in $X$. Con $C = X^n$ questo mostra che $X^n$ è chiuso in $X$. Viceversa, se $F$ è chiuso in $X$, allora $F \cap X^n$ è chiuso in $X^n$ per la condizione 3. Quindi gli insiemi chiusi di $X^n$ sono le tracce degli insiemi chiusi di $X$.

Per la parte 2, sia $x \in X$ e sia $n$ il più piccolo numero con $x \in X^n$. Se $n = 0$, allora $x$ è una $0$-cella. Se $n \ge 1$, allora $x \in X^n \setminus X^{n-1}$. Per la parte 2 del @lem:cw-attach questo insieme è l'unione disgiunta delle $n$-celle aperte. Quindi ogni punto appartiene a esattamente una cella aperta.

Per la parte 3, se $F$ è chiuso, allora ogni $\Phi_\alpha^{-1}(F)$ è chiuso, poiché $\Phi_\alpha$ è continua. Viceversa, supponi che tutte queste controimmagini siano chiuse. Dimostriamo per induzione su $n$ che $F \cap X^n$ è chiuso in $X^n$. Per $n = 0$ vale, poiché $X^0$ è discreto. Per $n \ge 1$, la parte 3 del @lem:cw-attach dice che $F \cap X^n$ è chiuso quando $F \cap X^{n-1}$ è chiuso in $X^{n-1}$ e ogni $\Phi_\alpha^{-1}(F)$ con $\alpha \in J_n$ è chiuso in $D^n$. Valgono tutte e due, per l'induzione e per l'ipotesi. Quindi $F$ è chiuso per la condizione 3. L'ultima affermazione è il @thm:tmap-final-universal.
:::

La parte 3 è la forma della topologia che usiamo più spesso. Un'applicazione definita su un complesso CW si può costruire cella per cella, ed è continua quando è continua su ogni palla chiusa $D^n_\alpha$. Lo stesso vale per un'omotopia $H \colon X \times I \to Z$. Per la parte 3, l'applicazione dall'unione disgiunta delle palle $D^n_\alpha$ su $X$ è un'applicazione quoziente. Quindi per il @lem:htpy-quotient-product, $H$ è continua esattamente quando ogni applicazione $H \circ (\Phi_\alpha \times \mathrm{id})$ su $D^n_\alpha \times I$ è continua.

La @fig:cw-skeleta mostra gli scheletri di una seconda struttura sul toro. Dai a ognuna delle due circonferenze due $0$-celle e due $1$-celle, come nella @sec:cw-examples. I prodotti delle celle sono $4$ punti, $2 \cdot 2 + 2 \cdot 2 = 8$ intervalli aperti e $4$ quadrati aperti. Il conteggio alternato è $4 - 8 + 4 = 0$, lo stesso della struttura con $1$, $2$ e $1$ celle.

::: figure fig:cw-skeleta {fig=g5-cw-skeleta width=0.95}
Una struttura più fine sul toro, il prodotto di due circonferenze con due $0$-celle e due $1$-celle ognuna. Il quadrato rappresenta il toro, e i lati opposti sono incollati. (a) Lo $0$-scheletro, con $4$ punti. (b) Lo $1$-scheletro, con $8$ lati. (c) Il toro, con $4$ quadrati come $2$-celle.
:::

## Sottocomplessi

::: definition def:cw-subcomplex (Sottocomplesso)
Un **sottocomplesso** di un complesso CW $X$ è un sottoinsieme chiuso $A \subseteq X$ che è unione di celle aperte di $X$. La coppia $(X, A)$ è allora una *coppia CW*.
:::

Ogni scheletro $X^n$ è un sottocomplesso, per il @lem:cw-topology. Nella struttura su $S^n$ con due celle in ogni dimensione, ogni $S^k$ con $k \le n$ è un sottocomplesso. Un vertice insieme a un lato aperto di un grafo non è un sottocomplesso, poiché non è chiuso: l'altro estremo dell'arco appartiene alla sua chiusura.

Sia $A$ un sottocomplesso e sia $e_\alpha \subseteq A$ una $n$-cella aperta. La cella chiusa $\Phi_\alpha(D^n)$ sta nella chiusura di $e_\alpha$, che è contenuta in $A$ poiché $A$ è chiuso. In particolare l'applicazione di attaccamento $\varphi_\alpha$ assume valori in $A^{n-1} = A \cap X^{n-1}$. Quindi le celle di $A$ sono attaccate a celle di $A$. Il risultato successivo dice che $A$ è un complesso CW di per sé.

::: proposition prop:cw-subcomplex-complex (Un sottocomplesso è un complesso CW)
Sia $A$ un sottocomplesso di un complesso CW $X$, e sia $A^n = A \cap X^n$. Allora $A$ con gli scheletri $A^n$, le celle di $X$ che appartengono ad $A$ e le loro applicazioni di attaccamento è un complesso CW. La sua topologia come complesso è quella indotta da $X$.
:::

::: proof
L'insieme $A^0$ è discreto come sottoinsieme di $X^0$. Sia $n \ge 1$ e sia $J'_n \subseteq J_n$ l'insieme delle $n$-celle in $A$. L'applicazione quoziente $q \colon X^{n-1} \sqcup \bigsqcup_{J_n} D^n_\alpha \to X^n$ manda $A^{n-1} \sqcup \bigsqcup_{J'_n} D^n_\alpha$ su $A^n$, per il capoverso precedente. Su questo sottoinsieme incolla esattamente i punti che l'attaccamento delle celle $J'_n$ a $A^{n-1}$ incolla. Resta da confrontare le topologie. Supponi che $F \subseteq A^n$ intersechi $A^{n-1}$ e ogni $D^n_\alpha$ con $\alpha \in J'_n$ in insiemi chiusi. Per induzione su $n$, l'insieme $A^{n-1}$ porta la topologia indotta ed è chiuso in $X^{n-1}$, quindi $F \cap A^{n-1}$ è chiuso in $X^{n-1}$. Per $\beta \in J_n \setminus J'_n$, la cella aperta $e_\beta$ non incontra $A$. Quindi la controimmagine di $F$ in $D^n_\beta$ appartiene a $S^{n-1}$, dove è $\varphi_\beta^{-1}(F \cap A^{n-1})$, un insieme chiuso. Per la parte 3 del @lem:cw-attach, $F$ è chiuso in $X^n$. Perciò $A^n$ è lo spazio di aggiunzione, con la topologia indotta, ed è chiuso in $X^n$.

Per la topologia debole, supponi che $F \subseteq A$ intersechi ogni $A^n$ in un insieme chiuso di $A^n$. Poiché $A^n$ è chiuso in $X^n$, l'insieme $F \cap X^n = F \cap A^n$ è chiuso in $X^n$. Quindi $F$ è chiuso in $X$.
:::

## Spazi proiettivi

G1 ha definito lo spazio proiettivo reale $\mathbb{R}P^n$ come spazio delle orbite $S^n / \{ \pm 1 \}$, lo spazio delle rette per l'origine di $\mathbb{R}^{n+1}$. Scrivi $[x]$ per la classe di un versore $x$, quindi $[x] = [-x]$. L'applicazione $\mathbb{R}^n \to \mathbb{R}^{n+1}$, $x \mapsto (x, 0)$, manda $S^{n-1}$ in $S^n$ e induce un'applicazione $\mathbb{R}P^{n-1} \to \mathbb{R}P^n$. È iniettiva, e trattiamo $\mathbb{R}P^{n-1}$ come un sottoinsieme di $\mathbb{R}P^n$. Due fatti permettono di applicare il @lem:cw-recognize. Lo spazio $\mathbb{R}P^n$ è compatto, come immagine di $S^n$. È anche di Hausdorff. L'applicazione $[x] \mapsto x x^{\mathsf{T}}$ nelle matrici simmetriche è continua, per il @thm:spq-quotient-universal. È iniettiva: se $x x^{\mathsf{T}} = y y^{\mathsf{T}}$, applica tutti e due i membri a $x$ e ottieni $x = (y^{\mathsf{T}} x) \, y$, quindi $y = \pm x$. Uno spazio con un'iniezione continua in uno spazio di Hausdorff è di Hausdorff.

Lo **spazio proiettivo complesso** $\mathbb{C}P^n$ è lo spazio delle rette complesse per l'origine di $\mathbb{C}^{n+1}$. È lo spazio delle orbite della sfera unitaria $S^{2n+1} \subseteq \mathbb{C}^{n+1}$ rispetto al gruppo della circonferenza, dove $\lambda \in S^1$ agisce con $z \mapsto \lambda z$. Scrivi $[z]$ per la classe di $z$, quindi $[z] = [\lambda z]$ per $|\lambda| = 1$. Gli stessi argomenti mostrano che $\mathbb{C}P^n$ è compatto e di Hausdorff: se $z z^* = w w^*$ con $w^*$ trasposta coniugata, allora $z = (w^* z) \, w$ con $|w^* z| = 1$. Di nuovo, $\mathbb{C}P^{n-1} \subseteq \mathbb{C}P^n$ con $[z] \mapsto [z, 0]$. Lo spazio $\mathbb{C}P^0$ è un punto.

::: proposition prop:cw-projective (Spazi proiettivi) {lean="none: Mathlib has no CW structure on the projective spaces"}
1. $\mathbb{R}P^n$ è un complesso CW con una cella in ogni dimensione $0, 1, \ldots, n$. Il suo scheletro $k$-dimensionale è $\mathbb{R}P^k$, e l'applicazione di attaccamento della $k$-cella è l'applicazione quoziente $S^{k-1} \to \mathbb{R}P^{k-1}$.
2. $\mathbb{C}P^n$ è un complesso CW con una cella in ogni dimensione $0, 2, \ldots, 2n$. Il suo scheletro $2k$-dimensionale è $\mathbb{C}P^k$, e l'applicazione di attaccamento della $2k$-cella è l'applicazione quoziente $S^{2k-1} \to \mathbb{C}P^{k-1}$.
:::

::: proof
Per la parte 1, per induzione su $n$ basta mostrare che $\mathbb{R}P^n$ si ottiene da $\mathbb{R}P^{n-1}$ attaccando una $n$-cella lungo l'applicazione quoziente $\pi \colon S^{n-1} \to \mathbb{R}P^{n-1}$. Definisci $g$ su $\mathbb{R}P^{n-1} \sqcup D^n$ come l'inclusione su $\mathbb{R}P^{n-1}$, e come
$$ g(x) = \bigl[ x, \sqrt{1 - |x|^2} \, \bigr] \qquad (x \in D^n) . $$
È continua, poiché $x \mapsto (x, \sqrt{1 - |x|^2})$ manda $D^n$ sull'emisfero superiore chiuso di $S^n$. Ogni retta per l'origine incontra l'emisfero superiore chiuso, quindi $g$ è suriettiva. Un punto $[y, t]$ con $t \neq 0$ ha esattamente un rappresentante con $t > 0$, quindi $g$ è iniettiva su $\operatorname{int} D^n$, con immagine disgiunta da $\mathbb{R}P^{n-1}$. Per $x \in S^{n-1}$ otteniamo $g(x) = [x, 0] = \pi(x)$, che è l'incollaggio dell'attaccamento. Quindi $g$ incolla esattamente i punti che l'attaccamento incolla, e il @lem:cw-recognize dà la tesi.

Per la parte 2, sia $D^{2n}$ la palla unitaria di $\mathbb{C}^n = \mathbb{R}^{2n}$, e definisci $g(z) = [z, \sqrt{1 - |z|^2}]$ su di essa, e l'inclusione su $\mathbb{C}P^{n-1}$. Un punto $[w, s]$ con $s \neq 0$ ha esattamente un rappresentante con $s$ reale e positivo: moltiplica per $\lambda = |s|/s$. I punti con $s = 0$ formano $\mathbb{C}P^{n-1}$. Il resto della dimostrazione della parte 1 funziona parola per parola.
:::

Per $n = 2$ l'applicazione di attaccamento $S^1 \to \mathbb{R}P^1$ incolla $x$ a $-x$. Con l'omeomorfismo $\mathbb{R}P^1 \cong S^1$ di G1, è l'applicazione $z \mapsto z^2$ in notazione complessa. Quindi $\mathbb{R}P^2$ è il disco con i punti antipodali del bordo incollati, il quadrato $a b a b$ della @sec:svk-surfaces e il poligono $a a$ della @fig:cw-rp2. Allo stesso modo $\mathbb{C}P^1$ è un punto con una $2$-cella attaccata, quindi $\mathbb{C}P^1 \cong S^2$ per l'@ex:cw-sphere-one-cell.

::: figure fig:cw-rp2 {fig=g5-cw-rp2 width=0.85}
Il piano proiettivo $\mathbb{R}P^2$ come complesso CW. (a) Il disco $D^2$, con ogni punto del bordo $x$ incollato a $-x$. Le due metà del bordo si leggono tutte e due come la lettera $a$, quindi la parola è $a a$. (b) Le celle: un punto $v$, una $1$-cella $a$ la cui chiusura è la circonferenza $\mathbb{R}P^1$, e una $2$-cella attaccata lungo il laccio $a a$.
:::

Gli spazi lenticolari del Capitolo 4 hanno anch'essi una cella in ogni dimensione, ma le loro applicazioni di attaccamento non sono applicazioni quoziente [@hatcher2002, Esempio 2.43]. Sia $n \ge 2$, $m \ge 2$, $\zeta = e^{2 \pi i / m}$, e siano $r_1, \ldots, r_n$ interi primi con $m$. Sia $L$ lo spazio delle orbite dell'azione $k \cdot z = (\zeta^{k r_1} z_1, \ldots, \zeta^{k r_n} z_n)$ su $S^{2n-1} \subseteq \mathbb{C}^n$ dell'@exr:covr-lens-higher, con l'applicazione quoziente $\pi$. Per $n = 2$, $r_1 = 1$ e $r_2 = r$ questo è lo spazio lenticolare $L(m, r)$ dell'@eq:covr-lens-action. Per $m = 2$ è $\mathbb{R}P^{2n-1}$. Per $k \le n$ consideriamo $S^{2k-1}$ come l'insieme dei punti di $S^{2n-1}$ con $z_j = 0$ per $j > k$.

::: proposition prop:cw-lens (Celle di uno spazio lenticolare) {lean="none: Mathlib has no lens spaces"}
Lo spazio $L$ è un complesso CW con una cella in ogni dimensione $0, 1, \ldots, 2n - 1$. Per $1 \le k \le n$ vale quanto segue.

1. Lo scheletro $(2k-1)$-dimensionale è $\pi(S^{2k-1})$.
2. La $(2k-2)$-cella ha applicazione caratteristica $\Phi_k(x) = \pi(x, \sqrt{1 - |x|^2})$ sulla palla $D^{2k-2}$ di $\mathbb{C}^{k-1}$. La sua applicazione di attaccamento è l'applicazione quoziente $S^{2k-3} \to \pi(S^{2k-3})$.
3. Scegli $b$ con $b r_k \equiv -1 \pmod m$, e sia $\rho(x) = (\zeta^{b r_1} x_1, \ldots, \zeta^{b r_{k-1}} x_{k-1})$. La $(2k-1)$-cella è attaccata con $\Phi_k(x)$ nei punti $(x, u)$ di $S^{2k-2} \subseteq \mathbb{C}^{k-1} \times \mathbb{R}$ con $u \le 0$, e con $\Phi_k(\rho(x))$ nei punti con $u \ge 0$.
:::

::: proof
L'azione è fatta di applicazioni unitarie, quindi conserva le distanze. Prima di tutto, $L$ è di Hausdorff. Sia $\pi(y) \neq \pi(y')$. Le due orbite sono finite e disgiunte. Sia $\varepsilon$ minore di metà della minima distanza fra loro, e siano $U$ e $U'$ le unioni delle palle aperte di raggio $\varepsilon$ intorno ai punti delle due orbite. Questi insiemi sono aperti, disgiunti e invarianti, quindi $\pi(U)$ e $\pi(U')$ sono insiemi aperti disgiunti che separano i due punti. Ogni insieme $\pi(S^j)$ è compatto, come immagine di un insieme compatto.

Sia $H_k$ l'insieme dei punti di $S^{2k-1}$ con $z_k$ reale e $z_k \ge 0$, così che $\pi(H_k) = \Phi_k(D^{2k-2})$. Moltiplicando per $\zeta^{j r_k}$ con $j = 0, \ldots, m - 1$ fai ruotare $z_k$ con tutte le $m$-esime radici dell'unità, poiché $r_k$ è primo con $m$. Quindi ogni orbita di un punto con $z_k \neq 0$ ha esattamente un punto con $0 \le \arg z_k < 2 \pi / m$. Dimostriamo per induzione che $\pi(H_k)$ si ottiene da $\pi(S^{2k-3})$ attaccando la $(2k-2)$-cella, e che $\pi(S^{2k-1})$ si ottiene da $\pi(H_k)$ attaccando la $(2k-1)$-cella. Per $k = 1$ l'insieme $\pi(H_1)$ è il punto $\pi(1, 0, \ldots, 0)$. Ogni passo usa il @lem:cw-recognize, poiché tutti questi spazi sono compatti e di Hausdorff.

L'applicazione $\Phi_k$ manda $D^{2k-2}$ su $\pi(H_k)$. Per $|x| < 1$ la coordinata $z_k$ di $(x, \sqrt{1 - |x|^2})$ è positiva, quindi l'orbita non ha alcun altro punto di $H_k$ né alcun punto di $S^{2k-3}$. Per $|x| = 1$ otteniamo $\pi(x, 0)$. Quindi $\Phi_k$ incolla esattamente come l'applicazione di attaccamento della parte 2.

Per la cella dispari, poni $t = \sqrt{1 - |x|^2}$ per $(x, u) \in D^{2k-1}$, così che $|u| \le t$. Sia
$$ h(x, u) = \bigl( x, \ t \, e^{\pi i (1 + u / t) / m} \bigr) \quad (t > 0) , \qquad h(x, u) = (x, 0) \quad (t = 0) . $$
È continua, poiché $|h(x, u) - (x, 0)| = t$, e assume valori in $S^{2k-1}$. Al variare di $u$ da $-t$ a $t$, l'argomento di $z_k$ varia da $0$ a $2 \pi / m$. L'applicazione $\pi h$ manda l'interno di $D^{2k-1}$ iniettivamente sulle orbite con $0 < \arg z_k < 2 \pi / m$, che non incontrano $\pi(H_k)$. Con le orbite in $\pi(H_k)$ questo è tutto $\pi(S^{2k-1})$. Per $u = -t$ otteniamo $\pi h(x, u) = \Phi_k(x)$. Per $u = t$ il punto $h(x, u) = (x, t \zeta)$ ha la stessa orbita di $b \cdot (x, t \zeta) = (\rho(x), t)$, quindi $\pi h(x, u) = \Phi_k(\rho(x))$. Questi sono gli incollaggi della parte 3. L'induzione termina con $\pi(S^{2n-1}) = L$.
:::

Per $k = 2$ la $2$-cella è attaccata lungo l'applicazione quoziente $S^1 \to S^1 / (\mathbb{Z}/m)$. Dopo l'omeomorfismo $z \mapsto z^m$ da $S^1 / (\mathbb{Z}/m)$ a $S^1$, questo laccio percorre $m$ volte la circonferenza. Quindi lo $2$-scheletro è lo spazio dell'@ex:svk-cyclic con il laccio $z \mapsto z^m$. Allora il @thm:cw-two-skeleton dà $\pi_1(L) \cong \mathbb{Z}/m$ ancora una volta, come nella @prop:covr-lens.

## Complessi di dimensione infinita

Le sfere sono contenute una nell'altra: $S^n \subseteq S^{n+1}$ è l'insieme dei punti con ultima coordinata uguale a $0$. Nella struttura con due celle in ogni dimensione, $S^{n+1}$ si ottiene da $S^n$ attaccando due $(n+1)$-celle, gli emisferi. La loro unione, con la topologia debole della condizione 3 della @def:cw-complex, è il complesso CW $S^\infty$. Come insieme, $S^\infty$ è l'insieme delle successioni reali $(x_1, x_2, \ldots)$ con solo un numero finito di termini non nulli e $\sum x_i^2 = 1$. Un insieme è chiuso quando incontra ogni $S^n$ in un insieme chiuso.

Allo stesso modo, $\mathbb{R}P^{n+1}$ si ottiene da $\mathbb{R}P^n$ attaccando una cella, per la @prop:cw-projective. La loro unione, con la topologia debole, è il complesso CW $\mathbb{R}P^\infty$, con una cella in ogni dimensione. L'applicazione $x \mapsto -x$ di $S^\infty$ scambia le due celle di ogni dimensione, e $\mathbb{R}P^\infty$ è il quoziente di $S^\infty$ rispetto ad essa, anche come spazio. Infatti in tutte e due le topologie un insieme $F$ è chiuso esattamente quando ogni $F \cap \mathbb{R}P^n$ ha una controimmagine chiusa in $S^n$, poiché $\mathbb{R}P^n = S^n / \{ \pm 1 \}$. Gli spazi proiettivi complessi danno $\mathbb{C}P^\infty$, con una cella in ogni dimensione pari. Mostriamo nella @sec:cw-properties che $S^\infty$ è contraibile, anche se nessuna sfera $S^n$ lo è.

::: check chk:cw-complexes
1. Dai a $S^1$ la struttura con tre $0$-celle e tre $1$-celle. Elenca tutti i suoi sottocomplessi connessi.
2. Perché la cella aperta $e$ di $\mathbb{R}P^1$ non è un sottocomplesso di $\mathbb{R}P^2$, e qual è il più piccolo sottocomplesso che la contiene?
3. Quale punto di $\mathbb{R}P^2$ è $g(\frac12, 0)$ nella dimostrazione della @prop:cw-projective, come retta in $\mathbb{R}^3$?
:::
