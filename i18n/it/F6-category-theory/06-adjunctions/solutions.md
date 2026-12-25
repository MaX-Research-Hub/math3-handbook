---
title: Soluzioni
source: content/F6-category-theory/06-adjunctions/solutions.md
source_hash: "9dd1222b"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:adj-free
1. Un omomorfismo dal gruppo libero su $3$ lettere a $\mathbb{Z}/2$ è un'applicazione dalle $3$ lettere a $\mathbb{Z}/2$, quindi ce ne sono $2^3 = 8$. Un omomorfismo $\mathbb{Z}^3 \to \mathbb{Z}/2$ è determinato dalle immagini dei $3$ vettori della base, quindi anche questi sono $8$.
2. $\bar\varphi(a b a^{-1}) = (1\,2)(1\,2\,3)(1\,2)$. Da destra a sinistra, $1 \mapsto 2 \mapsto 3 \mapsto 3$, $2 \mapsto 1 \mapsto 2 \mapsto 1$ e $3 \mapsto 3 \mapsto 1 \mapsto 2$. Quindi il valore è $(1\,3\,2)$.
3. $F(u)$ manda il generatore $c$ nella lettera $b$, quindi manda $c^n$ in $b^n$. L'applicazione $\varphi(\bar\varphi \circ F(u))$ è la restrizione di $\bar\varphi \circ F(u)$ alla lettera $c$, quindi manda $c$ in $\bar\varphi(b) = (1\,2\,3)$.
:::

::: answer chk:adj-definition
1. $\varepsilon_A$ è l'omomorfismo che manda $\sum_a n_a e_a$ nella somma $\sum_a n_a a$ in $A$. Per $A = \mathbb{Z}/7$, $\varepsilon_A(3 e_1 - 2 e_5) = 3 \cdot 1 - 2 \cdot 5 = -7 \equiv 0$.
2. $F(\eta_S)(s)$ è la parola di una lettera la cui lettera è la parola di una lettera $s$ di $F(S)$. La counità $\varepsilon_{F(S)}$ moltiplica le lettere di una parola in $F(S)$, quindi manda questa parola in $s$. Perciò $\varepsilon_{F(S)} \circ F(\eta_S)$ fissa ogni generatore, ed è l'identità.
3. $F(f)$ manda ogni lettera $s$ nella lettera $f(s)$ di $F(U(G))$, e $\varepsilon_G$ manda questa lettera nell'elemento $f(s)$ di $G$. Quindi $\varepsilon_G \circ F(f)$ è un omomorfismo che coincide con $f$ sulle lettere. Per il @thm:pres-universal è $\bar f$.
:::

::: answer chk:adj-gallery
1. Il sottogruppo dei commutatori di $Q_8$ è $\{\pm 1\}$, quindi $Q_8^{\mathrm{ab}} = Q_8/\{\pm 1\} \cong (\mathbb{Z}/2)^2$. Un omomorfismo $(\mathbb{Z}/2)^2 \to \mathbb{Z}/4$ manda i due generatori in elementi di ordine al massimo $2$, che sono $0$ e $2$. Quindi ci sono $2 \cdot 2 = 4$ omomorfismi.
2. $f_\ast(\{1\}) = \{a\}$, $f^\ast(\{a\}) = \{1, 2\}$, $\forall_f(\{1, 3\}) = \{b\}$, poiché la fibra $\{1, 2\}$ di $a$ non è contenuta in $\{1, 3\}$, e $\forall_f(\{1, 2\}) = \{a\}$.
3. L'unità manda $\ast$ nell'applicazione $y \mapsto (\ast, y)$ da $Y$ a $X \times Y$. Ci sono $3^{2 \cdot 2} = 81$ applicazioni $X \times Y \to Z$, e $(3^2)^2 = 81$ applicazioni $X \to Z^Y$.
:::

