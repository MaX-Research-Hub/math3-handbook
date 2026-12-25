---
title: Soluzioni
source: content/F6-category-theory/05-limits/solutions.md
source_hash: "a84e65c8"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:lim-products
1. L'elemento minimo $0$ è iniziale: $0 \le x$ per ogni $x$, quindi esiste esattamente un morfismo $0 \to x$. Un oggetto terminale sarebbe un elemento massimo, quindi non esiste un oggetto terminale.
2. $\langle f, g \rangle(t) = (t^2, t + 1)$. Per esempio, manda $2$ in $(4, 3)$.
3. Il prodotto è il massimo comun divisore, $1$, e il coprodotto è il minimo comune multiplo, $12$.
:::

::: answer chk:lim-equalizers
1. L'equalizzatore è $\{x : x^2 = x\} = \{0, 1\}$, con la sua inclusione in $\mathbb{R}$.
2. La differenza è $n \mapsto -3n$, con immagine $3\mathbb{Z}$. Quindi il coequalizzatore è $\mathbb{Z} \to \mathbb{Z}/3$.
3. La relazione incolla $x$ a $x + 3$, il che dà le classi $\{0, 3\}$, $\{1, 4\}$ e $\{2, 5\}$. Quindi ci sono $3$ classi.
:::

::: answer chk:lim-pullbacks
1. È l'insieme delle coppie $(m, n) \in \mathbb{Z}^2$ con $m \equiv n \pmod 3$, con le due proiezioni.
2. Le fibre di $f$ sopra $0, 1, 2$ hanno rispettivamente $2, 2, 2$ elementi, e quelle di $g$ hanno $2, 1, 1$ elementi. Quindi $|X \times_Z Y| = 2 \cdot 2 + 2 \cdot 1 + 2 \cdot 1 = 8$.
3. Il pushout è $\{1, 2, 3\}$, con le due inclusioni.
:::

::: answer chk:lim-general
1. Un cono con vertice $T$ è una coppia $t_X \colon T \to X$ e $t_Y \colon T \to Y$ con $f \circ t_X = t_Y$, quindi è determinato da $t_X$. La terna $(X, 1_X, f)$ è un cono. Un cono $(T, t_X, t_Y)$ si fattorizza attraverso di esso tramite $m$ esattamente quando $1_X \circ m = t_X$, quindi $m = t_X$ è l'unica fattorizzazione, e la seconda equazione $f \circ m = t_Y$ è verificata.
2. Una famiglia compatibile è una coppia $(x_1, x_2)$ con $x_1 \in \mathbb{Z}/3$, $x_2 \in \mathbb{Z}/9$ e $x_1 = x_2 \bmod 3$. È determinata da $x_2$, quindi il limite ha $9$ elementi e la sua proiezione su $\mathbb{Z}/9$ è una biiezione. La famiglia di $5$ è $(5 \bmod 3^n)_n = (2, 5, 5, 5, \dots)$.
3. Un cono con vertice $T$ è un'applicazione $t \colon T \to X$ con $g \cdot t(\tau) = t(\tau)$ per ogni $g$ e $\tau$. Quindi $t$ assume valori nell'insieme $X^G$ dei punti fissi, e il cono si fattorizza attraverso l'inclusione $X^G \to X$ in un solo modo. Per la @prop:lim-set, il colimite è il quoziente di $X$ rispetto alla relazione generata da $x \sim g \cdot x$, che è già una relazione di equivalenza. Le sue classi sono le orbite.
:::

::: answer chk:lim-construction
1. Il primo prodotto è $X \times Y$, un fattore per ogni oggetto. Il secondo ha un fattore per ogni morfismo: $1_X$, $1_Y$, $f$ e $g$, quindi è $X \times Y \times Y \times Y$. Allora $s(x, y) = (x, y, y, y)$ e $t(x, y) = (x, y, f(x), g(x))$. Coincidono quando $y = f(x) = g(x)$. Quindi l'equalizzatore è l'insieme delle coppie $(x, f(x))$ con $f(x) = g(x)$, una copia dell'equalizzatore di $f$ e $g$.
2. L'estremo inferiore è l'interno di $(0, 1) \cap (2, 3) = \varnothing$, l'insieme vuoto. L'estremo superiore è l'unione $(0, 1) \cup (2, 3)$, che è aperta.
3. Un omomorfismo $\mathbb{Q} \to K$ è iniettivo, quindi $K$ contiene una copia di $\mathbb{Q}$, e $n \cdot 1 \ne 0$ per $n \ne 0$. Quindi $K$ ha caratteristica $0$. Viceversa, se $K$ ha caratteristica $0$, ogni $n \cdot 1$ con $n \ne 0$ è invertibile, e $m/n \mapsto (m \cdot 1)(n \cdot 1)^{-1}$ è un omomorfismo ben definito.
:::

