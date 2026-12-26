---
title: Il teorema di Sharkovskii
source: content/N10-dynamical-systems/07-logistic-family/03-logi-sharkovskii.md
source_hash: "61c5c4ad"
translator: agent
reviewed_by: ""
---

La famiglia logistica mostra i suoi periodi in un ordine curioso. I periodi $1, 2, 4, 8, \ldots$ vengono prima, nella cascata, e solo oltre $\mu_\infty$ compaiono gli altri periodi, con il periodo $3$ per ultimo a $1 + \sqrt8$. Sharkovskii scoprì nel 1964 che non è un caso particolare della famiglia. Per ogni applicazione continua di un intervallo, certi periodi ne impongono altri, secondo un ordine fisso dei numeri positivi [@sharkovskii1964]. Lo strumento della dimostrazione è il teorema dei valori intermedi, applicato a intervalli che si coprono a vicenda.

## L'ordine di Sharkovskii

::: definition def:logi-sharkovskii-order (Ordine di Sharkovskii)
L'**ordine di Sharkovskii** $\triangleright$ dei numeri interi positivi elenca i numeri dispari a partire da $3$, poi i loro doppi, poi i loro quadrupli, e così via, e infine le potenze di $2$ in ordine decrescente:
$$ 3 \triangleright 5 \triangleright 7 \triangleright \cdots \triangleright 2 \cdot 3 \triangleright 2 \cdot 5 \triangleright \cdots \triangleright 2^2 \cdot 3 \triangleright 2^2 \cdot 5 \triangleright \cdots \triangleright 2^3 \triangleright 2^2 \triangleright 2 \triangleright 1 . $$ {#eq:logi-sharkovskii}
:::

Ogni numero positivo ha la forma $n = 2^a m$ con $m$ dispari, e compare una e una sola volta: nella riga $a$ se $m > 1$, e nell'ultima riga delle potenze di $2$ se $m = 1$. Nell'ordine, $3$ è il primo numero e $1$ è l'ultimo. Non c'è una prima potenza di $2$: ogni potenza di $2$ è preceduta da una più grande. La @fig:logi-sharkovskii rappresenta l'ordine.

::: figure fig:logi-sharkovskii {fig=n10-logi-sharkovskii panels=1 width=0.9}
L'ordine di Sharkovskii (@eq:logi-sharkovskii), letto riga per riga: i numeri dispari a partire da $3$, i loro doppi, $4$ volte i numeri dispari, e così via, e per ultimo le potenze di $2$, in ordine decrescente. Un periodo di un'applicazione continua di un intervallo impone ogni periodo che lo segue.
:::

::: theorem thm:logi-sharkovskii (Teorema di Sharkovskii)
Sia $f$ un'applicazione continua di un intervallo $I$ in se stesso. Se $f$ ha un punto di periodo minimo $n$ e $n \triangleright k$, allora $f$ ha un punto di periodo minimo $k$.
:::

I periodi di $f$ formano quindi una coda dell'ordine: con ogni periodo, tutti quelli successivi. Un'applicazione con un $2$-ciclo ha un punto fisso, un'applicazione con un $4$-ciclo ha un $2$-ciclo, e un'applicazione con un $3$-ciclo ha cicli di ogni periodo. Un'applicazione con un ciclo di un periodo che non è una potenza di $2$ ha cicli di infiniti periodi. Le applicazioni logistiche prima di $\mu_\infty$ hanno solo i periodi $1, 2, \ldots, 2^n$, la coda di $2^n$.

## Intervalli che si coprono a vicenda

Sia $f$ continua. Per intervalli chiusi e limitati $K$ e $L$ diciamo che $K$ *copre* $L$, e scriviamo $K \to L$, se $f(K) \supseteq L$. Un punto conta come un intervallo degenere.

::: proposition prop:logi-covering (Intervalli che si coprono)
Sia $f$ un'applicazione continua di un intervallo in se stesso, e siano $K$ e $L$ intervalli chiusi e limitati contenuti in quell'intervallo.

1. Se $K \to K$, allora $f$ ha un punto fisso in $K$.
2. Se $K \to L$, allora esiste un intervallo chiuso $K' \subseteq K$ con $f(K') = L$.
3. Se $K_0 \to K_1 \to \cdots \to K_{n-1} \to K_0$, allora esiste un punto $x \in K_0$ con $f^n(x) = x$ e $f^j(x) \in K_j$ per $0 \le j < n$.
:::

::: proof
1. Sia $K = [a, b]$. Poiché $f(K) \supseteq K$, esistono $u, v \in K$ con $f(u) = a \le u$ e $f(v) = b \ge v$. La funzione $f(x) - x$ è $\le 0$ in $u$ e $\ge 0$ in $v$, quindi per il teorema dei valori intermedi (@thm:intermediate-value) si annulla tra $u$ e $v$.

