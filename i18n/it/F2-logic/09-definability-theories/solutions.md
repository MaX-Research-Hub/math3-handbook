---
title: Soluzioni
source: content/F2-logic/09-definability-theories/solutions.md
source_hash: "5b104158"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:dfn-definable
1. La formula $\exists y \, (y < x \wedge \forall z \, (z < x \to z = y))$ dice che esattamente un elemento sta sotto $x$. Definisce $\{1\}$.
2. L'insieme $\{0\}$ è definito da $x + x = x$. L'insieme $\{1\}$ non è definibile senza parametri: l'automorfismo $x \mapsto -x$ manda $1$ in $-1$, quindi per il @thm:dfn-automorphism un insieme definibile che contiene $1$ contiene anche $-1$.
3. Il linguaggio è numerabile, quindi le formule sono un'infinità numerabile (@lem:henk-formulas-countable). Ogni elemento definibile $a$ è definito da qualche formula $\varphi(x)$, e una formula definisce al più un elemento in questo modo. Quindi gli elementi definibili sono al più un'infinità numerabile e l'insieme più che numerabile $A$ ha un elemento non definibile.
:::

::: answer chk:dfn-theories
1. No. L'enunciato $\forall x \, (x = x)$ è vero in ogni struttura, quindi $\emptyset \models \forall x \, (x = x)$, ma non appartiene a $\emptyset$. L'insieme $\operatorname{Cn}(\emptyset)$ è l'insieme degli enunciati di $\mathcal{L}$ che sono veri in tutte le $\mathcal{L}$-strutture.
2. $\operatorname{Th}(\mathbb{Z}, <)$ è completa per la @prop:dfn-th-complete. La teoria degli ordini lineari non lo è: non decide né $\exists x \, \forall y \, (x = y \vee x < y)$ né la sua negazione.
3. $\operatorname{Cn}(T) \subseteq \operatorname{Cn}(T')$ poiché $T \subseteq T'$. Sia $T' \models \sigma$. Se $T \not\models \sigma$, allora per completezza $T \models \neg \sigma$, quindi $T' \models \neg \sigma$ e $T'$ non ha modelli. Quindi $T \models \sigma$.
:::

::: answer chk:dfn-categoricity
1. Non c'è nulla fra $0$ e $1$. L'assioma di densità $\forall x \, \forall y \, (x < y \to \exists z \, (x < z \wedge z < y))$ non vale.
2. Sì, per il @thm:dfn-cantor. Sono entrambi modelli numerabili di $\mathrm{DLO}$.
3. Una struttura è un insieme non vuoto e ogni biiezione fra due insiemi è un isomorfismo. Quindi due modelli della stessa cardinalità infinita sono isomorfi. L'enunciato $\forall x \, \forall y \, (x = y)$ è vero in un insieme con un elemento e falso in un insieme con due, quindi $T$ non decide né questo enunciato né la sua negazione. L'ipotesi che non vale è che $T$ non ha modelli finiti.
:::

::: answer chk:dfn-ef-games
1. Il rango è $1 + \max(1, 2) = 3$.
2. Vince il Guastatore. Nel turno $1$ gioca il punto centrale $2$ di $L_3$. Se il Duplicatore risponde con $1$ in $L_2$, il Guastatore gioca $1$ in $L_3$, sotto $2$, e in $L_2$ non c'è nulla sotto $1$. Se il Duplicatore risponde con $2$, il Guastatore gioca $3$ in $L_3$ e in $L_2$ non c'è nulla sopra $2$.
3. Dopo un turno l'applicazione $\{(a, b)\}$ ha un punto. Valgono le condizioni $a = a$ e $b = b$, mentre $a < a$ e $b < b$ non valgono, quindi è un isomorfismo parziale.
:::

::: answer chk:dfn-qe
1. Un modello di $\mathrm{DLO}$ non ha elemento minimo e sotto il minore fra $x$ e $z$ c'è un elemento. Quindi la formula è equivalente a $\neg \bot$. L'algoritmo dà lo stesso risultato: $y$ non ha limiti superiori, quindi non resta nessuna condizione.
2. No. La formula è falsa in $(0, 1)$ e vera in $(0, 2)$. Una formula atomica in $x, y$ è una tra $x < y$, $y < x$, $x = y$, $x < x$, $y < y$, $x = x$, $y = y$, e tutte hanno lo stesso valore di verità in $(0, 1)$ e in $(0, 2)$. Quindi lo stesso vale per ogni formula senza quantificatori.
3. I numeri pari sono definiti da $\exists y \, (y + y = x)$. L'insieme delle potenze di $2$ non è definitivamente periodico, perché l'intervallo fra $2^k$ e $2^{k + 1}$ cresce. Per la @prop:dfn-presburger-periodic non è definibile.
:::

::: answer chk:dfn-interpretations
1. Le coppie $(a, b)$ con $a - b = -2$, cioè $(0, 2), (1, 3), (2, 4)$ e così via.
2. Ogni numero complesso è $a + i b$ per esattamente una coppia $(a, b)$ di numeri reali, quindi l'applicazione $h$ è iniettiva su $\mathbb{R}^2$.
3. Con $\delta$ uguale a $x_1 = x_1$ e la formula per l'ordine dell'@ex:dfn-z-in-n, la traduzione è
$$
\forall y_1 \, \forall y_2 \, \big( y_1 = y_1 \to \exists z_1 \, \exists z_2 \, ( z_1 = z_1 \wedge \exists w \, (\neg (w = w + w) \wedge y_1 + z_2 + w = y_2 + z_1) ) \big) .
$$
:::

::: answer chk:dfn-ax-grothendieck
1. Se $a < b$ allora $a^3 < b^3$, quindi l'applicazione è iniettiva. Supponiamo che $(p / q)^3 = 2$ con $p, q$ interi privi di un fattore primo comune. Allora $p^3 = 2 q^3$, quindi $p$ è pari, $8$ divide $2 q^3$ e $q$ è pari: una contraddizione. Quindi $2$ non è nell'immagine. Il campo $\mathbb{Q}$ non è algebricamente chiuso, quindi non è un modello di $\mathrm{ACF}_0$, e il passo da $\mathrm{ACF}_0$ a un campo non funziona.
2. I monomi di grado al massimo $2$ in una variabile sono $1, x, x^2$, quindi
$$
\forall c_1 \, \forall c_2 \, \forall c_3 \, \big( \forall x \, \forall y \, (c_1 + c_2 x + c_3 x x = c_1 + c_2 y + c_3 y y \to x = y) \to \forall z \, \exists x \, (c_1 + c_2 x + c_3 x x = z) \big) .
$$
3. Nella dimostrazione del @lem:dfn-lefschetz, nel passo da (2) a (3), attraverso il @cor:lsk-compactness-consequence. Il passo da (4) a (2) la usa di nuovo attraverso il passo da (2) a (3).
:::

## Esercizi

::: solution exr:dfn-small-definable
1. L'elemento $0$ è definito da $\forall y \, \neg (y < x)$ e ogni elemento da $\delta_k$ dell'@ex:dfn-n-order. Un insieme $\{a_1, \dots, a_r\}$ è definito da $\delta_{a_1}(x) \vee \dots \vee \delta_{a_r}(x)$ e $\emptyset$ da $\neg (x = x)$.
2. La rotazione $i \mapsto i + 1$ modulo $4$ è un automorfismo di $C_4$. Per il @thm:dfn-automorphism un insieme definibile $X$ viene mandato su sé stesso. Se $X$ contiene un vertice, contiene tutti e quattro.
3. Gli automorfismi che fissano $0$ sono l'identità e l'applicazione che scambia $1$ e $3$. Quindi un insieme definibile con parametro $0$ è un'unione degli insiemi $\{0\}$, $\{2\}$ e $\{1, 3\}$. Ognuna di queste unioni è definibile: $\{0\}$ con $x = c$, $\{1, 3\}$ con $E(x, c)$, $\{2\}$ con $\neg (x = c) \wedge \neg E(x, c)$, e le unioni con le disgiunzioni. Quindi ci sono $8$ insiemi di questo tipo.
:::

::: solution exr:dfn-which-complete
1. Completa, per la @prop:dfn-th-complete.
2. Non completa: in $(\mathbb{N}, <)$ esiste un elemento minimo e in $(\mathbb{Z}, <)$ no.
3. Completa: i suoi modelli sono gli insiemi con un elemento, due qualsiasi sono isomorfi, quindi sono elementarmente equivalenti, e si applica la @prop:dfn-complete-iff-equivalent.
4. Non completa, per il @chk:dfn-categoricity.
5. Completa, per la @prop:dfn-acf-complete.
6. Non completa: $\exists x \, (x \cdot x = 1 + 1)$ è vero in $\mathbb{R}$ e falso in $\mathbb{Q}$.
:::

::: solution exr:dfn-two-rounds
1. Nel turno $1$ il Duplicatore risponde con un punto qualsiasi. Nel turno $2$, se il Guastatore gioca il punto scelto prima, il Duplicatore risponde con il suo corrispondente. Se il Guastatore gioca sotto di esso, il Duplicatore risponde con un punto qualsiasi sotto il corrispondente, e sopra in modo analogo. Nessuno dei due ordini ha estremi, quindi la risposta esiste, e le due coppie formano un isomorfismo parziale.
2. Il Guastatore gioca $0$ e poi $1$ in $\mathbb{Z}$. Il Duplicatore deve rispondere con razionali $q < q'$, altrimenti ha perso. Nel turno $3$ il Guastatore gioca $(q + q') / 2$ in $\mathbb{Q}$. Il Duplicatore ha bisogno di un intero strettamente fra $0$ e $1$, e non ce n'è.
3. L'enunciato di densità $\forall x \, \forall y \, (x < y \to \exists z \, (x < z \wedge z < y))$ ha rango $3$. È vero in $\mathbb{Q}$ e falso in $\mathbb{Z}$. Le prime due mosse del Guastatore sono valori di $x$ e $y$ che lo rendono falso in $\mathbb{Z}$, e la sua terza mossa è un valore di $z$ in $\mathbb{Q}$ che non ha corrispondente.
:::

