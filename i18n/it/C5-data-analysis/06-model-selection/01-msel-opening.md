---
title: L'adattamento migliore non è il modello migliore
source: content/C5-data-analysis/06-model-selection/01-msel-opening.md
source_hash: "b98ddb5a"
translator: agent
reviewed_by: ""
---

Un modello serve per dati nuovi. Questa sezione definisce l'errore sui dati di addestramento e l'errore su dati nuovi, e mostra quanto possono essere distanti.

## Auto di addestramento e auto di prova

Prendiamo le 392 auto complete del Capitolo 2 ed estraiamo un numero uniforme per ogni auto, nell'ordine del file, dal generatore SplitMix64 con seme 7. Le 50 auto con i numeri più piccoli sono le auto di addestramento, e le altre 342 sono le auto di prova. Come nella @sec:linm-basis, la potenza viene riportata su $[-1, 1]$ con $t = (2\,\text{hp} - 276)/184$, e l'adattamento di grado $d$ è ai minimi quadrati sulle colonne $1, t, \dots, t^d$.

Le auto di addestramento hanno una potenza compresa tra 46 e 200 cavalli. Dieci auto di prova hanno più di 200 cavalli, quindi l'insieme di prova chiede previsioni anche fuori dall'intervallo dei dati di addestramento.

::: definition def:msel-training-error (Errore di addestramento)
Siano $(x_1, y_1), \dots, (x_n, y_n)$ i dati di addestramento e sia $\hat f$ la funzione adattata a essi. Con la perdita quadratica, l'**errore di addestramento** di $\hat f$ è
$$ \overline{\operatorname{err}} = \frac{1}{n} \sum_{i=1}^n \big(y_i - \hat f(x_i)\big)^2 . $$
:::

::: lean def:msel-training-error
:::

::: definition def:msel-test-error (Errore di prova)
Siano le coppie $(x_i, y_i)$ estrazioni indipendenti di una coppia aleatoria $(X, Y)$, e sia $(X^0, Y^0)$ un'estrazione nuova, indipendente da esse. L'**errore di prova** della funzione adattata è
$$ \operatorname{Err}_{\mathcal T} = E\big[(Y^0 - \hat f(X^0))^2 \mid \mathcal T\big] , $$ {#eq:msel-test-error}
dove $\mathcal T$ sono i dati di addestramento. La sua media sugli insiemi di addestramento è l'errore di prova atteso $\operatorname{Err} = E\,\operatorname{Err}_{\mathcal T}$. L'errore di prova è chiamato anche errore di generalizzazione.
:::

::: lean def:msel-test-error
:::

Un insieme di prova di $m$ coppie nuove stima $\operatorname{Err}_{\mathcal T}$ con l'errore quadratico medio $\frac{1}{m}\sum_k (y^0_k - \hat f(x^0_k))^2$. Per un classificatore la perdita è $0$ se l'etichetta è giusta e $1$ se è sbagliata. Allora l'errore di prova è il tasso di classificazione errata su dati nuovi, e il numero di errori su un insieme di prova di $m$ coppie stima $m$ volte tale tasso. Il Capitolo 5 chiama quel numero gli errori di prova (@sec:clf-opening).

## Errore di addestramento e errore di prova in funzione del grado

La @fig:msel-fits mostra tre adattamenti, e la @fig:msel-opening dà entrambi gli errori per i gradi da 1 a 12.

::: figure fig:msel-fits {fig=c5-msel-fits width=0.85}
Gli adattamenti polinomiali di grado 1, 3 e 12 della percorrenza in funzione della potenza, adattati alle 50 auto di addestramento (in scuro). Le 342 auto di prova sono in grigio. La curva di grado 12 si piega verso le singole auto di addestramento e, tra 180 e 200 cavalli, esce dall'inquadratura, con 433 miglia per gallone a 195 cavalli. Oltre i 200 cavalli scende sotto l'inquadratura.
:::

L'errore di addestramento cala a ogni passo, da 25.4 al grado 1 a 17.2 al grado 12. Deve calare: le colonne del grado $d$ sono tra le colonne del grado $d + 1$, quindi l'adattamento di grado maggiore può fare tutto quello che fa quello di grado minore. L'errore di prova cala da 24.5 al grado 1 a 19.1 al grado 2. Poi cresce a ogni passo: 19.5 al grado 3, 5268 al grado 8 e $6.6 \cdot 10^{8}$ al grado 12.

Gli errori grandi nascono agli estremi. A 200 cavalli, il valore massimo nei dati di addestramento, gli adattamenti di grado 1, 3 e 12 danno 6.8, 11.3 e 10.0 miglia per gallone. Oltre, la curva di grado 12 scende fino a $-357781$ a 230 cavalli, e le dieci auto oltre i 200 cavalli portano la maggior parte del suo errore di prova. Tra le auto di addestramento la curva oscilla comunque: arriva a 433 a 195 cavalli, dove non c'è nessuna auto di addestramento.

Un adattamento che segue il rumore dei propri dati di addestramento, al punto che un adattamento più semplice della stessa famiglia predice meglio dati nuovi, è in **sovradattamento**. Il grado è una misura della complessità. Crescendo, l'adattamento può seguire più della verità, e anche più del rumore. L'errore di addestramento premia entrambe le cose, mentre l'errore di prova premia solo la prima.

## Cosa fa il resto del capitolo

L'insieme di prova ha scelto il grado 2. Ma un insieme di prova che ha scelto un modello non può più misurarlo onestamente, come la @sec:rgl-choose ha già notato per i vini. E spesso non c'è un insieme di prova da mettere da parte: i dati sono pochi e ogni riga serve per l'adattamento. Quindi il resto del capitolo stima l'errore di prova a partire dai dati di addestramento.

::: check chk:msel-opening
1. Un modello prevede ogni auto con la percorrenza media delle auto di addestramento. Il suo errore di addestramento è maggiore o minore di quello della retta?
2. Perché l'errore di addestramento del grado 12 non può superare quello del grado 11?
3. Le dieci auto di prova oltre i 200 cavalli vengono tolte dall'insieme di prova. Ti aspetteresti che a quel punto vincesse il grado 12?
:::
