---
title: Soluzioni
source: content/F6-category-theory/07-adjoint-functor-theorems/solutions.md
source_hash: "7216b264"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:aft-question
1. Un limite in $\mathsf{Ord}^{\mathrm{op}}$ è un estremo superiore in $\mathsf{Ord}$, quindi il limite è $\omega$. Le sue gambe sono i morfismi $\omega \to 2$, $\omega \to 5$ e $\omega \to \omega$ di $\mathsf{Ord}^{\mathrm{op}}$, che esistono poiché $2, 5, \omega \le \omega$. La terza gamba è l'identità.
2. Esiste un morfismo $k \to j$ esattamente quando $j \le k$. Quindi $n$ ha un morfismo verso ogni oggetto ed è iniziale, e $0$ riceve un morfismo da ogni oggetto ed è terminale.
3. Per una famiglia $(f(a_i))$ nell'immagine, $\bigvee_i f(a_i) = f(\bigvee_i a_i)$, poiché $f$ conserva gli estremi superiori. Quindi l'estremo superiore appartiene all'immagine.
:::

::: answer chk:aft-initial
1. L'insieme $\{2, 3\}$ non è debolmente iniziale: $1$ non è multiplo né di $2$ né di $3$. L'insieme $\{1\}$ è debolmente iniziale, e $1$ è l'oggetto iniziale.
2. Sì, poiché $(\mathbb{Z}/6, 1)$ è iniziale. L'insieme $\{(\mathbb{Z}/2, 1), (\mathbb{Z}/3, 1)\}$ non è debolmente iniziale: un omomorfismo $\mathbb{Z}/2 \to \mathbb{Z}/6$ manda $1$ in un elemento d'ordine al massimo $2$, quindi non in $1$. Allo stesso modo nessun omomorfismo $\mathbb{Z}/3 \to \mathbb{Z}/6$ manda $1$ in $1$.
3. Il diagramma ha due oggetti, entrambi $P$, e le frecce dell'insieme $\mathcal{C}(P, P)$. Questo è un insieme perché $\mathcal{C}$ è localmente piccola.
:::

::: answer chk:aft-general
1. Due oggetti sono $(\mathbb{Z}, a \mapsto 1)$ e $(\mathbb{Z}/2, a \mapsto 1)$. La riduzione $\mathbb{Z} \to \mathbb{Z}/2$ manda $1$ in $1$, quindi è un morfismo tra i due.
2. $(0 \downarrow G) = \{0, 1\}$, $(1 \downarrow G) = \{1\}$ e $(2 \downarrow G) = \{1\}$. I loro elementi minimi danno $F(0) = 0$, $F(1) = 1$ e $F(2) = 1$. Infatti $F(x) \le y$ esattamente quando $x \le G(y)$.
3. Per la dimostrazione del @lem:aft-comma-complete, un limite in $(X \downarrow G)$ è un limite in $\mathcal{D}$ degli oggetti sottostanti, con il morfismo da $X$ dato dal limite dei $G(A_i)$.
:::

::: answer chk:aft-free-groups
1. Per la @prop:aft-size-bound, $\langle T \rangle$ è finito o infinito numerabile. Entrambi i casi si verificano: $\langle 1 \rangle = \mathbb{Z}/2$ in $\mathbb{Z}/2$, e $\langle 1 \rangle = \mathbb{Z}$ in $\mathbb{Z}$.
2. Queste coppie formano una classe propria: per ogni insieme $x$, il gruppo $\{x\}$ con un elemento è una di queste. Il @thm:aft-general richiede un insieme, poiché la sua dimostrazione prende un prodotto indicizzato dall'insieme delle soluzioni.
3. Una coppia genera $\mathbb{Z}/2 \times \mathbb{Z}/2$ esattamente quando i suoi due valori sono diversi e nessuno dei due è zero. Ci sono $3 \cdot 2 = 6$ tali applicazioni.
:::

