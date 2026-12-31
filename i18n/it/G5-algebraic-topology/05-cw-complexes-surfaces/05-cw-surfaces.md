---
title: Superfici da poligoni
source: content/G5-algebraic-topology/05-cw-complexes-surfaces/05-cw-surfaces.md
source_hash: "8c41ff28"
translator: agent
reviewed_by: ""
---

Il toro, il piano proiettivo e la bottiglia di Klein sono poligoni con lati incollati. Il Capitolo 3 ha trovato i loro gruppi dalle loro parole. Questa sezione mostra che ogni parola dà una superficie chiusa con una struttura cellulare finita. Introduce la somma connessa, che diventa la concatenazione di parole, e dimostra due relazioni tra le superfici.

## Superfici chiuse

Una varietà topologica (@def:ury-manifold) è di Hausdorff e a base numerabile, e ogni punto ha un intorno omeomorfo a un insieme aperto di $\mathbb{R}^n$. Una **varietà chiusa** è una varietà topologica compatta. Una *superficie chiusa* è una varietà chiusa connessa di dimensione $2$. Le sfere $S^n$ e il toro sono varietà chiuse. Il piano $\mathbb{R}^2$ è una superficie, ma non è compatto. Il disco chiuso $D^2$ è compatto, ma non è una varietà. Un punto $x$ di $S^1$ non ha in $D^2$ un intorno omeomorfo a un insieme aperto di $\mathbb{R}^2$. Il motivo è che un intorno piccolo di $x$ in $D^2$ resta contraibile quando si toglie $x$, mentre un disco di $\mathbb{R}^2$ privato del suo centro ha gruppo $\mathbb{Z}$.

Lo spazio proiettivo reale $\mathbb{R}P^n$ è una varietà chiusa. È compatto e di Hausdorff per la @sec:cw-complexes. Una carta vicino a $[x]$ è l'immagine di una calotta aperta piccola attorno a $x$ in $S^n$, che l'applicazione quoziente manda omeomorficamente su un insieme aperto. Ogni calotta è omeomorfa a una palla aperta, e un numero finito di calotte copre $S^n$, quindi $\mathbb{R}P^n$ è a base numerabile.

## Parole dei poligoni

Un *poligono* con $k \ge 2$ lati è il disco chiuso $D^2$ con $k$ punti segnati sulla sua circonferenza di bordo. Sono i suoi vertici, e dividono la circonferenza in $k$ archi, i suoi lati. Per $k \ge 3$, la proiezione radiale lo rende un poligono convesso del piano, e per $k = 2$ è un disco con due lati. Una parola etichetta i lati nell'ordine di lettura, in senso antiorario a partire da un vertice segnato, come nella @sec:svk-surfaces.

::: definition def:cw-polygon-word (Parola di un poligono)
Una **parola di un poligono** è una parola $w = x_1^{\varepsilon_1} \cdots x_k^{\varepsilon_k}$ con $k \ge 2$ e $\varepsilon_i = \pm 1$, in cui ogni lettera compare esattamente due volte. Più in generale, una *famiglia di parole* è un elenco finito di queste parole, ognuna di lunghezza almeno $2$, in cui ogni lettera compare esattamente due volte in tutto. La *superficie* $X_w$ di $w$ è il poligono con $k$ lati etichettati da $w$, con i lati di ogni lettera incollati in modo che le loro frecce coincidano. Per una famiglia, prendi un poligono per ogni parola e incolla nello stesso modo.
:::

Incolliamo due lati con l'applicazione che è lineare nell'angolo. Una coppia di lati con la stessa lettera ha due tipi possibili. La coppia è *attorta* se la lettera compare due volte con lo stesso esponente, come $x \ldots x$, e *dritta* se compare come $x \ldots x^{-1}$. Una parola è *orientabile* se tutte le sue coppie sono dritte. Nel quadrato $a b a^{-1} b^{-1}$ del toro tutte e due le coppie sono dritte. Nel quadrato $a b a b^{-1}$ la coppia $a$ è attorta, e in $a b a b$ tutte e due le coppie sono attorte.

Due parole danno la stessa superficie in tre casi banali. Una rotazione ciclica di $w$ cambia solo il vertice segnato. La parola inversa $w^{-1}$ è lo stesso poligono letto in senso orario, quindi è il poligono capovolto. Un cambio di nomi delle lettere, o lo scambio tra $x$ e $x^{-1}$ per una lettera, cambia solo le etichette.

