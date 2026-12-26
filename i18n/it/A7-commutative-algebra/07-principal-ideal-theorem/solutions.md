---
title: Soluzioni
source: content/A7-commutative-algebra/07-principal-ideal-theorem/solutions.md
source_hash: "c4b00a2d"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:kpit-opening
1. Con $(x, y, z, w) = (s^3, s^2 t, s t^2, t^3)$: $xz - y^2 = s^4 t^2 - s^4 t^2 = 0$, $xw - yz = s^3 t^3 - s^3 t^3 = 0$ e $yw - z^2 = s^2 t^4 - s^2 t^4 = 0$.
2. Su $y = z = 0$ sia $xz - y^2$ sia $yw - z^2$ si annullano. La terza quadrica diventa $xw = 0$, quindi la retta la incontra in $(1 : 0 : 0 : 0)$ e $(0 : 0 : 0 : 1)$.
:::

::: answer chk:kpit-avoidance
1. Prendiamo $x + y^2$. Non appartiene a $(x)$ né a $(y)$, come mostrano i termini $y^2$ e $x$. Modulo $x + y$ si può porre $y = -x$, e $x + x^2 \neq 0$ in $k[x]$.
2. Un primo che contiene $x^2$ contiene $x$, e $(x)$ è un primo che contiene $(x^2, xy)$. Quindi $(x)$ è il solo primo minimale sull'ideale, e l'altezza è $\operatorname{ht}((x)) = 1$.
:::

::: answer chk:kpit-principal
1. I primi $(2)$ e $(3)$, ciascuno di altezza $1$, con la catena $(0) \subsetneq (p)$.
2. Un elemento nilpotente appartiene a ogni primo. Quindi i primi minimali sopra $(x)$ sono i primi minimali di $A$, e hanno altezza $0$.
:::

::: answer chk:kpit-height
1. Per il @thm:kpit-height l'altezza è al più $2$. L'anello è un dominio, quindi l'altezza $0$ significa $\mathfrak{p} = (0)$, il che avviene solo per $f = g = 0$. Entrambi gli altri valori si realizzano: $(x_1)$ è minimale sopra $(x_1, x_1)$, e $(x_1, x_2)$ è minimale sopra sé stesso.
2. Se tutti gli $x_i$ appartenessero a $\mathfrak{q}$, allora $\mathfrak{q}$ sarebbe un primo con $I \subseteq \mathfrak{q} \subsetneq \mathfrak{p}$, e $\mathfrak{p}$ non sarebbe minimale sopra $I$.
:::

::: answer chk:kpit-converse
1. Sì. L'unico ideale primo minimale sopra $(x)$ è $(x)$, di altezza $1$, e $x + y^2 \notin (x)$. Allora $(x, x + y^2) = (x, y^2)$ ha radicale $(x, y)$.
2. No. La dimostrazione sceglie $x_2$ fuori dai primi minimali di $(x_1)$, e $x^2 \in (x)$. Infatti $(x, x^2) = (x)$, e il suo primo minimale $(x)$ ha altezza $1$, non $2$.
:::

::: answer chk:kpit-consequences
1. Un dominio a ideali principali è noetheriano e tutti i suoi ideali sono principali, compresi i primi di altezza $1$. Quindi è un dominio a fattorizzazione unica.
2. In $\mathbb{Z}[x]$ la catena $(0) \subsetneq (2)$ dà $(0) \subsetneq (2) \subsetneq (2, x)$. Passando a $\mathbb{Z}[x][y]$ nello stesso modo si ottiene $(0) \subsetneq (2) \subsetneq (2, x) \subsetneq (2, x, y)$.
:::

::: answer chk:kpit-examples
1. Sostituendo $y^2$ con $xz$ si trasforma $x y^2 w$ in $x^2 z w$, del tipo $x^i z w^j$ con $i = 2$ e $j = 1$. Entrambi i monomi hanno immagine $s^3 \cdot s^4 t^2 \cdot t^3 = s^6 \cdot s t^2 \cdot t^3 = s^7 t^5$.
2. La catena $(0) \subsetneq (x_4) \subsetneq (x_4, x_5) \subsetneq (x_4, x_5, x_6) = \mathfrak{p}_3$ è formata da primi di $A$ contenuti in $\mathfrak{p}_3$, quindi non incontrano $S$. Per il @thm:lclz-prime-correspondence le loro estensioni in $S^{-1}A$ formano una catena di primi di lunghezza $3$.
:::

