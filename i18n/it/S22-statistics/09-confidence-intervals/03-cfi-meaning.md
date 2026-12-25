---
title: "Che cosa significa 95%"
source: content/S22-statistics/09-confidence-intervals/03-cfi-meaning.md
source_hash: "a80ccb98"
translator: agent
reviewed_by: ""
---

La parola «confidenza» sembra indicare una sensazione. In statistica è un'affermazione su un metodo, cioè su tutti i campioni che avremmo potuto estrarre. Una simulazione mostra che cosa dice.

## Cinquanta intervalli

Simuliamo 50 campioni di 100 da una popolazione con $p = 0.4$ e calcoliamo l'intervallo al 95% di ciascun campione. La @fig:cfi-fifty mostra il risultato. In questa simulazione, 48 intervalli contengono $p = 0.4$ e 2 no. I due campioni che lo mancano hanno dato $\hat{p} = 0.25$ e $\hat{p} = 0.51$.

::: figure fig:cfi-fifty {fig=s22-cfi-fifty width=1}
Cinquanta intervalli di confidenza al 95%, ciascuno da un campione simulato di 100 osservazioni proveniente da una popolazione con $p = 0.4$. La retta tratteggiata è $p$. Quarantotto intervalli la attraversano. I due intervalli neri la mancano.
:::

Il numero di intervalli mancati su 50 è a sua volta casuale. Ogni intervallo manca $p$ con probabilità circa 0.05, quindi in media lo mancano 2.5 intervalli su 50. Un'altra esecuzione della simulazione può darne 0, 2, 4 o 6. Con molte migliaia di intervalli, la proporzione di quelli che contengono $p$ si avvicina a 0.948, il valore esatto della Sezione 2.

Puoi fare questa simulazione con un foglio di calcolo, come nel Capitolo 8.

1. Nelle celle da A1 a CV1, scrivi `=IF(RAND()<0.4,1,0)`. Sono 100 estrazioni.
2. In CW1, scrivi `=AVERAGE(A1:CV1)` per $\hat{p}$. In CX1, scrivi `=1.96*SQRT(CW1*(1-CW1)/100)` per il margine d'errore.
3. In CY1, scrivi `=IF(ABS(CW1-0.4)<=CX1,1,0)`. Vale 1 quando l'intervallo contiene 0.4.
4. Copia la riga fino alla riga 1000 e calcola la media della colonna CY.

La media della colonna CY è la proporzione di intervalli corretti. Di solito è compresa tra circa 0.93 e 0.96.

## L'interpretazione corretta

Quindi «confidenza al 95%» significa: il metodo produce un intervallo che contiene il parametro nel 95% di tutti i campioni. Dopo che abbiamo calcolato un intervallo, per esempio da 0.489 a 0.551, non c'è più probabilità in gioco. Il parametro $p$ è un numero fisso e anche l'intervallo è fisso. O contiene $p$ o non lo contiene, e noi non sappiamo quale dei due casi è quello vero. Ci fidiamo dell'intervallo perché proviene da un metodo che funziona nel 95% dei casi.

::: pitfall
Non dire «c'è il 95% di probabilità che $p$ sia tra 0.489 e 0.551». Di' «abbiamo una confidenza del 95% che $p$ sia tra 0.489 e 0.551» e sappi che questo significa: il metodo produce un intervallo corretto nel 95% di tutti i campioni.
:::

::: pitfall
Un intervallo di confidenza al 95% non dice nulla sul campione successivo. Se un'altra indagine di 1000 persone pone la stessa domanda, la probabilità che il suo $\hat{p}$ cada tra 0.489 e 0.551 non è per forza 0.95. Entrambe le indagini variano attorno a $p$, e il primo intervallo non è per forza centrato in $p$. Per $p = 0.5$, un calcolo esatto con la distribuzione binomiale mostra che il secondo $\hat{p}$ cade fuori dal primo intervallo in circa il 17% di tutte le coppie di indagini.
:::

## Altri livelli

Un intervallo al 95% non è l'unica scelta. Un intervallo al 99% sbaglia meno spesso, ma è più lungo.

::: definition def:cfi-critical (Valore critico)
Sia $0 < C < 1$. Il **valore critico** $z^{*}$ per il livello $C$ è il numero $z^{*} > 0$ tale che l'area sotto la curva normale standard tra $-z^{*}$ e $z^{*}$ sia $C$, cioè tale che $2\Phi(z^{*}) - 1 = C$.
:::

La funzione $\Phi$ è crescente, quindi $2\Phi(z) - 1$ cresce da 0 in $z = 0$ verso 1, e possiamo trovare $z^{*}$ per bisezione: proviamo un valore e saliamo o scendiamo. La tabella dà i tre livelli più comuni. La @fig:cfi-levels mostra le tre aree.

| Livello $C$ | 90% | 95% | 99% |
| --- | --- | --- | --- |
| $z^{*}$ | 1.645 | 1.960 | 2.576 |

::: figure fig:cfi-levels {fig=s22-cfi-levels width=1}
L'area centrale $C$ della curva normale standard per $C = 0.90$, 0.95 e 0.99. Un livello più elevato richiede un valore critico più grande.
:::

::: proposition prop:cfi-level (Un intervallo a qualsiasi livello)
Sia $T$ una statistica con distribuzione campionaria normale, centro $\theta$ ed errore standard $\operatorname{SE}$, e sia $z^{*}$ il valore critico per il livello $C$. Allora l'intervallo $T \pm z^{*}\operatorname{SE}$ contiene $\theta$ con probabilità $C$. Un livello più alto produce un intervallo più lungo.
:::

::: proof
Per la @prop:cfi-turn, l'intervallo contiene $\theta$ esattamente quando $\left|\frac{T - \theta}{\operatorname{SE}}\right| \le z^{*}$. Il punteggio z di $T$ ha distribuzione normale standard, quindi questa probabilità è $\Phi(z^{*}) - \Phi(-z^{*}) = 2\Phi(z^{*}) - 1 = C$. Se $C_1 < C_2$, allora i valori critici soddisfano $z_1^{*} < z_2^{*}$, perché $2\Phi(z) - 1$ è crescente. Quindi l'intervallo per $C_2$ è più lungo.
:::

::: example ex:cfi-levels-park (Il parco a tre livelli)
Per il sondaggio con $\hat{p} = 0.52$ e $n = 1000$, l'errore standard stimato è 0.0158. L'intervallo al 90% è $0.52 \pm 0.026$, da 0.494 a 0.546. L'intervallo al 95% è $0.52 \pm 0.031$. L'intervallo al 99% è $0.52 \pm 0.041$, da 0.479 a 0.561.
:::

::: check chk:cfi-meaning
1. Una classe calcola 200 intervalli di confidenza al livello del 90%, ciascuno da un campione casuale diverso. Quanti, all'incirca, non contengono il parametro?
2. Uno studente dice: «Il mio intervallo al 95% va da 0.30 a 0.38, quindi la probabilità che $p$ sia lì dentro è 0.95». Correggi la frase.
3. Trova l'intervallo di confidenza al 99% per $p$ da un campione di 400 con $\hat{p} = 0.5$.
:::
