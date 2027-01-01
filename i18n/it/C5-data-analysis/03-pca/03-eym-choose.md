---
title: Quante componenti
source: content/C5-data-analysis/03-pca/03-eym-choose.md
source_hash: "4faa894d"
translator: agent
reviewed_by: ""
---

Le componenti principali sostituiscono $p$ variabili con $k$ punteggi. La scelta di $k$ è un compromesso: un $k$ piccolo dà un'immagine semplice, mentre un $k$ grande conserva più dati. Nessun teorema fissa $k$, ma quattro regole sono in uso comune. Ognuna esamina gli autovalori $\lambda_1 \ge \dots \ge \lambda_p$ di $S$ a suo modo.

## La quota di varianza e lo scree plot

La prima regola tiene il più piccolo $k$ le cui componenti contengono una data quota della varianza totale, spesso 80, 90 o 95 per cento. Per la @def:explained-variance questa quota è $(\lambda_1 + \dots + \lambda_k) / \operatorname{tr} S$. I dati delle cifre richiedono 13 componenti per l'80 per cento, 21 per il 90 per cento e 29 per il 95 per cento. A $k = 13$ la quota è 80.29 per cento. Il test `TestDigitCounts` verifica i tre conteggi con la funzione `CountFor`.

::: definition def:eym-scree (Scree plot)
Il **scree plot** di una matrice di dati è il grafico delle varianze $\lambda_j$ delle sue componenti principali in funzione di $j = 1, 2, \dots$.
:::

::: lean def:eym-scree
:::

R. Cattell diede al grafico il nome di *scree*, in inglese il ghiaione ai piedi di una parete rocciosa [@cattell1966]. Gli autovalori grandi formano la parete, e quelli piccoli stanno sul pendio quasi piatto del ghiaione. La sua regola conserva le componenti prima che il pendio cominci, al gomito del grafico. Il gomito è facile da vedere in un esempio pulito e difficile da vedere nei dati reali. I dati delle cifre nella @fig:eym-scree calano rapidamente nelle prime sei componenti e poi lentamente, senza un gomito netto.

::: figure fig:eym-scree {fig=c5-eym-scree width=0.9}
Lo scree plot delle cifre: le varianze $\lambda_1, \dots, \lambda_{30}$ delle componenti (punti in colore), con la retta di Kaiser alla loro media 18.78 (retta in grigio) e la curva dell'analisi parallela (tratteggi grigi). La curva dà gli autovalori medi della covarianza campionaria di 50 matrici simulate di dimensione $1797 \times 64$, con colonne normali indipendenti con le stesse varianze dei pixel (seme 20260301). La regola di Kaiser mantiene 14 componenti e l'analisi parallela ne mantiene 9, con $\lambda_9 = 40.31$ sopra la curva (38.31) e $\lambda_{10} = 37.01$ sotto di essa (37.35).
:::

## La regola di Kaiser

H. Kaiser propose di conservare le componenti la cui varianza è superiore alla varianza media $\operatorname{tr} S / p$ [@kaiser1960]. Una componente così contiene più varianza di una variabile media. Enunciò la regola per dati standardizzati, dove $S$ è la matrice di correlazione e la media è 1. Quindi per dati standardizzati la regola conserva le componenti con $\lambda_j > 1$. Per le cifre la media è 18.78, e 14 autovalori si trovano sopra di essa.

La regola è semplice e spesso conserva troppe componenti quando $p$ è grande. Anche dati senza alcuna struttura hanno autovalori campionari sopra la media. La regola successiva misura quanto sono sopra.

## Analisi parallela

Siano le colonne di $X$ variabili normali indipendenti. La covarianza vera è diagonale, e ogni direzione porta solo la varianza delle variabili. La covarianza campionaria ha comunque autovalori disuguali, perché il campionamento li allarga. L'autovalore massimo di un tale campione si trova ben sopra la varianza massima di una colonna, tanto più quando $p / n$ è grande.

J. Horn propose di confrontare i dati con questa dispersione [@horn1965]. L'**analisi parallela** simula molte matrici di dati della stessa dimensione di $X$ con colonne normali indipendenti, e calcola la media $\mu_j$ del $j$-esimo autovalore della loro covarianza campionaria. Conserva le componenti che vengono prima del primo $j$ con $\lambda_j \le \mu_j$. Horn lavorò con la matrice di correlazione. Noi usiamo la matrice di covarianza e diamo a ogni colonna simulata la varianza della colonna corrispondente di $X$.