::: answer chk:aft-stone-cech
1. Sia $L$ l'intervallo $[0, 1]$ con il punto $0$ duplicato in $0'$ e $0''$, con gli intorni di ciascuna copia di $0$ fatti come in $[0, 1]$. È compatto, ma $0'$ e $0''$ non possono essere separati. Siano $f, g \colon [0, 1] \to L$ l'identità, con $f(0) = 0'$ e $g(0) = 0''$. Il loro equalizzatore è $(0, 1]$, che non è chiuso e non è compatto.
2. Con $D = \mathbb{N}$, il limite è $|\beta \mathbb{N}| \le 2^{2^{\aleph_0}}$. Il limite è raggiunto, ma dimostrarlo richiede più lavoro.
3. Un'applicazione continua $f$ dallo spazio di Sierpiński a uno spazio di Hausdorff è costante. Ogni insieme aperto che contiene $f(0)$ ha come controimmagine un insieme aperto che contiene $0$, e l'unico insieme così è l'intero spazio. Quindi ogni insieme aperto che contiene $f(0)$ contiene anche $f(1)$, e $f(1) = f(0)$, poiché uno spazio di Hausdorff è $T_1$. Quindi $\beta X$ è un punto.
:::

::: answer chk:aft-special
1. I sottogruppi di $\mathbb{Z}/6$ sono $0$, $\langle 3 \rangle$, $\langle 2 \rangle$ e $\mathbb{Z}/6$, quindi ci sono $4$ sottooggetti.
2. No. Ogni omomorfismo $\mathbb{Z}/2 \to \mathbb{Z}$ è nullo, poiché $\mathbb{Z}$ non ha elementi di ordine$2$. Quindi nessun $h \colon \mathbb{Z}/2 \to \mathbb{Z}$ separa l'identità dall'applicazione nulla.
3. Poiché $\mathcal{A}$ è ben potenziata, l'indice $I$ è un insieme. Il diagramma ha gli oggetti $A_i$ e $P$ e le frecce $m_i$, quindi è indicizzato da una categoria piccola.
:::

::: answer chk:aft-representable
1. Il gruppo $\mathbb{Z}/2$, con l'elemento universale $1$: un omomorfismo $\mathbb{Z}/2 \to G$ è un elemento $a$ con $a^2 = 1$.
2. Sì. Un'applicazione $\{0, 1\} \to X$ è una coppia di punti, quindi $X \times X \cong \mathsf{Set}(\{0, 1\}, X)$, naturalmente in $X$. L'insieme $\{0, 1\}$ lo rappresenta, e conserva i limiti per il @thm:lim-hom-preserves.
3. Non conserva i prodotti. In $\mathbb{Z}/2 \times \mathbb{Z}/2$ l'elemento $(1, 0)$ ha ordine $2$, ma non è una coppia di elementi di ordine$2$.
:::

## Esercizi

::: solution exr:aft-grp-weakly-initial
Sia $f \colon \{a\} \to H$ con $f(a) = h$. Il sottogruppo $\langle h \rangle$ è ciclico, quindi esiste un isomorfismo $\varphi$ da $\mathbb{Z}/n$ o da $\mathbb{Z}$ su $\langle h \rangle$ con $\varphi(1) = h$. Allora $f$ si fattorizza come $a \mapsto 1$ seguito da $\varphi$ e dall'inclusione in $H$. Le coppie formano un insieme numerabile, quindi sono un insieme delle soluzioni. La coppia $(\mathbb{Z}, 1)$ è iniziale: per ogni $(H, h)$ l'omomorfismo $k \mapsto h^k$ è l'unico con $1 \mapsto h$.
:::

::: solution exr:aft-subobjects-count
I sottooggetti di $\mathbb{Z}/12$ sono i suoi sottogruppi. Un gruppo ciclico ha un sottogruppo per ogni divisore del suo ordine, quindi ce ne sono $6$: i sottogruppi di ordine $1, 2, 3, 4, 6, 12$.