::: solution exr:dfn-real-order
$\{0\}$ è definito da $x + x = x$ e $\{1\}$ da $x \cdot x = x \wedge \neg (x + x = x)$. Poiché un numero reale è $\geq 0$ se e solo se è un quadrato, $a \leq b$ vale se e solo se $\exists z \, (b = a + z \cdot z)$ vale in $(a, b)$. Per il @thm:dfn-automorphism con $n = 2$, un automorfismo $\pi$ soddisfa $a \leq b$ se e solo se $\pi(a) \leq \pi(b)$.
:::

::: solution exr:dfn-evens-z
l'applicazione $x \mapsto x + 1$ è un automorfismo di $(\mathbb{Z}, <)$. Manda i numeri pari nei numeri dispari, quindi per il @thm:dfn-automorphism l'insieme dei numeri pari non è definibile senza parametri. In $(\mathbb{Z}, +)$ la formula $\exists y \, (y + y = x)$ lo definisce. Gli automorfismi $x \mapsto x + c$ mostrano che $\emptyset$ e $\mathbb{Z}$ sono gli unici sottoinsiemi di $\mathbb{Z}$ definibili in $(\mathbb{Z}, <)$ senza parametri.
:::

::: solution exr:dfn-infinite-sets
Un modello di $T$ è un insieme infinito. Due insiemi della stessa cardinalità sono in biiezione e nel linguaggio vuoto una biiezione è un isomorfismo. Quindi $T$ è categorica in ogni cardinalità infinita. Ha un modello, $\mathbb{N}$, e nessun modello finito. Il linguaggio è numerabile, quindi $T$ è completa per il @thm:dfn-vaught. Per la @prop:dfn-complete-iff-equivalent, $\operatorname{Th}(\mathbb{N}) = \operatorname{Cn}(T) = T$.
:::