L'incollaggio suddivide i vertici dei poligoni in classi. Ogni lettera incolla i due inizi dei suoi lati e le due fini. Sia $V$ il numero delle classi, $E$ il numero delle lettere e $F$ il numero delle parole. Il numero $\chi(w) = V - E + F$ è la *caratteristica di Eulero* della famiglia. Il quadrato del toro $a b a^{-1} b^{-1}$ ha una classe di vertici, quindi $\chi = 1 - 2 + 1 = 0$. Il disco $a a$ di $\mathbb{R}P^2$ ha $\chi = 1 - 1 + 1 = 1$. Il quadrato $a b a b$ di $\mathbb{R}P^2$ ha due classi (@sec:svk-surfaces), quindi di nuovo $\chi = 2 - 2 + 1 = 1$.

::: proposition prop:cw-word-surface (La superficie di una parola) {lean="none: the statement uses the surface of a word, which this library has not defined yet"}
Sia $W$ una famiglia di parole. Allora $X_W$ è uno spazio compatto e di Hausdorff, ed è un complesso CW finito con $V$ celle di dimensione $0$, $E$ celle di dimensione $1$ e $F$ celle di dimensione $2$. Ogni punto di $X_W$ ha un intorno aperto omeomorfo a un disco aperto. Quindi $X_W$ è una varietà chiusa di dimensione $2$, e una superficie chiusa se $W$ ha una sola parola.
:::

::: proof
Costruisci un complesso CW $Y$. Le sue celle di dimensione $0$ sono le classi di vertici, e le sue celle di dimensione $1$ sono le lettere. La $1$-cella $x$ va dalla classe degli inizi dei lati $x$ alla classe delle loro fini. Attacca una $2$-cella per ogni parola, lungo il laccio che percorre i lati della parola in ordine. Le applicazioni caratteristiche delle $2$-celle, una per ogni poligono, formano un'applicazione dall'unione disgiunta dei poligoni su $Y$. È continua, e incolla esattamente i punti che l'incollaggio dei lati incolla. La unione disgiunta è compatta, e $Y$ è di Hausdorff per la @prop:cw-finite-hausdorff. Quindi $X_W \cong Y$, come nella dimostrazione del @lem:cw-recognize.

Ora troviamo le carte. Un punto interno a un poligono sta in una $2$-cella aperta, che è un disco aperto ed è aperta in $X_W$ per il @lem:cw-attach. Un punto interno a un lato sta esattamente in due lati dei poligoni. Due semidischi chiusi piccoli attorno a esso, uno in ogni poligono, si incollano lungo i loro diametri in un disco chiuso. L'unione dei due semidischi aperti e del diametro aperto è un disco aperto, e la sua controimmagine nei poligoni è aperta.

Per una classe di vertici, guarda gli angoli dei poligoni nella classe. Ogni angolo sta tra gli estremi di due lati, e ogni estremo di lato è incollato esattamente a un altro estremo di lato, in un angolo della stessa classe. Quindi gli angoli formano un grafo in cui ogni angolo ha due vicini, e la classe è connessa in questo grafo. Perciò gli angoli $c_1, \ldots, c_m$ formano un unico ciclo, e il lato che esce da $c_j$ da un lato è incollato al lato che arriva in $c_{j+1}$, con $c_{m+1} = c_1$. Prendi un piccolo settore $S_j$ del poligono in $c_j$, delimitato da due segmenti di lato di lunghezza $\varepsilon$ e da un arco. Manda $S_j$ sul settore di angolo $2 \pi / m$ compreso tra gli angoli $2 \pi (j-1)/m$ e $2 \pi j/m$ del disco piano di raggio $\varepsilon$, linearmente nell'angolo e nel raggio. Queste applicazioni coincidono sui segmenti incollati, quindi danno una biiezione continua dai settori incollati al disco chiuso. Questa biiezione è un omeomorfismo (@thm:tcpt-homeomorphism), e la parte interna dei settori incollati è un intorno aperto del vertice.

Lo spazio $X_W$ è compatto, quindi un numero finito di questi intorni lo copre. Ognuno è a base numerabile, quindi la loro unione finita è a base numerabile, e $X_W$ è una varietà. Se $W$ è una sola parola, $X_W$ è l'immagine di un disco, quindi è connesso.
:::

