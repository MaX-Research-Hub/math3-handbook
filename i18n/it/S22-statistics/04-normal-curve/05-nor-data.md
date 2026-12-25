---
title: "Dati vicini alla normale"
source: content/S22-statistics/04-normal-curve/05-nor-data.md
source_hash: "8fcbdab3"
translator: agent
reviewed_by: ""
---

Una curva normale è un modello. Alcune distribuzioni lo seguono da vicino, altre non lo seguono affatto. In questa sezione confrontiamo la curva normale con una distribuzione binomiale, con una lista inventata vicina alla normale e con una lista inventata che non lo è.

## Conteggi di successi

Sia $X$ il numero di teste in 100 lanci di una moneta equilibrata. Per S21, $X$ ha media $np = 50$ e deviazione standard $\sqrt{np(1 - p)} = \sqrt{25} = 5$. Nella @fig:nor-opening la barra di ogni conteggio $k$ si trova sull'intervallo da $k - \frac12$ a $k + \frac12$, con altezza $P(X = k)$.

::: proposition prop:nor-bars (Le probabilità come aree delle barre)
Sia $X$ una grandezza a valori interi, e disegniamo su ogni $k$ una barra da $k - \frac12$ a $k + \frac12$ con altezza $P(X = k)$. Allora per interi $a \le b$, la probabilità $P(a \le X \le b)$ è l'area delle barre sull'intervallo da $a - \frac12$ a $b + \frac12$.
:::

::: proof
Ogni barra ha larghezza 1, quindi la sua area è la sua altezza $P(X = k)$. Le barre sull'intervallo da $a - \frac12$ a $b + \frac12$ sono esattamente le barre di $k = a, a + 1, \dots, b$, e non si sovrappongono. Gli eventi $X = k$ per questi $k$ sono incompatibili, quindi la somma delle loro probabilità è $P(a \le X \le b)$.
:::

Quindi per confrontare la curva normale con le barre, dobbiamo prendere l'area da $a - \frac12$ a $b + \frac12$, non da $a$ a $b$. Questo spostamento di $\frac12$ è la **correzione di continuità**.

::: example ex:nor-coin (Teste in 100 lanci)
(a) Per $45 \le X \le 55$ prendiamo l'area da 44.5 a 55.5 sotto la curva normale con media 50 e deviazione standard 5. Gli estremi hanno $z = \pm\frac{5.5}{5} = \pm 1.1$, quindi l'area è $2\Phi(1.1) - 1 = 2 \times 0.8643 - 1 = 0.7286$. Il valore binomiale esatto è 0.7287. Senza la correzione prenderemmo $z = \pm 1$ e otterremmo 0.6827, che è lontano dal valore esatto.

(b) Per $X \ge 60$ prendiamo l'area a destra di 59.5, con $z = \frac{9.5}{5} = 1.9$. Vale $1 - \Phi(1.9) = 1 - 0.9713 = 0.0287$. Il valore esatto è 0.0284.
:::

::: remark rem:nor-de-moivre
Il fatto alla base di queste buone approssimazioni è il teorema di de Moivre e Laplace. Per una probabilità di successo $p$ fissata e un numero grande $n$ di prove, le barre della distribuzione binomiale seguono la curva normale con media $np$ e deviazione standard $\sqrt{np(1 - p)}$. È un caso particolare del teorema del limite centrale del Capitolo 8, e questo libro lo usa senza dimostrazione. Una regola pratica comune chiede almeno 10 successi attesi e almeno 10 insuccessi attesi, cioè $np \ge 10$ e $n(1 - p) \ge 10$ [@diez2019].
:::

::: pitfall pit:nor-small-p (Un successo raro)
Per $n = 20$ e $p = 0.05$ il numero atteso di successi è $np = 1$, ben lontano da 10. La distribuzione è asimmetrica: $P(X = 0) = 0.3585$ e $P(X = 1) = 0.3774$, e le barre decrescono verso destra. La curva normale con media 1 e deviazione standard $\sqrt{0.95} \approx 0.975$ mette l'area $\Phi(-1.54) \approx 0.062$ a sinistra di $-0.5$, su conteggi negativi che non possono verificarsi. Non usare la curva normale in questo caso.
:::