2. Sia $L = [c, d]$, con $c < d$; per un punto degenere l'affermazione è ovvia. Scegli $u, v \in K$ con $f(u) = c$ e $f(v) = d$, e supponi $u < v$; il caso $u > v$ è speculare. Sia $v'$ il più piccolo $x \in [u, v]$ con $f(x) = d$, e $u'$ il più grande $x \in [u, v']$ con $f(x) = c$. Esistono tutti e due, poiché questi insiemi sono chiusi e non vuoti. Se qualche $x \in (u', v')$ avesse $f(x) > d$, allora $f$ assumerebbe il valore $d$ fra $u'$ e $x$, prima di $v'$. Se qualche $x$ avesse $f(x) < c$, allora $f$ assumerebbe il valore $c$ fra $x$ e $v'$, dopo $u'$. Quindi $f([u', v']) \subseteq [c, d]$, e l'uguaglianza vale per il teorema dei valori intermedi (@thm:intermediate-value). Poni $K' = [u', v']$.

3. Ragiona a ritroso. Per la parte 2 esiste un intervallo chiuso $L_{n-1} \subseteq K_{n-1}$ con $f(L_{n-1}) = K_0$. Poiché $K_{n-2} \to K_{n-1} \supseteq L_{n-1}$, esiste $L_{n-2} \subseteq K_{n-2}$ con $f(L_{n-2}) = L_{n-1}$. Se continui così, trovi intervalli chiusi $L_j \subseteq K_j$ con $f(L_j) = L_{j+1}$ per $j < n - 1$. Allora $f^j(L_0) = L_j \subseteq K_j$ e $f^n(L_0) = K_0 \supseteq L_0$. La parte 1, applicata a $f^n$ e $L_0$, dà il punto $x$.
:::

Un insieme finito di intervalli con le frecce $K \to L$ forma un grafo orientato, il grafo di copertura, e la parte 3 trasforma ogni cammino chiuso del grafo in un punto periodico. Il lavoro sta nel dimostrare che il suo periodo minimo è la lunghezza del cammino.

## Il periodo tre implica tutti i periodi

Il primo caso del teorema di Sharkovskii (@thm:logi-sharkovskii) mostra il metodo nella sua forma più semplice.

::: theorem thm:logi-period-three (Il periodo tre implica tutti i periodi)
Sia $f$ un'applicazione continua di un intervallo in se stesso con un punto di periodo minimo $3$. Allora $f$ ha un punto di periodo minimo $n$ per ogni $n \ge 1$.
:::

::: proof
Siano $a < b < c$ i punti del $3$-ciclo. O $f(a) = b$, $f(b) = c$ e $f(c) = a$, oppure $f(a) = c$, $f(c) = b$ e $f(b) = a$. Il secondo caso si riduce al primo con il cambio di variabile $x \mapsto -x$, quindi supponi il primo. Siano $I = [a, b]$ e $J = [b, c]$. Per il teorema dei valori intermedi (@thm:intermediate-value), $f(I)$ contiene $[b, c] = J$, e $f(J)$ contiene $[a, c] = I \cup J$. Quindi
$$ I \to J , \qquad J \to I , \qquad J \to J , $$
il grafo di copertura della @fig:logi-covering. Il cammino $J \to J$ dà un punto fisso. Sia $n \ge 2$ e considera il cammino chiuso
$$ I \to J \to J \to \cdots \to J \to I $$
con $n - 1$ copie di $J$. Per la @prop:logi-covering esiste $x \in I$ con $f^n(x) = x$ e $f^j(x) \in J$ per $1 \le j \le n - 1$. Supponi che $x$ abbia periodo minimo $k < n$. Allora $x = f^k(x)$ appartiene a $J$, quindi $x \in I \cap J = \{ b \}$, e $k = 3$ è il periodo minimo di $b$. Allora $n \ge 6$, e $f^2(x) = a$ dovrebbe stare in $J$, e questo è falso. Quindi $x$ ha periodo minimo $n$.
:::

::: figure fig:logi-covering {fig=n10-logi-covering panels=2 width=1.0}
Il grafo di copertura di un $3$-ciclo. (a) L'applicazione logistica con $\mu = 3.8319$, dove $\frac12$ appartiene a un $3$-ciclo $a < b = \frac12 < c$ con $f(a) = b$, $f(b) = c$ e $f(c) = a$, con la diagonale (tratteggiata). Le parentesi graffe indicano $I = [a, b]$ e $J = [b, c]$. (b) Il grafo di copertura: $I \to J$, $J \to I$ e $J \to J$. I suoi cammini chiusi danno punti di ogni periodo.
:::