::: answer chk:adj-reflective
1. Il sottogruppo di torsione è $\mathbb{Z}/4 \oplus \mathbb{Q}/\mathbb{Z}$, poiché ogni elemento di $\mathbb{Q}/\mathbb{Z}$ ha ordine finito. Quindi il riflesso è $\mathbb{Z}^2$.
2. Ogni insieme aperto non vuoto di $X$ contiene $1$, quindi due insiemi aperti non vuoti si intersecano sempre. Se un'applicazione continua $f$ da $X$ a uno spazio di Hausdorff assumesse due valori, le controimmagini degli aperti disgiunti che li separano sarebbero aperti non vuoti e disgiunti. Quindi $f$ è costante. Perciò il riflesso di Hausdorff è un punto, e ci sono $3$ applicazioni continue verso uno spazio discreto con $3$ punti.
3. L'unità $S \to U(D(S))$ è l'identità, un isomorfismo, quindi $D$ è pienamente fedele per il @thm:adj-reflective. La counità $D(U(X)) \to X$ è un isomorfismo solo quando $X$ è discreto, quindi $U$ non è pienamente fedele. Infatti l'applicazione identità da uno spazio indiscreto con $2$ punti a uno spazio discreto con $2$ punti non è continua.
:::

::: answer chk:adj-preserves
1. $S \sqcup T$ è un coprodotto di $S$ e $T$ in $\mathsf{Set}$. L'aggiunto sinistro $\mathbb{Z}[-]$ conserva i coprodotti, quindi $\mathbb{Z}[S \sqcup T]$ è un coprodotto di $\mathbb{Z}[S]$ e $\mathbb{Z}[T]$ in $\mathsf{CRing}$. I coprodotti sono unici a meno di isomorfismo, quindi $\mathbb{Z}[S \sqcup T] \cong \mathbb{Z}[S] \otimes \mathbb{Z}[T]$.
2. No. Un aggiunto sinistro conserva i coprodotti. Il coprodotto di $\mathbb{Z}$ e $\mathbb{Z}$ in $\mathsf{Ab}$ è $\mathbb{Z} \oplus \mathbb{Z}$, che è abeliano, ma il loro coprodotto in $\mathsf{Grp}$ è il gruppo libero $\mathbb{Z} \ast \mathbb{Z}$, che non è abeliano. Quindi $I$ non conserva questo coprodotto, e non è un aggiunto sinistro.
3. $U$ ha un aggiunto sinistro $D$, quindi conserva tutti i limiti. Ha un aggiunto destro $I$, quindi conserva tutti i colimiti.
:::

::: answer chk:adj-galois
1. $3n \le k$ esattamente quando $n \le k/3$, cioè $n \le \lfloor k/3 \rfloor$. Quindi l'aggiunto superiore è $k \mapsto \lfloor k/3 \rfloor$. Allo stesso modo $k \le 3n$ esattamente quando $\lceil k/3 \rceil \le n$, quindi $m$ ha l'aggiunto inferiore $k \mapsto \lceil k/3 \rceil$.
2. La catena è un reticolo completo. Per il duale della @prop:adj-galois-meets, un'applicazione monotona ha un aggiunto superiore esattamente quando conserva tutti gli estremi superiori. Un'applicazione monotona su una catena conserva quelli binari, e quello vuoto è $0$, quindi la condizione è $f(0) = 0$. Le applicazioni sono $f(0) = 0 \le f(1) \le f(2)$, e ce ne sono $6$.
3. I sottoinsiemi chiusi di $\{1, 2, 3\}$ sono $\varnothing$, $\{1, 2\}$, $\{3\}$ e $\{1, 2, 3\}$. I sottoinsiemi chiusi di $\{a, b, c\}$ sono $\varnothing$, $\{a\}$, $\{b\}$ e $\{a, b\}$. Allora $f_\ast(\{1\} \cap \{2\}) = \varnothing$, ma $f_\ast(\{1\}) \cap f_\ast(\{2\}) = \{a\}$.
:::

::: answer chk:adj-equivalence
1. $\mathcal{C}_1$ contiene le unioni di fibre $\varnothing$, $\{1, 2\}$, $\{3\}$ e $\{1, 2, 3\}$. $\mathcal{D}_1$ contiene i sottoinsiemi dell'immagine $\varnothing$, $\{a\}$, $\{b\}$ e $\{a, b\}$.
2. L'unità è l'identità di $S$, quindi $\mathcal{C}_1$ è tutto $\mathsf{Set}$. La counità $D(U(X)) \to X$ è un isomorfismo esattamente quando $X$ è discreto. Quindi $\mathcal{D}_1$ è la categoria degli spazi discreti, e $\mathsf{Set}$ è equivalente a essa.
3. Ci sono $2! = 2$ biiezioni $X \to \{1, 2\}$, e ogni scelta dà un'equivalenza aggiunta. Infatti, $R(\beta_X) = \beta_{R(X)} \circ \beta_X \circ \beta_X^{-1} = 1$, poiché $R(X)$ è in $\mathsf{FinOrd}$, e $\beta_{I(A)} = 1$ per $A$ in $\mathsf{FinOrd}$. Con l'identità come counità, queste sono le due identità triangolari.
:::

