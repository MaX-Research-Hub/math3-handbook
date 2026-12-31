---
title: Soluzioni
source: content/D1-discrete-mathematics/16-asymptotics/solutions.md
source_hash: "5fd3b43a"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:asy-cost
1. Nel caso migliore un solo confronto, quando $x = a_0$. Se $x$ è nella lista, il caso peggiore è di $n$ confronti, quando $x$ compare solo nell'ultima posizione.
2. Confronta 40 con 29 (posizione 8), 50 (posizione 12), 41 (posizione 10) e 37 (posizione 9). Poi $\mathit{lo} = \mathit{hi} = 10$ e restituisce «non trovato» dopo 4 giri.
3. La parte destra ha lunghezza $L - \lfloor L/2 \rfloor - 1 = \lceil L/2 \rceil - 1$, ed è al più $\lfloor L/2 \rfloor$, poiché $\lceil L/2 \rceil \le \lfloor L/2 \rfloor + 1$.
:::

::: answer chk:asy-big-o
1. $2n^3 + 10 n^2 \le 2n^3 + 10 n^3 = 12 n^3$ per $n \ge 1$, quindi $C = 12$ e $n_0 = 1$ funzionano. Con $C = 5/2$, serve $10 n^2 \le \frac{1}{2} n^3$, il che vale per $n \ge 20$.
2. Sì: $2^{n+1} = 2 \cdot 2^n$, quindi $C = 2$ funziona. No: $2^{2n} \le C \, 2^n$ darebbe $2^n \le C$ per ogni $n$ sufficientemente grande, il che è falso.
3. Se $c \, |g(n)| \le |f(n)| \le C \, |g(n)|$ per $n \ge n_0$, allora $\frac{1}{C} |f(n)| \le |g(n)| \le \frac{1}{c} |f(n)|$ per $n \ge n_0$. Quindi $g(n) = \Theta(f(n))$, e il viceversa segue con lo stesso ragionamento con $f$ e $g$ scambiati.
:::

::: answer chk:asy-growth
1. $\log_2 n$, $\sqrt{n}$, $n^2$, $n^{100}$, $(1.01)^n$, $n!$. La Parte 1 della @prop:growth-hierarchy con $c = 1.01$ colloca $n^{100}$ prima di $(1.01)^n$, benché $(1.01)^n$ sia più piccolo per ogni $n$ da 2 fino a circa $10^5$.
2. Un secondo corrisponde a $10^9$ passi. Quindi $n^2 \le 10^9$ dà $n \le 31\,622$, e $2^n \le 10^9$ dà $n \le 29$.
3. Per $n = 1$: $0.693 \le 1 \le 1$. Per $n = 2$: $1.099 \le 1.5 \le 1.693$. Per $n = 3$: $1.386 \le 1.833 \le 2.099$.
:::

::: answer chk:asy-sorting
1. Le inversioni sono le coppie $(3, 1)$, $(3, 2)$ e $(5, 4)$, quindi $I = 3$. L'ordinamento per inserimento esegue $1 + 2 + 1 + 2 = 6$ confronti, tra $I = 3$ e $I + n - 1 = 7$.
2. Sulle liste ordinate, $a_0 \le a_1 \le \dots \le a_{n-1}$, poiché queste sono le liste senza inversioni. Ogni passaggio esegue un confronto, quindi ci sono $n - 1$ confronti.
3. Il risultato è $1, 2, 3, 4, 9, 10, 12$. I confronti sono $1 : 2$, $4 : 2$, $4 : 3$, $4 : 10$ e $9 : 10$, quindi 5 confronti. Poi la prima lista si esaurisce e $10, 12$ seguono senza confronti.
:::

::: answer chk:asy-master
1. $a = 4 = 2^2$: $\Theta(n^2 \log n)$. $a = 8 > 2^2$: $\Theta(n^{\log_2 8}) = \Theta(n^3)$. $a = 1 < 2^1$: $\Theta(n)$.
2. I livelli più profondi. Il lavoro $c \, n^d r^j$ del livello $j$ cresce con $j$, quindi il livello $k - 1$ svolge il lavoro maggiore tra i livelli interni, e le $a^k$ foglie svolgono un lavoro dello stesso ordine.
3. $T(n) = 9 T(n/3) + c n^2$ ha $a = 9 = 3^2 = b^d$, quindi il tempo di esecuzione è $\Theta(n^2 \log n)$.
:::