La dimostrazione mostra come gli angoli si incontrano in un vertice. Nel quadrato del toro, tutti e quattro gli angoli si incontrano nell'unico vertice, e riempiono l'angolo $2 \pi$ attorno al vertice, con quattro angoli retti. Nel disco $a a^{-1}$ ci sono due classi, ognuna con un solo angolo. In ognuna i due lati dell'angolo sono incollati, e l'angolo si chiude in un cono, che è un disco. Quindi $X_{a a^{-1}}$ è una superficie chiusa con $\chi = 2 - 1 + 1 = 2$. È la sfera: piega il disco lungo il diametro che unisce i suoi due vertici, e chiudilo come una borsa. L'@exr:cw-sphere-word chiede una formula.

Le superfici standard del Capitolo 3 hanno ora delle parole, che la @fig:cw-surface-list nella sezione successiva disegna.

1. La sfera $S^2$ è $X_{a a^{-1}}$, con $\chi = 2$.
2. Il toro $T^2$ è $X_{a b a^{-1} b^{-1}}$, con $\chi = 0$.
3. La superficie $M_g$ di genere $g \ge 1$ è $X_w$ per $w = a_1 b_1 a_1^{-1} b_1^{-1} \cdots a_g b_g a_g^{-1} b_g^{-1}$, con $V = 1$, $E = 2g$ e $\chi = 2 - 2g$. È orientabile.
4. La superficie $N_h$ per $h \ge 1$ è $X_w$ per $w = a_1 a_1 \cdots a_h a_h$, con $V = 1$, $E = h$ e $\chi = 2 - h$. Non è orientabile. La superficie $N_1$ è $\mathbb{R}P^2$.
5. La **bottiglia di Klein** $K$ è la superficie del quadrato $a b a b^{-1}$, con $V = 1$, $E = 2$ e $\chi = 0$. Non è orientabile.

## Taglio e incollaggio

La superficie di una parola non cambia quando tagli il suo poligono lungo una diagonale e incolli i pezzi lungo un'altra coppia di lati. Queste due operazioni sono gli strumenti della classificazione.

::: lemma lem:cw-cut-paste (Taglio e incollaggio) {lean="none: the statement uses the surface of a word, which this library has not defined yet"}
Sia $W$ una famiglia di parole, e siano $A$, $B$, $X$, $Y$ sottoparole.

1. Incollaggio: se $W$ contiene le due parole $u X$ e $u^{-1} Y$ per una lettera $u$, allora sostituirle con l'unica parola $X Y$ dà una famiglia $W'$ con $X_{W'} \cong X_W$.
2. Taglio: se $W$ contiene una parola $A B$ con $A$ e $B$ non vuote, allora sostituirla con le due parole $A c^{-1}$ e $c B$, per una nuova lettera $c$, dà una famiglia $W'$ con $X_{W'} \cong X_W$.
3. Puoi sostituire ogni parola di $W$ con una sua rotazione ciclica o con la sua inversa, e puoi rinominare o invertire le lettere.
:::

::: proof
La parte 3 è stata dimostrata sopra. Per la parte 1, leggi il poligono $u X$ con $u$ da un vertice $p$ a un vertice $q$, in modo che $X$ vada da $q$ di nuovo a $p$. Nel poligono $u^{-1} Y$, la freccia di $u$ va anch'essa da $p$ a $q$. Quindi quel lato è letto da $q$ a $p$, e $Y$ va da $p$ di nuovo a $q$. Incolla i due poligoni lungo i loro lati $u$. I due dischi si incontrano in un arco, quindi la loro unione è un disco, un poligono il cui bordo legge $X$ da $q$ a $p$ e poi $Y$ da $p$ a $q$. Sia $X_W$ sia $X_{W'}$ sono ora quozienti della stessa unione disgiunta di poligoni, con lo stesso incollaggio. Due applicazioni quoziente una dopo l'altra danno un'applicazione quoziente, quindi i due spazi sono omeomorfi.

La parte 2 è la parte 1 letta al contrario. Supponi che $A$ vada dal vertice $u$ al vertice $v$ del poligono. Taglialo lungo un arco $c$ interno al disco da $u$ a $v$. Il pezzo dal lato di $A$ ha bordo $A$ seguito da $c$ al contrario, che è $A c^{-1}$. L'altro pezzo ha bordo $c B$. Incollandoli lungo $c$ riottieni $A B$ per la parte 1, a meno di una rotazione ciclica.
:::

