---
title: Una galleria di aggiunti
source: content/F6-category-theory/06-adjunctions/03-adj-gallery.md
source_hash: "48e78ce4"
translator: agent
reviewed_by: ""
---

Una volta che sappiamo cosa cercare, gli aggiunti appaiono in ogni parte dei volumi precedenti. Questa sezione raccoglie esempi da gruppi, anelli, spazi, spazi vettoriali e insiemi. Per ciascuno diamo la biiezione tra insiemi Hom, e spesso anche l'unità e la counità.

## Abelianizzazione

Sia $G'$ il sottogruppo dei commutatori di un gruppo $G$, e sia $\pi_G \colon G \to G/G'$ l'applicazione quoziente. L'[[abelianization|abelianizzazione]] $G^{\mathrm{ab}} = G/G'$ è abeliana, e per la @prop:hom-abelianization, ogni omomorfismo da $G$ a un gruppo abeliano si fattorizza attraverso $\pi_G$ in un unico modo. Un omomorfismo $f \colon G \to H$ manda commutatori in commutatori, quindi induce $f^{\mathrm{ab}} \colon G^{\mathrm{ab}} \to H^{\mathrm{ab}}$, e questo rende l'abelianizzazione un funtore (@prop:fnt-abelianization-natural).

::: proposition prop:adj-abelianization (L'abelianizzazione è un aggiunto sinistro)
Sia $I \colon \mathsf{Ab} \to \mathsf{Grp}$ l'inclusione. Allora $(-)^{\mathrm{ab}} \dashv I$, con la biiezione
$$ \mathsf{Ab}(G^{\mathrm{ab}}, A) \to \mathsf{Grp}(G, I(A)), \qquad h \mapsto h \circ \pi_G . $$
L'unità è $\pi_G \colon G \to G^{\mathrm{ab}}$, e la counità $\varepsilon_A \colon A^{\mathrm{ab}} \to A$ è l'isomorfismo $A/\{0\} \cong A$.
:::

::: proof
Per il punto 3 della @prop:hom-abelianization, l'applicazione quoziente $\pi_G$ è una freccia universale da $G$ a $I$. Quindi il @thm:adj-universal-arrows fornisce un aggiunto sinistro, con unità $\pi$. Il funtore che il teorema costruisce manda $f$ nell'unico omomorfismo $h$ tale che $h \circ \pi_G = \pi_H \circ f$, e questo è $f^{\mathrm{ab}}$. Per un gruppo abeliano $A$ il sottogruppo dei commutatori è banale. Per il @thm:adj-unit-counit, la counità $\varepsilon_A$ è la trasposta di $1_A$: l'omomorfismo $A^{\mathrm{ab}} \to A$ con $\varepsilon_A \circ \pi_A = 1_A$. Poiché $\pi_A$ è l'isomorfismo $A \to A/\{0\}$, $\varepsilon_A$ è la sua inversa.
:::

::: lean prop:adj-abelianization
:::

Per esempio, $S_3^{\mathrm{ab}} = S_3/A_3 \cong \mathbb{Z}/2$, il segno. Quindi gli omomorfismi da $S_3$ a un gruppo abeliano $A$ sono gli omomorfismi $\mathbb{Z}/2 \to A$, uno per ogni elemento $a$ di $A$ con $2a = 0$. Il gruppo libero su $S$ ha abelianizzazione $\mathbb{Z}^{(S)}$, come mostra la @sec:adj-preserves componendo aggiunti.

## L'anello di gruppo e le unità

Per un anello $R$, le unità formano un gruppo $R^{\times}$, il [[group-of-units|gruppo delle unità]], e un omomorfismo di anelli manda unità in unità. Quindi $R \mapsto R^{\times}$ è un funtore $\mathsf{Ring} \to \mathsf{Grp}$. Ha un aggiunto sinistro.

Sia $G$ un gruppo. L'anello di gruppo $\mathbb{Z}[G]$ è il gruppo abeliano libero $\mathbb{Z}^{(G)}$, con base $e_g$ per $g \in G$, e con prodotto
$$ \Big(\sum_g a_g e_g\Big) \Big(\sum_h b_h e_h\Big) = \sum_{g, h} a_g b_h \, e_{gh} . $$
Il prodotto è bilineare, è associativo poiché lo è $G$, ed $e_1$, dove $1$ è l'identità di $G$, è il suo elemento neutro. Quindi $\mathbb{Z}[G]$ è un anello, commutativo esattamente quando $G$ è abeliano. Ciascun $e_g$ è un'unità, con inverso $e_{g^{-1}}$. L'@exr:adj-group-ring mostra che un omomorfismo di anelli $\mathbb{Z}[G] \to R$ è la stessa cosa di un omomorfismo di gruppi $G \to R^{\times}$, per cui $\mathbb{Z}[G] \dashv (-)^{\times}$. Per esempio, scriviamo il gruppo $\mathbb{Z}/n$ additivamente, in modo che $e_0$ sia l'identità di $\mathbb{Z}[\mathbb{Z}/n]$. Un omomorfismo da $\mathbb{Z}[\mathbb{Z}/n]$ a un anello commutativo $R$ è un elemento $u \in R$ con $u^n = 1$, immagine dell'elemento della base $e_1$ del generatore $1$ di $\mathbb{Z}/n$. Un omomorfismo da $\mathbb{Z}[x]/(x^n - 1)$ a $R$ è la stessa cosa, per la @prop:pring-universal. Quindi i due anelli rappresentano lo stesso funtore su $\mathsf{CRing}$, e $\mathbb{Z}[\mathbb{Z}/n] \cong \mathbb{Z}[x]/(x^n - 1)$ per il @cor:yon-iso, applicato nella categoria opposta.

## Discreto, dimenticante e indiscreto

Il funtore dimenticante $U \colon \mathsf{Top} \to \mathsf{Set}$ ha un aggiunto sinistro e un aggiunto destro. Per un insieme $S$, sia $D(S)$ l'insieme $S$ con la [[discrete-topology|topologia discreta]], in cui ogni sottoinsieme è aperto, e sia $I(S)$ l'insieme $S$ con la [[indiscrete-topology|topologia indiscreta]], in cui solo $\varnothing$ e $S$ sono aperti. Un'applicazione di insiemi $S \to T$ è continua sia come $D(S) \to D(T)$ sia come $I(S) \to I(T)$, quindi $D$ e $I$ sono funtori $\mathsf{Set} \to \mathsf{Top}$.

::: proposition prop:adj-discrete-indiscrete (Spazi discreti e indiscreti)
Valgono le aggiunzioni $D \dashv U \dashv I$. Per un insieme $S$ e uno spazio $X$,
$$ \mathsf{Top}(D(S), X) = \mathsf{Set}(S, U(X)) , \qquad \mathsf{Set}(U(X), S) = \mathsf{Top}(X, I(S)) , $$
dove entrambe le biiezioni mandano un'applicazione in sé stessa.
:::

::: proof
Ogni applicazione $f \colon D(S) \to X$ è continua, poiché $f^{-1}(V)$ è aperto in $D(S)$ per ogni $V$. Ogni applicazione $g \colon X \to I(S)$ è continua, poiché $g^{-1}(\varnothing) = \varnothing$ e $g^{-1}(S) = X$ sono aperti. Quindi in entrambe le uguaglianze i due membri contengono le stesse applicazioni. Le biiezioni sono identità, quindi la naturalità afferma che comporre con un'applicazione continua $u$ e poi dimenticare la topologia è la stessa cosa che prima dimenticare e poi comporre con $U(u)$. Ciò vale perché $U$ non cambia le applicazioni.
:::

::: lean prop:adj-discrete-indiscrete
:::

L'unità di $D \dashv U$ è l'applicazione identità $S \to U(D(S))$, e la counità $D(U(X)) \to X$ è l'applicazione identità sui punti, che è continua dalla topologia discreta alla topologia di $X$. Per $U \dashv I$ l'unità è l'applicazione identità $X \to I(U(X))$, continua verso la topologia indiscreta. La @fig:adj-gallery disegna i tre funtori, con il simbolo $\bot$ tra due funtori quando quello superiore è aggiunto sinistro di quello inferiore.

::: figure fig:adj-gallery {fig=f6-adj-gallery width=0.6}
I tre funtori $D \dashv U \dashv I$ tra insiemi e spazi. Il funtore discreto $D$ e il funtore indiscreto $I$ vanno da $\mathsf{Set}$ a $\mathsf{Top}$, e il funtore dimenticante $U$ torna indietro. $D$ è aggiunto sinistro di $U$, e $U$ è aggiunto sinistro di $I$. Il programma elenca tutte le topologie sugli insiemi con $0$, $1$, $2$ e $3$ punti: ce ne sono rispettivamente $1$, $1$, $4$ e $29$. Per ogni spazio $X$ e ogni insieme $S$ con al massimo $3$ elementi, conta le applicazioni continue $D(S) \to X$ e $X \to I(S)$, e verifica che siano tutte le applicazioni di insiemi $S \to U(X)$ e $U(X) \to S$.
:::

Il funtore discreto $D$ non ha aggiunto sinistro su tutto $\mathsf{Top}$, per la @sec:adj-preserves. Sugli spazi localmente connessi per cammini lo ha. Un'applicazione continua da uno spazio $X$ di questo tipo a uno spazio discreto è costante su ogni [[path-component|componente connessa per cammini]], quindi è un'applicazione dall'insieme $\pi_0(X)$ delle componenti connesse per cammini. Viceversa, le componenti connesse per cammini di uno spazio di questo tipo sono aperte, quindi ogni applicazione costante su di esse è continua (@exr:adj-pi0).

## La diagonale, il prodotto e il coprodotto

Sia $\mathcal{C}$ una categoria, e sia $\Delta \colon \mathcal{C} \to \mathcal{C} \times \mathcal{C}$ il funtore diagonale, con $\Delta(Z) = (Z, Z)$ e $\Delta(f) = (f, f)$. Un morfismo $\Delta(Z) \to (X, Y)$ in $\mathcal{C} \times \mathcal{C}$ è una coppia di morfismi $Z \to X$ e $Z \to Y$. Per la @def:lim-product, tali coppie corrispondono ai morfismi $Z \to X \times Y$, tramite $(f, g) \mapsto \langle f, g \rangle$. Quindi
$$ (\mathcal{C} \times \mathcal{C})(\Delta(Z), (X, Y)) \cong \mathcal{C}(Z, X \times Y) . $$
Quando $\mathcal{C}$ ha prodotti binari, una scelta di un prodotto per ogni coppia è un funtore $\times \colon \mathcal{C} \times \mathcal{C} \to \mathcal{C}$, per il @thm:adj-universal-arrows nella sua forma duale, e $\Delta \dashv \times$. Allo stesso modo, quando $\mathcal{C}$ ha coprodotti binari, $\sqcup \dashv \Delta$:
$$ \mathcal{C}(X \sqcup Y, Z) \cong (\mathcal{C} \times \mathcal{C})((X, Y), \Delta(Z)) , \qquad [f, g] \mapsto (f, g) . $$
La counità di $\Delta \dashv \times$ in $(X, Y)$ è la coppia delle proiezioni $(p_X, p_Y) \colon \Delta(X \times Y) \to (X, Y)$, e la sua unità in $Z$ è l'applicazione diagonale $\langle 1_Z, 1_Z \rangle \colon Z \to Z \times Z$. La @fig:adj-diagonal disegna entrambe le aggiunzioni.

::: figure fig:adj-diagonal {fig=f6-adj-diagonal width=0.85}
Il coprodotto, la diagonale e il prodotto: $\sqcup \dashv \Delta \dashv \times$. A sinistra: una coppia di applicazioni $X \to Z$ e $Y \to Z$, un morfismo $(X, Y) \to \Delta(Z)$ di $\mathsf{Set} \times \mathsf{Set}$, è un'applicazione $X \sqcup Y \to Z$. A destra: una coppia di applicazioni $Z \to X$ e $Z \to Y$, un morfismo $\Delta(Z) \to (X, Y)$, è un'applicazione $Z \to X \times Y$. Il programma prende tutti gli insiemi $X$, $Y$, $Z$ con al massimo $3$ elementi. Verifica che le applicazioni $X \sqcup Y \to Z$, con $X \sqcup Y = (X \times \{1\}) \cup (Y \times \{2\})$, corrispondano biunivocamente alle coppie di applicazioni $X \to Z$ e $Y \to Z$ per restrizione. Verifica inoltre che le applicazioni $Z \to X \times Y$ corrispondano alle coppie $Z \to X$ e $Z \to Y$ tramite le due proiezioni.
:::

In $\mathsf{Set}$ l'aggiunto sinistro è l'unione disgiunta e l'aggiunto destro è il prodotto cartesiano. In $\mathsf{Ab}$ entrambi sono la somma diretta $X \oplus Y$, con unità e counità diverse. Nella categoria di un insieme parzialmente ordinato, entrambi gli aggiunti del funtore diagonale esistono esattamente quando l'insieme parzialmente ordinato ha tutti gli estremi inferiori e superiori binari.

## Esponenziali

In $\mathsf{Set}$, un'applicazione di due variabili è un'applicazione di una variabile i cui valori sono applicazioni. Per insiemi $X$, $Y$ e $Z$, sia $Z^Y$ l'insieme di tutte le applicazioni $Y \to Z$. Un'applicazione $f \colon X \times Y \to Z$ dà la sua forma currificata $\hat f \colon X \to Z^Y$, con $\hat f(x)(y) = f(x, y)$.

::: proposition prop:adj-exponential (La legge esponenziale come aggiunzione)
1. Per ogni insieme $Y$, il funtore $- \times Y \colon \mathsf{Set} \to \mathsf{Set}$ è aggiunto sinistro di $(-)^Y$, con la biiezione $f \mapsto \hat f$ da $\mathsf{Set}(X \times Y, Z)$ a $\mathsf{Set}(X, Z^Y)$.
2. Sia $Y$ uno spazio di Hausdorff localmente compatto, e sia $C(Y, Z)$ lo spazio delle applicazioni continue $Y \to Z$ con la topologia compatto-aperta. Allora $- \times Y \colon \mathsf{Top} \to \mathsf{Top}$ è aggiunto sinistro di $C(Y, -)$, tramite la stessa biiezione $f \mapsto \hat f$.
:::

::: proof
1. L'inversa di $f \mapsto \hat f$ manda $g \colon X \to Z^Y$ in $(x, y) \mapsto g(x)(y)$. Per $u \colon X' \to X$ e $k \colon Z \to Z'$, entrambi i membri dell'@eq:adj-natural mandano $(x', y)$ in $k(f(u(x'), y))$, quindi la biiezione è naturale.
2. Per il punto 1 del @thm:fsp-exponential-law, se $f$ è continua allora ogni $\hat f(x)$ è continua e $\hat f \colon X \to C(Y, Z)$ è continua. Per il punto 2 di tale teorema, con $Y$ localmente compatto di Hausdorff, un'applicazione continua $g \colon X \to C(Y, Z)$ è $\hat f$ per l'applicazione continua $f(x, y) = g(x)(y)$. Quindi $f \mapsto \hat f$ è una biiezione tra le applicazioni continue. La naturalità è il calcolo del punto 1, poiché $C(Y, k)$ è la composizione con $k$ e $u \times 1_Y$ è continua.
:::

