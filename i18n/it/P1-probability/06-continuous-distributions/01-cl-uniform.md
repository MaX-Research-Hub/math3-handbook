---
title: La legge uniforme
source: content/P1-probability/06-continuous-distributions/01-cl-uniform.md
source_hash: "9a6ac4cc"
translator: agent
reviewed_by: ""
---

Un negozio arrotonda ogni prezzo al centesimo più vicino. L'errore di arrotondamento è compreso tra $-\frac12$ e $\frac12$ di centesimo, e nessuna parte di questo intervallo è favorita. Un autobus passa ogni 10 minuti, e tu arrivi alla fermata a un orario casuale. La tua attesa è compresa tra 0 e 10 minuti, senza nessuna parte favorita. In tutti e due i casi il risultato è uniforme su un intervallo.

## La definizione

Il Capitolo 1 ha costruito la probabilità uniforme su un intervallo come spazio di probabilità (@def:uniform-interval). Qui la trattiamo come legge di una variabile aleatoria.

::: definition def:uniform-law (Distribuzione uniforme)
Siano $a < b$ numeri reali. Una variabile aleatoria $X$ ha la **distribuzione uniforme** su $[a, b]$ se ha densità
$$ f(x) = \begin{cases} \dfrac{1}{b - a} , & a \le x \le b , \\[1ex] 0 , & \text{altrimenti.} \end{cases} $$
Scrivi $X \sim \operatorname{Unif}(a, b)$.
:::

::: lean def:uniform-law
:::

