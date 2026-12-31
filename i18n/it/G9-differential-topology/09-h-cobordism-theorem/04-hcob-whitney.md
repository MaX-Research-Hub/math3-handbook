---
title: Il trucco di Whitney
source: content/G9-differential-topology/09-h-cobordism-theorem/04-hcob-whitney.md
source_hash: "ad8bfa2f"
translator: agent
reviewed_by: ""
---

Due curve su un foglio di carta si incontrano in due punti e, tra i due punti, delimitano una piccola regione simile a una lente. Trascini una curva al di sopra di questa regione e tutte e due le intersezioni spariscono. La @fig:hcob-disc mostra la stessa situazione per due fogli di dimensione superiore. La regione è ora un disco di dimensione $2$ in uno spazio grande, e i fogli hanno molte direzioni che non vi appartengono. Quando possiamo ancora trascinare un foglio attraverso il disco?

::: figure fig:hcob-disc {fig=g9-hcob-disc width=1.0}
Due fogli che si incontrano in $p$ e $q$. In questa figura $M$ è una superficie e $N$ è una curva. (a) L'arco $C$ in $M$ e l'arco $C'$ in $N$ delimitano il disco $D$. Il resto del disco non incontra nessuno dei due fogli. (b) Una figura in dimensione $3$ nasconde un problema. Il disco può attraversare un foglio in altri punti. Se tutti e due i fogli hanno codimensione almeno $3$, una piccola spinta del disco elimina questi punti.
:::

## Il disco

Sia $P$ una varietà senza bordo, e siano $M$ e $N$ sottovarietà trasversali di dimensioni $r$ e $s$ con $r + s = \dim P$. Tutte e due sono sottoinsiemi chiusi di $P$. Si incontrano in punti isolati.

