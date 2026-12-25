---
title: Prodotti e coprodotti
source: content/F6-category-theory/05-limits/01-lim-products.md
source_hash: "997f87fd"
translator: agent
reviewed_by: ""
---

Le proprietà universali più semplici riguardano un oggetto, oppure due oggetti affiancati. Questa sezione le nomina in una categoria generale e le trova negli insiemi, nei gruppi, negli anelli, negli spazi vettoriali, negli spazi e negli insiemi parzialmente ordinati. In ogni caso l'oggetto è unico a meno di un unico isomorfismo, e la dimostrazione è la stessa in tutti i casi.

## Oggetti terminali e iniziali

Il Capitolo 3 ha incontrato questi oggetti di sfuggita (@sec:eqv-invariance). Ecco la loro definizione.

::: definition def:lim-terminal (Oggetti terminali e iniziali)
Sia $\mathcal{C}$ una categoria. Un oggetto $T$ di $\mathcal{C}$ è un **oggetto terminale** quando ogni oggetto $X$ ha esattamente un morfismo $X \to T$. Un oggetto $I$ è un **oggetto iniziale** quando ogni oggetto $X$ ha esattamente un morfismo $I \to X$.
:::

::: lean def:lim-terminal
:::

Un oggetto iniziale di $\mathcal{C}$ è un oggetto terminale di $\mathcal{C}^{\mathrm{op}}$. Quindi ogni enunciato sugli oggetti terminali dà un enunciato sugli oggetti iniziali, per il principio di dualità (@thm:cat-duality).

::: example ex:lim-terminal (Oggetti terminali e iniziali)
1. *Insiemi.* Ogni insieme $\{\ast\}$ con un solo elemento è terminale in $\mathsf{Set}$, poiché l'unica applicazione $X \to \{\ast\}$ è costante. L'insieme vuoto è iniziale, poiché l'unica applicazione $\varnothing \to X$ è quella vuota.
2. *Gruppi.* Il gruppo banale $\{1\}$ è terminale e iniziale in $\mathsf{Grp}$. Un omomorfismo $\{1\} \to G$ deve mandare $1$ in $1$. Lo spazio nullo è terminale e iniziale in $\mathsf{Vect}_K$ nello stesso modo.
3. *Anelli.* L'anello nullo $\{0\}$ è terminale in $\mathsf{Ring}$. L'anello $\mathbb{Z}$ è iniziale: un omomorfismo $\mathbb{Z} \to R$ manda $1$ in $1$, quindi manda $n$ in $n \cdot 1$.
4. *Spazi.* Un punto è terminale in $\mathsf{Top}$, e lo spazio vuoto è iniziale.
5. *Insiemi parzialmente ordinati.* Nella categoria di un insieme parzialmente ordinato c'è al massimo un morfismo tra due oggetti. Quindi $x$ è terminale esattamente quando $y \le x$ per ogni $y$, cioè quando $x$ è l'elemento massimo. Un oggetto iniziale è un elemento minimo. L'insieme parzialmente ordinato $\mathbb{Z}$ non ha né l'uno né l'altro.
:::

::: proposition prop:lim-terminal-unique (Gli oggetti terminali sono unici)
Siano $T$ e $T'$ oggetti terminali di una categoria. Esiste esattamente un morfismo $T \to T'$, ed è un isomorfismo. Lo stesso vale per due oggetti iniziali.
:::