::: answer chk:asy-dijkstra
1. Ora, concludendo $b$, ottieni $D(c) = 1 + 4 = 5$. L'algoritmo conclude $s$ (0), $b$ (1), $a$ (3), $c$ (5), $d$ (7), $t$ (10), nello stesso ordine di prima. Le distanze di $c$, $d$ e $t$ diminuiscono di 3, mentre $D(a) = 3$ non cambia.
2. La riga 4 esamina solo gli archi $uv$ con $v \notin F$. Per il @thm:dijkstra-correct il valore è già corretto, quindi non può esistere un valore più piccolo.
3. Nell'ordine della distanza da $s$, livello per livello, come fa la visita in ampiezza. All'interno di un singolo livello l'ordine dipende da come l'algoritmo risolve i casi di parità.
:::

::: answer chk:asy-beyond
1. $6! = 720$ e $2^9 = 512 < 720 \le 1024 = 2^{10}$, quindi la stima è 10. L'ordinamento per fusione effettua al massimo $6 \cdot 3 - 8 + 1 = 11$ confronti, uno in più della stima. Il metodo di Ford e Johnson ne richiede 10.
2. L'ordinamento per fusione confronta il secondo e il terzo elemento, poi fonde il primo elemento con la coppia ordinata, con 1 o 2 confronti in più. L'albero ha altezza 3 e 6 foglie a profondità 2 e 3.
3. È in P: per la @prop:tree-forest-edges, un grafo ha un ciclo esattamente quando $m > n - c$, e la visita in ampiezza determina il numero $c$ di componenti connesse in $O(n + m)$ passi. Quindi è anche in NP. Un certificato è un ciclo: verifica che i suoi vertici siano distinti e che vertici consecutivi siano adiacenti.
:::

## Esercizi

::: solution exr:asy-order
L'ordine è
$$ (\log_2 n)^{10}, \quad 10^6 n, \quad n \log_2 n, \quad n^{3/2}, \quad \frac{n^2}{\log_2 n}, \quad 2^{n/2}, \quad 3^n, \quad n! . $$
Ogni rapporto tra una funzione e la successiva tende a 0. Per cominciare, $(\log_2 n)^{10}/(10^6 n) \to 0$ per la parte 3 della @prop:growth-hierarchy. Poi, $10^6 n / (n \log_2 n) = 10^6 / \log_2 n \to 0$. Sia $n \log_2 n / n^{3/2}$ sia $n^{3/2} / (n^2 / \log_2 n)$ valgono $\log_2 n / \sqrt{n}$, che tende a 0 per l'osservazione dopo la @prop:growth-hierarchy con $\varepsilon = 1/2$. Poi $(n^2/\log_2 n) / 2^{n/2} \le n^2 / (\sqrt{2})^n \to 0$ per la parte 1 con $c = \sqrt{2}$. Poi, $2^{n/2} / 3^n = (\sqrt{2}/3)^n \le 2^{-n} \to 0$. Infine, $3^n / n! \to 0$ per la parte 2. La costante $10^6$ non cambia la posizione di $10^6 n$ (regola 1 del @thm:big-o-rules), anche se $10^6 n$ è maggiore di $n \log_2 n$ fino a $n = 2^{10^6}$.
:::

::: solution exr:asy-constants
1. Per $n \ge 1$, $|5n^3 - 2n^2 + 100| \le 5n^3 + 2n^3 + 100 n^3 = 107 n^3$, quindi $C = 107$ e $n_0 = 1$.
2. Per $n \ge 20$, $10 n \le n^2/2$, quindi $n^2 - 10 n \ge n^2/2$. Prendi $c = 1/2$ e $n_0 = 20$.
3. Sia $4^j \le n < 4^{j+1}$ con $j \ge 3$. Allora $\log_2 n < 2j + 2$ e $\sqrt{n} \ge 2^j$. Per induzione su $j$, $2j + 2 \le 2^j$ per $j \ge 3$: vale per $j = 3$ ($8 \le 8$), e $2j + 2 \le 2^j$ dà $2(j+1) + 2 \le 2^j + 2 \le 2^{j+1}$. Quindi $\log_2 n \le \sqrt{n}$ per $n \ge 64$. Allora $\sqrt{n} + \log_2 n \le 2 \sqrt{n}$, quindi $C = 2$ e $n_0 = 64$.
4. Per $n \ge 1$, $n^5 \le (n + 1)^5 \le (2n)^5 = 32 n^5$. Prendi $c = 1$, $C = 32$ e $n_0 = 1$.
5. $2^{n+10} = 1024 \cdot 2^n$, quindi $C = 1024$. Se $4^n \le C \, 2^n$ per $n \ge n_0$, allora $2^n \le C$ per tutti questi $n$, il che è falso.
:::