::: lean prop:adj-exponential
:::

La counità in $Z$ è l'applicazione di valutazione $\mathrm{ev} \colon Z^Y \times Y \to Z$, $(g, y) \mapsto g(y)$, la trasposta di $1_{Z^Y}$. L'unità in $X$ è $X \to (X \times Y)^Y$, $x \mapsto (y \mapsto (x, y))$. Per l'@eq:adj-transpose, ogni $f \colon X \times Y \to Z$ è $\mathrm{ev} \circ (\hat f \times 1_Y)$, e la @fig:adj-exponential lo mostra per tre insiemi piccoli. La proposizione dà il conteggio $|Z|^{|X| |Y|} = (|Z|^{|Y|})^{|X|}$ per insiemi finiti.

::: figure fig:adj-exponential {fig=f6-adj-exponential width=0.85}
Un'applicazione $X \times Y \to Z$ e la sua forma currificata, su insiemi finiti. A sinistra: un'applicazione $f \colon X \times Y \to Z$ si fattorizza come $\mathrm{ev} \circ (\hat f \times 1_Y)$, dove $\mathrm{ev} \colon Z^Y \times Y \to Z$ valuta e $\hat f \colon X \to Z^Y$ è la forma currificata. La freccia $\hat f \times 1_Y$ è tratteggiata. A destra: $X = \{0, 1, 2\}$, $Y = \{0, 1\}$ e $Z = \{0, 1\}$, con $f(x, y) = 1$ quando $x + y$ è dispari. La griglia mostra i valori di $f$, un punto pieno per $1$, e ogni colonna è l'applicazione $\hat f(x) \colon Y \to Z$. Il programma verifica che la currificazione è una biiezione dalle $2^6 = 64$ applicazioni $X \times Y \to Z$ alle $(2^2)^3 = 64$ applicazioni $X \to Z^Y$, e che $\mathrm{ev} \circ (\hat f \times 1_Y) = f$ per ogni $f$. Verifica inoltre la naturalità in $X$: per $u \colon X' \to X$, la forma currificata di $f \circ (u \times 1_Y)$ è $\hat f \circ u$.
:::

