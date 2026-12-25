---
title: "Percentili"
source: content/S22-statistics/05-z-scores/04-zsc-percentiles.md
source_hash: "837c2e7e"
translator: agent
reviewed_by: ""
---

Il risultato di un test si presenta spesso così: «Lan è al 90° percentile». Questo dice quale percentuale della classe sta sotto Lan, non quale percentuale di punti Lan ha ottenuto. In questa sezione definiamo i percentili per una lista e per una curva normale. Per una curva normale li troviamo usando la tabella di $\Phi$ al contrario.

## Percentili di una lista

::: definition def:zsc-rank (Rango percentile)
Il **rango percentile** di un valore $x$ in una lista è la percentuale dei valori della lista che sono minori di $x$.
:::

::: definition def:zsc-percentile (Percentile di una lista)
Sia $0 < p < 100$. Un $p$-esimo **percentile** di una lista è un numero $c$ tale che almeno $p\%$ dei valori sono $\le c$ e almeno $(100 - p)\%$ dei valori sono $\ge c$.
:::

::: example ex:zsc-ranks (I ranghi di Lan)
Nel test di matematica della @fig:zsc-opening, 16 dei 20 punteggi sono minori di 70. Quindi il rango percentile di Lan in matematica è $\frac{16}{20} = 80\%$, o, in breve, 80. In inglese, 18 dei 20 punteggi sono minori di 80, quindi il rango percentile è 90. I ranghi confermano i punteggi z dell'@ex:zsc-lan: il risultato in inglese è migliore.
:::

::: example ex:zsc-height-percentiles (Percentili di 20 altezze)
Le 20 altezze inventate dell'@ex:nor-heights, in ordine, sono 156, 160, 162, 164, 165, 166, 167, 168, 169, 170, 170, 171, 172, 173, 174, 176, 178, 180, 184, 185 cm.

Per il 90° percentile, almeno 18 valori devono essere $\le c$ e almeno 2 valori devono essere $\ge c$. Vanno bene tutti i numeri $c$ da 180 a 184, e nessun altro. Per il 50° percentile, almeno 10 valori devono essere $\le c$ e almeno 10 devono essere $\ge c$. Va bene solo $c = 170$, e 170 è la mediana.

I quartili di S13 sono $Q_1 = 165.5$ e $Q_3 = 175$. Cinque valori sono $\le 165.5$ e quindici sono $\ge 165.5$, quindi $Q_1$ è un 25° percentile. Allo stesso modo, $Q_3$ è un 75° percentile.
:::

Una lista breve può avere molti $p$-esimi percentili, come mostra l'esempio. I libri e i computer usano regole diverse per scegliere uno di essi, quindi le loro risposte possono differire un po'. Per una lista lunga le differenze sono piccole.

Quando una lista è vicina a una normale, la curva normale stima anche i ranghi percentile. Il rango di $x$ è circa $100\,\Phi(z)$, dove $z$ è il punteggio z di $x$ (@prop:zsc-areas).

::: example ex:zsc-rank-normal (Un rango dalla curva)
Nelle 20 altezze dell'@ex:zsc-height-percentiles, 15 valori sono minori di 176 cm, quindi il rango percentile di 176 è 75. La curva normale dà una stima. Il punteggio z è $\frac{176 - 170.5}{7.41} = 0.74$. La tabella dà $\Phi(0.7) = 0.7580$ e $\Phi(0.8) = 0.7881$, quindi $\Phi(0.74) \approx 0.7580 + 0.4 \cdot 0.0301 = 0.770$. La stima è 77, vicina al vero rango 75.
:::

::: pitfall pit:zsc-rank-percent (Un rango non è un punteggio)
Il rango percentile 80 non dice che Lan ha ottenuto l'80% dei punti. Lan ha ottenuto 70 punti su 100 in matematica, e l'80% della classe ha ottenuto meno. Una percentuale dei punti e una percentuale della classe sono cose diverse.
:::

## Percentili di una curva normale

::: definition def:zsc-normal-percentile (Percentile di una curva normale)
Sia $0 < p < 100$. Il $p$-esimo **percentile di una curva normale** è il numero $c$ tale che l'area sotto la curva a sinistra di $c$ è $\frac{p}{100}$.
:::

Per trovarlo, usa la tabella di $\Phi$ al contrario: cerca l'area $\frac{p}{100}$ nella tabella e leggi il valore $z$ corrispondente.

::: example ex:zsc-ninety (Il 90° percentile della curva standard)
Troviamo $z$ con $\Phi(z) = 0.90$. Nella tabella, $\Phi(1.2) = 0.8849$ e $\Phi(1.3) = 0.9032$. Il numero 0.90 si trova tra questi due, a $\frac{0.90 - 0.8849}{0.9032 - 0.8849} = 0.83$ del percorso. Quindi $z$ è circa $1.2 + 0.083 = 1.28$ (@fig:zsc-backwards). Un computer dà 1.2816.
:::