Nella parte 1 la lettera $u$ deve comparire una volta con ogni esponente. Se tutte e due le parole contengono $u$ con lo stesso esponente, prima sostituiscine una con la sua inversa, per la parte 3. Ogni passaggio mantiene $\chi$: l'incollaggio rimuove una lettera e una parola e mantiene le classi di vertici, e il taglio ne aggiunge una di ognuna.

Il primo uso del lemma avvicina una coppia attorta.

::: lemma lem:cw-twisted (Avvicinare una coppia attorta) {lean="none: the statement uses the surface of a word, which this library has not defined yet"}
Per una lettera $x$ e sottoparole $A$ e $B$, con una nuova lettera $y$,
$$ X_{x A x B} \cong X_{y y A B^{-1}} . $$
:::

::: proof
Leggi il poligono $x A x B$ con i vertici $p_0, p_1, p_2, p_3$ agli estremi delle sue quattro parti, in modo che il primo $x$ vada da $p_0$ a $p_1$ e il secondo da $p_2$ a $p_3$. Taglia lungo un arco $y$ da $p_1$ a $p_3$. Per la parte 2 del @lem:cw-cut-paste, dopo una rotazione ciclica, i pezzi sono $A x y^{-1}$ e $y B x$. Tutti e due contengono $x$ con esponente $+1$. Sostituisci il secondo con la sua inversa, $x^{-1} B^{-1} y^{-1}$. Ora incolla lungo $x$: le parole $x \, y^{-1} A$ e $x^{-1} \, B^{-1} y^{-1}$ danno $y^{-1} A B^{-1} y^{-1}$. Una rotazione ciclica dà $y^{-1} y^{-1} A B^{-1}$, e rinominare $y^{-1}$ in $y$ dà la tesi.
:::

La @fig:cw-normal-form mostra la mossa su un esagono. Per esempio, la bottiglia di Klein $a b a b^{-1}$ ha la coppia attorta $a$ con $A = b$ e $B = b^{-1}$. Il lemma dà $K \cong X_{y y b b}$, quindi $K \cong N_2$, come annunciato nel Capitolo 3.

::: figure fig:cw-normal-form {fig=g5-cw-normal-form width=0.95}
La mossa del @lem:cw-twisted sull'esagono $x a b x b a$, con $A = a b$ e $B = b a$. (a) Il taglio lungo l'arco $y$. (b) I due pezzi $a b x y^{-1}$ e $y b a x$, con il secondo pezzo capovolto, in modo che un poligono legga $x$ in avanti e l'altro lo legga all'indietro. (c) I pezzi incollati lungo $x$: l'esagono $y y a b a^{-1} b^{-1}$.
:::

## La somma connessa

::: definition def:cw-connected-sum (Somma connessa) {lean="none: Mathlib has no connected sum of surfaces"}
Siano $S_1$ e $S_2$ superfici chiuse. Scegli un disco chiuso $D_i \subseteq S_i$ che sta nel dominio di una carta e nella carta è un disco chiuso. La **somma connessa** $S_1 \# S_2$ è l'unione di $S_1 \setminus \operatorname{int} D_1$ e $S_2 \setminus \operatorname{int} D_2$, con le circonferenze di bordo di $D_1$ e $D_2$ incollate con un omeomorfismo.
:::

Enunciamo senza dimostrazione che, a meno di omeomorfismo, $S_1 \# S_2$ non dipende dalla scelta dei dischi o dell'omeomorfismo [@massey1991, Capitolo 1]. La dimostrazione richiede il fatto che due dischi in una superficie connessa possono essere portati l'uno sull'altro con un omeomorfismo. L'operazione è commutativa e associativa, e $S \# S^2 \cong S$. Infatti $S^2$ privato di un disco aperto è un disco chiuso $D$, e l'omeomorfismo di incollaggio $h \colon \partial D \to \partial D_1$ si estende all'omeomorfismo $t x \mapsto t h(x)$ di $D$ su $D_1$, in coordinate polari.

::: proposition prop:cw-sum-words (La somma connessa di due parole) {lean="none: the statement uses the surface of a word, which this library has not defined yet"}
Siano $w_1$ e $w_2$ parole di poligoni senza lettere in comune. Allora $X_{w_1} \# X_{w_2} \cong X_{w_1 w_2}$.
:::