::: solution exr:asy-count-loops
(a) Il conteggio è $\sum_{i=1}^{n} \sum_{j=1}^{i} j = \sum_{i=1}^{n} \frac{i(i+1)}{2} = \frac{n(n+1)(n+2)}{6}$, quindi $\Theta(n^3)$ per il @cor:asy-polynomial. L'ultima uguaglianza segue per induzione su $n$.

(b) Dopo $t$ passaggi, $m = \lfloor n / 2^t \rfloor$, poiché dimezzare e arrotondare per difetto due volte equivale a dividere per 4 e arrotondare per difetto. Il ciclo si ferma al primo $t$ tale che $\lfloor n / 2^t \rfloor \le 1$, cioè $n < 2^{t+1}$. Per $n \ge 1$ si ha $t = \lfloor \log_2 n \rfloor$. Quindi il conteggio è $\lfloor \log_2 n \rfloor = \Theta(\log n)$.

(c) Per un $i$ fissato, dopo $t$ passaggi si ha $j = 2^t$, e il ciclo si ferma al primo $t$ tale che $2^t \ge i$. Quindi il conteggio interno è $\lceil \log_2 i \rceil$, e il totale è $\sum_{i=1}^{n} \lceil \log_2 i \rceil$. Ciascun termine è al più $\log_2 n + 1$, quindi il totale è al più $n (\log_2 n + 1) = O(n \log n)$. Per la stima dal basso, considera i termini con $i \ge n/2$: ce ne sono almeno $n/2$, ciascuno almeno $\log_2 (n/2) = \log_2 n - 1$. Quindi il totale è almeno $\frac{n}{2} (\log_2 n - 1) \ge \frac{n}{4} \log_2 n$ per $n \ge 4$.
:::

::: solution exr:asy-dijkstra-run
All'inizio $D(s) = 0$. Concludendo $s$ ottieni $D(a) = 7$, $D(b) = 2$, $D(c) = 6$, tutti con $P = s$. Concludendo $b$ (2) si abbassa $D(a)$ a $2 + 3 = 5$ con $P(a) = b$; per $c$, $2 + 4 = 6$ non è minore, quindi $D(c) = 6$ resta invariato. Concludendo $a$ (5) ottieni $D(d) = 5 + 2 = 7$ con $P(d) = a$. Concludendo $c$ (6) resta $D(d) = 7$, poiché $6 + 5 = 11$. Infine $d$ viene concluso con 7.

| vertice | $s$ | $b$ | $a$ | $c$ | $d$ |
| --- | --- | --- | --- | --- | --- |
| $D$ | 0 | 2 | 5 | 6 | 7 |
| $P$ | | $s$ | $b$ | $s$ | $a$ |

L'albero dei cammini minimi ha gli archi $sb$, $ba$, $sc$ e $ad$.
:::

::: solution exr:asy-big-o-rules
Sia $|f_1(n)| \le C_1 |g_1(n)|$ per $n \ge n_1$, e sia $|f_2(n)| \le C_2 |g_2(n)|$ per $n \ge n_2$. Sia $N = \max(n_1, n_2)$.