::: answer chk:kpit-fibres
1. Qui $\mathfrak{m}B = t^2 B$ e $B/\mathfrak{m}B \cong k[t]/(t^2)$, di dimensione $0$. Allora l'@eq:kpit-fibre dà $1 \le 1 + 0$, con uguaglianza.
2. Un primo di $B$ sopra $\mathfrak{m}$ contiene $\mathfrak{m}B = (x)$. I primi di $k[x, u]$ contenuti in $(x, u)$ che contengono $x$ sono $(x)$ e $(x, g)$ per un $g \in k[u]$ irriducibile con $g(0) = 0$, cioè $g = u$ a meno di un elemento invertibile. Quindi i primi sono $(x)$ e $(x, u)$.
:::

## Esercizi

::: solution exr:kpit-heights-xyz
Entrambi gli ideali sono primi, con quozienti $k[y, z]$ e $k[z]$. La catena $(0) \subsetneq (x) \subsetneq (x, y)$ dà altezze almeno $1$ e $2$, e il @thm:kpit-height dà al più $1$ e $2$. Quindi $\operatorname{ht}((x)) = 1$ e $\operatorname{ht}((x, y)) = 2$. I quozienti hanno dimensioni $2$ e $1$ per il @cor:nlst-polynomial-dimension. In entrambi i casi vale l'@eq:kpit-height-dim con uguaglianza, $1 + 2 = 2 + 1 = 3$.
:::

::: solution exr:kpit-heights-z
I primi minimali sopra $(6)$ sono $(2)$ e $(3)$, ciascuno di altezza $1$, quindi $\operatorname{ht}((6)) = 1$. L'ideale $(2, x)$ di $\mathbb{Z}[x]$ è massimale, poiché $\mathbb{Z}[x]/(2, x) \cong \mathbb{F}_2$. La catena $(0) \subsetneq (2) \subsetneq (2, x)$ dà altezza almeno $2$, e il @thm:kpit-height dà al più $2$. Quindi $\operatorname{ht}((2, x)) = 2$.
:::

::: solution exr:kpit-principal-prime
Sia $\mathfrak{p}$ minimale sopra $(x)$. Per il @thm:kpit-principal, $\operatorname{ht}(\mathfrak{p}) \le 1$. Poiché $A$ è un dominio, $(0)$ è primo, e $(0) \subsetneq \mathfrak{p}$ perché $x \neq 0$ appartiene a $\mathfrak{p}$. Quindi $\operatorname{ht}(\mathfrak{p}) = 1$. Se $\mathfrak{p} = (x)$ è un primo principale non nullo, allora $x$ non è invertibile e $\mathfrak{p}$ è minimale sopra $(x)$, quindi ha altezza $1$.
:::

::: solution exr:kpit-avoidance
Procediamo per induzione su $n$. Per $n = 1$ non c'è nulla da dimostrare. Sia $n \ge 2$. Se $I$ è contenuto nell'unione di $n - 1$ degli ideali, l'ipotesi induttiva si applica a essi. Altrimenti, per ogni $j$ scegliamo $a_j \in I$ fuori da ogni $I_i$ con $i \neq j$. Allora $a_j \in I_j$.

Per $n = 2$ poniamo $a = a_1 + a_2 \in I$. Se $a \in I_1$, allora $a_2 = a - a_1 \in I_1$, il che è falso. Allo stesso modo $a \notin I_2$.

Per $n \ge 3$ l'ideale $I_n$ è primo. Poniamo $a = a_n + a_1 a_2 \cdots a_{n - 1} \in I$. Se $a \in I_n$, allora $a_1 \cdots a_{n - 1} \in I_n$, quindi un $a_i$ con $i < n$ appartiene al primo $I_n$, il che è falso. Se $a \in I_j$ con $j < n$, allora $a_1 \cdots a_{n - 1} \in I_j$ poiché $a_j \in I_j$, quindi $a_n \in I_j$, il che è falso.

