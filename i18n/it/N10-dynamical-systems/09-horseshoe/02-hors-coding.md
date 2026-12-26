---
title: La codifica del ferro di cavallo
source: content/N10-dynamical-systems/09-horseshoe/02-hors-coding.md
source_hash: "fa188063"
translator: agent
reviewed_by: ""
---

Ogni punto di $\Lambda$ visita le strisce $V_0$ e $V_1$ in un certo ordine, in avanti e indietro nel tempo. Questa sezione mostra che l'ordine delle visite, una successione a due lati di zeri e uni, dà un nome al punto, e che $f$ agisce sui nomi come lo shift.

## Itinerari

::: definition def:hors-itinerary (Il codice di un punto)
Il *codice* di un punto $p \in \Lambda$ è la successione $h(p) = (s_k)_{k \in \mathbb{Z}}$ in $\Sigma_2^{\mathbb{Z}}$ con $f^k(p) \in V_{s_k}$ per ogni $k \in \mathbb{Z}$.
:::

Il codice è ben definito, poiché $f$ è iniettiva su $\Lambda$, ogni punto di $\Lambda$ appartiene a $V_0 \cup V_1$, e $V_0$ e $V_1$ sono disgiunte. Le due metà del codice vengono dalle due coordinate. Per $t \in C$ poni $\tau(t) = 0$ quando $t \le \frac13$ e $\tau(t) = 1$ quando $t \ge \frac23$, e chiama $\tau(t)\,\tau(T(t))\,\tau(T^2(t)) \ldots$ *$T$-itinerario* di $t$.