::: proof
Sia $u$ il primo vertice del poligono $P_1$ di $w_1$. All'interno del piccolo settore all'angolo $u$, disegna un laccio $x$ che inizia e finisce in $u$, a forma di goccia. Il laccio delimita un disco chiuso $D_1$ che incontra il bordo di $P_1$ solo in $u$. In $X_{w_1}$ il disco $D_1$ sta nella carta della classe di vertici di $u$ della @prop:cw-word-surface, quindi si può usare nella @def:cw-connected-sum. Tagliare $D_1$ da $P_1$ lascia un poligono con un lato in più, il laccio $x$, letto in fondo. Quindi $X_{w_1} \setminus \operatorname{int} D_1$ è il poligono $w_1 x$ con tutti i lati incollati tranne $x$. Allo stesso modo $X_{w_2} \setminus \operatorname{int} D_2$ è il poligono $x^{-1} w_2$ con il lato $x^{-1}$ libero, dove la goccia è letta nel verso opposto. La somma connessa incolla i due lati liberi, che è l'incollaggio della parte 1 del @lem:cw-cut-paste, applicato a $w_1 x$ e $x^{-1} w_2$. Dà $w_1 w_2$.
:::

La @fig:cw-connected-sum applica la proposizione a due tori. L'ottagono ha la parola di $M_2$, quindi $T^2 \# T^2 \cong M_2$. Per induzione, $M_g$ è la somma connessa di $g$ tori, e $N_h$ è la somma connessa di $h$ copie di $\mathbb{R}P^2$. Il piano proiettivo privato di un disco si chiama *crosscap*, quindi $N_h$ è la sfera con $h$ crosscap.

::: figure fig:cw-connected-sum {fig=g5-cw-connected-sum width=0.95}
La somma connessa di due tori. (a) Due quadrati $a b a^{-1} b^{-1}$ e $c d c^{-1} d^{-1}$, ognuno con un laccio a goccia $x$ in un vertice. (b) Dopo aver ritagliato i dischi interni ai lacci e incollato i lacci, ottieni l'ottagono $a b a^{-1} b^{-1} c d c^{-1} d^{-1}$. (c) La superficie $M_2$ con due manici.
:::

## Due relazioni

::: proposition prop:cw-klein-rp2 (La bottiglia di Klein da due piani proiettivi) {lean="none: the statement uses the connected sum, which Mathlib does not have"}
La bottiglia di Klein è la somma connessa di due piani proiettivi: $K \cong \mathbb{R}P^2 \# \mathbb{R}P^2$.
:::

::: proof
Prima mostriamo che $\mathbb{R}P^2$ privato di un disco aperto è un nastro di Möbius, nel modello $[0, 1] \times [-1, 1]$ con $(0, s)$ incollato a $(1, -s)$ dell'@ex:htpy-mobius. Usa $\mathbb{R}P^2 = S^2 / \{ \pm 1 \}$. Le due calotte di $S^2$ dove $|z| > \frac12$ per la terza coordinata $z$ sono scambiate da $x \mapsto -x$, quindi danno un unico disco aperto in $\mathbb{R}P^2$. La sua chiusura, l'immagine di una calotta chiusa, è un disco chiuso in una carta. Il resto è l'immagine della striscia $|z| \le \frac12$. Nelle coordinate $(\theta, z)$, con $\theta$ l'angolo attorno all'asse $z$, l'applicazione $-1$ manda $(\theta, z)$ in $(\theta + \pi, -z)$. Quindi ogni orbita nella striscia ha un punto con $0 \le \theta \le \pi$, e solo i punti con $\theta = 0$ e $\theta = \pi$ sono incollati, con $(0, z) \sim (\pi, -z)$. L'applicazione $(\theta, z) \mapsto (\theta / \pi, 2 z)$ dalla semistriscia $0 \le \theta \le \pi$ al modello incolla le stesse coppie. Quindi l'immagine della striscia in $\mathbb{R}P^2$ e il nastro di Möbius sono omeomorfe a un quoziente della semistriscia compatta, per il @thm:tcpt-homeomorphism, come nella dimostrazione del @lem:cw-recognize.

Ora taglia il quadrato $a b a b^{-1}$ di $K$ lungo le linee verticali $x = \frac14$ e $x = \frac34$, come nella @fig:cw-klein-cut. I lati $b$ incollano $(0, y)$ a $(1, y)$, e i lati $a$ incollano $(x, 0)$ a $(1 - x, 1)$. La striscia centrale $\frac14 \le x \le \frac34$ ha solo l'incollaggio $(x, 0) \sim (1 - x, 1)$, che inverte l'intervallo $[\frac14, \frac34]$. Quindi è un nastro di Möbius. Le due strisce esterne sono incollate lungo $b$ in un'unica striscia, con coordinata $t = x$ per $x \le \frac14$ e $t = x - 1$ per $x \ge \frac34$. Allora $t$ percorre $[-\frac14, \frac14]$, e l'incollaggio lungo $a$ diventa $(t, 0) \sim (-t, 1)$. Quindi anche questa è un nastro di Möbius. Perciò $K$ è fatta di due nastri di Möbius incollati lungo le loro circonferenze di bordo con un omeomorfismo. Per la prima parte, questa è una somma connessa di due copie di $\mathbb{R}P^2$.
:::

