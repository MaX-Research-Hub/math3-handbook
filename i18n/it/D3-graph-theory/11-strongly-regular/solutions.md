---
title: Soluzioni
source: content/D3-graph-theory/11-strongly-regular/solutions.md
source_hash: "ccee88a5"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:srg-definition
1. Sì. $K_{3,3}$ è 3-regolare, due vertici adiacenti stanno su lati diversi e non hanno nessun vicino comune, e due vertici non adiacenti stanno sullo stesso lato e hanno in comune tutti e 3 i vertici dell'altro lato. I parametri sono $(6, 3, 0, 3)$.
2. La @prop:srg-complement dà $(5, 2, 0, 1)$. Il complemento è il pentagramma $x \sim x \pm 2$, che è di nuovo un 5-ciclo.
3. $4 \cdot 2 = (n - 5) \cdot 2$, quindi $n = 9$. Il grafo delle torri della scacchiera $3 \times 3$ ha questi parametri.
:::

::: answer chk:srg-eigenvalues
1. L'@eq:srg-quadratic è $x^2 - 4 = 0$, quindi $r = 2$ e $s = -2$, con $\sqrt\Delta = 4$. Allora $f = \frac12(15 - 12/4) = 6$ e $g = 9$. Lo spettro è $6^1\, 2^6\, (-2)^9$.
2. Due vertici non adiacenti di $C_5$ hanno un vicino comune, quindi l'elemento di $A^2$ è 1. Al secondo membro l'elemento è $k \cdot 0 + a \cdot 0 + c \cdot 1 = 1$.
3. $\operatorname{tr} A^2 = 3^2 + 5 \cdot 1^2 + 4 \cdot (-2)^2 = 30$. Per l'@eq:gmx-traces questo vale $2m$, e il grafo di Petersen ha 15 archi.
:::

::: answer chk:srg-integrality
1. $10 \cdot 5 = 10 \cdot 5$. Qui $2k + (n - 1)(a - c) = 20 - 20 = 0$, quindi $f = g$, e i parametri sono quelli di un grafo di conferenza con $c = 5$.
2. $4 \cdot 2 = 8$, ma $(15 - 5) \cdot 1 = 10$. L'insieme non soddisfa il passo 2, la relazione.
:::

::: answer chk:srg-paley
1. I quadrati modulo 17 sono $1, 2, 4, 8, 9, 13, 15, 16$. $P(17)$ ha parametri $(17, 8, 3, 4)$.
2. I quadrati modulo 13 sono $1, 3, 4, 9, 10, 12$, quindi $t = 2$ è un non-quadrato. L'arco $\{0, 1\}$ viene mandato in $\{0, 2\}$, e $2 - 0 = 2$ non è un quadrato, quindi $\{0, 2\}$ non è un arco.
3. $m = 6! = 720 \equiv 5 \pmod{13}$, e $5^2 = 25 \equiv -1$.
:::

::: answer chk:srg-moore
1. $n = 57^2 + 1 = 3250$. Qui $\Delta = 225$ e $d = 15$, quindi $f - g = (57^2 - 114)/15 = 209$ e $f + g = 3249$. Quindi $f = 1729$ e $g = 1520$.
2. Per $k = 4$, $\Delta = 13$ non è un quadrato, e $k \ne 2$.
3. Il vertice 0 di $P_0$ è adiacente al vertice 0 di ogni $Q_i$, e il vertice 0 di $P_1$ al vertice $i$ di $Q_i$. Non hanno altri vicini in comune, quindi il vicino comune è il vertice 0 di $Q_0$.
:::

::: answer chk:srg-friendship
1. Sia $w$ il centro e siano le pale $w x_1 y_1$ e $w x_2 y_2$. Le coppie $\{x_1, y_1\}$ e $\{x_2, y_2\}$ hanno $w$. Le quattro coppie $\{x_1, x_2\}$, $\{x_1, y_2\}$, $\{y_1, x_2\}$ e $\{y_1, y_2\}$ hanno $w$. Le quattro coppie che contengono $w$ hanno il terzo vertice della pala. Questo dà 10 coppie.
2. Per il @thm:srg-friendship il grafo è un mulino a vento con $2m + 1 = 9$ vertici, quindi $m = 4$, e ha $3m = 12$ archi.
3. $C_4$ è un 4-ciclo, quindi la parte 1 della @prop:srg-friendship-regular non vale. I suoi vertici opposti hanno due vicini comuni, e i suoi vertici adiacenti non ne hanno nessuno.
:::