In entrambi i casi $a \in I$ non appartiene a nessun $I_j$. Ciò contraddice $I \subseteq I_1 \cup \dots \cup I_n$.
:::

::: solution exr:kpit-avoidance-fails
L'anello $A$ ha base $1, x, y$ su $\mathbb{F}_2$, con $x^2 = xy = y^2 = 0$. Quindi $\mathfrak{m} = \{0, x, y, x + y\}$. Un multiplo di $x$ è $(a + bx + cy)x = ax$ con $a \in \mathbb{F}_2$, quindi $(x) = \{0, x\}$. Analogamente $(y) = \{0, y\}$ e $(x + y) = \{0, x + y\}$. La loro unione è $\mathfrak{m}$, che ha quattro elementi e non è contenuto in nessuno di essi. Gli ideali non sono primi: $y \cdot y = 0$ sta in $(x)$ mentre $y$ no, e analogamente per gli altri. Quindi nessuno dei tre ideali è primo, mentre la forma più forte dell'@exr:kpit-avoidance ammette al più due ideali non primi.
:::

::: solution exr:kpit-local-finite
1. Ogni primo sta in $\mathfrak{m}$, quindi ogni catena di primi si prolunga in una catena che termina in $\mathfrak{m}$, e $\dim A = \operatorname{ht}(\mathfrak{m})$. L'ideale $\mathfrak{m}$ è finitamente generato poiché $A$ è noetheriano. Quindi $\mathfrak{m}/\mathfrak{m}^2$ ha dimensione finita $d$ su $k$, e $\mathfrak{m}$ ha un insieme di generatori con $d$ elementi per la @prop:jrad-minimal-generators. Poiché $\mathfrak{m}$ è minimale sopra sé stesso, il @thm:kpit-height dà $\operatorname{ht}(\mathfrak{m}) \le d$.
2. Un primo $\mathfrak{p}$ è generato da un numero finito di elementi, diciamo $n$, ed è minimale sopra sé stesso. Quindi $\operatorname{ht}(\mathfrak{p}) \le n$ per il @thm:kpit-height.
:::

::: solution exr:kpit-height-dim
1. Gli ideali primi minimali di $A$ sono $(x)$ e $(y, z)$, come nell'@ex:kpit-two-components, quindi $\operatorname{ht}(I) = 0$. L'anello $A/I$ è $k[x]$ localizzato in $(x)$, di dimensione $1$. L'anello $A/(x)$ è $k[y, z]$ localizzato in $(y, z)$, di dimensione $2$. Ogni catena di primi si può prolungare verso il basso fino a partire da un primo minimale, e $\dim A/(y, z) = 1$, quindi $\dim A = 2$. Ora $0 + 1 < 2$.
2. Un primo non nullo $\mathfrak{p}$ soddisfa $(0) \subsetneq \mathfrak{p} \subseteq \mathfrak{m}$. Se $\mathfrak{p} \neq \mathfrak{m}$, questa catena ha lunghezza $2$. Quindi i primi di $A$ sono $(0)$ e $\mathfrak{m}$. Per $I = 0$ entrambi i membri dell'@eq:kpit-height-dim valgono $1$. Per un ideale proprio $I \neq 0$ l'unico primo contenente $I$ è $\mathfrak{m}$, quindi $\operatorname{ht}(I) = 1$ e $\dim A/I = 0$. Ancora una volta entrambi i membri valgono $1$.
:::

::: solution exr:kpit-xy-zw
Consideriamo $f = xy - zw$ come un polinomio di grado $1$ in $x$ su $R = k[y, z, w]$, con coefficienti $y$ e $-zw$. Se $f = gh$, i gradi in $x$ si sommano a $1$, quindi un fattore, diciamo $h$, appartiene a $R$. Allora $h$ divide $y$ e $zw$, i cui unici divisori comuni nel dominio a fattorizzazione unica $R$ sono invertibili. Quindi $f$ è irriducibile. L'anello $k[x, y, z, w]$ è un dominio a fattorizzazione unica per il @thm:pring-ufd, quindi $f$ è primo per la @prop:ufd-ufd-irreducible-prime. Per la @prop:kpit-principal-prime, $(f)$ ha altezza $1$.
:::