::: answer chk:lim-preservation
1. No. Le inclusioni sono $n \mapsto (n, 0)$ e $n \mapsto (0, n)$. L'applicazione dall'unione disgiunta $\mathbb{Z} \sqcup \mathbb{Z}$ a $\mathbb{Z} \oplus \mathbb{Z}$ non raggiunge $(1, 1)$ e manda entrambi gli zeri in $(0, 0)$. Un coprodotto di insiemi renderebbe questa applicazione una biiezione.
2. Ogni applicazione da uno spazio con un solo punto è continua, quindi $h \mapsto h(\ast)$ è una biiezione da $\operatorname{Hom}(\{\ast\}, X)$ all'insieme $X$. Per un'applicazione continua $f \colon X \to Y$, l'applicazione $f \circ h$ è mandata in $f(h(\ast))$, quindi le biiezioni formano un isomorfismo naturale.
3. Il prodotto è $X \times Y$, con $2$ elementi e $G$ che agisce sulla prima coordinata. Ha $1$ orbita. Il coprodotto è l'unione disgiunta, con $3$ elementi e $2$ orbite.
:::

::: answer chk:lim-filtered
1. Il primo insieme parzialmente ordinato è filtrante: ha l'elemento massimo $c$, un oggetto terminale. Il secondo non lo è, poiché $a$ e $b$ non hanno maggiorante.
2. Le coppie $(n, x)$ e $(n + 1, 2x)$ sono in relazione tramite il morfismo $n \to n + 1$ e dall'identità di $n + 1$. L'applicazione $[(n, x)] \mapsto x / 2^n$ è ben definita, poiché $2x / 2^{n+1} = x / 2^n$. Le applicazioni della catena sono iniettive, quindi per la @prop:lim-filtered-set, $(n, x)$ e $(m, y)$ con $n \le m$ appartengono alla stessa classe esattamente quando $2^{m - n} x = y$, cioè quando $x / 2^n = y / 2^m$. Quindi l'applicazione è iniettiva. È anche suriettiva, poiché $a / 2^n$ è l'immagine di $(n, a)$.
3. La classe di $3 \in \mathbb{Z}/8$ è $3/8$ in $\mathbb{Z}[1/2] / \mathbb{Z}$. Il suo ordine è $8$.
:::

## Esercizi

::: solution exr:lim-grp-terminal
Ogni gruppo ha esattamente un omomorfismo verso il gruppo banale, e il gruppo banale ha esattamente un omomorfismo $e \mapsto e$ verso ogni gruppo. Quindi è terminale e iniziale.

In $\mathsf{Ring}$, l'anello $\mathbb{Z}$ è iniziale: un omomorfismo deve mandare $1$ in $1$, quindi è dato da $n \mapsto n \cdot 1$. L'anello nullo $\{0\}$, con $1 = 0$, è terminale. Non sono isomorfi, poiché $\mathbb{Z}$ ha più di un elemento.
:::

::: solution exr:lim-poset-product
Le proiezioni sono monotone. Siano $f \colon T \to P$ e $g \colon T \to Q$ monotone. L'applicazione $t \mapsto (f(t), g(t))$ è monotona, poiché da $t \le t'$ segue $f(t) \le f(t')$ e $g(t) \le g(t')$. È l'unica applicazione con le due proiezioni $f$ e $g$, come in $\mathsf{Set}$. Il prodotto di due ordini totali con due elementi ciascuno non è totale: $(0, 1)$ e $(1, 0)$ non sono confrontabili.
:::

::: solution exr:lim-z-equalizer
L'equalizzatore è $\{n : 4n = 10n\} = \{n : 6n = 0\} = \{0\}$. Il coequalizzatore in $\mathsf{Ab}$ è $\mathbb{Z} / \operatorname{im}(f - g) = \mathbb{Z} / 6\mathbb{Z}$, con l'applicazione quoziente.

