---
title: "Asintoti verticali e buchi"
source: content/S17-functions-and-graphs/11-rational-functions/02-rfn-vertical.md
source_hash: "8d804e5b"
translator: agent
reviewed_by: ""
---

Una funzione razionale non ha valore in una radice del suo denominatore. Vicino a un numero di questo tipo possono accadere due cose. I valori possono crescere oltre ogni limite, come per $\frac1x$ vicino a 0. Oppure possono avvicinarsi a un singolo numero, come per $\frac{x^2 - 1}{x - 1} = x + 1$ vicino a 1. In questa sezione impariamo a distinguere i due casi dalla formula.

## Asintoti verticali

::: definition def:rfn-vertical (Asintoto verticale)
Sia $f$ una funzione definita in ogni $x$ tale che $0 < |x - a| < r$, per un certo numero $r > 0$. La retta $x = a$ è un asintoto verticale del grafico di $f$ quando per ogni numero $M > 0$ esiste un numero $\delta > 0$ tale che
$$ |f(x)| > M \quad \text{per ogni } x \text{ con } 0 < |x - a| < \delta. $$
:::

A parole: possiamo rendere $|f(x)|$ grande quanto vogliamo prendendo $x$ abbastanza vicino ad $a$, ma diverso da $a$. Il grafico allora sale o scende lungo la retta $x = a$. La retta $x = a$ è un **asintoto verticale**. Per la @prop:rfn-reciprocal[part 4], l'asse $y$, cioè $x = 0$, è un asintoto verticale di $\frac1x$: per un dato $M$ funziona il numero $\delta = \frac1M$.

::: lemma lem:rfn-near-value (Un polinomio resta vicino al proprio valore)
Sia $g$ un polinomio con $g(a) \ne 0$. Allora esiste un numero $\delta > 0$ tale che
$$ \tfrac12 |g(a)| < |g(x)| < 2\,|g(a)| \quad \text{per ogni } x \text{ con } |x - a| < \delta. $$
:::

::: proof
Sia $g(a) > 0$. Il polinomio $g(x) - \frac12 g(a)$ vale $\frac12 g(a) > 0$ in $a$. Per il @lem:pgr-near resta positivo per $|x - a| < \delta_1$, per un opportuno $\delta_1 > 0$. Quindi in quell'intervallo $g(x) > \frac12 g(a) > 0$. Allo stesso modo il polinomio $2g(a) - g(x)$ vale $g(a) > 0$ in $a$, quindi è positivo per $|x - a| < \delta_2$. Sia $\delta$ il più piccolo tra $\delta_1$ e $\delta_2$. Per $|x - a| < \delta$ si ha $\frac12 g(a) < g(x) < 2g(a)$ e tutti questi numeri sono positivi. Se $g(a) < 0$, applichiamo il risultato a $-g$.
:::

::: theorem thm:rfn-vertical (Radici del denominatore)
Sia $f(x) = \frac{p(x)}{q(x)}$, dove $p$ e $q$ sono polinomi, e sia $a$ una radice di $q$ di molteplicità $k$, così che $q(x) = (x - a)^k s(x)$ con $s(a) \ne 0$. Supponiamo che $p(a) \ne 0$. Allora:

1. la retta $x = a$ è un asintoto verticale del grafico di $f$;
2. vicino ad $a$, il segno di $f(x)$ è il segno di $\frac{p(a)}{s(a)}$ moltiplicato per il segno di $(x - a)^k$. Quindi se $k$ è dispari, $f$ ha segni opposti sui due lati di $a$, e se $k$ è pari, $f$ ha lo stesso segno su entrambi i lati.
:::

::: proof
Il polinomio $q$ ha un numero finito di radici, quindi esiste un $r > 0$ tale che $q(x) \ne 0$ per $0 < |x - a| < r$. Quindi lì $f$ è definita, come richiede la definizione.

Applichiamo il @lem:rfn-near-value a $p$ e a $s$, e sia $\delta_0$ il più piccolo dei due numeri $\delta$ che si ottengono. Per $|x - a| < \delta_0$ si ha $|p(x)| > \frac12 |p(a)|$ e $|s(x)| < 2|s(a)|$, e $p(x)$ e $s(x)$ hanno i segni di $p(a)$ e $s(a)$. Poniamo $K = \frac{|p(a)|}{4|s(a)|}$. Per $0 < |x - a| < \delta_0$,
$$ |f(x)| = \frac{|p(x)|}{|x - a|^k \, |s(x)|} > \frac{\frac12 |p(a)|}{|x - a|^k \cdot 2|s(a)|} = \frac{K}{|x - a|^k}. $$