1. $|a f_1(n)| \le (|a| + 1) C_1 |g_1(n)|$ per $n \ge n_1$. Usiamo $|a| + 1$ e non $|a|$, poiché la costante deve essere positiva.
2. Per la disuguaglianza triangolare, $|f_1(n) + f_2(n)| \le C_1 |g_1(n)| + C_2 |g_2(n)| \le \max(C_1, C_2) (|g_1(n)| + |g_2(n)|)$ per $n \ge N$. Se inoltre $|g_1(n)| \le |g_2(n)|$, il secondo membro è al più $2 \max(C_1, C_2) |g_2(n)|$.
3. $|f_1(n) f_2(n)| \le C_1 C_2 |g_1(n) g_2(n)|$ per $n \ge N$.
4. Sia $|g_1(n)| \le C_3 |h(n)|$ per $n \ge n_3$. Allora $|f_1(n)| \le C_1 C_3 |h(n)|$ per $n \ge \max(n_1, n_3)$.
5. $\bigl| \sum_{k=1}^{n} u(k) \bigr| \le \sum_{k=1}^{n} |u(k)| \le C \sum_{k=1}^{n} v(k)$ per ogni $n \ge 1$, e il secondo membro è non negativo.
:::

::: solution exr:asy-binary-cost
1. Se $x < a_0$, allora $a_{\mathit{mid}} > x$ in ogni giro, quindi ogni giro pone $\mathit{hi} = \mathit{mid}$ e la nuova lunghezza è quella della parte sinistra, $\lfloor L/2 \rfloor$. Le lunghezze sono quindi $n, \lfloor n/2 \rfloor, \lfloor n/4 \rfloor, \dots$ e il giro $t + 1$ ha luogo esattamente quando $\lfloor n / 2^t \rfloor \ge 1$, cioè $2^t \le n$. Si tratta dei giri per $t = 0, 1, \dots, \lfloor \log_2 n \rfloor$, quindi ci sono $\lfloor \log_2 n \rfloor + 1$ giri. Per la @prop:asy-binary-search, $R(n) = \lfloor \log_2 n \rfloor + 1$.
2. Se $L = 2^j - 1$ con $j \ge 1$, allora $h = \lfloor L/2 \rfloor = 2^{j-1} - 1$ e anche la parte destra ha lunghezza $L - h - 1 = 2^{j-1} - 1$. Una ricerca di un numero non presente nell'elenco non termina mai in anticipo. Le lunghezze sono quindi $2^k - 1, 2^{k-1} - 1, \dots, 1, 0$ e la ricerca richiede esattamente $k$ giri.
3. Le lunghezze sono $16, 7, 3, 1, 0$, quindi 4 giri, uno in meno rispetto al caso $x < a_0$. Per una lunghezza pari $L$, la parte destra ha lunghezza $L/2 - 1$, una in meno della parte sinistra, poiché il centro viene scelto a destra del centro esatto.
:::

::: solution exr:asy-insertion-invariant
Prima del primo test, $j = i$, la prima parte è $a_0, \dots, a_{i-1} = b_0, \dots, b_{i-1}$ e la seconda parte è vuota. Supponi che l'invariante valga e che il test riesca, quindi $j > 0$ e $a_{j-1} = b_{j-1} > x$. La riga 4 scrive $b_{j-1}$ nella posizione $j$ e diminuisce $j$ di 1. Con il nuovo valore $j' = j - 1$, le posizioni $0, \dots, j' - 1$ restano invariate e contengono $b_0, \dots, b_{j'-1}$. Le posizioni $j' + 1, \dots, i$ contengono $b_{j'}, b_{j'+1}, \dots, b_{i-1}$ e $b_{j'} > x$ per il test, quindi l'invariante vale di nuovo.

Il ciclo si ferma, poiché $j$ diminuisce di 1 a ogni passaggio e il test fallisce per $j = 0$. Quando si ferma, $j = 0$ oppure $a_{j-1} = b_{j-1} \le x$. Nel secondo caso, tutti i valori $b_0 \le \dots \le b_{j-1}$ sono al più $x$, poiché i $b$ sono in ordine. La riga 5 colloca $x$ in posizione $j$, quindi la lista $a_0, \dots, a_i$ diventa $b_0, \dots, b_{j-1}, x, b_j, \dots, b_{i-1}$. È ordinata, poiché $b_{j-1} \le x < b_j$, e contiene gli elementi precedenti e $x$.
:::

