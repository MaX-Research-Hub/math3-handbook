---
title: Radici intere
source: content/S17-functions-and-graphs/09-rational-roots/01-rrt-integer.md
source_hash: "06a785a0"
translator: agent
reviewed_by: ""
---

Cerca le radici intere di $f(x) = x^3 - 7x - 6$. Supponiamo che un intero $r$ sia una radice. Allora $r^3 - 7r - 6 = 0$, quindi
$$ r\left(r^2 - 7\right) = 6. $$
Il numero $r^2 - 7$ è un intero, quindi $r$ è un divisore di 6. I divisori di 6 sono $\pm 1$, $\pm 2$, $\pm 3$ e $\pm 6$. Solo questi otto interi possono essere radici, e li verifichiamo:
$$ f(-1) = -1 + 7 - 6 = 0, \qquad f(-2) = -8 + 14 - 6 = 0, \qquad f(3) = 27 - 21 - 6 = 0. $$
Quindi $-1$, $-2$ e 3 sono radici. Il grado è 3, quindi per il @thm:rft-at-most-n non ci sono altre radici, e $f(x) = (x + 1)(x + 2)(x - 3)$. La @fig:rrt-integer mostra il grafico. In questa sezione estendiamo questo ragionamento a ogni polinomio a coefficienti interi.

::: figure fig:rrt-integer {fig=s17-rrt-integer width=0.8}
Il grafico di $f(x) = x^3 - 7x - 6$. I divisori di 6 da $-3$ a 3 sono segnati sull'asse $x$. Il grafico attraversa l'asse in $-2$, $-1$ e 3. Per il divisore 2 il valore è $f(2) = -12$, quindi 2 non è una radice.
:::

## Polinomi a coefficienti interi

In questo capitolo usiamo la lettera $f$ per un polinomio. Le lettere $p$ e $q$ servono per il numeratore e il denominatore di una frazione.

::: definition def:rrt-integer-poly (Polinomio a coefficienti interi)
Un **polinomio a coefficienti interi** è un polinomio
$$ f(x) = a_nx^n + a_{n-1}x^{n-1} + \cdots + a_1x + a_0 $$
in cui tutti i coefficienti $a_n, a_{n-1}, \ldots, a_1, a_0$ sono interi.
:::

Per esempio, $2x^3 + 3x^2 - 8x + 3$, $x^2 - 2$ e $x^3 - 7x - 6$ hanno coefficienti interi. I polinomi $x^2 - \frac{5}{2}x + 1$ e $x^2 - \sqrt{2}\,x$ no.

Un polinomio a coefficienti razionali è facile da trasformare in uno a coefficienti interi. Moltiplicalo per un denominatore comune dei suoi coefficienti. Per esempio,
$$ 6\left(x^2 - \tfrac{5}{6}x + \tfrac{1}{6}\right) = 6x^2 - 5x + 1. $$
Un numero $a$ è una radice di $f$ esattamente quando è una radice di $6f$, poiché $6f(a) = 0$ esattamente quando $f(a) = 0$. Quindi i due polinomi hanno le stesse radici, e ogni risultato di questo capitolo vale anche per i polinomi a coefficienti razionali, dopo questo primo passo.

Il valore di un polinomio a coefficienti interi in un intero è un intero, poiché somme e prodotti di interi sono interi.

## Il teorema sulle radici intere

Il ragionamento dell'esempio iniziale funziona per ogni polinomio a coefficienti interi. Si porta il termine noto da una parte e si raccoglie il fattore $r$ negli altri termini.

::: theorem thm:rrt-integer (Le radici intere dividono il termine noto)
Sia $f(x) = a_nx^n + \cdots + a_1x + a_0$ un polinomio a coefficienti interi, con $n \ge 1$ e $a_0 \ne 0$. Se un intero $r$ è una radice di $f$, allora $r$ divide $a_0$.
:::

::: proof
Da $f(r) = 0$ ricaviamo
$$ a_0 = -\left(a_nr^n + a_{n-1}r^{n-1} + \cdots + a_1r\right) = -r\left(a_nr^{n-1} + a_{n-1}r^{n-2} + \cdots + a_1\right). $$
Il numero nell'ultima parentesi è un intero, poiché è ottenuto da interi tramite somme e prodotti. Chiamiamolo $m$. Allora $a_0 = -rm = r \cdot (-m)$, quindi $r$ divide $a_0$.
:::

Il teorema richiede $a_0 \ne 0$. Se $a_0 = 0$, allora 0 è una radice e $x$ è un fattore: $f(x) = x\,g(x)$. Ogni intero divide 0, quindi il teorema non darebbe alcuna informazione. In questo caso togliamo il fattore $x$ tutte le volte che è possibile e applichiamo il teorema al quoziente. Per esempio, $x^4 - 3x^3 + 2x^2 = x^2\left(x^2 - 3x + 2\right)$, e le radici intere del quoziente dividono 2.