::: solution exr:kpit-nonzerodivisor
1. Per il @thm:lclz-prime-correspondence i primi di $A_{\mathfrak{p}}$ corrispondono ai primi di $A$ contenuti in $\mathfrak{p}$, e $\mathfrak{p}$ è l'unico. Quindi $\mathfrak{p}A_{\mathfrak{p}}$ è l'unico primo di $A_{\mathfrak{p}}$, e quindi coincide con il suo nilradicale. Sia $a \neq 0$ in $\mathfrak{p}$. Allora $a/1$ è nilpotente, quindi $s a^n = 0$ per un certo $s \notin \mathfrak{p}$ e $n \ge 1$. Fissato $s$, scegliamo $n$ minimo. Poniamo $b = s a^{n - 1}$. Allora $b \neq 0$: per $n = 1$ è $s \neq 0$, e per $n \ge 2$ segue dalla scelta di $n$. Poiché $ab = 0$, l'elemento $a$ è un divisore dello zero.
2. Sia $\mathfrak{p}$ un primo minimale sopra $(x)$. Allora $\operatorname{ht}(\mathfrak{p}) \le 1$ per il @thm:kpit-principal. Se $\operatorname{ht}(\mathfrak{p}) = 0$, allora $\mathfrak{p}$ è un primo minimale di $A$ che contiene $x$, quindi $x$, che non è $0$, è un divisore dello zero per il punto 1, il che è falso. Quindi ogni primo minimale sopra $(x)$ ha altezza $1$. Tali primi esistono per la @prop:prsp-minimal-exist, poiché $(x) \neq A$. Dunque $\operatorname{ht}((x)) = 1$.
:::

::: solution exr:kpit-height-quotient
1. Scriviamo $x = x_1$, $\bar A = A/(x)$ e $\bar{\mathfrak{p}} = \mathfrak{p}/(x)$, e poniamo $h = \operatorname{ht}(\bar{\mathfrak{p}})$. È finito per il @cor:kpit-local-finite. Per il @thm:kpit-converse nell'anello noetheriano $\bar A$, esistono $y_1, \dots, y_h \in \mathfrak{p}$ le cui classi hanno $\bar{\mathfrak{p}}$ come primo minimale. Sia $\mathfrak{q}$ un primo con $(x, y_1, \dots, y_h) \subseteq \mathfrak{q} \subseteq \mathfrak{p}$. Allora $\mathfrak{q}/(x)$ è un primo di $\bar A$ che contiene le classi degli $y_i$ ed è contenuto in $\bar{\mathfrak{p}}$, quindi $\mathfrak{q} = \mathfrak{p}$. Dunque $\mathfrak{p}$ è minimale sopra $h + 1$ elementi, e $\operatorname{ht}(\mathfrak{p}) \le h + 1$ per il @thm:kpit-height.
2. Il caso $n = 1$ è il punto 1. Per $n \ge 2$, il punto 1 dà $\operatorname{ht}(\mathfrak{p}) \le \operatorname{ht}(\mathfrak{p}/(x_1)) + 1$. Nell'anello noetheriano $A/(x_1)$ il primo $\mathfrak{p}/(x_1)$ contiene le classi di $x_2, \dots, x_n$. Il quoziente di $A/(x_1)$ rispetto a queste classi è $A/I$, e lì l'immagine di $\mathfrak{p}$ è $\mathfrak{p}/I$. Per induzione $\operatorname{ht}(\mathfrak{p}/(x_1)) \le \operatorname{ht}(\mathfrak{p}/I) + n - 1$. Sommando si ottiene la tesi. Quando $\mathfrak{p}$ è minimale sopra $I$, il secondo membro è $n$, e si ritrova il @thm:kpit-height.
:::

::: solution exr:kpit-converse-ideals
Poniamo $J_i = (x_1, \dots, x_i)$, con $J_0 = (0)$. Scegliamo $x_1, x_2, \dots$ uno alla volta in modo che ogni primo minimale sopra $J_i$ abbia altezza esattamente $i$. Per $i = 0$ si tratta dei primi minimali di $A$, di altezza $0$.