La seconda parte della @prop:adj-exponential è la legge esponenziale di G1 nel linguaggio delle aggiunzioni. Per alcuni spazi $Y$, come $\mathbb{Q}$, il funtore $- \times Y$ non ha aggiunto destro su $\mathsf{Top}$. Il prodotto con $\mathbb{Q}$ non conserva alcune applicazioni quoziente, e la @sec:adj-preserves mostra che un aggiunto sinistro conserva i colimiti, come i quozienti.

Lo stesso schema vale per gli spazi vettoriali. Sia $V$ uno spazio vettoriale su un campo $K$, e sia $\operatorname{Hom}(V, W)$ lo spazio delle applicazioni lineari $V \to W$. Un'applicazione lineare $U \otimes V \to W$ è un'applicazione bilineare $U \times V \to W$, per la definizione del [[tensor-product|prodotto tensoriale]] (@thm:tp-universal). Un'applicazione bilineare $\beta$ è un'applicazione lineare $u \mapsto \beta(u, -)$ da $U$ a $\operatorname{Hom}(V, W)$. Quindi
$$ \mathsf{Vect}_K(U \otimes V, W) \cong \mathsf{Vect}_K(U, \operatorname{Hom}(V, W)) , $$
naturalmente in $U$ e $W$, e $- \otimes V \dashv \operatorname{Hom}(V, -)$.

