---
title: Variabili aleatorie indipendenti
source: content/P1-probability/07-joint-distributions/03-jd-independence.md
source_hash: "1be1c652"
translator: agent
reviewed_by: ""
---

Lancia un dado rosso e un dado blu. Il numero sul dado rosso non dice niente sul numero del dado blu: ognuna delle 36 coppie ha probabilità $\frac{1}{36} = \frac16 \cdot \frac16$. Nella tabella della funzione di massa congiunta, ogni cella è il prodotto delle due marginali. Confronta con le monete della @sec:jd-joint-densities: lì la cella $(0, 3)$ è vuota, ma tutte e due le marginali sono positive. Il numero di teste nei primi due lanci invece ci dice qualcosa sul totale.

## La definizione

::: definition def:independent-random-variables (Variabili aleatorie indipendenti)
Le variabili aleatorie $X_1, \ldots, X_n$ su uno stesso spazio di probabilità sono **variabili aleatorie indipendenti** se
$$ \mathbb{P}(X_1 \in B_1, \ldots, X_n \in B_n) = \mathbb{P}(X_1 \in B_1) \cdots \mathbb{P}(X_n \in B_n) $$
per tutti i boreliani $B_1, \ldots, B_n \subseteq \mathbb{R}$. Una famiglia infinita di variabili aleatorie è indipendente se ogni sottofamiglia finita è indipendente.
:::

::: lean def:independent-random-variables
:::

Prendi $B_i = \mathbb{R}$ per gli indici esterni a un insieme $I$: la formula del prodotto vale allora per le variabili con indici in $I$. Quindi gli eventi $\{X_1 \in B_1\}, \ldots, \{X_n \in B_n\}$ sono mutuamente indipendenti nel senso della @def:mutually-independent, per ogni scelta dei boreliani.

Il Capitolo 3 usava una condizione dall'aspetto più debole, con le semirette $B_i = (-\infty, x_i]$ soltanto. Il teorema seguente mostra che è equivalente.

::: theorem thm:jd-independence-criterion (Indipendenza dalle funzioni di ripartizione)
Le variabili aleatorie $X_1, \ldots, X_n$ sono indipendenti esattamente quando la loro funzione di ripartizione congiunta è il prodotto di quelle marginali:
$$ \mathbb{P}(X_1 \le x_1, \ldots, X_n \le x_n) = F_{X_1}(x_1) \cdots F_{X_n}(x_n) \qquad \text{per ogni } x_1, \ldots, x_n \in \mathbb{R} . $$
:::

::: proof
Se le variabili sono indipendenti, prendi $B_i = (-\infty, x_i]$. Per il viceversa diamo la dimostrazione per $n = 2$; il caso generale è lo stesso con più indici. Supponi $F_{X,Y}(x, y) = F_X(x) F_Y(y)$. La formula del rettangolo del @thm:jd-joint-cdf-properties dà
$$ \mathbb{P}(a < X \le b, c < Y \le d) = \big(F_X(b) - F_X(a)\big)\big(F_Y(d) - F_Y(c)\big) = \mathbb{P}(a < X \le b) \, \mathbb{P}(c < Y \le d) . $$
Quindi la distribuzione congiunta $\mu_{X,Y}$ e il prodotto delle due marginali coincidono su tutti i rettangoli. Tutte e due sono probabilità su $\mathcal{B}(\mathbb{R}^2)$, e il teorema di unicità di N6 alla base del @thm:jd-joint-cdf-determines mostra che coincidono su tutti i boreliani del piano, in particolare su $B_1 \times B_2$.
:::

::: lean thm:jd-independence-criterion
:::

Le coordinate $U$ e $V$ dell'@ex:jd-min-max-cdf sono indipendenti e uniformi, poiché $F_{U,V}(s, t) = st$. Per qualsiasi legge sulla retta esistono variabili indipendenti con quelle leggi, anche una successione infinita: il @thm:cp-coin-tossing dà l'idea, e N6 dà la dimostrazione.

## Funzioni di massa e densità che si fattorizzano

::: theorem thm:independence-product-density (Indipendenza e prodotto delle marginali)
1. Le variabili aleatorie discrete $X$ e $Y$ sono indipendenti esattamente quando $p_{X,Y}(x, y) = p_X(x) \, p_Y(y)$ per ogni $x$ e $y$.
2. Siano $X$ e $Y$ con densità $f_X$ e $f_Y$. Se $X$ e $Y$ sono indipendenti, allora $f(x, y) = f_X(x) f_Y(y)$ è una densità congiunta di $(X, Y)$. Viceversa, se $(X, Y)$ ha una densità congiunta della forma $f(x, y) = g(x) h(y)$ con $g, h \ge 0$, allora $X$ e $Y$ sono indipendenti, e $f_X = c g$, $f_Y = h / c$ per una costante $c > 0$.
:::

