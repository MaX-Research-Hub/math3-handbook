---
title: Soluzioni
source: content/F2-logic/05-first-order-languages/solutions.md
source_hash: "73cf35da"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:fol-terms
1. La forma polacca è $\cdot S + x S S 0 + y 0$. Il suo peso è $-1 + 0 - 1 + 1 + 0 + 0 + 1 - 1 + 1 + 1 = 1$, come per ogni termine.
2. $+ + x y z$ è il termine $(x + y) + z$. $+ x + y$ ha peso $0$ e non è un termine: il $+$ interno non ha il suo secondo argomento. $S S S 0$ è il termine $S(S(S(0)))$. $\cdot 0$ ha peso $0$ e non è un termine.
3. Il peso è $k \cdot (1 - 2) + V = 1$, dove $V$ è il numero di occorrenze di variabili. Quindi $V = k + 1$.
:::

::: answer chk:fol-formulas
1. La forma ufficiale è $\forall x \, (R x c \to \exists y \, \neg R f y x)$. Le sue sottoformule sono la formula stessa, $(R x c \to \exists y \, \neg R f y x)$, $R x c$, $\exists y \, \neg R f y x$, $\neg R f y x$ e $R f y x$.
2. In $\exists x \, (x < y)$ entrambe le occorrenze di $x$ sono legate e $y$ è libera. In $\forall y \, (y < x)$ entrambe le occorrenze di $y$ sono legate e $x$ è libera. Quindi $\operatorname{FV} = \{x, y\}$.
3. $\forall x \, (x = x)$, $\exists y \, \forall x \, (x = y)$ e $0 < S(0)$ sono enunciati. $\forall x \, (x = y)$ ha la variabile libera $y$.
:::

::: answer chk:fol-structures
1. $f^{\mathfrak{A}}(f^{\mathfrak{A}}(0)) = f^{\mathfrak{A}}(1) = 2$. Le coppie $(1, 2)$ e $(2, 2)$ sono in $R^{\mathfrak{A}}$, quindi $b = 1$ e $b = 2$.
2. Una struttura è una relazione su $\{0, 1, 2\}$, quindi ce ne sono $2^9 = 512$. Gli ordini totali stretti sono $3! = 6$, uno per ogni ordine dei tre elementi.
3. No: l'universo di una struttura non è vuoto, e $c$ richiede un elemento. Con un solo elemento $0$, le scelte sono $c = 0$, $f(0) = 0$, e $R = \varnothing$ oppure $R = \{(0, 0)\}$: due strutture.
:::

::: answer chk:fol-satisfaction
1. $\exists x \, R(x, x)$ è vero, con $x = 2$. Il secondo enunciato è vero: $1$ ha un arco da $0$, $2$ da $1$ e $3$ da $0$.
2. Sono entrambi veri. Nessuna coppia di vertici ha archi in entrambe le direzioni, e $d$ non ha archi entranti.
3. $\exists y \, (x < y)[s]$ è vera, con $y = 2$; la clausola 7 sostituisce $s(y)$, quindi il valore $0$ non viene mai usato. $(x < y)[s]$ dice $1 < 0$, che è falso; qui $s(y)$ viene usato.
:::

::: answer chk:fol-models
1. Prendi l'universo $\{0, 1\}$ e $R$ la relazione di uguaglianza $\{(0, 0), (1, 1)\}$. Per ogni $x$ si ha $y = x$, ma nessun $y$ soddisfa $R(0, y)$ e $R(1, y)$.
2. È valida. Se qualche $a$ non soddisfa $R$, prendi $x = a$: allora $R(x)$ è falsa e l'implicazione è vera. Se invece tutti gli elementi soddisfano $R$, allora $\forall y \, R(y)$ è vera, e ogni $x$ funziona; ce n'è almeno uno, poiché l'universo non è vuoto.
3. $\forall x \, \forall y \, \forall z \, ((x = y \vee x = z) \vee y = z)$, che è logicamente equivalente a $\neg \lambda_3$.
:::

