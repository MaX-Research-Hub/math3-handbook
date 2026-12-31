---
title: Complessi simpliciali e complessi Delta
source: content/G5-algebraic-topology/06-singular-homology/03-shom-simplicial.md
source_hash: "27c51e20"
translator: agent
reviewed_by: ""
---

Per calcolare l'omologia tagliamo uno spazio in simplessi: punti, segmenti, triangoli, tetraedri e loro analoghi in dimensioni superiori. I simplessi portano un ordine dei loro vertici, che determina i segni del bordo. Questa sezione costruisce il complesso di catene di una tale suddivisione e calcola l'omologia del toro, del piano proiettivo e della bottiglia di Klein.

## Simplessi

::: definition def:shom-standard-simplex (Simplesso standard)
Il **simplesso standard** di dimensione $n$ è l'insieme
$$ \Delta^n = \{ (t_0, \ldots, t_n) \in \mathbb{R}^{n+1} : t_i \ge 0 \text{ per ogni } i, \ t_0 + \cdots + t_n = 1 \} . $$
I suoi vertici sono i vettori unitari $e_0, \ldots, e_n$. Per $0 \le i \le n$ la faccia $\delta_i \colon \Delta^{n-1} \to \Delta^n$ inserisce uno $0$ nella posizione $i$:
$$ \delta_i (t_0, \ldots, t_{n-1}) = (t_0, \ldots, t_{i-1}, 0, t_i, \ldots, t_{n-1}) . $$
:::

Quindi $\Delta^0$ è un punto, $\Delta^1$ è un segmento, $\Delta^2$ è un triangolo e $\Delta^3$ è un tetraedro (@fig:shom-simplices). Il simplesso $\Delta^n$ è convesso e compatto. La faccia $\delta_i$ è l'applicazione affine che manda i vertici $e_0, \ldots, e_{n-1}$ di $\Delta^{n-1}$ nei vertici di $\Delta^n$ diversi da $e_i$, mantenendo il loro ordine. La sua immagine è la faccia opposta a $e_i$.

::: figure fig:shom-simplices {fig=g5-shom-simplices width=0.95}
I simplessi $\Delta^0$, $\Delta^1$, $\Delta^2$ e $\Delta^3$ con i loro vertici in ordine. Ogni lato ha una freccia dal vertice inferiore a quello superiore. La faccia di $\Delta^3$ opposta a $e_0$ è ombreggiata.
:::