## Liste di dati

Per una lista di dati non abbiamo un teorema. La confrontiamo con la curva normale che ha la stessa media e la stessa deviazione standard, e guardiamo.

::: example ex:nor-heights (Una lista vicina alla normale)
Le altezze di 20 studenti, in cm, sono 156, 160, 162, 164, 165, 166, 167, 168, 169, 170, 170, 171, 172, 173, 174, 176, 178, 180, 184 e 185. Questi numeri sono inventati. La media è $\bar{x} = 170.5$ cm, la mediana è 170 cm e la deviazione standard (con divisore $n$) è $\sigma \approx 7.41$ cm.

Entro una deviazione standard dalla media, da 163.1 a 177.9 cm, si trovano 13 delle 20 altezze, cioè il 65%. Entro due deviazioni standard, da 155.7 a 185.3 cm, si trovano tutte e 20. La curva normale prevede il 68% e il 95%. Per 20 valori è un buon accordo: un'altezza in più dentro la prima fascia darebbe il 70%. La media e la mediana sono vicine, come per una curva simmetrica. La @fig:nor-shapes (a) mostra l'istogramma con la curva normale.
:::

::: figure fig:nor-shapes {fig=s22-nor-shapes width=0.95}
Due liste inventate di 20 valori su una scala di densità, ciascuna con la curva normale della propria media e deviazione standard. (a) Altezze: la curva segue le barre. (b) Tempi di attesa: le barre sono asimmetriche a destra e la curva scende sotto 0.
:::

::: example ex:nor-waits (Una lista lontana dalla normale)
I tempi di attesa di 20 pazienti in una clinica, in minuti, sono 2, 3, 3, 4, 4, 5, 5, 5, 6, 6, 7, 8, 9, 10, 12, 14, 17, 21, 26 e 33. Questi numeri sono inventati. La media è 10 minuti, la mediana è 6.5 minuti e la deviazione standard è circa 8.15 minuti.

Entro una deviazione standard, da 1.85 a 18.15 minuti, si trovano 17 dei 20 tempi, cioè l'85%, non il 68%. La media si trova ben a destra della mediana: è il segno di una coda lunga a destra. La curva normale con media 10 e deviazione standard 8.15 mette l'area $\Phi(-1.23) \approx 0.11$ a sinistra di 0, quindi prevede che l'11% dei pazienti aspetti un tempo negativo. La @fig:nor-shapes (b) mostra il disaccordo. Un modello normale è sbagliato per questa lista.
:::

I due esempi suggeriscono una breve verifica. Una lista è vicina alla normale quando il suo istogramma è approssimativamente simmetrico con un solo picco e la media e la mediana sono vicine. Inoltre, circa il 68% e il 95% dei valori cade entro una e due deviazioni standard dalla media. Una lista di valori che non possono essere negativi, con una deviazione standard grande quanto la media, non può essere vicina alla normale: la curva normale metterebbe una grande area sotto 0. Nel Capitolo 5 aggiungiamo una verifica con i quartili.

::: pitfall pit:nor-everything-normal (Non tutti i dati sono normali)
La parola «normale» fa pensare che le altre distribuzioni siano strane. Non lo sono. Una lista con un limite inferiore di 0 e nessun limite superiore, come i tempi di attesa sopra, è spesso asimmetrica a destra. Usa la curva normale solo dopo aver osservato l'istogramma.
:::

::: check chk:nor-data
1. Un dado equilibrato viene lanciato 600 volte. Il numero di sei ha media 100 e deviazione standard circa 9.13. Stima la probabilità che escano al massimo 90 sei con la correzione di continuità.
2. Una lista di voti d'esame da 0 a 100 ha media 85 e deviazione standard 12. Il suo istogramma può essere vicino a una curva normale? Guarda l'area oltre 100.
3. Spiega in una frase perché la correzione di continuità è necessaria per i conteggi ma non per una curva di densità.
:::
