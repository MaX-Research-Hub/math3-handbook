---
title: Soluzioni
source: content/F2-logic/08-compactness-lowenheim-skolem/solutions.md
source_hash: "b3d0e87f"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:lsk-compactness
1. No. Il sottoinsieme finito $\{ \lambda_{100}, \neg \lambda_{100} \}$ non ha modelli, quindi $T$ non è finitamente soddisfacibile e non ha modello. La dimostrazione del @thm:lsk-compactness trova una derivazione di $\bot$, e le sue ipotesi aperte formano un sottoinsieme finito di questo tipo.
2. Un sottoinsieme finito menziona un numero finito di costanti $c_i$, e una struttura con tanti elementi, con valori distinti per esse, ne è un modello. Quindi $T$ ha un modello. Un modello è $\mathbb{N}$ con $c_i$ interpretata come $i$.
3. Un modello di $T$ è un modello del suo sottoinsieme $T_0$, quindi soddisfa $\sigma$.
:::

::: answer chk:lsk-uses
1. Dà un ordine lineare infinito, per esempio $(\mathbb{N}, <)$, che conoscevamo già.
2. Sì. In un campo di caratteristica $0$, $1 + 1 \neq 0$ ha un inverso, e $x + x = (1 + 1) \cdot x = 0$ dà $x = 0$. Lo stesso vale in $\mathbb{F}_p$ per $p > 2$. In $\mathbb{F}_2$ l'elemento $x = 1$ soddisfa $x + x = 0$ e $x \neq 0$. Quindi $\sigma$ vale per ogni $p > 2$, come predice la @prop:lsk-char-p con $N = 2$.
3. L'enunciato $\forall x \, (x < x + x \vee x = x + x)$ è vero in $\mathfrak{N}$, quindi $c \leq c + c$ in $\mathfrak{M}$, e $c + c$ sta sopra tutti i numerali. L'enunciato $\forall x \, \exists y \, (y + y = x \vee S(y + y) = x)$ è vero in $\mathfrak{N}$, quindi un $d$ così esiste in $\mathfrak{M}$.
:::

::: answer chk:lsk-ultraproducts
1. Sia $U$ un ultrafiltro su $I$. Allora $I = \{0\} \cup \{1\} \cup \{2\}$ appartiene a $U$, quindi per la proprietà delle unioni uno degli insiemi $\{i\}$ appartiene a $U$, e $U$ è l'ultrafiltro principale di $i$.
2. O l'insieme delle colonne pari o l'insieme delle colonne dispari appartiene a $U$. Nel primo caso l'elemento è uguale a $\bar{0}^{\mathfrak{M}}$, nel secondo a $\bar{1}^{\mathfrak{M}}$. L'enunciato $\forall x \, (x < \bar{2} \to (x = \bar{0} \vee x = \bar{1}))$ è vero in $\mathfrak{N}$, e l'elemento sta sotto $\bar{2}$ in ogni colonna, quindi per il @thm:lsk-los è uno dei due.
3. L'ultraprodotto mediante l'ultrafiltro principale di $\Delta$ è isomorfo ad $\mathfrak{A}_\Delta$, che è un modello di $\Delta$ ma non necessariamente un modello di $T$. Quell'ultrafiltro non contiene $X_\sigma$ per $\sigma \notin \Delta$.
:::

::: answer chk:lsk-elementary
1. No. L'enunciato $\exists x \, \forall y \, (x = y \vee x < y)$ è vero in $(\mathbb{N}, <)$ e falso in $(\mathbb{Z}, <)$.
2. Sia $A = \{ a_1, \dots, a_n \}$. La formula $\exists y \, (\neg y = x_1 \wedge \dots \wedge \neg y = x_n)$ è falsa in $\mathfrak{A}$ per $a_1, \dots, a_n$, quindi per gli stessi elementi è falsa in $\mathfrak{B}$. Quindi ogni $b \in B$ è uguale a qualche $a_i$, e $B = A$.
3. L'intervallo $(1, 2)$. Sia $h(x) = x$ fuori da $[1, 2]$, $h(x) = 1 + \frac{x - 1}{2 (\sqrt{2} - 1)}$ su $[1, \sqrt{2}]$ e $h(x) = \tfrac{3}{2} + \frac{x - \sqrt{2}}{2 (2 - \sqrt{2})}$ su $[\sqrt{2}, 2]$.
:::