::: answer chk:fol-substitution
1. La $y$ libera è quella in $R(x, y)$, quindi il risultato è $\forall x \, R(x, f(x)) \wedge \exists y \, R(y, x)$. Il termine $f(x)$ non è sostituibile: la $y$ libera è nell'ambito di $\forall x$, e $x$ è una variabile di $f(x)$. Il risultato dice qualcosa di diverso da quello che si voleva.
2. No. La $x$ libera in $R(z, x)$ è nell'ambito di $\exists z$, e $z$ è una variabile di $f(z)$.
3. Prendi $\varphi = R(x)$ e $t = c$. La formula $\exists x \, R(x) \to R(c)$ è falsa nella struttura $\{0, 1\}$ con $R = \{1\}$ e $c = 0$.
:::

::: answer chk:fol-isomorphism
1. Solo l'identità. Un isomorfismo conserva la formula «$x$ è l'elemento minore» e il suo valore per ogni elemento, quindi manda $0$ in $0$. Poi manda $\{1, 2\}$ in sé stesso e conserva l'ordine, quindi fissa $1$ e $2$.
2. $\forall x \, \exists y \, (x < y)$ è vero in $(\mathbb{N}, <)$ e falso nell'ordine su quattro elementi. Per $\exists x \, \forall y \, \neg (x < y)$, «c'è un elemento massimo», è il contrario.
3. Rinomina la seconda $x$ in $y$: $\exists x \, R(x) \to \exists y \, S(y)$. Estraendo prima $\exists x$ si ottiene $\forall x \, \exists y \, (R(x) \to S(y))$. Estraendo prima $\exists y$ si ottiene $\exists y \, \forall x \, (R(x) \to S(y))$.
:::

## Esercizi

::: solution exr:fol-terms-formulas
1. Un termine: $S(x) + y \cdot 0$.
2. Nessuna delle due. Il suo peso è $0 - 1 + 1 = 0$, quindi non è un termine, e non ha simboli di relazione.
3. Una formula: $S(0) < x + y$.
4. Nessuna delle due: $=$ richiede due termini, e dopo di esso c'è solo $x$.
5. Una formula: $\exists x \, (x < y \to \forall y \, (x = y))$.
6. Nessuna delle due: $0$ è un simbolo di costante, e un quantificatore richiede una variabile.
7. Una formula: $\neg (x \cdot x = S(0))$.
:::

::: solution exr:fol-free-variables
1. $\{y\}$: la $y$ in $R(x, y)$ è libera, e l'altra $y$ è legata da $\exists y$.
2. $\{x\}$: la $x$ in $R(x, c)$ è fuori dall'ambito di $\exists x$.
3. $\varnothing$, quindi è un enunciato.
4. $\{x, z\}$: $x$ è libera nella prima parte, e $z$ è libera nella seconda parte.

La formula del punto 2 è un esempio: $x$ è libera in $R(x, c)$ e legata in $\exists x \, R(x, x)$.
:::

::: solution exr:fol-evaluate-four
1. Vero: $f(c) = 1$, e $f(f(f(f(0)))) = f(f(f(1))) = f(f(2)) = f(3) = 1$.
2. Vero, con $y = f(x)$: le coppie $(0, 1)$, $(1, 2)$, $(2, 3)$ e $(3, 1)$ sono in $R^{\mathfrak{A}}$.
3. Falso: $(0, 1)$ e $(1, 2)$ sono in $R^{\mathfrak{A}}$, ma $(0, 2)$ non lo è.
4. Falso: nessuna coppia $(b, 0)$ è in $R^{\mathfrak{A}}$.
5. Falso per $x = d$, $y = a$, $z = b$: gli archi $(d, a)$ e $(a, b)$ esistono, ma $(b, d)$ no.
6. Falso: gli archi sono $(a, b)$, $(b, c)$, $(c, a)$ e $(d, a)$, e nessuno ha il suo inverso.
7. Vero: ogni vertice ha un arco uscente.
:::