Ogni omomorfismo $\mathbb{Z} \to \mathbb{Z}$ è $n \mapsto a n$, con $a$ immagine di $1$. Per $n \mapsto a n$ e $n \mapsto b n$, l'equalizzatore è $\{n : (a - b) n = 0\}$. Questo è $\mathbb{Z}$ quando $a = b$, e $\{0\}$ altrimenti.
:::

::: solution exr:lim-sets-two-three
Un coprodotto è $X \sqcup Y = (X \times \{1\}) \cup (Y \times \{2\})$, con $5$ elementi. Un prodotto è $X \times Y$, con $6$ coppie. Ci sono $4^5 = 1024$ applicazioni $X \sqcup Y \to Z$, e $4^2 \cdot 4^3 = 1024$ coppie di applicazioni. I due numeri coincidono, poiché la proprietà universale del coprodotto fornisce una biiezione $\operatorname{Hom}(X \sqcup Y, Z) \to \operatorname{Hom}(X, Z) \times \operatorname{Hom}(Y, Z)$, $h \mapsto (h \circ \iota_1, h \circ \iota_2)$.
:::

::: solution exr:lim-mono-kernel-pair
Il quadrato commuta, poiché $f \circ 1_X = f \circ 1_X$. È un pullback quando, per tutti $a, b \colon T \to X$ con $f \circ a = f \circ b$, esiste esattamente un $m \colon T \to X$ tale che $1_X \circ m = a$ e $1_X \circ m = b$. Un tale $m$ esiste esattamente quando $a = b$, e in tal caso è $m = a$. Quindi il quadrato è un pullback esattamente quando $f \circ a = f \circ b$ implica $a = b$, cioè quando $f$ è un monomorfismo.

In $\mathsf{Set}$, il pullback di $f$ rispetto a sé stesso è $\{(x, x') : f(x) = f(x')\}$. Contiene la diagonale e, quando $f$ non è iniettiva, contiene anche coppie con $x \ne x'$.
:::

::: solution exr:lim-cring-coproduct
Per sommi capi. La moltiplicazione di $A \otimes_{\mathbb{Z}} B$ è ben definita per la proprietà universale del prodotto tensoriale, applicata due volte, e rende $A \otimes_{\mathbb{Z}} B$ un anello commutativo con unità $1 \otimes 1$. Le due applicazioni sono omomorfismi di anelli. Siano $\varphi \colon A \to R$ e $\psi \colon B \to R$ omomorfismi di anelli in un anello commutativo. L'applicazione $(a, b) \mapsto \varphi(a) \psi(b)$ è additiva in ciascuna variabile, quindi induce un'applicazione additiva $h$ con $h(a \otimes b) = \varphi(a) \psi(b)$. Rispetta i prodotti di elementi $a \otimes b$ poiché $R$ è commutativo, e quindi, per additività, di tutti gli elementi. Soddisfa $h(a \otimes 1) = \varphi(a)$ e $h(1 \otimes b) = \psi(b)$. È unica, poiché gli elementi $a \otimes b = (a \otimes 1)(1 \otimes b)$ generano $A \otimes_{\mathbb{Z}} B$ come gruppo.

Il coprodotto di $\mathbb{Z}[x]$ e $\mathbb{Z}[y]$ è $\mathbb{Z}[x, y]$: un omomorfismo $\mathbb{Z}[x, y] \to R$ è una coppia di elementi di $R$, e quindi una coppia di omomorfismi da $\mathbb{Z}[x]$ e $\mathbb{Z}[y]$. Il coprodotto di $\mathbb{Z}/2$ e $\mathbb{Z}/3$ è l'anello nullo. Un anello che riceve omomorfismi da entrambi soddisfa $2 = 0$ e $3 = 0$, quindi $1 = 3 - 2 = 0$, ed è l'anello nullo.
:::

::: solution exr:lim-divisibility-lattice
Un estremo inferiore in questo ordine è un massimo comun divisore. Sia $S \subseteq \mathbb{N}$ non vuoto. Il sottogruppo di $\mathbb{Z}$ generato da $S$ è $d \mathbb{Z}$ per un $d \ge 0$. Allora $d$ divide ogni elemento di $S$, e $d$ è una somma di multipli di elementi di $S$. Quindi ogni divisore comune di $S$ divide $d$, e $d$ è l'estremo inferiore. L'insieme vuoto ha come estremo inferiore $0$, l'elemento massimo, poiché ogni $n$ divide $0$. Per la @prop:lim-complete-lattice l'insieme parzialmente ordinato è un reticolo completo.