## Immagini e controimmagini

Un insieme parzialmente ordinato è una categoria, con un morfismo $x \to y$ quando $x \le y$, e un'applicazione monotona è un funtore. Tra insiemi parzialmente ordinati, ogni quadrato di morfismi commuta, quindi la naturalità di un'aggiunzione vale automaticamente. Un'aggiunzione $F \dashv G$ di applicazioni monotone dice
$$ F(x) \le y \iff x \le G(y) . $$

Sia $f \colon X \to Y$ un'applicazione di insiemi, e ordiniamo i sottoinsiemi di $X$ e di $Y$ per inclusione. L'[[set-image|immagine]] $f_\ast(A) = f(A)$ e la [[preimage|controimmagine]] $f^\ast(B) = f^{-1}(B)$ sono monotone, e
$$ f(A) \subseteq B \iff A \subseteq f^{-1}(B) , $$
poiché entrambe affermano che $f(a) \in B$ per ogni $a \in A$. Quindi $f_\ast \dashv f^\ast$. La controimmagine ha anche un aggiunto destro. Sia $\forall_f(A) = \{y \in Y : f^{-1}(\{y\}) \subseteq A\}$. Allora $f^{-1}(B) \subseteq A$ vale esattamente quando ogni $y \in B$ ha la sua fibra in $A$, cioè quando $B \subseteq \forall_f(A)$. Quindi $f_\ast \dashv f^\ast \dashv \forall_f$.