Sia $i < n$ e supponiamo che $J_i$ sia stato scelto. Per il @thm:prsp-components i primi minimali sopra $J_i$ sono in numero finito, $\mathfrak{q}_1, \dots, \mathfrak{q}_r$, ciascuno di altezza $i < n$. Se $I \subseteq \mathfrak{q}_j$, allora $\operatorname{ht}(I) \le \operatorname{ht}(\mathfrak{q}_j) = i$, il che è falso. Per la @prop:kpit-avoidance esiste $x_{i + 1} \in I$ esterno a ogni $\mathfrak{q}_j$. Sia $\mathfrak{Q}$ un primo minimale sopra $J_{i + 1}$. Contiene un $\mathfrak{q}_j$ per la @prop:prsp-minimal-exist, e strettamente, poiché $x_{i + 1} \in \mathfrak{Q}$. Una catena di lunghezza $i$ sotto $\mathfrak{q}_j$ si estende con $\mathfrak{Q}$, quindi $\operatorname{ht}(\mathfrak{Q}) \ge i + 1$. Il @thm:kpit-height dà $\operatorname{ht}(\mathfrak{Q}) \le i + 1$.

Poiché $J_i \subseteq I \neq A$, esistono primi minimali sopra $J_i$, quindi $\operatorname{ht}(J_i) = i$ per ogni $i \le n$.
:::

::: solution exr:kpit-ufd
*Dalla fattorizzazione unica.* Sia $\mathfrak{p}$ un primo di altezza $1$ e $a \neq 0$ in $\mathfrak{p}$. Allora $a$ non è invertibile ed è un prodotto di elementi irriducibili, che sono primi per la @prop:ufd-ufd-irreducible-prime. Uno di essi, $\pi$, appartiene a $\mathfrak{p}$. Quindi $(0) \subsetneq (\pi) \subseteq \mathfrak{p}$ con $(\pi)$ primo, e $\operatorname{ht}(\mathfrak{p}) = 1$ impone $\mathfrak{p} = (\pi)$.

*Le scomposizioni esistono.* Supponiamo che un elemento non nullo e non invertibile non sia prodotto di elementi irriducibili. Poiché $A$ è noetheriano, tra gli ideali $(a)$ generati da questi elementi ce n'è uno massimale. Questo $a$ non è irriducibile, quindi $a = bc$ con $b$ e $c$ non invertibili. Se $(a) = (b)$, allora $b = ad$ per un certo $d$, e da $a = adc$ segue $dc = 1$, il che è falso. Quindi $(a) \subsetneq (b)$ e analogamente $(a) \subsetneq (c)$. Per la massimalità, $b$ e $c$ sono prodotti di elementi irriducibili, e allora anche $a$ lo è: una contraddizione.

*Gli elementi irriducibili sono primi.* Sia $a$ irriducibile. Per la @prop:prsp-minimal-exist esiste un primo $\mathfrak{p}$ minimale sopra $(a)$, che ha altezza $1$ per la @prop:kpit-principal-prime. Per ipotesi $\mathfrak{p} = (\pi)$. Allora $a = \pi c$, e $c$ è invertibile poiché $a$ è irriducibile e $\pi$ non è invertibile. Quindi $(a) = (\pi)$ è primo.

Per la @prop:ufd-prime-criterion, $A$ è un dominio a fattorizzazione unica.
:::

::: solution exr:kpit-polynomial-bound
1. Per il @thm:lclz-fibre i primi di $A[x]$ che stanno sopra a un primo $\mathfrak{p}$ di $A$ corrispondono, con le inclusioni, ai primi di $A[x] \otimes_A k(\mathfrak{p}) \cong k(\mathfrak{p})[x]$. Questo è un dominio a ideali principali e le sue catene hanno al più due primi.
2. La limitazione inferiore nella dimostrazione del @thm:kpit-polynomial vale per ogni anello. Se $\dim A = r$ è finita, una catena di $m + 1$ primi di $A[x]$ si restringe ad al più $r + 1$ primi distinti di $A$, poiché questi formano una catena. Per il punto 1 ciascuno è la contrazione di al più due primi della catena. Quindi $m + 1 \le 2(r + 1)$, e $m \le 2r + 1$. Se $\dim A = \infty$ non c'è nulla da dimostrare.
3. Si usa solo nella limitazione superiore. Serve il @cor:kpit-local-finite per l'altezza finita $d$ e il @thm:kpit-converse nell'anello locale noetheriano $A_{\mathfrak{p}}$. Serve inoltre il @thm:kpit-height in $A_{\mathfrak{p}}[x]$, che è noetheriano per il @thm:noeth-hilbert-basis.
:::