::: solution exr:fol-evaluate-z5
1. Vero in entrambe, con $y = -x$.
2. Vero in $\mathbb{Z}_5$: $1 \cdot 1 = 2 \cdot 3 = 4 \cdot 4 = 1$. Falso in $\mathbb{Z}_6$ per $x = 2$, poiché $2y$ è pari modulo $6$.
3. Vero in $\mathbb{Z}_5$, poiché $5$ è primo (F1, Capitolo 9). Falso in $\mathbb{Z}_6$: $2 \cdot 3 = 0$.
4. Vero in entrambe, con $x = 2$: $2 \cdot 2 = 4$.
5. Vero in $\mathbb{Z}_5$. Falso in $\mathbb{Z}_6$ per $x = 1$.
6. Falso in entrambe. I quadrati sono $0, 1, 4$ modulo $5$ e $0, 1, 3, 4$ modulo $6$, quindi $x = 2$ non ha radice quadrata.
:::

::: solution exr:fol-count-structures
1. $2 \cdot 2^2 \cdot 2^4 = 128$: due scelte per $c$, quattro funzioni per $f$, sedici relazioni per $R$.
2. Ci sono $n$ scelte per la costante e $n^{n^2}$ funzioni $A^2 \to A$, quindi $n \cdot n^{n^2}$ strutture; per $n = 2$ si ha $2 \cdot 2^4 = 32$.
3. I modelli sono le relazioni simmetriche. Una relazione simmetrica è determinata dalle sue tre coppie $(a, a)$ e dai suoi tre insiemi $\{a, b\}$ con $a \neq b$, quindi ce ne sono $2^6 = 64$.
:::

::: solution exr:fol-write-sentences
1. $\exists x \, \exists y \, \exists z \, (((\neg (x = y) \wedge \neg (x = z)) \wedge \neg (y = z)) \wedge \forall w \, ((w = x \vee w = y) \vee w = z))$.
2. La congiunzione di $\forall x \, \neg (x < x)$, $\forall x \, \forall y \, \forall z \, ((x < y \wedge y < z) \to x < z)$, $\forall x \, \forall y \, ((x < y \vee x = y) \vee y < x)$, $\exists x \, \forall y \, (x = y \vee x < y)$ e $\forall x \, \exists y \, (x < y)$.
3. $\forall x \, \exists y \, (y \cdot y = x)$; e $\forall x \, (\neg (x = 0) \to \exists y \, \exists z \, (((\neg (y = z) \wedge y \cdot y = x) \wedge z \cdot z = x) \wedge \forall w \, (w \cdot w = x \to (w = y \vee w = z))))$. Sono entrambi falsi in $\mathbb{Z}_5$, poiché lì $2$ non ha radice quadrata.
4. $\exists x \, \exists y \, (E(x, y) \wedge \forall z \, (E(x, z) \to z = y))$.
5. $\forall x \, \exists y \, (f(y) = x) \wedge \forall x \, \forall y \, (f(x) = f(y) \to x = y)$.
:::

::: solution exr:fol-coincidence-terms
1. Se $t$ è una variabile $x$, allora $x \in \operatorname{var}(t)$, quindi $s_1(x) = s_2(x)$. Se $t$ è un simbolo di costante, entrambi i valori sono $c^{\mathfrak{A}}$. Se $t = f(t_1, \dots, t_n)$, allora $s_1$ e $s_2$ concordano su ogni $\operatorname{var}(t_i) \subseteq \operatorname{var}(t)$, quindi i valori dei $t_i$ coincidono per l'ipotesi induttiva, e così pure i valori di $t$, per la clausola 3 della @prop:fol-term-value.
2. In $(\mathbb{N}, <)$ prendi $\varphi = x < y$, con $s_1(y) = s_2(y) = 3$, $s_1(x) = 0$ e $s_2(x) = 5$, e le due assegnazioni uguali altrove.
3. La definizione dice che $\sigma$ è vera quando ogni assegnazione la soddisfa. Per il @thm:fol-coincidence, o tutte le assegnazioni soddisfano $\sigma$ o nessuna lo fa, quindi «falso» significa «nessuna assegnazione soddisfa $\sigma$», e $\mathfrak{A} \models \neg \sigma$ vale esattamente quando $\sigma$ non è vera.
:::