## Esercizi

::: solution exr:adj-free-abelian-counit
L'unità manda $a$ in $e_a$ e $b$ in $e_b$. La counità manda $\sum_x n_x e_x$ in $\sum_x n_x x$ in $\mathbb{Z}/3$, dove $x$ varia tra $0, 1, 2$. Quindi $\varepsilon_A(2 e_1 + e_2) = 2 + 2 = 4 \equiv 1$. È suriettiva, poiché $\varepsilon_A(e_x) = x$. Non è iniettiva, poiché $\varepsilon_A(e_0) = 0$ mentre $e_0 \ne 0$.
:::

::: solution exr:adj-coproduct-count
Ci sono $3^3 = 27$ applicazioni $X \sqcup Y \to Z$, e $3^2 \cdot 3^1 = 27$ coppie. Ci sono $(2 \cdot 1)^3 = 8$ applicazioni $Z \to X \times Y$, e $2^3 \cdot 1^3 = 8$ coppie. La prima uguaglianza è l'aggiunzione $\sqcup \dashv \Delta$, e la seconda è $\Delta \dashv \times$.
:::

::: solution exr:adj-floor
Per un intero $k$, $k \le \lfloor r + n \rfloor$ vale esattamente quando $k \le r + n$, cioè $k - n \le r$, cioè $k - n \le \lfloor r \rfloor$, cioè $k \le \lfloor r \rfloor + n$. Due interi che hanno gli stessi interi minori o uguali sono uguali. Per la seconda identità, $k \le \lfloor \lfloor r \rfloor / m \rfloor$ vale esattamente quando $k \le \lfloor r \rfloor / m$, cioè $km \le \lfloor r \rfloor$. Poiché $km$ è un intero, ciò vale esattamente quando $km \le r$, cioè $k \le r/m$, cioè $k \le \lfloor r/m \rfloor$.
:::

::: solution exr:adj-dihedral
Il commutatore $r s r^{-1} s^{-1} = r^2$ appartiene al sottogruppo dei commutatori, quindi questo sottogruppo contiene $\{1, r^2\}$. Il quoziente $D_4/\{1, r^2\}$ ha ordine $4$, e ogni suo elemento ha ordine al massimo $2$, quindi è abeliano e isomorfo a $(\mathbb{Z}/2)^2$. Quindi il sottogruppo dei commutatori è $\{1, r^2\}$, e $D_4^{\mathrm{ab}} \cong (\mathbb{Z}/2)^2$. Per la @prop:adj-abelianization gli omomorfismi $D_4 \to \mathbb{C}^{\times}$ sono gli omomorfismi $(\mathbb{Z}/2)^2 \to \mathbb{C}^{\times}$. Ogni generatore va in $1$ oppure in $-1$, quindi ce ne sono $4$.
:::

::: solution exr:adj-group-ring
Un omomorfismo di anelli $h$ manda l'unità $e_g$, con inversa $e_{g^{-1}}$, in un'unità, e $h(e_g e_{g'}) = h(e_{g g'})$, quindi $g \mapsto h(e_g)$ è un omomorfismo di gruppi $G \to R^{\times}$. Viceversa, sia $k \colon G \to R^{\times}$ un omomorfismo. L'applicazione additiva $h(\sum_g a_g e_g) = \sum_g a_g k(g)$ è ben definita poiché $\mathbb{Z}[G]$ è abeliano libero sulle $e_g$. È moltiplicativa sulla base, poiché $h(e_g e_{g'}) = k(g g') = k(g) k(g')$, quindi per bilinearità è un omomorfismo di anelli, con $h(e_1) = 1$. È l'unico omomorfismo di anelli con $h(e_g) = k(g)$, poiché le $e_g$ generano $\mathbb{Z}[G]$. Per un omomorfismo di gruppi $u \colon G' \to G$ e un omomorfismo di anelli $v \colon R \to R'$, entrambi i membri dell'@eq:adj-natural mandano $g'$ in $v(h(e_{u(g')}))$, quindi la biiezione è naturale. L'unità $G \to \mathbb{Z}[G]^{\times}$ è $g \mapsto e_g$. La counità $\mathbb{Z}[R^{\times}] \to R$ manda $\sum a_u e_u$ in $\sum a_u u$.
:::