Il prodotto di tutti i primi è il loro massimo comun divisore, $1$. Il loro coprodotto è il loro estremo superiore. L'unico numero che ogni primo divide è $0$, quindi il coprodotto è $0$. Il prodotto della famiglia vuota è l'oggetto terminale $0$ e il suo coprodotto è l'oggetto iniziale $1$.
:::

::: solution exr:lim-grp-coproduct
Per l'@ex:lim-coproducts, $\mathbb{Z} \ast \mathbb{Z}$ è il gruppo libero su $a = \iota_1(1)$ e $b = \iota_2(1)$. L'applicazione manda i due elementi nulli di $\mathbb{Z} \sqcup \mathbb{Z}$ nell'identità $e$, quindi non è iniettiva. La sua immagine è l'insieme delle potenze di $a$ e di $b$. La parola ridotta $a b$ non appartiene a nessuno dei due, quindi l'applicazione non è suriettiva. Un coprodotto in $\mathsf{Set}$ renderebbe questa applicazione una biiezione, quindi $(U(\mathbb{Z} \ast \mathbb{Z}), U(\iota_1), U(\iota_2))$ non è un coprodotto.
:::

::: solution exr:lim-wedge-pushout
L'unione disgiunta $X \sqcup Y$ con le inclusioni $\iota_X$, $\iota_Y$ è un coprodotto in $\mathsf{Top}$, per il @thm:lim-top. Sia $q \colon X \sqcup Y \to X \vee Y$ l'applicazione quoziente che incolla $x_0$ a $y_0$, e siano $j_X = q \circ \iota_X$ e $j_Y = q \circ \iota_Y$. Coincidono sul punto, poiché $q(x_0) = q(y_0)$. Siano $a \colon X \to T$ e $b \colon Y \to T$ continue con $a(x_0) = b(y_0)$. L'applicazione $[a, b] \colon X \sqcup Y \to T$ è continua ed è costante sulle classi di $q$. Per G1, il @thm:spq-quotient-universal, si fattorizza come $m \circ q$ per un unico $m$ continuo. Allora $m \circ j_X = a$ e $m \circ j_Y = b$. Un altro tale $m'$ soddisfa $m' \circ q = [a, b]$, quindi $m' = m$, poiché $q$ è suriettiva.
:::

::: solution exr:lim-colimits-construction
Definiamo $\sigma, \tau \colon \coprod_{u \colon i \to j} D(i) \to \coprod_i D(i)$ sulla somma di $u$ mediante $\sigma \circ \iota_u = \iota_i$ e $\tau \circ \iota_u = \iota_j \circ D(u)$. Sia $c \colon \coprod_i D(i) \to S$ un coequalizzatore di $\sigma$ e $\tau$, e sia $s_i = c \circ \iota_i$. Per $u \colon i \to j$,
$$ s_j \circ D(u) = c \circ \tau \circ \iota_u = c \circ \sigma \circ \iota_u = s_i , $$
quindi $(S, s)$ è un cocono. Sia $(T, t)$ un cocono, e sia $h \colon \coprod_i D(i) \to T$ il morfismo tale che $h \circ \iota_i = t_i$. Allora $h \circ \sigma \circ \iota_u = t_i = t_j \circ D(u) = h \circ \tau \circ \iota_u$ per ogni $u$, quindi $h \circ \sigma = h \circ \tau$. Esiste esattamente un $m \colon S \to T$ con $m \circ c = h$, e allora $m \circ s_i = t_i$. Se inoltre $m' \circ s_i = t_i$ per ogni $i$, allora $m' \circ c = h$ per la proprietà del coprodotto, e $m' = m$ poiché $c$ è un epimorfismo.

In $\mathsf{Set}$ il coprodotto è l'insieme delle coppie $(i, x)$ e il coequalizzatore incolla $\sigma(u, x) = (i, x)$ a $\tau(u, x) = (j, D(u)(x))$. Questa è la relazione della @prop:lim-set.
:::