::: solution exr:kpit-nagata
Indichiamo con $V_i$ l'$i$-esimo blocco di variabili, quindi $\mathfrak{p}_i = (V_i)$. Un polinomio appartiene a $\mathfrak{p}_i$ esattamente quando ognuno dei suoi termini contiene una variabile di $V_i$. Quindi un $f$ non nullo appartiene a $\mathfrak{p}_i$ solo quando $V_i$ contiene variabili di $f$, cioè per un numero finito di $i$.

1. Il caso $J = 0$ è banale. Sia $f \neq 0$ in $J$, e sia $F$ l'insieme finito degli $i$ con $f \in \mathfrak{p}_i$. Supponiamo che $J \not\subseteq \mathfrak{p}_i$ per ogni $i \in F$, e scegliamo $h_i \in J \setminus \mathfrak{p}_i$. Sia $A'$ l'anello dei polinomi nelle variabili, in numero finito, che compaiono in $f$ e negli $h_i$, e sia $J'$ l'ideale di $A'$ generato da questi elementi. Ogni $g \in J'$ sta in $J$, quindi in un certo $\mathfrak{p}_i$, e allora nel primo $\mathfrak{p}_i \cap A'$. Per i blocchi $V_i$, in numero finito, che contengono variabili di $A'$ questo primo è non nullo. Per gli altri blocchi $\mathfrak{p}_i \cap A' = 0$, che è contenuto nei primi. Quindi $J'$ sta in un'unione finita di primi di $A'$, e in uno di essi, $\mathfrak{p}_i \cap A'$, per la @prop:kpit-avoidance. Allora $f \in \mathfrak{p}_i$, quindi $i \in F$, e $h_i \in \mathfrak{p}_i$, una contraddizione.
2. Per il @thm:lclz-prime-correspondence i primi di $B = S^{-1}A$ provengono dai primi di $A$ che non incontrano $S$, cioè che stanno in $\bigcup_i \mathfrak{p}_i$. Per il punto 1 questi sono i primi contenuti in un certo $\mathfrak{p}_i$. Blocchi distinti danno $\mathfrak{p}_i$ non confrontabili, quindi gli ideali massimali di $B$ sono i $\mathfrak{p}_i B$. Un elemento non nullo $f/s$ sta in $\mathfrak{p}_i B$ esattamente quando $f \in \mathfrak{p}_i$, quindi in un numero finito di essi.
3. Localizzando $B$ in $\mathfrak{p}_i B$ si invertono gli elementi di $A \setminus \mathfrak{p}_i$, quindi $B_{\mathfrak{p}_i B} \cong A_{\mathfrak{p}_i}$. I polinomi non nulli nelle variabili fuori da $V_i$ stanno fuori da $\mathfrak{p}_i$. Invertendoli prima si ottiene $L[V_i]$, dove $L$ è il campo delle frazioni dell'anello dei polinomi in quelle variabili. Quindi $A_{\mathfrak{p}_i}$ è la localizzazione di $L[V_i]$ nel primo $(V_i)$. È noetheriano per il @thm:noeth-hilbert-basis e la @prop:lclz-noetherian. Per la @prop:lclz-height la sua dimensione è l'altezza di $(V_i)$ in $L[V_i]$. Questa altezza è $i$. La catena degli ideali generati dalle prime $j$ variabili di $V_i$, per $0 \leq j \leq i$, ha lunghezza $i$, e il @thm:kpit-height dà al più $i$.
4. Siano $I_1 \subseteq I_2 \subseteq \dots$ ideali di $R$. Se sono tutti $0$ non c'è nulla da dimostrare. Altrimenti scegliamo $f \neq 0$ in un certo $I_N$, e siano $\mathfrak{m}_1, \dots, \mathfrak{m}_r$ gli ideali massimali che contengono $f$. Per ogni $j$ la catena $(I_n)_{\mathfrak{m}_j}$ si arresta nell'anello noetheriano $R_{\mathfrak{m}_j}$, diciamo da $n_j$ in poi. In ogni altro ideale massimale $\mathfrak{m}$, l'immagine di $f$ è invertibile, quindi $(I_n)_{\mathfrak{m}} = R_{\mathfrak{m}}$ per $n \ge N$. Sia $n_0$ il più grande tra $N, n_1, \dots, n_r$. Per $n \ge n_0$ il modulo $I_n/I_{n_0}$ si annulla in ogni ideale massimale, quindi è $0$ per la @prop:lclz-exact-local. Quindi la catena si arresta, e $R$ è noetheriano. Per i punti 2 e 3, $B$ soddisfa queste ipotesi, quindi è noetheriano. Il suo ideale massimale $\mathfrak{p}_i B$ ha altezza $i$ per la @prop:lclz-height e il punto 3, quindi $\dim B = \infty$.
:::

