---
title: Benigna o maligna
source: content/C5-data-analysis/05-classification/01-clf-opening.md
source_hash: "f7b10664"
translator: agent
reviewed_by: ""
---

I dati diagnostici del Wisconsin di Street, Wolberg e Mangasarian descrivono 569 tumori mammari, 212 maligni e 357 benigni [@street1993]. Un ago sottile preleva le cellule da ciascun tumore e un programma misura i nuclei cellulari in un'immagine. Sono presenti 10 grandezze, quali il raggio, la tessitura, l'area e i punti concavi, una misura del numero di parti concave del profilo. Per ciascuna, i dati forniscono la media sui nuclei, l'errore standard e la media dei tre valori più grandi. Quindi ciascun tumore ha 30 misurazioni. La maggior parte del capitolo utilizza le 10 medie; la @sec:clf-logistic e la @sec:clf-irls utilizzano anche tutte le 30.

## Classificatori ed errori di prova

Siano le classi $1, \dots, K$. Un classificatore è una funzione $g$ da $\mathbb{R}^p$ a $\{1, \dots, K\}$: assegna la classe $g(x)$ alle misurazioni $x$. Per i tumori $K = 2$, e scriviamo le classi come 1 per maligno e 0 per benigno. Un metodo costruisce $g$ a partire da dati di addestramento $(x_1, y_1), \dots, (x_n, y_n)$, dove $y_i$ è la classe di $x_i$.

L'errore di $g$ sui propri dati di addestramento è ottimistico. La regola che copia la classe del punto di addestramento più vicino non commette errori sui dati di addestramento, ma commette 14 errori su nuovi tumori (@sec:clf-knn). Per questo teniamo da parte un insieme di prova. Mescoliamo i 569 tumori con il metodo di Fisher e Yates utilizzando il generatore del Capitolo 7 e il seme 20261111. I primi 169 tumori formano l'insieme di prova, con 59 maligni, e gli altri 400 formano l'insieme di addestramento, con 153 maligni. Questa è la suddivisione del Capitolo 11. Ogni misurazione è standardizzata con la media e la deviazione standard dei 400 tumori di addestramento (@def:dmx-standardized). L'errore di prova di un classificatore è il numero di tumori di prova che assegna alla classe sbagliata, e il tasso di errore di prova è quel numero diviso per 169.

## Una regola con una misurazione

La regola più semplice confronta una misurazione con una soglia. Tra le 10 medie, la media dei punti concavi separa meglio i tumori di addestramento. La regola «maligno quando la media dei punti concavi supera 0.04846» commette 37 errori sui 400 tumori di addestramento. Nessuna altra soglia su nessuna delle 10 medie ne commette meno. La @fig:clf-opening disegna la soglia come una linea tratteggiata.

Sui 169 tumori di prova la regola commette 13 errori. Sono di due tipi. Una tabella che conta i punti di prova di ciascuna classe in base alla classe assegnata dalla regola è la **matrice di confusione** della regola. Per questa regola è:

| classe reale | chiamata maligna | chiamata benigna | totale |
| --- | --- | --- | --- |
| maligna | 56 | 3 | 59 |
| benigna | 10 | 100 | 110 |

I 10 tumori benigni chiamati maligni sono [[false-positive|falsi positivi]], e i 3 tumori maligni chiamati benigni sono falsi negativi. Un falso positivo porta a ulteriori test; un falso negativo lascia un cancro non trattato. Quindi i due tipi di errore hanno costi diversi, e la @sec:clf-bayes sposta la soglia per essi. La @sec:clf-roc segue i due tipi di errore al variare della soglia.

Il resto del capitolo utilizza tutte le 10 medie contemporaneamente. Gli errori che ottiene sullo stesso insieme di prova sono 9 per l'analisi discriminante lineare, 10 per l'analisi discriminante quadratica, 12 per il modello logistico e 10 per i 15 primi vicini. Con tutte le 30 misurazioni e una piccola penalizzazione, il modello logistico ne commette 2 (@sec:clf-irls).

::: check chk:clf-opening
1. Quale frazione di tumori di addestramento classifica correttamente la regola della linea tratteggiata? Quale frazione di tumori di prova?
2. L'insieme di prova ha 59 tumori maligni su 169. Quanti errori commette la regola «sempre benigno» su di esso?
3. Perché la soglia non va scelta in modo da commettere il minor numero di errori sull'insieme di prova?
:::