1. Sia $M > 0$ e sia $\delta$ il più piccolo tra i numeri $\delta_0$, 1 e $\frac{K}{M}$. Se $0 < |x - a| < \delta$, allora $|x - a| < 1$, quindi $|x - a|^k \le |x - a|$, e
$$ |f(x)| > \frac{K}{|x - a|^k} \ge \frac{K}{|x - a|} > \frac{K}{K/M} = M. $$

2. Per $0 < |x - a| < \delta_0$, $f(x) = \frac{p(x)}{s(x)} \cdot \frac{1}{(x - a)^k}$. Il primo fattore ha il segno di $\frac{p(a)}{s(a)}$ e il secondo ha il segno di $(x - a)^k$. Questa potenza è positiva per $x > a$. Per $x < a$ è negativa se $k$ è dispari e positiva se $k$ è pari.
:::

La seconda parte ci dice la direzione su ciascun lato. Sul lato in cui $f$ è positiva, il grafico sale lungo l'asintoto; sul lato in cui $f$ è negativa, scende. La @fig:rfn-vertical mostra i tre casi.

::: figure fig:rfn-vertical {fig=s17-rfn-vertical width=1}
Asintoti verticali in $x = 1$, tratteggiati. (a) $y = \frac{x + 1}{x - 1}$: una radice semplice del denominatore, quindi il grafico scende a sinistra e sale a destra. (b) $y = \frac{x + 1}{(x - 1)^2}$: una radice doppia, e il grafico sale su entrambi i lati. (c) $y = -\frac{x + 1}{(x - 1)^2}$: una radice doppia, e il grafico scende su entrambi i lati.
:::

::: example ex:rfn-vertical-find (Due asintoti e i loro lati)
Sia $f(x) = \frac{x + 1}{x^2 - 4} = \frac{x + 1}{(x - 2)(x + 2)}$. Il numeratore non è 0 né in 2 né in $-2$, quindi le rette $x = 2$ e $x = -2$ sono asintoti verticali.

In $a = 2$: $k = 1$, $s(x) = x + 2$ e $\frac{p(2)}{s(2)} = \frac34 > 0$. Quindi $f(x) > 0$ vicino a 2 a destra e $f(x) < 0$ vicino a 2 a sinistra. Il grafico sale a destra della retta $x = 2$ e scende a sinistra.

In $a = -2$: $k = 1$, $s(x) = x - 2$ e $\frac{p(-2)}{s(-2)} = \frac{-1}{-4} = \frac14 > 0$. Anche qui il grafico sale a destra di $x = -2$ e scende a sinistra. Una verifica: $f(-1.9) = \frac{-0.9}{(-3.9)(0.1)} \approx 2.3 > 0$.
:::

## Buchi

Quando $p(a) = 0$ e $q(a) = 0$, il teorema non dice nulla. Allora $x - a$ è un fattore comune di $p$ e $q$ (@thm:rft-factor), e possiamo semplificarlo. Semplifichiamo finché non resta nessuna radice comune.

::: theorem thm:rfn-lowest (Frazione ai minimi termini)
Sia $f(x) = \frac{p(x)}{q(x)}$, dove $p$ e $q$ sono polinomi e nessuno dei due è il polinomio nullo. Allora esistono polinomi $p_1$ e $q_1$ senza radici comuni tali che:

1. $f(x) = \frac{p_1(x)}{q_1(x)}$ per ogni $x$ nel dominio di $f$;
2. ogni radice di $q_1$ è una radice di $q$.
:::

::: proof
Se $p$ e $q$ non hanno radici comuni, prendiamo $p_1 = p$ e $q_1 = q$. Altrimenti sia $a$ una radice comune. Per il teorema di Ruffini, $p(x) = (x - a)u(x)$ e $q(x) = (x - a)v(x)$. Per $x$ nel dominio, $q(x) \ne 0$, quindi $x \ne a$ e $v(x) \ne 0$, e
$$ \frac{p(x)}{q(x)} = \frac{(x - a)u(x)}{(x - a)v(x)} = \frac{u(x)}{v(x)}. $$
Ogni radice di $v$ è una radice di $q$. Il grado di $v$ è inferiore di uno al grado di $q$. Ripetiamo il passo con $u$ e $v$. A ogni passo il grado del denominatore diminuisce, quindi dopo un numero finito di passi non resta nessuna radice comune.
:::

Diciamo che $\frac{p_1}{q_1}$ è ai minimi termini. Il dominio di $f$ può essere più piccolo del dominio di $\frac{p_1}{q_1}$: una radice $a$ di $q$ può essere sparita dal denominatore. Allora $\frac{p_1}{q_1}$ ha un valore in $a$, ma $f$ non ne ha.