::: solution exr:adj-pi0
1. Sia $x \in X$ e sia $U$ un intorno aperto connesso per cammini di $x$. Ogni punto di $U$ è unito a $x$ per un cammino, quindi $U$ sta nella componente connessa per cammini di $x$. Perciò le componenti connesse per cammini sono aperte. Un'applicazione continua $f$ verso uno spazio discreto è costante su ogni componente connessa per cammini, poiché l'immagine di un cammino è connessa, e un sottoinsieme connesso di uno spazio discreto è un punto. Viceversa, se $f$ è costante su ogni componente connessa per cammini, allora $f^{-1}(V)$ è un'unione di componenti connesse per cammini, che è aperta.
2. Per il punto 1, le applicazioni continue $X \to D(S)$ sono le applicazioni $\pi_0(X) \to S$ composte con l'applicazione $q \colon X \to \pi_0(X)$ che manda un punto nella sua componente connessa per cammini. Un'applicazione continua $u \colon X' \to X$ manda le componenti connesse per cammini in componenti connesse per cammini, quindi $\pi_0$ è un funtore. Entrambi i membri dell'@eq:adj-natural si compongono con $q$ e con applicazioni di insiemi nello stesso ordine, quindi la biiezione è naturale.
3. Un cammino in $\mathbb{Q}$ è un sottoinsieme connesso, e i sottoinsiemi connessi di $\mathbb{Q}$ sono i punti. Quindi ogni componente connessa per cammini è un punto, e $\pi_0(\mathbb{Q}) = \mathbb{Q}$. L'applicazione che vale $1$ in $0$ e $0$ altrove è costante su ogni componente connessa per cammini, ma non è continua, poiché $\{0\}$ non è aperto in $\mathbb{Q}$.
:::

::: solution exr:adj-fractions
Tutti gli omomorfismi tra campi sono iniettivi, quindi $\mathsf{Field}$ è una sottocategoria piena di $\mathsf{Dom}_1$. Sia $R$ un dominio d'integrità e $K$ un campo. Per il @thm:idom-universal, ogni $\varphi \colon R \to K$ iniettivo è $\Phi \circ \iota$ per esattamente un omomorfismo di campi $\Phi \colon \operatorname{Frac} R \to K$, dove $\iota(a) = a/1$. Quindi $(\operatorname{Frac} R, \iota)$ è una freccia universale da $R$ all'inclusione, e il @thm:adj-universal-arrows dà l'aggiunto sinistro $\operatorname{Frac}$ con unità $\iota$. Quindi $\mathsf{Field}$ è riflessiva in $\mathsf{Dom}_1$. L'inclusione $\mathbb{Z} \to \mathbb{Z}[i]$ va nell'inclusione $\mathbb{Q} \to \mathbb{Q}(i)$, $a/b \mapsto a/b$.
:::

::: solution exr:adj-ring-forgetful
Un aggiunto sinistro manda un oggetto iniziale in un oggetto iniziale. L'anello iniziale è $\mathbb{Z}$, il cui insieme è infinito, e il gruppo abeliano iniziale è $\{0\}$, il cui insieme ha un punto. L'insieme iniziale è vuoto, quindi nessun funtore dimenticante è un aggiunto sinistro. L'inclusione $\mathsf{Ab} \to \mathsf{Grp}$ ha l'aggiunto sinistro $(-)^{\mathrm{ab}}$ per la @prop:adj-abelianization, quindi conserva i limiti per il @thm:adj-preserves-limits. Direttamente: un prodotto di gruppi abeliani è abeliano, ed è il prodotto in $\mathsf{Grp}$. L'equalizzatore di due omomorfismi è il sottogruppo $\{x : f(x) = g(x)\}$ in entrambe le categorie.
:::