Per lo spazio indiscreto $X$ con $2$ punti, un sottooggetto è un sottoinsieme $A$ con una topologia che contiene la topologia indotta, che è indiscreta. L'insieme vuoto ha $1$ topologia, ciascuno dei $2$ singoletti ne ha $1$, e $X$ stesso ne ha $4$: l'indiscreta, la discreta e le due topologie di Sierpiński. Quindi ci sono $7$ sottooggetti.
:::

::: solution exr:aft-interval-coseparator
Sia $h(z) = (1 + \operatorname{Re} z)/2$. Allora $h(1) = 1$ e $h(i) = 1/2$. Per la seconda parte, siano $f, g \colon \{\ast\} \to [0, 1]$ che assumono i valori $0$ e $1$. Ogni applicazione continua $h \colon [0, 1] \to \{0, 1\}$ è costante, poiché $[0, 1]$ è connesso. Quindi $h \circ f = h \circ g$ e $\{0, 1\}$ non è un coseparatore.
:::

::: solution exr:aft-complete-lattice
L'applicazione $G$ conserva gli estremi inferiori: $G(A \cap B) = 1$ esattamente quando $0 \in A$ e $0 \in B$, e l'estremo inferiore vuoto $\{0, 1\}$ va in $1$, il elemento massimo di $P$. Il suo aggiunto sinistro è $F(0) = \varnothing$ e $F(1) = \{0\}$, gli insiemi minimi nelle categorie comma: $\{0\} \subseteq A$ esattamente quando $1 \le G(A)$.

L'applicazione $G'$ non li conserva: $G'(\{0\} \cap \{1\}) = G'(\varnothing) = 0$, ma $G'(\{0\}) = G'(\{1\}) = 1$. Nell'@alg:aft-poset con $x = 1$, la categoria comma è l'insieme dei sottoinsiemi non vuoti. Il suo estremo inferiore è $\varnothing$, e il passo 4 si ferma poiché $1 \not\le G'(\varnothing)$.
:::

::: solution exr:aft-initial-limit
Un cono $(L, p)$ sopra $1_{\mathcal{C}}$ ha una gamba $p_X \colon L \to X$ per ogni $X$, con $f \circ p_Y = p_X$ per ogni $f \colon Y \to X$.

Sia $I$ iniziale, e sia $p_X$ l'unico morfismo $I \to X$. La condizione di cono vale per l'unicità. Sia $(T, t)$ un cono. La condizione di cono per $p_X \colon I \to X$ dà $p_X \circ t_I = t_X$, quindi $t_I$ è un morfismo di coni. Se $u \colon T \to I$ è un altro, allora $u = p_I \circ u = t_I$, poiché $p_I = 1_I$. Quindi $(I, p)$ è un limite.

Viceversa, sia $(L, p)$ un limite. La condizione di cono per $f = p_X \colon L \to X$ dà $p_X \circ p_L = p_X$ per ogni $X$. Quindi $p_L$ e $1_L$ sono entrambi morfismi di coni da $(L, p)$ a sé stesso, e $p_L = 1_L$. Ora sia $f \colon L \to X$ un morfismo qualsiasi. La condizione di cono dà $f = f \circ p_L = p_X$. Quindi $p_X$ è l'unico morfismo $L \to X$, e $L$ è iniziale.
:::

::: solution exr:aft-free-ring
Sia $\kappa = \max(|T|, \aleph_0)$. Ogni elemento del sottoanello generato da $T$ è una somma finita di termini $\pm t_1 \cdots t_n$ con $t_i \in T$. Come nella @prop:aft-size-bound, ci sono al massimo $\kappa$ tali termini e al massimo $\kappa$ somme finite di essi, per il @thm:crd-hessenberg e il @thm:crd-union-bound.