::: definition def:rfn-hole (Buco)
Sia $f$ una funzione razionale e sia $\frac{p_1}{q_1}$ una frazione ai minimi termini con $f(x) = \frac{p_1(x)}{q_1(x)}$ per ogni $x$ nel dominio di $f$. Sia $a$ un numero che non appartiene al dominio di $f$, con $q_1(a) \ne 0$. Allora il grafico di $f$ ha un buco nel punto $\left(a, \frac{p_1(a)}{q_1(a)}\right)$.
:::

Un **buco** è un singolo punto che manca a una curva. Vicino ad $a$ il grafico di $f$ è il grafico di $\frac{p_1}{q_1}$, una curva senza interruzioni, dalla quale è stato rimosso l'unico punto sopra $a$. Il punto del buco non dipende dalla scelta di $\frac{p_1}{q_1}$. Se $\frac{p_2}{q_2}$ è un'altra frazione di questo tipo, allora $p_1 q_2 - p_2 q_1$ ha infinite radici, tutti i numeri del dominio, quindi è il polinomio nullo (@cor:rft-zero), e $\frac{p_1(a)}{q_1(a)} = \frac{p_2(a)}{q_2(a)}$.

::: theorem thm:rfn-hole-or-asymptote (Buco o asintoto)
Sia $f$ una funzione razionale con $f = \frac{p_1}{q_1}$ ai minimi termini sul suo dominio, come nel @thm:rfn-lowest, e sia $a$ un numero che non appartiene al dominio di $f$. Se $q_1(a) \ne 0$, il grafico di $f$ ha un buco in $a$. Se $q_1(a) = 0$, la retta $x = a$ è un asintoto verticale del grafico di $f$.
:::

::: proof
Il primo caso è la @def:rfn-hole. Nel secondo caso $p_1(a) \ne 0$, poiché $p_1$ e $q_1$ non hanno radici comuni. Per il @thm:rfn-vertical, $x = a$ è un asintoto verticale di $\frac{p_1}{q_1}$. Al dominio di $f$ manca solo un numero finito di valori, quindi per $x$ abbastanza vicino ad $a$ e con $x \ne a$ si ha $f(x) = \frac{p_1(x)}{q_1(x)}$. Quindi $x = a$ è un asintoto verticale anche di $f$.
:::

::: example ex:rfn-hole (Un buco e un asintoto)
Sia $f(x) = \frac{x^2 - 1}{x^2 - x - 2}$. Scomponiamo: $f(x) = \frac{(x - 1)(x + 1)}{(x - 2)(x + 1)}$. Il dominio è formato da tutti i valori di $x$ tranne 2 e $-1$. Il fattore comune $x + 1$ si semplifica, e $f(x) = \frac{x - 1}{x - 2}$ sul dominio, ai minimi termini.

In $-1$ il nuovo denominatore è $-3 \ne 0$, quindi il grafico ha un buco in $\left(-1, \frac{-2}{-3}\right) = \left(-1, \frac23\right)$. In 2 il nuovo denominatore è 0, quindi $x = 2$ è un asintoto verticale. Poiché $\frac{x - 1}{x - 2} = 1 + \frac{1}{x - 2}$, il grafico è un'iperbole traslata con centro $(2, 1)$ e un punto mancante (@fig:rfn-hole).
:::

::: figure fig:rfn-hole {fig=s17-rfn-hole width=0.6}
Il grafico di $y = \frac{x^2 - 1}{x^2 - x - 2}$. È l'iperbole $y = 1 + \frac{1}{x - 2}$ con l'asintoto verticale $x = 2$ (tratteggiato), e con un buco in $\left(-1, \frac23\right)$, disegnato come un cerchietto vuoto.
:::

::: pitfall pit:rfn-every-root (Non ogni radice dà un asintoto)
«Gli asintoti verticali sono nelle radici del denominatore» è vero solo per una frazione ai minimi termini. Per $\frac{x^2 - 4}{x - 2}$ il denominatore è 0 in 2, ma il grafico è la retta $y = x + 2$ con un buco in $(2, 4)$. Una radice comune non dà sempre nemmeno un buco: $\frac{x - 1}{(x - 1)^2} = \frac{1}{x - 1}$ conserva l'asintoto $x = 1$. Semplifica sempre i fattori comuni e tieni l'elenco dei numeri che hai tolto dal dominio.
:::

::: check chk:rfn-vertical
1. Trova gli asintoti verticali e i buchi di $\frac{x - 3}{x^2 - 9}$, di $\frac{x^2 + 1}{x^2 - 1}$ e di $\frac{x}{x^3 - x}$.
2. Per $f(x) = \frac{2 - x}{(x + 1)^2}$, il grafico sale o scende da ciascun lato di $x = -1$?
3. Trova una funzione razionale il cui grafico abbia l'asintoto verticale $x = 3$ e un buco in $(1, 2)$, e nessun altro asintoto verticale o buco.
:::