::: solution exr:adj-mono
Sia $m \colon Y \to Y'$ un monomorfismo, e siano $a, b \colon X \to G(Y)$ con $G(m) \circ a = G(m) \circ b$. Per l'@eq:adj-natural-inverse con $u = 1$, $\varphi^{-1}(G(m) \circ a) = m \circ \varphi^{-1}(a)$, e lo stesso per $b$. Quindi $m \circ \varphi^{-1}(a) = m \circ \varphi^{-1}(b)$, perciò $\varphi^{-1}(a) = \varphi^{-1}(b)$ e $a = b$. Il funtore dimenticante $\mathsf{Grp} \to \mathsf{Set}$ è un aggiunto destro, quindi manda ogni monomorfismo di $\mathsf{Grp}$ in un monomorfismo di $\mathsf{Set}$, cioè in un'applicazione iniettiva. L'abelianizzazione è un aggiunto sinistro, e manda l'inclusione iniettiva $A_3 \to S_3$ nell'applicazione nulla $\mathbb{Z}/3 \to \mathbb{Z}/2$, che non è un monomorfismo.
:::

::: solution exr:adj-two-origins
Nella retta con due origini la successione dei punti $1/n$ converge a entrambe le origini $0_1$ e $0_2$. I limiti in uno spazio di Hausdorff sono unici, quindi ogni applicazione continua verso uno spazio di Hausdorff manda $0_1$ e $0_2$ nello stesso punto. Il quoziente che identifica $0_1$ e $0_2$ è $\mathbb{R}$, che è uno spazio di Hausdorff. Quindi il riflesso è $\mathbb{R}$, con l'applicazione che manda entrambe le origini in $0$. Nella topologia cofinita su $\mathbb{R}$, due aperti non vuoti si intersecano sempre. Se un'applicazione continua $f$ verso uno spazio di Hausdorff assumesse due valori, le controimmagini degli aperti disgiunti che li separano sarebbero aperti non vuoti e disgiunti. Quindi $f$ è costante, e il riflesso è un punto.
:::

::: solution exr:adj-representable
Se $F \dashv G$, allora $\mathcal{C}(X, G(-)) \cong \mathcal{D}(F(X), -)$ per l'aggiunzione, quindi il funtore è rappresentato da $F(X)$. Viceversa, sia $\mathcal{C}(X, G(-))$ rappresentato da $A$, con un isomorfismo naturale $\alpha \colon \mathcal{D}(A, -) \Rightarrow \mathcal{C}(X, G(-))$. Per il @cor:yon-covariant, $\alpha$ è dato dall'elemento $\eta = \alpha_A(1_A) \colon X \to G(A)$, con $\alpha_Y(h) = G(h) \circ \eta$. Poiché $\alpha_Y$ è una biiezione, ogni $f \colon X \to G(Y)$ è $G(h) \circ \eta$ per esattamente un $h$. Quindi $(A, \eta)$ è una freccia universale, cioè $\eta$ è un elemento universale del funtore. Se ogni $X$ ne ha una, il @thm:adj-universal-arrows dà l'aggiunto sinistro.
:::

::: solution exr:adj-polarity
1. Entrambe le condizioni dicono che $(a, b) \in R$ per ogni $a \in A$ e $b \in B$.
2. Le due applicazioni invertono le inclusioni, quindi formano una connessione di Galois tra $\mathcal{P}(X)$ e $\mathcal{P}(Y)^{\mathrm{op}}$. Per la @prop:adj-galois-closure, $A \mapsto A''$ è un operatore di chiusura, gli insiemi chiusi sono gli insiemi $B'$, e le due applicazioni sono biiezioni inverse tra gli insiemi chiusi di $X$ e di $Y$ che invertono l'ordine. Un'intersezione di insiemi $B_i'$ è $(\bigcup B_i)'$, quindi gli insiemi chiusi sono chiusi per intersezioni. Perciò formano un reticolo completo, con l'intersezione come estremo inferiore e la chiusura dell'unione come estremo superiore.
3. Per $A = \{2, 3\}$, $A' = \{6, 12\}$, i multipli comuni, e $A'' = \{1, 2, 3, 6\}$, i divisori comuni di $6$ e $12$. Per $A = \{4\}$, $A' = \{4, 12\}$ e $A'' = \{1, 2, 4\}$. In generale $B'$ è l'insieme dei divisori del massimo comun divisore di $B$, oppure tutto $X$ per $B = \varnothing$. Quindi gli insiemi chiusi sono i sei insiemi dei divisori di $d$, per $d$ in $\{1, 2, 3, 4, 6, 12\}$.
:::