::: solution exr:fol-countermodel
1. Universo $\{0, 1\}$, $R = \{0\}$, $S = \{1\}$.
2. La stessa struttura.
3. Universo $\{0, 1\}$, $R = \{(0, 1), (1, 0)\}$.
4. $(\mathbb{N}, <)$: ogni $n$ ha $n + 1$, l'ordine è transitivo, e nessun $n < n$.

Sia ora $\mathfrak{A}$ finita e soddisfi l'ipotesi. Scegli $a_0 \in A$, e poi $a_{k + 1}$ con $(a_k, a_{k + 1}) \in R^{\mathfrak{A}}$ per ogni $k$. Per la transitività, $(a_i, a_j) \in R^{\mathfrak{A}}$ per ogni $i < j$. Poiché $A$ è finita, $a_i = a_j$ per un certo $i < j$, e allora $(a_i, a_i) \in R^{\mathfrak{A}}$.
:::

::: solution exr:fol-z-q-addition
1. $\forall x \, \exists y \, (y + y = x)$. È vera in $\mathbb{Q}$ con $y = x/2$, e falsa in $\mathbb{Z}$ per $x = 1$. Per il @thm:fol-isomorphism-invariance le strutture non sono isomorfe.
2. $\forall x \, ((((x + x) + x) + x) + x = 0)$.
3. L'applicazione $n \mapsto 2n$ è una biiezione da $\mathbb{Z}$ a $2\mathbb{Z}$, manda $0$ in $0$, e $2(m + n) = 2m + 2n$. Quindi è un isomorfismo, e il @thm:fol-isomorphism-invariance dà la tesi.
:::

::: solution exr:fol-valid-or-not
1. Valida: un testimone $a$ per $R(x) \wedge S(x)$ è un testimone sia per $\exists x \, R(x)$ sia per $\exists x \, S(x)$.
2. Valida: un testimone $a$ per $R$ soddisfa $R(a) \to S(a)$, quindi $S(a)$.
3. Non valida. Universo $\{0, 1\}$, $R = \{0\}$, $S = \varnothing$. Allora $\forall x \, R(x)$ è falsa, quindi l'ipotesi è soddisfatta, e $R(0) \to S(0)$ è falsa.
4. Valida. Supponiamo che qualche $b$ soddisfi $\forall x \, (R(x, b) \leftrightarrow \neg R(x, x))$. Prendi $x = b$: allora $R(b, b) \leftrightarrow \neg R(b, b)$, che nessun valore di verità soddisfa. Questo è il ragionamento del @thm:russell, con $R(x, y)$ al posto di «$x \in y$».
5. Valida: se ogni elemento è uguale a $c^{\mathfrak{A}}$, allora l'universo è $\{c^{\mathfrak{A}}\}$, e due elementi qualsiasi sono uguali.
6. Non valida: è falsa in ogni struttura con un solo elemento.
:::

::: solution exr:fol-count-models
Il programma dà $1, 3, 19, 219$ ordini parziali e $1, 2, 5, 15$ relazioni di equivalenza per $n = 1, 2, 3, 4$. Per F1, Capitolo 6, una relazione di equivalenza su un insieme è la stessa cosa di una partizione dell'insieme nelle sue classi (@def:partition). Quindi la seconda lista conta le partizioni di un insieme di $n$ elementi. Per $n = 3$ sono: una classe, tre modi di staccare un elemento, e tre classi; $1 + 3 + 1 = 5$.

Per $n = 4$ il programma verifica $2^{16} = 65\,536$ relazioni, ciascuna con al massimo $n^3 = 64$ casi per l'assioma di transitività; questo richiede una frazione di secondo. Per $n = 5$ ci sono $2^{25}$ relazioni, $512$ volte tante, e ogni verifica costa circa il doppio. Scartare subito le relazioni che non soddisfano un assioma, come la riflessività, riduce la ricerca.
:::