La categoria $\mathsf{CRing}$ è completa: i prodotti si prendono in ogni coordinata, e l'equalizzatore di $f, g \colon R \to R'$ è il sottoanello $\{ r : f(r) = g(r) \}$. Il funtore dimenticante conserva questi prodotti ed equalizzatori, e quindi tutti i limiti. Un'applicazione $S \to R$ si fattorizza attraverso il sottoanello generato dalla sua immagine, e gli anelli sugli sottoinsiemi di un insieme di cardinalità $\max(|S|, \aleph_0)$ formano un insieme delle soluzioni. Quindi il funtore dimenticante ha un aggiunto sinistro. Manda $S$ nell'anello dei polinomi $\mathbb{Z}[S]$, che ha la stessa proprietà universale, per il @thm:adj-unique.
:::

::: solution exr:aft-monoid-complete
Un prodotto di copie dell'oggetto $\ast$ indicizzato da un insieme $I$ è l'oggetto $\ast$ con proiezioni $p_i$ per $i \in I$, tale che $m \mapsto (p_i \circ m)_i$ sia una biiezione $M \to M^I$. Per $M$ finito con $|M| \ge 2$ e $|I| = 2$, ciò darebbe $|M| = |M|^2$, il che è falso. Per $M$ infinito e $|I| = |M|$, ciò darebbe $|M| = |M|^{|M|} \ge 2^{|M|}$, il che contraddice il @thm:cantor-power-set. In ogni caso $M$ non è completa, come prevede il @thm:aft-freyd-preorder, poiché $M$ è piccola e non è un preordine.
:::

::: solution exr:aft-ab-solution-set
Una coppia in $\Sigma$ è una copia $(H_0, f_0)$ di $(\mathbb{Z}, a \mapsto 1)$, con gli elementi di $\mathbb{Z}$ spostati in $\mathbb{N}$ tramite una biiezione. La componente di $p(a)$ in $(H_0, f_0)$ ha ordine infinito. Quindi $p(a)$ ha ordine infinito, e $n \mapsto n \, p(a)$ è un isomorfismo $\mathbb{Z} \to \langle p(a) \rangle$. Questo è coerente con il @thm:adj-unique, poiché $(\mathbb{Z}, 1)$ è il gruppo abeliano libero su un elemento.
:::

::: solution exr:aft-chaus-epi
Supponiamo che $f$ non sia suriettiva, e sia $y \in L \setminus f(K)$. L'insieme $f(K)$ è compatto, quindi è chiuso (@thm:tcpt-compact-closed). Poiché $L$ è normale, il lemma di Urysohn dà $h \colon L \to [0, 1]$ con $h = 0$ su $f(K)$ e $h(y) = 1$. Sia $k$ l'applicazione costante $0$. Allora $h \circ f = k \circ f$, ma $h \ne k$, una contraddizione.
:::

::: solution exr:aft-commuting-pairs
La relazione $ab = ba$ vale in un prodotto o in un sottogruppo esattamente quando vale in ogni fattore o nel gruppo intero. Quindi $H$ conserva prodotti ed equalizzatori, e quindi tutti i limiti. Una coppia $(a, b)$ appartiene al sottogruppo numerabile $\langle a, b \rangle$, quindi le coppie che commutano in gruppi su sottoinsiemi di $\mathbb{N}$ danno l'insieme del @thm:aft-representable. Quindi $H$ è rappresentabile. Il gruppo rappresentante è $\mathbb{Z}^2$ con l'elemento universale $(e_1, e_2)$: per $a$ e $b$ che commutano, l'applicazione $(m, n) \mapsto a^m b^n$ è l'unico omomorfismo con $e_1 \mapsto a$ e $e_2 \mapsto b$.
:::