::: lemma lem:hors-tent-itinerary (Itinerari dell'applicazione a tenda)
Per ogni parola $w_0 \ldots w_{n-1}$ di zeri e uni, i punti $t \in C$ il cui $T$-itinerario inizia con $w_0 \ldots w_{n-1}$ formano $C \cap I$, dove $I$ è uno dei $2^n$ intervalli di $C_n$. Parole diverse danno intervalli diversi. L'applicazione che manda $t \in C$ nel suo $T$-itinerario è un omeomorfismo da $C$ su $\Sigma_2$.
:::

::: proof
Per induzione su $n$, con il caso $n = 0$ banale. I punti di $C$ con itinerario $w_0 w_1 \ldots w_n$ sono i punti $t$ nel terzo $J_{w_0}$ di $[0, 1]$, dove $J_0 = [0, \frac13]$ e $J_1 = [\frac23, 1]$, per cui $T(t)$ ha itinerario $w_1 \ldots w_n$. Per induzione $T(t) \in C \cap I'$ per un intervallo $I'$ di $C_n$. Il ramo di $T$ su $J_{w_0}$ è una biiezione affine su $[0, 1]$ che manda $C \cap J_{w_0}$ su $C$ e $C_{n+1} \cap J_{w_0}$ su $C_n$, per la formula di $K_{n+1}$ nella sezione precedente. La sua inversa manda $I'$ in un intervallo $I$ di $C_{n+1}$ di lunghezza $3^{-n-1}$. Due parole diverse differiscono in $w_0$, e questo dà terzi diversi, oppure più avanti, e questo dà intervalli $I'$ diversi e quindi intervalli $I$ diversi.

Quindi l'applicazione itinerario è iniettiva: due punti con lo stesso itinerario stanno nello stesso intervallo di ogni $C_n$, di lunghezza $3^{-n}$. È suriettiva, poiché per ogni successione gli insiemi chiusi $C \cap I$ relativi ai primi $n$ simboli sono non vuoti e annidati, e la loro intersezione non è vuota per compattezza. È continua, poiché i punti di $C$ con dati primi $n$ simboli formano $C \cap I$, che è aperto in $C$ perché gli intervalli di $C_n$ sono separati da lacune. Una biiezione continua da uno spazio compatto su uno spazio metrico è un omeomorfismo.
:::

L'itinerario non è la stringa di cifre ternarie. Il ramo su $[\frac23, 1]$ inverte l'ordine, quindi gli intervalli di $C_2$ portano, da sinistra a destra, le parole $00$, $01$, $11$ e $10$.

Per $p = (x, y) \in \Lambda$ la prima coordinata di $f^k(p)$ è $T^k(x)$ per $k \ge 0$, quindi $s_0 s_1 s_2 \ldots$ è il $T$-itinerario di $x$. Con il passato va allo stesso modo. Il punto $p$ appartiene a $f(V_{s_{-1}}) \cap S = H_{s_{-1}}$, e la seconda coordinata di $f^{-1}(p)$ è $T(y)$ per l'@eq:hors-inverse. Quindi $s_{-1} s_{-2} s_{-3} \ldots$ è il $T$-itinerario di $y$, letto da $s_{-1}$ all'indietro. La @fig:hors-nested mostra il risultato: fissare i simboli $s_{-n}, \ldots, s_{n-1}$ seleziona i punti di $\Lambda$ in un quadrato di lato $3^{-n}$.

::: figure fig:hors-nested {fig=n10-hors-nested panels=2 width=1.0}
I quadrati di $\Lambda$ secondo i loro codici. (a) I quattro quadrati $V_i \cap H_j$, con le etichette $s_{-1} s_0$, dove $s_{-1} = j$ e $s_0 = i$. (b) I sedici quadrati del livello successivo. Le colonne portano $s_0 s_1$, da sinistra a destra $00$, $01$, $11$ e $10$, e le righe portano $s_{-2} s_{-1}$, dal basso verso l'alto $00$, $10$, $11$ e $01$.
:::

## La coniugazione

::: theorem thm:hors-horseshoe-conjugacy (Il ferro di cavallo è lo shift a due lati)
Il codice $h \colon \Lambda \to \Sigma_2^{\mathbb{Z}}$ è un omeomorfismo, e $h \circ f = \sigma \circ h$ su $\Lambda$. Quindi $f$ su $\Lambda$ è coniugata allo shift a due lati su due simboli.
:::

::: proof
Il punto $f^k(f(p)) = f^{k+1}(p)$ appartiene a $V_{s_{k+1}}$, quindi il codice di $f(p)$ è $\sigma(h(p))$.

Sia $\iota \colon C \to \Sigma_2$ l'applicazione itinerario del @lem:hors-tent-itinerary, e per $s \in \Sigma_2^{\mathbb{Z}}$ poni $s^+ = (s_0, s_1, \ldots)$ e $s^- = (s_{-1}, s_{-2}, \ldots)$. La discussione precedente mostra che $h(x, y)^+ = \iota(x)$ e $h(x, y)^- = \iota(y)$. L'applicazione $s \mapsto (s^+, s^-)$ è un omeomorfismo da $\Sigma_2^{\mathbb{Z}}$ su $\Sigma_2 \times \Sigma_2$, poiché una successione è vicina a $s$ se e solo se coincide con $s$ su un blocco lungo di posizioni attorno a $0$. Quindi $h$ è la composizione dell'omeomorfismo $\iota \times \iota$ da $\Lambda = C \times C$ su $\Sigma_2 \times \Sigma_2$ e dell'inversa di $s \mapsto (s^+, s^-)$, quindi è un omeomorfismo.
:::

Quindi tutto quello che la @prop:symb-two-sided dice sullo shift vale per il ferro di cavallo.

::: proposition prop:hors-periodic (Punti periodici del ferro di cavallo)
Per ogni $n \ge 1$ il ferro di cavallo ha esattamente $2^n$ punti con $f^n(p) = p$, e tutti appartengono a $\Lambda$. I punti periodici sono densi in $\Lambda$, e $\Lambda$ contiene un'orbita densa.
:::

::: proof
L'applicazione $f$ è definita su $S$, quindi un punto con $f^n(p) = p$ ha tutta la sua orbita in $S$ e appartiene a $\Lambda$. Il resto è la @prop:symb-two-sided, trasportata con la coniugazione $h$.
:::

Il codice basta per trovare un punto periodico. Se il codice ripete il blocco $s_0 \ldots s_{n-1}$, allora $x$ è il punto fisso dell'applicazione affine $T_{s_{n-1}} \circ \cdots \circ T_{s_0}$, dove $T_0(t) = 3t$ e $T_1(t) = 3 - 3t$ sono i due rami. Il passato ripete il blocco invertito, quindi $y$ è il punto fisso di $T_{s_0} \circ \cdots \circ T_{s_{n-1}}$.

::: example ex:hors-period-three (Un punto di periodo tre)
Prendi il blocco $001$. Allora $x$ risolve $T_1(T_0(T_0(x))) = 3 - 27x = x$, quindi $x = \frac{3}{28}$. Il blocco invertito è $100$, e $y$ risolve $T_0(T_0(T_1(y))) = 27 - 27y = y$, quindi $y = \frac{27}{28}$. L'orbita è
$$ \big( \tfrac{3}{28}, \tfrac{27}{28} \big) \mapsto \big( \tfrac{9}{28}, \tfrac{9}{28} \big) \mapsto \big( \tfrac{27}{28}, \tfrac{3}{28} \big) \mapsto \big( \tfrac{3}{28}, \tfrac{27}{28} \big) , $$
e i tre punti appartengono a $V_0$, $V_0$ e $V_1$, come dice il codice. Il blocco $011$ dà $(\frac{3}{13}, \frac{9}{13})$ nello stesso modo. Queste due orbite e i due punti fissi formano i $2^3 = 8$ punti con $f^3(p) = p$.
:::

La funzione `Point` del pacchetto Go trova il punto con un dato codice periodico iterando le inverse dei rami, che contraggono del fattore $3$. Restituisce $(0.10714, 0.96429)$ per $001$ e $(0.23077, 0.69231)$ per $011$.

::: check chk:hors-coding
1. Trova il codice del punto fisso $(\frac34, \frac34)$ e del punto $(\frac{3}{10}, \frac{9}{10})$.
2. Quale quadrato della @fig:hors-nested (b) contiene $(\frac{3}{28}, \frac{27}{28})$? Dai le sue etichette $s_0 s_1$ e $s_{-2} s_{-1}$.
3. Perché $\Lambda$ contiene infiniti punti non periodici?
:::
