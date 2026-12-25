---
title: Un esempio e i suoi limiti
source: content/A1-linear-algebra/14-data-pca/06-iris.md
source_hash: "12b88444"
translator: agent
reviewed_by: ""
---

Ronald Fisher pubblicò le misurazioni di Anderson in una tabella di un articolo del 1936 [@fisher1936], e la tabella è da allora un caso di prova per i metodi statistici. Elenca 50 fiori per ciascuna delle specie *Iris setosa*, *Iris versicolor* e *Iris virginica*, con quattro lunghezze in cm. Il file `examples/A1/pca/testdata/iris.csv` contiene le 150 righe. Le copie dei dati su internet differiscono dalla tabella di Fisher in qualche elemento; il nostro file segue la tabella [@bezdek1999].

| caratteristica | media | deviazione standard |
| --- | --- | --- |
| lunghezza del sepalo | 5.843 | 0.828 |
| larghezza del sepalo | 3.057 | 0.436 |
| lunghezza del petalo | 3.758 | 1.765 |
| larghezza del petalo | 1.199 | 0.762 |

## Le quattro componenti

Questo programma Go, la funzione di esempio del file di test, legge il file e stampa le direzioni principali con le loro varianze e quote:

```go file=examples/A1/pca/pca_test.go region=iris
f, err := os.Open("testdata/iris.csv")
if err != nil {
    panic(err)
}
defer f.Close()
_, x, _, err := ReadCSV(f)
if err != nil {
    panic(err)
}
r := PCA(x)
total := 0.0
for _, v := range r.Variances {
    total += v
}
for k, v := range r.Variances {
    fmt.Printf("w%d = (%6.3f %6.3f %6.3f %6.3f)  variance %.4f  share %4.1f%%\n", k+1,
        r.Directions[0][k], r.Directions[1][k], r.Directions[2][k], r.Directions[3][k],
        v, 100*v/total)
}
```

Eseguilo nella cartella `examples/A1/pca` con `go test -run Example -v`. Stampa:

```text
w1 = ( 0.361 -0.085  0.857  0.358)  variance 4.2282  share 92.5%
w2 = ( 0.657  0.730 -0.173 -0.075)  variance 0.2427  share  5.3%
w3 = (-0.582  0.598  0.076  0.546)  variance 0.0782  share  1.7%
w4 = ( 0.315 -0.320 -0.480  0.754)  variance 0.0238  share  0.5%
```

Le varianze hanno somma $4.573$, la traccia della matrice $S$ dell'@eq:pca-iris-covariance. La prima direzione spiega il 92.5% della varianza totale, e le prime due spiegano il 97.8%. Con la regola del livello fissato, una direzione basta per il 90% e due bastano per il 95%. Il pannello sinistro della @fig:scree-plot disegna le quote. Un disegno di questo tipo si chiama [scree plot]{.idx}, da *scree*, il ghiaione ai piedi di una parete di roccia: la prima quota è la parete, e quelle piccole dopo sono i sassi.

::: figure fig:scree-plot {fig=a1-scree-plot width=0.95}
Le quote della varianza totale delle quattro direzioni principali dei dati iris, come barre, con il totale cumulato come linea. (a) I dati grezzi in cm: 92.5%, 5.3%, 1.7%, 0.5%. (b) I dati standardizzati: 73.0%, 22.9%, 3.7%, 0.5%.
:::

La prima direzione $\mathbf{w}_1 = (0.361, -0.085, 0.857, 0.358)$ ha pesi positivi sulle tre caratteristiche diverse dalla larghezza del sepalo, e il peso maggiore sulla lunghezza del petalo. Il suo punteggio è una specie di grandezza del fiore, guidata dal petalo. La seconda direzione assegna il peso maggiore alle due misure del sepalo. La @fig:iris-pca rappresenta i primi due punteggi di ogni fiore, $z_{i2}$ in funzione di $z_{i1}$. È il piano migliore del @thm:best-subspace, visto di fronte, e conserva il 97.8% della varianza.

::: figure fig:iris-pca {fig=a1-iris-pca width=0.85}
I 150 fiori nel piano delle prime due direzioni principali: il primo punteggio in orizzontale, il secondo in verticale. Le forme indicano le specie: *setosa* (cerchi pieni), *versicolor* (cerchi vuoti) e *virginica* (croci). La PCA non ha usato le specie; il primo punteggio da solo separa *setosa*.
:::

