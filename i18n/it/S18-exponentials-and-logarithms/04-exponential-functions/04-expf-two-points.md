---
title: "Una curva per due punti"
source: content/S18-exponentials-and-logarithms/04-exponential-functions/04-expf-two-points.md
source_hash: "5e94ed91"
translator: agent
reviewed_by: ""
---

Due punti fissano una retta. In questa sezione mostriamo che due punti con ordinate positive fissano anche una curva $y = a \cdot b^x$, e usiamo tali curve per descrivere crescita e decadimento nel mondo reale.

## Modelli di crescita e decadimento

::: definition def:expf-model (Modello esponenziale)
Un **modello esponenziale** di una quantità $Q$ che varia nel tempo $t$ è una regola
$$ Q(t) = a \cdot b^t \qquad \text{con }  a > 0,\ b > 0,\ b \ne 1. $$
:::

I due numeri hanno un significato. A $t = 0$ il modello dà $Q(0) = a$, il [[initial-value|valore iniziale]]. A ogni unità di tempo la quantità viene moltiplicata per $b$, poiché $Q(t + 1) = b \cdot Q(t)$. Per $b > 1$ il numero $b$ è il [[growth-factor|fattore di crescita]] del Capitolo 1, e il modello descrive una [[exponential-growth|crescita esponenziale]]. Per $b < 1$ è il [[decay-factor|fattore di decadimento]], e il modello descrive un [[exponential-decay|decadimento esponenziale]].

Una crescita del $p$ % a ogni unità di tempo dà il fattore $b = 1 + \frac{p}{100}$, e una diminuzione del $p$ % dà $b = 1 - \frac{p}{100}$. Una città di 20 000 abitanti che cresce del 3% all'anno ha il modello $Q(t) = 20\,000 \cdot 1.03^t$, con $t$ in anni.

## Due punti fissano la curva

::: theorem thm:expf-two-points (La curva per due punti)
Siano $(x_1, y_1)$ e $(x_2, y_2)$ punti con $x_1 \ne x_2$, $y_1 > 0$ e $y_2 > 0$. Esiste esattamente una funzione $f(x) = a \cdot b^x$ con $a > 0$ e $b > 0$ il cui grafico passa per entrambi i punti. La sua base e il suo coefficiente sono
$$ b = \left(\frac{y_2}{y_1}\right)^{1/(x_2 - x_1)}, \qquad a = \frac{y_1}{b^{x_1}}. $$
:::

::: proof
Supponiamo che $a \cdot b^{x_1} = y_1$ e $a \cdot b^{x_2} = y_2$. Dividiamo la seconda equazione per la prima. Il fattore $a$ si semplifica e la regola del quoziente dà $b^{x_2 - x_1} = \frac{y_2}{y_1}$. Eleviamo entrambi i membri alla potenza $\frac{1}{x_2 - x_1}$. Per la proprietà della potenza di potenza, $b = \left(\frac{y_2}{y_1}\right)^{1/(x_2 - x_1)}$. Allora $a = \frac{y_1}{b^{x_1}}$. Quindi esiste al più una funzione di questo tipo.

Viceversa, definiamo $b$ e $a$ con queste formule. Allora $b > 0$, $a > 0$ e $a \cdot b^{x_1} = y_1$. Inoltre $b^{x_2 - x_1} = \frac{y_2}{y_1}$ per la proprietà della potenza di potenza, quindi $a \cdot b^{x_2} = a \cdot b^{x_1} \cdot b^{x_2 - x_1} = y_1 \cdot \frac{y_2}{y_1} = y_2$.
:::

Se $y_1 = y_2$, la formula dà $b = 1$ e la curva è la retta orizzontale $y = y_1$. Questo non è un modello esponenziale, ma la retta è comunque l'unica curva della forma $a \cdot b^x$ per i due punti.

::: example ex:expf-two-points
Trova la curva $y = a \cdot b^x$ per $(1, 6)$ e $(3, 54)$.

Dividi: $\frac{a b^3}{a b} = b^2 = \frac{54}{6} = 9$. Poiché $b > 0$, $b = 3$. Allora $a \cdot 3 = 6$, quindi $a = 2$, e la curva è $y = 2 \cdot 3^x$. Verifica: $2 \cdot 3^3 = 54$. La @fig:expf-two-points confronta la curva con la retta per gli stessi punti.
:::

