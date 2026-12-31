---
title: Il valore atteso condizionato come variabile aleatoria
source: content/P1-probability/08-conditional-expectation/03-ce-tower.md
source_hash: "8040f8cd"
translator: agent
reviewed_by: ""
---

Torna al dado e alle monete dell'introduzione. Dato $N = n$, il numero medio di teste è $g(n) = \frac{n}{2}$, e la variabile aleatoria $g(N) = \frac{N}{2}$ assume il valore $\frac{n}{2}$ sull'evento $\{N = n\}$.

Il calcolo fatto nell'introduzione era $\mathbb{E}[H] = \sum_n \frac{n}{2} \cdot \frac16 = \mathbb{E}\big[\frac{N}{2}\big]$. In questa sezione diamo un nome a $g(N)$ e dimostriamo che questa uguaglianza vale sempre.

## La definizione

::: definition def:conditional-expectation (Valore atteso condizionato a una variabile aleatoria)
Supponi che $Y$ abbia un valore atteso e che $X$ sia discreta, oppure che $(X, Y)$ abbia una densità congiunta. Sia $g(x) = \mathbb{E}[Y \mid X = x]$, dove la @def:conditional-expectation-value o la @def:ce-value-density danno un numero, e sia $g(x) = 0$ negli altri punti. Il **valore atteso condizionato** di $Y$ dato $X$ è la variabile aleatoria
$$ \mathbb{E}[Y \mid X] = g(X) . $$
:::

::: lean def:conditional-expectation
:::

I punti in cui poni $g(x) = 0$ non contano. Se $X$ è discreta, sono i valori con $p_X(x) = 0$, che $X$ non assume mai. Con una densità, formano un insieme che $X$ incontra con probabilità 0; lo mostriamo nella dimostrazione del @thm:tower-rule. In tutti e due i casi la funzione $g$ è una funzione di Borel in tutti i nostri esempi, quindi $g(X)$ è una variabile aleatoria per la @prop:rv-function-of-rv.

::: example ex:ce-rv-examples (Valori attesi condizionati come variabili aleatorie)
1. Dado e monete: $\mathbb{E}[H \mid N] = \frac{N}{2}$. Assume i valori $\frac12, 1, \dots, 3$, ognuno con probabilità $\frac16$.
2. Quattro lanci (Sezione 1): $\mathbb{E}[Y \mid X] = X + 1$ e $\mathbb{E}[X \mid Y] = \frac{Y}{2}$.
3. Due autobus (Sezione 2): $\mathbb{E}[Y \mid X] = X + 1$ e $\mathbb{E}[X \mid Y] = \frac{Y}{2}$.
4. Due dadi: se $X$ è il primo dado e $M$ quello più grande, allora $\mathbb{E}[M \mid X] = \frac{X^2 - X + 42}{12}$ per l'@ex:ce-dice-max.
:::

## La regola della torre

::: theorem thm:tower-rule (Regola della torre)
Supponi che $Y$ abbia un valore atteso e che $X$ sia discreta, oppure che $(X, Y)$ abbia una densità congiunta. Allora $\mathbb{E}[Y \mid X]$ ha un valore atteso e
$$ \mathbb{E}\big[\mathbb{E}[Y \mid X]\big] = \mathbb{E}[Y] . $$
Più in generale, per ogni funzione limitata $h$ tale che $h(X)$ sia una variabile aleatoria,
$$ \mathbb{E}\big[h(X) \, \mathbb{E}[Y \mid X]\big] = \mathbb{E}\big[h(X) \, Y\big] . $$
:::

::: proof
La prima formula è la seconda con $h = 1$, quindi dimostriamo la seconda. Sia $|h| \le c$.