::: solution exr:asy-merge-proof
L'invariante del ciclo è: l'output è formato da $x_0, \dots, x_{i-1}$ e $y_0, \dots, y_{j-1}$, è ordinato e il suo ultimo elemento è al più $x_i$ (se $i < p$) e al più $y_j$ (se $j < q$). Vale all'inizio, con un output vuoto. Supponi che $x_i \le y_j$, quindi l'algoritmo aggiunge $x_i$. L'output resta ordinato, poiché il suo ultimo elemento era al più $x_i$. Il nuovo ultimo elemento $x_i$ è al più $x_{i+1}$, poiché $x$ è ordinato, e al più $y_j$. Il caso $x_i > y_j$ è analogo con i ruoli scambiati. Quando il ciclo si ferma, una delle due liste è esaurita e il resto dell'altra lista è ordinato e inizia con un elemento almeno grande quanto l'ultimo elemento prodotto. Quindi l'output finale è ordinato e contiene tutti i $p + q$ elementi.

Ogni confronto aggiunge un elemento, e l'ultimo elemento viene sempre aggiunto senza un confronto. Quindi ci sono al massimo $p + q - 1$ confronti.
:::

::: solution exr:asy-merge-count
1. Ogni giro del ciclo esegue un confronto e accoda un elemento. Il ciclo si ferma solo quando una delle liste è esaurita, quindi tutti gli elementi di quella lista sono stati accodati nei giri del ciclo e i giri sono stati almeno $\min(p, q)$. Se $p \le q$ e ogni elemento di $x$ è minore di ogni elemento di $y$, il ciclo prende $x_0, \dots, x_{p-1}$ con $p$ confronti e si ferma.
2. Per $n = 2^k$, il livello $j$ dell'albero, contando dal basso con $j = 1, \dots, k$, fonde $n/2^j$ coppie di liste di lunghezza $2^{j-1}$. Ogni fusione esegue almeno $2^{j-1}$ confronti, quindi il livello ne esegue almeno $n/2$. Ci sono $k = \log_2 n$ livelli, quindi almeno $\frac{n}{2} \log_2 n$ confronti. Con la @prop:asy-merge-cost, il conteggio è $\Theta(n \log n)$ per ogni input.
3. Su $1, 3, 2, 4$ le due metà richiedono un confronto ciascuna e fondere $1, 3$ con $2, 4$ richiede 3 confronti: in totale 5. Su $1, 2, 3, 4$ fondere $1, 2$ con $3, 4$ richiede solo 2 confronti: in totale 4.
:::

::: solution exr:asy-harmonic
1. $H_{2n} - H_n = \frac{1}{n+1} + \dots + \frac{1}{2n}$ ha $n$ termini, ciascuno compreso tra $\frac{1}{2n}$ e $\frac{1}{n}$. Quindi la somma è compresa tra $\frac12$ e 1.
2. Se $n \ge 22\,026$, allora $n + 1 > e^{10}$ e $H_n \ge \ln(n + 1) > 10$. Se $n \le 8103$, allora $n < e^9$ e $H_n \le 1 + \ln n < 10$.
3. Per un $k$ fissato, il ciclo interno scorre sui multipli $k, 2k, \dots$ di $k$ fino a $n$, e ce ne sono $\lfloor n/k \rfloor$. Poiché $n/k - 1 < \lfloor n/k \rfloor \le n/k$, il conteggio è compreso tra $n H_n - n$ e $n H_n$. Per la @prop:harmonic-log, $n \ln(n+1) - n \le \text{conteggio} \le n + n \ln n$, quindi il conteggio è $\Theta(n \log n)$. (La stima dal basso $n \ln(n+1) - n \ge \frac{1}{2} n \ln n$ vale per $n \ge e^2$, quindi per $n \ge 8$.)
:::

::: solution exr:asy-master-apply
1. $a = 3 = 3^1$: $\Theta(n \log n)$.
2. $a = 2 > 4^0 = 1$: $\Theta(n^{\log_4 2}) = \Theta(\sqrt{n})$.
3. $b^d = 4^{1/2} = 2 = a$: $\Theta(\sqrt{n} \log n)$. La dimostrazione usa solo $b^{dk} = (b^k)^d$ e la somma geometrica con $r = a/b^d$, che valgono anche per un reale $d \ge 0$.
4. $a = 16 > 4^1$: $\Theta(n^{\log_4 16}) = \Theta(n^2)$.
5. $a = 2 < 2^3$: $\Theta(n^3)$.
6. Il teorema non si applica: l'input si riduce di 1, non per un fattore $b$. Svolgendo la ricorrenza ottieni $T(n) = T(1) + 2 + 3 + \dots + n = T(1) + \frac{n(n+1)}{2} - 1 = \Theta(n^2)$.
:::