::: proof
1. Se $X$ e $Y$ sono indipendenti, prendi $B_1 = \{x\}$ e $B_2 = \{y\}$. Viceversa, supponi che la funzione di massa si fattorizzi e siano $X$ a valori in $S_1$, $Y$ a valori in $S_2$. Per i boreliani $B_1$, $B_2$, l'evento $\{X \in B_1, Y \in B_2\}$ è l'unione disgiunta degli eventi $\{X = x, Y = y\}$ con $x \in B_1 \cap S_1$ e $y \in B_2 \cap S_2$. Una doppia somma di termini non negativi si può calcolare in qualsiasi ordine, quindi
$$ \mathbb{P}(X \in B_1, Y \in B_2) = \sum_{x \in B_1 \cap S_1} \sum_{y \in B_2 \cap S_2} p_X(x) \, p_Y(y) = \mathbb{P}(X \in B_1) \, \mathbb{P}(Y \in B_2) . $$

2. Supponi l'indipendenza. Per un rettangolo, l'integrale iterato di un prodotto si spezza in un prodotto di due integrali:
$$ \begin{aligned} \int_a^b \!\! \int_c^d f_X(x) f_Y(y) \, dy \, dx &= \int_a^b f_X \cdot \int_c^d f_Y = \mathbb{P}(a < X \le b) \, \mathbb{P}(c < Y \le d) \\ &= \mathbb{P}(a < X \le b, c < Y \le d) . \end{aligned} $$
Quindi $f_X(x) f_Y(y)$ soddisfa la @def:joint-density. Viceversa, sia $f = g(x) h(y)$ una densità congiunta e poni $c = \int h$. Il volume totale è $\int g \cdot \int h = 1$, quindi $\int g = 1/c$. Per la @prop:jd-marginal-density, $f_X(x) = g(x) \int h = c\,g(x)$ e $f_Y(y) = h(y) / c$. Allora
$$ F_{X,Y}(x, y) = \int_{-\infty}^x g \cdot \int_{-\infty}^y h = \int_{-\infty}^x f_X \cdot \int_{-\infty}^y f_Y = F_X(x) F_Y(y) , $$
e il @thm:jd-independence-criterion dà l'indipendenza.
:::

::: lean thm:independence-product-density
:::

::: example ex:jd-independence-tests (Tre densità)
1. $f(x, y) = 4xy$ su $[0, 1]^2$: questa è $(2x)(2y)$, quindi $X$ e $Y$ sono indipendenti, ognuna con densità $2t$ su $[0, 1]$.
2. $f(x, y) = x + y$ su $[0, 1]^2$ (@ex:jd-x-plus-y): il prodotto delle marginali è $(x + \frac12)(y + \frac12)$, che differisce da $x + y$ in $(0, 0)$ e vicino a questo punto. Quindi $X$ e $Y$ sono dipendenti.
3. $f(x, y) = 2$ sul triangolo $0 \le x \le y \le 1$ (@ex:jd-min-max-density): le marginali sono $2(1 - x)$ e $2y$, e il loro prodotto è positivo in $(0.9, 0.1)$, dove $f = 0$. Quindi il valore minore e il valore maggiore sono dipendenti.
:::

Il terzo caso è un'insidia. La formula «2» sembra un prodotto di costanti, ma la densità è $2 \cdot \mathbf{1}\{x \le y\}$, e l'indicatrice del triangolo non si fattorizza. La @fig:jd-independent-dependent mostra la differenza.

::: figure fig:jd-independent-dependent {fig=p1-independent-dependent width=1}
(a) 300 punti uniformi indipendenti $(U, V)$ nel quadrato unitario: riempiono il quadrato in modo uniforme, e una striscia verticale assomiglia a tutte le altre. (b) Gli stessi punti con le coordinate ordinate, $(\min, \max)$: tutti i punti stanno sopra la diagonale. Sapere che $X = \min(U, V)$ è vicino a 0.8 obbliga $Y = \max(U, V)$ a essere maggiore di 0.8.
:::

## Funzioni di variabili indipendenti