::: algorithm alg:eym-parallel (Analisi parallela)
1. $s_l \leftarrow$ la deviazione standard della colonna $l$ di $X$, per $l = 1, \dots, p$
2. $\mu_j \leftarrow 0$ per $j = 1, \dots, \min(n, p)$
3. ripeti $R$ volte:
4. | $Y \leftarrow$ la matrice $n \times p$ con $y_{il} = s_l g_{il}$, ogni $g_{il}$ normale standard
5. | $t_1 \ge t_2 \ge \dots \leftarrow$ i valori singolari della matrice centrata $Y_c$
6. | $\mu_j \leftarrow \mu_j + t_j^2 / \bigl( (n - 1) R \bigr)$ per ogni $j$
7. $k \leftarrow$ il più grande $j$ con $\lambda_i > \mu_i$ per ogni $i \le j$, oppure 0 se $\lambda_1 \le \mu_1$
8. restituisci $\mu$ e $k$
:::

La funzione `Parallel` del pacchetto `pca` esegue le righe da 1 a 6 con un seme fissato, e `Retained` esegue la riga 7. Ogni ripetizione costa una SVD sottile, $O(np \min(n, p))$ operazioni. La riga 5 usa la SVD per i motivi della @sec:eym-svd.

```go file=examples/C5/pca/pca.go region=eym-parallel
for r := 0; r < reps; r++ {
    Y := mat.New(n, p)
    for i := 0; i < n; i++ {
        for j := 0; j < p; j++ {
            Y.Set(i, j, sd[j]*rng.NormFloat64())
        }
    }
    Yc, _ := Centre(Y)
    s, err := svd.Values(Yc)
    if err != nil {
        return nil, err
    }
    for j := range mean {
        mean[j] += s[j] * s[j] / float64(n-1) / float64(reps)
    }
}
```

Per le cifre, l'analisi parallela conserva 9 componenti. Nella @fig:eym-scree il nono autovalore 40.31 si trova sopra il valore della curva 38.31, e il decimo autovalore 37.01 si trova sotto 37.35. Il test `TestParallelDigits` trova lo stesso conteggio con un altro seme. La curva simulata comincia vicino a 47 e cala lentamente, ben sopra la varianza media 18.78 di un pixel. Quindi la retta di Kaiser si trova sotto la maggior parte del rumore, e la sua regola conserva componenti che dati casuali produrrebbero comunque.

## Due insiemi di dati

I pinguini del Capitolo 1 di questo volume hanno quattro misure corporee in unità diverse, quindi le standardizziamo prima [@gorman2014]. Per i 342 uccelli con tutte e quattro le misure, la matrice di correlazione ha autovalori 2.754, 0.773, 0.365 e 0.108. La loro somma è 4, il numero delle variabili. Le quote sono 68.84, 19.31, 9.13 e 2.71 per cento. Quindi due componenti contengono l'88.16 per cento della varianza e tre contengono il 97.29 per cento.

La regola di Kaiser tiene una sola componente per i pinguini, poiché solo $2.754$ supera 1. L'analisi parallela ne tiene anch'essa una, e `TestPenguinShares` controlla le quote e questo conteggio. Un grafico nel piano ha comunque bisogno di due componenti, e la seconda separa una specie, come mostra la @sec:eym-beyond. Per le cifre le regole danno 9, 13, 14 e 21 componenti. È lo scopo a decidere tra queste: due per un grafico, una quota della varianza per la compressione e l'analisi parallela per separare la struttura dal rumore.

## Un problema non convesso benigno

Il massimo nell'@eq:eym-trace-max è preso sulle matrici $W$ a colonne ortonormali. Questo insieme non è convesso, e non lo è nemmeno il problema, quindi i metodi dell'ottimizzazione convessa non si applicano. Eppure il problema è facile. Sia $\lambda_k > \lambda_{k+1}$. I punti critici di $\operatorname{tr}(W^{\mathsf T} S W)$ su questo insieme sono le $W$ le cui colonne generano lo stesso sottospazio di alcuni $k$ autovettori ortonormali di $S$. Solo lo spazio generato da $V_k$ dà un massimo locale. In ogni altro punto critico la funzione cresce comunque in qualche direzione. Quindi un metodo che sale lungo la funzione e non si ferma in questi punti trova il sottospazio principale. Il Capitolo 12 di C4 Ottimizzazione studia problemi non convessi benigni come questo.

::: check chk:eym-choose
1. Perché gli autovalori di una matrice di correlazione di $p$ variabili sommano sempre a $p$?
2. I fiori di iris hanno autovalori della covarianza 4.2282, 0.2427, 0.0782 e 0.0238. Quante componenti conserva la regola di Kaiser?
3. Nell'analisi parallela, perché la media dell'autovalore simulato più grande è maggiore della varianza massima di una colonna?
:::