::: answer chk:lsk-downward
1. Ogni $a_i$ appartiene a qualche stadio $A_{k_i}$. Sia $k$ il più grande dei $k_i$. Poiché gli stadi crescono, tutti gli $a_i$ appartengono ad $A_k$.
2. L'insieme $\mathbb{Q} \cup \{ \sqrt{2} \}$ con l'ordine. Per un insieme finito $F$ dei suoi elementi e un reale $b$, un'applicazione come nell'@ex:lsk-q-in-r, con punti di rottura in $F$, fissa $F$ e manda $b$ in un razionale. Quindi il criterio di Tarski-Vaught vale, come nell'@exr:lsk-automorphisms.
3. Solo $(\mathbb{N}, <)$. Sia $\mathfrak{A} \preccurlyeq (\mathbb{N}, <)$. La formula $\forall z \, \neg (z < y)$ ha l'unico testimone $0$, quindi il criterio mette $0$ in $A$. Per $a \in A$, la formula $a < y \wedge \forall z \, \neg (a < z \wedge z < y)$ ha l'unico testimone $a + 1$, quindi $a + 1 \in A$. Per induzione $A = \mathbb{N}$.
:::

::: answer chk:lsk-upward
1. Un sottoinsieme finito può contenere molti enunciati $\neg d_k = d_l$, e le loro costanti richiedono valori distinti in $A$. Se $A$ ha $m$ elementi, $\operatorname{Th}(\mathfrak{A}_A)$ contiene un enunciato che dice «esattamente $m$ elementi», e con $m + 1$ costanti distinte $d_k$ l'insieme $\Sigma$ non ha modello.
2. Se $A$ ha $m$ elementi, $\mathfrak{A}$ soddisfa l'enunciato $\lambda_m \wedge \neg \lambda_{m + 1}$. Quindi $\mathfrak{B}$ lo soddisfa, $B$ ha $m$ elementi, e $A \subseteq B$ dà $A = B$.
3. Sì a entrambe le domande. Il @thm:lsk-upward dà un modello più che numerabile. Per un modello numerabile, aggiungi costanti $c$ e $d$, e gli enunciati $c < d$ e «esistono almeno $n$ elementi tra $c$ e $d$» per ogni $n$. Ogni parte finita ha un modello $(\mathbb{Z}, <)$, quindi per il @thm:lsk-compactness e il @cor:henk-countable-model esiste un modello numerabile. Non è isomorfo a $(\mathbb{Z}, <)$, dove solo un numero finito di elementi sta tra due elementi.
:::

::: answer chk:lsk-limits
1. $c_0 = 3$, $c_1 = 2$, $c_2 = 1$ e $c_3 = 0$.
2. Sì. Aggiungi agli assiomi degli ordini lineari l'enunciato $\exists x \, \forall y \, (x = y \vee x < y)$.
3. Il passo da «nessun modello» a «incoerente». Usa il teorema di completezza, e la @sec:lsk-limits mostra che la logica del secondo ordine non ha un sistema di dimostrazione con derivazioni finite che sia completo.
:::

## Esercizi

::: solution exr:lsk-small-claims
1. Supponi il contrario. Allora per ogni $n$ l'insieme $T \cup \{ \neg \sigma, \lambda_n \}$ ha un modello. Quindi ogni sottoinsieme finito di $T \cup \{ \neg \sigma \} \cup \{ \lambda_n : n \geq 1 \}$ ha un modello, e per il @thm:lsk-compactness lo ha anche l'insieme intero. Questo è un modello infinito di $T$ in cui $\sigma$ è falso.
2. Aggiungi costanti $c, c_0, c_1, \dots$ e gli enunciati $c_i < c$ e $\neg c_i = c_j$ per $i \neq j$. Una parte finita è soddisfatta in $(\mathbb{N}, <)$ con valori piccoli distinti per i $c_i$ e un valore grande per $c$. Un modello di tutto, senza le costanti, è un modello di $\operatorname{Th}(\mathbb{N}, <)$, e il valore di $c$ ha infiniti elementi sotto di esso.
3. Aggiungi costanti $c_i$ e gli enunciati $P(c_i)$ e $\neg c_i = c_j$ per $i \neq j$. Una parte finita menziona $m$ costanti ed è soddisfatta in un modello di $T$ in cui $P$ ha $m$ elementi. Per compattezza l'insieme intero ha un modello, e in esso $P$ è infinito.
:::