::: proposition prop:jd-functions-independent (Funzioni di variabili indipendenti)
Siano $X_1, \ldots, X_n$ indipendenti e siano $g_1, \ldots, g_n : \mathbb{R} \to \mathbb{R}$ funzioni tali che ogni $g_i^{-1}(B)$ sia un boreliano quando lo è $B$, come per le $g_i$ continue o monotone. Allora $g_1(X_1), \ldots, g_n(X_n)$ sono indipendenti. Se le variabili sono discrete, allora inoltre, per $1 \le k < n$, qualsiasi funzione di $(X_1, \ldots, X_k)$ è indipendente da qualsiasi funzione di $(X_{k+1}, \ldots, X_n)$.
:::

::: proof
Per i boreliani $B_i$, $\{g_i(X_i) \in B_i\} = \{X_i \in g_i^{-1}(B_i)\}$, e gli insiemi $g_i^{-1}(B_i)$ sono boreliani. Quindi la formula del prodotto per le $g_i(X_i)$ è la formula del prodotto per le $X_i$ con altri insiemi. Per la seconda affermazione poni $V = (X_1, \ldots, X_k)$ e $W = (X_{k+1}, \ldots, X_n)$. La formula del prodotto con insiemi formati da un solo punto dà $\mathbb{P}(V = v, W = w) = \mathbb{P}(V = v) \, \mathbb{P}(W = w)$ per tutti i valori $v$ e $w$. Quindi $V$ e $W$ sono vettori aleatori discreti indipendenti. La dimostrazione della parte 1 del @thm:independence-product-density, con i punti $v$ e $w$ al posto di $x$ e $y$, dà allora $\mathbb{P}(G(V) \in B, H(W) \in C) = \mathbb{P}(G(V) \in B) \, \mathbb{P}(H(W) \in C)$ per tutte le funzioni $G$ e $H$.
:::

::: lean prop:jd-functions-independent
:::

L'affermazione sul raggruppamento vale anche senza la parola «discrete», per il teorema di unicità di N6. Noi la usiamo solo per variabili discrete e per variabili con densità congiunta, dove segue dalla densità fattorizzata.

::: example ex:jd-geometric-gaps (Un esempio svolto: le attese tra i successi)
Nel Capitolo 5 la prova $N_r$ dell'$r$-esimo successo in prove indipendenti con probabilità di successo $p$ è stata scritta come $N_r = G_1 + \cdots + G_r$ (@prop:dl-negative-binomial-sum). Qui $G_i$ è il numero di prove dopo il successo numero $i - 1$ fino al successo numero $i$. Mostriamo che $G_1, \ldots, G_r$ sono indipendenti. Per numeri interi $g_1, \ldots, g_r \ge 1$, l'evento $\{G_1 = g_1, \ldots, G_r = g_r\}$ fissa gli esiti delle prime $g_1 + \cdots + g_r$ prove: in ogni blocco di $g_i$ prove, $g_i - 1$ insuccessi e poi un successo. Quindi
$$ \mathbb{P}(G_1 = g_1, \ldots, G_r = g_r) = \prod_{i=1}^r (1 - p)^{g_i - 1} p . $$
Somma su tutti i $g_j$ con $j \ne i$: la somma di ogni fattore $(1 - p)^{g_j - 1} p$ è 1, quindi $\mathbb{P}(G_i = g_i) = (1 - p)^{g_i - 1} p$, la legge geometrica. La funzione di massa congiunta è il prodotto di queste marginali, quindi le attese sono indipendenti, per la parte 1 del @thm:independence-product-density con $r$ variabili.
:::

::: pitfall pit:jd-region-not-product (Una densità che sembra un prodotto)
Una densità congiunta si fattorizza solo se è un prodotto su tutto il piano, indicatrice della regione inclusa. Se la regione dove $f > 0$ non è un rettangolo (o un prodotto di due insiemi), le variabili sono dipendenti, qualunque sia la formula sulla regione. Esiste un punto fuori dalla regione dove tutte e due le marginali sono positive.
:::

::: check chk:jd-independence
1. Nella tabella delle monete della @fig:jd-joint-pmf-table, trova una cella che mostra che $X$ e $Y$ sono dipendenti.
2. Sono indipendenti $X$ e $Y$ quando $f(x, y) = 6 e^{-2x - 3y}$ per $x, y > 0$? Trova le densità marginali.
3. Siano $X$, $Y$ indipendenti e uniformi su $[0, 1]$. Sono indipendenti $X + Y$ e $X - Y$? Guarda i punti dove $X + Y$ è vicino a 2.
:::