L'applicazione logistica $f_4$ ha un $3$-ciclo. L'applicazione a tenda $T$ del Capitolo 1 ha il $3$-ciclo $\frac27 \mapsto \frac47 \mapsto \frac67 \mapsto \frac27$, e la coniugazione della @prop:orb-tent-logistic lo trasporta nel $3$-ciclo $\sin^2 \frac{\pi}{7} = 0.1883$, $\sin^2 \frac{2\pi}{7} = 0.6113$, $\sin^2 \frac{3\pi}{7} = 0.9505$ di $f_4$. Quindi $f_4$ ha ogni periodo, come sapevamo dal Capitolo 1.

## La dimostrazione del teorema di Sharkovskii

Il teorema generale richiede più conti, e noi ne diamo solo lo schema. Il primo passo è un calcolo con le iterate di $f$.

::: lemma lem:logi-iterate-period (Periodi di un'iterata)
Sia $x$ di periodo minimo $r$ rispetto a $f$, e sia $s \ge 1$. Allora $x$ ha periodo minimo $r / \gcd(r, s)$ rispetto a $f^s$.
:::

::: proof
Per il lemma sul periodo minimo (@lem:orb-prime-period), $(f^s)^j(x) = x$ se e solo se $r$ divide $sj$, cioè quando $r / \gcd(r, s)$ divide $j$.
:::

Ogni ciclo impone un punto fisso: se $x_1 < \cdots < x_n$ è un ciclo, l'intervallo $K = [x_1, x_n]$ soddisfa $f(K) \supseteq K$, e la @prop:logi-covering dà un punto fisso. Il resto della dimostrazione lavora con gli intervalli fra punti consecutivi di un ciclo.

::: proof (Traccia della dimostrazione del @thm:logi-sharkovskii)
*Il caso dispari.* Sia $m \ge 3$ dispari e supponi che $f$ abbia un punto di periodo minimo $m$. Possiamo supporre che $m$ sia il più piccolo periodo minimo dispari maggiore di $1$, poiché un periodo minimo più piccolo compare prima nell'ordine. Sia $x_1 < \cdots < x_m$ il ciclo e considera il grafo di copertura degli $m - 1$ intervalli $[x_i, x_{i+1}]$. Sia $j$ l'indice più grande tale che $f(x_j) > x_j$. Allora $f(x_j) \ge x_{j+1}$ e $f(x_{j+1}) \le x_j$, quindi l'intervallo $I_1 = [x_j, x_{j+1}]$ copre se stesso. Si mostra che il grafo contiene un cammino chiuso $I_1 \to I_2 \to \cdots \to I_{m-1} \to I_1$ che attraversa tutti gli intervalli, e che $I_{m-1}$ copre ogni $I_j$ con $j$ dispari; un cammino più breve darebbe un periodo dispari minore di $m$. Per $k > m$, il cammino che percorre $k - m + 1$ volte la freccia $I_1 \to I_1$ e poi passa per $I_2, \ldots, I_{m-1}$ dà il periodo minimo $k$. Per un $k$ pari minore di $m$, il cammino $I_{m-1} \to I_{m-k} \to I_{m-k+1} \to \cdots \to I_{m-1}$ dà il periodo minimo $k$. Come nella dimostrazione del @thm:logi-period-three, resta da mostrare che il punto periodico dato da un cammino chiuso ha come periodo minimo la lunghezza del cammino.

*Le potenze di $2$.* Un ragionamento analogo con il grafo di copertura mostra che un ciclo di periodo minimo $n \ge 2$ impone un ciclo di periodo minimo $2$. Supponi che $f$ abbia un punto di periodo minimo $n$, e sia $n \triangleright 2^b$ con $b \ge 1$. Per il lemma sulle iterate (@lem:logi-iterate-period) il punto ha periodo minimo maggiore di $1$ rispetto a $g = f^{2^{b-1}}$, quindi $g$ ha un punto di periodo minimo $2$. Ancora per il lemma sulle iterate (@lem:logi-iterate-period), questo punto ha periodo minimo $2^b$ rispetto a $f$.

*Il caso generale.* Sia $n = 2^a m$ con $m > 1$ dispari, e sia $k = 2^b m'$ con $n \triangleright k$ e $m' > 1$ dispari, in modo che $b > a$, oppure $b = a$ e $m' > m$. Rispetto a $f^{2^a}$ il punto ha periodo minimo dispari $m$, e il caso dispari dà un punto di periodo minimo $2^{b-a} m'$ rispetto a $f^{2^a}$. Il lemma sulle iterate (@lem:logi-iterate-period) mostra che il suo periodo minimo rispetto a $f$ è $2^b m'$ quando $b > a$. Quando $b = a$, il periodo rispetto a $f$ è $2^c m'$ per un certo $c \le a$, e un'induzione su $a$, che passa da $f$ a $f^2$, risolve questo caso. L'@exr:logi-sharkovskii-full completa i dettagli.
:::

## Ogni coda si realizza

Sharkovskii dimostrò anche il viceversa: per ogni $n$ esiste un'applicazione i cui periodi sono esattamente $n$ e i numeri che seguono $n$ nell'ordine. La costruzione raddoppia i periodi di un'applicazione data. Per una funzione continua $g \colon [0, 1] \to [0, 1]$ sia $D g$ l'applicazione di $[0, 1]$ definita da
$$ D g(x) = \frac23 + \frac{g(3x)}{3} \quad \left( 0 \le x \le \frac13 \right) , \qquad D g(x) = x - \frac23 \quad \left( \frac23 \le x \le 1 \right) , $$ {#eq:logi-doubling}
e affine su $[\frac13, \frac23]$.

::: proposition prop:logi-tails (Raddoppio dei periodi)
Sia $g \colon [0, 1] \to [0, 1]$ continua con insieme dei periodi minimi $S$. Allora $D g$ ha insieme dei periodi minimi $\{ 1 \} \cup 2S$. In particolare l'applicazione $D^a(\mathrm{id})$ ha periodi minimi $1, 2, \ldots, 2^a$. Se $g$ ha esattamente i periodi minimi della coda di un numero dispari $m$, allora $D^a g$ ha esattamente i periodi minimi della coda di $2^a m$.
:::

::: proof
Poni $F = D g$. L'applicazione $F$ manda $[0, \frac13]$ in $[\frac23, 1]$ e $[\frac23, 1]$ su $[0, \frac13]$, e per $x \in [0, \frac13]$
$$ F^2(x) = \frac{g(3x)}{3} . $$
Quindi l'applicazione $h(x) = 3x$ coniuga $F^2$ su $[0, \frac13]$ con $g$ su $[0, 1]$. Sul terzo centrale, $F$ decresce linearmente da $F(\frac13) \ge \frac23$ a $F(\frac23) = 0$, con pendenza al più $-2$. Lì ha un punto fisso $z$, e ogni altro punto del terzo centrale prima o poi ne esce, poiché la distanza da $z$ almeno raddoppia a ogni passo. Un'orbita che entra nei terzi esterni ci resta e passa dall'uno all'altro. Quindi ogni punto periodico diverso da $z$ sta nei terzi esterni e ha periodo minimo pari $2k$. Un punto $x \in [0, \frac13]$ ha periodo minimo $2k$ rispetto a $F$ se e solo se $3x$ ha periodo minimo $k$ rispetto a $g$. I punti di $[\frac23, 1]$ sono immagini di punti di $[0, \frac13]$. Questo dimostra la prima affermazione.

L'identità ha periodi minimi $\{ 1 \}$, e l'induzione dà $1, 2, \ldots, 2^a$ per $D^a(\mathrm{id})$. Supponi che i periodi minimi di $g$ siano la coda del numero dispari $m$: i numeri dispari $m' \ge m$, tutti i numeri $2^b m'$ con $b \ge 1$ e $m' > 1$ dispari, e tutte le potenze di $2$. Allora $D^a g$ ha periodi minimi $1, 2, \ldots, 2^{a-1}$ insieme a $2^a$ volte questi, che è la coda di $2^a m$.
:::

Il caso dispari richiede un'applicazione con esattamente i periodi della coda di $m$. Per $m = 3$ basta un'applicazione qualsiasi con un $3$-ciclo, come $f_4$. Per $m$ dispari $\ge 5$ funziona un'applicazione lineare a tratti costruita su un ciclo con la forma del caso dispari; l'@exr:logi-period-five la costruisce per $m = 5$. L'applicazione logistica $f_{\mu_\infty}$ ha esattamente le potenze di $2$ come periodi. Quindi ogni coda dell'ordine si realizza.

::: check chk:logi-sharkovskii
1. Metti $12$, $10$, $24$, $7$, $1$, $64$ e $96$ nell'ordine di Sharkovskii.
2. Un'applicazione continua di un intervallo ha un punto di periodo minimo $20$. Quali dei periodi $3$, $5$, $40$, $28$ e $16$ deve necessariamente avere?
3. Un'applicazione continua di un intervallo può avere punti di periodo minimo $6$ ma nessuno di periodo minimo $10$?
:::