::: solution exr:lsk-q-substructures
$(\mathbb{Z}, <)$ non lo è: $\exists y \, (x_1 < y \wedge y < x_2)$ con i valori $0, 1$ è vera in $\mathbb{Q}$ e falsa in $\mathbb{Z}$. L'insieme $\{0\}$ non lo è: $\exists y \, (y < x)$ è vera in $\mathbb{Q}$ per $x = 0$. Lo sono i razionali positivi e i razionali in $(0, 1)$. Sia $F$ un insieme finito di elementi della sottostruttura e $b \in \mathbb{Q}$. Un'applicazione lineare su un numero finito di intervalli, con punti di rottura razionali e valori razionali in essi, è un isomorfismo da $(\mathbb{Q}, <)$ a sé stesso. Scegli un'applicazione di questo tipo che fissi $F$ e mandi $b$ nella sottostruttura, come nell'@ex:lsk-q-in-r. Se $F$ è vuoto, funziona la traslazione $x \mapsto x - b + \tfrac{1}{2}$. Poi applica l'@exr:lsk-automorphisms.
:::

::: solution exr:lsk-finite-filters
Sia $G$ un filtro proprio su $I$. Ha un numero finito di membri, quindi l'intersezione $X$ di tutti appartiene a $G$, e $X \neq \emptyset$ poiché $G$ è proprio. Ogni insieme che contiene $X$ appartiene a $G$, e ogni membro di $G$ contiene $X$. Quindi $G$ è il filtro principale di $X$. Viceversa ogni $X$ non vuoto dà un filtro proprio. Quindi ci sono $2^n - 1$ filtri propri, e $G$ è un ultrafiltro esattamente quando $X$ ha un elemento, e questo dà $n$ ultrafiltri. Per $I = \{0, 1, 2\}$ i sette filtri sono quelli di $\{0\}$, $\{1\}$, $\{2\}$, $\{0, 1\}$, $\{0, 2\}$, $\{1, 2\}$ e $I$, e i primi tre sono gli ultrafiltri.
:::

::: solution exr:lsk-finite-ultrapower
Sia $a \colon I \to A$, con valori $v_1, \dots, v_m$. Allora $I$ è l'unione degli insiemi $a^{-1}(v_j)$, quindi uno di essi appartiene a $U$, e $a$ è equivalente alla funzione costante $v_j$. Quindi l'applicazione diagonale è suriettiva. È iniettiva poiché è un'immersione elementare (@prop:lsk-diagonal). Un'immersione elementare suriettiva è un isomorfismo.
:::

::: solution exr:lsk-finite-variants
1. Un insieme così avrebbe modelli con $2m$ elementi per ogni $m$, quindi per la @prop:lsk-large-finite-models avrebbe un modello infinito.
2. Una struttura soddisfa tutti i $\lambda_n$ esattamente quando ha almeno $n$ elementi per ogni $n$. Se un numero finito di enunciati avesse come modelli le strutture infinite, la loro congiunzione sarebbe un enunciato così, il che è escluso dalla @prop:lsk-finite-not-axiomatizable.
:::

::: solution exr:lsk-char-zero
Supponiamo che un insieme finito lo faccia, e sia $\sigma$ la congiunzione dei suoi membri. Allora $\sigma$ è vero in ogni campo di caratteristica $0$. Per la @prop:lsk-char-p è vero in $\mathbb{F}_p$ per ogni primo $p$ abbastanza grande. Ma $\mathbb{F}_p$ non ha caratteristica $0$, quindi non è un modello dell'insieme.
:::

::: solution exr:lsk-shifted-n
L'applicazione $n \mapsto n - 1$ è una biiezione da $\mathbb{N} \setminus \{0\}$ su $\mathbb{N}$ e preserva l'ordine, quindi è un isomorfismo, e $\mathfrak{A} \equiv \mathfrak{B}$ per il @thm:fol-isomorphism-invariance. Sia $\varphi(x) = \neg \exists y \, (y < x)$ e $a = 1$. Allora $\mathfrak{A} \models \varphi[1]$, poiché $1$ è l'elemento minimo di $A$, e $\mathfrak{B} \models \varphi[1]$ non vale, poiché $0 < 1$. Al criterio manca il testimone $0$ di $\exists y \, (y < x)$ per $x = 1$.
:::

