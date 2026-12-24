---
title: "Le radici e la loro molteplicità"
source: content/S17-functions-and-graphs/10-polynomial-graphs/02-pgr-multiplicity.md
source_hash: "4eb68e6b"
translator: agent
reviewed_by: ""
---

Le radici di un polinomio sono i punti in cui il suo grafico incontra l'asse $x$. In alcune radici il grafico attraversa l'asse, in altre lo tocca soltanto. La differenza dipende dal numero di volte in cui il fattore $x - a$ divide il polinomio. In questa sezione definiamo questo numero e dimostriamo che effetto ha sul grafico.

## La molteplicità di una radice

Per il teorema di Ruffini (@thm:rft-factor), $a$ è una radice di $p$ esattamente quando $x - a$ divide $p$. A volte anche una potenza più alta di $x - a$ divide $p$. Per esempio,
$$ x^4 - 2x^3 + 2x - 1 = (x - 1)^3 (x + 1). $$
Qui $(x - 1)^3$ divide il polinomio, e il quoziente $x + 1$ non è 0 in $x = 1$.

::: definition def:pgr-multiplicity (Molteplicità di una radice)
Sia $p$ un polinomio diverso dal polinomio nullo e sia $k \ge 1$ un numero intero. La radice $a$ di $p$ ha molteplicità $k$ quando $p(x) = (x - a)^k q(x)$ per un polinomio $q$ con $q(a) \ne 0$.
:::

La **molteplicità** di una radice conta quante volte compare il fattore $x - a$. Una radice di molteplicità 1 è una radice semplice, una radice di molteplicità 2 è una radice doppia, come nella @def:qf-double-root, e una radice di molteplicità 3 è una radice tripla. Nell'esempio sopra, 1 è una radice tripla e $-1$ è una radice semplice.

Ogni radice ha una molteplicità. Dividi $p$ per $x - a$, poi dividi di nuovo il quoziente per $x - a$, e continua finché $a$ è una radice del quoziente. A ogni passo il grado si abbassa di 1, quindi il processo termina. Il numero delle divisioni è la molteplicità. La proposizione seguente mostra che nessun altro modo di scrivere $p$ dà un numero diverso.

::: proposition prop:pgr-mult-unique (La molteplicità è unica)
Se $p(x) = (x - a)^k q(x) = (x - a)^m s(x)$ con $q(a) \ne 0$ e $s(a) \ne 0$, allora $k = m$.
:::

::: proof
Supponiamo che $k < m$. Allora $(x - a)^k \big(q(x) - (x - a)^{m - k} s(x)\big)$ è il polinomio nullo. Un prodotto di due polinomi non nulli non è il polinomio nullo, perché per la @prop:pgr-leading-product il suo coefficiente direttore è un prodotto di due numeri non nulli. Poiché $(x - a)^k$ non è nullo, $q(x) = (x - a)^{m - k} s(x)$. Poniamo $x = a$: poiché $m - k \ge 1$, si ha $q(a) = 0$. Questo contraddice $q(a) \ne 0$. Allo stesso modo è impossibile che $m < k$. Quindi $k = m$.
:::

::: example ex:pgr-mult-find (Molteplicità con divisioni ripetute)
Trova la molteplicità della radice 2 di $p(x) = x^4 - 5x^3 + 6x^2 + 4x - 8$.

Dividi per $x - 2$ con la regola di Ruffini (@thm:pdiv-synthetic). I coefficienti $1, -5, 6, 4, -8$ danno il quoziente $x^3 - 3x^2 + 4$ e il resto 0. Il quoziente ha di nuovo la radice 2: $8 - 12 + 4 = 0$. Dividi ancora: il quoziente è $x^2 - x - 2$. Il suo valore in 2 è $4 - 2 - 2 = 0$, quindi dividiamo ancora una volta: il quoziente è $x + 1$ e il suo valore in 2 è $3 \ne 0$. Quindi
$$ p(x) = (x - 2)^3 (x + 1), $$
e 2 è una radice tripla.
:::

