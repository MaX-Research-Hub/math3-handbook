---
title: Catturare $e$
source: content/S18-exponentials-and-logarithms/06-number-e/02-enum-limit.md
source_hash: "50dca975"
translator: agent
reviewed_by: ""
---

Le quantità $a_n$ crescono. Crescono oltre ogni limite, come $2^n$, oppure restano sotto un certo numero? Per rispondere, costruiamo una seconda riga che scende dall'alto.

## Una successione dall'alto

Sia
$$ b_n = \left(1 + \frac1n\right)^{n+1} = a_n \cdot \left(1 + \frac1n\right). $$
Quindi $b_n$ ha un passo in più della stessa crescita, e $b_n > a_n$ per ogni $n$. I primi valori sono $b_1 = 4$, $b_2 = 3.375$, $b_3 \approx 3.160$ e $b_5 = 1.2^6 \approx 2.986$.

::: proposition prop:enum-fall (La successione dall'alto decresce)
Per ogni numero intero $n \ge 2$, $b_{n-1} > b_n$.
:::

::: proof
Dimostriamo che $\frac{b_{n-1}}{b_n} > 1$. Come nella dimostrazione della @prop:enum-rise,
$$ \frac{b_{n-1}}{b_n} = \frac{\left(\frac{n}{n-1}\right)^n}{\left(\frac{n+1}{n}\right)^{n+1}} = \left(\frac{n^2}{n^2 - 1}\right)^n \cdot \frac{n}{n+1} = \left(1 + \frac{1}{n^2 - 1}\right)^n \cdot \frac{n}{n+1}. $$
Per la disuguaglianza di Bernoulli, $\left(1 + \frac{1}{n^2 - 1}\right)^n \ge 1 + \frac{n}{n^2 - 1}$. Poiché $n^2 - 1 < n^2$, si ha $\frac{n}{n^2 - 1} > \frac{n}{n^2} = \frac1n$. Quindi
$$ \frac{b_{n-1}}{b_n} > \left(1 + \frac1n\right) \cdot \frac{n}{n+1} = \frac{n+1}{n} \cdot \frac{n}{n+1} = 1. $$
:::

## Due righe che si chiudono

Ora abbiamo una successione che cresce e una che decresce, e ogni $a_n$ sta sotto il corrispondente $b_n$. Vale anche di più: ogni $a$ sta sotto ogni $b$.

::: proposition prop:enum-between (Ogni $a$ è minore di ogni $b$)
Per tutti i numeri interi $m, n \ge 1$, $a_m < b_n$. In particolare $2 \le a_m < 3$ per ogni $m$.
:::

::: proof
Sia $k$ il maggiore tra $m$ e $n$. La successione degli $a$ cresce e quella dei $b$ decresce, quindi $a_m \le a_k < b_k \le b_n$. Per la seconda affermazione, $a_1 = 2$ e la successione cresce, quindi $a_m \ge 2$. Prendiamo $n = 5$: $a_m < b_5 = 1.2^6 = 2.985\,984 < 3$.
:::

Lo scarto tra le due successioni diventa piccolo. Poiché $b_n = a_n \left(1 + \frac1n\right)$,
$$ b_n - a_n = \frac{a_n}{n} < \frac3n. $$
Per $n = 1000$ lo scarto è minore di $0.003$, e per $n = 10^6$ è minore di $0.000\,003$.

Quindi gli intervalli $[a_n, b_n]$ sono uno dentro l'altro: ciascuno inizia più in alto e finisce più in basso del precedente. Le loro ampiezze scendono sotto ogni numero positivo (@fig:enum-nested). È la stessa morsa del Capitolo 3, e la completezza dei numeri reali (@rem:rexp-complete) dà esattamente un numero in tutti gli intervalli.

::: figure fig:enum-nested {fig=s18-enum-nested width=0.9}
Gli intervalli $[a_n, b_n]$ per $n = 1, 2, 3, 5, 10, 30$ e 100, ciascuno sulla propria retta dei numeri, uno sotto l'altro. Ogni intervallo è contenuto in quello sopra, e la linea tratteggiata a $2.718\ldots$ li attraversa tutti.
:::

::: definition def:enum-e (Il numero e)
Il **numero e** è l'unico numero reale che appartiene a tutti gli intervalli $\left[\left(1 + \frac1n\right)^n, \left(1 + \frac1n\right)^{n+1}\right]$ per $n = 1, 2, 3, \dots$. Alle prime dieci cifre decimali,
$$ e = 2.718\,281\,828\,4\ldots $$
:::

Il numero $e$ è la quantità verso cui tende un capitale di 1 con un tasso del 100% annuo quando gli interessi vengono accreditati sempre più spesso. Per ogni $n$, $a_n < e < b_n$, quindi $a_n$ e $b_n$ danno $e$ con un errore minore di $\frac3n$. La @fig:enum-rows mostra le due successioni che si chiudono su $e$.

::: figure fig:enum-rows {fig=s18-enum-rows width=0.85}
I punti $(n, a_n)$ in basso e $(n, b_n)$ in alto, per $n = 1, \dots, 20$. La successione inferiore cresce e quella superiore decresce. Entrambe si avvicinano alla linea tratteggiata $y = e$, e nessuna la attraversa.
:::

::: example ex:enum-decimals (Quanto grande deve essere $n$?)
Quanto grande deve essere $n$ perché $a_n$ dia le prime due cifre decimali di $e$?

Vogliamo $e - a_n < 0.005$. Poiché $e - a_n < b_n - a_n < \frac3n$, basta scegliere $n = 600$, perché $\frac{3}{600} = 0.005$. Infatti $a_{600} \approx 2.7160$ e $b_{600} \approx 2.7205$, quindi $e$ sta tra questi due numeri e inizia con $2.7$. Le successioni si chiudono lentamente: ogni nuova cifra decimale richiede circa dieci volte più parti. La @sec:enum-series dà un metodo molto più rapido.
:::

::: pitfall pit:enum-not-fraction
«$e$ è circa $2.718$, quindi $e = \frac{2718}{1000}$». Nessuna frazione è uguale a $e$. Come $\sqrt{2}$ e $\pi$, il numero $e$ è irrazionale: le sue cifre decimali non terminano mai e non si ripetono mai. Eulero lo dimostrò nel 1737. Un decimale come $2.718$ è solo un'approssimazione.
:::

::: check chk:enum-limit
1. Calcola $b_4 = \left(\frac54\right)^5$ con tre cifre decimali. Che cosa ti dice su $e$?
2. I valori sono $a_{10} \approx 2.594$ e $b_{10} \approx 2.853$. Dai un intervallo di ampiezza minore di $0.3$ che contenga $e$.
3. Perché $e$ non può essere uguale a $2.7$? Usa $a_n$ e $b_n$ per un valore di $n$.
4. Usa $b_n - a_n < \frac3n$ per trovare un $n$ tale che $a_n$ e $b_n$ differiscano di meno di $0.0001$.
:::
