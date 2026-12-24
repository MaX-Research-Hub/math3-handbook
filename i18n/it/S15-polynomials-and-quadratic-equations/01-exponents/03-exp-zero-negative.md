---
title: Esponenti zero e negativi
source: content/S15-polynomials-and-quadratic-equations/01-exponents/03-exp-zero-negative.md
source_hash: "bd9884c7"
translator: agent
reviewed_by: ""
---

Guarda le potenze di 2 in fila, da destra a sinistra: $16, 8, 4, 2$. Ogni passo verso sinistra divide per 2. Se continuiamo con la stessa regola, i numeri successivi sono $1, \frac{1}{2}, \frac{1}{4}, \frac{1}{8}$. Gli esponenti diminuiscono di 1 a ogni passo: $4, 3, 2, 1$, e poi $0, -1, -2, -3$ (@fig:exp-ladder). Quindi lo schema suggerisce che $2^0 = 1$, $2^{-1} = \frac{1}{2}$, $2^{-2} = \frac{1}{4}$ e $2^{-3} = \frac{1}{8}$.

::: figure fig:exp-ladder {fig=s15-exp-ladder width=1}
Le potenze di 2 da $2^{-3}$ a $2^4$. Ogni passo verso destra moltiplica per 2 e aggiunge 1 all'esponente. Ogni passo verso sinistra divide per 2 e sottrae 1 all'esponente. Il passo da $2^1$ a $2^0$ dà $2 \div 2 = 1$.
:::

Ma uno schema non è una dimostrazione. La @def:exp-power non dà alcun significato a $2^0$ o $2^{-3}$: non possiamo moltiplicare 0 fattori, né $-3$ fattori. Quindi siamo liberi di scegliere un significato. Lo scegliamo in modo che le [[laws-of-exponents|proprietà delle potenze]] continuino a valere.

## Perché $a^0$ deve essere 1

Supponi che $a \ne 0$ e che la proprietà del prodotto $a^m a^n = a^{m+n}$ debba valere anche per $n = 0$. Allora $a^1 \cdot a^0 = a^{1+0} = a^1$, quindi $a \cdot a^0 = a$. Dividi entrambi i membri per $a$: puoi farlo perché $a \ne 0$. Si ottiene $a^0 = 1$. Quindi c'è un'unica scelta che mantiene la proprietà del prodotto.

::: definition def:exp-zero (Esponente zero)
Per ogni numero $a \ne 0$, la potenza con **esponente zero** è
$$ a^0 = 1. $$
:::

Quindi $5^0 = 1$, $(-3)^0 = 1$ e $\left(\frac{2}{7}\right)^0 = 1$. La base deve essere diversa da 0; dell'espressione $0^0$ parla l'@rem:exp-zero-zero.

## Perché $a^{-n}$ deve essere $\frac{1}{a^n}$

Sia di nuovo $a \ne 0$ e sia $n \ge 1$ un numero intero. Se la proprietà del prodotto deve valere per gli esponenti $n$ e $-n$, allora $a^n \cdot a^{-n} = a^{n + (-n)} = a^0 = 1$. Dividi per $a^n$, che non è 0. Si ottiene $a^{-n} = \frac{1}{a^n}$. Anche qui c'è un'unica scelta possibile.

::: definition def:exp-negative (Esponente negativo)
Sia $a \ne 0$ e sia $n \ge 1$ un numero intero. La potenza con **esponente negativo** $-n$ è
$$ a^{-n} = \frac{1}{a^n}. $$
:::

Quindi un esponente negativo indica il reciproco di una potenza. La @fig:exp-halving mostra gli stessi numeri come aree: un quadrato unitario dimezzato una, due e tre volte.

::: figure fig:exp-halving {fig=s15-exp-halving width=0.95}
Un quadrato unitario dimezzato più volte. Le parti ombreggiate hanno aree $2^{-1} = \frac{1}{2}$, $2^{-2} = \frac{1}{4}$ e $2^{-3} = \frac{1}{8}$. Lo stesso accade alla faccia superiore del foglio piegato nella @fig:exp-opening.
:::

::: example ex:exp-negative
(a) $2^{-3} = \frac{1}{2^3} = \frac{1}{8}$.

(b) $10^{-2} = \frac{1}{100} = 0.01$.

(c) $(-4)^{-1} = \frac{1}{-4} = -\frac{1}{4}$.

