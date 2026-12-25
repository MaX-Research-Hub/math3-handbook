---
title: Soluzioni
source: content/F6-category-theory/03-equivalences/solutions.md
source_hash: "4fa247e2"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:eqv-opening
1. Un morfismo da $2$ a $3$ è una matrice $3 \times 2$, con $6$ elementi in $K$, quindi ce ne sono $q^6$. Un'applicazione lineare $K^2 \to K^3$ è determinata dalle immagini dei due vettori standard, ciascuna delle quali è un vettore tra $q^3$, quindi anch'esse ce ne sono $q^6$. Questa è la biiezione della @prop:fnt-mat-vect.
2. Per esempio $\mathbb{R}^3$, i polinomi di grado minore di $3$ e le funzioni da un insieme con $3$ elementi a $\mathbb{R}$.
3. Gli oggetti $3$ e $-3$.
:::

::: answer chk:eqv-isomorphism
1. Sì: l'identità è il proprio inverso. Sì: se $G$ è un inverso di $F$ e $G'$ un inverso di $F'$, allora $G \circ G'$ è un inverso di $F' \circ F$.
2. Sì. L'applicazione $x \mapsto 1 - x$ è una biiezione con $x \le y$ in $P$ esattamente quando $1 - x \le 1 - y$ in $Q$, quindi è un isomorfismo di ordini.
3. Non è una biiezione sugli oggetti. Nessun gruppo abeliano è uguale a $S_3$, quindi $S_3$ non è nell'immagine, e la @prop:eqv-iso-bijective non vale.
:::