::: solution exr:lim-hom-colimits
Il diagramma $i \mapsto \operatorname{Hom}(D(i), X)$ ha forma $J^{\mathrm{op}}$: un morfismo $u \colon i \to j$ induce l'applicazione $h \mapsto h \circ D(u)$ da $\operatorname{Hom}(D(j), X)$ a $\operatorname{Hom}(D(i), X)$. Per la @prop:lim-set, il suo limite è l'insieme delle famiglie $(h_i)$ tali che $h_j \circ D(u) = h_i$ per ogni $u$. Una simile famiglia è un cocono su $D$ con vertice $X$. Per la proprietà del colimite, è della forma $(h \circ s_i)_i$ per un unico $h \colon S \to X$. Quindi l'applicazione è una biiezione. Come nella dimostrazione del @thm:lim-hom-preserves, la biiezione è un isomorfismo di coni, dunque $\operatorname{Hom}(S, X)$ con le applicazioni $h \mapsto h \circ s_i$ è un limite. Un colimite in $\mathcal{C}$ è un limite in $\mathcal{C}^{\mathrm{op}}$, quindi $\operatorname{Hom}(-, X)$ manda colimiti in limiti.

Per un coequalizzatore $q \colon B \to Q$ di $f, g \colon A \to B$ in $\mathsf{Grp}$, gli omomorfismi $Q \to X$ corrispondono, tramite $h \mapsto h \circ q$, agli omomorfismi $k \colon B \to X$ tali che $k \circ f = k \circ g$.
:::

::: solution exr:lim-pushout-pasting
*Enunciato.* Nel diagramma della @prop:lim-pasting, con entrambi i quadrati commutativi, supponiamo che il quadrato sinistro sia un pushout. Allora il quadrato destro è un pushout esattamente quando il rettangolo esterno è un pushout.

*Dimostrazione.* In $\mathcal{C}^{\mathrm{op}}$ le frecce si invertono e il diagramma diventa due quadrati affiancati con $F$ nell'angolo di partenza. Il quadrato sinistro di $\mathcal{C}$ diventa il quadrato destro di $\mathcal{C}^{\mathrm{op}}$ e i pushout in $\mathcal{C}$ sono pullback in $\mathcal{C}^{\mathrm{op}}$. Quindi l'enunciato è la @prop:lim-pasting in $\mathcal{C}^{\mathrm{op}}$ e vale per il @thm:cat-duality.

*Incollamento.* Sia $P = B \sqcup_A C$ il pushout di $A \to B$ e $A \to C$, e sia $Q = P \sqcup_C E$ il pushout di $C \to P$ e $C \to E$. I due quadrati formano un diagramma come sopra, nel quale il quadrato sinistro è un pushout. Il quadrato destro è un pushout, quindi anche il rettangolo esterno lo è. Perciò $Q$ è un pushout di $A \to B$ e del composto $A \to C \to E$, cioè $Q \cong B \sqcup_A E$.
:::