Il caso discreto. Sia $x$ un valore con $p_X(x) > 0$. Per la disuguaglianza triangolare e per la definizione di $p_{Y \mid X}$,
$$ |g(x)| \le \sum_y |y| \, p_{Y \mid X}(y \mid x) = \frac{1}{p_X(x)} \sum_y |y| \, p_{X,Y}(x, y) . $$
Moltiplica per $|h(x)| \, p_X(x)$ e somma su $x$. La serie doppia $\sum_x \sum_y |h(x)| \, |y| \, p_{X,Y}(x, y)$ è al più $c \sum_y |y| \, p_Y(y) = c \, \mathbb{E}[|Y|] < \infty$. Quindi la serie $\sum_x h(x) g(x) p_X(x)$ converge assolutamente e $h(X) g(X)$ ha un valore atteso per il @thm:lotus. La convergenza assoluta permette anche di sommare la serie doppia in qualsiasi ordine (@prop:ser-rearrange-absolute). Quindi
$$ \mathbb{E}[h(X) g(X)] = \sum_x h(x) \, p_X(x) \sum_y y \, \frac{p_{X,Y}(x, y)}{p_X(x)} = \sum_x \sum_y h(x) \, y \, p_{X,Y}(x, y) = \mathbb{E}[h(X) \, Y] , $$
dove l'ultimo passaggio è la legge dello statistico inconsapevole per la coppia $(X, Y)$ (Capitolo 7).

Il caso con densità. Lo stesso calcolo funziona con gli integrali al posto delle somme:
$$ \int |h(x)| \, f_X(x) \int |y| \, f_{Y \mid X}(y \mid x) \, dy \, dx \le c \int \!\! \int |y| \, f_{X,Y}(x, y) \, dy \, dx = c \, \mathbb{E}[|Y|] < \infty . $$
Prendi qui $h = 1$. L'integrale esterno è finito, quindi l'integrale interno è finito per ogni $x$ con $f_X(x) > 0$, a meno di un insieme di $x$ su cui $f_X$ ha integrale 0. Questo insieme è quello in cui $g$ è stata posta uguale a 0, e $X$ vi appartiene con probabilità 0. Ora gli integrali iterati del Capitolo 7 si possono prendere in qualsiasi ordine quando l'integrale del valore assoluto è finito, e
$$ \mathbb{E}[h(X) g(X)] = \int h(x) \, f_X(x) \int y \, \frac{f_{X,Y}(x, y)}{f_X(x)} \, dy \, dx = \int \!\! \int h(x) \, y \, f_{X,Y}(x, y) \, dy \, dx = \mathbb{E}[h(X) \, Y] . $$
:::

::: lean thm:tower-rule
:::

Scritta per una $X$ discreta, la regola della torre è la legge del valore atteso totale,
$$ \mathbb{E}[Y] = \sum_x \mathbb{E}[Y \mid X = x] \, \mathbb{P}(X = x) , $$
e con una densità è $\mathbb{E}[Y] = \int \mathbb{E}[Y \mid X = x] \, f_X(x) \, dx$. È la formula della probabilità totale del Capitolo 2 per le medie: per $Y = \mathbf{1}_A$ dice $\mathbb{P}(A) = \sum_x \mathbb{P}(A \mid X = x) \, \mathbb{P}(X = x)$. La @fig:ce-tower la mostra per il dado e le monete.

## Altre due regole

::: proposition prop:ce-take-out (Portare fuori ciò che è noto)
Siano $X$ e $Y$ come nel @thm:tower-rule e sia $h$ una funzione limitata tale che $h(X)$ sia una variabile aleatoria. Allora $\mathbb{E}[h(X) \, Y \mid X] = h(X) \, \mathbb{E}[Y \mid X]$. In particolare, $\mathbb{E}[h(X) \mid X] = h(X)$.
:::

::: proof
Dato $X = x$, il fattore $h(X)$ è la costante $h(x)$. Nel caso discreto, $\mathbb{E}[h(X) Y \mid X = x] = \sum_y h(x) \, y \, p_{Y \mid X}(y \mid x) = h(x) \, g(x)$. Il caso con densità è identico con un integrale; per $\mathbb{E}[h(X) \mid X]$, prendi la variabile $Y = 1$. Ora sostituisci $X$ al posto di $x$.
:::

::: lean prop:ce-take-out
:::

