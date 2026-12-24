---
title: La ricerca delle radici razionali
source: content/S17-functions-and-graphs/09-rational-roots/03-rrt-search.md
source_hash: "84864963"
translator: agent
reviewed_by: ""
---

Trova tutte le radici razionali di
$$ f(x) = 2x^4 - x^3 - 8x^2 + x + 6. $$
Il numeratore di una radice divide 6 e il denominatore divide 2. Quindi ci sono dodici candidati: $\pm 1$, $\pm 2$, $\pm 3$, $\pm 6$, $\pm\frac{1}{2}$ e $\pm\frac{3}{2}$. Potremmo calcolare dodici valori di un polinomio di grado 4. Ma dopo la prima radice possiamo dividere, e il quoziente ha grado minore. I suoi valori sono più facili da calcolare e ha meno radici da trovare. In questa sezione organizziamo la ricerca in questo modo.

## Radici candidate

::: definition def:rrt-candidate (Radice candidate)
Sia $f(x) = a_nx^n + \cdots + a_0$ un polinomio a coefficienti interi, con $n \ge 1$, $a_n \ne 0$ e $a_0 \ne 0$. Una **radice candidata** di $f$ è un numero $\frac{p}{q}$ o $-\frac{p}{q}$, dove $p$ è un divisore positivo di $a_0$ e $q$ è un divisore positivo di $a_n$.
:::

Per il @thm:rrt-rational-root, ogni radice razionale di $f$ è una radice candidata. Coppie diverse possono dare lo stesso candidato, come $\frac{2}{2} = \frac{1}{1}$: elenchiamo ogni numero una sola volta.

Due fatti rendono la ricerca più breve. Il primo ci dice quali candidati dobbiamo ancora considerare dopo una divisione.

::: proposition prop:rrt-quotient (Le radici del quoziente)
Sia $f(x) = (x - a)\,g(x)$. Allora ogni radice di $g$ è una radice di $f$, e ogni radice di $f$ diversa da $a$ è una radice di $g$.
:::

::: proof
Se $g(b) = 0$, allora $f(b) = (b - a) \cdot 0 = 0$. Se $f(b) = 0$ e $b \ne a$, allora $(b - a)\,g(b) = 0$ con $b - a \ne 0$. Per la legge di annullamento del prodotto (@thm:zp-zero-product), $g(b) = 0$.
:::

Quindi dopo aver trovato una radice $a$ e aver diviso, proviamo i candidati di $f$ sul quoziente $g$. Saltiamo i candidati già scartati per $f$, poiché una radice di $g$ è una radice di $f$. Se $a$ è un intero, allora anche $g$ ha coefficienti interi, per la @prop:pdiv-integer.

In alcuni casi il secondo fatto elimina tutti i candidati positivi o tutti quelli negativi.

::: proposition prop:rrt-positive (Segni dei coefficienti)
Sia $f$ un polinomio non nullo.

(a) Se nessun coefficiente di $f$ è negativo, allora $f$ non ha radici positive.

(b) Se nessun coefficiente di $f(-x)$ è negativo, allora $f$ non ha radici negative.
:::

::: proof
(a) Sia $x > 0$. Ogni termine $a_kx^k$ è un prodotto di un numero $a_k \ge 0$ e un numero $x^k > 0$, quindi non è negativo. Almeno un coefficiente $a_k$ è positivo, e il suo termine è positivo. Quindi $f(x) > 0$ e $x$ non è una radice.

(b) Sia $g(x) = f(-x)$. Per (a), $g$ non ha radici positive. Se $b < 0$ fosse una radice di $f$, allora $g(-b) = f(b) = 0$ e $-b > 0$ sarebbe una radice positiva di $g$.
:::

Per trovare $f(-x)$, cambia il segno di ogni coefficiente di una potenza dispari. Per esempio, se $f(x) = 6x^3 - 11x^2 + 6x - 1$, allora
$$ f(-x) = -6x^3 - 11x^2 - 6x - 1. $$
Qui tutti i coefficienti sono negativi. Quindi $-f(-x)$ non ha coefficienti negativi e ha le stesse radici di $f(-x)$. Quindi $f$ non ha radici negative. In generale, $f$ non ha radici negative quando i suoi coefficienti hanno segni alternati, dal coefficiente direttore al termine noto, senza coefficienti nulli.

## Due ricerche

::: example ex:rrt-search-cubic (Una cubica con tre frazioni)
Trova le radici di $f(x) = 6x^3 - 11x^2 + 6x - 1$.

Il numeratore divide 1 e il denominatore divide 6. Quindi i candidati sono $\pm 1$, $\pm\frac{1}{2}$, $\pm\frac{1}{3}$ e $\pm\frac{1}{6}$. I segni dei coefficienti si alternano, quindi per la @prop:rrt-positive non c'è nessuna radice negativa. Restano quattro candidati, come nella @fig:rrt-search.

Proviamo 1: $6 - 11 + 6 - 1 = 0$. La regola di Ruffini con $x - 1$ dà la riga inferiore $6, -5, 1, 0$. Quindi
$$ f(x) = (x - 1)\left(6x^2 - 5x + 1\right) = (x - 1)(2x - 1)(3x - 1). $$
Le radici sono 1, $\frac{1}{2}$ e $\frac{1}{3}$. Il candidato $\frac{1}{6}$ non è una radice.
:::

::: figure fig:rrt-search {fig=s17-rrt-search width=0.8}
I candidati per $6x^3 - 11x^2 + 6x - 1$. I segni dei coefficienti si alternano, quindi i quattro candidati negativi vengono eliminati. Tra i candidati positivi, 1, $\frac{1}{2}$ e $\frac{1}{3}$ sono radici, mentre $\frac{1}{6}$ non lo è.
:::