## Contare le radici con la loro molteplicità

Il Capitolo 8 ha dimostrato che un polinomio di grado $n$ ha al massimo $n$ radici (@thm:rft-at-most-n). Se contiamo ogni radice tante volte quante indica la sua molteplicità, il limite continua a valere. Ci serve prima un lemma.

::: lemma lem:pgr-other-root (Il fattore di un'altra radice)
Siano $a \ne b$ e supponiamo che $(x - b)^j$ divida $(x - a)^k q(x)$, con $j \ge 0$ e $k \ge 0$. Allora $(x - b)^j$ divide $q(x)$.
:::

::: proof
Procediamo per induzione su $j$. Per $j = 0$ non c'è nulla da dimostrare. Sia $j \ge 1$ e supponiamo che il lemma valga per $j - 1$. Poiché $x - b$ divide $(x - a)^k q(x)$, il numero $b$ ne è una radice: $(b - a)^k q(b) = 0$. Poiché $b - a \ne 0$, si ha $q(b) = 0$. Per il teorema di Ruffini, $q(x) = (x - b) q_1(x)$. Ora $(x - b)^j u(x) = (x - a)^k (x - b) q_1(x)$ per un opportuno polinomio $u$. Semplifichiamo un fattore $x - b$, come nella dimostrazione della @prop:pgr-mult-unique: $(x - b)^{j - 1} u(x) = (x - a)^k q_1(x)$. Per l'ipotesi induttiva, $(x - b)^{j - 1}$ divide $q_1(x)$. Quindi $(x - b)^j$ divide $(x - b) q_1(x) = q(x)$.
:::

::: theorem thm:pgr-count (Radici contate con la loro molteplicità)
Sia $p$ un polinomio di grado $n \ge 1$ e siano $a_1, \dots, a_m$ radici diverse di $p$ con le molteplicità $k_1, \dots, k_m$. Allora
$$ p(x) = (x - a_1)^{k_1} (x - a_2)^{k_2} \cdots (x - a_m)^{k_m} \, s(x) $$
per un polinomio $s$, e $k_1 + k_2 + \dots + k_m \le n$.
:::

::: proof
Dimostriamo per induzione su $i$ che $(x - a_1)^{k_1} \cdots (x - a_i)^{k_i}$ divide $p$. Per $i = 1$ è la definizione stessa di $k_1$. Supponiamo che $p = (x - a_1)^{k_1} \cdots (x - a_i)^{k_i} t(x)$. Il fattore $(x - a_{i + 1})^{k_{i + 1}}$ divide $p$. Applichiamo il @lem:pgr-other-root $i$ volte, una per ciascuno di $a_1, \dots, a_i$: quel fattore divide $t$. Questo conclude l'induzione. Confrontiamo i gradi nel prodotto finale: $k_1 + \dots + k_m + \deg s = n$, quindi $k_1 + \dots + k_m \le n$.
:::

Per esempio, $x^4 - 5x^3 + 6x^2 + 4x - 8$ ha la radice tripla 2 e la radice semplice $-1$, e $3 + 1 = 4$ è il grado.

## Attraversare e toccare

Intorno a un numero in cui un polinomio non è 0, il polinomio mantiene il suo segno. È lo strumento per il teorema principale di questa sezione.

::: lemma lem:pgr-near (Un polinomio mantiene il segno vicino a un punto)
Sia $q$ un polinomio con $q(a) \ne 0$. Allora esiste un numero $\delta > 0$ tale che $q(x)$ ha il segno di $q(a)$ per ogni $x$ con $|x - a| < \delta$.
:::

::: proof
Poniamo $x = a + t$ e sviluppiamo. Così possiamo scrivere $q(x) - q(a)$ come un polinomio in $t$ con termine noto 0, perché per $t = 0$ si ottiene 0:
$$ q(x) - q(a) = c_1 t + c_2 t^2 + \dots + c_d t^d. $$
Sia $B = |c_1| + |c_2| + \dots + |c_d|$. Se $B = 0$, allora $q$ è la costante $q(a)$ e qualsiasi $\delta$ va bene. Altrimenti prendi come $\delta$ il minore tra 1 e $\frac{|q(a)|}{B}$. Per $|t| < \delta$ si ha $|t|^i \le |t|$ per ogni $i \ge 1$, quindi
$$ |q(x) - q(a)| \le B |t| < B \delta \le |q(a)|. $$
Un numero che differisce da $q(a)$ di meno di $|q(a)|$ ha il segno di $q(a)$.
:::

::: theorem thm:pgr-cross-touch (Attraversare e toccare)
Sia $a$ una radice di $p$ con molteplicità $k$.

1. Se $k$ è dispari, allora $p$ cambia segno in $a$: da una parte di $a$, vicino ad $a$, i valori sono positivi e dall'altra sono negativi. Il grafico attraversa l'asse $x$ in $a$.
2. Se $k$ è pari, allora $p$ ha lo stesso segno da entrambe le parti di $a$, vicino ad $a$. Il grafico tocca l'asse $x$ in $a$ e torna indietro.
:::

::: proof
Scriviamo $p(x) = (x - a)^k q(x)$ con $q(a) \ne 0$. Per il @lem:pgr-near esiste un $\delta > 0$ tale che $q(x)$ ha il segno di $q(a)$ per $|x - a| < \delta$. Per questi $x$, se $x \ne a$, il segno di $p(x)$ è il segno di $q(a)$ moltiplicato per il segno di $(x - a)^k$. Per $x > a$ la potenza $(x - a)^k$ è positiva. Per $x < a$ è negativa se $k$ è dispari e positiva se $k$ è pari. Questo dimostra entrambi i punti.
:::

La molteplicità cambia anche la forma del grafico vicino alla radice. La @fig:pgr-mult mostra $y = (x + 1)(x - 1)^k$ per $k = 1, 2, 3$. In una radice semplice il grafico attraversa con un angolo, come una retta. In una radice doppia tocca l'asse come una parabola. In una radice tripla attraversa, ma lì è piatto, come il grafico di $y = x^3$ in 0. In ogni caso il grafico vicino ad $a$ assomiglia al grafico di $q(a)(x - a)^k$, una copia traslata della potenza $x^k$.

::: figure fig:pgr-mult {fig=s17-pgr-mult width=1}
I grafici di $y = (x + 1)(x - 1)^k$ vicino alla radice 1. (a) Per $k = 1$ il grafico attraversa con un angolo. (b) Per $k = 2$ tocca l'asse e torna indietro. (c) Per $k = 3$ attraversa ed è piatto nel punto di attraversamento.
:::

::: example ex:pgr-cross-touch (Leggere le radici)
Per $p(x) = (x + 3)^2 (x - 1)(x - 4)^3$: in $-3$ il grafico tocca l'asse, in 1 lo attraversa con un angolo e in 4 lo attraversa restando piatto. Il grado è $2 + 1 + 3 = 6$ e il termine di grado massimo è $x^6$, quindi il grafico sale a entrambi gli estremi.
:::

::: pitfall pit:pgr-flat-cross (Un attraversamento piatto resta un attraversamento)
Vicino a una radice tripla il grafico è così piatto che in un disegno affrettato può sembrare che tocchi soltanto l'asse. Ma il segno cambia in una radice di molteplicità dispari. Per $y = x^3$ il valore in $-0.1$ è $-0.001$, che è negativo. Il grafico sta sotto l'asse a sinistra di 0 e sopra a destra.
:::

::: check chk:pgr-multiplicity
1. Trova le radici e le loro molteplicità: $x^3 (x - 2)^2$, $x^3 - 3x - 2$ e $x^4 - 8x^2 + 16$.
2. In quali radici il grafico di $(x - 1)^4 (x + 2)^5 (x - 3)$ attraversa l'asse $x$?
3. Trova un polinomio di grado 5 con la radice doppia 0 e la radice tripla 1, e con coefficiente direttore $-2$.
:::