::: example ex:rrt-integer-examples (Trovare le radici intere)
(a) Sia $f(x) = x^4 - 5x^2 + 4$. Una radice intera divide 4, quindi è uno tra $\pm 1$, $\pm 2$ e $\pm 4$. Compaiono solo potenze pari, quindi $f(-r) = f(r)$. Qui $f(1) = 1 - 5 + 4 = 0$, $f(2) = 16 - 20 + 4 = 0$ e $f(4) = 256 - 80 + 4 = 180$. Quindi le radici intere sono $\pm 1$ e $\pm 2$. Sono quattro radici di un polinomio di grado 4, quindi
$$ x^4 - 5x^2 + 4 = (x - 1)(x + 1)(x - 2)(x + 2). $$

(b) Sia $f(x) = x^3 + 2x^2 + 3x + 6$. Una radice intera divide 6. Tutti i coefficienti sono positivi, quindi $f(r) > 0$ per ogni $r > 0$, e verifichiamo solo i divisori negativi. Qui $f(-1) = -1 + 2 - 3 + 6 = 4$ e $f(-2) = -8 + 8 - 6 + 6 = 0$. La regola di Ruffini con $x + 2$ dà
$$ x^3 + 2x^2 + 3x + 6 = (x + 2)\left(x^2 + 3\right). $$
Il quoziente $x^2 + 3$ è maggiore o uguale a 3, quindi non ha radici. Perciò $-2$ è l'unica radice.
:::

## Quando l'elenco non contiene radici

L'elenco potrebbe non contenere alcuna radice. Allora il polinomio non ha radici intere, ma può comunque avere altre radici.

::: example ex:rrt-no-integer (Nessuna radice intera)
Sia $f(x) = x^2 - 2$. Una radice intera divide 2, quindi è uno tra $\pm 1$ e $\pm 2$. Ma
$$ f(\pm 1) = 1 - 2 = -1, \qquad f(\pm 2) = 4 - 2 = 2. $$
Nessun valore è 0, quindi $x^2 - 2$ non ha radici intere. Il grafico nella @fig:rrt-no-integer attraversa comunque l'asse $x$ due volte, in $\pm\sqrt{2}$. Quindi $\sqrt{2}$ non è un intero. Lo sapevamo già, poiché $1 < \sqrt{2} < 2$. Nella Sezione 4 lo stesso metodo dimostra molto di più: $\sqrt{2}$ non è nemmeno una frazione.
:::

::: figure fig:rrt-no-integer {fig=s17-rrt-no-integer width=0.8}
La parabola $y = x^2 - 2$. I valori nei quattro candidati $\pm 1$ e $\pm 2$ sono $-1$ e 2, quindi nessuno di loro è una radice. La parabola attraversa l'asse $x$ in $\pm\sqrt{2}$, tra i candidati.
:::

## I coefficienti devono essere interi

::: example ex:rrt-not-integer-coeffs (Un controesempio: frazioni nei coefficienti)
Sia $f(x) = x^2 - \frac{5}{2}x + 1$. Allora $f(2) = 4 - 5 + 1 = 0$, quindi 2 è una radice. Ma 2 non divide il termine noto 1. Questo non contraddice il teorema, perché il coefficiente $-\frac{5}{2}$ non è un intero.

Per usare il teorema, prima si moltiplica per 2. Il polinomio $2x^2 - 5x + 2$ ha le stesse radici e coefficienti interi. Il suo termine noto è 2, e 2 divide 2. Infatti $2x^2 - 5x + 2 = (x - 2)(2x - 1)$. La seconda radice $\frac{1}{2}$ non è un intero, quindi il teorema non dice nulla al riguardo.
:::

::: pitfall pit:rrt-negative (Divisori negativi)
I divisori di 6 non sono solo 1, 2, 3 e 6. Anche i numeri negativi $-1$, $-2$, $-3$ e $-6$ dividono 6, e sono candidati. Nell'@ex:rrt-integer-examples (b), l'unica radice è $-2$. Un elenco dei soli divisori positivi non la conterrebbe, e concluderemmo a torto che non ci sono radici intere.
:::

::: check chk:rrt-integer
1. Elenca gli interi che possono essere radici di $x^3 - 4x^2 + x + 6$. Poi trova tutte le sue radici.
2. Il numero 4 può essere una radice di $x^3 + 5x - 10$? Rispondi senza calcolare il valore.
3. Dimostra che $x^3 - x + 3$ non ha radici intere.
:::
