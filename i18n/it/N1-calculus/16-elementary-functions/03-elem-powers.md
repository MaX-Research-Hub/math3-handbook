---
title: Potenze reali
source: content/N1-calculus/16-elementary-functions/03-elem-powers.md
source_hash: "76e2f196"
translator: agent
reviewed_by: ""
---

Che cos'è $2^{\sqrt 2}$? A scuola si dà un significato a $2^n$, a $2^{-n} = 1/2^n$ e a $2^{p/q} = \sqrt[q]{2^p}$, ma non a un esponente irrazionale. Si potrebbero prendere dei razionali $r_n \to \sqrt 2$ e sperare che $2^{r_n}$ converga. Con $\exp$ e $\ln$ c'è una via più breve. Per un intero $n$, $2^n = (\exp \ln 2)^n = \exp(n \ln 2)$, e il membro di destra ha senso per ogni esponente reale.

::: definition def:real-power (Potenze reali)
Sia $a > 0$ e $x \in \mathbb{R}$. La **potenza reale** $a^x$ è
$$ a^x = \exp(x \ln a) . $$ {#eq:elem-real-power}
:::

Quindi $2^{\sqrt 2} = \exp(\sqrt 2 \cdot 0.693147\dots) = 2.665144\dots$. La definizione coincide con quella vecchia dove questa ha senso. Per un intero $n$, il punto 4 della @prop:elem-exp-positive dà $\exp(n \ln a) = (\exp \ln a)^n = a^n$. Per un razionale $p/q$ con $q \ge 1$, $(\exp(\tfrac pq \ln a))^q = \exp(p \ln a) = a^p$, quindi $\exp(\tfrac pq \ln a)$ è la radice $q$-esima positiva di $a^p$. Per $a = e$, $\ln e = 1$ dà $e^x = \exp x$, come nella Sezione 1.

::: proposition prop:power-rules (Regole degli esponenti)
Siano $a, b > 0$ e $x, y \in \mathbb{R}$. Allora

1. $a^{x+y} = a^x a^y$ e $a^{-x} = 1/a^x$;
2. $\ln(a^x) = x \ln a$;
3. $(a^x)^y = a^{xy}$;
4. $(ab)^x = a^x b^x$.
:::

::: proof
1. $a^{x+y} = \exp(x \ln a + y \ln a) = \exp(x \ln a) \exp(y \ln a)$ per il @thm:exp-add. Quindi $a^x a^{-x} = a^0 = 1$.
2. $\ln(a^x) = \ln \exp(x \ln a) = x \ln a$ per l'@eq:elem-log-inverse.
3. $(a^x)^y = \exp(y \ln(a^x)) = \exp(y x \ln a) = a^{xy}$, per il punto 2.
4. $(ab)^x = \exp(x \ln a + x \ln b) = a^x b^x$, per la @prop:log-rules e il @thm:exp-add.
:::

::: lean prop:power-rules
:::

La @fig:elem-power-family mostra i grafici di $a^x$ per cinque basi. Ognuno passa per $(0, 1)$. Per $a > 1$, $\ln a > 0$ e $a^x$ è strettamente crescente; per $0 < a < 1$, $\ln a < 0$ e $a^x$ è strettamente decrescente; per $a = 1$ è la costante 1. Poiché $(1/a)^x = a^{-x}$, i grafici di $2^x$ e $(\tfrac12)^x$ sono immagini simmetriche rispetto all'asse $y$.

::: figure fig:elem-power-family {fig=n1-power-family width=0.8}
Le funzioni $a^x = \exp(x \ln a)$ per $a = \tfrac12, 1, 2, e, 10$, con $e^x$ in colore. Tutte passano per $(0, 1)$. A destra dell'asse $y$ una base maggiore dà una curva più ripida; a sinistra dà una curva più bassa.
:::

Le derivate seguono dalla regola della catena. Per un $a > 0$ fissato,
$$ (a^x)' = (\exp(x \ln a))' = \ln a \cdot a^x . $$ {#eq:elem-power-derivative}
Quindi $e$ è l'unica base per cui la derivata di $a^x$ è $a^x$ stessa; per $a = 2$ il fattore è $\ln 2 = 0.693$, e per $a = 10$ è $\ln 10 = 2.303$. Per un esponente $r$ fissato e $x > 0$,
$$ (x^r)' = (\exp(r \ln x))' = \exp(r \ln x) \cdot \frac{r}{x} = r x^{r-1} . $$ {#eq:elem-xr-derivative}
Questo estende la @prop:power-rule dagli esponenti interi a tutti gli $r$ reali. Per esempio $(\sqrt x)' = (x^{1/2})' = \tfrac12 x^{-1/2}$, e $(x^{\sqrt 2})' = \sqrt 2 \, x^{\sqrt 2 - 1}$.

Per $a > 0$ con $a \ne 1$, la funzione $a^x$ è strettamente monotona con immagine $(0, \infty)$, e la sua inversa è il logaritmo in base $a$. Poiché $a^x = y$ significa $x \ln a = \ln y$,
$$ \log_a y = \frac{\ln y}{\ln a} . $$
Per esempio $\log_2 10 = 2.302585/0.693147 = 3.321928$, quindi $2^{3.321928} = 10$.

::: pitfall pit:elem-negative-base
Qui $a^x$ è definito solo per $a > 0$. Con una base negativa le regole non valgono più. La radice cubica reale di $-8$ è $-2$, ma il punto 3 della @prop:power-rules darebbe $(-8)^{1/3} = (-8)^{2/6} = ((-8)^2)^{1/6} = 64^{1/6} = 2$. Con una base negativa scrivi la radice che intendi, come $\sqrt[3]{-8}$, e non usare le proprietà delle potenze.
:::

## Calcolo della funzione esponenziale

Come fa un computer a calcolare $\exp x$? La serie converge per ogni $x$, ma per $|x|$ grande richiede molti termini, e per $x$ negativo c'è cancellazione. Sommata direttamente in `float64`, la serie per $x = -20$ dà $6.14756 \times 10^{-9}$; i test dell'esempio qui sotto verificano questo. Il valore vero è $\exp(-20) = 2.06115 \times 10^{-9}$. Il termine più grande della serie è $20^{20}/20! \approx 4.3 \times 10^7$, e un `float64` contiene circa 16 cifre, quindi ogni termine grande porta un errore vicino a $4.3 \times 10^7 \times 10^{-16} \approx 5 \times 10^{-9}$. Questo è più grande del risultato.

Il rimedio è la riduzione dell'intervallo. Scriviamo $x = k \ln 2 + r$ con un intero $k$ e $|r| \le \tfrac12 \ln 2 = 0.3466$. Allora
$$ \exp x = \exp(k \ln 2) \exp r = 2^k \exp r . $$
Moltiplicare per $2^k$ è esatto in virgola mobile binaria, e la serie per $\exp r$ ha termini piccoli, tutti dello stesso segno quando $r > 0$, e che decrescono in fretta.

::: algorithm alg:exp-series (exp con la riduzione dell'intervallo e la serie)
1. dato un numero reale $x$
2. poni $k$ = l'intero più vicino a $x / \ln 2$, e $r = x - k \ln 2$, così $|r| \le \tfrac12 \ln 2$
3. calcola i termini $t_0 = 1$, $t_n = t_{n-1} \cdot r/n$ finché $|t_n| < 2^{-60}$
4. somma i termini dall'ultimo al primo, e chiama la somma $s$
5. restituisci $2^k s$
:::

I termini tralasciati hanno somma minore di $|t_n| < 2^{-60}$, poiché ciascuno di essi è al massimo $\tfrac12$ del precedente: il fattore è $|r|/(j + 1) < \tfrac12$. Questo è meno di un'unità nell'ultima cifra di $s$, che è almeno $0.7$. Con $|r| \le 0.3466$, il passo 3 si ferma dopo al massimo 16 termini. Il passo $r = x - k \ln 2$ richiede attenzione: $\ln 2$ è memorizzato come la somma di due numeri `float64`, `ln2Hi + ln2Lo`, dove `ln2Hi` ha solo 32 bit significativi, così che `k*ln2Hi` è esatto. I termini vengono sommati dal più piccolo al più grande: così si perde meno per arrotondamento che nell'ordine opposto.

```go file=examples/N1/elementary/elementary.go region=exp
k := math.Round(x / math.Ln2) // x = k ln 2 + r with |r| <= (ln 2)/2
r := (x - k*ln2Hi) - k*ln2Lo
s, _ := ExpSeries(r)
return math.Ldexp(s, int(k)) // s * 2^k
```

I test dell'esempio confrontano `Exp` con la funzione Go `math.Exp` in 140001 punti di $[-700, 700]$; la differenza massima è di 2 unità nell'ultima cifra. Alcuni valori, da un'esecuzione su un server Linux con Go 1.26:

| $x$ | $k$ | $r$ | termini | `Exp(x)` | unità di scarto da `math.Exp` |
| ------ | ------ | ---------- | ------ | -------------------------------- | -------------- |
| $-20$ | $-29$ | $0.101268$ | 12 | $2.0611536224385579 \times 10^{-9}$ | 0 |
| $-1$ | $-1$ | $-0.306853$ | 15 | $0.36787944117144233$ | 0 |
| $1$ | $1$ | $0.306853$ | 15 | $2.7182818284590455$ | 1 |
| $10$ | $14$ | $0.295939$ | 15 | $22026.465794806718$ | 0 |
| $100$ | $144$ | $0.186806$ | 14 | $2.6881171418161356 \times 10^{43}$ | 0 |

La funzione `Log` dello stesso esempio calcola $\ln x$ nello stesso spirito. Scrive $x = 2^k m$ con $m$ in $[1/\sqrt 2, \sqrt 2)$, così che $\ln x = k \ln 2 + \ln m$, e calcola $\ln m$ da una serie dell'@exr:elem-ln2-series. Il suo errore massimo su $[e^{-600}, e^{600}]$ è di 2 unità nell'ultima cifra.

::: check chk:elem-powers
1. Calcola $\log_2 1024$, $\log_{10} 0.001$ e $\log_3 2$ con quattro decimali.
2. Trova la derivata di $x^x = \exp(x \ln x)$ per $x > 0$.
3. Per $x = 5$, trova $k$ ed $r$ dell'@alg:exp-series.
:::
