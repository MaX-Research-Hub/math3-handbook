---
title: "La corsa contro le potenze"
source: content/S18-exponentials-and-logarithms/04-exponential-functions/05-expf-vs-powers.md
source_hash: "69799b01"
translator: agent
reviewed_by: ""
---

Nella figura di apertura si vedono $y = 2^x$ e $y = x^2$ che si incrociano tre volte. Tra $x = 2$ e $x = 4$ la parabola sta più in alto: $3^2 = 9$ è più di $2^3 = 8$. Dopo $x = 4$ prevale la funzione esponenziale. La parabola tornerà mai in testa? In questa sezione dimostriamo che non succede, e che ogni funzione esponenziale con base maggiore di 1 alla fine supera ogni potenza di $x$.

## Il raddoppio batte il quadrato

| $n$ | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 10 | 20 |
|---|---|---|---|---|---|---|---|---|---|---|
| $n^2$ | 1 | 4 | 9 | 16 | 25 | 36 | 49 | 64 | 100 | 400 |
| $2^n$ | 2 | 4 | 8 | 16 | 32 | 64 | 128 | 256 | 1024 | 1 048 576 |

La tabella suggerisce che $2^n > n^2$ da $n = 5$ in poi. Una tabella non può verificare ogni $n$, ma una scala sì, come nella dimostrazione della disuguaglianza di Bernoulli.

::: proposition prop:expf-square (Il raddoppio batte il quadrato)
Per ogni numero intero $n \ge 5$, $2^n > n^2$.
:::

::: proof
Il primo gradino: $2^5 = 32 > 25 = 5^2$. Il passo da un gradino al successivo: sia $n \ge 5$ con $2^n > n^2$. Allora
$$ 2^{n+1} = 2 \cdot 2^n > 2n^2 = n^2 + n^2 \ge n^2 + 5n > n^2 + 2n + 1 = (n + 1)^2, $$
poiché $n^2 \ge 5n$ per $n \ge 5$, e $5n > 2n + 1$. Quindi la disuguaglianza sale da ogni gradino al successivo, e vale per ogni $n \ge 5$. La @fig:expf-ladder mostra i primi gradini.
:::

::: figure fig:expf-ladder {fig=s18-expf-ladder width=0.8}
I valori $n^2$ (barre chiare) e $2^n$ (barre scure) da $n = 1$ a $8$. Le barre sono uguali per $n = 2$ e $n = 4$, e il quadrato è in vantaggio per $n = 3$. Da $n = 5$ in poi la barra scura è la più alta, e il divario aumenta a ogni passo.
:::

La proposizione riguarda i numeri interi. Tra un intero e l'altro ci serve un'idea in più, perché le curve non sono scale.

::: proposition prop:expf-square-real (Il raddoppio batte il quadrato sulla retta reale)
Per ogni numero reale $x \ge 5$, $2^x > x^2$.
:::

::: proof
Supponiamo prima che $x \ge 6$ e sia $n$ il numero intero tale che $n \le x < n + 1$. Dimostriamo che $2^n > (n + 1)^2$ per $n \ge 6$ con una scala. Il primo gradino è $2^6 = 64 > 49$. Se $2^n > (n + 1)^2$, allora $2^{n + 1} > 2(n + 1)^2$ e $2(n + 1)^2 - (n + 2)^2 = n^2 - 2 > 0$. Quindi $2^x \ge 2^n > (n + 1)^2 > x^2$, per la regola d'ordine.

Per $5 \le x < 6$, dividiamo l'intervallo in due metà. Per $5 \le x \le 5.5$ si ha $2^x \ge 2^5 = 32 > 30.25 = 5.5^2 \ge x^2$. Per $5.5 \le x < 6$ si ha $2^x \ge 2^{5.5} = 32\sqrt{2} > 45 > 36 > x^2$.
:::

Lo stesso metodo delle metà dimostra la disuguaglianza anche per $4.75 \le x \le 5$, ma vicino a $x = 4$ le due curve si avvicinano tanto che servono gli strumenti di N1, *Analisi*. I grafici della @fig:expf-race mostrano il risultato: dopo l'incrocio in 4, le due curve non si incontrano mai più.

::: figure fig:expf-race {fig=s18-expf-race width=0.9}
La corsa. (a) $y = 2^x$ e $y = x^2$ per $-2 \le x \le 6$, con gli incroci a circa $-0.767$, a 2 e a 4. (b) La corsa fino a $x = 12$, con anche $y = x^3$. Il cubo è in testa da circa $x = 1.37$ a circa $x = 9.94$, e poi $2^x$ lo supera definitivamente.
:::

## Ogni base, ogni potenza

Una base vicina a 1, come $1.1$, cresce lentamente. A $x = 10$ la potenza $1.1^{10} \approx 2.59$ è ben lontana da $10^2 = 100$. Eppure alla fine vince la funzione esponenziale.

::: theorem thm:expf-beats-powers (La crescita esponenziale batte ogni potenza)
Sia $b > 1$, e sia $k \ge 1$ un numero intero. Allora $b^n > n^k$ per ogni numero intero $n$ abbastanza grande.
:::

::: proof
Sia $c = b^{1/k}$. Allora $c > 1$, per il @thm:expf-shape. Per la @prop:dbl-wins, la crescita con il fattore $c$ supera la crescita con un incremento fisso: esiste un numero intero $N$ con $c^n > n$ per ogni $n \ge N$. Entrambi i membri sono positivi, quindi elevandoli alla potenza $k$ l'ordine si conserva (@prop:rexp-base-order). Quindi $b^n = \left(c^n\right)^k > n^k$ per ogni $n \ge N$.
:::

La dimostrazione fornisce una stima per $N$ dalla @prop:dbl-wins. Per $b = 1.1$ e $k = 2$ dà un numero grande, mentre l'incrocio effettivo arriva prima: $1.1^x$ supera $x^2$ a circa $x = 95.7$. La @fig:expf-slow mostra questa corsa. Per molto tempo la funzione esponenziale lenta sembra perdere, e poi vince.

::: figure fig:expf-slow {fig=s18-expf-slow width=0.75}
La corsa lenta tra $y = 1.1^x$ e $y = x^2$ per $0 \le x \le 110$. La parabola è in testa per molto tempo. A circa $x = 95.7$ la curva $1.1^x$ la supera, e da lì in poi resta in testa per sempre.
:::

::: pitfall pit:expf-fast (Esponenziale significa veloce)
Ben dice: «La crescita esponenziale è una crescita veloce.» Ma $1.001^x$ cresce poco in 100 passi: di circa il 10%, meno della funzione lineare $1 + 0.002x$. La parola esponenziale dice dove si trova la variabile, non quanto in fretta la quantità cresce all'inizio. Quello che il @thm:expf-beats-powers promette è che alla fine vince.
:::

Ecco perché una quantità che raddoppia finisce per non avere più spazio. Una popolazione, un debito o un'epidemia che cresce con un fattore fisso supera ogni crescita lineare e ogni crescita polinomiale, per quanto lentamente cominci.

::: check chk:expf-vs-powers
1. Verifica con i numeri che $2^n > n^2$ non vale per $n = 3$ e vale per $n = 5$, $6$ e $7$.
2. Dimostra con una scala che $3^n > n^3$ per ogni numero intero $n \ge 4$.
3. Nella dimostrazione del @thm:expf-beats-powers con $b = 4$ e $k = 2$, quanto vale $c$?
4. Qual è più grande, $1.01^{1000}$ o $1000^2$? Usa una calcolatrice.
:::