::: solution exr:asy-dijkstra-negative
1. I nuovi pesi sono $w(sa) = 4$, $w(sb) = 5$ e $w(ab) = 0$. I cammini minimi sono $s, a$ di lunghezza 4 e $s, a, b$ di lunghezza 4. Nel grafo precedente, tra i cammini, $s, b, a$ di lunghezza 1 è più breve di $s, a$ di lunghezza 2. Quindi il cammino minimo verso $a$ cambia.
2. Sia $w(st) = 3$, $w(sx) = 1$ e $w(xt) = 1$. Il cammino minimo da $s$ a $t$ è $s, x, t$ di lunghezza 2. Aggiungi 2 a ogni peso: ora $s, t$ ha lunghezza 5, mentre $s, x, t$ ha lunghezza 6. Aggiungere una costante favorisce i cammini con pochi archi.
3. Quando $u$ viene concluso, $D(u) \le D(v)$ per ogni $v$ non ancora concluso, per la riga 3. La riga 5 assegna i nuovi valori $D(u) + w(uv) \ge D(u)$. Quindi dopo il passaggio tutti i vertici non ancora conclusi hanno ancora $D \ge D(u)$, e il vertice concluso nel passaggio successivo ha un valore almeno pari a $D(u)$. Per induzione i valori dei vertici conclusi non diminuiscono mai e, per il @thm:dijkstra-correct, sono le distanze.
:::

::: solution exr:asy-growth-proof
1. Scrivi $c = 1 + h$ con $h > 0$. Per il teorema binomiale (@prop:bin-expansion), tutti i termini di $(1 + h)^n$ sono non negativi, quindi $c^n \ge \binom{n}{k+1} h^{k+1}$ per $n \ge k + 1$. Per $n \ge 2k + 2$ ciascuno dei fattori $n, n - 1, \dots, n - k$ di $\binom{n}{k+1} = \frac{n (n-1) \cdots (n-k)}{(k+1)!}$ è almeno $n/2$. Quindi
$$ \frac{n^k}{c^n} \le \frac{n^k \, (k+1)! \, 2^{k+1}}{n^{k+1} \, h^{k+1}} = \frac{D}{n} , \qquad D = \frac{(k+1)! \, 2^{k+1}}{h^{k+1}} . $$
Dato $\delta > 0$, si ha $D/n < \delta$ per $n > D/\delta$. Quindi $n^k / c^n \to 0$.
2. Sia $m$ un intero con $m \ge 2c$. Per $n > m$,
$$ \frac{c^n}{n!} = \frac{c^m}{m!} \cdot \frac{c}{m+1} \cdot \frac{c}{m+2} \cdots \frac{c}{n} \le \frac{c^m}{m!} \Bigl(\frac{1}{2}\Bigr)^{n-m} , $$
e il secondo membro tende a 0. Inoltre $\frac{n!}{n^n} = \frac{1}{n} \cdot \frac{2}{n} \cdots \frac{n}{n} \le \frac{1}{n}$, poiché ogni fattore dopo il primo è al più 1.
3. Sia $m = \lfloor \log_2 n \rfloor$, così che $2^m \le n$ e $\log_2 n < m + 1$. Allora $(\log_2 n)^k / n < (m+1)^k / 2^m$. Per la parte 1 con $c = 2$, e poiché $(m+1)^k \le 2^k m^k$ per $m \ge 1$, il secondo membro tende a 0 al crescere di $m$, e $m$ cresce con $n$.

Per la lista: $\log_2 n / n \to 0$ è la parte 3 con $k = 1$. Poi $n / (n \log_2 n) = 1/\log_2 n \to 0$, poiché $\log_2 n > 1/\delta$ per $n > 2^{1/\delta}$. Quindi $n \log_2 n / n^2 = \log_2 n / n \to 0$ ancora per la parte 3, e $n^2 / n^3 = 1/n \to 0$. La parte 1 con $c = 2$ mette $n^3$ prima di $2^n$. Poiché $(2/3)^n \le n / (3/2)^n$, la parte 1 con $c = 3/2$ mette $2^n$ prima di $3^n$. La parte 2 con $c = 3$ mette $3^n$ prima di $n!$, e $n!/n^n \to 0$ chiude la lista.
:::