::: answer chk:eqv-equivalence
1. Le classi sono $\{0\}$ e $\{n, -n\}$ per $n \ge 1$, quindi $P/{\sim}$ è la catena $0 < 1 < 2 < \dots$, una copia di $(\mathbb{N}, \le)$. Sulla classe di $5$, $G$ è $5$ oppure $-5$.
2. La derivata manda $1$ in $0$ e $t$ in $1$. Quindi le colonne di $G(T)$ sono $(0, 0)$ e $(1, 0)$, e $G(T)$ è la matrice con righe $(0, 1)$ e $(0, 0)$.
3. Sia $(F, G, \eta, \varepsilon)$ un'equivalenza da $\mathcal{C}$ a un gruppoide $\mathcal{D}$ e sia $f \colon X \to X'$ un morfismo di $\mathcal{C}$. Allora $F(f)$ è un isomorfismo, quindi lo è anche $G(F(f))$ per la @prop:fnt-preserves-iso. Per la naturalità, $f = \eta_{X'}^{-1} \circ G(F(f)) \circ \eta_X$, un composto di isomorfismi.
:::

::: answer chk:eqv-criterion
1. No: i gruppi non sono vuoti, quindi l'insieme vuoto non è isomorfo all'insieme sottostante di un gruppo. No nemmeno per i gruppi. Il gruppo libero sull'insieme vuoto è banale, e un gruppo libero su un insieme non vuoto ha un omomorfismo suriettivo su $\mathbb{Z}$, che manda ogni generatore in $1$, quindi è infinito. Perciò $\mathbb{Z}/2$ non è isomorfo a un gruppo libero. Nessun dei due funtori raggiunge ogni oggetto a meno di isomorfismo, quindi nessuno dei due è un'equivalenza.
2. No. L'inclusione è pienamente fedele, ma $\mathbb{Z}$ non è isomorfo a un gruppo finito, quindi non tutti i gruppi abeliani sono isomorfi a un oggetto della sottocategoria.
3. Gli insiemi Hom di $\mathcal{D}'$ sono quelli di $\mathcal{D}$, quindi $F$ è ancora pienamente fedele come funtore verso $\mathcal{D}'$. Ogni oggetto di $\mathcal{D}'$ è isomorfo a un qualche $F(X)$, per definizione di $\mathcal{D}'$, e l'isomorfismo sta in $\mathcal{D}'$ poiché la sottocategoria è piena. Ora applica il @thm:eqv-criterion.
:::

::: answer chk:eqv-skeleton
1. I gruppi di ordine al massimo $4$ a meno di isomorfismo sono il gruppo banale, $\mathbb{Z}/2$, $\mathbb{Z}/3$, $\mathbb{Z}/4$ e $\mathbb{Z}/2 \times \mathbb{Z}/2$. Uno scheletro è la sottocategoria piena su questi $5$ gruppi.
2. Sì. Ha un solo oggetto, quindi due qualsiasi dei suoi oggetti sono uguali.
3. Gli oggetti $a$ e $b$ sono isomorfi, poiché i morfismi $a \to b$ e $b \to a$ si compongono negli unici morfismi $a \to a$ e $b \to b$, le identità. Quindi la sottocategoria piena sull'unico oggetto $a$ è uno scheletro. È la categoria $\mathsf{1}$.
:::

::: answer chk:eqv-duality
1. Il duale di un'applicazione lineare iniettiva è suriettiva, e il duale dello spazio nullo è lo spazio nullo. Nel linguaggio della @prop:eqv-preserves, un'equivalenza duale scambia monomorfismi ed epimorfismi.
2. Gli omomorfismi $\mathcal{P}(\{1, 2\}) \to \mathcal{P}(\{1, 2, 3\})$ sono le controimmagini delle applicazioni $\{1, 2, 3\} \to \{1, 2\}$, quindi ce ne sono $2^3 = 8$. Nella direzione opposta ce ne sono $3^2 = 9$.
3. L'algebra di Boole con $2$ elementi è $\mathcal{P}$ di un insieme con un elemento. Quella con $1$ elemento, dove $0 = 1$, è $\mathcal{P}(\varnothing)$.
:::

::: answer chk:eqv-invariance
1. Sì: l'applicazione vuota è l'unica applicazione da $\varnothing$ a un insieme. Nello scheletro è l'oggetto $0$, l'insieme vuoto $\{0, \dots, -1\}$. In $\mathsf{FinBool}$ è $\mathcal{P}(\varnothing)$, l'algebra con un elemento. Un'equivalenza duale inverte le frecce, quindi questa algebra è terminale: ogni algebra di Boole ha esattamente un omomorfismo verso di essa.
2. Sì. Il suo scheletro ha un oggetto per ogni numero naturale, e ogni insieme Hom è un insieme, quindi lo scheletro è piccolo. Per il @thm:eqv-skeleton, $\mathsf{FinSet}$ gli è equivalente.
3. Il numero degli oggetti, oppure l'essere scheletrica. La categoria $\mathsf{1}$ e la categoria con due oggetti e un morfismo tra due qualsiasi di essi sono equivalenti, e differiscono in entrambi questi punti.
:::

## Esercizi

::: solution exr:eqv-exponent-two
Uno spazio vettoriale su $\mathbb{F}_2$ soddisfa $0 \cdot a = 0$ e $1 \cdot a = a$, quindi la moltiplicazione scalare è determinata dal gruppo. Questa moltiplicazione soddisfa gli assiomi: l'unico caso da verificare è $(1 + 1) a = a + a = 0 = 0 \cdot a$, che vale poiché $a + a = 0$. Quindi il passo da questi gruppi agli spazi su $\mathbb{F}_2$ è una biiezione sugli oggetti, con l'applicazione che dimentica la struttura come inversa. Un omomorfismo $f$ soddisfa $f(0 \cdot a) = 0$ e $f(1 \cdot a) = f(a)$, quindi è lineare, e un'applicazione lineare è un omomorfismo. Gli insiemi Hom coincidono, e la @prop:eqv-iso-bijective dà l'isomorfismo.
:::

::: solution exr:eqv-two-one
Un funtore $\mathsf{1} \to \mathsf{2}$ raggiunge un solo oggetto, $0$ oppure $1$. L'altro oggetto non gli è isomorfo, poiché $\mathsf{2}$ non ha morfismi $1 \to 0$. Quindi il funtore non soddisfa la seconda condizione del @thm:eqv-criterion. Un funtore $\mathsf{2} \to \mathsf{1}$ manda l'insieme Hom vuoto $\mathsf{2}(1, 0)$ nell'insieme Hom di $\mathsf{1}$, che ha un elemento. Quindi non è pieno. Per il @thm:eqv-criterion nessuno dei due funtori è un'equivalenza. Un'altra dimostrazione: entrambe le categorie sono scheletriche, quindi un'equivalenza sarebbe un isomorfismo per l'@exr:eqv-skeletons-iso, ma hanno un numero diverso di oggetti.
:::

::: solution exr:eqv-preorder-skeleton
Ogni $a$ divide $a$, e se $a$ divide $b$ e $b$ divide $c$, allora $a$ divide $c$. Quindi la divisibilità è un preordine. Due interi si dividono esattamente quando $b = \pm a$, quindi le classi sono $\{0\}$ e $\{n, -n\}$ per $n \ge 1$. La sottocategoria piena su $0, 1, 2, \dots$ è uno scheletro: i numeri naturali ordinati per divisibilità. Ogni intero divide $0$, quindi $0$ è l'elemento massimo, e $1$ è quello minimo.
:::

::: solution exr:eqv-initial
In $\mathrm{Mat}_K$, l'oggetto $0$ ha esattamente un morfismo $0 \to m$, la matrice vuota $m \times 0$, ed esattamente un morfismo $m \to 0$, la matrice vuota $0 \times m$. Quindi $0$ è iniziale e terminale, ed è l'unico oggetto con questa proprietà, poiché $\mathrm{Mat}_K$ è scheletrica. In $\mathsf{FinVect}_K$, gli spazi nulli sono iniziali e terminali: un'applicazione lineare da uno spazio nullo manda $0$ in $0$, e l'unica applicazione verso uno spazio nullo è l'applicazione nulla. Uno spazio $V \ne 0$ non lo è, poiché ha almeno due applicazioni $V \to V$ e almeno due applicazioni $K \to V$. Il funtore $M$ manda $0$ in $K^0$, uno spazio nullo.
:::

::: solution exr:eqv-group-categories
Un isomorfismo $\varphi \colon G \to H$ dà un funtore $\mathsf{B}G \to \mathsf{B}H$ che è un isomorfismo di categorie, quindi le categorie sono equivalenti. Viceversa, entrambe le categorie hanno un solo oggetto, quindi sono scheletriche, e un'equivalenza tra loro è un isomorfismo di categorie per l'@exr:eqv-skeletons-iso. Un isomorfismo $\mathsf{B}G \to \mathsf{B}H$ è una biiezione $G \to H$ che conserva i prodotti e l'identità, cioè un isomorfismo di gruppi.
:::

::: solution exr:eqv-opposite-equivalence
1. Sia $(F, G, \eta, \varepsilon)$ un'equivalenza. I funtori $F^{\mathrm{op}}$ e $G^{\mathrm{op}}$ agiscono come $F$ e $G$ sugli oggetti e sui morfismi. Le componenti $\eta_X^{-1} \colon G(F(X)) \to X$ di $\mathcal{C}$ sono morfismi $X \to G(F(X))$ di $\mathcal{C}^{\mathrm{op}}$, e i loro quadrati di naturalità sono i quadrati di $\eta$ letti al contrario. Quindi $\eta^{-1}$ dà l'isomorfismo naturale $1 \Rightarrow G^{\mathrm{op}} \circ F^{\mathrm{op}}$, e nello stesso modo $\varepsilon^{-1}$ dà l'altro.
2. L'applicazione $n \mapsto -n$ è una biiezione con $m \le n$ esattamente quando $-n \le -m$, quindi è un isomorfismo $(\mathbb{Z}, \le) \to (\mathbb{Z}, \le)^{\mathrm{op}}$.
3. In $(\mathbb{N}, \le)$ l'oggetto $0$ è iniziale, poiché $0 \le n$ per ogni $n$. Nell'ordine opposto un oggetto iniziale sarebbe un elemento massimo di $\mathbb{N}$, e non ce n'è nessuno. Per la @prop:eqv-preserves un'equivalenza conserva gli oggetti iniziali, quindi i due ordini non sono equivalenti.
:::

::: solution exr:eqv-polynomials
1. Lo spazio $P_n$ ha la base $1, t, \dots, t^{n-1}$, quindi ha dimensione $n$. Perciò gli spazi $P_n$ non sono isomorfi tra loro, e ogni spazio di dimensione finita $n$ è isomorfo a $P_n$. La sottocategoria piena è uno scheletro.
2. Manda $n$ in $P_n$ e una matrice $A$ di tipo $m \times n$ nell'applicazione lineare $P_n \to P_m$ la cui matrice nelle basi scelte è $A$. Questo è un funtore, poiché la matrice di un composto è il prodotto. È una biiezione sugli oggetti e pienamente fedele, quindi per la @prop:eqv-iso-bijective è un isomorfismo di categorie, e dunque un'equivalenza.
3. La derivata manda $1, t, t^2$ in $0, 1, 2t$. Le colonne della sua matrice sono $(0, 0, 0)$, $(1, 0, 0)$ e $(0, 2, 0)$, quindi le sue righe sono $(0, 1, 0)$, $(0, 0, 2)$ e $(0, 0, 0)$.
:::

::: solution exr:eqv-bijections-skeleton
La sottocategoria piena di $\mathcal{B}$ sugli insiemi $[n] = \{1, \dots, n\}$, per $n \ge 0$, è uno scheletro, poiché due insiemi finiti sono isomorfi in $\mathcal{B}$ esattamente quando hanno lo stesso numero di elementi. Non ci sono biiezioni $[m] \to [n]$ per $m \ne n$, e le biiezioni $[n] \to [n]$ formano $S_n$. Quindi questo scheletro è $\mathcal{S}$, con l'oggetto $n$ per $[n]$, e il @thm:eqv-skeleton dà $\mathcal{B} \simeq \mathcal{S}$. L'@ex:eqv-bijections è la parte sugli insiemi con $n$ elementi: lì $\mathcal{B}_n \simeq \mathsf{B}S_n$.
:::

::: solution exr:eqv-pointed
1. L'identità di $X$ è definita ovunque. Per $g$, $h$ e $k$ componibili, $k \circ (h \circ g)$ e $(k \circ h) \circ g$ sono entrambi definiti in $x$ esattamente quando $g(x)$, $h(g(x))$ e $k(h(g(x)))$ sono tutti definiti, e allora coincidono. Quindi $\mathsf{Par}$ è una categoria.
2. Scrivi $P(f)$ per la restrizione. Se $f(x) \ne y_0$ e $f'(f(x)) \ne z_0$, allora $P(f')(P(f)(x)) = f'(f(x))$. Se $f(x) = y_0$, allora $f'(f(x)) = z_0$, quindi sia $P(f' \circ f)$ sia $P(f') \circ P(f)$ non sono definiti in $x$. Se $f(x) \ne y_0$ e $f'(f(x)) = z_0$, entrambi non sono definiti. L'identità va nell'identità. Quindi $P$ è un funtore.
3. Fedele: $f$ è determinata da $P(f)$, poiché $f(x) = y_0$ dove $P(f)$ non è definita. Pieno: una funzione parziale $g \colon X \setminus \{x_0\} \rightharpoonup Y \setminus \{y_0\}$ è $P(f)$ per l'applicazione $f$ che vale $g$ dove $g$ è definita e $y_0$ altrove. Ogni oggetto è raggiunto: un insieme $Z$ è $P$ dell'insieme puntato $Z \cup \{Z\}$ con punto $Z$, poiché $Z \notin Z$. Quindi $P$ è un'equivalenza. Non è un isomorfismo di categorie: gli insiemi puntati $(\{0, 1\}, 0)$ e $(\{1, 2\}, 2)$ sono diversi, ed entrambi vanno in $\{1\}$.
:::

