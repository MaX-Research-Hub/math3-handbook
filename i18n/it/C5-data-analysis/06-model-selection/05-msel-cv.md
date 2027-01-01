---
title: Validazione incrociata
source: content/C5-data-analysis/06-model-selection/05-msel-cv.md
source_hash: "b9dd93a5"
translator: agent
reviewed_by: ""
---

La validazione incrociata tiene da parte una porzione dei dati di addestramento, adatta il modello al resto e misura l'adattamento sulla parte tenuta da parte. P2 lo ha fatto una riga alla volta (@def:ols-loocv). Questa sezione tiene da parte porzioni più grandi ed estende la scorciatoia del @thm:ols-loocv-shortcut agli adattamenti penalizzati.

## Validazione incrociata a k blocchi

::: definition def:msel-kfold (Validazione incrociata a k blocchi)
Dividi le righe $1, \dots, n$ in $k$ blocchi di dimensioni quasi uguali, e sia $\kappa(i)$ il blocco della riga $i$. Sia $\hat f^{-j}$ l'adattamento alle righe esterne al blocco $j$. L'errore di **validazione incrociata a k blocchi** è
$$ \operatorname{CV} = \frac{1}{n} \sum_{i=1}^n L\big(y_i, \hat f^{-\kappa(i)}(x_i)\big) . $$ {#eq:msel-kfold}
:::

::: lean def:msel-kfold
:::

Con $k = n$ ogni blocco è una riga, e CV è l'errore leave-one-out di P2. Ogni adattamento usa $n(k-1)/k$ righe, quindi CV stima l'errore di prova di un adattamento su un numero di righe inferiore a quello disponibile. Con $k = 5$ o $k = 10$ questa distorsione è piccola, e $k$ adattamenti costano meno di $n$.

::: algorithm alg:msel-kfold (Validazione incrociata a k blocchi)
Input: i dati, il numero di blocchi $k$, un seme e una regola di adattamento.
1. estrai un numero uniforme per ogni riga dal generatore con il seme
2. assegna alla riga di rango $r$, contata da 0, il blocco $(r \bmod k) + 1$
3. per $j = 1, \dots, k$:
4. | adatta la regola alle righe esterne al blocco $j$
5. | aggiungi la perdita dell'adattamento a ogni riga del blocco $j$ a un totale, e conserva la perdita media $e_j$ del blocco
6. restituisci il totale diviso per $n$, e $e_1, \dots, e_k$
:::

La funzione `KFold` di `examples/C5/selection/selection.go` realizza le righe da 3 a 6. La sua regola di adattamento riceve le righe di addestramento e restituisce la perdita su una riga tenuta da parte:

```go file=examples/C5/selection/selection.go region=kfold
n := len(fold)
total, errs := 0.0, make([]float64, k)
for j := range k {
    var train, held []int
    for i, f := range fold {
        if f == j {
            held = append(held, i)
        } else {
            train = append(train, i)
        }
    }
    loss := fit(train) // fit on the other folds
    for _, i := range held {
        l := loss(i)
        total += l
        errs[j] += l / float64(len(held))
    }
}
```

Per le 50 automobili di addestramento della @sec:msel-opening usiamo $k = 10$ e il seme 6, quindi ogni blocco contiene cinque automobili (@fig:msel-folds). Il primo blocco contiene le automobili di addestramento 2, 6, 17, 30 e 48, contate nell'ordine del file.

::: figure fig:msel-folds {fig=c5-msel-folds width=0.85}
I dieci blocchi della validazione incrociata a 10 blocchi delle 50 automobili di addestramento. Ogni riga è un turno e ogni colonna un'automobile, nell'ordine del file. I cinque quadrati scuri di una riga sono le automobili tenute da parte in quel turno, e ogni automobile è tenuta da parte esattamente una volta.
:::

L'errore di validazione incrociata dei polinomi è 28.0 al grado 1 ed è minimo al grado 2, 26.6. Poi cresce, in modo irregolare, fino a $5.5 \cdot 10^{7}$ al grado 12. Quindi la validazione incrociata sceglie il grado 2, come ha fatto l'insieme di prova, senza usare un'automobile di prova. Il suo valore 26.6 però non è vicino all'errore di prova 19.1. Le 50 automobili di addestramento sono più distribuite attorno alla curva rispetto alle automobili di prova: persino l'errore di addestramento al grado 2 è 22.8. Cinque automobili per blocco danno una stima rumorosa, e l'@exr:msel-cars-folds ripete la scelta con altri semi.

## La scorciatoia per i minimi quadrati penalizzati

La validazione incrociata leave-one-out richiede $n$ adattamenti. Per i minimi quadrati ne basta uno, per il @thm:ols-loocv-shortcut. Lo stesso vale per i minimi quadrati con una penalizzazione quadratica, che comprende la regressione ridge e le spline di lisciamento.

Sia $X$ una matrice $n \times p$ con righe $x_i^{\mathsf T}$, sia $\Omega$ una matrice simmetrica semidefinita positiva $p \times p$ e sia $\lambda \ge 0$. L'adattamento minimizza
$$ Q(b) = \sum_{i=1}^n (y_i - x_i^{\mathsf T} b)^2 + \lambda\, b^{\mathsf T} \Omega b . $$ {#eq:msel-penalized}
Se $A = X^{\mathsf T} X + \lambda\Omega$ è invertibile, il punto di minimo è $\hat b = A^{-1} X^{\mathsf T} y$, e $\hat y = S y$ con $S = X A^{-1} X^{\mathsf T}$. La regressione ridge ha $\Omega = I$, oppure $I$ con uno 0 per l'intercetta.

::: theorem thm:msel-smoother-loocv (La scorciatoia leave-one-out per una penalizzazione quadratica)
Sia $A$ invertibile e, per ogni $i$, sia $A_{-i} = A - x_i x_i^{\mathsf T}$ invertibile. Sia $\hat b_{-i}$ il punto di minimo dell'@eq:msel-penalized senza il termine della riga $i$, e sia $\hat y_{-i} = x_i^{\mathsf T} \hat b_{-i}$. Allora $S_{ii} < 1$ e
$$ y_i - \hat y_{-i} = \frac{y_i - \hat y_i}{1 - S_{ii}} . $$ {#eq:msel-loocv-shortcut}
:::

::: proof
Le matrici $A$ e $A_{-i}$ sono semidefinite positive e invertibili, quindi sono definite positive. Per il lemma del determinante di una matrice, $\det A_{-i} = \det A \,(1 - x_i^{\mathsf T} A^{-1} x_i)$. Entrambi i determinanti sono positivi, quindi $S_{ii} = x_i^{\mathsf T} A^{-1} x_i < 1$.

Sia $Q_{-i}$ l'@eq:msel-penalized senza il termine della riga $i$. La sua hessiana è $2A_{-i}$, quindi $\hat b_{-i}$ è il suo unico punto di minimo. Sia $z$ il vettore $y$ con $y_i$ sostituito da $\hat y_{-i}$, e sia $Q_z$ l'@eq:msel-penalized con $z$ al posto di $y$. Per ogni $b$,
$$ Q_z(b) = Q_{-i}(b) + (\hat y_{-i} - x_i^{\mathsf T} b)^2 \ge Q_{-i}(b) \ge Q_{-i}(\hat b_{-i}) = Q_z(\hat b_{-i}) . $$
Quindi $\hat b_{-i}$ minimizza $Q_z$, e $\hat b_{-i} = A^{-1} X^{\mathsf T} z$. La riga $i$ di $Sz$ è allora
$$ \hat y_{-i} = \sum_{j \ne i} S_{ij} y_j + S_{ii} \hat y_{-i} = \hat y_i - S_{ii} y_i + S_{ii} \hat y_{-i} . $$
Quindi $\hat y_i - \hat y_{-i} = S_{ii}(y_i - \hat y_{-i})$. Sottrai entrambi i membri da $y_i - \hat y_{-i}$: $y_i - \hat y_i = (1 - S_{ii})(y_i - \hat y_{-i})$. Dividi per $1 - S_{ii} > 0$.
:::

::: lean thm:msel-smoother-loocv
:::

::: algorithm alg:msel-loocv-smoother (Errore leave-one-out di un adattamento penalizzato)
Input: $X$, $y$, $\Omega$ e $\lambda$ con $A = X^{\mathsf T} X + \lambda\Omega$ invertibile.
1. fattorizza $A$, e risolvi $A\hat b = X^{\mathsf T} y$
2. per $i = 1, \dots, n$:
3. | $\hat y_i \leftarrow x_i^{\mathsf T} \hat b$, risolvi $Aw = x_i$, e $S_{ii} \leftarrow x_i^{\mathsf T} w$
4. | $r_i \leftarrow (y_i - \hat y_i)/(1 - S_{ii})$
5. restituisci $\frac{1}{n} \sum_i r_i^2$
:::

Le funzioni `FitPenalized` e `LOOShortcut` realizzano le righe da 1 a 3 e le righe 4 e 5. Il test `TestLOOShortcut` adatta una regressione ridge di grado 10 a tutte le 392 automobili, con $\lambda = 1$ e l'intercetta non penalizzata. I 392 residui della scorciatoia coincidono con 392 riadattamenti espliciti entro $10^{-9}$.

::: pitfall pit:msel-knn-shortcut (La scorciatoia non funziona per i primi vicini)
L'adattamento dei k primi vicini nei punti del disegno è un lisciatore lineare. Con punti del disegno distinti, la riga $i$ è il proprio primo vicino, quindi $S_{ii} = 1/k$. Ma l'adattamento non minimizza un criterio come l'@eq:msel-penalized, e gli insiemi di vicini cambiano quando si omette la riga $i$. Il secondo membro dell'@eq:msel-loocv-shortcut è allora il residuo rispetto alla media delle $k - 1$ altre righe più prossime, non delle $k$ più prossime (@exr:msel-knn-shortcut).
:::

## Validazione incrociata generalizzata

La scorciatoia richiede ogni $S_{ii}$. La validazione incrociata generalizzata richiede solo la loro somma.

::: definition def:msel-gcv (Validazione incrociata generalizzata)
Per un lisciatore lineare $\hat y = Sy$ con $\operatorname{tr} S < n$, l'errore di **validazione incrociata generalizzata** è
$$ \operatorname{GCV} = \frac{1}{n} \sum_{i=1}^n \Big(\frac{y_i - \hat y_i}{1 - \operatorname{tr}(S)/n}\Big)^2 . $$
:::

::: lean def:msel-gcv
:::

Sostituisce ogni $S_{ii}$ nell'@eq:msel-loocv-shortcut con la loro media. Golub, Heath e Wahba hanno dimostrato che GCV è l'errore leave-one-out dopo una rotazione dei dati che rende uguali tutti gli elementi diagonali di $S$ [@golub1979] (@exr:msel-gcv-rotation). Per la regressione ridge la traccia è $1 + \operatorname{df}(\lambda)$, che la SVD fornisce per ogni $\lambda$ in una volta sola. Per $\operatorname{tr}(S)/n$ piccolo è vicino a Cp (@exr:msel-gcv-ls).

::: algorithm alg:msel-gcv (Validazione incrociata generalizzata)
Input: $y$, i valori adattati $\hat y = Sy$ e $\operatorname{tr} S$.
1. $\operatorname{RSS} \leftarrow \sum_i (y_i - \hat y_i)^2$
2. restituisci $(\operatorname{RSS}/n) / (1 - \operatorname{tr}(S)/n)^2$
:::

Sulle 50 automobili di addestramento, l'errore leave-one-out è minimo al grado 2, 26.4, e GCV è minimo al grado 2, 25.8. Tutte e tre le stime scelgono il grado 2.

## La regola di un errore standard

Un errore di validazione incrociata è una media di $k$ errori di blocco $e_j$, e la loro dispersione fornisce un errore standard
$$ \operatorname{se} = \frac{s_e}{\sqrt k} , $$
dove $s_e$ è la deviazione standard campionaria di $e_1, \dots, e_k$. Questo trascura il fatto che i blocchi condividono righe di addestramento, quindi è una guida approssimativa. La regola di un errore standard prende l'errore di validazione incrociata minimo e il suo errore standard, e sceglie il modello più semplice il cui errore è al massimo pari alla loro somma.

Scegliamo così il peso del lasso per i vini (@fig:msel-cv-curve). La griglia contiene i 100 pesi del Capitolo 4, da $\lambda_{\max} = 0.39$ fino a $\lambda_{\max}/1000$. I blocchi derivano dal seme 6. Ogni blocco standardizza le misurazioni con le medie e le scale delle proprie righe di addestramento, così che le righe tenute da parte non partecipino all'adattamento.

::: figure fig:msel-cv-curve {fig=c5-msel-cv-curve width=0.85}
L'errore di validazione incrociata a 10 blocchi del lasso per i 1199 vini di addestramento in funzione del peso, su una scala logaritmica che decresce verso destra, con barre di un errore standard ogni quattro pesi. La linea tratteggiata orizzontale è l'errore minimo più il suo errore standard. Le linee tratteggiate verticali contrassegnano l'errore minimo, a $\lambda = 0.0042$, e la scelta della regola di un errore standard, a $\lambda = 0.045$, dove la curva incontra per la prima volta la linea orizzontale.
:::

L'errore è 0.66 a $\lambda_{\max}$, dove tutti i coefficienti sono 0. È minimo a $\lambda = 0.00422$: 0.422, con errore standard 0.013 e dieci coefficienti non nulli. La regola di un errore standard si sposta a $\lambda = 0.0453$, con sette coefficienti non nulli: acidità fissa, acidità volatile, cloruri, anidride solforosa totale, pH, solfati e alcol. Sui 400 vini di prova le due scelte hanno errori di prova 0.435 e 0.434. Il modello più semplice predice altrettanto bene, e ora l'insieme di prova non ha partecipato alla scelta.

::: check chk:msel-cv
1. Con $n = 1000$ righe, quante righe usa ogni adattamento della validazione incrociata a 10 blocchi?
2. Per i minimi quadrati con $p$ colonne, qual è la media degli $S_{ii}$?
3. Perché ogni blocco deve standardizzare le misurazioni con le proprie righe di addestramento?
:::