::: example ex:rrt-search-quartic (L'equazione di quarto grado dell'apertura)
Ora torniamo a $f(x) = 2x^4 - x^3 - 8x^2 + x + 6$ con i suoi dodici candidati.

Il valore in 1 è $2 - 1 - 8 + 1 + 6 = 0$. La regola di Ruffini sui coefficienti $2, -1, -8, 1, 6$ con $x - 1$ dà la riga inferiore $2, 1, -7, -6, 0$. Quindi
$$ f(x) = (x - 1)\,g(x), \qquad g(x) = 2x^3 + x^2 - 7x - 6. $$
Proviamo di nuovo 1, ora in $g$: $g(1) = 2 + 1 - 7 - 6 = -10$, quindi 1 non è una radice di $g$. Poi proviamo $-1$: $g(-1) = -2 + 1 + 7 - 6 = 0$. La regola di Ruffini su $2, 1, -7, -6$ con $x + 1$ dà $2, -1, -6, 0$. Quindi
$$ g(x) = (x + 1)\left(2x^2 - x - 6\right) = (x + 1)(x - 2)(2x + 3). $$
L'ultimo passo è la scomposizione di un polinomio di secondo grado, vista in S15. In tutto,
$$ 2x^4 - x^3 - 8x^2 + x + 6 = (x - 1)(x + 1)(x - 2)(2x + 3). $$
Le radici sono 1, $-1$, 2 e $-\frac{3}{2}$. La @fig:rrt-quotient confronta i grafici di $f$ e $g$.
:::

::: figure fig:rrt-quotient {fig=s17-rrt-quotient width=1}
(a) Il grafico di $f(x) = 2x^4 - x^3 - 8x^2 + x + 6$ interseca l'asse $x$ in $-\frac{3}{2}$, $-1$, 1 e 2. (b) Il quoziente $g(x) = 2x^3 + x^2 - 7x - 6$ ottenuto dopo la divisione per $x - 1$ conserva le altre tre radici.
:::

I passi della ricerca sono questi:

1. Se il termine noto è 0, raccogli il fattore $x$ quante volte è possibile.
2. Elenca i candidati. Elimina quelli positivi o quelli negativi con la @prop:rrt-positive, se possibile.
3. Prova i candidati, prima gli interi, poiché i loro valori sono più facili da calcolare.
4. Per ogni radice $a$, dividi per $x - a$ con la regola di Ruffini e continua con il quoziente. Prova di nuovo la radice $a$ nel quoziente.
5. Quando il quoziente è di secondo grado, usa la scomposizione o la formula di S15.

## Quando la ricerca non trova nulla

Se nessun candidato è una radice, allora il polinomio non ha radici razionali. Per una cubica questo dice qualcosa in più.

::: proposition prop:rrt-cubic-factor (Una cubica senza radici razionali)
Sia $f$ un polinomio di grado 3 a coefficienti razionali e senza radici razionali. Allora $f$ non è un prodotto di due polinomi di grado maggiore o uguale a 1 a coefficienti razionali.
:::

::: proof
Supponiamo che $f = gh$, dove $g$ e $h$ hanno coefficienti razionali e grado maggiore o uguale a 1. Per la @prop:poly-degree-product, la somma dei due gradi è 3. Quindi uno dei due è 1, diciamo $g(x) = cx + d$ con $c \ne 0$ e $d$ razionali. Allora $-\frac{d}{c}$ è razionale e $f\left(-\frac{d}{c}\right) = 0 \cdot h\left(-\frac{d}{c}\right) = 0$. Questa è una radice razionale di $f$, una contraddizione.
:::

::: example ex:rrt-no-rational (Un controesempio: la ricerca non trova nulla)
Sia $f(x) = x^3 - 2$. I candidati sono $\pm 1$ e $\pm 2$, con i valori
$$ f(1) = -1, \qquad f(-1) = -3, \qquad f(2) = 6, \qquad f(-2) = -10. $$
Nessun candidato è una radice, quindi la ricerca termina senza produrre un fattore. Per la @prop:rrt-cubic-factor, $x^3 - 2$ non è un prodotto di polinomi di grado minore a coefficienti razionali. La radice reale $\sqrt[3]{2}$ è irrazionale. Per questo polinomio il metodo mostra soltanto che non esiste nessuna radice razionale.
:::

::: pitfall pit:rrt-repeated (Una radice può ripresentarsi)
Sia $f(x) = x^3 - 3x - 2$. I candidati sono $\pm 1$ e $\pm 2$, e $f(-1) = -1 + 3 - 2 = 0$. La regola di Ruffini su $1, 0, -3, -2$ con $x + 1$ dà $1, -1, -2, 0$, quindi il quoziente è $x^2 - x - 2$. Se togliamo $-1$ dall'elenco dopo il primo successo, rischiamo di non accorgerci che il quoziente ha di nuovo la radice $-1$: $x^2 - x - 2 = (x + 1)(x - 2)$. Quindi
$$ x^3 - 3x - 2 = (x + 1)^2(x - 2). $$
Prova sempre di nuovo una radice nel quoziente. Il Capitolo 10 mostra che il grafico tocca l'asse in una radice multipla come questa.
:::

::: check chk:rrt-search
1. Trova tutte le radici razionali di $3x^3 - 4x^2 - 5x + 2$ e scomponilo.
2. Perché $x^5 + 3x^3 + x + 7$ non ha radici positive?
3. Dimostra che $x^3 - 4x + 2$ non è un prodotto di due polinomi di grado minore a coefficienti razionali.
:::
