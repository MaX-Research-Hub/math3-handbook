---
title: Il tempo di raddoppio
source: content/S18-exponentials-and-logarithms/10-half-lives/01-hlf-doubling-time.md
source_hash: "5e258218"
translator: agent
reviewed_by: ""
---

Nel Capitolo 1 una quantità raddoppiava a ogni passo: i chicchi di riso su una scacchiera, oppure una coltura di batteri che si divide ogni 20 minuti. La maggior parte delle quantità in natura cresce per un fattore ogni unità di tempo, come 1.15 in un'ora o 1.05 in un anno. Anche queste raddoppiano, ma dopo un tempo che dobbiamo calcolare. Dimostriamo che questo tempo non dipende dal punto di partenza.

## Lo stesso tempo da ogni punto di partenza

Prendiamo un [[exponential-model|modello esponenziale]] $Q(t) = a \cdot b^t$ con il [[initial-value|valore iniziale]] $a > 0$ e il [[growth-factor|fattore di crescita]] $b > 1$, così che $Q$ sia in [[exponential-growth|crescita esponenziale]]. Partiamo da un istante $t$, con la quantità $Q(t)$. Dopo quanto tempo la quantità è raddoppiata?

::: theorem thm:hlf-doubling (Il tempo di raddoppio)
Sia $Q(t) = a \cdot b^t$ con $a > 0$ e $b > 1$. Esiste esattamente un numero $T > 0$ tale che $Q(t + T) = 2\,Q(t)$ per ogni numero reale $t$. È
$$ T = \log_b 2 = \frac{\log 2}{\log b} = \frac{\ln 2}{\ln b}. $$
:::

::: proof
Fissiamo un istante $t$ e sia $s$ un numero reale. Per la proprietà del prodotto di potenze (@thm:rexp-laws), $Q(t + s) = a \, b^{t + s} = a \, b^t \, b^s = Q(t) \, b^s$. Il numero $Q(t) = a \, b^t$ è positivo, quindi possiamo dividere per $Q(t)$:
$$ Q(t + s) = 2\,Q(t) \quad \text{esattamente quando} \quad b^s = 2. $$
L'[[exponential-equation|equazione esponenziale]] $b^s = 2$ non contiene $t$. Per il @thm:xeq-solve ha esattamente una soluzione, $s = \log_b 2$, il [[logarithm|logaritmo]] di 2 in base $b$. Poiché $2 > 1 = b^0$ e $x \mapsto b^x$ è crescente (@thm:expf-shape), $s > 0$. Il cambiamento di base (@thm:logl-change) dà i due quozienti.
:::

::: definition def:hlf-doubling-time (Tempo di raddoppio)
Il **tempo di raddoppio** di un modello di crescita esponenziale $Q(t) = a \cdot b^t$ è il numero $T = \log_b 2$. In ogni intervallo di lunghezza $T$, la quantità raddoppia, indipendentemente dal punto di partenza.
:::

La @fig:hlf-same-time mostra il teorema. Ogni passo di lunghezza $T$ sull'asse dei tempi raddoppia l'altezza del grafico.

::: figure fig:hlf-same-time {fig=s18-hlf-same-time width=0.7}
Il modello $Q(t) = 3 \cdot 1.5^t$ ha tempo di raddoppio $T = \frac{\log 2}{\log 1.5} \approx 1.71$. A partire da $t = 0.5$, le altezze $3.67$, $7.35$, $14.7$ e $29.4$ sono ciascuna il doppio della precedente. Gli intervalli sull'asse dei tempi sono uguali.
:::

::: example ex:hlf-culture (Una coltura di batteri)
Una coltura di batteri cresce del 15% ogni ora. Trova il suo tempo di raddoppio.

Il fattore di crescita è $b = 1.15$. Quindi $T = \frac{\log 2}{\log 1.15} \approx \frac{0.30103}{0.06070} \approx 4.96$ ore. Verifica: $1.15^{4.96} \approx 2.00$.
:::

Gli stessi passi danno il tempo di raddoppio del denaro. Il denaro che rende il 5% l'anno, con interessi accreditati una volta l'anno, ha $b = 1.05$ e $T = \frac{\log 2}{\log 1.05} \approx 14.21$ anni. È il valore trovato nel Capitolo 8 (@ex:logl-calculator).

## Tempo di raddoppio e base 2

::: proposition prop:hlf-base-two (Il modello con base 2)
Sia $Q(t) = a \cdot b^t$ con $a > 0$, $b > 1$ e tempo di raddoppio $T$. Allora
$$ Q(t) = a \cdot 2^{t/T} \qquad \text{per ogni numero reale } t. $$
:::

::: proof
Per il @thm:hlf-doubling, $b^T = 2$. Eleviamo entrambi i membri alla potenza $\frac1T$ e usiamo la proprietà della potenza di potenza (@thm:rexp-laws): $b = \left(b^T\right)^{1/T} = 2^{1/T}$. Quindi $b^t = \left(2^{1/T}\right)^t = 2^{t/T}$, e $Q(t) = a \cdot 2^{t/T}$.
:::

L'esponente $\frac{t}{T}$ conta i raddoppi nel tempo $t$. In 10 ore, la coltura dell'@ex:hlf-culture raddoppia $\frac{10}{4.96} \approx 2.02$ volte e si moltiplica per $2^{2.02} \approx 4.05$.

## Il tempo di raddoppio da due misure

Spesso non conosciamo $b$. Misuriamo la quantità due volte e ricaviamo il tempo di raddoppio dal rapporto.

::: example ex:hlf-two-counts (Due conteggi di cellule)
Un biologo conta 500 cellule dopo 2 ore e 4500 cellule dopo 8 ore. Supponiamo che la crescita sia esponenziale. Trova il tempo di raddoppio.

In 6 ore il numero si moltiplica per $\frac{4500}{500} = 9$. Il numero di raddoppi in 6 ore è $\log_2 9 = \frac{\log 9}{\log 2} \approx 3.17$. Quindi $T \approx \frac{6}{3.17} \approx 1.89$ ore.
:::

Il metodo dell'esempio vale per ogni coppia di misure. Se $Q$ si moltiplica per $F > 1$ nell'intervallo di tempo $D$, allora $F = 2^{D/T}$, quindi $\frac{D}{T} = \log_2 F$ e
$$ T = \frac{D}{\log_2 F} = \frac{D \log 2}{\log F}. $$
La stessa idea dà il tempo per triplicare: è $T \log_2 3 \approx 1.585\,T$.

::: check chk:hlf-doubling-time
1. Trova il tempo di raddoppio di $Q(t) = 7 \cdot 1.08^t$, con $t$ in anni.
2. Una città passa da 20 000 a 26 000 abitanti in 6 anni. Supponiamo che la crescita sia esponenziale. Trova il suo tempo di raddoppio.
3. Il tempo di raddoppio di un modello è di 3 giorni. Per quale fattore si moltiplica la quantità in 12 giorni? In 1 giorno?
4. Dimostra che il tempo per moltiplicarsi per 8 è di tre tempi di raddoppio.
:::
