---
title: Funzioni di ripartizione
source: content/P1-probability/03-random-variables/03-rv-distribution-functions.md
source_hash: "8791e870"
translator: agent
reviewed_by: ""
---

Una distribuzione è una funzione su tutti i boreliani, e la maggior parte dei boreliani è difficile da descrivere. Una funzione di una variabile reale è molto più maneggevole: possiamo disegnarne il grafico, calcolare con essa e memorizzarla in una tabella. Una funzione di questo tipo può contenere tutta la distribuzione? Prendi le semirette $(-\infty, x]$. Le loro probabilità $\mathbb{P}(X \le x)$ formano una funzione di $x$, e questa sezione mostra che contiene tutte le informazioni.

## La definizione e tre esempi

::: definition def:distribution-function (Funzione di ripartizione)
La **funzione di ripartizione** di una variabile aleatoria $X$ è la funzione $F_X : \mathbb{R} \to [0, 1]$ con
$$ F_X(x) = \mathbb{P}(X \le x) = \mu_X\big((-\infty, x]\big) . $$
Molti libri la chiamano funzione di distribuzione cumulativa, o cdf (dall'inglese). Scrivi $F$ per $F_X$ quando c'è una sola variabile aleatoria.
:::

::: lean def:distribution-function
:::

Sia $X$ il numero di teste in tre lanci di una moneta equilibrata. Per $x < 0$ l'evento $\{X \le x\}$ è vuoto, quindi $F(x) = 0$. Per $0 \le x < 1$ è $\{X = 0\}$, quindi $F(x) = \frac18$. Per $1 \le x < 2$ è $\{X \le 1\}$, con probabilità $\frac18 + \frac38 = \frac48$. Poi $F(x) = \frac78$ su $[2, 3)$, e $F(x) = 1$ per $x \ge 3$. La @fig:rv-cdf-discrete mostra il grafico, una scala con un salto in ogni valore di $X$. L'ampiezza di ogni salto è la probabilità del valore.

::: figure fig:rv-cdf-discrete {fig=p1-cdf-discrete width=0.8}
La funzione di ripartizione del numero di teste in tre lanci. In 0, 1, 2 e 3 fa salti di $\frac18$, $\frac38$, $\frac38$ e $\frac18$. A ogni salto il valore di $F$ è quello superiore (punto pieno), non quello inferiore (punto vuoto).
:::

Per un punto $\omega$ uniforme in $[0, 1]$ e $X(\omega) = \omega$, si ha $F(x) = \mathbb{P}([0, x]) = x$ per $0 \le x \le 1$, con $F = 0$ a sinistra e $F = 1$ a destra. Per un tempo di attesa, prendi lo stesso $\omega$ in $[0, 1)$ e poni $T(\omega) = -\ln(1 - \omega)$. Per $t \ge 0$, l'evento $\{T \le t\}$ è $\{1 - \omega \ge e^{-t}\} = [0, 1 - e^{-t}]$, quindi
$$ F_T(t) = 1 - e^{-t} \quad (t \ge 0), \qquad F_T(t) = 0 \quad (t < 0) . $$
La @fig:rv-cdf-continuous mostra i due grafici. Non hanno salti, perché nessun singolo valore ha probabilità positiva. Chiamiamo $T$ un tempo di attesa con tasso 1. Il Capitolo 6 spiega perché modella un tempo di attesa senza memoria, come l'attesa di un clic di un contatore Geiger.

::: figure fig:rv-cdf-continuous {fig=p1-cdf-continuous width=1.0}
Due funzioni di ripartizione senza salti. (a) Un punto uniforme in $[0, 1]$: $F(x) = x$ su $[0, 1]$. (b) Il tempo di attesa $T$ con $F(t) = 1 - e^{-t}$ per $t \ge 0$: tende a 1 ma non lo raggiunge mai.
:::

Il terzo esempio è un misto dei due tipi. Un semaforo è verde per 1 minuto e rosso per 2 minuti, e tu arrivi in un istante uniforme nel ciclo di 3 minuti. Se il semaforo è verde, l'attesa è $W = 0$. Se è rosso, aspetti che diventi verde, e l'attesa è uniforme in $[0, 2]$. Quindi $\mathbb{P}(W = 0) = \frac13$, e per $0 \le w \le 2$ aspetti al massimo $w$ minuti quando il semaforo è verde, oppure quando al rosso restano al massimo $w$ minuti:
$$ F_W(w) = \frac13 + \frac{w}{3} \qquad (0 \le w \le 2) . $$
La @fig:rv-cdf-mixed mostra un salto di $\frac13$ in 0, poi una rampa che sale a 1 in $w = 2$.

::: figure fig:rv-cdf-mixed {fig=p1-cdf-mixed width=0.8}
L'attesa $W$ a un semaforo che è verde per 1 minuto e rosso per 2 minuti. La funzione di ripartizione ha un salto di $\mathbb{P}(W = 0) = \frac13$ in 0, poi cresce linearmente fino a 1 in $w = 2$.
:::

## Le proprietà di una funzione di ripartizione

Tutti e tre i grafici salgono da 0 a 1, e a ogni salto il valore si trova sul gradino superiore. Queste proprietà valgono per ogni variabile aleatoria. Per una funzione non decrescente $F$, i limiti a sinistra e a destra esistono in ogni punto (N1, Capitolo 5), e scriviamo $F(x-) = \lim_{y \uparrow x} F(y)$.

::: theorem thm:cdf-properties (Proprietà di una funzione di ripartizione)
Sia $F$ la funzione di ripartizione di una variabile aleatoria $X$. Allora:

1. $F$ è non decrescente: $x \le y$ implica $F(x) \le F(y)$;
2. $F$ è continua a destra: $\lim_{y \downarrow x} F(y) = F(x)$ per ogni $x$;
3. $\lim_{x \to -\infty} F(x) = 0$ e $\lim_{x \to +\infty} F(x) = 1$;
4. $F(x-) = \mathbb{P}(X < x)$, quindi il salto di $F$ in $x$ è $F(x) - F(x-) = \mathbb{P}(X = x)$.
:::

::: proof
1. Se $x \le y$, allora $\{X \le x\} \subseteq \{X \le y\}$, e la monotonia della probabilità (@thm:probability-properties) dà $F(x) \le F(y)$.

2. Poiché $F$ è non decrescente, il limite a destra esiste, e coincide con il limite lungo la successione $x + \frac1n$. Gli eventi $\{X \le x + \frac1n\}$ decrescono al crescere di $n$, e la loro intersezione è $\{X \le x\}$: un numero che è al massimo $x + \frac1n$ per ogni $n$ è al massimo $x$. La continuità dall'alto (@thm:continuity-of-probability) dà $F(x + \frac1n) \to F(x)$.

3. Gli eventi $\{X \le -n\}$ decrescono a $\varnothing$, poiché ogni numero reale $X(\omega)$ è maggiore di $-n$ per $n$ sufficientemente grande. Quindi $F(-n) \to \mathbb{P}(\varnothing) = 0$, e poiché $F$ è non decrescente, $F(x) \to 0$ per $x \to -\infty$. Allo stesso modo gli eventi $\{X \le n\}$ crescono a $\Omega$, e la continuità dal basso dà $F(n) \to 1$.

4. Gli eventi $\{X \le x - \frac1n\}$ crescono, e la loro unione è $\{X < x\}$. La continuità dal basso dà $F(x - \frac1n) \to \mathbb{P}(X < x)$, e questo limite è $F(x-)$. Allora $\mathbb{P}(X = x) = \mathbb{P}(X \le x) - \mathbb{P}(X < x) = F(x) - F(x-)$.
:::

::: lean thm:cdf-properties
:::

La parte 4 dice che $F$ è continua in $x$ esattamente quando $\mathbb{P}(X = x) = 0$. Il tempo di attesa $T$ ha una $F$ continua, quindi ogni singolo valore ha probabilità 0, come per il punto uniforme del Capitolo 1.

## Probabilità di intervalli

La funzione di ripartizione dà la probabilità di ogni intervallo, per differenze e per il @thm:cdf-properties. Per $a < b$:
$$ \mathbb{P}(a < X \le b) = F(b) - F(a), \qquad \mathbb{P}(X > a) = 1 - F(a), $$
$$ \mathbb{P}(a \le X \le b) = F(b) - F(a-), \qquad \mathbb{P}(a < X < b) = F(b-) - F(a), $$
$$ \mathbb{P}(a \le X < b) = F(b-) - F(a-) . $$
La prima vale perché $\{X \le b\}$ è l'unione disgiunta di $\{X \le a\}$ e $\{a < X \le b\}$. Le altre seguono nello stesso modo con la parte 4. Quando $F$ è continua, i quattro intervalli con estremi $a$ e $b$ hanno tutti probabilità $F(b) - F(a)$.

::: example ex:rv-traffic-light (Un esempio svolto: il semaforo)
Per l'attesa $W$ della @fig:rv-cdf-mixed, trova la probabilità di aspettare al massimo un minuto, di dover aspettare ma non più di un minuto, e di aspettare più di 90 secondi.

Al massimo un minuto: $\mathbb{P}(W \le 1) = F(1) = \frac13 + \frac13 = \frac23$. Dover aspettare, ma non più di un minuto: $\mathbb{P}(0 < W \le 1) = F(1) - F(0) = \frac23 - \frac13 = \frac13$. Più di 90 secondi: $\mathbb{P}(W > 1.5) = 1 - F(1.5) = 1 - \frac{1 + 1.5}{3} = \frac16$. Verifica direttamente quest'ultimo: arrivi nel primo mezzo minuto di rosso, un intervallo di 0.5 minuti in un ciclo di 3 minuti.
:::

## Una funzione di ripartizione determina la distribuzione

La funzione $F_X$ dà la probabilità di ogni intervallo. Dà anche $\mu_X(B)$ per ogni boreliano $B$? Sì. Enunciamo prima il teorema di teoria della misura che ci serve.

::: theorem thm:rv-uniqueness (Unicità di una probabilità sulla retta)
Siano $\mu$ e $\nu$ misure di probabilità su $(\mathbb{R}, \mathcal{B}(\mathbb{R}))$ con $\mu((-\infty, x]) = \nu((-\infty, x])$ per ogni $x \in \mathbb{R}$. Allora $\mu(B) = \nu(B)$ per ogni boreliano $B$.
:::

::: lean thm:rv-uniqueness
:::

Non dimostriamo questo teorema qui. Segue da un risultato generale sull'unicità delle misure, poiché le semirette sono chiuse per intersezione e generano $\mathcal{B}(\mathbb{R})$, e N6 lo dimostra completamente. È un fatto dello stesso tipo dell'unicità nel @thm:uniform-interval-exists. Billingsley (1995) dà la dimostrazione nel contesto della probabilità [@billingsley1995].

::: theorem thm:cdf-determines-distribution (Una funzione di ripartizione determina la distribuzione)
Siano $X$ e $Y$ variabili aleatorie, eventualmente su spazi di probabilità diversi. Se $F_X(x) = F_Y(x)$ per ogni $x \in \mathbb{R}$, allora $\mu_X = \mu_Y$: cioè $\mathbb{P}(X \in B) = \mathbb{P}(Y \in B)$ per ogni boreliano $B$.
:::

::: proof
Le distribuzioni $\mu_X$ e $\mu_Y$ sono misure di probabilità su $(\mathbb{R}, \mathcal{B}(\mathbb{R}))$ per la @prop:rv-distribution-is-probability, e $\mu_X((-\infty, x]) = F_X(x) = F_Y(x) = \mu_Y((-\infty, x])$ per ogni $x$. Ora il @thm:rv-uniqueness dà $\mu_X = \mu_Y$.
:::

::: lean thm:cdf-determines-distribution
:::

Senza il teorema di unicità possiamo comunque arrivare lontano: le formule per gli intervalli qui sopra mostrano direttamente che $\mu_X$ e $\mu_Y$ coincidono su tutti gli intervalli e su tutte le unioni finite di intervalli disgiunti. L'@exr:rv-cdf-determines ti chiede di farlo. Il teorema aggiunge tutti gli altri boreliani.

Vale anche il viceversa: ogni funzione con le proprietà 1, 2 e 3 del @thm:cdf-properties è la funzione di ripartizione di una qualche variabile aleatoria. Lo dimostriamo nella @sec:rv-quantiles con la funzione quantile. Quindi una distribuzione sulla retta, una variabile aleatoria a meno della sua distribuzione, e una funzione non decrescente e continua a destra da 0 a 1 sono tre punti di vista su un unico oggetto.

::: pitfall pit:rv-less-or-equal (Minore di, o minore o uguale?)
Con un salto in $x$, i numeri $\mathbb{P}(X \le x)$ e $\mathbb{P}(X < x)$ differiscono. Per il numero di teste in tre lanci, $\mathbb{P}(X \le 1) = \frac12$ ma $\mathbb{P}(X < 1) = \frac18$. Leggi quindi ogni formula con attenzione, e controlla nei punti di salto. Alcuni libri, quasi tutti più vecchi, definiscono $F(x) = \mathbb{P}(X < x)$. La loro $F$ è continua a sinistra, e le loro formule per gli intervalli cambiano agli estremi.
:::

::: check chk:rv-distribution-functions
1. Una variabile aleatoria assume i valori 1, 2 e 4 con probabilità $\frac12$, $\frac13$ e $\frac16$. Disegna la sua funzione di ripartizione e trova $F(3)$, $F(4)$ e $F(4-)$.
2. Per il tempo di attesa con $F(t) = 1 - e^{-t}$, trova $\mathbb{P}(1 < T \le 2)$ e il numero $t$ tale che $\mathbb{P}(T > t) = \frac12$.
3. È $G(x) = \frac12 + \frac1\pi \arctan x$ una funzione di ripartizione? È $H(x) = \frac12 (1 + \sin x)$ una funzione di ripartizione?
:::