::: solution exr:fol-simultaneous-substitution
1. Per i termini, $x_i[\bar t / \bar x] = t_i$, una variabile non tra i $x_i$ e un simbolo di costante restano invariati, e $f(u_1, \dots, u_k)[\bar t / \bar x] = f(u_1[\bar t / \bar x], \dots, u_k[\bar t / \bar x])$. Per le formule, si sostituisce nei termini di una formula atomica, si passa attraverso i connettivi, e si pone $(Q y \, \psi)[\bar t / \bar x] = Q y \, \psi[\bar t' / \bar x']$, dove $\bar t' / \bar x'$ è la lista con la coppia $t_i / x_i$ rimossa quando $x_i = y$.
2. $R(x, y)[y/x, x/y]$ sostituisce $x$ con $y$ e $y$ con $x$ in una volta sola, dando $R(y, x)$. Una alla volta, $R(x, y)[y/x] = R(y, y)$, e poi $R(y, y)[x/y] = R(x, x)$.
3. Chiama $\bar t$ sostituibile per $\bar x$ in $\varphi$ quando, per ogni $i$, nessuna occorrenza libera di $x_i$ in $\varphi$ si trova nell'ambito di un quantificatore su una variabile di $t_i$. La dimostrazione è quella del @thm:fol-substitution. Per i termini, $(u[\bar t / \bar x])^{\mathfrak{A}}[s] = u^{\mathfrak{A}}[s']$ per induzione su $u$. Nel caso del quantificatore $Q y \, \psi$, elimina le coppie con $x_i = y$ oppure $x_i \notin \operatorname{FV}(Q y \, \psi)$; per il @thm:fol-coincidence questo non cambia nessuno dei due membri. Per ogni coppia che resta, $y \notin \operatorname{var}(t_i)$, quindi $t_i$ ha lo stesso valore rispetto a $s(y \mid a)$ e rispetto a $s$, e $y \neq x_i$, quindi $(s(y \mid a))' = s'(y \mid a)$. L'ipotesi induttiva per $\psi$ rispetto a $s(y \mid a)$ dà allora la tesi per ogni $a$.
:::

::: solution exr:fol-homomorphism-positive
1. Anzitutto, $h(t^{\mathfrak{A}}[s]) = t^{\mathfrak{B}}[h \circ s]$ come nella dimostrazione del @thm:fol-isomorphism-invariance. Per $R(t_1, \dots, t_n)$ usa una delle due direzioni della clausola 3. Per $t_1 = t_2$: se i valori in $\mathfrak{A}$ sono uguali, lo sono anche le loro immagini tramite $h$. Per $\wedge$ e $\vee$ usa l'ipotesi induttiva. Per $\exists x \, \psi$: un testimone $a$ in $\mathfrak{A}$ dà il testimone $h(a)$ in $\mathfrak{B}$, poiché $h \circ (s(x \mid a)) = (h \circ s)(x \mid h(a))$. Per $\forall x \, \psi$: ogni $b \in B$ è $h(a)$ per un certo $a$, e $\psi$ vale in $\mathfrak{A}$ rispetto a $s(x \mid a)$, quindi vale in $\mathfrak{B}$ rispetto a $(h \circ s)(x \mid b)$.
2. Sia $A = B = \{0, 1\}$, $R^{\mathfrak{A}} = \varnothing$, $R^{\mathfrak{B}} = \{(0, 0)\}$, e $h$ l'identità. Allora $\forall x \, \neg R(x, x)$ è vera in $\mathfrak{A}$ e falsa in $\mathfrak{B}$.
3. La suriettività è usata solo nel caso $\forall$. L'iniettività non è usata: il caso $=$ richiede solo che elementi uguali abbiano immagini uguali.
:::