::: solution exr:lsk-char-p-converse
Supponiamo che $\sigma$ sia falso in ogni campo di caratteristica $0$. Allora $\neg \sigma$ è vero in ciascuno di essi, e per la @prop:lsk-char-p esiste $N$ tale che $\neg \sigma$ sia vero in ogni campo di caratteristica $p > N$. Questo contraddice l'ipotesi per un primo $p > N$ nell'insieme infinito. Per l'esempio prendi $\sigma = \exists x \, (x \cdot x = 1 + 1)$. È falso in $\mathbb{Q}$ e vero in $\mathbb{R}$. Se $2$ è un quadrato in $\mathbb{F}_p$, allora è un quadrato in ogni campo di caratteristica $p$, che contiene una copia di $\mathbb{F}_p$. Ci sono infiniti $p$ così: dati i primi $p_1, \dots, p_k$, sia $P$ il loro prodotto e $q$ un fattore primo di $2 P^2 - 1$. Allora $q$ è dispari, diverso da ogni $p_i$, e $2 \equiv (P^{-1})^2$ modulo $q$.
:::

::: solution exr:lsk-compute
Per i primi $p < 200$ ci sono $46$ primi. I dati:

- $\neg (1 + 1 = 0)$ non vale solo per $p = 2$.
- $\exists x \, (x \cdot x = 1 + 1)$ non vale per $25$ primi, tra cui $3, 5, 11, 13$ e $197$.
- $\exists x \, (x \cdot x + 1 = 0)$ non vale per $24$ primi, tra cui $3, 7, 11, 19$ e $199$.
- $\exists x \, (x \cdot x + 1 + 1 = 0)$ non vale per $25$ primi, tra cui $5, 7, 13, 23$ e $199$.
- La disgiunzione degli ultimi tre vale per tutti i $46$ primi.
- $\exists x \, \exists y \, (x \cdot x + y \cdot y + 1 = 0)$ vale per tutti i $46$ primi.
- $\forall x \, (x \cdot x \cdot x = x)$ vale solo per $2$ e $3$.
- $\forall x \, \exists y \, (y \cdot y \cdot y = x)$ non vale per $21$ primi, esattamente per i primi $p$ con $p \equiv 1 \pmod 3$ nell'intervallo, da $7$ a $199$.
- L'enunciato sugli inversi vale per tutti i $46$ primi.

Gli enunciati che valgono per tutti i $p$ abbastanza grandi nei dati sono $\neg (1 + 1 = 0)$, la disgiunzione, l'enunciato con $x \cdot x + y \cdot y + 1$, e l'enunciato sugli inversi. Di questi, $\neg (1 + 1 = 0)$ e l'enunciato sugli inversi valgono in $\mathbb{Q}$. La disgiunzione e l'enunciato con $x \cdot x + y \cdot y + 1$ non valgono in $\mathbb{Q}$, quindi mostrano di nuovo che il viceversa della @prop:lsk-char-p non vale. La disgiunzione vale in $\mathbb{F}_p$ poiché il prodotto di due elementi non quadrati è un quadrato lì, e $(-1) \cdot 2 = -2$. L'applicazione cubo $x \mapsto x^3$ è una biiezione di $\mathbb{F}_p$ esattamente quando $3$ non divide $p - 1$, un fatto di algebra, e questo spiega lo schema.
:::

::: solution exr:lsk-ultrapower-order
Nella colonna $i$, $d(i) + d(i) = 2i = e(i)$, quindi $d + d = e$ vale in tutte le colonne. $d(i) < e(i)$ vale per $i \geq 1$, e questo insieme ha un complementare finito, quindi appartiene a $U$. Per il @thm:lsk-los, $d$ soddisfa $\exists y \, (y + y = x)$ in $\mathfrak{M}$ esattamente quando l'insieme delle colonne $i$ con $i$ pari appartiene a $U$. Altrimenti l'insieme degli $i$ dispari appartiene a $U$, e $d$ soddisfa $\exists y \, (S(y + y) = x)$.
:::

