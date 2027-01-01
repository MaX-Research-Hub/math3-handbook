---
title: Soluzioni
source: content/C5-data-analysis/07-k-means/solutions.md
source_hash: "df4bf53f"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:kmc-opening
1. $S(4, 2) = 7$. Le partizioni sono $\{a\}, \{b, c, d\}$; $\{b\}, \{a, c, d\}$; $\{c\}, \{a, b, d\}$; $\{d\}, \{a, b, c\}$; $\{a, b\}, \{c, d\}$; $\{a, c\}, \{b, d\}$; e $\{a, d\}, \{b, c\}$.
2. Sì. Entrambe mettono insieme i primi due punti, i due successivi insieme e l'ultimo punto in un cluster a sé. Solo i nomi dei cluster differiscono.
3. La corrispondenza migliore assegna il cluster grande agli Adelie e l'altro ai Gentoo. I 68 Chinstrap non hanno un cluster proprio, quindi 68 uccelli sono assegnati in modo errato.
:::

::: answer chk:kmc-problem
1. La media di $\{0, 1\}$ è $\frac12$, quindi $W = \frac14 + \frac14 = \frac12$, e $\{5\}$ aggiunge 0. Per l'@eq:kmc-pairs le coppie ordinate di $\{0, 1\}$ hanno distanze al quadrato 1 e 1, quindi $W = \frac{1}{2 \cdot 2} \cdot 2 = \frac12$.
2. Una traslazione di $v$ sposta ogni media di $v$, quindi ogni differenza $x_i - \bar x_C$ resta invariata. Un fattore $a$ moltiplica ogni media per $a$, quindi ogni differenza viene moltiplicata per $a$ e ogni norma al quadrato per $a^2$.
3. L'asse del segmento tra $m_1$ e $m_2$ è la retta $x = 1$. Quindi $V_1$ è il semipiano $x \le 1$ e $V_2$ il semipiano $x \ge 1$. Il punto $(1, 5)$ appartiene a entrambe le celle, e la partizione di Voronoi lo colloca in $C_1$, il cluster con l'indice minore.
:::