::: solution exr:dfn-z-plus-z
Sia $d(u, v)$ la distanza in $\mathbb{Z}$ e in $\mathbb{Z} + \mathbb{Z}$ sia $d(u, v)$ la distanza quando $u$ e $v$ stanno nella stessa copia e $\infty$ altrimenti. Il Duplicatore mantiene la proprietà della dimostrazione della @prop:dfn-linear-orders-rank dopo il turno $i$: i punti scelti stanno nello stesso ordine dei loro corrispondenti e le distanze coincidono o sono entrambe almeno $2^{n - i}$. Non servono punti aggiunti agli estremi. Se il Guastatore gioca $x$ fra i due punti scelti più vicini $u < v$, il Duplicatore risponde come in quella dimostrazione. Se $x$ sta sotto tutti i punti scelti, risponde alla stessa distanza sotto il minimo dei corrispondenti se $x$ gli è più vicino di $e = 2^{n - i - 1}$, e altrimenti alla distanza $e$ sotto quel minimo. Nessuno dei due ordini ha estremi, quindi questi punti esistono. Le distanze in $\mathbb{Z} + \mathbb{Z}$ fra le copie sono $\infty$, che supera ogni limite, quindi l'analisi dei casi funziona. Dopo il turno $n$ i punti scelti formano un isomorfismo parziale. Per il @thm:dfn-ef, $(\mathbb{Z}, <) \equiv_n \mathbb{Z} + \mathbb{Z}$ per ogni $n$, e ogni enunciato ha un certo rango $n$. Quindi $(\mathbb{Z}, <) \equiv \mathbb{Z} + \mathbb{Z}$.
:::