::: solution exr:fol-prenex-forms
1. Rinomina in $(\forall x \, R(x) \wedge \exists y \, S(y)) \to \exists z \, (R(z) \wedge S(z))$. L'ipotesi è equivalente a $\forall x \, \exists y \, (R(x) \wedge S(y))$. Il punto 3 del @lem:fol-prenex-rules estrae i suoi quantificatori invertendoli, e il punto 4 estrae $\exists z$: $\exists x \, \forall y \, \exists z \, ((R(x) \wedge S(y)) \to (R(z) \wedge S(z)))$.
2. $\neg \forall x \, \exists y \, (R(x) \to S(x, y))$, poi $\exists x \, \forall y \, \neg (R(x) \to S(x, y))$.
3. Scrivila come $(\exists x \, R(x) \to \exists y \, S(y)) \wedge (\exists y \, S(y) \to \exists x \, R(x))$, e rinomina la seconda parte in $\exists u \, S(u) \to \exists w \, R(w)$. Le parti diventano $\forall x \, \exists y \, (R(x) \to S(y))$ e $\forall u \, \exists w \, (S(u) \to R(w))$, e la congiunzione è $\forall x \, \exists y \, \forall u \, \exists w \, ((R(x) \to S(y)) \wedge (S(u) \to R(w)))$, con quattro quantificatori. I due quantificatori dell'originale ne sono diventati quattro, perché $\leftrightarrow$ usa ogni parte due volte.
4. Universo $\{0, 1\}$, $R = \{0\}$, $S = \{1\}$: $\forall x \, (R(x) \vee S(x))$ è vera e $\forall x \, R(x) \vee \forall x \, S(x)$ è falsa. La dimostrazione del @thm:fol-prenex rinomina prima le variabili legate delle due parti in modo che siano distinte, e ottiene $\forall x \, R(x) \vee \forall y \, S(y)$, equivalente a $\forall x \, \forall y \, (R(x) \vee S(y))$.
:::

::: solution exr:fol-relations-three
1. Se $\pi(E) = E$ e $(a, b) \in E$, allora $(\pi(a), \pi(b)) \in E$, e così via lungo l'orbita di $(a, b)$. Quindi $E$ è un'unione di orbite, e ogni unione di orbite funziona. Con $k$ orbite ci sono $2^k$ relazioni così. L'identità ha $9$ orbite sulle $9$ coppie: $512$ relazioni. Una trasposizione, diciamo di $0$ e $1$, ha le orbite $\{(0, 0), (1, 1)\}$, $\{(0, 1), (1, 0)\}$, $\{(0, 2), (1, 2)\}$, $\{(2, 0), (2, 1)\}$ e $\{(2, 2)\}$: $2^5 = 32$. Un ciclo di lunghezza $3$ ha tre orbite di $3$ elementi: $2^3 = 8$.
2. $(512 + 3 \cdot 32 + 2 \cdot 8)/6 = 624/6 = 104$.
3. Su $\{0, 1\}$: l'identità fissa $16$ relazioni, e la trasposizione ne fissa $2^2 = 4$, quindi ci sono $(16 + 4)/2 = 10$ classi. Divise secondo i cappi, le classi sono queste. Senza cappi, non c'è alcun arco, un arco o entrambi gli archi tra $0$ e $1$ (3 classi). Con due cappi vale lo stesso (3 classi). Con un cappio, non c'è alcun arco, ci sono entrambi gli archi, un arco uscente dall'elemento con il cappio, oppure un arco entrante (4 classi).
:::

::: solution exr:fol-universal-substructure
1. Sia $\sigma = \forall x_1 \cdots \forall x_n \, \theta$ vera in $\mathfrak{B}$, e sia $s$ un'assegnazione per $\mathfrak{A}$. Allora $s$ è un'assegnazione per $\mathfrak{B}$, quindi $\mathfrak{B} \models \theta[s]$, e $\mathfrak{A} \models \theta[s]$ per la @prop:fol-substructure-qf. Poiché $s$ era arbitraria, $\mathfrak{A} \models \sigma$.
2. I testimoni $a_1, \dots, a_n \in A$ per $\theta$ in $\mathfrak{A}$ sono elementi di $B$, e $\theta$ vale per essi in $\mathfrak{B}$ per la @prop:fol-substructure-qf.
3. I tre assiomi di un ordine totale stretto sono universali. Un sottoinsieme non vuoto con l'ordine ristretto a esso è una sottostruttura, per la @def:fol-substructure, quindi si applica il punto 1.
4. Supponiamo che $\delta$ sia equivalente a un enunciato universale $\sigma$. Allora $(\mathbb{Q}, <) \models \sigma$, quindi $(\mathbb{Z}, <) \models \sigma$ per il punto 1, quindi $(\mathbb{Z}, <) \models \delta$. Ma questo è falso.
:::

