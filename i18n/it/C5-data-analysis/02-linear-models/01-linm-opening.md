---
title: Percorrenza e peso
source: content/C5-data-analysis/02-linear-models/01-linm-opening.md
source_hash: "37036d8b"
translator: agent
reviewed_by: ""
---

J. R. Quinlan ha usato una tabella di 398 automobili degli anni modello dal 1970 al 1982 per confrontare metodi che prevedono la percorrenza [@quinlan1993]. Il Capitolo 1 l'ha caricata come Auto MPG. Sei automobili non hanno la potenza, quindi usiamo le 392 automobili complete in tutto il testo.

La risposta $y$ è la percorrenza in miglia per gallone, in breve mpg. Il carburante che un'automobile usa per una distanza fissa è proporzionale a $1/y$, e la @sec:linm-diagnostics chiede quale scala sia più adatta a un modello lineare.

## La retta

La @fig:linm-opening mostra la percorrenza in funzione del peso. Le automobili pesanti percorrono meno miglia per gallone, e la correlazione campionaria è $-0.832$. Scrivi $x_i$ per il peso dell'automobile $i$ in unità di 1000 libbre. La retta dei minimi quadrati di S22 è la retta $b_0 + b_1 x$ che rende minima la somma dei quadrati delle distanze verticali dai punti. Per le automobili è
$$ \hat y = 46.217 - 7.647\, x . $$ {#eq:linm-line}
Quindi ogni 1000 libbre in più costa in media 7.6 miglia per gallone, e un'automobile di 3000 libbre ottiene 23.27 dalla retta. La somma dei quadrati dei residui è $\mathrm{RSS} = 7321.2$. Rispetto alla somma totale dei quadrati $\sum_i (y_i - \bar y)^2 = 23819.0$, la retta spiega la frazione
$$ R^2 = 1 - \frac{\mathrm{RSS}}{\sum_i (y_i - \bar y)^2} = 0.693 $$
della variazione, cioè il quadrato della correlazione.

## Il modello lineare richiamato

P2 Capitolo 10 ha collocato questa retta in un quadro generale. Un [[linear-regression-model|modello di regressione lineare]] afferma che
$$ y = X \beta + \varepsilon , $$ {#eq:linm-model}
dove $y \in \mathbb{R}^n$ contiene le risposte, la [[design-matrix|matrice del disegno]] $X \in \mathbb{R}^{n \times p}$ contiene i regressori, $\beta \in \mathbb{R}^p$ è ignoto, e gli errori $\varepsilon$ hanno media 0 (@def:ols-design-matrix). Per la retta, $X = [\mathbf{1} \ x]$ e $p = 2$. Quando $X$ ha rango $p$, lo [[least-squares-estimator|stimatore dei minimi quadrati]] è
$$ \hat\beta = (X^{\mathsf T} X)^{-1} X^{\mathsf T} y , $$
l'unica soluzione delle [[normal-equations|equazioni normali]] $X^{\mathsf T} X \hat\beta = X^{\mathsf T} y$ (@thm:normal-equations, @thm:ols-estimator-formula).

I valori adattati sono $\hat y = X \hat\beta = H y$, con la [[hat-matrix|matrice cappello]] $H = X (X^{\mathsf T} X)^{-1} X^{\mathsf T}$. P2 ha dimostrato che $H$ è simmetrica e idempotente con traccia $p$, quindi è la [[orthogonal-projection|proiezione ortogonale]] sullo spazio delle colonne di $X$ (@prop:ols-hat-properties). Il [[residual|residuo]] $r = y - \hat y = (I - H) y$ appartiene al [[orthogonal-complement|complemento ortogonale]] dello spazio delle colonne, quindi $X^{\mathsf T} r = 0$. Quando $X$ ha una colonna di uni, i residui sommano a 0. L'@exr:linm-lean dimostra il fatto sul complemento in Lean.

Nell'@eq:linm-model niente richiede che le colonne di $X$ siano le misure grezze. Una colonna può essere qualsiasi funzione fissata dei dati, come una potenza, un logaritmo, un'indicatrice o un prodotto di due colonne. Il modello resta lineare in $\beta$, e la teoria di P2 si applica ancora.

## Due predittori

Anche la potenza predice la percorrenza. La sua retta è $\hat y = 39.936 - 0.1578\, \text{hp}$ con $R^2 = 0.606$, inferiore a quella del peso. Con entrambi i predittori, e il peso in 1000 libbre,
$$ \hat y = 45.640 - 5.794\, \text{weight} - 0.0473\, \text{hp} , \qquad \mathrm{RSS} = 6993.8 , \quad R^2 = 0.706 . $$ {#eq:linm-two}
Il coefficiente del peso passa da $-7.65$ a $-5.79$ quando entra la potenza, perché le automobili pesanti hanno motori grandi. Nell'@eq:linm-two confronta automobili con la stessa potenza.

## Cosa la retta non cattura

- L'adattamento deve essere calcolato bene, e le equazioni normali elevano al quadrato il numero di condizionamento (@sec:linm-computing).
- La nuvola di punti si incurva, e le curve sono modelli lineari in una base di funzioni (@sec:linm-basis).
- Le automobili provengono da tre regioni, le cui rette possono differire (@sec:linm-categorical).
- I residui hanno uno schema, e la loro dispersione cresce con la percorrenza (@sec:linm-diagnostics).
- Un valore anomalo può trascinare dove vuole un adattamento ai minimi quadrati (@sec:linm-robust).
- Un acquirente potrebbe interessarsi alle peggiori automobili di un dato peso, non di quella media (@sec:linm-quantile).

::: check chk:linm-opening 
1. Quale percorrenza dà l'@eq:linm-line per un'automobile di 4000 libbre?
2. Perché i residui di un modello con intercetta sommano a 0?
3. Perché il coefficiente del peso può cambiare quando entra la potenza nel modello?
:::