::: solution exr:lsk-los-forall
Scrivi $X = \| \psi[\vec{a}] \|$ e $Y = \| \chi[\vec{a}] \|$. Allora $\| (\psi \to \chi)[\vec{a}] \| = (I \setminus X) \cup Y$. Per la proprietà delle unioni e il punto 4, questo insieme appartiene a $U$ esattamente quando $X \notin U$ oppure $Y \in U$, il che per l'ipotesi induttiva significa che $\psi$ non vale o $\chi$ vale nell'ultraprodotto. Per $\leftrightarrow$ l'insieme è $(X \cap Y) \cup ((I \setminus X) \cap (I \setminus Y))$, che appartiene a $U$ esattamente quando sia $X$ sia $Y$ appartengono a $U$ o nessuno dei due. Per $\forall y \, \psi$, sia $Z$ l'insieme degli $i$ tali che $\psi$ vale in $\vec{a}(i)$ e ogni $b \in A_i$. Se $Z \in U$, allora per ogni $b$ nel prodotto $\| \psi[\vec{a}, b] \| \supseteq Z$ appartiene a $U$, quindi $\psi$ vale in $[b]$ per ogni $[b]$. Se $Z \notin U$, allora $I \setminus Z \in U$. Scegli $b(i) \in A_i$ con $\psi$ falsa in $\vec{a}(i), b(i)$ per $i \notin Z$, e un qualsiasi $b(i)$ per $i \in Z$. Allora $\| \psi[\vec{a}, b] \|$ non incontra $I \setminus Z$, quindi non appartiene a $U$, e $\psi$ non vale in $[b]$. I casi $\neg$, $\to$, $\leftrightarrow$ e $\forall$ usano il punto 4, e non valgono per un filtro che non è un ultrafiltro.
:::

::: solution exr:lsk-automorphisms
Sia $\mathfrak{B} \models \varphi[a_1, \dots, a_n, b]$ con $a_i \in A$ e $b \in B$. Sia $h$ un'applicazione che fissa $F = \{ a_1, \dots, a_n \}$ con $h(b) \in A$. Per il @thm:fol-isomorphism-invariance, $\mathfrak{B} \models \varphi[a_1, \dots, a_n, h(b)]$, quindi il criterio di Tarski-Vaught vale. L'@ex:lsk-q-in-r costruisce applicazioni $h$ di questo tipo per $(\mathbb{Q}, <) \subseteq (\mathbb{R}, <)$, e la soluzione dell'@exr:lsk-q-substructures lo fa per sottoinsiemi di $\mathbb{Q}$.
:::

::: solution exr:lsk-elementary-union
Ogni ennupla di $A$ appartiene a un qualche $A_k$, quindi $\mathfrak{A}$ è ben definita, e $\mathfrak{A}_k \subseteq \mathfrak{A}$. Per la @prop:lsk-elementary-chain, $\mathfrak{A}_k \preccurlyeq \mathfrak{A}_m$ per $k \leq m$. Dimostra la tesi per tutti i $k$ contemporaneamente, per induzione su $\varphi$. Le formule atomiche seguono dalla @prop:fol-substructure-qf, e i connettivi dall'ipotesi induttiva. Sia $\varphi = \exists y \, \psi$ e $\vec{a}$ in $A_k$. Un testimone in $A_k$ per $\mathfrak{A}_k$ è un testimone per $\mathfrak{A}$ per ipotesi. Se $\mathfrak{A} \models \psi[\vec{a}, b]$ con $b \in A_m$, $m \geq k$, allora $\mathfrak{A}_m \models \psi[\vec{a}, b]$ per ipotesi, quindi $\mathfrak{A}_m \models \varphi[\vec{a}]$, e $\mathfrak{A}_k \models \varphi[\vec{a}]$ poiché $\mathfrak{A}_k \preccurlyeq \mathfrak{A}_m$. Il caso $\forall$ segue nello stesso modo con $\neg \exists y \, \neg \psi$.
:::

::: solution exr:lsk-finite-below
Supponiamo che $T$ sia un insieme così. Allora $(\mathbb{N}, <)$ è un modello di $T$. Aggiungi costanti $c, c_0, c_1, \dots$ e gli enunciati $c_i < c$ e $\neg c_i = c_j$ per $i \neq j$. Una parte finita ha un modello $(\mathbb{N}, <)$ con un valore grande per $c$. Un modello dell'insieme intero ha un elemento con infiniti elementi sotto di esso, una contraddizione. Un ordine lineare in cui ogni elemento ha un numero finito di elementi sotto di esso è un buon ordinamento. In un sottoinsieme non vuoto prendi un elemento $x$. Il minimo tra gli elementi del sottoinsieme minori o uguali a $x$, che sono in numero finito, è il minimo del sottoinsieme. Il viceversa non vale: $\mathbb{N}$ con un elemento aggiunto sopra tutti i numeri è un buon ordinamento, e il nuovo elemento ha infiniti elementi sotto di esso.
:::