::: figure fig:zsc-backwards {fig=s22-zsc-backwards width=0.9}
La tabella usata al contrario. L'area a sinistra di $z = 1.28$ è 0.90, quindi 1.28 è il 90° percentile della curva normale standard.
:::

Indichiamo con $z_p$ il $p$-esimo percentile della curva normale standard, cioè $\Phi(z_p) = \frac{p}{100}$. I valori che usiamo più spesso sono i seguenti.

| $p$ | 50 | 75 | 80 | 90 | 95 | 97.5 | 99 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| $z_p$ | 0 | 0.674 | 0.842 | 1.282 | 1.645 | 1.960 | 2.326 |

::: proposition prop:zsc-normal-percentile (Percentili di una curva normale qualsiasi)
Sia $0 < p < 100$, e sia $z_p$ tale che $\Phi(z_p) = \frac{p}{100}$. Allora:

1. $\mu + z_p \sigma$ è il $p$-esimo percentile della curva normale con media $\mu$ e deviazione standard $\sigma$, e nessun altro numero ha l'area $\frac{p}{100}$ alla sua sinistra;
2. $z_{100 - p} = -z_p$.
:::

::: proof
1. Il punteggio z di $c = \mu + z_p \sigma$ è $z_p$. Per la @prop:zsc-areas, l'area a sinistra di $c$ è $\Phi(z_p) = \frac{p}{100}$. Sia $c' > c$. L'area a sinistra di $c'$ è l'area a sinistra di $c$ più l'area tra $c$ e $c'$. La curva sta sopra l'asse, poiché $e^t > 0$ per ogni $t$. Quindi l'area tra $c$ e $c'$ è positiva, e l'area a sinistra di $c'$ è maggiore di $\frac{p}{100}$. Allo stesso modo, ogni $c' < c$ ha meno area alla sua sinistra.

2. Per la @prop:nor-rules, $\Phi(-z_p) = 1 - \Phi(z_p) = 1 - \frac{p}{100} = \frac{100 - p}{100}$. Per il punto 1 con $\mu = 0$ e $\sigma = 1$, l'unico numero con questa area alla sua sinistra è $z_{100 - p}$. Quindi $z_{100 - p} = -z_p$.
:::

::: example ex:zsc-tall (Il decimo più alto)
Per le altezze dell'@ex:zsc-heights, con media 158 cm e deviazione standard 6 cm, quanto è alta una donna che fa parte del 10% più alto? Il 90° percentile è $158 + 1.282 \cdot 6 = 165.7$ cm. Quindi il 10% più alto supera circa 165.7 cm.
:::

## I quartili di una curva normale

Il 25º e il 75° percentile di una curva normale sono i suoi quartili. Per la tabella e la @prop:zsc-normal-percentile sono $\mu - 0.674\sigma$ e $\mu + 0.674\sigma$. Con la mediana $\mu$, dividono l'area in quattro parti di 0.25 (@fig:zsc-quartiles).

::: proposition prop:zsc-normal-box (Il diagramma a scatola di una curva normale)
Per una curva normale con deviazione standard $\sigma$:

1. lo scarto interquartile è $1.349\sigma$, con tre decimali;
2. le recinzioni della regola $1.5 \times \text{IQR}$ di S13 si trovano in $\mu \pm 2.698\sigma$, e l'area al di fuori è 0.0070.
:::

::: proof
1. Con il valore più esatto $z_{75} = 0.6745$, l'IQR è $(\mu + 0.6745\sigma) - (\mu - 0.6745\sigma) = 1.349\sigma$.

2. La recinzione superiore è $Q_3 + 1.5 \cdot \text{IQR} = \mu + (0.6745 + 1.5 \cdot 1.349)\sigma = \mu + 2.698\sigma$, e la recinzione inferiore è $\mu - 2.698\sigma$ allo stesso modo. Per la @prop:nor-rules, l'area all'esterno di entrambe le recinzioni è $2\big(1 - \Phi(2.698)\big)$. Un computer dà $\Phi(2.698) = 0.9965$, quindi l'area è 0.0070.
:::

::: figure fig:zsc-quartiles {fig=s22-zsc-quartiles width=0.95}
I quartili $\mu \pm 0.674\sigma$ e la mediana $\mu$ dividono l'area sotto una curva normale in quattro parti di 0.25. Sotto c'è il diagramma a scatola della curva, con linee tratteggiate alle recinzioni $\mu \pm 2.698\sigma$.
:::

Quindi la regola di S13 segnala circa 7 valori su 1000 di una lunga lista normale come valori anomali. In una lista normale di 20 valori, un valore anomalo secondo questa regola è raro. Una lista con diversi valori anomali probabilmente non è normale.

::: check chk:zsc-percentiles
I punteggi in un ampio test seguono una curva normale con media 500 e deviazione standard 100 (numeri inventati). (a) Trova il 95º e il 5° percentile. (b) Trova i quartili e lo scarto interquartile.
:::
