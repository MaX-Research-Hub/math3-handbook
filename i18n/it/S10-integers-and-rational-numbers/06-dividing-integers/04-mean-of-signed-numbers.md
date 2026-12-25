---
title: La media di numeri con segno
source: content/S10-integers-and-rational-numbers/06-dividing-integers/04-mean-of-signed-numbers.md
source_hash: "1d5da363"
translator: agent
reviewed_by: ""
---

In un villaggio di montagna, le temperature più basse di cinque giorni d'inverno sono state $-6$, $-2$, $1$, $-4$ e $-4$ gradi. Qual è la media di queste temperature? Come nei libri precedenti, somma i valori e dividi per il numero di valori. La somma è
$$-6 + (-2) + 1 + (-4) + (-4) = -15.$$
Ci sono 5 valori, quindi la media è $(-15) \div 5 = -3$ gradi. La @fig:idv-mean mostra i cinque valori e la media sulla retta dei numeri.

::: figure fig:idv-mean {fig=s10-idv-mean width=0.8}
Le temperature più basse di cinque giorni. In due giorni c'erano $-4$ gradi. La media, $-3$, è segnata sotto la retta.
:::

La media di un elenco di numeri è la somma dei numeri divisa per quanti sono. Con i numeri con segno, la somma può essere negativa oppure 0. Quindi anche la media può essere negativa oppure 0.

::: proposition prop:idv-mean-balance (La media è il punto di equilibrio)
Sia $m$ la media di un elenco di $n$ numeri. Sottrai $m$ da ogni numero dell'elenco. Allora le differenze hanno somma 0.
:::

::: proof
Chiamiamo $S$ la somma dei numeri. Allora $m = S \div n$, quindi $m \times n = S$. La somma delle differenze è la somma dei numeri meno $m$ preso $n$ volte. Cioè $S - n \times m = S - S = 0$.
:::

Per le temperature, le differenze rispetto a $-3$ sono $-3$, $1$, $4$, $-1$ e $-1$. La loro somma è 0. I valori sotto la media e i valori sopra di essa si bilanciano, come pesi su un'altalena.

::: example ex:idv-mean (Medie con numeri negativi)
1. La media di $-2$, $-5$, $-3$ e $-6$ è $(-16) \div 4 = -4$.
2. La media di $-7$, $3$, $-1$ e $5$ è $0 \div 4 = 0$.
3. Il livello di un lago varia di $3$, $-8$, $-1$ e $-2$ cm in quattro settimane. La variazione media è $(-8) \div 4 = -2$ cm a settimana.
4. La media di $-1.5$, $-0.5$ e $0.5$ è $(-1.5) \div 3 = -0.5$.
:::

::: example ex:idv-mean-non (Un controesempio)
Leo calcola la media di $-6$, $-2$, $1$, $-4$ e $-4$. Ignora i segni e somma $6 + 2 + 1 + 4 + 4 = 17$. Poi divide: $17 \div 5 = 3.4$. Ma i giorni erano freddi e quattro dei cinque valori sono sotto 0. Una media di 3.4 gradi non può essere giusta. I segni fanno parte dei numeri, e la media corretta è $-3$.
:::

## Trovare un valore mancante

::: example ex:idv-method-mean (Una temperatura mancante)
La media delle temperature delle 6 del mattino in quattro giorni è $-2$ gradi. In tre giorni le temperature sono state $-5$, $1$ e $-3$ gradi. Trova la temperatura del quarto giorno.

Passo 1. Trova la somma che dà quella media: $4 \times (-2) = -8$.

Passo 2. Somma i tre valori noti: $-5 + 1 + (-3) = -7$.

Passo 3. Il quarto valore è la differenza: $-8 - (-7) = -8 + 7 = -1$. La temperatura era di $-1$ grado.

Passo 4. Verifica: $-5 + 1 + (-3) + (-1) = -8$, e $(-8) \div 4 = -2$.
:::

::: pitfall pit:idv-zero-counts (Un valore di 0 conta comunque)
La media di $-6$, $0$ e $3$ è $(-3) \div 3 = -1$, non $(-3) \div 2$. Un giorno con temperatura di 0 gradi è pur sempre un giorno. Conta ogni valore, anche gli zeri, quando dividi.
:::

::: check chk:idv-mean-of-signed-numbers
1. Trova la media di $-8$, $-3$, $2$ e $-7$.
2. Trova la media di $4$, $-9$, $0$, $-2$ e $7$.
3. La media di tre numeri è $-5$. Due di essi sono $-9$ e $2$. Trova il terzo numero.
4. Trova tre numeri diversi con media 0.
:::