::: solution exr:aft-weakly-terminal
Un insieme $W$ è debolmente terminale in $\mathcal{C}$ quando è debolmente iniziale in $\mathcal{C}^{\mathrm{op}}$, e $\mathcal{C}$ è cocompleta quando $\mathcal{C}^{\mathrm{op}}$ è completa. Quindi il @thm:aft-initial per $\mathcal{C}^{\mathrm{op}}$ dà l'enunciato duale. Il duale del @thm:aft-general recita: sia $\mathcal{C}$ cocompleta e $F \colon \mathcal{C} \to \mathcal{D}$ un funtore. Allora $F$ ha un aggiunto destro esattamente quando $F$ conserva i colimiti e ogni oggetto $Y$ di $\mathcal{D}$ ha un insieme di morfismi $g_i \colon F(A_i) \to Y$ attraverso i quali ogni $g \colon F(X) \to Y$ si fattorizza come $g = g_i \circ F(h)$.

Per $U \colon \mathsf{Top} \to \mathsf{Set}$, $\mathsf{Top}$ è cocompleta e $U$ conserva i colimiti, per il @thm:lim-top. Sia $g \colon U(X) \to S$. Dai a $g(X)$ la topologia finale di $g$. Allora $g$ è un'applicazione continua $X \to g(X)$ seguita dall'inclusione $g(X) \to S$. Quindi gli spazi sui sottoinsiemi di $S$, con le loro inclusioni, formano l'insieme delle soluzioni duale. L'aggiunto destro manda $S$ in $S$ con la topologia indiscreta, poiché ogni applicazione in uno spazio indiscreto è continua.
:::

::: solution exr:aft-small-cocomplete
Se $\mathcal{C}$ è piccola e cocompleta, allora $\mathcal{C}^{\mathrm{op}}$ è piccola e completa, e quindi un preordine per il @thm:aft-freyd-preorder. Allora $\mathcal{C}$ è un preordine.

Una categoria piccola completa o cocompleta è un preordine. In un preordine, i limiti sono estremi inferiori e i colimiti sono estremi superiori. Se ogni sottoinsieme ha un estremo inferiore, allora l'estremo inferiore dei maggioranti di $S$ è l'estremo superiore di $S$, e viceversa. Quindi completa e cocompleta coincidono. Identificando gli oggetti isomorfi si ottiene un insieme parzialmente ordinato equivalente, che è un reticolo completo per la @prop:lim-complete-lattice.
:::

::: solution exr:aft-haus-reflective
Un prodotto di spazi di Hausdorff è di Hausdorff, come nella dimostrazione della @prop:aft-compact-complete, e un sottospazio di uno spazio di Hausdorff è di Hausdorff. Quindi i prodotti e gli equalizzatori di $\mathsf{Top}$ di spazi di Hausdorff appartengono a $\mathsf{Haus}$. Per il @thm:lim-products-equalizers, $\mathsf{Haus}$ è completa, e l'inclusione conserva i limiti. Un'applicazione $f \colon X \to Y$ in uno spazio di Hausdorff si fattorizza attraverso $f(X)$ con la topologia indotta, uno spazio di Hausdorff con al massimo $|X|$ punti. Quindi gli spazi di Hausdorff sui sottoinsiemi di $X$ formano un insieme delle soluzioni, e il @thm:aft-general si applica.

Per la retta $L$ con due origini $0'$ e $0''$, sia $q \colon L \to \mathbb{R}$ che li identifica. Sia $f \colon L \to Y$ con $Y$ di Hausdorff. La successione $1/n$ converge sia a $0'$ sia a $0''$, quindi $f(1/n)$ converge a $f(0')$ e a $f(0'')$. I limiti sono unici in uno spazio di Hausdorff, quindi $f(0') = f(0'')$, e $f = \bar f \circ q$ per un'unica applicazione $\bar f$. L'applicazione $q$ è un'applicazione quoziente, quindi $\bar f$ è continua. Quindi il riflesso di $L$ è $\mathbb{R}$.
:::

::: solution exr:aft-ab-coseparator
Se $a$ ha ordine $n$, manda $a$ in $1/n$; se $a$ ha ordine infinito, manda $a$ in $1/2$. Questo dà $\varphi \colon \langle a \rangle \to \mathbb{Q}/\mathbb{Z}$ con $\varphi(a) \ne 0$. Considera le coppie $(B, \psi)$ formate da un sottogruppo $B \supseteq \langle a \rangle$ e di un'estensione $\psi$ di $\varphi$, ordinate per estensione. Una catena ha la sua unione come maggiorante, quindi il lemma di Zorn dà una coppia massimale $(B, \psi)$.