::: solution exr:dfn-finite-structure
Sia $A = \{a_1, \dots, a_m\}$ con gli $a_i$ distinti. Sia $\Delta(x_1, \dots, x_m)$ la congiunzione delle formule seguenti che valgono in $\mathfrak{A}$ per $a_1, \dots, a_m$. Sono $R(x_{i_1}, \dots, x_{i_r})$ o la sua negazione per ogni simbolo di relazione $R$; $f(x_{i_1}, \dots, x_{i_r}) = x_j$ per ogni simbolo di funzione $f$; e $c = x_j$ per ogni costante $c$. Poiché $\mathcal{L}$ e $m$ sono finiti, queste formule sono in numero finito. Sia
$$
\sigma = \exists x_1 \cdots \exists x_m \, \Big( \textstyle\bigwedge_{i < j} \neg (x_i = x_j) \wedge \forall y \, \textstyle\bigvee_{i} y = x_i \wedge \Delta \Big) .
$$
$\mathfrak{A} \models \sigma$ con $x_i = a_i$. Se $\mathfrak{B} \models \sigma$ con testimoni $b_1, \dots, b_m$, allora $a_i \mapsto b_i$ è una biiezione e $\Delta$ dice che conserva relazioni, funzioni e costanti. Quindi $\mathfrak{B} \cong \mathfrak{A}$. Ogni modello di $\operatorname{Th}(\mathfrak{A})$ soddisfa $\sigma$, quindi è isomorfo a $\mathfrak{A}$. Se $\mathfrak{B} \equiv \mathfrak{A}$ è finito, allora $\mathfrak{B} \models \sigma$ e $\mathfrak{B} \cong \mathfrak{A}$.
:::

::: solution exr:dfn-z-not-categorical
Per l'@exr:dfn-z-plus-z, $\mathbb{Z} + \mathbb{Z}$ è un modello di $\operatorname{Th}(\mathbb{Z}, <)$ ed è numerabile. In $\mathbb{Z}$ solo un numero finito di elementi sta fra due elementi qualsiasi. In $\mathbb{Z} + \mathbb{Z}$ tra $(0, 0)$ e $(1, 0)$ ce ne sono infiniti. Un isomorfismo conserva questa proprietà, quindi i due ordini non sono isomorfi. Non c'è contraddizione: il @thm:dfn-vaught dice che la categoricità dà la completezza, non il viceversa.
:::