::: solution exr:eqv-character-compute
1. Un carattere $\chi$ di $A$ è determinato da $\chi(1, 0)$, che soddisfa $2\chi(1, 0) = 0$, e da $\chi(0, 1)$, che soddisfa $4\chi(0, 1) = 0$. Quindi $\chi(1, 0) \in \{0, \tfrac12\}$ e $\chi(0, 1) \in \{0, \tfrac14, \tfrac12, \tfrac34\}$ modulo $\mathbb{Z}$, e ogni tale coppia dà un carattere. Ci sono $8$ caratteri: $\chi(1, 0) = k/2$ e $\chi(0, 1) = l/4$ modulo $\mathbb{Z}$, per $k \in \{0, 1\}$ e $l \in \{0, 1, 2, 3\}$. L'applicazione $\chi \mapsto (k \bmod 2, l \bmod 4)$ è additiva e biiettiva, quindi è un isomorfismo $\widehat{A} \to \mathbb{Z}/2 \times \mathbb{Z}/4$.
2. Un carattere $\chi$ di $\mathbb{Z}/4$ con $\chi(1) = \tfrac{k}{4}$ va in $\chi \circ i$, con $(\chi \circ i)(1) = \chi(2) = \tfrac{k}{2}$. Quindi $\widehat{i}$ manda il carattere con $\chi(1) = \tfrac14$ nel carattere di $\mathbb{Z}/2$ di valore $\tfrac12$ in $1$, e $\widehat{i}$ è suriettiva. L'applicazione $i$ è iniettiva, poiché $2x = 0$ in $\mathbb{Z}/4$ solo per $x = 0$ in $\mathbb{Z}/2$.
:::

