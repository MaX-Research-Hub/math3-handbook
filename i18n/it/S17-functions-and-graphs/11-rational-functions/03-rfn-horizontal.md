---
title: "Asintoti orizzontali"
source: content/S17-functions-and-graphs/11-rational-functions/03-rfn-horizontal.md
source_hash: "4673802a"
translator: agent
reviewed_by: ""
---

La concentrazione $c(t) = \frac{30t}{t + 20}$ dell'inizio del capitolo si avvicina a 30 quando $t$ è grande. In questa sezione rendiamo preciso il significato di «si avvicina» e troviamo il numero a partire dai gradi e dai coefficienti direttori del numeratore e del denominatore.

## La definizione

::: definition def:rfn-horizontal (Asintoto orizzontale)
Sia $f$ una funzione definita in ogni $x > r$, per un certo numero $r$. La retta $y = c$ è un asintoto orizzontale del grafico di $f$ all'estremo destro quando per ogni numero $\varepsilon > 0$ esiste un numero $M$ tale che
$$ |f(x) - c| < \varepsilon \quad \text{per ogni } x > M. $$
All'estremo sinistro la definizione è la stessa, con $x < -M$ al posto di $x > M$.
:::

A parole: la differenza tra $f(x)$ e $c$ è piccola quanto vogliamo per tutti gli $x$ abbastanza a destra. Un **asintoto orizzontale** è una retta $y = c$ che è un asintoto all'estremo destro, all'estremo sinistro, o a entrambi. Il numero $\varepsilon$ è la dimensione della differenza che ammettiamo, e $M$ indica fino a dove dobbiamo andare a destra.

::: example ex:rfn-tank (Dopo quanto tempo il serbatoio è vicino a 30)
Dividiamo $30t$ per $t + 20$: $30t = 30(t + 20) - 600$, quindi
$$ c(t) = 30 - \frac{600}{t + 20}, \qquad 30 - c(t) = \frac{600}{t + 20}. $$
Per $t > -20$ la differenza è positiva, quindi $c(t) < 30$: il grafico sta sotto la retta $c = 30$. La differenza è minore di 1 quando $t + 20 > 600$, cioè quando $t > 580$. È minore di $0.1$ quando $t > 5980$. In generale, per una differenza $\varepsilon$ funziona il numero $M = \frac{600}{\varepsilon} - 20$. Quindi $c = 30$ è un asintoto orizzontale all'estremo destro.
:::

Dopo circa 10 ore la concentrazione differisce da 30 grammi per litro di meno di 1 grammo per litro. Dopo circa 100 ore, la differenza è minore di 0.1 grammi per litro.

## I tre casi

::: theorem thm:rfn-horizontal (Asintoti orizzontali dai gradi)
Sia $f(x) = \frac{p(x)}{q(x)}$, dove $p$ ha grado $m$ e coefficiente direttore $a$, e $q$ ha grado $n$ e coefficiente direttore $b$.

1. Se $m < n$, la retta $y = 0$ è un asintoto orizzontale a entrambi gli estremi.
2. Se $m = n$, la retta $y = \frac{a}{b}$ è un asintoto orizzontale a entrambi gli estremi.
3. Se $m > n$, allora per ogni numero $K > 0$ esiste un numero $M$ tale che $|f(x)| > K$ per ogni $x$ con $|x| > M$. Il grafico non ha asintoto orizzontale.
:::

::: proof
Per la @prop:pdiv-fraction, $f(x) = s(x) + \frac{r(x)}{q(x)}$, dove $s$ e $r$ sono il quoziente e il resto della divisione di $p$ per $q$, e $\frac rq$ è una frazione propria. Per la @prop:pdiv-proper-small esistono numeri positivi $C$ e $M_0$ tali che $q(x) \ne 0$ e $\left|\frac{r(x)}{q(x)}\right| \le \frac{C}{|x|}$ per $|x| \ge M_0$.

1. Se $m < n$, allora $s = 0$ per la @prop:pdiv-quotient-degree, quindi $f(x) = \frac{r(x)}{q(x)}$. Dato $\varepsilon > 0$, sia $M$ il più grande tra $M_0$ e $\frac{C}{\varepsilon}$. Per $|x| > M$ si ha $|f(x)| \le \frac{C}{|x|} < \frac{C}{C/\varepsilon} = \varepsilon$. Questo vale a entrambi gli estremi.

2. Se $m = n$, allora $s$ ha grado 0 e coefficiente direttore $\frac ab$, quindi $s$ è il numero $\frac ab$. Allora $f(x) - \frac ab = \frac{r(x)}{q(x)}$, e va bene lo stesso $M$ del punto 1.

3. Se $m > n$, allora $s$ ha grado $m - n \ge 1$ e coefficiente direttore $\frac ab$. Per il @lem:pgr-tail esiste un $R \ge 1$ tale che $|s(x)| \ge \frac12 \left|\frac ab\right| |x|^{m - n} \ge \frac12 \left|\frac ab\right| |x|$ per $|x| \ge R$. Per $|x| \ge C$ si ha anche $\frac{C}{|x|} \le 1$. Quindi, per $|x|$ maggiore di $R$, $M_0$ e $C$,
$$ |f(x)| \ge |s(x)| - \left|\frac{r(x)}{q(x)}\right| \ge \tfrac12 \left|\tfrac ab\right| |x| - 1. $$
Questo è maggiore di $K$ quando $|x| > \frac{2(K + 1)}{|a/b|}$. Sia $M$ il più grande di questi quattro numeri.