::: figure fig:expf-two-points {fig=s18-expf-two-points width=0.7}
La curva $y = 2 \cdot 3^x$ per $(1, 6)$ e $(3, 54)$. Da $x = 1$ a $x = 3$ l'altezza viene moltiplicata per $9 = 3^2$, quindi ogni passo unitario la moltiplica per 3. La retta tratteggiata per gli stessi due punti è il modello lineare.
:::

::: example ex:expf-yeast
Un biologo conta cellule di lievito in una goccia di coltura. Dopo 2 ore conta 240 cellule, e dopo 5 ore 1920 cellule. Trova un modello esponenziale, il numero iniziale e il numero dopo 6 ore.

Sia $Q(t) = a \cdot b^t$. Allora $b^3 = \frac{1920}{240} = 8$, quindi $b = 2$: il numero raddoppia ogni ora. Da $a \cdot 2^2 = 240$ si ottiene $a = 60$. Quindi $Q(t) = 60 \cdot 2^t$, il numero iniziale è 60 e $Q(6) = 60 \cdot 64 = 3840$.
:::

::: example ex:expf-car
Un'auto costa 20 000 da nuova e vale 12 800 dopo 2 anni. Il suo valore diminuisce della stessa percentuale ogni anno. Trova il modello e la percentuale.

$b^2 = \frac{12\,800}{20\,000} = 0.64$, quindi $b = 0.8$, e $V(t) = 20\,000 \cdot 0.8^t$. Il valore diminuisce del 20% ogni anno. Dopo 5 anni vale $20\,000 \cdot 0.8^5 = 6553.6$. Il Capitolo 5 torna su questo tipo di perdita di valore.
:::

## Lineare o esponenziale?

Raramente i dati ci dicono quale modello usare. Il criterio del Capitolo 1 aiuta: se a passi di tempo uguali corrispondono differenze uguali serve un modello lineare, se corrispondono rapporti uguali serve un modello esponenziale (@prop:dbl-ratio-test).

::: example ex:expf-which
Due tabelle danno una quantità nei tempi 0, 1, 2, 3 e 4.

| $t$ | 0 | 1 | 2 | 3 | 4 |
|---|---|---|---|---|---|
| $A$ | 100 | 135 | 170 | 205 | 240 |
| $B$ | 100 | 135 | 182 | 246 | 332 |

Per $A$ le differenze sono tutte 35, quindi $A(t) = 100 + 35t$. Per $B$ le differenze sono 35, 47, 64 e 86, ma i rapporti $1.35$, $1.348$, $1.352$ e $1.350$ sono tutti vicini a $1.35$. Quindi $B(t) \approx 100 \cdot 1.35^t$. A $t = 10$ i due modelli danno 450 e circa 2011, come mostra la @fig:expf-data.
:::

::: figure fig:expf-data {fig=s18-expf-data width=0.92}
Le tabelle dell'@ex:expf-which. (a) I dati di $A$ stanno su una retta, e i passi verso l'alto sono uguali. (b) I dati di $B$ stanno sulla curva $y = 100 \cdot 1.35^t$, e ogni passo verso l'alto è 1.35 volte il passo precedente. (c) Entrambi i modelli fino a $t = 10$: la curva lascia molto indietro la retta.
:::

Un modello è uno strumento, non una legge di natura. Nessuna colonia raddoppia per sempre, perché il cibo e lo spazio finiscono. Un modello adattato ad alcuni dati è buono vicino a quei punti, e può fallire lontano. Gli esercizi ti chiedono di verificare i modelli su dati reali.

::: check chk:expf-two-points
1. Trova la curva $y = a \cdot b^x$ per $(0, 5)$ e $(2, 45)$.
2. Trova la curva $y = a \cdot b^x$ per $(2, 1)$ e $(4, \frac{1}{4})$. È crescita o decadimento?
3. Una città ha 8000 abitanti e cresce del 2.5% all'anno. Scrivi il modello e trova la sua popolazione dopo 10 anni.
4. I valori 50, 60, 72, 86.4 sono misurati a passi di tempo uguali. È meglio un modello lineare o uno esponenziale? Scrivi il modello.
:::