::: solution exr:kpit-not-noetherian
1. L'applicazione $A \to D$, $f \mapsto f(0)$, è suriettiva, poiché $D \subseteq A$, visto come insieme delle costanti. Il suo nucleo è $\mathfrak{q} = sK[s]$, dato che ogni polinomio senza termine noto appartiene ad $A$. Poiché $D$ è un dominio, $\mathfrak{q}$ è primo. L'ideale $\mathfrak{m}$ è il nucleo dell'applicazione suriettiva su $D/tD \cong k$, quindi è massimale.
2. L'elemento $t$ appartiene ad $\mathfrak{m}$. Se $f \in \mathfrak{m}$, allora $f/t \in K[s]$ ha termine noto $f(0)/t \in D$, quindi $f/t \in A$ e $f \in tA$. Dunque $\mathfrak{m} = tA$ è primo e minimale sopra $(t)$. Inoltre $0 \neq s \in \mathfrak{q}$, e $\mathfrak{q} \subsetneq \mathfrak{m}$ poiché $t \notin \mathfrak{q}$. Quindi $(0) \subsetneq \mathfrak{q} \subsetneq \mathfrak{m}$, e $\operatorname{ht}(\mathfrak{m}) \ge 2$.
3. L'anello $A$ non è noetheriano. Ogni $s/t^n$ appartiene ad $A$, e $s/t^n = t \cdot s/t^{n + 1}$, quindi $(s/t^n) \subseteq (s/t^{n + 1})$. Se $s/t^{n + 1} = g \cdot s/t^n$ con $g \in A$, allora $g = 1/t$ nel dominio $K[s]$, ma $g(0) = 1/t \notin D$. Quindi la catena $(s) \subsetneq (s/t) \subsetneq (s/t^2) \subsetneq \dots$ non si arresta mai.
:::