Le facce soddisfano un'identità. Per $i < j$, la composizione $\delta_j \circ \delta_i \colon \Delta^{n-2} \to \Delta^n$ inserisce degli zeri nelle posizioni $i$ e $j$. La composizione $\delta_i \circ \delta_{j-1}$ inserisce prima uno zero nella posizione $j - 1$, e poi uno zero nella posizione $i \le j - 1$, il che sposta il primo zero nella posizione $j$. Quindi
$$ \delta_j \circ \delta_i = \delta_i \circ \delta_{j-1} \qquad \text{per } i < j . $$ {#eq:shom-face-identity}

Più in generale, siano $v_0, \ldots, v_n$ punti di $\mathbb{R}^m$. Scrivi $[v_0, \ldots, v_n] \colon \Delta^n \to \mathbb{R}^m$ per l'applicazione affine $(t_0, \ldots, t_n) \mapsto t_0 v_0 + \cdots + t_n v_n$. Allora $[v_0, \ldots, v_n] \circ \delta_i = [v_0, \ldots, \hat{v}_i, \ldots, v_n]$, dove il cappello indica che $v_i$ è omesso.

## Complessi simpliciali

::: definition def:shom-simplicial-complex (Complesso simpliciale)
Un **complesso simpliciale** $\mathcal{K}$ su un insieme $V$ è un insieme di sottoinsiemi finiti non vuoti di $V$, i simplessi. Ogni insieme di un punto $\{ v \}$ deve essere un simplesso, e ogni sottoinsieme non vuoto di un simplesso deve essere un simplesso. Un simplesso con $n + 1$ elementi ha dimensione $n$. Il complesso è ordinato se $V$ ha un ordine totale.
:::

Per un insieme finito $V = \{ 0, 1, \ldots, m \}$ lo spazio di $\mathcal{K}$ è l'unione $|\mathcal{K}| \subseteq \mathbb{R}^{m+1}$ degli involucri convessi degli insiemi $\{ e_v : v \in s \}$ per $s \in \mathcal{K}$. Per esempio, i sottoinsiemi non vuoti di $\{ 0, 1, 2, 3 \}$ con al più tre elementi formano un complesso simpliciale, e il suo spazio è il bordo del tetraedro $\Delta^3$, una sfera. I $14$ triangoli $\{ i, i+1, i+3 \}$ e $\{ i, i+2, i+3 \}$ modulo $7$ della @fig:cw-triangulation, con tutti i loro sottoinsiemi non vuoti, formano un complesso simpliciale il cui spazio è il toro. Un complesso simpliciale il cui spazio è omeomorfo a $X$ è una triangolazione di $X$.

Un complesso simpliciale è rigido. Due lati distinti hanno coppie di estremi distinte, quindi un complesso con $V$ vertici ha al più $V(V-1)/2$ lati. In una triangolazione del toro ogni lato sta in due triangoli, quindi $2E = 3F$. Con $V - E + F = 0$ (@prop:shom-euler) ottieni $E = 3V$, e allora $3V \le V(V-1)/2$ dà $V \ge 7$. La nozione successiva permette a un simplesso di essere incollato a se stesso, e dà il toro con un solo vertice.

## Complessi Delta

::: definition def:shom-delta-complex (Complesso Delta)
Un **complesso Delta** $X$ è una famiglia di insiemi $X_0, X_1, X_2, \ldots$ con applicazioni $d_i \colon X_n \to X_{n-1}$ per $n \ge 1$ e $0 \le i \le n$, le facce, tali che
$$ d_i \circ d_j = d_{j-1} \circ d_i \qquad \text{per } i < j . $$ {#eq:shom-delta-identity}
Gli elementi di $X_n$ sono gli $n$-simplessi. Lo spazio $|X|$ di $X$ è il quoziente dell'unione disgiunta degli spazi $X_n \times \Delta^n$, con $X_n$ discreto, rispetto alla relazione $(d_i x, t) \sim (x, \delta_i t)$ per ogni $x \in X_n$ e $t \in \Delta^{n-1}$. L'applicazione $\sigma_x \colon \Delta^n \to |X|$, $t \mapsto [x, t]$, è l'applicazione caratteristica di $x$.
:::

Una struttura di complesso Delta su uno spazio $Y$ è un complesso Delta $X$ con un omeomorfismo $|X| \cong Y$. Il complesso è finito se tutti gli $X_n$ sono finiti e $X_n$ è vuoto per $n$ sufficientemente grande. La relazione incolla l'$i$-esima faccia di ogni $n$-simplesso $x$ al simplesso $d_i x$. L'identità @eq:shom-delta-identity corrisponde all'@eq:shom-face-identity, quindi gli incollaggi coincidono sulle facce delle facce: $\sigma_x \circ \delta_j \circ \delta_i = \sigma_x \circ \delta_i \circ \delta_{j-1}$ è l'applicazione caratteristica di $d_i d_j x = d_{j-1} d_i x$.

Lo spazio $|X|$ è un complesso CW con una $n$-cella per ogni $x \in X_n$. Il suo scheletro $n$-dimensionale si ottiene dallo $(n-1)$-scheletro incollando una copia di $\Delta^n$ per ogni $x \in X_n$, lungo la restrizione di $\sigma_x$ al bordo di $\Delta^n$. Il simplesso $\Delta^n$ è omeomorfo al disco $D^n$, con il bordo sulla sfera, quindi si tratta di un attaccamento di celle come nella @def:cw-complex. La cella aperta è l'immagine del simplesso aperto, cioè i punti con tutte le $t_i > 0$.

Un complesso simpliciale ordinato $\mathcal{K}$ è un complesso Delta. Sia $X_n$ l'insieme dei suoi simplessi di dimensione $n$. Scrivi ogni simplesso come $[v_0, \ldots, v_n]$ con $v_0 < \cdots < v_n$, e definisci $d_i$ in modo che ometta $v_i$. Per $i < j$ tutti e due i membri dell'@eq:shom-delta-identity omettono $v_i$ e $v_j$. Lo spazio $|X|$ è omeomorfo a $|\mathcal{K}|$ con l'applicazione $[x, t] \mapsto [v_0, \ldots, v_n](t)$, con $v_k$ interpretato come $e_{v_k}$.

La circonferenza ha una struttura di complesso Delta con un vertice $v$ e un lato $e$, con $d_0 e = d_1 e = v$. Il suo spazio è $\Delta^1$ con i due estremi incollati, cioè $S^1$. Un complesso simpliciale richiede tre vertici per la circonferenza.

## Omologia simpliciale

Sia $X$ un complesso Delta. Il gruppo $C^\Delta_n(X)$ delle $n$-catene simpliciali è il gruppo abeliano libero con base $X_n$. I suoi elementi sono le somme finite $\sum_x m_x x$ con interi $m_x$. Il bordo di un $n$-simplesso è la somma alternata delle sue facce,
$$ \partial x = \sum_{i=0}^{n} (-1)^i \, d_i x , $$ {#eq:shom-boundary}
e $\partial$ si estende alle catene per linearità. Per un lato $e$ ottieni $\partial e = d_0 e - d_1 e$, l'arrivo meno la partenza. Per un triangolo $[v_0, v_1, v_2]$ ottieni $[v_1, v_2] - [v_0, v_2] + [v_0, v_1]$. Il lato $[v_0, v_2]$ percorre il triangolo in senso contrario, quindi ha segno $-1$ (@fig:shom-boundary).

::: figure fig:shom-boundary {fig=g5-shom-boundary width=0.75}
Il bordo del $2$-simplesso $[v_0, v_1, v_2]$. A sinistra il triangolo con le sue frecce. A destra il suo bordo $[v_1, v_2] - [v_0, v_2] + [v_0, v_1]$: il lato $[v_0, v_2]$ ha segno $-1$, e con questo segno i tre lati percorrono una volta il triangolo. Il bordo di questa $1$-catena è $(v_2 - v_1) - (v_2 - v_0) + (v_1 - v_0) = 0$.
:::

::: proposition prop:shom-dd (Il bordo del bordo è zero)
Sia $X$ una famiglia di insiemi $X_n$ con applicazioni $d_i \colon X_n \to X_{n-1}$ che soddisfano @eq:shom-delta-identity, e sia $\partial$ definito dall'@eq:shom-boundary sui gruppi abeliani liberi con basi $X_n$. Allora $\partial \circ \partial = 0$.
:::

::: proof
Per $x \in X_n$,
$$ \partial \partial x = \sum_{j=0}^{n} \sum_{i=0}^{n-1} (-1)^{i+j} \, d_i d_j x . $$
Separa la somma nei termini con $i < j$ e nei termini con $i \ge j$. Per $i < j$, @eq:shom-delta-identity dà $d_i d_j x = d_{j-1} d_i x$, che è il termine con coppia di indici $(i', j') = (j - 1, i)$. Questa coppia ha $i' \ge j'$, e il suo segno $(-1)^{i + j - 1}$ è opposto a $(-1)^{i+j}$. L'applicazione $(i, j) \mapsto (j - 1, i)$ è una biiezione dalle coppie con $i < j$ alle coppie con $i' \ge j'$, con inversa $(i', j') \mapsto (j', i' + 1)$. Quindi i termini si cancellano a coppie, e $\partial \partial x = 0$.
:::

Quindi i gruppi $C^\Delta_n(X)$ con il bordo @eq:shom-boundary formano un complesso di catene nel senso della @def:shom-chain-complex.

::: definition def:shom-simplicial-homology (Omologia simpliciale)
L'**omologia simpliciale** di un complesso Delta $X$ è l'omologia del suo complesso di catene: $H^\Delta_n(X) = H_n(C^\Delta(X))$.
:::

Se $X$ è finito, allora $C^\Delta_n(X) \cong \mathbb{Z}^{c_n}$ con $c_n$ il numero degli $n$-simplessi, e il @thm:shom-snf-homology calcola $H^\Delta_n(X)$. A priori i gruppi dipendono dal complesso Delta, non solo dal suo spazio. La Sezione 6.7 afferma che dipendono solo dallo spazio.

::: example ex:shom-tetrahedron (Il bordo di un tetraedro)
Sia $X$ il complesso simpliciale ordinato dei sottoinsiemi non vuoti propri di $\{ 0, 1, 2, 3 \}$. Ha $4$ vertici, $6$ lati e $4$ triangoli, e il suo spazio è la sfera $S^2$. Ogni coppia di vertici è unita da un lato, quindi ogni vertice $j$ è omologo al vertice $0$, e $H^\Delta_0(X) \cong \mathbb{Z}$.

Sia $z$ un $1$-ciclo. Per $1 \le i < j \le 3$ il triangolo $[0, i, j]$ ha bordo $[i, j] - [0, j] + [0, i]$. Quindi puoi sottrarre da $z$ multipli di questi bordi finché non resta nessun lato $[i, j]$ con $1 \le i < j$. Ciò che resta è un ciclo $\sum_i m_i [0, i]$, con bordo $\sum_i m_i \, i - (\sum_i m_i) \, 0$. È $0$ solo se tutti gli $m_i = 0$. Quindi ogni ciclo è un bordo, e $H^\Delta_1(X) = 0$.

Un $2$-ciclo $\sum m_s s$ ha coefficiente $0$ su ogni lato nel suo bordo. Ogni lato sta in esattamente due triangoli, quindi il coefficiente di un triangolo determina quello del vicino, e uno solo determina tutti e quattro. La catena
$$ [1, 2, 3] - [0, 2, 3] + [0, 1, 3] - [0, 1, 2] = \partial [0, 1, 2, 3] $$
è un ciclo, e genera i cicli. Non ci sono $3$-simplessi, quindi $H^\Delta_2(X) \cong \mathbb{Z}$.
:::

## Tre superfici

Ogni superficie qui sotto è un quadrato tagliato da una diagonale in due triangoli, con i lati incollati. Gli angoli del quadrato sono $(0, 0)$, $(1, 0)$, $(1, 1)$ e $(0, 1)$. La diagonale $c$ va da $(0, 0)$ a $(1, 1)$. Il triangolo inferiore $\sigma$ e il triangolo superiore $\tau$ hanno i loro vertici in un ordine compatibile con tutte le frecce. Quindi ogni superficie è lo spazio di un complesso Delta con due $2$-simplessi e tre $1$-simplessi $a$, $b$, $c$. In ogni caso la famiglia delle due parole dei triangoli è una famiglia di parole nel senso della @def:cw-polygon-word, quindi la @prop:cw-word-surface rende lo spazio una superficie chiusa.

::: proposition prop:shom-torus (L'omologia del toro) {lean="none: the proof needs the homology by the Smith normal form, which this library has not stated yet"}
Il toro ha $H^\Delta_0 \cong \mathbb{Z}$, $H^\Delta_1 \cong \mathbb{Z}^2$, $H^\Delta_2 \cong \mathbb{Z}$, e $H^\Delta_n = 0$ per $n \ge 3$, per il complesso Delta della @fig:shom-torus-delta.
:::

::: figure fig:shom-torus-delta {fig=g5-shom-torus-delta width=0.45}
Il toro come complesso Delta. I lati $a$ e $b$ sono incollati con frecce corrispondenti, quindi tutti e quattro gli angoli sono un unico vertice $v$. La diagonale $c$ taglia il quadrato nel triangolo inferiore $\sigma$ e nel triangolo superiore $\tau$. I numeri piccoli indicano l'ordine dei vertici di ogni triangolo.
:::

::: proof
Il lato $a$ percorre il lato inferiore e quello superiore da sinistra a destra. Il lato $b$ percorre il lato sinistro e quello destro dal basso in alto. Tutti e quattro gli angoli sono incollati in un unico vertice $v$, quindi $\partial a = \partial b = \partial c = v - v = 0$. Il triangolo inferiore è $\sigma = [(0, 0), (1, 0), (1, 1)]$, con facce $d_0 \sigma = b$, $d_1 \sigma = c$ e $d_2 \sigma = a$. Il triangolo superiore è $\tau = [(0, 0), (0, 1), (1, 1)]$, con $d_0 \tau = a$, $d_1 \tau = c$ e $d_2 \tau = b$. Quindi
$$ \partial \sigma = a + b - c , \qquad \partial \tau = a + b - c . $$
Poiché $\partial_1 = 0$, ottieni $H^\Delta_0 = \mathbb{Z} v$. I cicli di grado $1$ sono tutti $\mathbb{Z}^3$, e i bordi sono i multipli di $a + b - c$. I vettori $a$, $b$, $a + b - c$ formano una base di $\mathbb{Z}^3$, quindi $H^\Delta_1 \cong \mathbb{Z}^2$, con le classi di $a$ e $b$ come base. Una $2$-catena $m \sigma + n \tau$ ha bordo $(m + n)(a + b - c)$, che è $0$ esattamente quando $n = -m$. Quindi $H^\Delta_2 = \mathbb{Z} (\sigma - \tau) \cong \mathbb{Z}$.
:::

::: proposition prop:shom-rp2 (L'omologia del piano proiettivo) {lean="none: the proof needs the homology by the Smith normal form, which this library has not stated yet"}
Il piano proiettivo ha $H^\Delta_0 \cong \mathbb{Z}$, $H^\Delta_1 \cong \mathbb{Z}/2$ e $H^\Delta_n = 0$ per $n \ge 2$, per il complesso Delta della @fig:shom-rp2-delta.
:::

::: figure fig:shom-rp2-delta {fig=g5-shom-rp2-delta width=0.45}
Il piano proiettivo come complesso Delta. I lati opposti del quadrato sono incollati con la riflessione rispetto al centro, quindi gli angoli formano due vertici: $v$ in $(0, 0)$ e $(1, 1)$, e $w$ in $(1, 0)$ e $(0, 1)$. Ognuno dei lati $a$ e $b$ va da $v$ a $w$, e la diagonale $c$ va da $v$ a $v$.
:::

::: proof
Il quadrato con ogni punto di bordo $p$ incollato al punto $(1, 1) - p$ è il disco con punti antipodali del bordo incollati, cioè $\mathbb{R}P^2$. Il lato $a$ va da $(0, 0)$ a $(1, 0)$ e da $(1, 1)$ a $(0, 1)$. Il lato $b$ va da $(0, 0)$ a $(0, 1)$ e da $(1, 1)$ a $(1, 0)$. Quindi $\partial a = \partial b = w - v$ e $\partial c = 0$. I triangoli sono $\sigma = [(0, 0), (1, 1), (1, 0)]$ e $\tau = [(0, 0), (1, 1), (0, 1)]$, e
$$ \partial \sigma = b - a + c , \qquad \partial \tau = a - b + c . $$
L'immagine di $\partial_1$ è $\mathbb{Z} (w - v)$, quindi $H^\Delta_0 \cong \mathbb{Z}^2 / \mathbb{Z} (w - v) \cong \mathbb{Z}$. I $1$-cicli $x a + y b + z c$ sono quelli con $x + y = 0$. Formano un gruppo libero con base $a - b$ e $c$. In questa base $\partial \sigma = -(a - b) + c$ e $\partial \tau = (a - b) + c$. La matrice con colonne $(-1, 1)$ e $(1, 1)$ ha determinante $-2$, e la sua forma di Smith è $\operatorname{diag}(1, 2)$. Quindi $H^\Delta_1 \cong \mathbb{Z}/2$, generato dalla classe di $c$. Infine $\partial (m \sigma + n \tau) = (n - m)(a - b) + (m + n) c$ è $0$ solo per $m = n = 0$, quindi $H^\Delta_2 = 0$.
:::

::: proposition prop:shom-klein (L'omologia della bottiglia di Klein) {lean="none: the proof needs the homology by the Smith normal form, which this library has not stated yet"}
La bottiglia di Klein ha $H^\Delta_0 \cong \mathbb{Z}$, $H^\Delta_1 \cong \mathbb{Z} \oplus \mathbb{Z}/2$ e $H^\Delta_n = 0$ per $n \ge 2$, per il complesso Delta della @fig:shom-klein-delta.
:::

::: figure fig:shom-klein-delta {fig=g5-shom-klein-delta width=0.45}
La bottiglia di Klein come complesso Delta. Il lato inferiore e quello superiore portano il lato $a$ da sinistra a destra. Il lato sinistro porta $b$ verso l'alto e il lato destro porta $b$ verso il basso, quindi questi due lati si incollano con un mezzo giro. Tutti gli angoli formano un unico vertice $v$.
:::

::: proof
L'incollaggio è $(s, 0) \sim (s, 1)$ e $(0, t) \sim (1, 1 - t)$. Leggendo il bordo in senso antiorario da $(0, 0)$ ottieni la parola $a b^{-1} a^{-1} b^{-1}$. Se rinomini $b^{-1}$ come $a$ e $a$ come $b$, questa diventa $b a b^{-1} a$, una rotazione ciclica di $a b a b^{-1}$. Quindi lo spazio è la bottiglia di Klein $K$ della @prop:svk-surfaces. Tutti gli angoli sono un unico vertice, quindi $\partial_1 = 0$ e $H^\Delta_0 \cong \mathbb{Z}$. I triangoli sono $\sigma = [(0, 0), (1, 1), (1, 0)]$ e $\tau = [(0, 0), (0, 1), (1, 1)]$, con
$$ \partial \sigma = b - a + c , \qquad \partial \tau = a - c + b . $$
I vettori $e_1 = a + b - c$, $b$ e $c$ formano una base di $\mathbb{Z}^3$, poiché $a = e_1 - b + c$. In questa base $\partial \tau = e_1$ e $\partial \sigma = 2b - e_1$. Quindi i bordi sono generati da $e_1$ e $2b$, e $H^\Delta_1 \cong \mathbb{Z}/2 \oplus \mathbb{Z}$, con $b$ di ordine $2$ e $c$ di ordine infinito. Il bordo $\partial (m \sigma + n \tau) = (n - m) a + (m + n) b + (m - n) c$ è $0$ solo per $m = n = 0$, quindi $H^\Delta_2 = 0$.
:::

Le tre superfici differiscono in $H_2$ e nella torsione di $H_1$. Il toro ha un $2$-ciclo, la somma dei suoi triangoli con segni che si cancellano su ogni lato. Le altre due superfici non ne hanno nessuno: per loro ogni somma di questo tipo lascia un lato con coefficiente $\pm 2$. Questa è la traccia algebrica dei loro nastri a una faccia. La torsione di $\mathbb{R}P^2$ viene dal lato $c$: i due triangoli insieme hanno bordo $2c$, quindi $2c$ è un bordo ma $c$ non lo è.

## Le matrici di bordo al calcolatore

Un complesso simpliciale finito è dato dalle sue facce massime, i simplessi che non stanno in nessun simplesso più grande. Il programma elenca le facce e costruisce le matrici.

::: algorithm alg:shom-boundary (Matrici di bordo dalle facce massime)
1. In ingresso: un elenco di facce massime, ognuna un insieme di vertici da un insieme ordinato
2. per ogni faccia massima, aggiungi tutti i suoi sottoinsiemi non vuoti a un insieme di simplessi; scrivi ogni simplesso come un elenco ordinato $[v_0, \ldots, v_n]$
3. ordina i simplessi di ogni dimensione $n$ e numerali $0, 1, \ldots, c_n - 1$
4. per ogni $n \ge 1$ parti da la matrice nulla $D_n$ di dimensione $c_{n-1} \times c_n$
5. per ogni $n$-simplesso $s$ con numero $k$ e ogni $i$ da $0$ a $n$, trova il numero $j$ di $s$ con $v_i$ omesso. Poni l'elemento $(j, k)$ di $D_n$ uguale a $(-1)^i$
6. restituisci $c_0, c_1, \ldots$ e $D_1, D_2, \ldots$
:::

La funzione `Boundary` di `examples/G5/homology/homology.go` realizza @alg:shom-boundary e `Homology` realizza @alg:shom-homology. Per il toro a $7$ vertici della @fig:cw-triangulation i conteggi sono $c = (7, 21, 14)$. I ranghi sono $r_1 = 6$ e $r_2 = 13$ e tutti i fattori invarianti sono $1$. La @fig:shom-snf mostra $D_1$ e la sua forma normale di Smith. Quindi $b_0 = 7 - 6 = 1$, $b_1 = 21 - 6 - 13 = 2$ e $b_2 = 14 - 13 = 1$, gli stessi gruppi $\mathbb{Z}$, $\mathbb{Z}^2$, $\mathbb{Z}$ del complesso Delta con un vertice (@prop:shom-torus).

::: figure fig:shom-snf {fig=g5-shom-snf width=0.95}
La matrice di bordo $D_1$ del toro a $7$ vertici, con $7$ righe per i vertici e $21$ colonne per i lati, prima e dopo l'@alg:shom-snf. Una casella scura è $+1$ e una casella chiara è $-1$. Ogni colonna di $D_1$ ha un $-1$ e un $+1$. La sua forma normale di Smith ha sei elementi $1$ sulla diagonale, quindi $r_1 = 6$.
:::

I test del pacchetto eseguono anche il piano proiettivo a $6$ vertici. I suoi dieci triangoli sono $\{0,1,2\}$, $\{0,2,3\}$, $\{0,3,4\}$, $\{0,4,5\}$, $\{0,1,5\}$, $\{1,2,4\}$, $\{2,3,5\}$, $\{1,3,4\}$, $\{2,4,5\}$, $\{1,3,5\}$. I suoi conteggi sono $(6, 15, 10)$, con $r_1 = 5$ e $r_2 = 10$. I fattori invarianti di $D_2$ sono nove volte $1$ e una volta $2$. Quindi $H_0 \cong \mathbb{Z}$, $H_1 \cong \mathbb{Z}/2$ e $H_2 = 0$, come per il complesso Delta con due triangoli.

::: check chk:shom-simplicial
1. Calcola $\partial [v_0, v_1, v_2, v_3]$ e verifica a mano che il suo bordo è $0$.
2. Dai una struttura di complesso Delta su $S^2$ con due triangoli. Quanti vertici e quanti lati servono?
3. Nella @prop:shom-rp2, dimostra che $c$ non è un bordo ma $2c$ lo è.
:::