::: answer chk:kmc-lloyd
1. Il passo di assegnazione produce $\{0\}$ e $\{1, 4, 6\}$, poiché 4 e 6 sono più vicini a 1 che a 0. Il passo di aggiornamento sposta i centri in 0 e $\frac{11}{3}$. Quindi $W = 0 + \frac{64 + 1 + 49}{9} = \frac{114}{9}$.
2. Senza la regola, un punto alla stessa distanza da due centri potrebbe cambiare etichetta senza alcun guadagno. Le etichette cambierebbero mentre $W$ resta invariato, e un'etichettatura potrebbe ripresentarsi, quindi la dimostrazione che nessuna etichettatura si ripeta non funzionerebbe.
3. No. Il centro di un cluster vuoto non aggiunge nulla a $\varphi$ vicino a $M$, quindi può spostarsi leggermente in ogni direzione senza variazione di $\varphi$. Quindi $\varphi(M') = \varphi(M)$ per un certo $M' \ne M$ vicino a $M$.
:::

::: answer chk:kmc-plusplus
1. Le distanze al quadrato dal centro più vicino sono 1 per il punto 1, 16 per il punto 4 e 1 per il punto 9, con somma 18. Quindi le probabilità sono $\frac{1}{18}$, $\frac{16}{18}$ e $\frac{1}{18}$. I centri 0 e 10 hanno probabilità 0.
2. I semi forniscono la prima partizione dell'algoritmo di Lloyd, con costo $\varphi$ pari al costo dei semi. Per la parte 1 del @thm:kmc-lloyd-terminates il costo non aumenta mai dopo, quindi il costo finale è anch'esso, in media, al più $8 (\ln k + 2) W_k$.
3. La partizione $\{0, \dots, 0, 1, \dots, 1\}, \{L\}$ ha $W = 2m \cdot \frac14 = \frac{m}{2}$. Qualsiasi partizione che collochi il punto $L$ insieme ad altri punti costa più di $\frac{m}{2}$ per $L$ grande. Quindi $W_2 = \frac{m}{2}$. Due semi uniformi scelti tra i $2m + 1$ punti mancano entrambi $L$ con probabilità $\frac{2m}{2m + 1} \cdot \frac{2m - 1}{2m} = \frac{2m - 1}{2m + 1}$. Quindi entrambi i semi cadono in $[0, 1]$, e il punto $L$ da solo costa almeno $(L - 1)^2$. Quindi il rapporto con $W_2$ è almeno $2 (L - 1)^2 / m$, che cresce senza limite.
:::

::: answer chk:kmc-hierarchical
1. Il collegamento singolo unisce 0 e 1 all'altezza 1, poi $\{0, 1\}$ e 3 all'altezza 2, e poi il punto 7 all'altezza 4. Il collegamento completo unisce 0 e 1 all'altezza 1. Quindi $d(\{0, 1\}, 3) = 3$ e $d(3, 7) = 4$, quindi unisce $\{0, 1\}$ e 3 all'altezza 3, e poi il punto 7 all'altezza $\max(7, 6, 4) = 7$.
2. Per la @prop:kmc-ward la dissimilarità è $\frac{2 \cdot 3}{5} \cdot 25 = 30$.
3. L'ultima unione ha l'altezza massima, e per il @thm:kmc-single-mst è la lunghezza dell'arco più lungo dell'albero ricoprente minimo.
:::

::: answer chk:kmc-validity
1. $s = \frac{3 - 2}{3} = \frac13$.
2. Ogni cluster di una partizione interseca ogni cluster dell'altra in un punto, quindi $I = 0$. Entrambe le partizioni hanno due cluster di due punti, quindi $R = K = 2$. Con $\binom{4}{2} = 6$ il valore atteso è $E = \frac{4}{6} = \frac23$. Quindi $\operatorname{ARI} = \frac{0 - 2/3}{2 - 2/3} = -\frac12$.
3. $W_k$ dipende dal numero $n$ di punti, dall'intervallo dei dati e dalla dimensione, e nessuna formula semplice ne dà il valore per dati senza cluster. Un insieme di riferimento di punti uniformi con lo stesso $n$ e lo stesso parallelepipedo ha tutte queste proprietà, quindi il suo $\log W_k$ è il valore giusto con cui confrontare.
:::

::: answer chk:kmc-limits
1. Moltiplicare tutte le distanze per $\alpha > 0$ ne mantiene l'ordine. Il collegamento singolo considera solo l'ordine degli archi, quindi effettua le stesse unioni nello stesso ordine, e l'arresto a $k$ cluster produce la stessa partizione.
2. No. Per una partizione ottimale, la parte 2 della @prop:kmc-voronoi afferma che ogni cluster è contenuto nella cella di Voronoi della propria media, a meno di parità. Le celle sono convesse, quindi l'inviluppo convesso di un cluster è contenuto nella sua cella. Due celle si intersecano solo sull'asse tra i due centri, quindi due inviluppi possono solo toccarsi lì, e gli inviluppi non si sovrappongono. Lo stesso vale per ogni passo dell'algoritmo di Lloyd.
3. Con $n \ge 2$ esistono partizioni con $j$ cluster per ogni $j$ da 1 a $n$. Una funzione con un $k$ fisso produce solo partizioni in al più $k$ cluster, oppure esattamente $k$ cluster. Quindi omette la partizione in $n$ punti singoli quando $k < n$, e la partizione con un solo cluster quando $k > 1$.
:::

## Esercizi

::: solution exr:kmc-lloyd-hand
Il primo passo di assegnazione colloca $C$ con $A$, poiché $\lVert C - A \rVert = 2 < \sqrt 8$, e $D$, $E$ e $F$ con $B$. Il passo di aggiornamento produce i cluster $\{A, C\}$ e $\{B, D, E, F\}$ con le medie $(0, 1)$ e $(5.5, 1)$, e $W = 2 + 23 = 25$.

Il passo di assegnazione successivo sposta $B$, che ha distanza al quadrato 5 da $(0, 1)$ e 13.25 da $(5.5, 1)$. Il passo di aggiornamento produce $\{A, B, C\}$ e $\{D, E, F\}$ con le medie $(\frac23, \frac23)$ e $(\frac{20}{3}, \frac43)$, e $W = \frac{16}{3} + \frac{16}{3} = \frac{32}{3}$. Il terzo passo di assegnazione non cambia alcuna etichetta, quindi l'algoritmo si ferma dopo due passi di aggiornamento.
:::

::: solution exr:kmc-wcss-hand
Il cluster $\{1, 2, 3\}$ ha media 2 e $W = 2$. Il cluster $\{7, 8\}$ ha $W = \frac12$, e $\{12\}$ ha $W = 0$. Quindi la prima partizione ha $W = 2.5$. Il cluster $\{7, 8, 12\}$ ha media 9 e $W = 4 + 1 + 9 = 14$, quindi la seconda partizione ha $W = 16$. Per l'@eq:kmc-pairs le distanze al quadrato 1, 25 e 16 delle coppie in $\{7, 8, 12\}$ danno $W = \frac{2 \cdot 42}{2 \cdot 3} = 14$.
:::

::: solution exr:kmc-silhouette-hand
Per il punto 3, $a = \frac{2 + 1}{2} = 1.5$ e $b = \frac{4 + 5}{2} = 4.5$, quindi $s = \frac{3}{4.5} = \frac23$. Per il punto 7, $a = 1$ e $b = \frac{6 + 5 + 4}{3} = 5$, quindi $s = \frac45$.
:::

::: solution exr:kmc-mean-gradient
Ogni termine $\lVert y_i - c \rVert^2 = (y_i - c)^{\mathsf T} (y_i - c)$ ha gradiente $2 (c - y_i)$ rispetto a $c$. Quindi $\nabla f(c) = 2 \sum_i (c - y_i) = 2 m (c - \bar y)$, e l'hessiana è $2 m I$. L'hessiana è definita positiva, quindi $f$ è strettamente convessa, e il suo unico punto critico $c = \bar y$ è il suo unico punto di minimo. Poiché $f$ è un polinomio di grado 2, lo sviluppo di Taylor in $\bar y$ è esatto: $f(c) = f(\bar y) + 0 + \frac12 (c - \bar y)^{\mathsf T} (2 m I) (c - \bar y) = f(\bar y) + m \lVert c - \bar y \rVert^2$. Questa è l'@eq:kmc-mean.
:::

::: solution exr:kmc-move-point
1. Sia $A' = A \setminus \{x\}$ con media $\bar a'$. Allora $\bar a' - x = \frac{a \bar a - x}{a - 1} - x = \frac{a}{a - 1} (\bar a - x)$. Per la @prop:kmc-ward per $A'$ e $\{x\}$,
$$ W(A) - W(A') = \frac{a - 1}{a} \lVert \bar a' - x \rVert^2 = \frac{a}{a - 1} \lVert x - \bar a \rVert^2 . $$
Per la @prop:kmc-ward per $B$ e $\{x\}$, $W(B \cup \{x\}) - W(B) = \frac{b}{b + 1} \lVert x - \bar b \rVert^2$. La variazione di $W$ è il secondo valore meno il primo.
2. Lo spostamento lascia $A'$ non vuoto, quindi la nuova partizione ha lo stesso numero di cluster. In una partizione ottimale la variazione è almeno 0, quindi
$$ \lVert x - \bar b \rVert^2 \ge \frac{b}{b + 1} \lVert x - \bar b \rVert^2 \ge \frac{a}{a - 1} \lVert x - \bar a \rVert^2 > \lVert x - \bar a \rVert^2 $$
quando $x \ne \bar a$. Quindi il punto è strettamente più vicino alla propria media che a qualsiasi altra media.
:::

::: solution exr:kmc-ward-pairs
Per l'@eq:kmc-pairs, $2 (a + b) W(A \cup B)$ è la somma delle distanze al quadrato sulle coppie ordinate di $A \cup B$. Le coppie interne ad $A$ danno $2 a W(A)$, quelle interne a $B$ danno $2 b W(B)$, e le coppie tra i due danno due volte $P = \sum_{i \in A} \sum_{l \in B} \lVert x_i - x_l \rVert^2$. Per un $l \in B$ fissato, l'@eq:kmc-mean con $c = x_l$ dà $\sum_{i \in A} \lVert x_i - x_l \rVert^2 = W(A) + a \lVert \bar a - x_l \rVert^2$. Somma su $l$ e applica di nuovo l'@eq:kmc-mean ai punti di $B$ con $c = \bar a$:
$$ P = b W(A) + a \bigl( W(B) + b \lVert \bar b - \bar a \rVert^2 \bigr) . $$
Quindi $(a + b) W(A \cup B) = a W(A) + b W(B) + P = (a + b) \bigl( W(A) + W(B) \bigr) + a b \lVert \bar a - \bar b \rVert^2$. Dividi per $a + b$.
:::

::: solution exr:kmc-ari-self
Per $\mathcal{V} = \mathcal{U}$ la tabella è diagonale, quindi $I = R = K$. Allora il numeratore $R - E$ è uguale al denominatore $\frac12 (R + R) - E$, e $\operatorname{ARI} = 1$, anche quando il denominatore è 0 per la convenzione.

Per il viceversa, scrivi $N = \binom{n}{2}$. Poiché $R, K \le N$, si ha $\frac12 (R + K) \ge \sqrt{R K} \ge R K / N = E$. L'uguaglianza richiede $R = K$ e $R \in \{0, N\}$, quindi il denominatore è 0 solo quando entrambe le partizioni sono i punti singoli o entrambe sono un solo cluster. In questi casi $\mathcal{U} = \mathcal{V}$. Altrimenti $\operatorname{ARI} = 1$ implica $I = \frac12 (R + K)$. Con $I \le R$ e $I \le K$ questo dà $I = R = K$. Ora $\binom{x + y}{2} = \binom{x}{2} + \binom{y}{2} + x y$, quindi $\sum_b \binom{n_{ab}}{2} \le \binom{u_a}{2}$ con uguaglianza solo quando un $n_{ab}$ è $u_a$. Quindi $I = R$ significa che ogni $U_a$ è contenuto in un $V_b$, e $I = K$ significa che ogni $V_b$ è contenuto in un $U_a$. Quindi $\mathcal{U} = \mathcal{V}$.
:::

::: solution exr:kmc-lloyd-ties
1. Il costo $W(\mathcal{C}^t)$ dipende solo dalla partizione, e diminuisce strettamente mentre le etichette cambiano. Quindi nessuna partizione si ripete, e il numero di passi è al più il numero di partizioni in al più $k$ cluster non vuoti, $\sum_{j=1}^{k} S(n, j)$.
2. Il punto 0 è più vicino a 1, il punto 3 è il centro 3, e il punto 2 ha distanza 1 da entrambi i centri. Quindi mantiene la sua etichetta, e la partizione $\{0, 2\}, \{3\}$ ha di nuovo le medie 1 e 3. Ora $\varphi(1, 3) = 1 + 1 + 0 = 2$, e per $0 < \varepsilon < 1$
$$ \varphi(1, 3 - \varepsilon) = 1 + (1 - \varepsilon)^2 + \varepsilon^2 = 2 - 2 \varepsilon + 2 \varepsilon^2 < 2 . $$
Il punto 2 ha due centri più vicini, quindi l'ipotesi della parte 3 non è soddisfatta.
3. Da 1 e $3 - \varepsilon$ il punto 2 si unisce al secondo centro. Le medie diventano 0 e 2.5, e il passo di assegnazione successivo non cambia alcuna etichetta. L'algoritmo si ferma a $\{0\}, \{2, 3\}$ con $W = \frac12$, l'ottimo $W_2$.
:::

::: solution exr:kmc-first-centre-median
1. Per la disuguaglianza triangolare $\lVert x_i - x_a \rVert \le \lVert x_i - c^* \rVert + \lVert c^* - x_a \rVert$. Fai la media su $a \in A$ e somma su $i \in A$:
$$ \frac{1}{|A|} \sum_{a \in A} \sum_{i \in A} \lVert x_i - x_a \rVert \le \sum_{i \in A} \lVert x_i - c^* \rVert + \sum_{a \in A} \lVert c^* - x_a \rVert = 2 \sum_{i \in A} \lVert x_i - c^* \rVert . $$
2. Con $k = 1$ il inizializzazione sceglie un punto uniformemente. Per il @lem:kmc-first-centre per l'insieme di tutti i punti, $E \, \varphi(M) = 2 W(\{1, \dots, n\}) = 2 W_1$. Il primo passo di assegnazione colloca tutti i punti in un solo cluster, e il passo di aggiornamento sposta il centro nella media, con costo $W_1$.
:::

::: solution exr:kmc-single-spacing
Siano $e_1, \dots, e_{n-1}$ gli archi dell'albero ricoprente minimo $F_{n-1}$ in ordine crescente, come nella dimostrazione del @thm:kmc-single-mst. Sia $\Gamma$ l'insieme delle componenti di $F_{n-k} = \{e_1, \dots, e_{n-k}\}$, i $k$ cluster del collegamento singolo. La dimostrazione mostra che $e_{n-k+1}$ è l'arco più breve tra due componenti di $F_{n-k}$. Quindi la spaziatura di $\Gamma$ è la lunghezza di $e_{n-k+1}$, il $(k - 1)$-esimo arco più lungo di $F_{n-1}$.

Sia $\Gamma' \ne \Gamma$ un'altra partizione in $k$ cluster non vuoti. Se ogni cluster di $\Gamma$ fosse contenuto in un cluster di $\Gamma'$, allora $\Gamma$ sarebbe un raffinamento di $\Gamma'$, e con lo stesso numero di cluster $\Gamma = \Gamma'$. Quindi un certo cluster di $\Gamma$ interseca due cluster di $\Gamma'$. Questo cluster è un albero con archi di $F_{n-k}$, e uno dei suoi archi unisce due cluster di $\Gamma'$. L'arco è più corto di $e_{n-k+1}$, quindi la spaziatura di $\Gamma'$ è minore di quella di $\Gamma$. Kleinberg e Tardos usano questo argomento [@kleinberg2006].
:::

::: solution exr:kmc-lance-williams
1. Scrivi $s = d(A, C)$ e $t = d(B, C)$. Collegamento completo: le coppie tra $A \cup B$ e $C$ sono quelle tra $A$ e $C$ e quelle tra $B$ e $C$, quindi $d(A \cup B, C) = \max(s, t) = \frac12 s + \frac12 t + \frac12 \lvert s - t \rvert$. Collegamento medio: la somma sulle coppie tra $A \cup B$ e $C$ è $a c \, s + b c \, t$, e ci sono $(a + b) c$ coppie. Quindi $d(A \cup B, C) = \frac{a s + b t}{a + b}$.
2. Sia $m$ la media di $A \cup B$. La dimostrazione del @thm:kmc-lance-williams dà
$$ \lVert m - \bar c \rVert^2 = \frac{a}{a + b} \lVert \bar a - \bar c \rVert^2 + \frac{b}{a + b} \lVert \bar b - \bar c \rVert^2 - \frac{ab}{(a + b)^2} \lVert \bar a - \bar b \rVert^2 , $$
che è l'@eq:kmc-lance-williams con i coefficienti dati.
3. Tutte e tre le coppie hanno $d = 1$, quindi la prima unione è all'altezza 1, diciamo di $A$ e $B$. Per la parte 2 la dissimilarità tra $A \cup B$ e $C$ è $\frac12 + \frac12 - \frac14 = \frac34$, il quadrato dell'altezza del triangolo. Quindi la seconda unione è più bassa della prima, e le altezze non possono essere disegnate come un albero con altezze crescenti.
:::

::: solution exr:kmc-plusplus
Scrivi $W(U) = \sum_{A \subseteq U} W(A)$ sui cluster non coperti, $\varphi = \varphi_C(M) + \varphi_U(M)$, e $\varphi_A = \varphi_A(M)$. Poiché aggiungere centri non aumenta mai un costo, tutti i costi seguenti sono al più i loro valori per $M$.

Per $t = 0$ l'affermazione è $\varphi \le \varphi_C + 8 W(U) + \varphi_U$, che è vera. Per $t = u = 1$, il nuovo centro cade nel cluster non coperto con probabilità $\varphi_U / \varphi$, e allora il @lem:kmc-uncovered-cluster maggiora il costo atteso con $\varphi_C + 8 W(U)$. Altrimenti il costo è al più $\varphi$. Quindi il costo atteso è al più $\varphi_C + 8 W(U) + \frac{\varphi_C}{\varphi} \varphi \le 2 \bigl( \varphi_C + 8 W(U) \bigr)$, e $1 + H_1 = 2$.

Per il passo, supponi l'affermazione per $(t - 1, u)$ e $(t - 1, u - 1)$. Il primo nuovo centro cade in $C$ con probabilità $\varphi_C / \varphi$. Allora $u$ non cambia, e l'affermazione per $(t - 1, u)$ dà al più $\bigl( \varphi_C + 8 W(U) \bigr) (1 + H_{t-1}) + \frac{u - t + 1}{u} \varphi_U$. Il primo nuovo centro cade nel cluster non coperto $A$ con probabilità $\varphi_A / \varphi$. Allora $A$ viene coperto, il suo nuovo costo atteso è al più $8 W(A)$ per il @lem:kmc-uncovered-cluster, e i punti non coperti costano al più $\varphi_U - \varphi_A$. L'affermazione per $(t - 1, u - 1)$ dà al più $\bigl( \varphi_C + 8 W(U) \bigr) (1 + H_{t-1}) + \frac{u - t}{u - 1} (\varphi_U - \varphi_A)$. Per la disuguaglianza tra le medie di potenze, $\sum_A \varphi_A^2 \ge \varphi_U^2 / u$, quindi
$$ \sum_{A} \frac{\varphi_A}{\varphi} (\varphi_U - \varphi_A) \le \frac{\varphi_U^2}{\varphi} \cdot \frac{u - 1}{u} . $$
Somma i due casi. Con $\varphi_C + \varphi_U = \varphi$ il risultato è al più
$$ \bigl( \varphi_C + 8 W(U) \bigr) (1 + H_{t-1}) + \frac{u - t}{u} \varphi_U + \frac{\varphi_C \, \varphi_U}{u \, \varphi} . $$
L'ultimo termine è al più $\varphi_C / u \le \varphi_C / t$, e $H_{t-1} + \frac1t = H_t$. Questo dimostra l'affermazione.

Per il teorema, sia il primo centro nel cluster ottimale $A$. Per il @lem:kmc-first-centre il suo costo atteso è $2 W(A)$. Applica l'affermazione con $t = u = k - 1$ e $C = A$:
$$ E \, \varphi(M) \le \bigl( 2 W(A) + 8 W_k - 8 W(A) \bigr) (1 + H_{k-1}) \le 8 W_k (1 + H_{k-1}) . $$
Infine $H_{k-1} \le 1 + \ln k$ dà $8 (\ln k + 2) W_k$.
:::

::: solution exr:kmc-kleinberg
Sia $f$ invariante di scala e coerente. Supponi che $\Gamma_0 = f(d_0)$ sia un raffinamento proprio di $\Gamma_1 = f(d_1)$. Scegli $\varepsilon$ con $0 < \varepsilon \le \min d_0 / \max d_0$ e $L \ge \max d_1 / \min d_1$, sulle coppie $i \ne j$. Sia $d(i, j) = \varepsilon$ per $i$ e $j$ nello stesso cluster di $\Gamma_0$. Sia $d(i, j) = 1$ per $i$ e $j$ nello stesso cluster di $\Gamma_1$ ma in cluster diversi di $\Gamma_0$. Sia $d(i, j) = L$ per $i$ e $j$ in cluster diversi di $\Gamma_1$.

Per l'invarianza di scala $f(\beta d_0) = \Gamma_0$ con $\beta = 1 / \max d_0$, e tutti i valori di $\beta d_0$ cadono in $[\varepsilon, 1]$. All'interno dei cluster di $\Gamma_0$, $d = \varepsilon \le \beta d_0$, e tra essi $d \ge 1 \ge \beta d_0$. Quindi la coerenza dà $f(d) = \Gamma_0$.

Inoltre $f(\alpha d_1) = \Gamma_1$ con $\alpha = 1 / \min d_1$, e tutti i valori di $\alpha d_1$ cadono in $[1, L]$. All'interno dei cluster di $\Gamma_1$, $d \le 1 \le \alpha d_1$, e tra essi $d = L \ge \alpha d_1$. Quindi la coerenza dà $f(d) = \Gamma_1 \ne \Gamma_0$, una contraddizione.

Con $n \ge 2$ la partizione in punti singoli è un raffinamento proprio della partizione con un solo cluster. Una funzione ricca le avrebbe entrambe nella sua immagine, il che la prima parte esclude.
:::

::: solution exr:kmc-seeding-compute
Il programma trova $W^* = 130.36$ e $\Delta = 18.13$, quindi $\Delta^2 = 328.82 > 2 W^* = 260.72$. I semi uniformi danno rapporto medio 63.56 e peggiore 176.34, con 4 esecuzioni a $W^*$. I semi k-means++ danno rapporto medio 2.160 e peggiore 22.57, con 94 esecuzioni a $W^*$. Prima dell'algoritmo di Lloyd i semi hanno rapporto medio 243.65 per i semi uniformi e 4.286 per k-means++. Il test `TestKnownOptimum` verifica questi numeri.
:::

::: solution exr:kmc-iris-kmeans
La tabella ha le righe $(50, 0, 0)$, $(0, 48, 14)$ e $(0, 2, 36)$ rispetto a setosa, versicolor e virginica, quindi 16 fiori sono assegnati in modo errato. L'indice di Rand aggiustato è 0.7302 e $W = 78.85$, inferiore al taglio di Ward con $W = 79.30$. Il test `TestIris` verifica questi numeri.
:::

::: solution exr:kmc-raw-penguins
La tabella ha le righe $(112, 52, 1)$, $(39, 16, 52)$ e $(0, 0, 70)$ rispetto ad Adelie, Chinstrap e Gentoo, con dimensioni 165, 107 e 70. Quindi 144 uccelli sono assegnati in modo errato, e l'indice di Rand aggiustato è 0.3191. Le masse corporee medie sono 3518, 4449 e 5435 g. La massa corporea ha varianza $6.43 \cdot 10^5$, contro 198 o meno per le altre colonne, quindi contribuisce a quasi tutte le distanze al quadrato. I cluster sono tre fasce di massa corporea, e tagliano trasversalmente le specie. Il test `TestPenguinExercises` verifica questi numeri.
:::

::: solution exr:kmc-penguins-two
La tabella ha le righe $(151, 68, 0)$ e $(0, 0, 123)$ rispetto ad Adelie, Chinstrap e Gentoo. Gli Adelie e i Chinstrap condividono un cluster, quindi 68 uccelli sono assegnati in modo errato. L'indice di Rand aggiustato è 0.6551, $W = 564.05$ e il coefficiente di silhouette è 0.5315, il massimo per $k = 2, \dots, 8$. Il test `TestPenguinExercises` verifica i primi tre numeri.
:::

::: solution exr:kmc-lean-midpoint
```lean
import Mathlib.Tactic.Ring
import Mathlib.Basic.Real.Basic

theorem kmc_midpoint (a b c : ℝ) :
    (a - c) ^ 2 + (b - c) ^ 2 = (a - (a + b) / 2) ^ 2 + (b - (a + b) / 2) ^ 2 + 2 * ((a + b) / 2 - c) ^ 2 := by
  ring
```
Entrambi i membri sono polinomi in $a$, $b$ e $c$ a coefficienti razionali, e si sviluppano nella stessa forma normale. La tattica `ring` calcola queste forme normali nel campo $\mathbb{R}$, dove la divisione per 2 è la moltiplicazione per l'inverso di 2. Poiché $2 (m - c)^2 \ge 0$, con uguaglianza solo per $c = m$, l'identità mostra che $m$ dà la somma minima, il caso di due punti della @prop:kmc-mean.
:::