::: solution exr:asy-master-all-n
Sia $g$ la funzione della conclusione: $n^d$, oppure $n^d \log_b n$, oppure $a^{\log_b n}$. Ciascuna di queste è non decrescente e moltiplicare $n$ per $b$ moltiplica $g(n)$ al più per una costante $M$: per $b^d$, al più per $2 b^d$ per $n \ge b$, oppure per $a$. Sia $b^k \le n < b^{k+1}$ con $k \ge 1$. Il teorema dà $c_1$ e $C_1$ con $c_1 g(b^j) \le T(b^j) \le C_1 g(b^j)$ per ogni $j \ge 1$. Allora
$$ T(n) \le T(b^{k+1}) \le C_1 \, g(b^{k+1}) \le C_1 M \, g(b^k) \le C_1 M \, g(n) , $$
e allo stesso modo $T(n) \ge T(b^k) \ge c_1 g(b^k) \ge (c_1/M) \, g(b^{k+1}) \ge (c_1/M) \, g(n)$.
:::

::: solution exr:asy-dijkstra-invariant
Per prima cosa, (I3) vale dopo il passaggio. Sia $v \notin F \cup \{u\}$ e sia $W$ una $(F \cup \{u\})$-passeggiata minima da $s$ a $v$. Se $W$ non passa per $u$, è una $F$-passeggiata e la sua lunghezza è almeno il vecchio $D(v)$. Se il vertice che precede $v$ su $W$ è $u$, la sua lunghezza è almeno $d_w(s, u) + w(uv) = D(u) + w(uv)$. Se $W$ passa per $u$ prima, allora il vertice $x$ che precede $v$ appartiene a $F$. Sostituisci la parte di $W$ fino a $x$ con un cammino minimo da $s$ a $x$. Per (I1) e (I2), applicate quando $x$ è stato concluso, esiste un cammino così che segue $P$ tra i vertici conclusi prima di $x$. La nuova passeggiata non è più lunga ed evita $u$, quindi la sua lunghezza è di nuovo almeno il vecchio $D(v)$. Quindi la lunghezza minima di una $(F \cup \{u\})$-passeggiata verso $v$ è il minimo tra il vecchio $D(v)$ e $D(u) + w(uv)$, ed è il nuovo $D(v)$ dopo le righe 4 e 5. La riga 5 conserva anche (I1).

Il ciclo viene eseguito al massimo una volta per ogni vertice, quindi si ferma. Allora $D(v) = d_w(s, v)$ per $v \in F$, per (I2). Sia $v \notin F$. Allora $D(v) = \infty$ per la condizione della riga 2. Se qualche passeggiata conducesse da $s$ a $v$, il suo primo vertice $y$ fuori da $F$ avrebbe $D(y) < \infty$ per (I3), e il ciclo non si sarebbe fermato. Quindi $d_w(s, v) = \infty = D(v)$. Infine, per (I1) i valori $D(P(v)), D(P(P(v))), \dots$ decrescono, o restano gli stessi lungo archi di peso 0, e ogni passo $P$ porta a un vertice concluso prima. Quindi la passeggiata che risale lungo $P$ raggiunge $s$ senza ripetere un vertice. La sua lunghezza è $D(v) = d_w(s, v)$, quindi è un cammino minimo.
:::

::: solution exr:asy-timing
I numeri dipendono dal computer. Il nostro server ha prodotto i tempi della @fig:timing-plot.

1. Gli esponenti ottenuti dovrebbero essere vicini a 2 e a 1. Le esecuzioni brevi sono le più disturbate, quindi i valori più grandi di $n$ decidono le pendenze.
2. Da 3,89 secondi per $n = 128\,000$, la crescita $n^2$ prevede $3.89 \cdot (10^6 / 128\,000)^2 \approx 237$ secondi, circa 4 minuti. Noi abbiamo misurato 414 secondi. Un milione di numeri occupa 8 megabyte, più della memoria cache, veloce, del processore, quindi ogni passo legge da una memoria più lenta; inoltre altri programmi usano la macchina. Il numero di passi è corretto, ma il tempo per passo non è costante.
3. Su una lista ordinata l'ordinamento per inserimento esegue $n - 1$ confronti e nessuno spostamento, quindi è più veloce dell'ordinamento per fusione. Su una lista in ordine decrescente esegue $\binom{n}{2}$ confronti, circa il doppio di $n^2/4$ di una lista casuale, e richiede circa il doppio del tempo. L'ordinamento per fusione cambia poco: in entrambe le liste ogni fusione si ferma dopo $\min(p, q)$ confronti, circa la metà del suo conteggio su una lista casuale.
:::