(d) $\left(\frac{2}{3}\right)^{-2} = \frac{1}{\left(\frac{2}{3}\right)^2} = \frac{1}{\frac{4}{9}} = \frac{9}{4}$.

(e) $\frac{1}{x^{-5}} = \frac{1}{\frac{1}{x^5}} = x^5$ per $x \ne 0$.
:::

La parte (d) mostra una scorciatoia: una frazione elevata a un esponente negativo è il suo reciproco elevato all'esponente positivo, $\left(\frac{a}{b}\right)^{-n} = \left(\frac{b}{a}\right)^n$ per $a, b \ne 0$. La parte (e) mostra che un fattore con esponente negativo può passare dal denominatore al numeratore, e il segno dell'esponente cambia.

::: pitfall pit:exp-negative-sign ($2^{-3}$ è un numero negativo?)
No. Il segno meno sta nell'esponente, non davanti al numero. $2^{-3} = \frac{1}{8}$ è positivo, e non è $-8$ né $-6$. Una base positiva dà una potenza positiva per ogni esponente.
:::

::: remark rem:exp-zero-zero (Le potenze di 0)
Per $n \ge 1$, $0^n = 0$. Ma $0^{-1}$ sarebbe $\frac{1}{0}$, che non ha significato, quindi 0 non ha potenze negative. Per $0^0$, il ragionamento precedente non funziona: da $0 \cdot 0^0 = 0$ non possiamo ricavare $0^0$, poiché non possiamo dividere per 0. In questo libro non usiamo $0^0$. Nei libri successivi a volte si pone $0^0 = 1$, perché rende più brevi alcune formule. Questa convenzione è una scelta, non un fatto che dimostriamo.
:::

## Le proprietà per tutti gli esponenti interi

Le definizioni sono state scelte per mantenere la proprietà del prodotto in due casi particolari. Ora dimostriamo che tutte e cinque le proprietà valgono per tutti gli esponenti interi. Ricorda che gli interi sono i numeri $\ldots, -2, -1, 0, 1, 2, \ldots$ (S10, Capitolo 1).

Prima serve un piccolo risultato, che useremo più volte.

::: lemma lem:exp-reciprocal (Il reciproco di una potenza)
Sia $a \ne 0$. Allora $a^{-k} = \frac{1}{a^k}$ per ogni intero $k$.
:::

::: proof
Ci sono tre casi. Se $k \ge 1$, è la @def:exp-negative. Se $k = 0$, entrambi i membri sono 1, per la @def:exp-zero. Se $k \le -1$, poni $j = -k$, quindi $j \ge 1$. Per la @def:exp-negative, $a^{k} = a^{-j} = \frac{1}{a^j}$. Quindi $a^j = \frac{1}{a^k}$, e $a^{-k} = a^{j} = \frac{1}{a^k}$.
:::

::: theorem thm:exp-laws-integers (Le proprietà delle potenze per esponenti interi)
Sia $a \ne 0$ e $b \ne 0$, e siano $m$ e $n$ interi. Allora
$$ a^m a^n = a^{m+n}, \qquad \frac{a^m}{a^n} = a^{m-n}, \qquad \left(a^m\right)^n = a^{mn}, \qquad (ab)^n = a^n b^n, \qquad \left(\frac{a}{b}\right)^n = \frac{a^n}{b^n}. $$
:::

::: proof
Dimostriamo le proprietà una per una.

La proprietà del prodotto. Se $m \ge 1$ e $n \ge 1$, è la @prop:exp-product. Se uno degli esponenti è 0, per esempio $n = 0$, allora $a^m a^0 = a^m \cdot 1 = a^m = a^{m+0}$. Se entrambi sono negativi, poni $m = -p$ e $n = -q$ con $p, q \ge 1$. Allora
$$ a^m a^n = \frac{1}{a^p} \cdot \frac{1}{a^q} = \frac{1}{a^p a^q} = \frac{1}{a^{p+q}} = a^{-(p+q)} = a^{m+n}. $$
L'ultimo caso è un esponente positivo e uno negativo, per esempio $m = p \ge 1$ e $n = -q$ con $q \ge 1$. Allora $a^m a^n = \frac{a^p}{a^q}$. Se $p > q$, è $a^{p-q}$ per la @prop:exp-quotient. Se $p = q$, è $1 = a^0$. Se $p < q$, allora $\frac{a^q}{a^p} = a^{q-p}$ per la @prop:exp-quotient, quindi $\frac{a^p}{a^q} = \frac{1}{a^{q-p}}$, e questo è $a^{p-q}$ per la @def:exp-negative. In ogni caso si ottiene $a^{p-q} = a^{m+n}$.

