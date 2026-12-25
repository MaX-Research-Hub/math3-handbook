---
title: "Variabili e loro distribuzione"
source: content/S22-statistics/02-distributions/01-dst-variables.md
source_hash: "5109c5df"
translator: agent
reviewed_by: ""
---

Una classe di 25 studenti compila un breve questionario. Ogni studente indica come va a scuola, il numero di fratelli e sorelle e l'altezza in centimetri. Ciascuno di questi è una variabile: una proprietà che registriamo per ogni membro e che può cambiare da membro a membro. In S13 abbiamo incontrato due tipi di dati. Il modo di andare a scuola è [[categorical-data|qualitativo]]: i suoi valori sono nomi, come «autobus» o «a piedi». Il numero di fratelli e sorelle e l'altezza sono [[numerical-data|numerici]]: i loro valori sono numeri e le operazioni aritmetiche hanno senso.

Anche le variabili numeriche si dividono in due tipi. Il numero di fratelli e sorelle è un conteggio, con soli valori interi. L'altezza è una misura: può assumere qualsiasi valore in un intervallo e la arrotondiamo solo perché i nostri righelli hanno tacche. Questa differenza determina come raggruppiamo i valori per una tabella o un grafico.

## La distribuzione

::: definition def:dst-distribution (Distribuzione)
La **distribuzione** di una variabile in una lista di dati indica quali valori si presentano e con quale frequenza. Per una variabile qualitativa, o per un conteggio con pochi valori, è data dalla frequenza relativa di ciascun valore. Per una misura, è data dalla frequenza relativa di ciascuna classe di raggruppamento.
:::

Ricorda che la frequenza relativa di un valore è la sua frequenza divisa per il numero $n$ di membri. In percentuale, è 100 volte tanto.

::: example ex:dst-geyser-table (Le attese del geyser)
I 299 tempi di attesa di Old Faithful [@azzalini1990] sono misure, quindi li raggruppiamo in classi di 10 minuti. Ogni classe contiene il suo estremo sinistro ma non quello destro.

| Minuti | 40 a 50 | 50 a 60 | 60 a 70 | 70 a 80 | 80 a 90 | 90 a 100 | 100 a 110 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Frequenza | 16 | 60 | 32 | 81 | 90 | 19 | 1 |
| Percentuale | 5.4 | 20.1 | 10.7 | 27.1 | 30.1 | 6.4 | 0.3 |

Le frequenze hanno somma 299. Ogni percentuale è arrotondata a una cifra decimale, quindi le percentuali hanno somma 100.1 e non 100.
:::

::: proposition prop:dst-relative-sum (Le frequenze relative hanno somma 1)
Dividiamo una lista di $n$ membri in classi $1, \ldots, k$ che non si sovrappongono e che insieme contengono ogni membro, con frequenze $f_1, \ldots, f_k$. Allora le frequenze relative soddisfano
$$ \sum_{j=1}^{k} \frac{f_j}{n} = 1 . $$
:::

::: proof
Ogni membro appartiene a esattamente una classe, quindi è contato in esattamente una frequenza. Quindi $f_1 + \cdots + f_k = n$. Per la regola del fattore comune (@prop:sig-factor), $\sum_j \frac{f_j}{n} = \frac{1}{n} \sum_j f_j = \frac{n}{n} = 1$.
:::

In percentuale la somma è 100. Una tabella con somma 99.9 o 100.1, come nell'esempio, non è sbagliata. I suoi valori sono arrotondati. Ma una tabella le cui percentuali hanno somma 130 ha classi che si sovrappongono, oppure conta due volte alcuni membri.

::: pitfall pit:dst-overlap (Le classi non devono sovrapporsi)
Classi come «40 a 50» e «50 a 60» condividono l'estremo 50. Di' in quale classe finisce un'attesa di esattamente 50 minuti e usa la stessa regola per ogni classe. Altrimenti alcuni valori vengono contati due volte, oppure non vengono contati affatto.
:::

I valori di una variabile qualitativa non hanno un ordine sulla retta dei numeri. Ne mostriamo la distribuzione con un diagramma a barre, in cui l'ordine e la larghezza delle barre non hanno significato. Una variabile numerica si rappresenta con un istogramma, le cui barre poggiano sulla retta dei numeri e si toccano. Nella sezione successiva l'area di ogni barra acquista un significato.

::: check chk:dst-variables
1. Ogni variabile è qualitativa, un conteggio o una misura: il colore di un'automobile, il numero di gol in una partita, la massa di una mela?
2. Un'indagine su 40 famiglie rileva 6 senza automobile, 22 con un'automobile e 12 con due o più automobili. Calcola le frequenze relative e verifica che la loro somma sia 1.
3. Una tabella di percentuali ha somma 112. Indica un errore che può esserne la causa.
:::