::: solution exr:fol-tarski-sequences
1. L'applicazione inversa manda una successione $(a_0, a_1, \dots)$ nell'assegnazione $v_i \mapsto a_i$.
2. Una successione $\bar a$ soddisfa $\forall v_i \, \varphi$ quando ogni successione $\bar b$ con $b_j = a_j$ per ogni $j \neq i$ soddisfa $\varphi$; e soddisfa $\exists v_i \, \varphi$ quando qualche $\bar b$ così fatto lo soddisfa. Tramite la biiezione del punto 1, queste $\bar b$ sono le assegnazioni $s(v_i \mid b)$, quindi le clausole sono la 6 e la 7.
3. Questo è il @thm:fol-coincidence, trasportato tramite la biiezione del punto 1.
4. La clausola per $\forall x \, \varphi$ deve sapere, per ogni elemento $a$, se $\varphi$ vale quando $x$ significa $a$. Se $\varphi$ ha $x$ libera, non è un enunciato e non ha un valore di verità proprio. Quindi una ricorsione deve definire qualcosa per tutte le formule, e quel qualcosa è la soddisfazione; la verità è poi il caso speciale degli enunciati.
:::

::: solution exr:fol-many-sorted
1. Applica la traduzione in ogni passo di una ricorsione sulle formule; le formule atomiche restano quelle.
2. Sia $A^* = \bigcup_i A_i$ e $S_i^{\mathfrak{A}^*} = A_i$. Interpreta ogni simbolo di relazione e di costante come in $\mathfrak{A}$. Per un simbolo di funzione $f$ con argomenti di tipi $i_1, \dots, i_n$ e valori di tipo $j$, poni $f^{\mathfrak{A}^*}(\bar b) = f^{\mathfrak{A}}(\bar b)$ quando $b_k \in A_{i_k}$ per ogni $k$, e un elemento fissato di $A_j$ altrimenti. La scelta non conta per le formule tradotte.
3. Dimostra per induzione su $\varphi$ che $\mathfrak{A} \models \varphi[s]$ se e solo se $\mathfrak{A}^* \models \varphi^*[s]$ per ogni assegnazione $s$ che manda le variabili di tipo $i$ in $A_i$. Il caso atomico vale perché i termini hanno gli stessi valori. Nel caso del quantificatore, $\forall x \, (S_i(x) \to \psi^*)$ vale in $\mathfrak{A}^*$ esattamente quando $\psi^*$ vale per ogni valore di $x$ in $A_i$, e ogni assegnazione così ottenuta è di nuovo del tipo giusto.
4. Per ogni tipo $i$: $\exists x \, S_i(x)$. Per due tipi $i \neq j$: $\forall x \, \neg (S_i(x) \wedge S_j(x))$. Con un numero finito di tipi: $\forall x \, (S_1(x) \vee \dots \vee S_m(x))$. Per ogni simbolo di costante $c$ di tipo $i$: $S_i(c)$. Per ogni $f$ come nel punto 2: $\forall x_1 \cdots \forall x_n \, ((S_{i_1}(x_1) \wedge \dots \wedge S_{i_n}(x_n)) \to S_j(f(x_1, \dots, x_n)))$. Un modello di questi enunciati, ristretto agli insiemi $S_i$, è una struttura a più tipi $\mathfrak{A}$, e il modello coincide con $\mathfrak{A}^*$ salvo i valori di $f$ fuori dai suoi tipi.
:::