La proprietà del quoziente. Per il @lem:exp-reciprocal, $\frac{1}{a^n} = a^{-n}$. Quindi $\frac{a^m}{a^n} = a^m a^{-n} = a^{m + (-n)} = a^{m-n}$, per la proprietà del prodotto.

La potenza di una potenza. Se $n \ge 1$, allora $\left(a^m\right)^n$ è un prodotto di $n$ fattori $a^m$, quindi per la proprietà del prodotto (usata $n - 1$ volte) è $a^{m + m + \ldots + m} = a^{mn}$. Se $n = 0$, entrambi i membri sono 1. Se $n = -q$ con $q \ge 1$, allora $\left(a^m\right)^{-q} = \frac{1}{\left(a^m\right)^q} = \frac{1}{a^{mq}} = a^{-mq} = a^{mn}$, per il @lem:exp-reciprocal.

La potenza di un prodotto. Per $n \ge 1$ è la @prop:exp-product-base, e per $n = 0$ entrambi i membri sono 1. Per $n = -q$ con $q \ge 1$, $(ab)^{-q} = \frac{1}{(ab)^q} = \frac{1}{a^q b^q} = \frac{1}{a^q} \cdot \frac{1}{b^q} = a^{-q} b^{-q}$.

La potenza di un quoziente. Scrivi $\frac{a}{b} = a \cdot b^{-1}$. Per la potenza di un prodotto e la potenza di una potenza, $\left(a b^{-1}\right)^n = a^n \left(b^{-1}\right)^n = a^n b^{-n} = \frac{a^n}{b^n}$.
:::

Il teorema ha una conseguenza utile. Nella @prop:exp-quotient avevamo bisogno di $m > n$. Ora questa condizione non serve più: $\frac{a^3}{a^5} = a^{-2} = \frac{1}{a^2}$, e $\frac{a^4}{a^4} = a^0 = 1$. Entrambi i risultati coincidono con quello che si ottiene semplificando i fattori.

::: example ex:exp-integer-laws
Semplifica, per $x, y \ne 0$, e scrivi il risultato solo con esponenti positivi.

(a) $x^{-3} \cdot x^5 = x^{2}$.

(b) $\left(x^{-2}\right)^3 = x^{-6} = \frac{1}{x^6}$.

(c) $\frac{x^2 y^{-1}}{x^{-3} y^2} = x^{2 - (-3)} y^{-1 - 2} = x^5 y^{-3} = \frac{x^5}{y^3}$.

(d) $\left(\frac{2x^{-1}}{y^2}\right)^{-2} = \frac{2^{-2} x^{2}}{y^{-4}} = \frac{x^2 y^4}{4}$.
:::

::: example ex:exp-compute-integer
Calcola $\frac{6^{-2} \cdot 4^3}{2^5 \cdot 3^{-3}}$ senza calcolatrice. Scrivi ogni base come prodotto di primi: $6^{-2} = 2^{-2} 3^{-2}$ e $4^3 = \left(2^2\right)^3 = 2^6$. Allora l'espressione è
$$ \frac{2^{-2} \cdot 3^{-2} \cdot 2^6}{2^5 \cdot 3^{-3}} = 2^{-2 + 6 - 5} \cdot 3^{-2 - (-3)} = 2^{-1} \cdot 3^{1} = \frac{3}{2}. $$
:::

::: check chk:exp-zero-negative
1. Calcola $7^0$, $3^{-2}$, $(-2)^{-3}$ e $\left(\frac{1}{5}\right)^{-2}$.
2. Scrivi solo con esponenti positivi: $a^{-4} b^{2}$ e $\frac{1}{c^{-3}}$ (con $a, b, c \ne 0$).
3. Semplifica $\frac{x^{-2} \cdot x^{7}}{x^{3}}$ per $x \ne 0$.
4. Uno studente dice: «$2^0 = 0$, perché 0 fattori non danno nulla.» Che cosa gli risponderesti?
:::