La PCA non ha mai visto le specie, ma il grafico le separa in parte. I primi punteggi di *setosa* sono compresi tra $-3.22$ e $-2.20$, e quelli delle altre due specie sono sopra $-0.91$. *Versicolor* ha i primi punteggi da $-0.91$ a $1.56$ e *virginica* da $0.52$ a $3.80$, quindi queste due si sovrappongono. La PCA trova le direzioni di varianza massima, che non sono per forza le direzioni che separano meglio i gruppi. Nello stesso articolo Fisher usò le etichette delle specie e trovò la combinazione delle quattro caratteristiche che separa meglio due specie, il primo discriminante lineare.

## Scala

Tutte e quattro le caratteristiche iris sono lunghezze in cm, quindi i dati grezzi sono una scelta ragionevole. Ma la lunghezza del petalo domina la prima direzione in parte perché la sua varianza, $3.116$, è la più grande. Supponiamo di scrivere la larghezza del sepalo in mm. La sua varianza passa da $0.190$ a $19.0$, e la prima direzione diventa $(-0.037, 0.976, -0.202, -0.076)$, quasi solo la larghezza del sepalo, con l'84.6% della varianza. I fiori non sono cambiati; è cambiata solo un'unità di misura.

I dati standardizzati eliminano le unità. La loro matrice di covarianza è la matrice delle correlazioni,
$$ R = \begin{bmatrix} 1 & -0.118 & 0.872 & 0.818 \\ -0.118 & 1 & -0.428 & -0.366 \\ 0.872 & -0.428 & 1 & 0.963 \\ 0.818 & -0.366 & 0.963 & 1 \end{bmatrix} , $$
con autovalori $2.918$, $0.914$, $0.147$ e $0.021$. La loro somma è $4 = \operatorname{tr} R$. La prima direzione è $(0.521, -0.269, 0.580, 0.565)$, con pesi quasi uguali sulle tre caratteristiche diverse dalla larghezza del sepalo, e spiega il 73.0%. La seconda è $(0.377, 0.923, 0.024, 0.067)$, quasi solo la larghezza del sepalo, e spiega il 22.9%. Il pannello destro della @fig:scree-plot mostra le quote. La PCA sui dati grezzi e su quelli standardizzati risponde a domande diverse, e nessuna delle due è in generale quella corretta. L'@exr:pca-standardized confronta le due per due caratteristiche.

## Che cosa la PCA non può vedere

La PCA descrive una nuvola di punti tramite la media e la matrice di covarianza, cioè tramite un ellissoide. Se un ellissoide descrive male la nuvola, il risultato inganna. La @fig:pca-fails ne mostra tre tipi.

::: figure fig:pca-fails {fig=a1-pca-fails width=0.98}
Tre nuvole in cui la PCA inganna; le frecce sono $2\sqrt{\lambda_1}\,\mathbf{w}_1$ e $2\sqrt{\lambda_2}\,\mathbf{w}_2$ a partire dalla media. (a) Dodici punti su una circonferenza: $S = \tfrac{6}{11}I$, e ogni direzione ha la stessa varianza. (b) Diciannove punti su tre quarti di circonferenza: la retta migliore non segue la curva, che un solo numero (la posizione lungo la curva) descrive. (c) I cinque punti e un punto lontano in $(10, 0)$: la prima direzione ruota da $45°$ a $-31.5°$.
:::

- *Nessuna direzione preferita.* Per punti distribuiti uniformemente su una circonferenza, $S$ è un multiplo di $I$. Ogni versore è un autovettore, quindi le direzioni principali non sono definite, e un programma restituisce una coppia qualsiasi di vettori perpendicolari, decisa dagli errori di arrotondamento. Una piccola variazione nei dati può ruotarle di un angolo qualsiasi.
- *Struttura curva.* I punti del pannello (b) stanno vicino a una curva, quindi basta un numero per descrivere ciascuno. Ma nessuna retta segue la curva: la prima direzione conserva solo il 64% della varianza, e serve anche la seconda. La PCA trova solo strutture piatte.
- *Valori anomali.* La varianza è una somma di quadrati, quindi un punto lontano ha un peso grande. Nel pannello (c) il sesto punto ruota la prima direzione dei cinque punti di $76.5°$. Un punto lontano dagli altri va controllato prima della PCA: potrebbe essere un errore nei dati.

::: check chk:pca-iris
1. Quale quota della varianza dei dati iris spiegano insieme le ultime due direzioni?
2. Perché gli autovalori dei dati iris standardizzati hanno somma 4?
3. Nel pannello (a) della @fig:pca-fails, i dodici punti sono $(\cos 30k°, \sin 30k°)$ per $k = 0, \dots, 11$. Verifica che $S = \tfrac{6}{11}I$.
:::