::: solution exr:dfn-compute
Il programma stampa la tabella del numero massimo di turni vinti dal Duplicatore, con $4$ sulla diagonale. Fuori dalla diagonale il numero è $1$ quando $\min(m, k) \leq 2$, è $2$ quando $3 \leq \min(m, k) \leq 6$ ed è $3$ quando $\min(m, k) \geq 7$. Quindi per $m \neq k$ il numero è il più grande $n$ tale che $\min(m, k) \geq 2^n - 1$, cioè $\lfloor \log_2 (\min(m, k) + 1) \rfloor$. Il limite superiore è l'@exr:dfn-linear-orders-sharp e quello inferiore è la @prop:dfn-linear-orders-rank. Sul cammino con $4$ vertici e su $C_4$, il Duplicatore vince $2$ turni: in entrambi i grafi ogni vertice ha un vicino e un vertice diverso che non è un vicino. Il Guastatore vince $3$ turni con un estremo del cammino, che ha un solo vicino, e l'enunciato $\exists x \, \exists y \, (E(x, y) \wedge \forall z \, (E(x, z) \to z = y))$ di rango $3$ lo mostra. I test in examples/F2/efgame verificano entrambi i risultati.
:::

::: solution exr:dfn-embed-q
Elenca $A$ come $a_0, a_1, a_2, \dots$. Definisci $h(a_k)$ per ricorsione su $k$. L'applicazione $\{(a_i, h(a_i)) : i < k\}$ conserva l'ordine. $\mathbb{Q}$ è denso e non ha estremi, quindi esiste un razionale $q$ con la stessa posizione rispetto a $h(a_0), \dots, h(a_{k - 1})$ che $a_k$ ha rispetto ad $a_0, \dots, a_{k - 1}$. Questa è la metà «in avanti» della dimostrazione del @lem:dfn-extension, che usa solo queste proprietà dell'ordine a destra. Sia $h(a_k) = q$. Allora $h$ conserva l'ordine e, poiché l'ordine è stretto, $h$ è iniettiva.
:::

::: solution exr:dfn-dlo-completions
1. Sia $M$ un modello numerabile e sia $M'$ l'insieme $M$ privato dei suoi estremi. Se $a < b$ in $M$, c'è un elemento fra i due, che non è un estremo, quindi $M' \neq \emptyset$. Inoltre $M'$ è denso. Non ha elemento minimo: sotto $m \in M'$ c'è l'elemento minimo di $M$, se esiste, e per densità c'è un elemento di $M'$ fra i due. Se $M$ non ha elemento minimo, un elemento sotto $m$ sta in $M'$. Allo stesso modo $M'$ non ha elemento massimo. Per il @thm:dfn-cantor, $M' \cong \mathbb{Q} \cap (0, 1)$. Estendi l'isomorfismo mandando l'elemento minimo di $M$ in $0$ e il massimo in $1$, quando esistono.
2. Sia $\lambda$ l'enunciato che afferma che esiste un elemento minimo e sia $\gamma$ quello che afferma che ne esiste uno massimo. Sia $T_{\pm \pm} = \operatorname{Cn}(T_0 \cup \{\pm \lambda, \pm \gamma\})$ per le quattro scelte dei segni. Ognuna ha un modello per il punto 1, non ha modelli finiti ed è categorica nel numerabile per il punto 1. Per il @thm:dfn-vaught ognuna è completa. Sono diverse, poiché differiscono su $\lambda$ o su $\gamma$. Un'estensione completa $T'$ di $T_0$ decide $\lambda$ e $\gamma$, quindi contiene un $T_{\pm \pm}$ e per il @chk:dfn-theories coincide con esso. Quindi sono esattamente quattro.
:::

::: solution exr:dfn-linear-orders-sharp
Dimostriamo l'affermazione del suggerimento. Il gioco all'interno degli intervalli significa che gli estremi sono accoppiati e un punto giocato dal Guastatore fuori da un intervallo non serve mai. Se il Duplicatore risponde dentro un intervallo con un punto fuori dall'intervallo corrispondente, o su un estremo, perde subito.