La densità è costante su $[a, b]$ e il suo integrale è $(b - a) \cdot \frac{1}{b - a} = 1$. I valori di una densità nei singoli punti non cambiano nessuna probabilità (@prop:rv-density-facts). Quindi l'intervallo aperto $(a, b)$ dà la stessa legge, e non distinguiamo i due casi. Integrando la densità si ottiene la funzione di ripartizione
$$ F(x) = \begin{cases} 0 , & x < a , \\ \dfrac{x - a}{b - a} , & a \le x \le b , \\ 1 , & x > b . \end{cases} $$ {#eq:cl-uniform-cdf}
La @fig:cl-uniform mostra le due funzioni per $\operatorname{Unif}(1, 4)$. La probabilità di una parte dell'intervallo è la sua lunghezza divisa per $b - a$, ovunque si trovi quella parte.

::: figure fig:cl-uniform {fig=p1-uniform-density width=1}
La legge uniforme su $[1, 4]$. (a) La densità, con valore $\frac13$ su $[1, 4]$; l'area in grigio su $[2, 3]$ è $\mathbb{P}(2 \le X \le 3) = \frac13$. (b) La funzione di ripartizione, una rampa rettilinea che vale 0 in 1 e 1 in 4; da 2 a 3 cresce di $\frac13$.
:::

Esempi di variabili uniformi:

- l'errore di arrotondamento di un prezzo, $\operatorname{Unif}(-\frac12, \frac12)$ in centesimi;
- l'attesa di un autobus che passa ogni 10 minuti, $\operatorname{Unif}(0, 10)$, quando si arriva a un orario casuale;
- l'angolo a cui si ferma una ruota della fortuna, $\operatorname{Unif}(0, 2\pi)$;
- l'uscita di un generatore di numeri casuali, $\operatorname{Unif}(0, 1)$, come idealizzazione dei suoi molti valori.

Un controesempio: non esiste una legge uniforme su tutta la retta $\mathbb{R}$. Una densità costante $c$ su $\mathbb{R}$ ha integrale $\infty$ se $c > 0$ e $0$ se $c = 0$, mai 1. Allo stesso modo non esiste una legge uniforme su $[0, \infty)$. Un «numero reale casuale» con tutti i valori equiprobabili non esiste.

## Fatti sulla legge uniforme

::: proposition prop:cl-uniform-facts (Fatti sulla legge uniforme)
Sia $X \sim \operatorname{Unif}(a, b)$.

1. Per $a \le c \le d \le b$, $\mathbb{P}(c \le X \le d) = \dfrac{d - c}{b - a}$.
2. Se $U \sim \operatorname{Unif}(0, 1)$, allora $a + (b - a) U \sim \operatorname{Unif}(a, b)$.
3. $\mathbb{E}[X] = \dfrac{a + b}{2}$ e $\operatorname{Var}(X) = \dfrac{(b - a)^2}{12}$.
:::

::: proof
1. Per la @prop:rv-density-facts, la probabilità è $\int_c^d \frac{dx}{b - a} = \frac{d - c}{b - a}$.
2. Applica il @thm:density-transform con $I = (0, 1)$ e $g(u) = a + (b - a) u$. La densità di $U$ è 1 su $I$, e $g'(u) = b - a \neq 0$. Quindi $J = (a, b)$, l'inversa è $h(y) = (y - a)/(b - a)$ e $h'(y) = 1/(b - a)$. Il teorema dà la densità $1 \cdot \frac{1}{b - a}$ su $(a, b)$, e 0 altrove.
3. Supponi prima che $U \sim \operatorname{Unif}(0, 1)$. Allora $\mathbb{E}[U] = \int_0^1 u \, du = \frac12$, e $\mathbb{E}[U^2] = \int_0^1 u^2 \, du = \frac13$ per il @thm:lotus. Quindi $\operatorname{Var}(U) = \frac13 - \frac14 = \frac1{12}$ per la @prop:variance-formula. Per la parte 2, $X$ ha la stessa legge di $a + (b - a) U$, e la media e la varianza dipendono solo dalla legge. La linearità (@thm:linearity-expectation) dà $\mathbb{E}[X] = a + \frac{b - a}{2} = \frac{a + b}{2}$, e la @prop:variance-formula dà $\operatorname{Var}(X) = (b - a)^2 \cdot \frac1{12}$.
:::

::: lean prop:cl-uniform-facts
:::

La media è il punto medio, come suggerisce la simmetria. La deviazione standard è $(b - a)/\sqrt{12} \approx 0.29 \, (b - a)$. La parte 2 vale anche nella direzione opposta: se $X \sim \operatorname{Unif}(a, b)$, allora $(X - a)/(b - a) \sim \operatorname{Unif}(0, 1)$. Quindi ogni legge uniforme è una copia di $\operatorname{Unif}(0, 1)$, la legge uniforme standard, dilatata e traslata.

::: example ex:cl-uniform-stick (Un esempio svolto: l'estremità più vicina)
Un punto $X$ è uniforme su un bastoncino di lunghezza 1, cioè su $[0, 1]$. Sia $D$ la distanza da $X$ all'estremità più vicina. Trova la legge di $D$ e la sua media.

La distanza è $D = \min(X, 1 - X)$, con valori in $[0, \frac12]$. Per $0 \le d \le \frac12$, l'evento $\{D \le d\}$ è $\{X \le d\} \cup \{X \ge 1 - d\}$, unione di due parti disgiunte di lunghezza $d$. Quindi $F_D(d) = 2d$ su $[0, \frac12]$, con $F_D = 0$ a sinistra e $F_D = 1$ a destra. Questa è l'@eq:cl-uniform-cdf con $a = 0$ e $b = \frac12$, quindi $D \sim \operatorname{Unif}(0, \frac12)$ e $\mathbb{E}[D] = \frac14$.
:::

::: pitfall pit:cl-uniform-functions (Una funzione di una variabile uniforme di rado è uniforme)
Se $U \sim \operatorname{Unif}(0, 1)$, allora $2U$ e $3 - U$ sono uniformi, ma $U^2$ no. La sua funzione di ripartizione è $\mathbb{P}(U^2 \le y) = \mathbb{P}(U \le \sqrt y) = \sqrt y$ per $0 \le y \le 1$, quindi $U^2$ è più spesso piccolo che grande. Le funzioni affini, invece, conservano la legge uniforme.
:::

::: check chk:cl-uniform
1. L'errore di arrotondamento $E$ di un prezzo è $\operatorname{Unif}(-\frac12, \frac12)$ in centesimi. Trova $\mathbb{P}(\lvert E \rvert > 0.4)$ e la deviazione standard di $E$.
2. Un autobus passa ogni 15 minuti, e tu arrivi a un orario casuale. Trova la probabilità di aspettare più di 10 minuti e l'attesa media.
3. Sia $X \sim \operatorname{Unif}(0, 2)$. Trova $\mathbb{E}[X^3]$ e la legge di $1 - X/2$.
:::