::: solution exr:eqv-skeletons-iso
1. È l'ultimo paragrafo della dimostrazione del @thm:eqv-skeleton. Sia $F \colon \mathcal{S} \to \mathcal{S}'$ un'equivalenza tra categorie scheletriche. Ogni oggetto di $\mathcal{S}'$ è isomorfo a un qualche $F(X)$, quindi gli è uguale. Se $F(X) = F(X')$, allora $X \cong X'$ per il @lem:eqv-reflect, quindi $X = X'$. Perciò $F$ è una biiezione sugli oggetti e pienamente fedele, e si applica la @prop:eqv-iso-bijective.
2. Per il @thm:eqv-skeleton, $\mathcal{S} \simeq \mathcal{C}$ e $\mathcal{T} \simeq \mathcal{D}$. Se $\mathcal{C} \simeq \mathcal{D}$, allora $\mathcal{S} \simeq \mathcal{T}$ per la @prop:eqv-inverse e la @prop:eqv-compose, e il punto 1 dice che questa è un isomorfismo. Viceversa, un isomorfismo $\mathcal{S} \cong \mathcal{T}$ è un'equivalenza, e componendo si ottiene $\mathcal{C} \simeq \mathcal{S} \simeq \mathcal{T} \simeq \mathcal{D}$.
:::

::: solution exr:eqv-unique-inverse
Per $Y$ in $\mathcal{D}$, poni
$$ \theta_Y = \eta^{-1}_{G'(Y)} \circ G(\varepsilon'_Y)^{-1} \colon G(Y) \to G(F(G'(Y))) \to G'(Y) . $$
Ogni fattore è un isomorfismo, il secondo per la @prop:fnt-preserves-iso. Per $g \colon Y \to Y'$, la naturalità di $\varepsilon'$ dà $G(\varepsilon'_{Y'})^{-1} \circ G(g) = G(F(G'(g))) \circ G(\varepsilon'_Y)^{-1}$, e la naturalità di $\eta$ in $G'(g)$ dà $\eta^{-1}_{G'(Y')} \circ G(F(G'(g))) = G'(g) \circ \eta^{-1}_{G'(Y)}$. Insieme, $\theta_{Y'} \circ G(g) = G'(g) \circ \theta_Y$. Quindi $\theta \colon G \Rightarrow G'$ è un isomorfismo naturale. I funtori $G$ della dimostrazione del @thm:eqv-criterion sono equivalenze inverse di $F$, quindi due qualsiasi di essi sono naturalmente isomorfi.
:::

::: solution exr:eqv-boolean-atoms
1. Scrivi $b = 2^{x_1} 3^{x_2} 5^{x_3}$ con ogni $x_i \in \{0, 1\}$ e manda $b$ nell'insieme dei primi $p$ con $p \mid b$. Questa è una biiezione da $B$ a $\mathcal{P}(\{2, 3, 5\})$. Manda il $\gcd$ in $\cap$, il $\operatorname{lcm}$ in $\cup$, $30/b$ nel complementare, $1$ in $\varnothing$ e $30$ in $\{2, 3, 5\}$. Quindi $B$ soddisfa gli assiomi, poiché li soddisfa $\mathcal{P}(\{2, 3, 5\})$. Gli atomi sono $2$, $3$ e $5$, e $X = \{2, 3, 5\}$.
2. Per il @thm:eqv-boolean, un'algebra di Boole finita $B$ è isomorfa a $\mathcal{P}(A)$, dove $A$ è il suo insieme degli atomi, che ha $2^{|A|}$ elementi. I divisori di $12$ sono $6$, e $6$ non è una potenza di $2$.
3. Gli atomi dei divisori di $6$ sono $2$ e $3$, e quelli dei divisori di $30$ sono $2$, $3$ e $5$. L'omomorfismo $h$ manda l'atomo $2$ in $2$, sotto il quale si trova l'atomo $2$, e l'atomo $3$ in $15$, sotto il quale si trovano gli atomi $3$ e $5$. Quindi $h = f^{-1}$ per l'applicazione $f \colon \{2, 3, 5\} \to \{2, 3\}$ con $f(2) = 2$ e $f(3) = f(5) = 3$.
:::

::: solution exr:eqv-groupoid-connected
1. La sottocategoria piena $\mathcal{S}$ sugli oggetti scelti $X_c$ è uno scheletro di $\mathcal{G}$. Due oggetti scelti diversi non sono isomorfi, e in un gruppoide ogni morfismo è un isomorfismo, quindi non ci sono morfismi tra loro. I morfismi $X_c \to X_c$ sono gli elementi di $G_c$. Quindi $\mathcal{S}$ è la categoria dell'esercizio, e il @thm:eqv-skeleton dà $\mathcal{G} \simeq \mathcal{S}$.
2. Per l'@exr:eqv-skeletons-iso, due gruppoidi sono equivalenti esattamente quando questi scheletri sono isomorfi. Un isomorfismo tra gli scheletri è una biiezione $c \mapsto c'$ degli indici con un isomorfismo $G_c \to G'_{c'}$ per ogni $c$, come nell'@exr:eqv-group-categories.
:::

::: solution exr:eqv-stone
1. $x + x = (x + x)^2 = x + x + x + x$, quindi $x + x = 0$. Poi $x + y = (x + y)^2 = x + xy + yx + y$, quindi $xy + yx = 0$, e $xy = -yx = yx$.
2. L'operazione $\wedge$ è associativa e commutativa, e lo è anche $\vee$, come si verifica con un calcolo. Distributività: $x(y + z + yz) = xy + xz + xyz = xy + xz + (xy)(xz)$, usando $x^2 = x$. Allo stesso modo $\vee$ è distributiva rispetto a $\wedge$. Inoltre $x \vee 0 = x$, $x \wedge 1 = x$, $x \wedge x' = x + x^2 = 0$ e $x \vee x' = x + 1 + x + x + x^2 = 1$.
3. La somma è la differenza simmetrica in un insieme delle parti, quindi le leggi dell'anello valgono in ogni $\mathcal{P}(X)$, e dunque in ogni algebra di Boole finita per il @thm:eqv-boolean. Per un'algebra infinita, ogni legge coinvolge solo un numero finito di elementi, che generano un'algebra di Boole finita: i suoi elementi sono le unioni delle intersezioni dei generatori e dei loro complementi. La legge vale lì. Inoltre $x^2 = x \wedge x = x$, e $1$ è l'unità del prodotto.
4. Partendo da un anello, $(x \wedge y') \vee (x' \wedge y)$ è $x(1 + y) + (1 + x)y + x(1 + y)(1 + x)y = x + y$, poiché $x(1 + x) = 0$. Partendo da un'algebra, $x + y + xy$ calcolata con la nuova somma è $x \vee y$, come si verifica in un insieme delle parti. Quindi i due passaggi sono inversi. Un'applicazione che conserva $\wedge$, $\vee$, il complemento, $0$ e $1$ conserva le operazioni dell'anello, che sono costruite con esse, e viceversa nello stesso modo. Quindi le due categorie hanno gli stessi oggetti e gli stessi morfismi, a meno di questa biiezione, e sono isomorfe per la @prop:eqv-iso-bijective. In $\mathcal{P}(X)$ la somma è la differenza simmetrica $(S \setminus T) \cup (T \setminus S)$.
:::

::: solution exr:eqv-morita
1. Per una colonna $u \in M^n$ e $a \in S$, $(a u)_i = \sum_j a_{ij} u_j$. Le leggi del modulo seguono da quelle di $M$ e dalle regole del prodotto tra matrici. Un'applicazione lineare $\varphi \colon M \to M'$ agisce su ogni componente, e commuta con questo prodotto. Quindi $M \mapsto M^n$ è un funtore.
2. Le matrici $r e_{11}$ si moltiplicano come $r e_{11} \cdot s e_{11} = rs\,e_{11}$, quindi $r \mapsto r e_{11}$ è un omomorfismo di anelli $R \to e_{11} S e_{11}$ che conserva l'unità $e_{11}$ della destinazione. Questo anello agisce su $e_{11} N$. Un'applicazione lineare $\psi \colon N \to N'$ manda $e_{11} N$ in $e_{11} N'$, il che dà il funtore.
3. Una colonna $u \in M^n$ soddisfa $e_{11} u = (u_1, 0, \dots, 0)$, quindi $e_{11}(M^n) \cong M$ tramite la prima componente. Per $N$, l'applicazione $u \mapsto (e_{11} u, e_{12} u, \dots, e_{1n} u)$ cade in $(e_{11} N)^n$, poiché $e_{11} e_{1j} = e_{1j}$. La sua inversa è $(v_1, \dots, v_n) \mapsto \sum_j e_{j1} v_j$: infatti $e_{1k} \sum_j e_{j1} v_j = e_{11} v_k = v_k$ e $\sum_j e_{j1} e_{1j} u = \sum_j e_{jj} u = u$. È lineare rispetto a $S$, poiché $e_{1i} a = \sum_j a_{ij} e_{1j}$. Entrambe le applicazioni sono naturali, poiché sono costruite dall'azione di matrici fissate, con cui ogni applicazione lineare commuta. Quindi i due funtori sono equivalenze inverse.
4. L'anello $M_2(K)$ non è commutativo: $e_{12} e_{21} = e_{11}$ e $e_{21} e_{12} = e_{22}$. Quindi non è isomorfo al campo $K$.
:::

::: solution exr:eqv-finset-count
1. Ci sono $n^m$ applicazioni da un insieme con $m$ elementi a uno con $n$, con $0^0 = 1$. La somma per $0 \le m, n \le 4$ è $1 + 5 + 31 + 121 + 341 = 499$, secondo la destinazione $n = 0, 1, 2, 3, 4$.
2. Gli isomorfismi sono le biiezioni da un insieme a sé stesso: $0! + 1! + 2! + 3! + 4! = 1 + 1 + 2 + 6 + 24 = 34$.
3. `Classes` trova $5$ classi, una per ogni oggetto, e `Skeleton` conserva ogni oggetto e ogni morfismo. Due insiemi diversi $\{0, \dots, n - 1\}$ hanno grandezze diverse e non sono isomorfi, quindi `FinSets(4)` è scheletrica ed è il proprio scheletro.
:::

::: solution exr:eqv-lean-faithful
Due morfismi con la stessa immagine sotto `F ⋙ G` hanno la stessa immagine sotto `F`, poiché `G` è fedele, e allora sono uguali, poiché `F` è fedele:

```lean
import Mathlib.CategoryTheory.Equivalence
open CategoryTheory

example {C D E : Type*} [Category C] [Category D] [Category E] (F : C ⥤ D) (G : D ⥤ E)
    [F.Faithful] [G.Faithful] : (F ⋙ G).Faithful where
  map_injective := fun h => F.map_injective (G.map_injective h)
```
:::