Per $n = 0$ non c'è nulla da dimostrare, poiché $g, g' \geq 1$. Supponiamo che l'affermazione valga per $n$ e sia $g < g'$ con $g < 2^{n + 1}$. Se $g < 2^n$, il Guastatore vince in $n$ turni per l'affermazione per $n$. Altrimenti $2^n \leq g < g'$ e il Guastatore gioca il punto $u' + 2^n$ dell'intervallo più lungo. Il punto sta all'interno, poiché $g' > 2^n$. Il Duplicatore risponde con $u + s$ con $1 \leq s \leq g - 1$.

- Se $s < 2^n$, le parti sinistre hanno lunghezze $s \neq 2^n$ con $\min = s < 2^n$.
- Se $s \geq 2^n$, le parti destre hanno lunghezze $g - s$ e $g' - 2^n$. Qui $g - s \leq g - 2^n < g' - 2^n$ e $g - s \leq 2^{n + 1} - 1 - 2^n < 2^n$.

In entrambi i casi il Guastatore vince i restanti $n$ turni per l'affermazione per $n$, giocata in quelle parti.

Per l'esercizio, aggiungi $0$ e $m + 1$ a $L_m$, e $0$ e $k + 1$ a $L_k$. Le lunghezze $m + 1 \neq k + 1$ soddisfano $m + 1 < 2^n$, quindi il Guastatore vince $n$ turni.
:::

::: solution exr:dfn-infinite-sets-qe
Per il @lem:dfn-qe-one basta trattare $\exists y \, \psi$ con $\psi$ congiunzione di letterali. I letterali senza $y$ escono dal campo di $\exists y$. Un letterale $y = y$ si può eliminare e $\neg (y = y)$ rende $\psi$ equivalente a $\bot$. Se qualche congiunto è $y = x_i$, allora $\exists y \, \psi$ è equivalente alla formula $\psi$ con $x_i$ al posto di $y$. Altrimenti $\psi$ è una congiunzione di formule $\neg (y = x_i)$ e in un insieme infinito un $y$ così esiste sempre, quindi $\exists y \, \psi$ è equivalente a $\neg \bot$. Quindi $T$ ha eliminazione dei quantificatori. Una formula senza quantificatori in $x$ con parametri $c_1, \dots, c_k$ è costruita con $x = c_i$, $c_i = c_j$ e valori di verità. Quindi definisce una combinazione booleana degli insiemi $\{c_i\}$, che è un insieme finito o con complementare finito. Viceversa, $\{c_1, \dots, c_k\}$ è definito da $x = c_1 \vee \dots \vee x = c_k$ e il suo complementare dalla negazione.
:::

::: solution exr:dfn-ax-frobenius
1. L'enunciato $1 + 1 = 0$.
2. In caratteristica $p$ i coefficienti binomiali $\binom{p}{i}$ con $0 < i < p$ sono $0$, quindi $(a - b)^p = a^p - b^p$. Se $a^p = b^p$, allora $(a - b)^p = 0$ e un campo non ha elementi non nulli la cui potenza sia $0$, quindi $a = b$. Quindi è iniettiva, ed è un'applicazione polinomiale di grado $p$ in una variabile. Per il @lem:dfn-ax-closure è suriettiva, quindi ogni elemento di $K_p$ è una potenza $p$-esima.
3. L'iniettività vale come nel punto 2. Supponiamo che $t = (g / h)^p$ con $g$ e $h \neq 0$ polinomi. Allora $t \cdot h^p = g^p$. Il grado a sinistra è $1 + p \deg h$, che lascia resto $1$ dividendo per $p$, mentre quello a destra è $p \deg g$, che lascia resto $0$. Questa è una contraddizione.
:::