::: proof
Siano $f \colon T \to T'$ e $g \colon T' \to T$ gli unici morfismi. Allora $g \circ f$ e $1_T$ sono entrambi morfismi $T \to T$. Poiché $T$ è terminale esiste un solo tale morfismo, quindi $g \circ f = 1_T$. Allo stesso modo $f \circ g = 1_{T'}$. Quindi $f$ è un isomorfismo, ed è l'unico morfismo $T \to T'$. Il caso degli oggetti iniziali è l'enunciato duale.
:::

::: lean prop:lim-terminal-unique
:::

## Prodotti

Il prodotto di due insiemi è dotato delle sue due proiezioni, e un'applicazione a valori nel prodotto è una coppia di applicazioni. La definizione conserva questa proprietà ed elimina gli elementi.

::: definition def:lim-product (Prodotto e coprodotto)
Sia $\mathcal{C}$ una categoria e sia $(X_i)_{i \in I}$ una famiglia di oggetti indicizzata da un insieme $I$. Un **prodotto categorico** della famiglia è un oggetto $P$ con morfismi $p_i \colon P \to X_i$, le proiezioni, tale che valga quanto segue. Per ogni oggetto $T$ e ogni famiglia di morfismi $f_i \colon T \to X_i$, esiste esattamente un morfismo $u \colon T \to P$ con $p_i \circ u = f_i$ per ogni $i$.

Un **coprodotto** della famiglia è un oggetto $S$ con morfismi $\iota_i \colon X_i \to S$, le inclusioni, tale che per ogni famiglia $f_i \colon X_i \to T$ esista esattamente un $v \colon S \to T$ con $v \circ \iota_i = f_i$ per ogni $i$.
:::

::: lean def:lim-product
:::

Scriviamo $\prod_i X_i$ per un prodotto e $\coprod_i X_i$ per un coprodotto. Per due oggetti scriviamo $X \times Y$ e $X \sqcup Y$. Il morfismo $u$ per una coppia $f$, $g$ è $\langle f, g \rangle \colon T \to X \times Y$, e il morfismo $v$ è $[f, g] \colon X \sqcup Y \to T$. Un coprodotto in $\mathcal{C}$ è un prodotto in $\mathcal{C}^{\mathrm{op}}$.

Il prodotto della famiglia vuota è un oggetto $P$ con esattamente un morfismo da ogni $T$, poiché la famiglia degli $f_i$ è vuota. Dunque è un oggetto terminale. Allo stesso modo, il coprodotto della famiglia vuota è un oggetto iniziale. Due prodotti della stessa famiglia sono isomorfi per esattamente un isomorfismo che rispetta le proiezioni. La dimostrazione è quella della @prop:lim-terminal-unique, e la @sec:lim-general la dimostra per tutti i limiti in una volta sola.

La @fig:lim-product disegna la proprietà per due insiemi.

::: figure fig:lim-product {fig=f6-lim-product width=0.85}
Il prodotto di due insiemi. A sinistra: due applicazioni $f \colon T \to X$ e $g \colon T \to Y$ si fattorizzano attraverso le proiezioni $p_1$ e $p_2$ per esattamente un'applicazione $\langle f, g \rangle$, tratteggiata. A destra: $X = \{a, b\}$, $Y = \{1, 2, 3\}$, e $X \times Y$ come una griglia di sei punti, con $p_1$ e $p_2$ lette dalle colonne e dalle righe. Il programma verifica la proprietà per questi due insiemi e ogni insieme $T$ con al massimo tre elementi. Verifica anche che un insieme di sei elementi con altre applicazioni in $X$ e $Y$ non supera la verifica.
:::

::: example ex:lim-products (Prodotti in sei categorie)
1. *Insiemi.* Il prodotto cartesiano $X \times Y$ con le due proiezioni è un prodotto in $\mathsf{Set}$. Per $f \colon T \to X$ e $g \colon T \to Y$, l'applicazione $u(t) = (f(t), g(t))$ soddisfa $p_1 \circ u = f$ e $p_2 \circ u = g$. È l'unica, poiché queste equazioni fissano entrambe le coordinate di $u(t)$. La stessa dimostrazione funziona per una famiglia, con $\prod_i X_i$ l'insieme delle famiglie $(x_i)_{i \in I}$.
2. *Gruppi.* Il [[direct-product|prodotto diretto]] $G \times H$ (@def:sdp-direct-product) è un prodotto in $\mathsf{Grp}$. Le proiezioni sono omomorfismi. Per omomorfismi $f$ e $g$, l'applicazione $\langle f, g \rangle$ di insiemi è un omomorfismo, poiché $(f(st), g(st)) = (f(s), g(s)) (f(t), g(t))$. È l'unico, poiché è l'unica applicazione di insiemi.
3. *Anelli.* L'[[product-ring|anello prodotto]] $R \times S$ (@def:rcrt-product-ring) è un prodotto in $\mathsf{Ring}$, con la stessa dimostrazione. Il suo elemento identità è $(1, 1)$, e $\langle f, g \rangle$ lo manda in $1$.
4. *Spazi vettoriali.* Lo spazio $V \times W$ delle coppie, con le operazioni per coordinate, è un prodotto in $\mathsf{Vect}_K$, ancora con $\langle f, g \rangle (t) = (f(t), g(t))$.
5. *Spazi topologici.* L'insieme $X \times Y$ con la [[product-topology|topologia prodotto]] è un prodotto in $\mathsf{Top}$. Le proiezioni sono continue, e un'applicazione in $X \times Y$ è continua esattamente quando lo sono entrambe le componenti (@thm:spq-product-universal). La topologia scatola su un prodotto infinito (@def:spq-box) rende comunque continue le proiezioni, ma non soddisfa la proprietà: l'applicazione diagonale $\mathbb{R} \to \mathbb{R}^{\mathbb{N}}$ ha componenti continue e non è continua per quella topologia.
6. *Insiemi parzialmente ordinati.* In un insieme parzialmente ordinato, una coppia di morfismi $t \to x$ e $t \to y$ dice che $t$ è un minorante di $x$ e $y$. Quindi un prodotto di $x$ e $y$ è un minorante $p$ con $t \le p$ per ogni minorante $t$. È il estremo inferiore $x \wedge y$. Nei divisori di $12$ con la divisibilità (@ex:cat-divisors), il prodotto di $4$ e $6$ è $\gcd(4, 6) = 2$.
:::

Nei primi cinque casi, l'insieme sottostante del prodotto è il prodotto degli insiemi sottostanti. La @sec:lim-preservation spiega questo schema. Un prodotto può non esistere. L'insieme parzialmente ordinato $\{0, 1\}$ senza ordine tra $0$ e $1$ non ha prodotto di $0$ e $1$, poiché non hanno un minorante. La @sec:lim-construction mostra che la categoria dei campi non ha prodotto di $\mathbb{F}_2$ e $\mathbb{F}_3$.

## Coprodotti

I coprodotti sono la nozione duale, e variano di più da una categoria all'altra.

::: example ex:lim-coproducts (Coprodotti in cinque categorie)
1. *Insiemi.* L'unione disgiunta $X \sqcup Y = (X \times \{1\}) \cup (Y \times \{2\})$, con $\iota_1(x) = (x, 1)$ e $\iota_2(y) = (y, 2)$, è un coprodotto in $\mathsf{Set}$. Per $f \colon X \to T$ e $g \colon Y \to T$, l'applicazione $[f, g]$ è $f$ sulla prima copia e $g$ sulla seconda, e le equazioni $v \circ \iota_1 = f$ e $v \circ \iota_2 = g$ fissano $v$ su ogni copia. Un insieme di $2$ elementi e un insieme di $3$ elementi hanno un coprodotto di $5$ elementi e un prodotto di $6$.
2. *Gruppi abeliani.* La somma diretta $A \oplus B$, che è il gruppo $A \times B$, con $\iota_1(a) = (a, 0)$ e $\iota_2(b) = (0, b)$, è un coprodotto in $\mathsf{Ab}$. Per omomorfismi $f \colon A \to C$ e $g \colon B \to C$, l'applicazione $[f, g](a, b) = f(a) + g(b)$ è un omomorfismo, poiché $C$ è abeliano. È l'unico, poiché $(a, b) = \iota_1(a) + \iota_2(b)$. La somma diretta di spazi vettoriali è un coprodotto in $\mathsf{Vect}_K$ nello stesso modo.
3. *Gruppi.* Siano $G$ e $H$ gruppi. Il loro prodotto libero $G \ast H$ è il gruppo con la presentazione (@def:pres-presentation) i cui generatori sono gli elementi di $G \sqcup H$, e le cui relazioni provengono dai prodotti di $G$ e di $H$. Sono $[g][g'] = [g g']$ per $g, g' \in G$, e analogamente per $H$. Le applicazioni $\iota_1(g) = [g]$ e $\iota_2(h) = [h]$ sono omomorfismi, per queste relazioni. Siano $\varphi \colon G \to K$ e $\psi \colon H \to K$ omomorfismi. Manda $[x]$ in $\varphi(x)$ per $x \in G$ e $[y]$ in $\psi(y)$ per $y \in H$. Questa applicazione tra generatori rispetta le relazioni, poiché $\varphi$ e $\psi$ sono omomorfismi. Quindi il teorema di von Dyck (@thm:pres-dyck) dà esattamente un omomorfismo $[\varphi, \psi]$ che la estende. Quindi $G \ast H$ è un coprodotto in $\mathsf{Grp}$.
4. *Spazi topologici.* L'unione disgiunta $X \sqcup Y$ con la [[final-topology|topologia finale]] delle due inclusioni è un coprodotto in $\mathsf{Top}$. Un'applicazione uscente da esso è continua esattamente quando lo sono le sue due restrizioni (@thm:tmap-final-universal).
5. *Insiemi parzialmente ordinati.* Dualmente rispetto ai prodotti, un coprodotto di $x$ e $y$ in un insieme parzialmente ordinato è il [[least-upper-bound|estremo superiore]] $x \vee y$. Nei divisori di $12$ è il minimo comune multiplo.
:::

In $\mathsf{Grp}$ il prodotto e il coprodotto sono molto diversi. Il gruppo $\mathbb{Z} \times \mathbb{Z}$ è abeliano. Il gruppo $\mathbb{Z} \ast \mathbb{Z}$ è il gruppo libero su due generatori $a$ e $b$. Il motivo è che un omomorfismo da $\mathbb{Z} \ast \mathbb{Z}$ in $K$ è una coppia di elementi di $K$, e lo stesso vale per un omomorfismo dal gruppo libero su $a$ e $b$. Allora i due gruppi sono isomorfi per il @thm:yon-unique. Quindi $ab \ne ba$ in $\mathbb{Z} \ast \mathbb{Z}$. Il gruppo $\mathbb{Z}/2 \ast \mathbb{Z}/2$ è infinito, benché entrambi i fattori siano finiti. Facciamo agire $s(x) = -x$ e $t(x) = 1 - x$ su $\mathbb{Z}$. Entrambe hanno ordine $2$, quindi ciascuno dà un omomorfismo da $\mathbb{Z}/2$ al gruppo delle biiezioni di $\mathbb{Z}$, e $[s, t]$ è un omomorfismo da $\mathbb{Z}/2 \ast \mathbb{Z}/2$ in quel gruppo. L'immagine del prodotto dei due generatori è $s \circ t \colon x \mapsto x - 1$, che ha ordine infinito. Quindi il prodotto dei generatori ha ordine infinito anche in $\mathbb{Z}/2 \ast \mathbb{Z}/2$.

## Un oggetto, due ruoli

In $\mathsf{Ab}$ la somma diretta è un prodotto e un coprodotto, con lo stesso oggetto $A \times B$. La @fig:lim-coproduct lo disegna accanto all'unione disgiunta di insiemi.

::: figure fig:lim-coproduct {fig=f6-lim-coproduct width=0.9}
A sinistra: il coprodotto in $\mathsf{Set}$. Gli insiemi $X$ e $Y$ entrano in $X \sqcup Y$ tramite $\iota_1$ e $\iota_2$, e due applicazioni $f \colon X \to T$ e $g \colon Y \to T$ danno esattamente un'applicazione $[f, g]$, tratteggiata. A destra: in $\mathsf{Ab}$, la somma diretta $A \oplus B$ ha le inclusioni $\iota_1$, $\iota_2$ e le proiezioni $p_1$, $p_2$, quindi è un prodotto e un coprodotto. Il programma verifica la proprietà di $X \sqcup Y$ per $X = \{a, b\}$, $Y = \{1, 2, 3\}$ e ogni $T$ con al massimo tre elementi, e quella di $\mathbb{Z}/2 \oplus \mathbb{Z}/3$ per omomorfismi in $\mathbb{Z}/n$ con $n \le 6$. Verifica anche le equazioni $p_1 \iota_1 = 1$, $p_2 \iota_1 = 0$, $p_1 \iota_2 = 0$, $p_2 \iota_2 = 1$ e $\iota_1 p_1 + \iota_2 p_2 = 1$.
:::

Le equazioni nella @fig:lim-coproduct caratterizzano questo caso. Siano $A$, $B$ e $S$ gruppi abeliani, con omomorfismi $\iota_1 \colon A \to S$, $\iota_2 \colon B \to S$, $p_1 \colon S \to A$ e $p_2 \colon S \to B$. Supponiamo che $p_1 \iota_1 = 1_A$, $p_2 \iota_2 = 1_B$, $p_2 \iota_1 = 0$, $p_1 \iota_2 = 0$ e $\iota_1 p_1 + \iota_2 p_2 = 1_S$. Allora $(S, p_1, p_2)$ è un prodotto. Per $f \colon T \to A$ e $g \colon T \to B$, il morfismo $u = \iota_1 f + \iota_2 g$ soddisfa $p_1 u = f$ e $p_2 u = g$. Se $u'$ è un altro, allora $u' = (\iota_1 p_1 + \iota_2 p_2) u' = \iota_1 f + \iota_2 g = u$. La dimostrazione duale mostra che $(S, \iota_1, \iota_2)$ è un coprodotto. Il Capitolo 9 chiama un tale oggetto un biprodotto, ed è alla base delle categorie abeliane.

In $\mathsf{Set}$, $\mathsf{Grp}$ e $\mathsf{Top}$ il prodotto e il coprodotto differiscono. In $\mathsf{Ab}$ anche un prodotto infinito e un coprodotto infinito differiscono. Il coprodotto della famiglia $(\mathbb{Z})_{n \in \mathbb{N}}$ è il sottogruppo delle successioni con un numero finito di termini non nulli, e $[f_n]$ manda $(a_n)$ nella somma finita degli $f_n(a_n)$. Questo gruppo è numerabile, mentre il prodotto $\mathbb{Z}^{\mathbb{N}}$ non lo è, quindi i due non sono isomorfi.

::: check chk:lim-products
1. Trova gli oggetti terminali e iniziali della categoria di un insieme parzialmente ordinato con un elemento minimo e senza elemento massimo.
2. In $\mathsf{Set}$, scrivi l'applicazione $\langle f, g \rangle$ per $f(t) = t^2$ e $g(t) = t + 1$, da $\mathbb{Z}$ a $\mathbb{Z} \times \mathbb{Z}$.
3. Nei divisori di $12$, trova il prodotto e il coprodotto di $3$ e $4$.
:::