::: solution exr:kpit-krull-argument
1. Gli ideali dell'anello $A/(x)$ sono $A$-sottomoduli, quindi $A/(x)$ è artiniano. I suoi primi sono massimali per il @thm:nart-akizuki, dunque $\mathfrak{m}$ è l'unico primo di $A$ che contiene $x$, e $x \notin \mathfrak{q}$. Poniamo $J_n = \mathfrak{q}^{(n)} + (x)$. Questi ideali decrescono e ogni $A/J_n$ è un quoziente di $A/(x)$. Per il @thm:flen-length-additive le lunghezze $\ell(A/J_n)$ non decrescono e sono al più $\ell(A/(x))$. Quindi sono costanti da un certo $N$ in poi, e allora $\ell(J_n/J_{n + 1}) = 0$, ancora per il @thm:flen-length-additive. Dunque $J_n = J_{n + 1}$ per $n \ge N$.
2. Sia $a \in \mathfrak{q}^{(n)}$ e scriviamo $a = b + cx$ con $b \in \mathfrak{q}^{(n + 1)}$. Allora $cx \in \mathfrak{q}^{(n)}$. Questo ideale è $\mathfrak{q}$-primario per la @prop:pdec-symbolic, che non richiede nessuna condizione della catena, e $x \notin \mathfrak{q}$, quindi $c \in \mathfrak{q}^{(n)}$. Perciò $M = \mathfrak{q}^{(n)}/\mathfrak{q}^{(n + 1)}$ soddisfa $M = xM \subseteq \mathfrak{m}M$. È finitamente generato, quindi $M = 0$ per il lemma di Nakayama (@thm:jrad-nakayama).
3. Prendiamo un $n$ come nel punto 2 e poniamo $\mathfrak{n} = \mathfrak{q}A_{\mathfrak{q}}$. Per la definizione di potenza simbolica e per il @lem:lclz-ideals, $\mathfrak{q}^{(n)}A_{\mathfrak{q}} = \mathfrak{n}^n$, e analogamente per $n + 1$. Quindi $\mathfrak{n}^n$ è finitamente generato e coincide con $\mathfrak{n}^{n + 1} = \mathfrak{n} \cdot \mathfrak{n}^n$. Il lemma di Nakayama nell'anello locale $A_{\mathfrak{q}}$ dà $\mathfrak{n}^n = 0$. Dunque $\mathfrak{n}$ è l'unico primo di $A_{\mathfrak{q}}$, e $\operatorname{ht}(\mathfrak{q}) = 0$.
4. In un anello noetheriano, si localizza in $\mathfrak{p}$ come nella dimostrazione del @thm:kpit-principal. Ogni ideale è finitamente generato, e $A/(x)$ ha lunghezza finita come nel testo. Quindi ogni primo strettamente sotto $\mathfrak{p}$ ha altezza $0$, e $\operatorname{ht}(\mathfrak{p}) \le 1$. Nell'esempio, $A_{\mathfrak{m}}/(t) \cong A/\mathfrak{m} = k$ ha lunghezza $1$, per il punto 2 dell'@exr:kpit-not-noetherian. Il primo $\mathfrak{q}A_{\mathfrak{m}}$ sta strettamente dentro $\mathfrak{m}A_{\mathfrak{m}}$ e contiene $s \neq 0$, quindi la sua altezza è almeno $1$ nel dominio $A_{\mathfrak{m}}$. Per il punto 3, solo un numero finito delle sue potenze simboliche è finitamente generato.
:::

::: solution exr:kpit-compute
Per $(xy, xz)$ il programma elenca gli insiemi $\{x\}$ e $\{y, z\}$, quindi i primi minimali sono $(x)$ e $(y, z)$ e l'altezza è $1$. L'insieme degli zeri è il piano $x = 0$ insieme all'asse $x$. Per $(xy, yz, xz)$ elenca $\{x, y\}$, $\{x, z\}$ e $\{y, z\}$, quindi l'altezza è $2$. L'insieme degli zeri è l'unione dei tre assi. La matrice con righe $(x, y, z, w)$ e $(y, z, w, v)$ ha $\binom{4}{2} = 6$ minori:
$$ xz - y^2 , \quad xw - yz , \quad xv - yw , \quad yw - z^2 , \quad yv - zw , \quad zv - w^2 . $$
I minori si annullano sul cono sulla curva razionale normale $(s^4 : s^3 t : s^2 t^2 : s t^3 : t^4)$ nello spazio proiettivo quadridimensionale. Che il loro insieme degli zeri sia esattamente questo cono lo affermiamo qui senza dimostrazione.
:::

::: solution exr:kpit-lean
L'ideale `Ideal.span {x}` è principale e Mathlib trova questa istanza. Il teorema `Ideal.height_le_one_of_isPrincipal_of_mem_minimalPrimes` è il @thm:kpit-principal.

```lean
import Mathlib

example (R : Type*) [CommRing R] [IsNoetherianRing R] (x : R) (p : Ideal R)
    (hp : p ∈ (Ideal.span {x}).minimalPrimes) : p.height ≤ 1 :=
  Ideal.height_le_one_of_isPrincipal_of_mem_minimalPrimes _ p hp
```
:::