::: solution exr:adj-faithful
Per la dimostrazione del @thm:adj-reflective, $G(b) = \varphi(b \circ \varepsilon_Y)$ per $b \colon Y \to Y'$. Poiché $\varphi$ è una biiezione, $G(b) = G(b')$ esattamente quando $b \circ \varepsilon_Y = b' \circ \varepsilon_Y$. Quindi $G$ è fedele esattamente quando $b \circ \varepsilon_Y = b' \circ \varepsilon_Y$ implica $b = b'$ per ogni $Y'$, cioè quando ogni $\varepsilon_Y$ è un epimorfismo. Dualmente, $F$ è fedele esattamente quando ogni $\eta_X$ è un monomorfismo. Per $D \dashv U$, la counità $D(U(X)) \to X$ è l'applicazione identità dei punti, che è suriettiva, quindi è un epimorfismo in $\mathsf{Top}$. E $U$ è fedele, come predice l'enunciato.
:::

::: solution exr:adj-reflective-limits
1. Sia $p_i \colon L \to D(i)$ il cono limite. Ogni $D(i)$ è in $\mathcal{A}$, quindi $p_i$ si fattorizza come $q_i \circ \eta_L$ con $q_i \colon R(L) \to D(i)$. Per unicità, i $q_i$ formano un cono, quindi esiste $s \colon R(L) \to L$ con $p_i \circ s = q_i$. Allora $p_i \circ s \circ \eta_L = p_i$, quindi $s \circ \eta_L = 1_L$. Inoltre $\eta_L \circ s \circ \eta_L = \eta_L$, e sia $\eta_L \circ s$ sia $1_{R(L)}$ fattorizzano $\eta_L$ attraverso $\eta_L$, quindi sono uguali per unicità. Perciò $\eta_L$ è un isomorfismo, e $R(L)$ con il cono $q_i$ è un limite di $D$ in $\mathcal{A}$, poiché $\mathcal{A}$ è piena.
2. Sia $s_i \colon D(i) \to S$ il cocono colimite. Le applicazioni $\eta_S \circ s_i \colon D(i) \to R(S)$ formano un cocono in $\mathcal{A}$, poiché $\mathcal{A}$ è piena. Per un oggetto $A$ di $\mathcal{A}$, i coconi da $D$ ad $A$ sono i coconi da $I \circ D$ a $I(A)$. Corrispondono ai morfismi $S \to I(A)$, e per la proprietà universale di $\eta_S$ ai morfismi $R(S) \to A$. Quindi ogni cocono verso $A$ si fattorizza attraverso le applicazioni $\eta_S \circ s_i$ in un unico modo, e $R(S)$ è un colimite di $D$.
3. $\mathsf{Top}$ è completa e cocompleta (@thm:lim-top), e $\mathsf{CHaus}$ è riflessiva per la @prop:adj-stone-cech, quindi i punti 1 e 2 mostrano che $\mathsf{CHaus}$ è completa e cocompleta. Il coprodotto di due spazi compatti di Hausdorff è la loro unione disgiunta, che è compatta di Hausdorff, quindi il riflesso non lo modifica. Il coprodotto di un numero numerabile di punti è $\beta \mathbb{N}$, il riflesso dello spazio discreto $\mathbb{N}$.
:::