## Esercizi

::: solution exr:srg-check-parameters
$C_6$ non è fortemente regolare: i vertici a distanza 2 hanno un vicino comune, e i vertici opposti non ne hanno nessuno. $Q_3$ nemmeno: i vertici a distanza 2 hanno due vicini comuni, e i vertici opposti non ne hanno nessuno. $K_{4,4}$ ha parametri $(8, 4, 0, 4)$. Il grafo delle linee di $K_{3,3}$ è il grafo delle torri della scacchiera $3 \times 3$ (@exr:srg-rook-line-graph), con parametri $(9, 4, 1, 2)$.
:::

::: solution exr:srg-degree-two
Un grafo connesso 2-regolare è un ciclo $C_n$. $C_3$ è completo. $C_4$ ha parametri $(4, 2, 0, 2)$, e $C_5$ ha $(5, 2, 0, 1)$. Per $n \ge 6$, i vertici a distanza 2 hanno un vicino comune, e i vertici a distanza 3 non ne hanno nessuno. Quindi la risposta è $C_4$ e $C_5$.
:::

::: solution exr:srg-squares-29
I quadrati sono $1, 4, 5, 6, 7, 9, 13, 16, 20, 22, 23, 24, 25, 28$. Per il @thm:srg-paley, $P(29)$ ha parametri $(29, 14, 6, 7)$. L'@eq:srg-quadratic è $x^2 + x - 7 = 0$, quindi gli autovalori sono $14$ una volta e $\frac12(-1 \pm \sqrt{29})$, ciascuno con molteplicità 14. `Parameters(Paley(29))` restituisce questi parametri.
:::

::: solution exr:srg-rook-line-graph
Siano le righe un lato di $K_{m,m}$ e le colonne l'altro lato. La casella $(i, j)$ corrisponde all'arco dalla riga $i$ alla colonna $j$. Due caselle stanno sulla stessa riga o sulla stessa colonna esattamente quando i loro archi condividono un estremo. Quindi l'applicazione è un isomorfismo con il grafo delle linee. Per definizione $T(m)$ è il grafo delle linee di $K_m$.
:::

