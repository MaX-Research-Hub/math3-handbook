---
title: "La lista è vicina alla normale?"
source: content/S22-statistics/05-z-scores/05-zsc-checking.md
source_hash: "08c4e85f"
translator: agent
reviewed_by: ""
---

I metodi della @sec:zsc-percents e della @sec:zsc-percentiles suppongono che la lista sia vicina a una normale. Il Capitolo 4 ha dato una prima verifica con le percentuali entro una e due deviazioni standard dalla media. Qui aggiungiamo altre due verifiche: i quartili e un grafico dell'intera lista rispetto ai percentili normali.

## La verifica dei quartili

Per una lista normale con media $\bar{x}$ e deviazione standard $\sigma$, la @sec:zsc-percentiles dà la mediana $\bar{x}$ e i quartili $\bar{x} \pm 0.674\sigma$. Confronta quindi tre coppie di numeri: la mediana della lista con $\bar{x}$, e i quartili della lista con $\bar{x} - 0.674\sigma$ e $\bar{x} + 0.674\sigma$. Per una lista vicina a una normale, ogni coppia è vicina. Anche le due metà della scatola, da $Q_1$ alla mediana e dalla mediana a $Q_3$, hanno lunghezze vicine.

::: example ex:zsc-check-heights (Le altezze superano la verifica)
Le 20 altezze dell'@ex:nor-heights hanno media 170.5 cm e deviazione standard 7.41 cm. I valori normali sono $170.5 - 0.674 \cdot 7.41 = 165.5$, 170.5 e $170.5 + 0.674 \cdot 7.41 = 175.5$. Per la regola di S13, la lista ha $Q_1 = 165.5$, mediana 170 e $Q_3 = 175$. Le tre coppie differiscono al massimo di 0.5 cm, meno di un decimo della deviazione standard (@fig:zsc-check (a)).
:::

::: example ex:zsc-check-waits (I tempi di attesa non superano la verifica)
I 20 tempi di attesa dell'@ex:nor-waits sono 2, 3, 3, 4, 4, 5, 5, 5, 6, 6, 7, 8, 9, 10, 12, 14, 17, 21, 26, 33 minuti. Hanno media 10 e deviazione standard 8.15. I valori normali sono $10 - 0.674 \cdot 8.15 = 4.5$, 10 e $10 + 0.674 \cdot 8.15 = 15.5$.

La metà inferiore è 2, 3, 3, 4, 4, 5, 5, 5, 6, 6, quindi $Q_1 = 4.5$. La metà superiore è 7, 8, 9, 10, 12, 14, 17, 21, 26, 33, quindi $Q_3 = 13$. La mediana è $\frac{6 + 7}{2} = 6.5$. Il primo quartile coincide, ma la mediana è 3.5 minuti sotto la media. La scatola da 4.5 a 6.5 è corta, mentre quella da 6.5 a 13 è lunga. La lista ha una coda lunga a destra (@fig:zsc-check (b)).
:::

::: figure fig:zsc-check {fig=s22-zsc-check width=0.95}
I quartili e la mediana di ogni lista (scatola superiore) rispetto ai valori $\bar{x} \pm 0.674\sigma$ e $\bar{x}$ di una lista normale con la stessa media e deviazione standard (scatola inferiore). (a) Le altezze: le scatole quasi coincidono. (b) I tempi di attesa: la scatola dei dati è asimmetrica.
:::

## Il grafico dei percentili normali

La verifica dei quartili usa tre punti della lista. Un grafico può usarli tutti. L'idea è di confrontare ogni valore della lista ordinata con il valore che una lista normale avrebbe nella stessa posizione.

::: definition def:zsc-plot (Grafico dei percentili normali)
Mettiamo in ordine gli $n$ valori di una lista, $x_{(1)} \le x_{(2)} \le \dots \le x_{(n)}$. Per $i = 1, \dots, n$, sia $z_i$ il numero tale che $\Phi(z_i) = \frac{i - \frac12}{n}$. Il **grafico dei percentili normali** della lista è l'insieme degli $n$ punti $\big(z_i, x_{(i)}\big)$.
:::

Perché $i - \frac12$? Degli $n$ valori, $i - 1$ stanno sotto $x_{(i)}$ e $n - i$ stanno sopra. Contiamo $x_{(i)}$ per metà sotto e per metà sopra. Allora la frazione della lista sotto $x_{(i)}$ è $\frac{i - \frac12}{n}$. Quindi $z_i$ è la posizione sulla curva normale standard che corrisponde alla posizione di $x_{(i)}$ nella lista. Per esempio, con $n = 20$, il valore minimo corrisponde all'area $\frac{0.5}{20} = 0.025$, cioè a $z_1 = -1.96$.

Se la lista è vicina a una normale con media $\bar{x}$ e deviazione standard $\sigma$, allora $x_{(i)}$ è vicino al percentile $\bar{x} + z_i \sigma$. Quindi i punti si dispongono vicino alla retta $x = \bar{x} + \sigma z$, con pendenza $\sigma$. Un grafico che si allontana dalla retta indica una lista che non è normale.

::: example ex:zsc-plots (Due grafici)
La @fig:zsc-qq mostra i grafici dei percentili normali delle altezze e dei tempi di attesa, ciascuno con la retta $x = \bar{x} + \sigma z$. Le altezze si dispongono vicino alla loro retta dall'inizio alla fine. I tempi di attesa stanno sopra la retta a entrambi gli estremi e sotto al centro. A sinistra i punti sono appiattiti: i tempi di attesa più piccoli sono molto vicini tra loro e non possono scendere sotto 0. A destra crescono rapidamente: i tempi di attesa più grandi sono molto distanziati. Questa curvatura è il segno di una coda lunga a destra.
:::

::: figure fig:zsc-qq {fig=s22-zsc-qq width=0.95}
Grafici dei percentili normali di 20 valori, con il valore $x_{(i)}$ in verticale e $z_i$ in orizzontale. La retta grigia è $x = \bar{x} + \sigma z$. (a) Le altezze si dispongono vicino alla retta. (b) I tempi di attesa si curvano verso l'alto, segno di una coda lunga a destra.
:::

::: remark rem:zsc-qq (Grafici al computer)
I programmi di statistica tracciano questo grafico per qualsiasi lista, spesso con il nome «grafico dei quantili normali» o «grafico Q-Q». Alcuni programmi usano una regola leggermente diversa per $z_i$, e alcuni mettono $z_i$ in verticale e i valori in orizzontale. La lettura è la stessa: una striscia dritta di punti significa che la lista è vicina a una normale.
:::

::: pitfall pit:zsc-small-lists (Le liste corte oscillano)
Una lista di 10 o 20 valori proveniente da una popolazione normale non si dispone esattamente su una retta. Gli estremi oscillano di più, perché sono determinati da pochi valori. Non escludere che la lista sia normale per un solo punto a un estremo. Cerca una curvatura evidente che coinvolga molti punti, come nella @fig:zsc-qq (b).
:::

::: check chk:zsc-checking
Una lista di 8 valori è 1, 2, 2, 3, 3, 4, 9, 16. (a) Trova $z_1$ e $z_8$ per il suo grafico dei percentili normali. (b) La lista ha media 5 e deviazione standard 4.74. Usa la verifica dei quartili per stabilire se è vicina a una normale.
:::