::: definition def:hcob-whitney-disc (Disco di Whitney) {lean="none: Mathlib has no isotopies between smooth embeddings"}
Siano $p$ e $q$ due punti di $M \cap N$. Sia $C$ un arco incorporato in $M$ e $C'$ uno in $N$, tutti e due da $p$ a $q$, che non contengono nessun altro punto di $M \cap N$. Un **disco di Whitney** per $p$ e $q$ è un embedding liscio $g$ di un intorno aperto $O$ della lente
$$ L = \{ (a, b) \in \mathbb{R}^2 : a^2 - 1 \leq b \leq 0 \} $$ {#eq:hcob-lens}
in $P$ con le seguenti proprietà. Manda il lato inferiore $b = a^2 - 1$ di $L$ in $C$ e il lato superiore $b = 0$ in $C'$. In $O$ sia $\gamma$ la parabola $b = a^2 - 1$ e $\gamma'$ la retta $b = 0$. Allora $g^{-1}(M) = \gamma$ e $g^{-1}(N) = \gamma'$, e $g$ è trasversale a $M$ e a $N$ lungo queste curve.
:::

I due vertici di $L$ sono $(-1, 0)$ e $(1, 0)$. Vanno in $p$ e $q$. *Trasversale lungo $\gamma$* significa qui che $g$ non è tangente a $M$ nella direzione attraverso $\gamma$.

::: lemma lem:hcob-disc-exists (Quando esiste un disco di Whitney) {lean="none: Mathlib has no transversality of maps to a submanifold"}
Sia $r \geq 2$, $s \geq 3$, e siano $p$, $q$, $C$ e $C'$ come nella @def:hcob-whitney-disc. Supponi che valga una delle seguenti condizioni.

1. $r \geq 3$, e il laccio che percorre $C$ e ritorna lungo $C'$ è contraibile in $P$.
2. $P \setminus N$ è semplicemente connesso.

Allora esiste un disco di Whitney per $p$ e $q$ con i lati $C$ e $C'$.
:::

::: proof
*Traccia.* Costruiamo una striscia sottile lungo i due archi. Il suo bordo interno è un laccio esterno a tutti e due i fogli. L'ipotesi riempie questo laccio con un disco e la posizione generale fa sì che il disco sia incorporato.

*Gli angoli.* Intorno a $p$ le varietà $M$ e $N$ sono gli insiemi degli zeri di applicazioni lisce in $\mathbb{R}^s$ e $\mathbb{R}^r$, e queste applicazioni formano una carta, poiché $M \pitchfork N$. Esistono quindi coordinate $(x, y) \in \mathbb{R}^r \times \mathbb{R}^s$ con $M = \{ y = 0 \}$ e $N = \{ x = 0 \}$. Dopo un cambio delle coordinate $x$ e delle coordinate $y$, l'arco $C$ è il semiasse del primo asse di $\mathbb{R}^r$, e $C'$ è quello del primo asse di $\mathbb{R}^s$. Il piano di questi due assi, con le coordinate $x_1$ e $y_1$, contiene la striscia vicino a $p$. Lo stesso vale in $q$. In tutti e due gli angoli fissa l'applicazione $(a, b) \mapsto (x_1, y_1) = (-b, \, b - a^2 + 1)$, con tutte le altre coordinate uguali a $0$. Il suo determinante è $-2a$, quindi è un diffeomorfismo locale nel piano in $(-1, 0)$ e in $(1, 0)$. Manda $\gamma$ sulla retta $y_1 = 0$, $\gamma'$ sulla retta $x_1 = 0$ e $L$ nel quadrante $x_1, y_1 \geq 0$. Parametrizziamo $C$ con $\gamma$ e $C'$ con $\gamma'$ in modo che ciò valga proprio vicino agli angoli.

*La striscia.* Lungo $C$ scegli un campo vettoriale liscio $X$ che non sia mai tangente a $M$. Vicino agli estremi è l'immagine di $\partial/\partial b$ con l'applicazione dell'angolo, con componente $y_1$ uguale a $1$. Un campo di questo tipo esiste, poiché il fibrato normale di $M$ lungo l'arco è banale e $\mathbb{R}^s \setminus 0$ è connesso per $s \geq 2$. Allo stesso modo scegli lungo $C'$ un campo non tangente a $N$. Ciò richiede $r \geq 2$. Un'applicazione liscia $g_0$ da un intorno di $\partial L$ in $P$ assume i valori dati su $\gamma$ e $\gamma'$, ha le derivate date lungo queste curve ed è l'applicazione dell'angolo vicino ai due angoli. Per costruirla si incollano applicazioni definite su pezzi piccoli con una partizione dell'unità e la retrazione del @lem:trnv-retraction. Su $\partial L$ l'applicazione $g_0$ è iniettiva e la sua derivata è iniettiva, quindi è un embedding vicino a $\partial L$. In un punto di $\gamma$ una delle funzioni che definiscono $M$ ha, dopo composizione con $g_0$, una derivata trasversale a $\gamma$ diversa da $0$. Il suo insieme degli zeri vicino a questo punto è una curva. Contiene $\gamma$ e l'insieme $g_0^{-1}(M)$, quindi $g_0^{-1}(M) = \gamma$ lì. I punti di $C'$ lontani da $p$ e $q$ hanno una distanza da $M$. Perciò $g_0^{-1}(M) = \gamma$ in un intorno piccolo $O_1$ di $\partial L$, e $g_0^{-1}(N) = \gamma'$ lì.

*Il disco.* Sia $L_1 \subset \operatorname{int} L$ un disco liscio leggermente più piccolo con $L \setminus \operatorname{int} L_1 \subset O_1$, e sia $L_0 \subset \operatorname{int} L_1$ ancora un po' più piccolo, anch'esso con $L \setminus \operatorname{int} L_0 \subset O_1$. Il laccio $g_0(\partial L_0)$ è omotopo in $P$ al laccio $C \cup C'$, e non incontra $M \cup N$. Nella condizione 1 è contraibile in $P$, e nella condizione 2 in $P \setminus N$. Esiste quindi un'applicazione continua $f$ su $O_1 \cup L_1$ che coincide con $g_0$ all'esterno di $L_0$, nel secondo caso con $f(L_1) \cap N = \emptyset$. Sia $L_2$ un disco liscio in $O_1 \cup L_1$ che contiene $L$ nel suo interno. Applica la @prop:trnv-discs a $f$ su $L_2$, in dimensione $r + s \geq 5$. La sua dimostrazione modifica l'applicazione solo dove una certa funzione di taglio non è $0$. Questa funzione può essere $0$ su un compatto sul quale $f$ è un'immersione liscia iniettiva e che contiene un intorno del bordo. La poniamo $0$ su $L_2 \setminus \operatorname{int} L_1$. Otteniamo così un embedding $g$ che coincide con $g_0$ su $L_2 \setminus L_1$. Sulla parte modificata esso evita sottovarietà date di codimensione almeno $3$. Nella condizione 1 prendiamo $M$ e $N$, con codimensioni $s$ e $r$. Nella condizione 2 prendiamo solo $M$. Lì $N$ può avere codimensione $2$, ma $g$ resta quanto vogliamo vicina a $f$, quindi $g(L_1)$ non incontra $N$. Quindi $g^{-1}(M) = \gamma$ e $g^{-1}(N) = \gamma'$.
:::

## I segni

Il disco da solo non basta. Dobbiamo sapere anche in quali direzioni i due fogli lo lasciano. Questa è la parte difficile, ed è qui che entrano in gioco i segni. Sia $E = g^* TP / TO$ il fibrato normale di $g$ su $O$, di rango $r + s - 2$. Lungo $\gamma$ lo spazio tangente di $M$ ha immagine $\xi$ in $E$, di rango $r - 1$. Lungo $\gamma'$ lo spazio tangente di $N$ ha immagine $\zeta$ in $E$, di rango $s - 1$. Negli angoli $E = \xi \oplus \zeta$.

::: lemma lem:hcob-bundle (Fibrati su un insieme stellato) {lean="none: Mathlib has no statement that a vector bundle over a contractible base is trivial"}
Sia $L \subset \mathbb{R}^i$ compatto e stellato rispetto a $\mathbf{0}$, e sia $E$ un sottofibrato vettoriale liscio di $O \times \mathbb{R}^K$ su un aperto $O \supset L$. Allora $E$ ammette una base liscia in un intorno di $L$.
:::

::: proof
Sia $\pi_o$ la proiezione ortogonale di $\mathbb{R}^K$ sulla fibra $E_o$. Dipende in modo liscio da $o$. Poiché $L$ è compatto, esiste un $m$ tale che $\| \pi_{o'} - \pi_{o''} \| < 1$ per ogni $o$ vicino a $L$ e ogni $l < m$, dove $o' = \frac{l}{m} o$ e $o'' = \frac{l+1}{m} o$. Se $\mathbf{e} \in E_{o'}$ e $\pi_{o''}\mathbf{e} = \mathbf{0}$, allora $|\mathbf{e}| = |(\pi_{o'} - \pi_{o''}) \mathbf{e}| < |\mathbf{e}|$ a meno che $\mathbf{e} = \mathbf{0}$. Quindi $\pi_{o''} \colon E_{o'} \to E_{o''}$ è un isomorfismo. La composizione $\pi_o \circ \pi_{(m-1)o/m} \circ \dots \circ \pi_{o/m}$ manda una base di $E_{\mathbf{0}}$ in una base di $E_o$, in modo liscio in $o$.
:::

I fibrati seguenti sono sottofibrati di un fibrato banale: incorpora $P$ in $\mathbb{R}^K$ e prendi i complementi ortogonali al posto dei quozienti. La lente è stellata rispetto a $(0, -\frac12)$, poiché è convessa.

::: lemma lem:hcob-frame (Il riferimento sul disco) {lean="none: Mathlib has no normal bundle of a submanifold"}
Sia $g$ un disco di Whitney con $r \geq 2$ e $s \geq 3$. Siano $M$, $N$ e $P$ orientati e siano opposti i numeri di intersezione in $p$ e $q$. Allora, rendendo $O$ più piccolo, $E$ ammette un riferimento liscio $(\mathbf{v}_1, \dots, \mathbf{v}_{r-1}, \mathbf{w}_1, \dots, \mathbf{w}_{s-1})$ tale che

- $\mathbf{v}_1, \dots, \mathbf{v}_{r-1}$ genera $\xi$ lungo $\gamma$, e
- $\mathbf{w}_1, \dots, \mathbf{w}_{s-1}$ genera $\zeta$ lungo $\gamma'$.
:::

::: proof
*Piano.* Definiamo i $\mathbf{v}_i$ sui due lati della lente. I segni stabiliscono se le due definizioni combaciano nell'angolo $q$. Poi prolunga i $\mathbf{v}_i$ alla lente, dove conta solo la dimensione. I $\mathbf{w}_j$ vengono per ultimi e non creano problemi.

*Lungo i lati.* Scegli un riferimento $\mathbf{v}$ di $\xi$ lungo $\gamma$ e un riferimento $\mathbf{w}$ di $\zeta$ lungo $\gamma'$, costanti nelle carte degli angoli. Lungo $\gamma'$ serve inoltre un complementare $\xi'$ di $\zeta$ in $E$ che sia uguale a $\xi$ vicino agli angoli. Esiste: le proiezioni di $E$ su $\zeta$ formano un insieme convesso in ogni punto, quindi le proiezioni vicino agli angoli si prolungano con una partizione dell'unità, e $\xi'$ è il nucleo. Prosegui il riferimento $\mathbf{v}$ da $p$ lungo $\gamma'$ come riferimento $\mathbf{v}'$ di $\xi'$. In $q$ si hanno ora due riferimenti di $\xi$: $\mathbf{v}$ da $\gamma$ e $\mathbf{v}'$ da $\gamma'$.

*I segni.* Siano $\dot{C}$ e $\dot{C}'$ le velocità degli archi da $p$ a $q$. Le basi $(\dot{C}, \mathbf{v})$ di $TM$ lungo $C$ e $(\dot{C}', \mathbf{w})$ di $TN$ lungo $C'$ hanno orientazioni costanti. Così con un segno costante $\varepsilon$
$$ I_p = \varepsilon \cdot \operatorname{or}( \dot{C}, \mathbf{v}, \dot{C}', \mathbf{w} )_p , \qquad I_q = \varepsilon \cdot \operatorname{or}( \dot{C}, \mathbf{v}, \dot{C}', \mathbf{w} )_q , $$ {#eq:hcob-corner-signs}
dove $\operatorname{or}$ è il segno di una base di $TP$. Portiamo $\dot{C}'$ in seconda posizione, il che dà lo stesso fattore in tutti e due gli angoli. L'orientazione del piano e quella di $P$ ne inducono una su $E$. Nel piano $(\dot{C}, \dot{C}')$ è una base positiva in $(-1, 0)$, con $\dot{C} = (1, -2)$ e $\dot{C}' = (1, 0)$. In $(1, 0)$ è negativa, con $\dot{C} = (1, 2)$ e $\dot{C}' = (1, 0)$. Quindi
$$ I_p = - I_q \quad \Longleftrightarrow \quad \operatorname{or}(\mathbf{v}, \mathbf{w})_p = \operatorname{or}(\mathbf{v}, \mathbf{w})_q . $$ {#eq:hcob-sign-frame}
Il riferimento $(\mathbf{v}', \mathbf{w})$ di $E$ è definito su tutto $\gamma'$, quindi ha la stessa orientazione a tutti e due gli estremi. In $p$ è $(\mathbf{v}, \mathbf{w})$. Perciò per segni opposti $\mathbf{v}$ e $\mathbf{v}'$ hanno la stessa orientazione in $\xi$ in $q$. Il gruppo delle matrici $(r-1) \times (r-1)$ con determinante positivo è connesso per archi (@lem:tubn-gl). Così possiamo modificare $\mathbf{v}'$ vicino a $q$ finché lì coincide con $\mathbf{v}$. Ora $\mathbf{v}$ è definito su $\partial L$. Si prolunga in modo liscio a un intorno di $\partial L$, poiché è costante nelle carte degli angoli.

*Il prolungamento di $\mathbf{v}$.* Per il @lem:hcob-bundle $E$ è banale sulla lente. In una banalizzazione, $\mathbf{v}$ è un laccio di $r - 1$ vettori linearmente indipendenti in $\mathbb{R}^m$, $m = r + s - 2$. Affermiamo che un laccio di $i$ vettori indipendenti in $\mathbb{R}^m$ si prolunga al disco $L$ se $m - i \geq 2$. Qui $m - (r - 1) = s - 1 \geq 2$. La dimostrazione procede per induzione su $i$. Il primo vettore è un laccio in $\mathbb{R}^m \setminus 0$. Poiché $m \geq 3$, questo spazio è semplicemente connesso (@prop:fgrp-sphere), quindi $\mathbf{v}_1$ si prolunga a $L$ senza uno zero. Il complemento ortogonale di $\mathbf{v}_1$ è un fibrato banale di rango $m - 1$ su $L$. Su $\partial L$ le proiezioni di $\mathbf{v}_2, \dots, \mathbf{v}_i$ su di esso sono indipendenti e, per induzione, si prolungano con $m - 1 - (i - 1) \geq 2$. Su $\partial L$ la differenza tra $\mathbf{v}_j$ e la sua proiezione è una funzione per $\mathbf{v}_1$, e prolunghiamo questa funzione a $L$ in un modo qualsiasi. Tutto questo prolunga $\mathbf{v}_1, \dots, \mathbf{v}_i$. Lo facciamo per un disco leggermente più piccolo, in modo che vicino a $\partial L$ il prolungamento sia la funzione liscia $\mathbf{v}$ che abbiamo. Poi un'approssimazione che non cambia niente vicino a $\partial L$ la rende liscia ovunque (@thm:trnv-whitney-approximation).

*I vettori $\mathbf{w}$.* Lungo $\gamma'$ lo spazio $\zeta$ è un complementare dell'immagine di $\mathbf{v}$. Come prima, le proiezioni sull'immagine di $\mathbf{v}$ formano un insieme convesso in ogni punto. Esiste quindi un complementare $\zeta^+$ di questa immagine su tutto $L$ e, su un intorno $O$ più piccolo, coincide con $\zeta$ lungo $\gamma'$. Si tratta di un fibrato banale e ne scegliamo un riferimento.
:::

Se i segni sono uguali, i due riferimenti in $q$ hanno orientazioni opposte, e nessuna scelta del disco può rimediare. Deve essere così, poiché la somma dei segni non cambia sotto un'isotopia.

## L'isotopia

::: theorem thm:hcob-whitney-trick (Trucco di Whitney) {lean="none: Mathlib has no isotopies between smooth embeddings"}
Sia $P$ una varietà orientata senza bordo e siano $M$ e $N$ sottovarietà orientate trasversali, di dimensioni rispettivamente $r \geq 2$ e $s \geq 3$, chiuse come sottoinsiemi, con $r + s = \dim P$. Siano $p$ e $q$ punti di $M \cap N$ con numeri d'intersezione opposti. Sia $C \subset M$ e sia $C' \subset N$ un arco incorporato da $p$ a $q$ che non contiene altri punti di $M \cap N$. Supponi che

1. $r \geq 3$ e il laccio $C \cup C'$ è contraibile in $P$, oppure
2. $P \setminus N$ è semplicemente connesso.

Allora esiste un'isotopia ambiente $\Phi$ di $P$ con supporto compatto tale che $\Phi_1(M)$ è trasversale a $N$ e
$$ \Phi_1(M) \cap N = (M \cap N) \setminus \{ p, q \} . $$ {#eq:hcob-whitney}
L'isotopia è costante vicino agli altri punti di $M \cap N$.
:::

Spostare $M$ con questa isotopia è il **trucco di Whitney**.

::: proof
*Piano.* Adattiamo le coordinate al disco in cui tutti e due i fogli sono piani. Lì l'isotopia è il moto di una curva nel piano, smorzato nelle altre direzioni.

*Coordinate attorno al disco.* Prendi un disco di Whitney $g \colon O \to P$ dal @lem:hcob-disc-exists e il riferimento del @lem:hcob-frame. Vogliamo un embedding liscio $\Phi^{\circ}$ di $O \times \{ |x| < \theta \} \times \{ |y| < \theta \}$ in $P$, con $x \in \mathbb{R}^{r-1}$ e $y \in \mathbb{R}^{s-1}$. Deve soddisfare $\Phi^\circ(o, 0, 0) = g(o)$ e
$$ (\Phi^\circ)^{-1}(M) = \{ (o, x, 0) : o \in \gamma \} , \qquad (\Phi^\circ)^{-1}(N) = \{ (o, 0, y) : o \in \gamma' \} . $$ {#eq:hcob-straight-sheets}
Sia $P \subseteq \mathbb{R}^K$ e siano $\rho$, $\rho_M$ e $\rho_N$ retrazioni lisce su $P$, $M$ e $N$ (@lem:trnv-retraction). Solleva il riferimento a vettori in $TP$ lungo $g$, con $\mathbf{v}_i \in TM$ lungo $\gamma$ e $\mathbf{w}_j \in TN$ lungo $\gamma'$. Per $o \in \gamma$ sia
$$ \mathbf{c}(o, x) = \rho_M\Bigl( g(o) + \sum x_i \mathbf{v}_i \Bigr) - \Bigl( g(o) + \sum x_i \mathbf{v}_i \Bigr) . $$ {#eq:hcob-correction}
Questa è $\mathbf{0}$ per $x = 0$ e la sua derivata lì è $0$, poiché i $\mathbf{v}_i$ sono tangenti a $M$. Prolunga $\mathbf{c}$ in modo liscio a tutto $o \in O$, costante su segmenti brevi attraverso $\gamma$, con una funzione di taglio. Allo stesso modo $\rho_N$ dà una correzione $\mathbf{c}'(o, y)$, partendo da $o \in \gamma'$. poni
$$ \Phi^\circ(o, x, y) = \rho\Bigl( g(o) + \sum x_i \mathbf{v}_i(o) + \sum y_j \mathbf{w}_j(o) + \mathbf{c}(o, x) + \mathbf{c}'(o, y) \Bigr) . $$ {#eq:hcob-tube-map}
Per $o \in \gamma$ e $y = 0$ il punto tra parentesi sta in $M$, poiché $\mathbf{c}'(o, 0) = \mathbf{0}$. Per $o \in \gamma'$ e $x = 0$ esso sta in $N$. In $(o, 0, 0)$ la derivata di $\Phi^\circ$ è un isomorfismo. Quindi dopo aver ridotto $O$ e per $\theta$ piccolo l'applicazione è un embedding. L'insieme $(\Phi^\circ)^{-1}(M)$ ha dimensione $r$ e contiene l'insieme $\{ (o, x, 0) : o \in \gamma \}$ della stessa dimensione. Quindi vicino a $\gamma$ i due sono uguali. Lontano da $\gamma$ il disco ha una distanza da $M$. Quindi la prima equazione dell'@eq:hcob-straight-sheets vale per un $\theta$ piccolo e un $O$ più piccolo, e la seconda segue nello stesso modo.

*Il moto nel piano.* Sia $\kappa$ una funzione liscia a supporto compatto in $O$, con $\kappa \geq 0$ e $\kappa > 0$ su $L$. Sia $G_t$ il flusso del campo $\kappa \, \partial/\partial b$, vedi la @fig:hcob-model. Sposta ogni punto di $\gamma$ verso l'alto o non lo sposta affatto. Un punto con $|a| \leq 1$ parte da $L$. Poiché $\kappa$ ha un minimo positivo su $L$, il punto attraversa la retta $b = 0$ prima di un tempo $T$ che è lo stesso per tutti questi punti. Un punto di $\gamma$ con $|a| > 1$ ha $b > 0$ fin dall'inizio. Quindi $G_T(\gamma) \cap \gamma' = \emptyset$.

*Il moto in $P$.* Sia $\chi \colon [0, \infty) \to [0, 1]$ liscia con $\chi(0) = 1$ e $\chi(a) = 0$ per $a \geq \theta^2/2$. Definisci
$$ \Phi_t\bigl( \Phi^\circ(o, x, y) \bigr) = \Phi^\circ\bigl( G_{t T \chi(|x|^2 + |y|^2)}(o) , x, y \bigr) , $$ {#eq:hcob-whitney-isotopy}
e sia $\Phi_t$ l'identità fuori dall'immagine di $\Phi^\circ$. Si tratta di un'isotopia ambiente con supporto compatto. Fuori dall'immagine né $M$ né $N$ cambiano. All'interno, i punti di $\Phi_1(M)$ sono i punti $\Phi^\circ(G_{T\chi(|x|^2)}(o), x, 0)$ con $o \in \gamma$. Un punto di questo tipo sta in $N$ solo se $x = 0$ e $G_T(o) \in \gamma'$, e questo non avviene. Prima del moto l'immagine di $\Phi^\circ$ contiene da $M \cap N$ i punti con $x = 0$, $y = 0$ e $o \in \gamma \cap \gamma'$, cioè $p$ e $q$. Quindi vale l'@eq:hcob-whitney. L'immagine è un intorno piccolo di $D$, quindi gli altri punti di $M \cap N$ hanno intorni che non si muovono.
:::

::: figure fig:hcob-model {fig=g9-hcob-model width=1.0}
Il modello nel piano dei dischi. (a) Le curve $\gamma$ e $\gamma'$ con la lente $L$ fra loro, e il campo $\kappa \, \partial/\partial b$, che è $0$ fuori dalla curva tratteggiata. (b) Il flusso ha portato $\gamma$ sulla retta $\gamma'$. In un piano parallelo con $x \neq 0$ la curva di $M$ può ancora incontrare la retta $b = 0$. Ma lì $N$ non ha punti.
:::

## Contare i punti

::: corollary cor:hcob-whitney-count (Meno punti possibile) {lean="none: Mathlib has no intersection numbers of submanifolds"}
Nella situazione del @thm:hcob-whitney-trick, siano $M$ e $N$ compatti e connessi. Supponi che $P$ sia semplicemente connesso e $r \geq 3$, oppure che $P \setminus N$ sia semplicemente connesso. Allora un'isotopia ambiente di $P$ con supporto compatto trasporta $M$ in una sottovarietà trasversale a $N$ che la incontra in esattamente $|I(M, N)|$ punti.
:::

::: proof
Se ci sono più punti di $|I(M, N)|$, allora due di essi hanno segni opposti. Poiché $r, s \geq 2$, le varietà $M$ e $N$ restano connesse quando si eliminano gli altri punti dell'insieme finito $M \cap N$. Quindi esistono archi $C$ e $C'$ come nel teorema, che scegli lisci e incorporati. Il teorema elimina i due punti. Le condizioni non cambiano, poiché $N$ resta dov'è. Dopo un numero finito di passi tutti i punti hanno lo stesso segno.
:::

::: example ex:hcob-s2-s3 (Tre punti in un prodotto di sfere)
Sia $P = S^2 \times S^3$, una varietà di dimensione $5$. Scrivi un punto di $S^2$ con la longitudine $\vartheta$ e l'angolo $\tau \in [0, \pi]$ dal polo nord. Per $a \geq 0$ sia
$$ f_a(\vartheta, \tau) = (\vartheta, m_a(\tau)) , \qquad m_a(\tau) = \tau + a \sin 2\tau , $$ {#eq:hcob-latitude}
un'applicazione liscia $S^2 \to S^2$ per $a \leq 1$. Sia $x_0$ il punto con $\vartheta = 0$ e $\tau = \frac{\pi}{2}$, e sia $N = \{ x_0 \} \times S^3$. La sfera
$$ M_a = \{ (f_a(x), x) : x \in S^2 \} \subset S^2 \times S^3 , $$
dove $S^2$ è l'equatore di $S^3$ nel secondo fattore, è incorporata per ogni $a$, poiché la seconda coordinata è iniettiva.

*I punti.* Un punto di $M_a \cap N$ sta in $\vartheta = 0$ e soddisfa $m_a(\tau) = \frac{\pi}{2}$. Per $a = 1$ questa equazione ha come soluzioni $\tau = \frac{\pi}{2}$ e $\tau = \frac{\pi}{2} \pm u$ con $\sin 2u = u$, $u \approx 0.948$. La derivata $m_1'(\tau) = 1 + 2\cos 2\tau$ vale $-1$ nel punto intermedio ed è positiva negli altri due. Quindi i segni sono $+$, $-$, $+$, per opportune orientazioni.

*Il disco.* Sia $C$ la parte di $M_1$ con $\vartheta = 0$ e $\frac{\pi}{2} \leq \tau \leq \frac{\pi}{2} + u$. Unisce il punto con segno $-$ a quello con segno $+$. Sia $C' \subset N$ l'arco con le stesse seconde coordinate. I punti $((0, b), (0, \tau))$ con $m_1(\tau) \leq b \leq \frac{\pi}{2}$ formano un disco $D$ fra $C$ e $C'$. La seconda coordinata mostra che $D$ incontra $M_1$ solo in $C$, e la prima che incontra $N$ solo in $C'$. Quindi $D$ è un disco di Whitney. Il complementare di $N$ è diffeomorfo a $\mathbb{R}^2 \times S^3$ ed è semplicemente connesso. Questa è la condizione 2 del @thm:hcob-whitney-trick con $r = 2$ e $s = 3$.

*L'isotopia.* Qui vediamo subito un'isotopia: fai variare $a$ da $1$ a $0$. Per $a < \frac12$ la funzione $m_a$ è crescente e $M_a$ incontra $N$ in un punto. Per $a = \frac12$ i tre punti coincidono.
:::

## Dove il trucco si ferma

In dimensione $r + s = 4$ con $r = s = 2$ tre passaggi non funzionano. Un disco in una varietà di dimensione $4$ ha in generale punti doppi e un piccolo movimento non li elimina. Il disco incontra anche le superfici $M$ e $N$ in altri punti. Il riferimento $\mathbf{v}$ è un laccio di vettori singoli in $\mathbb{R}^2$ e si prolunga al disco solo se ha numero di avvolgimento $0$. In dimensione $5$ o superiore c'è spazio per tutti e tre.

::: pitfall pit:hcob-isotopy-of-one (Quale foglio si muove?)
L'isotopia muove $M$ e lascia fissa $N$. Se ci sono altre sottovarietà che $M$ non deve attraversare, il teorema non dice niente su di loro. Nella sezione successiva la sfera di attaccamento di un manico si muove sopra la sfera di cintura, e può incontrare altre sfere di attaccamento. La soluzione è muoverle tutte con la stessa isotopia ambiente.
:::

::: check chk:hcob-whitney
1. In quale passaggio della dimostrazione del @lem:hcob-disc-exists si usa la dimensione $5$ e in quale la codimensione $3$ di $M$?
2. Sia $r = 2$ e $s = 3$. Quali sono i ranghi di $\xi$ e $\zeta$? Quanti vettori devono essere prolungati al disco?
3. Nella @fig:hcob-model (b) una curva di un piano parallelo incontra comunque la retta. Perché questa non è un'intersezione di $\Phi_1(M)$ con $N$?
4. Perché il teorema richiede segni opposti, anche se il disco esiste senza questa condizione?
:::