Se $y = c$ fosse un asintoto orizzontale all'estremo destro, potremmo prendere $\varepsilon = 1$ e ottenere $|f(x)| < |c| + 1$ per tutti gli $x$ grandi. Questo contraddice quanto dimostrato, con $K = |c| + 1$. Lo stesso vale per l'estremo sinistro.
:::

La @fig:rfn-horizontal mostra i tre casi.

::: figure fig:rfn-horizontal {fig=s17-rfn-horizontal width=1}
(a) $y = \frac{2x}{x^2 + 1}$: il grado del numeratore è minore, e il grafico si avvicina all'asse $x$ a entrambi gli estremi. (b) $y = \frac{2x^2}{x^2 + 1}$: gradi uguali, e il grafico si avvicina alla retta tratteggiata $y = 2$. (c) $y = \frac{x^3}{x^2 + 1}$: il grado del numeratore è maggiore, e il grafico esce da ogni striscia orizzontale.
:::

::: example ex:rfn-horizontal-find (Leggere i gradi)
(a) $\frac{3x^2 - 1}{2x^2 + x}$: entrambi i gradi sono 2, quindi l'asintoto orizzontale è $y = \frac32$.

(b) $\frac{5x + 1}{x^3 - 2}$: i gradi sono 1 e 3, quindi l'asintoto è $y = 0$.

(c) $\frac{x^2 + 1}{x - 3}$: i gradi sono 2 e 1, quindi non c'è asintoto orizzontale. La Sezione 4 trova una retta obliqua.

(d) $\frac{(1 - 2x)^2}{(x + 1)(3 - x)}$: non serve svolgere i prodotti. I termini di grado massimo sono $(-2x)^2 = 4x^2$ e $x \cdot (-x) = -x^2$, quindi l'asintoto è $y = \frac{4}{-1} = -4$.
:::

## Sopra o sotto l'asintoto

Nel punto 2 la differenza è $f(x) - \frac ab = \frac{r(x)}{q(x)}$. Il suo segno ci dice da quale lato dell'asintoto si trova il grafico, e le sue radici ci dicono dove il grafico incontra l'asintoto.

::: proposition prop:rfn-side (Il lato dell'asintoto)
Sia $f = \frac pq$ con gradi uguali, e sia $f(x) = c + \frac{r(x)}{q(x)}$ con $c = \frac ab$ e $\frac rq$ propria. Allora il grafico di $f$ incontra la retta $y = c$ esattamente per gli $x$ del dominio con $r(x) = 0$. Il grafico sta sopra la retta dove $\frac{r(x)}{q(x)} > 0$ e sotto dove $\frac{r(x)}{q(x)} < 0$. Se $r \ne 0$, allora per $|x|$ grande questo segno coincide con il segno del quoziente dei termini di grado massimo di $r$ e $q$.
:::

::: proof
$f(x) = c$ esattamente quando $\frac{r(x)}{q(x)} = 0$, cioè quando $r(x) = 0$. Sia $k$ il grado di $r$ e sia $e$ il suo coefficiente direttore. Per il @lem:pgr-tail, per $|x|$ grande il polinomio $r(x)$ ha il segno di $e x^k$ e $q(x)$ ha il segno di $b x^n$. Quindi $\frac{r(x)}{q(x)}$ ha il segno di $\frac{e x^k}{b x^n}$.
:::

::: example ex:rfn-cross (Un grafico che attraversa il proprio asintoto)
Sia $f(x) = \frac{2x^2 + x}{x^2 + 1}$. I gradi sono uguali, e $2x^2 + x = 2(x^2 + 1) + x - 2$. Quindi
$$ f(x) = 2 + \frac{x - 2}{x^2 + 1}. $$
La retta $y = 2$ è l'asintoto orizzontale. Il grafico la incontra in $x = 2$, dove $f(2) = \frac{10}{5} = 2$. Per $x > 2$ la differenza $\frac{x - 2}{x^2 + 1}$ è positiva, quindi il grafico sta sopra la retta. Per $x < 2$ la differenza è negativa, quindi il grafico sta sotto la retta, e a sinistra si avvicina alla retta da sotto (@fig:rfn-cross).
:::

::: figure fig:rfn-cross {fig=s17-rfn-cross width=0.7}
Il grafico di $y = \frac{2x^2 + x}{x^2 + 1}$ e il suo asintoto orizzontale $y = 2$, tratteggiato. Il grafico attraversa l'asintoto in $(2, 2)$, sta sopra l'asintoto a destra di 2, e gli si avvicina da sopra all'estremo destro e da sotto all'estremo sinistro.
:::

::: pitfall pit:rfn-never-cross (Un grafico può attraversare il proprio asintoto)
Un asintoto non è una recinzione. La definizione richiede solo che la differenza diventi piccola in lontananza; non dice nulla sulla parte centrale del grafico. Nell'@ex:rfn-cross il grafico attraversa il proprio asintoto orizzontale in $(2, 2)$. Un grafico non può attraversare un asintoto verticale $x = a$, ma solo perché $a$ non appartiene al dominio.
:::

::: check chk:rfn-horizontal
1. Trova gli asintoti orizzontali di $\frac{4x - 3}{2x + 7}$, di $\frac{x^2 - 1}{x^3 + x}$ e di $\frac{x^3}{1 - x^2}$.
2. In quale punto il grafico di $\frac{x^2 + 3x}{x^2 + 1}$ incontra il proprio asintoto orizzontale? Il grafico sta sopra o sotto l'asintoto per $x$ grande e positivo?
3. Per quali $t > 0$ la concentrazione $c(t) = \frac{30t}{t + 20}$ è di almeno 29 grammi per litro?
:::