::: figure fig:cw-klein-cut {fig=g5-cw-klein-cut width=0.9}
La bottiglia di Klein come due nastri di Möbius. (a) Il quadrato $a b a b^{-1}$ con le linee $x = \frac14$ e $x = \frac34$. (b) La striscia centrale, con le estremità incollate con un mezzo giro. (c) Le due strisce esterne, unite lungo $b$ in un'unica striscia le cui estremità sono incollate con un mezzo giro.
:::

La @fig:cw-klein-cut mostra il taglio. La proposizione segue anche dalle parole: $\mathbb{R}P^2 \# \mathbb{R}P^2 \cong X_{a a b b}$ per la @prop:cw-sum-words, e $X_{a a b b} \cong K$ per il @lem:cw-twisted. L'@exr:cw-klein-diagonal dà una terza dimostrazione, con un taglio diagonale.

::: proposition prop:cw-three-crosscaps (Un manico e un crosscap) {lean="none: the statement uses the connected sum, which Mathlib does not have"}
$T^2 \# \mathbb{R}P^2 \cong \mathbb{R}P^2 \# \mathbb{R}P^2 \# \mathbb{R}P^2$.
:::

::: proof
Per la @prop:cw-sum-words i due membri sono le superfici di $a b a^{-1} b^{-1} c c$ e di $x x y y z z$. Leggi il @lem:cw-twisted al contrario, con $y = c$, $A = a b$ e $B = b a$: l'esagono $c c a b a^{-1} b^{-1}$ diventa $c a b c b a$. In questa parola tutte e tre le coppie sono attorte. Applica il @lem:cw-twisted tre volte, ogni volta dopo una rotazione ciclica:
$$ a b c b a c \ \to \ z z \, b c b \, c^{-1} , \qquad b c^{-1} z z \, b c \ \to \ y y \, c^{-1} z z \, c^{-1} , \qquad c^{-1} z z \, c^{-1} y y \ \to \ x x \, z z \, y^{-1} y^{-1} . $$
Il primo passo usa la coppia $a$ con $A = b c b$ e $B = c$. Il secondo usa la coppia $b$ con $A = c^{-1} z z$ e $B = c$. Il terzo usa la coppia $c^{-1}$ con $A = z z$ e $B = y y$. Rinominare $y^{-1}$ in $y$ dà $x x z z y y$, che è $N_3$ dopo un'altra rinomina.
:::

La @fig:cw-crosscaps mostra i cinque esagoni. Quindi un manico insieme a un crosscap equivale a tre crosscap. Questa è la ragione per cui l'elenco delle superfici non ha tipi misti. Ogni passaggio mantiene $\chi$: tutti gli esagoni hanno una classe di vertici e tre lettere, quindi $\chi = 1 - 3 + 1 = -1$.

::: figure fig:cw-crosscaps {fig=g5-cw-crosscaps width=1}
Da un manico e un crosscap a tre crosscap. Ogni esagono dà la superficie della sua parola, e ogni freccia è una mossa del @lem:cw-twisted. (a) La parola $c c a b a^{-1} b^{-1}$ di $T^2 \# \mathbb{R}P^2$. (b) La parola $c a b c b a$. (c) $z z b c b c^{-1}$. (d) $y y c^{-1} z z c^{-1}$. (e) $x x z z y^{-1} y^{-1}$, tre crosscap.
:::

::: check chk:cw-surfaces
1. Trova $V$ e $\chi$ per le parole $a b c a^{-1} b^{-1} c^{-1}$ e $a b c a b c$. Quale delle due è orientabile?
2. Applica il @lem:cw-twisted a $a b a b$, con $x = a$. Quale parola ottieni, e perché è la superficie $\mathbb{R}P^2$?
3. Qual è la parola di $T^2 \# T^2 \# \mathbb{R}P^2$, e qual è la sua caratteristica di Eulero?
:::