::: proposition prop:independent-conditioning (Condizionare a una variabile indipendente)
Siano $X$ e $Y$ indipendenti, con $X$ discreta oppure con una densità congiunta di $(X, Y)$, e supponi che $Y$ abbia un valore atteso. Allora $\mathbb{E}[Y \mid X] = \mathbb{E}[Y]$, una costante.
:::

::: proof
Per la parte 3 dell'@ex:ce-pmf-examples, o dell'@ex:ce-density-examples, la legge condizionata di $Y$ dato $X = x$ è la legge di $Y$ per ogni $x$ con $p_X(x) > 0$ o $f_X(x) > 0$. Quindi $g(x) = \mathbb{E}[Y]$ per questi $x$, e $\mathbb{E}[Y \mid X] = g(X) = \mathbb{E}[Y]$ con probabilità 1.
:::

::: lean prop:independent-conditioning
:::

Il viceversa non vale: $\mathbb{E}[Y \mid X]$ può essere costante anche quando $X$ e $Y$ sono dipendenti. Sia $X$ uniforme su $\{-1, 0, 1\}$, e sia $Y = 0$ quando $X = 0$, e $Y = \pm 1$ con probabilità $\frac12$ ognuna quando $X = \pm 1$. Allora $\mathbb{E}[Y \mid X] = 0 = \mathbb{E}[Y]$, ma $|Y| = |X|$, quindi $Y$ dipende da $X$. L'@exr:ce-mean-independence mette questa proprietà tra l'indipendenza e la covarianza nulla.

## Un esempio svolto: un robot in un labirinto

Un robot si trova in una stanza con tre porte e ogni volta ne sceglie una a caso. La porta 1 conduce all'uscita in 2 minuti. La porta 2 riporta nella stanza dopo 3 minuti, e la porta 3 riporta nella stanza dopo 5 minuti. Il robot non ha memoria, quindi può riprovare una porta sbagliata. Sia $T$ il tempo necessario per uscire. Trova la sua media.

Sia $D$ la prima porta che il robot sceglie. Se $D = 1$, allora $T = 2$. Se $D = 2$, il robot torna nella stanza dopo 3 minuti e ricomincia da capo, quindi $T$ ha la legge di $3 + T'$, dove $T'$ ha la legge di $T$. Allo stesso modo, dato $D = 3$, $T$ ha la legge di $5 + T'$. Con $m = \mathbb{E}[T]$, la legge del valore atteso totale dà
$$ m = \frac13 \cdot 2 + \frac13 (3 + m) + \frac13 (5 + m) = \frac{10}{3} + \frac23 m , $$
quindi $m = 10$ minuti. Come nella Sezione 1, l'equazione richiede $m < \infty$. Il robot esce dopo $k$ scelte o più con probabilità $(\frac23)^{k-1}$, e ogni scelta richiede al massimo 5 minuti, quindi $\mathbb{E}[T] \le 5 \sum_k (\frac23)^{k-1} = 15$ per la @prop:tail-formula.

::: pitfall pit:ce-random-not-number (Una variabile aleatoria, non un numero)
$\mathbb{E}[Y \mid X]$ è una variabile aleatoria, mentre $\mathbb{E}[Y \mid X = x]$ è un numero. Per passare dal numero alla variabile aleatoria, calcola la funzione $g(x)$ e poi sostituisci $X$ al posto di $x$. Non sostituire $x$ al posto di $X$ dentro $Y$ troppo presto: nei quattro lanci, $\mathbb{E}[XY \mid X] = X \, \mathbb{E}[Y \mid X] = X(X + 1)$, non $\mathbb{E}[X] \, \mathbb{E}[Y \mid X]$.
:::

::: check chk:ce-tower
1. Nei quattro lanci, calcola $\mathbb{E}[XY]$ con la @prop:ce-take-out e la regola della torre.
2. Un negozio ha $N$ clienti in un giorno, con $\mathbb{E}[N] = 50$. Ognuno spende in media 20 euro, qualunque sia $N$. Qual è il valore medio dell'incasso totale?
3. Dimostra che $\mathbb{E}[Y - \mathbb{E}[Y \mid X]] = 0$.
:::
