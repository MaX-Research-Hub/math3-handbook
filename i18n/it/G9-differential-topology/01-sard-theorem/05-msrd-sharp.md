---
title: L'ordine è necessario
source: content/G9-differential-topology/01-sard-theorem/05-msrd-sharp.md
source_hash: "6f77e394"
translator: agent
reviewed_by: ""
---

Il teorema richiede due derivate di una funzione sul piano. Ora costruiamo una funzione con una derivata continua i cui valori critici contengono un intervallo.

## Un insieme di Cantor di misura nulla con lacune lente

Costruiamo un insieme $C \subseteq [0, 1]$ come l'insieme dei terzi medi $K$, ma con lunghezze diverse. Al passo $n = 0, 1, 2, \dots$ abbiamo $2^n$ intervalli chiusi disgiunti della stessa lunghezza
$$ \ell_n = \frac{2^{-n}}{n + 1} . $$
Il passo $0$ è l'intervallo $[0, 1]$. Da ogni intervallo del passo $n$ eliminiamo un intervallo aperto centrale, in modo che restino due intervalli di lunghezza $\ell_{n+1}$. Gli intervalli eliminati sono le lacune del passo $n$. Hanno lunghezza
$$ \ell_n - 2\ell_{n+1} = 2^{-n}\Bigl( \frac{1}{n+1} - \frac{1}{n+2} \Bigr) = \frac{2^{-n}}{(n+1)(n+2)} . $$ {#eq:msrd-gap}
Sia $C$ l'insieme dei punti che stanno in intervalli di tutti i passi. È compatto. Gli intervalli del passo $n$ hanno lunghezza totale $1/(n + 1)$, che tende a $0$. Quindi $C$ ha misura nulla. Ogni punto di $C$ è determinato dal suo indirizzo, la successione delle scelte «sinistra» o «destra». Lo stesso vale per $K$, dove gli intervalli del passo $n$ hanno lunghezza $3^{-n}$ e le lacune hanno lunghezza $3^{-n-1}$. Mandiamo ogni punto e ogni lacuna di $C$ in quello di $K$ con lo stesso indirizzo. La pendenza sopra una lacuna del passo $n$ è il rapporto tra le due lunghezze:
$$ s_n = \frac{3^{-n-1}}{2^{-n}/\bigl((n+1)(n+2)\bigr)} = \Bigl( \frac{2}{3} \Bigr)^n \frac{(n+1)(n+2)}{3} . $$ {#eq:msrd-slope}
Le pendenze tendono a $0$. Il fattore $1/(n + 1)$ in $\ell_n$ ha due effetti: $C$ ha misura nulla e, per $n$ grande, le lacune di $C$ sono molto più lunghe di quelle di $K$.

| $n$ | $0$ | $1$ | $2$ | $3$ | $4$ | $5$ | $10$ | $20$ |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| $s_n$ | $0.667$ | $1.333$ | $1.778$ | $1.975$ | $1.975$ | $1.844$ | $0.763$ | $0.046$ |

Il rapporto $s_{n+1}/s_n = \frac{2(n + 3)}{3(n + 1)}$ è maggiore di $1$ per $n < 3$, uguale a $1$ per $n = 3$ e minore di $1$ per $n > 3$. Quindi la pendenza massima è $s_3 = s_4 = 160/81$.

::: lemma lem:msrd-cantor-function (Una funzione che sale su un insieme di Cantor) {lean="none: Mathlib has the Cantor set, and no function of this kind"}
Esiste una funzione crescente $g \colon \mathbb{R} \to [0, 1]$ di classe $C^1$ tale che $g(C) = K$ e $g'(x) = 0$ per ogni $x \in C$.
:::

::: proof
Sia $h$ la funzione a gradino liscia @eq:pou-step. Cresce da $0$ per $t \leq 0$ a $1$ per $t \geq 1$. Quindi $h' \geq 0$, e $h'$ vale $0$ in $0$ e in $1$. Sia $c$ il massimo di $h'$. Costruiamo prima la derivata. Sia
$$ G(x) = s_n \, h'\Bigl( \frac{x - a}{b - a} \Bigr) \quad \text{su ogni lacuna } (a, b) \text{ del passo } n , $$ {#eq:msrd-gap-function}
e $G = 0$ su $C$ e fuori da $[0, 1]$. Allora $0 \leq G \leq cs_n$ sulla lacuna, e l'integrale di $G$ sulla lacuna è $s_n(b - a) = 3^{-n-1}$, la lunghezza della lacuna di $K$ con lo stesso indirizzo.

*$G$ è continua.* Dobbiamo considerare solo i punti di $C$. Sia $x \in C$ e $\varepsilon > 0$. Solo un numero finito di lacune contiene punti con $G \geq \varepsilon$, perché $cs_n < \varepsilon$ per $n$ abbastanza grande. In ogni lacuna questi punti formano un insieme compatto, poiché $G$ tende a $0$ a tutte e due le estremità. Quindi l'insieme $G \geq \varepsilon$ è compatto e non contiene $x$. Quindi $0 \leq G < \varepsilon$ in un intorno di $x$.

Sia $g(x) = \int_{0}^x G(t) \, dt$. Questa funzione è crescente e di classe $C^1$, e $g' = G$ vale $0$ su $C$.

*I valori su $C$.* Sia $x \in C$. L'integrale di $G$ su tutti gli intervalli del passo $n$ è al più $\max G/(n + 1)$, che tende a $0$. Quindi $g(x)$ è la somma degli integrali sulle lacune di $C$ a sinistra di $x$. Sia $y \in K$ con lo stesso indirizzo di $x$. L'insieme $K$ ha lunghezza $0$ anch'esso, quindi $y$ è la somma delle lunghezze delle lacune di $K$ a sinistra di $y$. Le due somme hanno gli stessi termini. Perciò $g(x) = y$, e $g(C) = K$.
:::

La @fig:msrd-cantor mostra i primi passi. Il massimo di $h'$ è $c = 2$, in $t = \frac12$ (@chk:msrd-sharp). Quindi $g' \leq 2s_3 = 320/81$.

::: figure fig:msrd-cantor {fig=g9-msrd-cantor width=0.95}
La funzione $g$ tra due insiemi di Cantor. Le barre sotto l'asse orizzontale sono gli intervalli dei primi passi di $C$, e le barre accanto all'asse verticale sono quelli di $K$. Su ogni lacuna di $C$ il grafico sale attraverso la lacuna di $K$ con lo stesso indirizzo.
:::

## Una funzione sul piano

::: theorem thm:msrd-whitney-example (Una derivata non basta sul piano) {lean="none: Mathlib has no example of this kind"}
La funzione $f(x, y) = g(x) + g(y)$ su $\mathbb{R}^2$ è di classe $C^1$. Ogni punto di $C \times C$ è critico, e $f(C \times C) = [0, 2]$. Quindi i valori critici di $f$ non hanno misura nulla.
:::

::: proof
Le derivate parziali di $f$ sono $g'(x)$ e $g'(y)$. Sono continue e si annullano per $x, y \in C$. Vale $f(C \times C) = K + K$. Perciò basta mostrare che $K + K = [0, 2]$. Sia $c \in [0, 2]$ e scrivi $c/2$ in base tre, $c/2 = \sum_{j \geq 1} a_j 3^{-j}$ con cifre $a_j \in \{0, 1, 2\}$. Scegli $b_j, b'_j \in \{0, 1\}$ con $a_j = b_j + b'_j$. Allora
$$ c = \sum_{j \geq 1} 2b_j 3^{-j} + \sum_{j \geq 1} 2b'_j 3^{-j} . $$
Tutte e due le somme hanno solo le cifre $0$ e $2$, quindi stanno in $K$ (@prop:cpt-cantor-digits).
:::

La @fig:msrd-sum mostra una seconda dimostrazione. L'insieme $K \times K$ è contenuto in quattro quadrati di lato $\frac13$ negli angoli del quadrato unitario. Su di essi $x + y$ assume tutti i valori in $[0, \frac23]$, $[\frac23, \frac43]$ e $[\frac43, 2]$. Quindi ogni retta $x + y = c$ con $0 \leq c \leq 2$ incontra uno dei quadrati, e lì la figura si ripete. Il punto comune dei quadrati annidati sta sulla retta e in $K \times K$.

::: figure fig:msrd-sum {fig=g9-msrd-sum width=0.95}
I quadrati del passo $1$ (a) e del passo $2$ (b) di $K \times K$, e tre rette $x + y = c$. Le ombre dei quattro quadrati nella direzione delle rette coprono l'intervallo intero da $0$ a $2$. Quindi ogni retta incontra un quadrato di ogni passo.
:::

Per il @thm:msrd-morse-sard nessuna funzione di classe $C^2$ sul piano ha questa proprietà.

L'ordine $m - n + 1$ è il migliore possibile per tutti gli $m > n \geq 1$. Sia $q = m - n + 1 \geq 2$. L'@exr:msrd-sum-of-m, con $q$ al posto di $m$, costruisce una funzione di classe $C^{q-1}$ su $\mathbb{R}^q$ i cui valori critici contengono un intervallo. Il prodotto di questa funzione con l'identità di $\mathbb{R}^{n-1}$ è un'applicazione da $\mathbb{R}^m$ a $\mathbb{R}^n$ di classe $C^{m-n}$. I suoi valori critici contengono un insieme con punti interni. Il teorema richiede una derivata in più.

## Un arco di punti critici

Un insieme di punti critici così può essere connesso? Whitney diede un esempio nel 1935: una funzione di classe $C^1$ sul piano e un arco di punti critici su cui la funzione non è costante (@fig:msrd-whitney-arc) [@whitney1935b]. Per l'@exr:msrd-connected un arco così ha lunghezza infinita.

::: figure fig:msrd-whitney-arc {fig=g9-msrd-whitney-arc width=0.95}
Tre passi dell'arco di Whitney. (a) Nel quadrato ci sono quattro quadrati di lato pari a un terzo, e brevi segmenti li uniscono. (b), (c) Nei passi successivi ogni quadratino piccolo viene sostituito da una piccola copia della figura (a). Il limite dei cammini è un arco.
:::

La funzione vale $0$ all'inizio dell'arco e $1$ alla sua fine. Cresce di $\frac14$ su ognuno dei quattro quadrati ed è costante tra essi. Siano $x$ e $y$ due punti dell'arco che stanno in quadrati di tutti i passi, e sia $n$ l'ultimo passo in cui essi appartengono allo stesso quadrato. Allora i loro valori differiscono al più di $4^{-n}$, e la loro distanza è almeno una costante per $3^{-n}$. Quindi la differenza dei valori è al più una costante per $|x - y|^{\log 4/\log 3}$, e l'esponente è maggiore di $1$. Una stima analoga vale per i punti sui segmenti di giunzione. Un teorema di prolungamento di Whitney dà allora una funzione di classe $C^1$ sul piano con $df = 0$ sull'arco.

## Tra una derivata e la successiva

Sia $m > n$. Bates dimostrò che il teorema resta valido per applicazioni di classe $C^{m-n}$ le cui derivate d'ordine $m - n$ sono localmente lipschitziane [@bates1993]. Norton mostrò che un insieme di punti critici deve avere una dimensione di Hausdorff grande se la sua immagine non è un insieme di misura nulla [@norton1986]. L'@exr:msrd-hoelder ne dimostra un caso.

::: check chk:msrd-sharp
1. Quali sono le lunghezze degli intervalli e delle lacune del passo $2$ per $C$ e per $K$?
2. Trova due punti di $K$ con somma $1$, e due con somma $\frac54$.
3. Perché la stessa costruzione con $\ell_n = 3^{-n}$ non funziona?
4. L'insieme critico di $f(x, y) = g(x) + g(y)$ è uguale a $C \times C$?
5. Scrivi la funzione a gradino come $h = 1/(1 + e^w)$ con $w = \frac1t - \frac{1}{1 - t}$. Dimostra che $h' \leq 2$, con uguaglianza in $t = \frac12$.
:::