::: solution exr:srg-clebsch
1. Scrivi $u \oplus v$ per la parola con un 1 dove $u$ e $v$ differiscono, e sia $S$ l'insieme delle cinque parole di peso 1 o 4. Allora $u \sim v$ esattamente quando $u \oplus v \in S$. Un vicino comune di $u$ e $v$ è $u \oplus s = v \oplus s'$ con $s, s' \in S$, quindi $s \oplus s' = u \oplus v$. Le somme di due parole distinte di $S$ sono le 6 parole di peso 2, ciascuna da una coppia, e le 4 parole di peso 3, ciascuna da una coppia. Nessuna di queste appartiene a $S$, quindi $a = 0$. Una coppia non adiacente ha $u \oplus v$ di peso 2 o 3. Proviene da una coppia $\{s, s'\}$, che dà i due vicini comuni $u \oplus s$ e $u \oplus s'$. Quindi $c = 2$, e il grafo è 5-regolare.
2. I vicini di $0000$ sono le parole di $S$, senza archi tra loro poiché $a = 0$. Le altre 10 parole hanno peso 2 o 3. Indica la parola di peso 2 con gli uni nelle posizioni $i$ e $j$ con il sottoinsieme $\{i, j\}$, e la parola di peso 3 con lo zero in posizione $l$ con $\{l, 5\}$. Due parole di peso 2 sono adiacenti esattamente quando differiscono in tutte le posizioni, cioè quando i sottoinsiemi sono disgiunti. Una parola $\{i, j\}$ di peso 2 e una parola di peso 3 con lo zero in posizione $l$ differiscono in una posizione esattamente quando $l \notin \{i, j\}$, cioè quando $\{i, j\}$ e $\{l, 5\}$ sono disgiunti. Due parole di peso 3 differiscono in due posizioni, e $\{l, 5\}$ e $\{l', 5\}$ si intersecano. Questo è il grafo di Petersen della @def:graph-petersen.
3. Un programma conferma entrambi i fatti.
:::

::: solution exr:srg-families-spectra
1. Qui $a - c = m - 4$ e $k - c = 2m - 4$, e $x^2 - (m - 4)x - (2m - 4) = (x - (m - 2))(x + 2)$. Con $f + g = m^2 - 1$ e $2(m - 1) + f(m - 2) - 2g = 0$ ottieni $fm = 2m(m - 1)$. Quindi $f = 2(m - 1)$ e $g = (m - 1)^2$.
2. Qui $a - c = m - 6$ e $k - c = 2m - 8$, e l'equazione ha il primo membro $(x - (m - 4))(x + 2)$. Con $f + g = (m - 2)(m + 1)/2$ e $2(m - 2) + f(m - 4) - 2g = 0$ ottieni $f(m - 2) = (m - 2)(m - 1)$. Quindi $f = m - 1$ e $g = m(m - 3)/2$.
:::

::: solution exr:srg-disconnected
1. Se $c > 0$, due vertici non adiacenti hanno un vicino comune, quindi ogni distanza è al più 2. Poiché $G$ non è completo, il diametro è 2. Il caso $c = 0$ è nella parte 2.
2. Poiché $G$ ha archi, $k > 0$, e l'@eq:srg-relation dà $a = k - 1$. Sia $v$ un vertice e $w$ un suo vicino. Allora $w$ ha $v$ e altri $k - 1$ vicini in $N(v)$, quindi tutti i suoi vicini appartengono a $\{v\} \cup N(v)$. Quindi $\{v\} \cup N(v)$ è una componente connessa, ed è un $K_{k + 1}$. Poiché $G$ non è completo, ha almeno due componenti, quindi è disconnesso.
3. Il complemento è fortemente regolare con $c' = n - 2k + a$, quindi per la parte 1 è connesso se e solo se $n - 2k + a > 0$. Se $c = k$, allora l'@eq:srg-relation dà $k - a - 1 = n - k - 1$, quindi $c' = 0$. Se $c' = 0$, allora per la parte 2 il complemento è unione di grafi completi, quindi $G$ è un grafo multipartito completo con parti di uguale dimensione. Due vertici della stessa parte hanno in comune tutti i $k$ vicini, quindi $c = k$.
:::

::: solution exr:srg-minus-one
Supponi $x^2 \equiv -1$. Allora $x \not\equiv 0$, e il piccolo teorema di Fermat dà $x^{p - 1} \equiv 1$. Ma $(p - 1)/2$ è dispari, quindi $x^{p - 1} = (x^2)^{(p - 1)/2} \equiv (-1)^{(p - 1)/2} = -1$. Quindi $1 \equiv -1$, e $p$ divide 2, il che è falso.
:::

::: solution exr:srg-converse
Siano $k$, $\theta$ ed $\eta$ gli autovalori, e sia $\nu = (k - \theta)(k - \eta)/n$. La seconda parte dell'@exr:gmx-three-eigenvalues dà $A^2 = (\theta + \eta)A - \theta\eta I + \nu J$. Confronta gli elementi. Due vertici adiacenti hanno $\theta + \eta + \nu$ vicini comuni, e due vertici non adiacenti hanno $\nu$ vicini comuni. Un grafo completo ha due autovalori distinti, e un grafo senza archi ne ha uno. Quindi $G$ è fortemente regolare.
:::

::: solution exr:srg-paley-tournament
1. Per l'@exr:srg-minus-one e la @prop:srg-squares-mod-p, $-1$ è un non-quadrato, e per $x \ne y$ esattamente uno tra $y - x$ e $x - y = -(y - x)$ è un quadrato. Quindi tra due vertici qualsiasi c'è esattamente un arco. Il grado uscente di $x$ è il numero dei quadrati non nulli, $(p - 1)/2$.
2. Le traslazioni e le moltiplicazioni per quadrati conservano gli archi. Mandano ogni arco $x \to y$ nell'arco $0 \to 1$, quindi il numero $\nu$ di vertici che ricevono archi da entrambi gli estremi è lo stesso per ogni coppia. Conta le terne $(\{x, y\}, z)$ con archi $x \to z$ e $y \to z$. Ogni $z$ ha grado entrante $(p - 1)/2$, quindi $p \binom{(p - 1)/2}{2} = \nu \binom p2$. Questo dà $\nu = (p - 3)/4$.
:::

::: solution exr:srg-infinite-friendship
Dimostriamo per induzione che due vertici di $G_i$ hanno al più un vicino comune in $G_i$. Questo vale per $C_5$. Un nuovo vertice $z$ aggiunto per la coppia $\{x, y\}$ è vicino comune solo di $x$ e $y$, che non ne avevano nessuno. Un vertice $u$ di $G_i$ e $z$ hanno al più un vicino comune, poiché $u$ non è adiacente sia a $x$ sia a $y$. Due nuovi vertici hanno coppie diverse, quindi condividono al più un vicino. Ogni coppia di $G_i$ ha un vicino comune in $G_{i + 1}$. Una coppia di $G$ appartiene a qualche $G_i$, quindi ha esattamente un vicino comune in $G$. Il grafo è infinito: i cinque archi di $C_5$ danno cinque nuovi vertici, e due di essi, nati da disgiunti sugli archi, non hanno un vicino comune, quindi ogni passo aggiunge vertici. Un mulino a vento non ha un 5-ciclo, poiché un ciclo attraverso il centro resta in una pala. Quindi $G$ non è un mulino a vento.
:::

::: solution exr:srg-hs-girth
I test in `examples/D3/srg` costruiscono il grafo e verificano i parametri e il calibro. L'autovalore minimo è $-3$, quindi la stima del rapporto dà $\alpha \le 50 \cdot 3/(7 + 3) = 15$.
:::

::: solution exr:srg-hs-paper
Per diametro 3 e calibro 7, $A$ soddisfa un'equazione $F(A) = J$ con un polinomio $F$ di grado 3, nello stesso modo dell'@eq:srg-matrix. Gli autovalori diversi da $k$ sono le radici di un polinomio di terzo grado, e le molteplicità devono essere numeri interi. Hoffman e Singleton dimostrano che questo non è possibile per ogni $k \ge 3$, quindi $k = 2$ e il grafo è $C_7$. Il metodo è quello del @thm:srg-hoffman-singleton con un autovalore in più.
:::

::: solution exr:srg-bose-paper
Nella notazione degli schemi di associazione con due classi, usata da Bose, i parametri sono $(n, n_1, p^1_{11}, p^2_{11})$, che corrispondono ai nostri $(n, k, a, c)$. La relazione si scrive $n_1(n_1 - p^1_{11} - 1) = n_2 p^2_{11}$ con $n_2 = n - n_1 - 1$, la stessa dell'@eq:srg-relation. Una geometria parziale $(r, k, t)$ ha rette di $k$ punti, $r$ rette per ogni punto, e $t$ punti su ogni retta collineari con un dato punto esterno ad essa. I suoi punti, adiacenti quando appartengono a una retta comune, formano un grafo fortemente regolare di grado $r(k - 1)$, con $a = (k - 2) + (r - 1)(t - 1)$ e $c = rt$.
:::

::: solution exr:srg-huneke-paper
1. Modulo $p$, $A^2 \equiv J$. Inoltre $J^2 = nJ$ e $n = k(k - 1) + 1 \equiv 1$, quindi $J^j \equiv J$ per $j \ge 1$, e $AJ = kJ \equiv J$. Per $p = 2$, $A^2 \equiv J$ subito. Per $p$ dispari, $A^p = A(A^2)^{(p - 1)/2} \equiv AJ \equiv J$. Allora $\operatorname{tr} A^p \equiv \operatorname{tr} J = n \equiv 1$.
2. Per il @thm:walks, $\operatorname{tr} A^p$ è il numero delle passeggiate chiuse $v_0 v_1 \cdots v_{p - 1} v_0$. Ruotando il punto di partenza si ottengono $p$ passeggiate. Se due rotazioni fossero uguali, allora poiché $p$ è primo tutte le $p$ rotazioni sarebbero uguali, e tutti i $v_i$ sarebbero uguali. Non ci sono lacci, quindi questo è falso. Le passeggiate si raggruppano in classi di $p$ elementi, e $\operatorname{tr} A^p \equiv 0$.
3. Le parti 1 e 2 danno $0 \equiv 1 \pmod p$. Quindi nessun primo divide $k - 1$, e $k = 2$, in contraddizione con $k \ge 3$. Il resto della dimostrazione è come nel @thm:srg-friendship.
:::

::: solution exr:srg-ers-paper
Un cammino di lunghezza 2 da $u$ a $v$ passa per un vicino comune. Due vertici con due vicini comuni appartengono a un 4-ciclo, e due vertici opposti di un 4-ciclo hanno due vicini comuni. Quindi le due condizioni dicono esattamente che ogni coppia di vertici ha un vicino comune. I triangoli con un vertice comune formano un mulino a vento.
:::