::: solution exr:lsk-connected
Supponiamo che $T$ abbia come modelli i grafi connessi. Sia $\delta_0$ l'enunciato $\neg c = d$, $\delta_1$ l'enunciato $\neg E(c, d)$, e per $n \geq 2$ sia $\delta_n$ l'enunciato
$$ \neg \exists x_1 \cdots \exists x_{n - 1} \, (E(c, x_1) \wedge E(x_1, x_2) \wedge \dots \wedge E(x_{n - 1}, d)) . $$
Un sottoinsieme finito di $T \cup \{ \delta_n : n \geq 0 \}$ contiene $\delta_n$ solo per $n \leq m$. Prendi il cammino con vertici $0, 1, \dots, m + 1$ e archi tra $i$ e $i + 1$, con $c = 0$ e $d = m + 1$. È connesso, e un cammino di lunghezza $n$ da $0$ compie al massimo $n$ passi, quindi non raggiunge $m + 1$ per $n \leq m$. Per compattezza l'insieme intero ha un modello. È un grafo connesso per ipotesi, ma nessun cammino unisce $c$ e $d$, una contraddizione.
:::

::: solution exr:lsk-los
Le formule $(\psi \vee \chi)$, $(\psi \to \chi)$, $(\psi \leftrightarrow \chi)$ e $\forall y \, \psi$ sono equivalenti a $\neg (\neg \psi \wedge \neg \chi)$, $\neg (\psi \wedge \neg \chi)$, la congiunzione di due implicazioni, e $\neg \exists y \, \neg \psi$. Formule equivalenti hanno gli stessi insiemi $\| \cdot \|$ e la stessa verità nell'ultraprodotto. Quindi basta dimostrare la tesi per formule costruite con $\neg$, $\wedge$ ed $\exists$, e la dimostrazione del @thm:lsk-los tratta questi tre casi. Per l'ultrapotenza ogni colonna è $\mathfrak{B}$, quindi gli insiemi sono $\{ i : \mathfrak{B} \models \varphi[a_1(i), \dots, a_n(i)] \}$.
:::

::: solution exr:lsk-skolem
Sia $J_0 = \mathbb{N}$. Se $J_k \cap S_k$ è infinito, sia $J_{k + 1} = J_k \cap S_k$, e altrimenti sia $J_{k + 1} = J_k \setminus S_k$, che è infinito. Scegli $j_k \in J_{k + 1}$ con $j_k > j_{k - 1}$ e sia $J = \{ j_0, j_1, \dots \}$. Per ogni $k$, gli elementi $j_m$ con $m \geq k$ appartengono a $J_{k + 1}$, quindi tutti tranne un numero finito di elementi di $J$ appartengono a $S_k$, oppure tutti tranne un numero finito stanno fuori da esso. Chiama un insieme della lista grande quando contiene tutti tranne un numero finito di elementi di $J$. Per gli insiemi della lista, esattamente uno tra un insieme e il suo complementare è grande, e l'intersezione di due insiemi grandi è grande. La dimostrazione del @thm:lsk-los usa queste proprietà. Bisogna che la lista contenga ogni insieme $\| \varphi[f_1, \dots, f_n] \|$ che l'induzione incontra, e che i testimoni del caso $\exists$ possano essere scelti tra le funzioni. I testimoni minimi danno funzioni così, e solo un numero numerabile di formule e funzioni compare.
:::

::: solution exr:lsk-lowenheim
Sia $C = \{ b_0, g(b_0), g(g(b_0)), \dots \}$. È numerabile, come immagine di $\mathbb{N}$. Il linguaggio ha solo simboli di relazione, quindi $C$ è l'universo di una sottostruttura $\mathfrak{C}$. Per $c \in C$, anche $g(c) \in C$, e $\mathfrak{B} \models \varphi[c, g(c)]$. Poiché $\varphi$ non ha quantificatori, $\mathfrak{C} \models \varphi[c, g(c)]$ per la @prop:fol-substructure-qf. Quindi $\mathfrak{C} \models \sigma$. Per $\forall x \, \forall y \, \exists z \, \varphi$ prendi $g \colon B^2 \to B$ e gli stadi $C_0 = \{ b_0 \}$ e $C_{k + 1} = C_k \cup \{ g(c, c') : c, c' \in C_k \}$. L'unione è numerabile e lo stesso ragionamento si applica. Allo stesso modo ogni enunciato $\forall x_1 \cdots \forall x_n \, \exists y \, \varphi$ con $\varphi$ priva di quantificatori, e ogni congiunzione finita di enunciati di questo tipo, ha un modello numerabile se ha un modello.
:::