Per la proiezione $f \colon X \times Y \to Y$, un sottoinsieme $A$ di $X \times Y$ è una relazione. Allora $f_\ast(A)$ è l'insieme dei $y$ tali che $(x, y) \in A$ per un certo $x$, e $\forall_f(A)$ è l'insieme dei $y$ tali che $(x, y) \in A$ per ogni $x$. I due quantificatori della logica sono i due aggiunti della controimmagine, un'osservazione di Lawvere (@exr:adj-lawvere). La @sec:adj-galois studia le aggiunzioni tra insiemi parzialmente ordinati in generale.

::: check chk:adj-gallery
1. Calcola l'abelianizzazione del gruppo dei quaternioni $Q_8$, e conta gli omomorfismi da $Q_8$ a $\mathbb{Z}/4$.
2. Sia $f \colon \{1, 2, 3\} \to \{a, b\}$ che manda $1, 2$ in $a$ e $3$ in $b$. Calcola $f_\ast(\{1\})$, $f^\ast(\{a\})$, $\forall_f(\{1, 3\})$ e $\forall_f(\{1, 2\})$.
3. Sia $Y = \{0, 1\}$. Descrivi l'unità $X \to (X \times Y)^Y$ in $X = \{\ast\}$, e conta le applicazioni $X \times Y \to Z$ per $|X| = 2$ e $|Z| = 3$.
:::