::: solution exr:adj-kan
1. Un omomorfismo $A \otimes B \to C$ è un'applicazione bilineare $A \times B \to C$, e un'applicazione bilineare $\beta$ è un omomorfismo $a \mapsto \beta(a, -)$ da $A$ a $\operatorname{Hom}(B, C)$. Comporre con $u \colon A' \to A$ e $k \colon C \to C'$ agisce nello stesso modo su entrambi i membri, quindi la biiezione è naturale.
2. Per il @thm:adj-preserves-limits, l'aggiunto sinistro $- \otimes B$ conserva i colimiti, come le somme dirette e i conuclei, che sono coequalizzatori. L'aggiunto destro $\operatorname{Hom}(B, -)$ conserva i limiti, come i prodotti e i nuclei.
3. $\mathbb{Z}/m$ è il conucleo di $m \colon \mathbb{Z} \to \mathbb{Z}$. Facendo il prodotto tensoriale con $\mathbb{Z}/n$ e usando $\mathbb{Z} \otimes \mathbb{Z}/n \cong \mathbb{Z}/n$, si ottiene che $\mathbb{Z}/m \otimes \mathbb{Z}/n$ è il conucleo della moltiplicazione per $m$ su $\mathbb{Z}/n$. La sua immagine è il sottogruppo generato da $\gcd(m, n)$, quindi il conucleo è $\mathbb{Z}/\gcd(m, n)$.
:::

::: solution exr:adj-lawvere
1. $\exists_p(A) \subseteq B$ dice che $(x, y) \in A$ implica $y \in B$, cioè $A \subseteq p^{-1}(B)$. E $p^{-1}(B) \subseteq A$ dice che $y \in B$ implica $(x, y) \in A$ per ogni $x$, cioè $B \subseteq \forall_p(A)$. Queste sono $f_\ast$ e $\forall_f$ della @sec:adj-gallery per $f = p$.
2. Un aggiunto sinistro conserva gli estremi superiori e un aggiunto destro conserva gli estremi inferiori (@thm:adj-preserves-limits). Con $A = \{0\} \times Y$ e $B = \{1\} \times Y$, $\forall_p(A) = \forall_p(B) = \varnothing$ ma $\forall_p(A \cup B) = Y$.
3. Entrambi i membri sono l'insieme dei $y' \in Y'$ tali che $(x, g(y')) \in A$ per un certo $x \in X$.
:::

::: solution exr:adj-galois-compute
1. Le fibre di $f$ sono $\{0, 1\}$, $\{2\}$ e $\{3\}$. Quindi $f_\ast(\{0, 3\}) = \{0, 2\}$, la maschera $5$, e $\forall_f(\{0, 1, 2\}) = \{0, 1\}$, la maschera $3$, poiché la fibra $\{3\}$ di $2$ non è contenuta in $\{0, 1, 2\}$. Il programma trova gli stessi valori.
2. I sottoinsiemi chiusi di $\{0, 1, 2, 3\}$ sono le $8$ unioni di fibre. Poiché $f$ è suriettiva, tutti gli $8$ sottoinsiemi di $\{0, 1, 2\}$ sono chiusi. Entrambe le liste hanno lunghezza $8$.
3. L'applicazione costante al massimo conserva tutti gli estremi inferiori, quindi ha un aggiunto inferiore: $x \le G(y)$ vale per ogni $y$, e il più piccolo $y$ è $\varnothing$. Quindi `LeftAdjoint` restituisce l'applicazione costante $\varnothing$.
:::

::: solution exr:adj-lean-triangle
Il primo enunciato è il campo `right_triangle_components`, e il secondo segue da `homEquiv_unit`, che riscrive la trasposta come `adj.unit.app _ ≫ G.map _`:

```lean
import Mathlib.CategoryTheory.Adjunction.Basic
open CategoryTheory

example {C D : Type*} [Category C] [Category D] {F : C ⥤ D} {G : D ⥤ C}
    (adj : F ⊣ G) (Y : D) :
    adj.unit.app (G.obj Y) ≫ G.map (adj.counit.app Y) = 𝟙 (G.obj Y) :=
  adj.right_triangle_components Y

example {C D : Type*} [Category C] [Category D] {F : C ⥤ D} {G : D ⥤ C}
    (adj : F ⊣ G) (Y : D) :
    adj.homEquiv (G.obj Y) Y (adj.counit.app Y) = 𝟙 (G.obj Y) := by
  rw [Adjunction.homEquiv_unit, adj.right_triangle_components]
```

La seconda dimostrazione è il calcolo $\varphi(\varepsilon_Y) = G(\varepsilon_Y) \circ \eta_{G(Y)} = 1_{G(Y)}$ del @thm:adj-unit-counit.
:::
