---
title: "Parametri e statistiche"
source: content/S22-statistics/08-sampling-distributions/01-sdi-parameter.md
source_hash: "67d3e6be"
translator: agent
reviewed_by: ""
---

Un sondaggio chiede a 1000 elettori di un Paese se sostengono una nuova legge, e 520 rispondono di sì. Il giornale stampa «il 52% sostiene la legge». Ma quel 52% è un dato relativo a 1000 persone. Il numero che il giornale vuole è la percentuale di tutti gli elettori del Paese, e nessuno lo conosce. In questa sezione riprendiamo i due tipi di numeri e la statistica che questo capitolo studia più di tutte.

## Due tipi di numeri

Il Capitolo 1 ha già dato loro un nome. Un [[population-parameter|parametro]] è un numero che descrive un'intera popolazione. Una [[sample-statistic|statistica]] è un numero calcolato a partire da un campione.

Un parametro è fisso, ma nella maggior parte degli studi non è noto. Una statistica è nota appena abbiamo il campione, ma cambia da un campione all'altro. Usiamo una statistica per stimare un parametro. La tabella mostra le coppie che questo libro utilizza.

| | Parametro (popolazione) | Statistica (campione) |
| --- | --- | --- |
| proporzione con una caratteristica | $p$ | $\hat{p}$ |
| media | $\mu$ | $\bar{x}$ |
| deviazione standard | $\sigma$ | $s$ |

Il simbolo $\hat{p}$ si legge «p cappuccio». Il cappuccio indica che il numero è una stima di $p$ ricavata dai dati.

::: definition def:sdi-sample-proportion (Proporzione campionaria)
Prendiamo un campione di $n$ elementi da una popolazione, e sia $X$ il numero di quelli che hanno una certa caratteristica. La **proporzione campionaria** è $\hat{p} = \frac{X}{n}$. La proporzione $p$ di elementi con la caratteristica nell'intera popolazione è la proporzione della popolazione.
:::

::: example ex:sdi-poll-names (I numeri di un sondaggio)
Nel sondaggio qui sopra, $n = 1000$ e $X = 520$, quindi $\hat{p} = 0.52$. Questa è una statistica. La proporzione $p$ di tutti gli elettori che sostengono la legge è un parametro. Un secondo sondaggio condotto su altri 1000 elettori dà un altro $\hat{p}$, ma lo stesso $p$.
:::

::: example ex:sdi-heights (Le altezze in una scuola)
Una scuola ha 1200 studenti. Un'insegnante misura l'altezza di 40 studenti scelti a caso e trova l'altezza media $\bar{x} = 163.2$ cm e la deviazione standard campionaria $s = 8.1$ cm. Questi numeri sono statistiche. L'altezza media $\mu$ di tutti i 1200 studenti è un parametro. Se l'insegnante misurasse tutti i 1200 studenti, lo studio sarebbe un censimento e $\mu$ sarebbe noto.
:::

## Un'estrazione a caso

In questo capitolo un campione è sempre un campione casuale semplice, estratto con reinserimento. Scegliamo un elemento della popolazione a sorte, in modo che ogni elemento abbia la stessa probabilità. Lo annotiamo e lo rimettiamo dentro. Poi scegliamo di nuovo nello stesso modo, per $n$ volte. Le estrazioni sono prove indipendenti nel senso di S21. Un elemento può uscire due volte. I sondaggi reali estraggono senza reinserimento, ma nella Sezione 4 vedremo che per una popolazione grande la differenza è trascurabile.

Una popolazione ha $N$ elementi, e $M$ di questi hanno una certa caratteristica. In un'estrazione a caso, ogni elemento ha probabilità $\frac{1}{N}$, quindi la probabilità di estrarre un elemento con la caratteristica è $\frac{M}{N} = p$. In $n$ estrazioni con reinserimento, le estrazioni sono prove indipendenti con la stessa probabilità $p$ di successo. Quindi il numero $X$ di elementi con la caratteristica nel campione ha distribuzione binomiale con parametri $n$ e $p$.

::: pitfall
La proporzione campionaria $\hat{p}$ non è la proporzione della popolazione $p$. Un articolo di giornale che scrive «il 52% degli elettori sostiene la legge» dopo un sondaggio presenta una statistica come se fosse un parametro. Il resto di questo capitolo misura quanto le due possano differire.
:::

Una statistica ci dice qualcosa sulla popolazione solo quando il campione è estratto in modo corretto. Un campione formato dalle persone che rispondono a un questionario online, o dagli amici di chi conduce il sondaggio, non è casuale. Il Capitolo 1 mostra come un campione di questo tipo possa essere molto lontano dalla popolazione, per quanto grande sia. Le formule di questo capitolo valgono solo per campioni casuali.

::: check chk:sdi-parameter
1. Una fabbrica produce 50 000 lampadine in una settimana. Un ispettore ne prova 200 scelte a caso e 6 non funzionano. Trova $n$, $X$ e $\hat{p}$. Qual è il parametro in questo caso?
2. Per ciascun numero, di' se è un parametro o una statistica. (a) L'età media di tutti gli abitanti di una città, ricavata da un censimento. (b) La percentuale di studenti mancini in una classe di 30 che uno studente usa per stimare la percentuale in tutto il Paese. (c) La massa media di 20 mele raccolte a caso da un camion.
3. Una popolazione ha 5 elementi e 2 di questi hanno una certa caratteristica. In 3 estrazioni a caso con reinserimento, qual è la probabilità che tutte e 3 diano un elemento con la caratteristica?
:::
