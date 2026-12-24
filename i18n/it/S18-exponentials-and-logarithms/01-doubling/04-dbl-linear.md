---
title: "Aggiungere o moltiplicare"
source: content/S18-exponentials-and-logarithms/01-doubling/04-dbl-linear.md
source_hash: "f3576e73"
translator: agent
reviewed_by: ""
---

Un negozio offre a un giovane dipendente due piani di paga per il primo anno. Il piano A paga 100 monete alla fine del mese 1, 200 alla fine del mese 2, e 100 in più ogni mese. Il piano B paga 1 moneta alla fine del mese 1, 2 alla fine del mese 2, e il doppio ogni mese. Il piano A sembra molto meglio. Lo è davvero?

## Una gara tra due regole

Nel mese $n$, il piano A paga $100n$ monete e il piano B paga $2^{n-1}$ monete. La tabella li confronta.

| mese $n$ | 1 | 4 | 7 | 10 | 11 | 12 |
|---|---|---|---|---|---|---|
| piano A: $100n$ | 100 | 400 | 700 | 1000 | 1100 | 1200 |
| piano B: $2^{n-1}$ | 1 | 8 | 64 | 512 | 1024 | 2048 |

Per undici mesi il piano A paga di più. Nel mese 12 il piano B lo supera, e da lì in poi il piano B si allontana rapidamente (@fig:dbl-race). Nel mese 20 il piano B paga $2^{19} = 524\,288$ monete, mentre il piano A ne paga 2000.

::: figure fig:dbl-race {fig=s18-dbl-race width=0.85}
I due piani mese per mese. Il piano A, $100n$, sta su una retta. Il piano B, $2^{n-1}$, parte vicino a 0 e si incurva verso l'alto. Supera il piano A tra i mesi 11 e 12.
:::

Il piano A aggiunge una quantità fissa a ogni passo, quindi i suoi valori stanno su una retta, il grafico di una [[linear-function|funzione lineare]]. Il piano B moltiplica per un fattore fisso. All'inizio, un fattore 2 applicato a 1 aggiunge solo 1, molto meno di 100. Ma la quantità che il Piano B aggiunge cresce con il piano stesso, mentre la quantità che il Piano A aggiunge resta 100.

## La disuguaglianza di Bernoulli

Il piano B vince ogni gara di questo tipo. Per dimostrarlo, confrontiamo la crescita per fattore $1 + r$ con la crescita per quantità fissa $r$.

::: proposition prop:dbl-bernoulli (La disuguaglianza di Bernoulli)
Sia $r \ge -1$. Per ogni numero intero $n \ge 0$,
$$ (1 + r)^n \ge 1 + nr. $$
:::

::: proof
Per $n = 0$ entrambi i membri valgono 1. Supponiamo ora che la disuguaglianza valga per un certo $n$, cioè $(1 + r)^n \ge 1 + nr$. Moltiplichiamo entrambi i membri per $1 + r$. Questo numero non è negativo, quindi la disuguaglianza mantiene il suo verso:
$$ (1 + r)^{n+1} \ge (1 + nr)(1 + r) = 1 + (n + 1)r + nr^2 \ge 1 + (n + 1)r. $$
L'ultimo passo vale perché $nr^2 \ge 0$. Quindi dalla disuguaglianza per $n$ segue quella per $n + 1$. Vale per $n = 0$, quindi vale per $n = 1$, poi per $n = 2$, e così via per ogni numero intero $n$.
:::

La dimostrazione sale da ogni $n$ al successivo, come una scala. S20, *Successioni e serie*, studia questo tipo di dimostrazione, la dimostrazione per induzione. La @fig:dbl-bernoulli mostra la disuguaglianza per $r = 0.2$: i punti $(n, 1.2^n)$ stanno sopra la retta $y = 1 + 0.2n$ e la toccano in $n = 0$ e $n = 1$.

::: figure fig:dbl-bernoulli {fig=s18-dbl-bernoulli width=0.8}
La disuguaglianza di Bernoulli per $r = 0.2$. I punti $(n, 1.2^n)$ per $n = 0, \dots, 10$ e la retta $y = 1 + 0.2n$. I punti stanno sulla retta in $n = 0$ e $n = 1$, poi stanno sopra. Il divario cresce con $n$.
:::

La disuguaglianza ha subito una prima applicazione: dimostra che ogni decadimento, e non solo il dimezzamento, scende sotto qualsiasi livello.

::: proposition prop:dbl-decay-small (Ogni decadimento scende sotto qualsiasi livello)
Siano $0 < b < 1$ e $\varepsilon > 0$. Esiste un numero intero $n$ tale che $b^n < \varepsilon$.
:::

::: proof
Scriviamo $\frac{1}{b} = 1 + r$. Allora $r > 0$, perché $\frac1b > 1$. Per la @prop:dbl-bernoulli, $\left(\frac1b\right)^n \ge 1 + nr > nr$. Scegliamo $n$ con $nr > \frac{1}{\varepsilon}$, cioè $n > \frac{1}{r\varepsilon}$. Allora $\frac{1}{b^n} > \frac{1}{\varepsilon}$, quindi $b^n < \varepsilon$.
:::

## Moltiplicare batte aggiungere

La disuguaglianza di Bernoulli dice che $(1 + r)^n$ è maggiore o uguale a $1 + nr$, una regola lineare. Per battere ogni regola lineare serve un po' di più. Lo stesso ragionamento a scala dimostra una disuguaglianza più forte (@exr:dbl-bernoulli-two): per $r \ge 0$ e ogni numero intero $n \ge 0$,
$$ (1 + r)^n \ge 1 + nr + \frac{n(n - 1)}{2} r^2. $$

::: proposition prop:dbl-wins (La crescita per fattore batte la crescita per quantità)
Sia $b > 1$, e siano $c \ge 0$ e $d \ge 0$. Allora $b^n > c + dn$ per ogni numero intero $n$ con $n \ge 1 + \frac{2(c + d)}{(b - 1)^2}$.
:::

::: proof
Poniamo $r = b - 1 > 0$. Sia $n$ come nell'enunciato, quindi $n \ge 1$ e $\frac{(n - 1)r^2}{2} \ge c + d$. Per la disuguaglianza più forte,
$$ b^n \ge 1 + nr + n \cdot \frac{(n - 1) r^2}{2} \ge 1 + nr + n(c + d). $$
Ora $n(c + d) = nc + nd \ge c + dn$, perché $n \ge 1$ e $c \ge 0$. Inoltre $1 + nr > 0$. Quindi $b^n > c + dn$.
:::

Il limite nella dimostrazione è generoso. Per il piano A e il piano B ci serve $2^n > 200n$, e la dimostrazione lo garantisce da $n = 401$ in poi, mentre la tabella mostra che vale già da $n = 12$. Dimostrare che un limite esiste è comunque utile: ci dice che la gara finisce sempre nello stesso modo, quali che siano i numeri.

::: check chk:dbl-linear
1. Una riga parte da 1000 e aggiunge 50 a ogni passo. Una seconda riga parte da 1 e moltiplica per 3 a ogni passo. A quale passo la seconda riga supera la prima?
2. Verifica la disuguaglianza di Bernoulli per $r = 0.5$ e $n = 4$. Quanto è grande il divario?
3. La disuguaglianza di Bernoulli richiede $r \ge -1$. Calcola entrambi i membri per $r = -4$ e $n = 3$.
4. Si ha $0.9^n < 0.001$ per qualche $n$? Usa la @prop:dbl-decay-small per indicare un tale $n$.
:::
