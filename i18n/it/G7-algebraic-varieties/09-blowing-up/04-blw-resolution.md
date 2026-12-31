---
title: Risoluzione di curve piane
source: content/G7-algebraic-varieties/09-blowing-up/04-blw-resolution.md
source_hash: "81c61414"
translator: agent
reviewed_by: ""
---

## Che cosa fa uno scoppiamento all'anello locale

Il tacnodo $y^2 = x^4$ diventa un nodo, e il nodo diventa due punti lisci. Per mostrare che un processo del genere si arresta sempre, abbiamo bisogno di un numero che decresce a ogni passo. La molteplicità non decresce: è $2$ sia per il tacnodo sia per il nodo. Troviamo il numero nell'anello locale.

Sia $f \in k[x, y]$ con molteplicità $m \ge 1$ nell'origine e sia $x = 0$ una retta che lì non è tangente a $f$. Possiamo sempre ottenerlo con un cambio lineare di coordinate, e lo scoppiamento non dipende dalle coordinate (@prop:blw-local). Poni
$$ R = k[x, y]_{(x, y)} , \qquad \mathcal{O} = R/(f) , \qquad \mathcal{O}_1 = \mathcal{O}[y_1] \subseteq \mathcal{O}[1/x] , \quad y_1 = y/x . $$
Qui $x$ non divide $f$, quindi $x$ non è un divisore di zero in $\mathcal{O}$, e $\mathcal{O} \subseteq \mathcal{O}[1/x]$. Sia $\mathfrak{m}$ l'ideale massimale di $\mathcal{O}$. Per un punto $q$ con coordinate $(0, c)$ nella prima carta, sia
$$ \mathcal{O}_q = k[x, y_1]_{(x, y_1 - c)}/(f_1) $$
l'anello locale della trasformata stretta $f_1$ in $q$.