::: solution exr:lim-filtered-groups
1. Siano $(k, u, v)$ e $(k', u', v')$ due scelte. Per il @lem:lim-finite-cocone, il diagramma finito formato da $i$, $j$, $k$, $k'$ e i quattro morfismi ammette un cocono, con $a \colon k \to m$ e $a' \colon k' \to m$, dove $a \circ u = a' \circ u'$ e $a \circ v = a' \circ v'$. Allora $D(a)$ manda $D(u)(x) D(v)(y)$ in $D(a u)(x) D(a v)(y)$, e $D(a')$ manda $D(u')(x) D(v')(y)$ nello stesso elemento. Quindi le due classi sono uguali. Un rappresentante diverso $(i', x')$ di $[i, x]$ soddisfa $D(w)(x) = D(w')(x')$ per un opportuno $w \colon i \to l$ e $w' \colon i' \to l$, e il prodotto può essere calcolato in un oggetto dopo $l$ e $j$ tramite i composti attraverso $w$ e $w'$. Quindi la legge è ben definita. Tre elementi qualsiasi hanno rappresentanti in un unico $D(k)$, per la condizione 2, e lì la legge è quella del gruppo $D(k)$. Quindi è associativa, con identità $[i, e]$ e inverso $[i, x^{-1}]$.
2. Ogni $s_i$ è un omomorfismo: prendi $k = i$ e $u = v = 1_i$. Sia $t_i \colon D(i) \to H$ un cocono di omomorfismi e sia $h([i, x]) = t_i(x)$ l'applicazione tra insiemi. Allora
$$ h([i, x] \cdot [j, y]) = t_k(D(u)(x)) \, t_k(D(v)(y)) = t_i(x) \, t_j(y) , $$
quindi $h$ è un omomorfismo. È unico, poiché lo è come applicazione tra insiemi. Per la creazione, una struttura di gruppo su un altro colimite di insiemi è trasportata da $S$ come nella dimostrazione della @prop:lim-grp-creates. Un cocono $(T, t)$ di gruppi che è un colimite di insiemi è isomorfo come insieme a $S$ tramite un $m$ con $m \circ s_i = t_i$, e il calcolo qui sopra mostra che $m$ è un omomorfismo. Quindi $(T, t)$ è un colimite in $\mathsf{Grp}$ e il funtore riflette i colimiti filtranti.
3. Due elementi dell'unione di una catena di gruppi abeliani appartengono a un gruppo della catena, dove commutano. La catena $\mathbb{Z}/2 \subseteq \mathbb{Z}/4 \subseteq \mathbb{Z}/8 \subseteq \cdots$ di gruppi finiti, con le applicazioni $x \mapsto 2x$, ha come colimite il gruppo infinito di Prüfer.
:::

::: solution exr:lim-fields-square
Un omomorfismo $\mathbb{F}_4 \to \mathbb{F}_4$ fissa $\mathbb{F}_2$ e manda una radice $\omega$ di $x^2 + x + 1$ in una radice, $\omega$ oppure $\omega^2$. Quindi ci sono $2$ omomorfismi, l'identità e $x \mapsto x^2$.

Sia $(P, p_1, p_2)$ un prodotto di $\mathbb{F}_4$ con sé stesso. Allora $p_1 \colon P \to \mathbb{F}_4$ è iniettiva, quindi $P$ è isomorfo a un sottocampo di $\mathbb{F}_4$: a $\mathbb{F}_2$ oppure a $\mathbb{F}_4$. Per la proprietà del prodotto, gli omomorfismi $\mathbb{F}_4 \to P$ corrispondono alle coppie di omomorfismi $\mathbb{F}_4 \to \mathbb{F}_4$, e ce ne sono $4$ di tali coppie. Ma non esistono omomorfismi $\mathbb{F}_4 \to \mathbb{F}_2$, e ci sono solo $2$ omomorfismi $\mathbb{F}_4 \to \mathbb{F}_4$. Questa è una contraddizione.

La dimostrazione della @prop:lim-fields confronta le caratteristiche. Qui entrambi i fattori hanno caratteristica $2$, quindi un campo di caratteristica $2$ potrebbe avere morfismi verso entrambi, e bisogna invece contare i morfismi.
:::

::: solution exr:lim-kan
1. Per $f \colon T \to T'$, sia $\Delta f$ la trasformazione naturale con componente $f$ in ogni $i$. I suoi quadrati di naturalità dicono $1_{T'} \circ f = f \circ 1_T$. Le leggi dei funtori valgono componente per componente. Una trasformazione naturale $\Delta T \Rightarrow D$ è una famiglia $t_i \colon T \to D(i)$ con $D(u) \circ t_i = t_j \circ 1_T$, che è un cono, come nella @sec:lim-general.
2. Per $\alpha \colon D \Rightarrow D'$, i morfismi $\alpha_i \circ p_i$ formano un cono su $D'$, poiché $D'(u) \circ \alpha_i \circ p_i = \alpha_j \circ D(u) \circ p_i = \alpha_j \circ p_j$. Sia $\lim \alpha$ la sua unica fattorizzazione attraverso $\lim D'$. Le leggi dei funtori seguono dall'unicità delle fattorizzazioni. La biiezione manda $h \colon T \to \lim D$ nel cono $(p_i \circ h)_i$. Per $g \colon T' \to T$ manda $h \circ g$ in $(p_i \circ h \circ g)_i$, e per $\alpha$ manda $\lim \alpha \circ h$ in $(\alpha_i \circ p_i \circ h)_i$. Queste sono le azioni di $g$ e $\alpha$ sui coni, quindi la biiezione è naturale.
3. Per la categoria discreta con due oggetti, il funtore manda una coppia di insiemi $(A, B)$ in $A \times B$, e una coppia di applicazioni $(f, g)$ in $f \times g$. Per la coppia parallela, manda $f, g \colon X \to Y$ nell'equalizzatore $\{x : f(x) = g(x)\}$, e un morfismo $(\alpha_0, \alpha_1)$ nella restrizione di $\alpha_0$ agli equalizzatori.
:::

::: solution exr:lim-compactly-generated
Per sommi capi.

1. Sia $(S, s)$ un colimite in $\mathsf{Top}$ di spazi compattamente generati $D(i)$, e sia $A \subseteq S$ tale che $u^{-1}(A)$ sia chiuso per ogni $u \colon K \to S$. Per $v \colon K \to D(i)$, l'insieme $v^{-1}(s_i^{-1}(A)) = (s_i \circ v)^{-1}(A)$ è chiuso. Poiché $D(i)$ è compattamente generato, $s_i^{-1}(A)$ è chiuso, e $A$ è chiuso nella topologia finale. Quindi $S$ è compattamente generato, ed è un colimite nella sottocategoria piena $\mathsf{CG}$.
2. Gli insiemi chiusi di $kX$ sono chiusi per unioni finite e intersezioni arbitrarie, poiché lo sono le controimmagini, quindi $kX$ è uno spazio. Un insieme chiuso di $X$ è chiuso in $kX$, quindi l'identità $kX \to X$ è continua. Un'applicazione $u \colon K \to X$ è continua verso $kX$ per definizione. Quindi le applicazioni dagli spazi compatti di Hausdorff a $X$ e a $kX$ sono le stesse, e $kX$ è compattamente generato. Per un $T$ compattamente generato e un'applicazione continua $f \colon T \to X$, sia $A$ chiuso in $kX$. Per ogni $u \colon K \to T$, l'applicazione $f \circ u$ va da $K$ a $X$, quindi $u^{-1}(f^{-1}(A))$ è chiuso, e $f^{-1}(A)$ è chiuso in $T$.
3. Sia $(L, p)$ un limite in $\mathsf{Top}$. Le applicazioni $p_i$ da $kL$ sono continue, quindi formano un cono in $\mathsf{CG}$. Un cono da un $T$ compattamente generato si fattorizza attraverso $L$ tramite un'applicazione continua $m$, che è continua in $kL$ per il punto 2. È unica, poiché lo è in $\mathsf{Top}$.
:::

::: solution exr:lim-coeq-compute
1. La relazione incolla $0 \sim 1$, $1 \sim 2$, $2 \sim 0$, $3 \sim 5$ e $4 \sim 6$. Le classi sono $\{0, 1, 2\}$, $\{3, 5\}$, $\{4, 6\}$ e $\{7\}$, quindi ci sono $4$ classi. `Coequalizer` restituisce i numeri delle classi $(0, 0, 0, 1, 2, 1, 2, 3)$.
2. Scrivi $b$ per il punto di $B$ e $c_0, c_1, c_2$ per i punti di $C$. L'elemento $0$ di $A$ incolla $b$ a $c_0$, e $1$ incolla $b$ a $c_2$. Quindi le classi sono $\{b, c_0, c_2\}$ e $\{c_1\}$, e `Pushout` trova $2$ classi.
3. Ciascuna coppia abbassa il numero di classi al massimo di uno, quindi $5$ coppie lasciano almeno $8 - 5 = 3$ classi. Perché ce ne siano esattamente $3$, ogni coppia deve unire due classi diverse. La tabella $g = (1, 2, 5, 6, 7)$ funziona: dà le classi $\{0, 1, 2, 5\}$, $\{3, 6\}$ e $\{4, 7\}$.
:::

::: solution exr:lim-lean-terminal
I due morfismi sono quelli verso gli oggetti terminali, ed entrambi i composti sono morfismi in un oggetto terminale, quindi `hom_ext` dimostra che sono uguali alle identità:

```lean
import Mathlib.CategoryTheory.Limits.Shapes.IsTerminal
open CategoryTheory Limits

example {C : Type*} [Category C] {T T' : C} (hT : IsTerminal T) (hT' : IsTerminal T') : T ≅ T' where
  hom := hT'.from T
  inv := hT.from T'
  hom_inv_id := hT.hom_ext _ _
  inv_hom_id := hT'.hom_ext _ _

example {C : Type*} [Category C] {T T' : C} (hT : IsTerminal T) (hT' : IsTerminal T') : T ≅ T' :=
  hT.uniqueUpToIso hT'
```

Il campo `hom_inv_id` richiede `hom ≫ inv = 𝟙 T`, due morfismi $T \to T$ nell'oggetto terminale $T$, che è il ragionamento della @prop:lim-terminal-unique.
:::