::: solution exr:dfn-vaught
Il criterio di Vaught chiede una teoria senza modelli finiti che sia categorica in qualche cardinalità infinita almeno pari alla cardinalità del linguaggio. Per un linguaggio numerabile questo è il @thm:dfn-vaught. Per la teoria $T$ dell'esercizio, prendiamo un isomorfismo parziale finito $p$ che conserva $<$ e $P$, e un nuovo punto $a$. Supponiamo che $a$ stia fra due punti del dominio. L'intervallo corrispondente nell'altro modello contiene un punto con $P$ e un punto senza $P$. Prendiamone uno con lo stesso valore di $P$ di $a$. Supponiamo invece che $a$ stia sopra tutti i punti del dominio. L'altro modello non ha estremi, quindi ha un punto sopra l'immagine del più grande, e fra i due ci sono punti con e senza $P$. Il caso sotto è analogo. Quindi il passo di estensione del @lem:dfn-extension vale per $T$ e la dimostrazione del @thm:dfn-cantor mostra che $T$ è categorica nel numerabile. La teoria $T$ ha un modello: $\mathbb{Q}$ con $P$ l'insieme dei razionali il cui denominatore è una potenza di $2$. I modelli di $T$ sono infiniti, quindi $T$ è completa per il @thm:dfn-vaught.
:::

::: solution exr:dfn-ehrenfeucht
1. Siano $\mathfrak{A}$ e $\mathfrak{B}$ modelli di $\mathrm{DLO}$. Per il @lem:dfn-extension il Duplicatore può estendere ogni isomorfismo parziale finito con un punto qualsiasi da uno dei due lati, quindi vince il gioco di $n$ turni per ogni $n$. Per il @thm:dfn-ef, $\mathfrak{A} \equiv_n \mathfrak{B}$ per ogni $n$, quindi $\mathfrak{A} \equiv \mathfrak{B}$.
2. Usa la strategia dell'@exr:dfn-z-plus-z con un punto aggiunto: l'elemento minimo $0$ di $\mathbb{N}$ è accoppiato con l'elemento minimo di $\mathbb{N} + \mathbb{Z}$ prima del gioco. La distanza fra un punto di $\mathbb{N}$ e un punto della copia di $\mathbb{Z}$ è $\infty$. Nessuno dei due ordini ha un elemento massimo, quindi esistono risposte sopra tutti i punti scelti, e sotto il punto scelto minimo quel punto limita l'intervallo come nella @prop:dfn-linear-orders-rank. Quindi il Duplicatore vince $n$ turni per ogni $n$ e per il @thm:dfn-ef si ha $(\mathbb{N}, <) \equiv \mathbb{N} + \mathbb{Z}$.
:::

::: solution exr:dfn-langford
I termini sono le variabili e le costanti $b$ ed $e$. Per il @lem:dfn-qe-one e la forma normale dell'@alg:dfn-dlo-qe, basta eliminare $\exists y$ da una congiunzione di formule $u < y$, $y < v$ e $y = w$, dove $u, v, w$ sono variabili o costanti diverse da $y$. Un congiunto $y < y$ dà $\bot$. Se qualche congiunto è $y = w$, sostituisci $w$ a $y$. Altrimenti sia $U$ l'insieme dei limiti inferiori $u$ e $V$ quello dei limiti superiori $v$. Allora $\exists y \, \psi$ è equivalente in $T$ a
$$
\textstyle\bigwedge_{u \in U, \, v \in V} u < v \ \wedge \ \textstyle\bigwedge_{u \in U} u < e \ \wedge \ \textstyle\bigwedge_{v \in V} b < v .
$$
Se $U$ e $V$ sono entrambi non vuoti, per densità esiste $y$ fra il più grande $u$ e il più piccolo $v$. Se $V$ è vuoto, $y = e$ funziona quando ogni $u < e$, e nessun $y$ esiste quando qualche $u$ è uguale a $e$. Il caso di $U$ vuoto è analogo con $b$. Quindi $T$ ha eliminazione dei quantificatori.

Senza le costanti, una formula atomica la cui unica variabile è $x$ è $x = x$ oppure $x < x$, quindi una formula senza quantificatori in $x$ definisce $\emptyset$ o tutto l'universo. La formula $\forall y \, (x = y \vee x < y)$ definisce l'insieme il cui unico elemento è l'elemento minimo, e in un modello con almeno due elementi questo insieme non è né vuoto né tutto l'universo.
:::