::: solution exr:asy-lean
I due fatti della libreria danno le due parti:

```lean
example (l : List ℕ) :
    (l.mergeSort fun x y => decide (x ≤ y)).SortedLE ∧
    (l.mergeSort fun x y => decide (x ≤ y)).Perm l :=
  ⟨List.sortedLE_mergeSort, List.mergeSort_perm l _⟩
```

La valutazione dà `[1, 2, 3, 4, 5, 6]`. `List.sortedLE_mergeSort` afferma che il risultato è ordinato e `List.mergeSort_perm` afferma che il risultato è una permutazione di `l`, cioè che ha gli stessi elementi, ciascuno quante volte compare in `l`. Insieme formano il @thm:merge-sort-correct per liste di numeri naturali.
:::

::: hint exr:asy-master-general
Siano $T_1$ e $T_2$ con la stessa condizione iniziale $T(1)$ e con le ricorrenze contenenti $c_1 n^d$ e $c_2 n^d$. Dimostra che $T_1(b^k) \le T(b^k) \le T_2(b^k)$ per induzione su $k$, usando $a \ge 1$. Applica poi il @thm:master-theorem a $T_1$ e $T_2$; la dimostrazione funziona per un reale $d \ge 0$, come nell'@exr:asy-master-apply. Entrambi danno lo stesso ordine di crescita, quindi lo ha anche $T$.
:::

::: hint exr:asy-sorting-average
1. Per un singolo vertice, $N = 1$ e $S = 0$. Se la radice ha un solo figlio, il sottoalbero del figlio ha le stesse foglie, ciascuna un livello più in alto, e meno vertici. Altrimenti $S = S_1 + S_2 + N \ge N_1 \log_2 N_1 + N_2 \log_2 N_2 + N \ge N \log_2 (N/2) + N = N \log_2 N$.
2. Ordini di input diversi raggiungono foglie diverse. Togli le foglie che nessun input raggiunge e sostituisci ogni vertice con un solo figlio con il suo figlio; questo non aumenta le profondità delle $n!$ foglie che restano. Il numero medio di confronti è $S / n! \ge \log_2 n!$.
3. Due ordini richiedono 2 confronti e quattro ne richiedono 3, quindi la media è $16/6 = 8/3 \approx 2.67$.
:::

::: hint exr:asy-akra-bazzi
1. $a \, b^{-p} = 1$ dà $p = \log_b a$. L'integrale di $u^{d - p - 1}$ da 1 a $n$ è limitato se $d < p$, è $\ln n$ se $d = p$ ed è $\Theta(n^{d-p})$ se $d > p$.
2. $\frac13 + \frac23 = 1$, quindi $p = 1$ e $\int_1^n u / u^2 \, du = \ln n$. Quindi $T(n) = \Theta(n (1 + \ln n)) = \Theta(n \log n)$.
3. I valori $T(1), \dots, T(7)$ sono $1, 1, 5, 10, 16, 17, 24$ e $C = 3$ funziona per $2 \le n \le 7$. Per $n \ge 8$, sia $m = \lfloor n/3 \rfloor$. Sia $\log_2 m$ sia $\log_2(n - m)$ sono al più $\log_2 n - \log_2 \frac43$, quindi $T(n) \le C n \log_2 n - C n \log_2 \frac43 + n$. Questo è al più $C n \log_2 n$ quando $C \log_2 \frac43 \ge 1$, cioè $C \ge 2.41$.
4. Le dimensioni a un livello hanno somma al più $n$. Il ramo più breve termina dopo circa $\log_3 n$ livelli e quello più lungo dopo circa $\log_{3/2} n$. Quindi il totale è compreso tra circa $n \log_3 n$ e $n \log_{3/2} n$.
:::