::: lemma lem:blw-ring (L'anello della trasformata stretta) {lean="none: Mathlib has no local ring of a plane curve at a point with the ring of its strict transform, so these dimensions have no statement there"}
1. L'$\mathcal{O}$-modulo $\mathcal{O}_1$ è generato da $1, y_1, \dots, y_1^{m - 1}$.
2. Tutti i punti della trasformata stretta sopra l'origine appartengono alla prima carta. Le localizzazioni di $\mathcal{O}_1$ nei suoi ideali massimali sono gli anelli $\mathcal{O}_q$ di questi punti $q$.
3. $\dim_k \mathcal{O}_1/\mathcal{O} = m(m - 1)/2$ e $\dim_k \mathcal{O}_1/x\mathcal{O}_1 = m$.
4. Sia $t \in \mathcal{O}$ un non divisore di zero. Allora $\dim_k \mathcal{O}/t\mathcal{O} = \dim_k \mathcal{O}_1/t\mathcal{O}_1 = \sum_q \dim_k \mathcal{O}_q/t\mathcal{O}_q$.
:::

::: proof
*Parte 1.* Tutti i termini di $f$ hanno grado almeno $m$. Quindi $f = \sum_{j = 0}^m a_jx^{m - j}y^j$ con $a_j \in k[x, y]$, e $a_m(0, 0)$ è il coefficiente di $y^m$ in $f_m$. Non è $0$, perché $x$ non divide $f_m$. Quindi $a_m$ è un'unità di $R$. Dividendo per $x^m$ otteniamo $\sum_j a_jy_1^j = 0$ in $\mathcal{O}[1/x]$. Quindi $y_1^m$ è una combinazione delle potenze inferiori di $y_1$, e per induzione lo sono tutte le potenze superiori.

*Parte 2.* Il punto di $E$ fuori dalla prima carta appartiene a $x = 0$, che non è una retta tangente. Sia $A = k[x, y_1]/(f_1)$. L'elemento primo $x$ non divide $f_1$, quindi $A \subseteq A[1/x]$, e $A[1/x] = (k[x, y]/(f))[1/x]$. Sia $S \subseteq k[x, y]$ l'insieme dei polinomi con $s(0, 0) \ne 0$. Segue che $\mathcal{O}_1 = S^{-1}A$. Per la parte 1, l'anello $\mathcal{O}_1$ è finito su $\mathcal{O}$, quindi ogni ideale massimale $M$ di $\mathcal{O}_1$ contiene $\mathfrak{m}$. Quindi l'ideale primo $M \cap A$ contiene $x$, e anche $f_1(0, y_1) = f_m(1, y_1)$. È quindi l'ideale massimale di un punto $q = (0, c)$ della trasformata stretta. Viceversa, gli elementi di $S$ non si annullano in questi punti $q$. Quindi ogni $q$ dà un ideale massimale di $\mathcal{O}_1$, e la localizzazione in questo ideale è $\mathcal{O}_q$.

*Parte 3.* L'ideale $\mathfrak{m}^{m - 1}$ è generato dagli elementi $x^{m - 1 - j}y^j = x^{m - 1}y_1^j$ con $j \le m - 1$. Per la parte 1,
$$ \mathfrak{m}^{m - 1} = x^{m - 1}\mathcal{O}_1 . $$ {#eq:blw-conductor}
Poiché $f$ non ha termini di grado inferiore a $m$, l'anello $\mathcal{O}/\mathfrak{m}^{m - 1}$ ha come base i monomi di grado al più $m - 2$, quindi la sua dimensione è $m(m - 1)/2$. Il quoziente $\mathcal{O}_1/x\mathcal{O}_1 = k[y_1]/(f_m(1, y_1))$ ha dimensione $m$. La moltiplicazione per $x$ è iniettiva su $\mathcal{O}_1$, quindi $\dim \mathcal{O}_1/x^{m - 1}\mathcal{O}_1 = m(m - 1)$. Sottraendo le due dimensioni otteniamo $\dim \mathcal{O}_1/\mathcal{O} = m(m - 1)/2$.

*Parte 4.* Sia $t\mathcal{O}_1 \subseteq \mathcal{O}_1$ sia $\mathcal{O} \subseteq \mathcal{O}_1$ contengono $t\mathcal{O}$. La moltiplicazione per $t$ dà $\mathcal{O}_1/\mathcal{O} \cong t\mathcal{O}_1/t\mathcal{O}$. Quindi questi due quozienti hanno la stessa dimensione finita. L'anello $\mathcal{O}/t\mathcal{O}$ ha dimensione finita (@prop:bzt-finite), e calcoliamo $\dim \mathcal{O}_1/t\mathcal{O}$ in due modi:
$$ \dim \mathcal{O}_1/t\mathcal{O}_1 + \dim t\mathcal{O}_1/t\mathcal{O} = \dim \mathcal{O}_1/\mathcal{O} + \dim \mathcal{O}/t\mathcal{O} . $$
Questo dà la prima equazione. La seconda è la decomposizione di un'algebra finita nei suoi anelli locali (A7, @thm:nart-structure).
:::

## Il numero che decresce

Ora supponi che $f$ non abbia fattori ripetuti. Siano $g_1, \dots, g_s$ i suoi fattori irriducibili che si annullano nell'origine e $C_1, \dots, C_s$ le curve con queste equazioni. L'anello totale delle frazioni di $\mathcal{O}$ è $Q = k(C_1) \times \cdots \times k(C_s)$. Sia $\mathcal{O}'$ la [[integral-closure|chiusura integrale]] di $\mathcal{O}$ in $Q$.

::: definition def:blw-delta (Il numero $\delta$)
Sia $\mathcal{O}$ l'anello locale in $p$ di una curva piana senza fattori ripetuti. Poni $\delta(p) = \dim_k \mathcal{O}'/\mathcal{O}$.
:::

::: lean def:blw-delta
:::

Il numero dipende solo dall'anello $\mathcal{O}$. Se $p$ è un punto liscio, allora $\mathcal{O}$ è un anello di valutazione discreta (@thm:pcrv-dvr), e $\delta(p) = 0$.

::: lemma lem:blw-delta-finite (Il numero è finito) {lean="none: Mathlib has the finiteness of the integral closure only for some classes of rings, not for the local ring of a plane curve at a point"}
L'$\mathcal{O}$-modulo $\mathcal{O}'$ è finitamente generato, e $\delta(p)$ è finito.
:::

::: proof
L'anello $\mathcal{O}'$ è il prodotto delle chiusure integrali degli anelli $R/(g_i)$ nei campi $k(C_i)$. Quindi per la prima affermazione possiamo supporre che $f$ sia irriducibile. Non tutte e due le derivate $f_x$ e $f_y$ sono $0$, altrimenti $f$ sarebbe un polinomio in $x^\ell$ e $y^\ell$ con $\ell = \operatorname{char} k > 0$, e sarebbe allora una $\ell$-esima potenza. Poni $x' = x + ty$ con $t \in k$. Per tutti tranne un numero finito di valori di $t$, il polinomio $g(x', y) = f(x' - ty, y)$ ha un coefficiente direttore costante in $y$, e la sua derivata $f_y - tf_x$ rispetto a $y$ non è $0$. Per un $t$ di questo tipo, l'elemento $y$ è intero su $k[x']$, e $k(C)$ è un'estensione separabile finita di $k(x')$. Quindi la chiusura integrale $B$ di $k[x']$ in $k(C)$ è un $k[x']$-modulo finito (A7, @thm:intx-finite-closure). Contiene $k[C]$ ed è la sua chiusura integrale. La localizzazione dà l'affermazione (A7, @prop:intx-normal-local).

Ora supponi di nuovo che $f$ abbia $s$ fattori. Un numero finito di elementi genera $\mathcal{O}'$, quindi c'è un denominatore comune: esiste $h \in \mathcal{O}$, non divisore di zero, con $h\mathcal{O}' \subseteq \mathcal{O}$. Allora $\mathcal{O}' \cong h\mathcal{O}'$, e
$$ \dim \mathcal{O}'/\mathcal{O} = \dim h\mathcal{O}'/h\mathcal{O} \le \dim \mathcal{O}/h\mathcal{O} < \infty . $$
:::

::: proposition prop:blw-delta (Uno scoppiamento abbassa $\delta$) {lean="none: Mathlib has no strict transform of a plane curve with the delta invariants of its points, so this formula has no statement there"}
Sia $p$ un punto di molteplicità $m$ su una curva piana senza fattori ripetuti. Allora
$$ \delta(p) = \frac{m(m - 1)}{2} + \sum_q \delta(q) , $$ {#eq:blw-delta}
dove $q$ varia tra i punti sopra $p$ della trasformata stretta. In particolare $\delta(p) = 0$ esattamente quando $p$ è un punto liscio.
:::

::: proof
Usiamo le coordinate del @lem:blw-ring. L'elemento $y_1$ di $Q$ è intero su $\mathcal{O}$, quindi $\mathcal{O} \subseteq \mathcal{O}_1 \subseteq \mathcal{O}'$. Il primo passo ha dimensione $m(m - 1)/2$. Il quoziente $\mathcal{O}'/\mathcal{O}_1$ è un $\mathcal{O}_1$-modulo di dimensione finita, quindi è la somma diretta delle sue localizzazioni negli ideali massimali di $\mathcal{O}_1$. Sia $q$ uno di questi punti. La localizzazione di $Q$ in $q$ mantiene i fattori $k(C_i)$ delle curve la cui trasformata stretta contiene $q$, mentre gli altri fattori diventano $0$. È quindi l'anello totale delle frazioni di $\mathcal{O}_q$. La localizzazione di $\mathcal{O}'$ è la chiusura integrale di $\mathcal{O}_q$ in questo anello (A7, @prop:intx-normal-local). Quindi la somma diretta in $q$ ha dimensione $\delta(q)$. Se $m \ge 2$, allora $\delta(p) \ge 1$.
:::

## Il processo si arresta

::: definition def:blw-resolution (Risoluzione) {lean="none: Mathlib has no finite morphisms of projective curves and no smooth points of curves as varieties, so resolutions have no statement there"}
Siano $C$ e $C'$ varietà proiettive di dimensione pura $1$, con $C'$ liscia. Un morfismo finito $\nu : C' \to C$ è una **risoluzione delle singolarità di una curva** $C$ se è un isomorfismo sull'insieme dei punti lisci di $C$.
:::

Sia $F$ una curva in $\mathbb{P}^2$ senza fattori ripetuti. Poni $S_0 = \mathbb{P}^2$ e $C^{(0)} = V(F)$. Finché $C^{(i)} \subseteq S_i$ ha un punto singolare $p_i$, sia $S_{i + 1}$ lo scoppiamento di $S_i$ in $p_i$, e sia $C^{(i + 1)}$ la trasformata stretta di $C^{(i)}$. Per il @cor:blw-smooth-surface ogni punto di $S_i$ ha un intorno che è un sottoinsieme aperto di un piano. Quindi la molteplicità e $\delta$ di un punto di $C^{(i)}$ hanno senso. Tutti e due dipendono solo dall'anello locale di $C^{(i)}$ nel punto (@prop:pcrv-local-ring).

::: theorem thm:blw-resolution (Risoluzione di curve piane) {lean="none: Mathlib has no scoppiamentis of plane curves and no delta invariant of their points, so the resolution of plane curves has no statement there"}
Sia $F$ una curva in $\mathbb{P}^2$ senza fattori ripetuti, su un campo algebricamente chiuso di qualsiasi caratteristica.

1. Il processo si arresta: per un certo $N$ la curva $C^{(N)}$ è liscia.
2. L'applicazione $C^{(N)} \to V(F)$ è una risoluzione delle singolarità.
3. Per ogni punto singolare $p$ di $F$ si ha $\delta(p) = \sum_q m_q(m_q - 1)/2$. Qui $q$ varia tra $p$ e i punti sopra $p$ che sono stati scoppiati, e $m_q$ è la molteplicità della curva in $q$ in quel passo.
:::

::: proof
*Parte 1.* La curva $V(F)$ ha solo un numero finito di punti singolari (@prop:pcrv-finite-singular). Uno scoppiamento modifica la curva solo sopra $p_i$, dove la nuova curva ha un numero finito di punti. Quindi ogni $C^{(i)}$ ha un numero finito di punti singolari. Sia $\delta(C^{(i)})$ la somma di $\delta$ su questi punti. Per la @prop:blw-delta,
$$ \delta(C^{(i + 1)}) = \delta(C^{(i)}) - \frac{m(m - 1)}{2} , \qquad m = m_{p_i}(C^{(i)}) \ge 2 . $$
Quindi la somma decresce di almeno $1$, e il processo si arresta dopo al più $\delta(V(F))$ passi.

*Parte 2.* La varietà $C^{(N)}$ è chiusa nella varietà proiettiva $S_N$, ed è liscia di dimensione pura $1$. Ogni passo ha fibre finite sulla curva, quindi l'applicazione verso $V(F)$ ha fibre finite. Quindi è un morfismo finito (@prop:vdim-finite-fibres). Scoppiamo solo punti sopra i punti singolari di $F$, e il resto è l'@eq:blw-outside.

*Parte 3.* Applica l'@eq:blw-delta più volte. Alla fine tutti i $\delta(q)$ sono $0$.
:::

Se $F$ è irriducibile, allora $C^{(N)}$ è una curva liscia e proiettiva irriducibile con lo stesso campo delle funzioni di $V(F)$. È quindi il modello liscio e proiettivo del @thm:cdiv-model, e l'abbiamo trovato per via geometrica. Per una curva con più componenti, la risoluzione è formata dai modelli delle componenti. Non si incontrano, poiché un punto comune sarebbe singolare.

## Punti doppi

::: proposition prop:blw-double (Il tipo $A_n$ diventa $A_{n - 2}$) {lean="none: Mathlib has no strict transforms of plane curves and no types A_n of double points, so this statement is not there"}
Sia $\operatorname{char} k \ne 2$, e sia $p$ un punto di tipo $A_n$ di una curva piana. Sopra $p$ la trasformata stretta ha due punti se $n = 1$, e un punto se $n \ge 2$. Questi punti sono lisci se $n \le 2$. Se $n \ge 3$, il punto ha tipo $A_{n - 2}$. Il numero $\delta(p)$ è la parte intera di $(n + 1)/2$, e questo è anche il numero di scoppiamenti sopra $p$.
:::

::: proof
Sia $p$ l'origine. Dopo un cambio lineare, $f$ ha un termine $cy^2$ con $c \ne 0$. Per il @lem:pcrv-square esiste una serie formale $a$ con $a(0) = 0$ e $f_y(x, a) = 0$, e
$$ f(x, a + u) = g(x) + e(x, u)u^2 , \qquad \operatorname{ord} g = n + 1 , $$
con $e$ un'unità. Scriviamo $a = xa_1$ e $u = xu_1$ e dividiamo per $x^2$:
$$ f_1(x, a_1 + u_1) = \frac{g(x)}{x^2} + e(x, xu_1)u_1^2 . $$ {#eq:blw-double}
Per $x = 0$ il secondo membro è $g_2 + e(0, 0)u_1^2$, dove $g_2$ è il coefficiente di $x^2$ in $g$. Se $n = 1$, allora $g_2 \ne 0$. Ci sono due zeri distinti, e per la @prop:blw-strict danno due punti lisci. Se $n \ge 2$, c'è solo il punto $q$ con $u_1 = 0$. Se $n = 2$, allora $g/x^2$ ha ordine $1$, e $q$ è liscio. Se $n \ge 3$, allora $q$ ha molteplicità $2$. Deriviamo $x^2f_1(x, y_1) = f(x, xy_1)$ e vediamo che $a_1$ è uno zero della derivata di $f_1$ rispetto a $y_1$. Quindi l'@eq:blw-double è il quadrato completo di $f_1$ in $q$, e la sua serie $g/x^2$ ha ordine $n - 1$. Il tipo di un punto doppio è questo ordine meno $1$, quindi è $A_{n - 2}$. Tutti i punti che scoppiamo hanno molteplicità $2$, e questo dà $\delta(p)$.
:::

Quindi $y^2 = x^{2r}$ richiede $r$ scoppiamenti, come nella @fig:blw-a-series.

::: figure fig:blw-a-series {fig=g7-blw-a-series width=0.95}
La curva $y^2 = x^6$ con un punto di tipo $A_5$, la sua trasformata stretta $y_1^2 = x^4$ con tipo $A_3$, la successiva $y_2^2 = x^2$ con tipo $A_1$, e l'ultima con due punti lisci. In ogni passo i due rami si separano di un ordine di contatto.
:::

::: example ex:blw-e8 (Un punto triplo)
La curva $y^3 = x^5$ ha un punto triplo nell'origine con l'unica retta tangente $y = 0$. Si ottiene $f_1 = y_1^3 - x^2$, una cuspide, la cui retta tangente $x = 0$ è $E$. Scoppiamo di nuovo, ora con $x = x_1y_1$. Il risultato è $y_1 = x_1^2$, che è liscio. Quindi $\delta = 3 + 1 = 4$. La chiusura integrale dà lo stesso numero. Con $x = t^3$ e $y = t^5$ l'anello è generato da $t^3$ e $t^5$. Gli esponenti che non compaiono sono quattro: $1, 2, 4, 7$.
:::

::: check chk:blw-resolution
1. Calcola $\delta$ per l'origine di $y^2 = x^3$ usando l'@eq:blw-delta, e confronta con l'anello $k[t^2, t^3]$.
2. Quanto vale $\delta$ per un punto $m$-uplo ordinario?
3. Nel @lem:blw-ring, perché $x = 0$ deve essere una retta non tangente? Guarda $f = x$.
:::