Supponiamo che $x \in A \setminus B$. Se nessun multiplo $k x$ con $k \ge 1$ appartiene a $B$, estendi $\psi$ ponendo $\psi(b + kx) = \psi(b)$. Altrimenti sia $n \ge 1$ il più piccolo tale che $n x \in B$, scegli $c$ con $n c = \psi(n x)$ e poni $\psi(b + kx) = \psi(b) + k c$. Se $b + kx = b' + k'x$, allora $(k - k') x \in B$, quindi $n$ divide $k - k'$. Allora $\psi(b' - b) = \psi((k - k') x) = ((k - k')/n) \, n c = (k - k') c$, dunque l'estensione è ben definita. Entrambi i casi contraddicono la massimalità, quindi $B = A$.

Ora sia $f \ne g \colon X \to A$, con $a = f(y) - g(y) \ne 0$. L'estensione $\psi$ di $\varphi$ ha $\psi(f(y)) - \psi(g(y)) = \psi(a) \ne 0$. Quindi $\mathbb{Q}/\mathbb{Z}$ è un coseparatore. La categoria $\mathsf{Ab}$ è completa, è ben potenziata poiché i suoi sottooggetti sono sottogruppi, e il suo funtore dimenticante conserva i limiti. Quindi il @thm:aft-special dà un aggiunto sinistro.
:::

::: solution exr:aft-cocomplete
I limiti di $\mathcal{A}^J$ sono calcolati in ogni oggetto di $J$, poiché un cono sopra un diagramma di funtori è una famiglia di coni, uno in ogni $j$. Quindi $\mathcal{A}^J$ è completa. Poiché $\Delta(L)(j) = L$ per ogni $j$, $\Delta$ manda un limite in una famiglia di limiti, quindi conserva i limiti. Per il @thm:aft-special, $\Delta$ ha un aggiunto sinistro $\operatorname{colim}$. La biiezione $\mathcal{A}(\operatorname{colim} D, X) \cong \mathcal{A}^J(D, \Delta X)$ dice che $\operatorname{colim} D$ è un colimite di $D$. Quindi $\mathcal{A}$ è cocompleta.

Per $\mathsf{CHaus}$, con il coseparatore $[0, 1]$, tutti i colimiti esistono. Un coprodotto dei punti indicizzato da un insieme $I$ è un oggetto $K$ con $\mathsf{CHaus}(K, Y) \cong Y^I$. Le applicazioni $I \to Y$ sono le applicazioni continue dallo spazio discreto $I$, quindi $K = \beta I$. Per $I$ infinito, questo non è il coprodotto $I$ in $\mathsf{Top}$, che non è compatto.
:::

::: solution exr:aft-regular-open
Sia $C_n = \{x : x_n = 1\}$. Un insieme aperto della base fissa un numero finito di coordinate, quindi è un'intersezione finita di insiemi $C_n$ e dei loro complementi. Ciascuno di questi è aperto e chiuso, e quindi regolare. In $\operatorname{RO}(C)$ l'estremo inferiore di due insiemi aperti regolari è la loro intersezione, e il complementare di un insieme aperto e chiuso è il suo complementare insiemistico. Quindi ogni insieme aperto della base appartiene alla sottoalgebra completa generata dai $C_n$. Un insieme aperto regolare $V$ è l'unione degli insiemi aperti della base contenuti in esso, e quindi è il loro estremo superiore, l'interno della chiusura di questa unione. Quindi i $C_n$ generano.

C'è una quantità numerabile di insiemi aperti della base, e ogni insieme aperto regolare è determinato dagli insiemi aperti della base contenuti in esso. Quindi $|\operatorname{RO}(C)| \le 2^{\aleph_0}$. Per l'altro limite, sia $D_n$ l'insieme aperto della base degli $x$ con $x_0 = \dots = x_{n-1} = 0$ e $x_n = 1$. Questi insiemi sono aperti e chiusi, e a due a due disgiunti. Per $A \subseteq \mathbb{N}$, sia $V_A$ l'estremo superiore dei $D_n$ con $n \in A$. Poiché $D_m$ è aperto e chiuso e disgiunto dagli altri $D_n$, $V_A \cap D_m$ è $D_m$ per $m \in A$ e vuoto altrimenti. Quindi $A \mapsto V_A$ è iniettiva, e $|\operatorname{RO}(C)| = 2^{\aleph_0}$.

Un'algebra di Boole completa libera su $\mathbb{N}$ avrebbe un'applicazione suriettiva su $\operatorname{RO}(C)$, come nella @sec:aft-question, quindi avrebbe almeno $2^{\aleph_0}$ elementi. Questa non è una contraddizione. Il @thm:aft-gaifman-hales dà algebre di Boole complete generate da un insieme numerabile e grandi quanto si vuole, e una libera avrebbe un'applicazione suriettiva su ognuna di esse.
:::

::: solution exr:aft-compute
1. I divisori sono $1, 2, 3, 4, 6, 12$ per $Q$ e $1, 2, 3, 6$ per $P$. L'applicazione è $G = (1, 2, 3, 2, 6, 6)$. L'estremo inferiore per divisibilità è il massimo comun divisore, e $\gcd(\gcd(a, b), 6) = \gcd(\gcd(a, 6), \gcd(b, 6))$. L'estremo inferiore vuoto $12$ va in $6$, il elemento massimo di $P$. Quindi `PreservesMeets` restituisce vero. I programmi memorizzano gli elementi di un insieme parzialmente ordinato tramite i loro indici $0, 1, \dots$ in questa lista, quindi contengono $G$ come $(0, 1, 2, 1, 3, 3)$.
2. Per $x \mid 6$, $x$ divide $\gcd(y, 6)$ esattamente quando $x$ divide $y$. Quindi la categoria comma di $x$ è l'insieme dei multipli di $x$ in $Q$, e il suo estremo inferiore è $x$. Quindi $F(x) = x$, l'inclusione di $P$ in $Q$. Negli indici dei programmi, sia `LeftAdjoint` sia `galois.LeftAdjoint` restituiscono $(0, 1, 2, 4)$.
3. La prima lista ha i $17$ sottogruppi ciclici di $S_4$: il gruppo banale, $9$ di ordine $2$, $4$ di ordine $3$ e $3$ di ordine $4$. La seconda lista ha tutti i $30$ sottogruppi di $S_4$, poiché ciascuno di essi è generato da due elementi. Delle $576$ applicazioni, $216$ generano $S_4$.
:::

::: solution exr:aft-lean
Il primo enunciato è il teorema generale del funtore aggiunto. Il secondo è il suo viceversa, che prende l'unità come insieme delle soluzioni con un elemento:

```lean
import Mathlib.CategoryTheory.Adjunction.AdjointFunctorTheorems
open CategoryTheory Limits

universe v u u'

example {C : Type u} [Category.{v} C] {D : Type u'} [Category.{v} D]
    [HasLimits D] (G : D ⥤ C) [PreservesLimits G]
    (hG : SolutionSetCondition.{v} G) : G.IsRightAdjoint :=
  isRightAdjoint_of_preservesLimits_of_solutionSetCondition G hG

example {C : Type u} [Category.{v} C] {D : Type u'} [Category.{v} D]
    (G : D ⥤ C) [G.IsRightAdjoint] : SolutionSetCondition.{v} G :=
  solutionSetCondition_of_isRightAdjoint G
```

Il teorema richiede anche `LocallySmall.{v} D`, che Lean trova come istanza `locallySmall_self`, poiché i morfismi di `D` appartengono a `Type v`.
:::
