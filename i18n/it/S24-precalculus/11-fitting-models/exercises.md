---
title: Esercizi
source: content/S24-precalculus/11-fitting-models/exercises.md
source_hash: "a1d85674"
translator: agent
reviewed_by: ""
---

::: exercise exr:fit-which-table {level=1}
Ogni tabella ha $x = 0, 1, 2, 3, 4$. Stabilisci se il modello è lineare, quadratico o esponenziale e trova la formula: (a) $7, 10, 13, 16, 19$; (b) $2, 6, 18, 54, 162$; (c) $5, 4, 7, 14, 25$; (d) $64, 48, 36, 27, 20.25$.
:::

::: exercise exr:fit-quadratic-table {level=1}
Trova un modello per la tabella con $x = 10, 20, 30, 40, 50$ e $y = 26, 84, 182, 320, 498$.
:::

::: exercise exr:fit-ball {level=1}
Una palla viene lanciata verso l'alto. La sua altezza in metri ogni mezzo secondo, da $t = 0$ a $t = 2$, è $1.5$, $6.275$, $8.6$, $8.475$ e $5.9$. Trova un modello quadratico per l'altezza e usalo per determinare il punto più alto della palla.
:::

::: exercise exr:fit-iodine {level=1}
Un campione di iodio-131 dà 1000, 841, 707, 595 e 500 conteggi al minuto, misurati ogni 2 giorni. Dimostra che i conteggi diminuiscono di un fattore costante. Trova il fattore giornaliero e il tempo di dimezzamento.
:::

::: exercise exr:fit-semilog-read {level=1}
Su un grafico semilogaritmico, i punti di un insieme di dati stanno sulla retta passante per $(0, 1.2)$ e $(10, 2.0)$. Trova il modello esponenziale $y = a\,b^x$, l'incremento in percentuale per ogni passo di 1 in $x$ e il tempo di raddoppio.
:::

::: exercise exr:fit-power-table {level=2}
Una tabella ha $x = 1, 2, 4, 8$ e $y = 5, 14.1, 40, 113$. Dimostra che ogni raddoppio di $x$ moltiplica $y$ per circa lo stesso fattore. Trova un modello di potenza, usando la @prop:fit-scaling.
:::

::: exercise exr:fit-moons {level=2}
Le quattro grandi lune di Giove hanno queste distanze $a$ da Giove, in migliaia di km, e periodi $T$, in giorni.

| Luna | Io | Europa | Ganimede | Callisto |
|---|---|---|---|---|
| $a$ | 421.7 | 671.0 | 1070.4 | 1882.7 |
| $T$ | 1.769 | 3.551 | 7.155 | 16.689 |

Trova la pendenza della retta per Io e Callisto nel grafico bilogaritmico. Calcola $\frac{T^2}{a^3}$ per ogni luna e di' cosa prevede la legge di Keplero.
:::

::: exercise exr:fit-soup {level=2}
Una scodella di minestra si raffredda da 85 a 60 gradi in 10 minuti, in una stanza a 20 gradi. Usa la @prop:fit-newton per trovare quando raggiunge i 40 gradi.
:::

::: exercise exr:fit-tide {level=2}
In un porto l'acqua è alta $5.2$ m durante l'alta marea, alle 3:00, ed è alta $1.0$ m durante la bassa marea. La marea ha un periodo di $12.4$ ore. Trova un modello $h = D + A\cos\left(\frac{2\pi}{P}(t - t_0)\right)$, con $t$ in ore dopo la mezzanotte. Trova l'altezza a mezzogiorno e l'istante della prossima alta marea.
:::

::: exercise exr:fit-six-points {level=2}
Approssima con una retta i punti con $x = 1, 2, 3, 4, 5, 6$ e $y = 3.1, 4.8, 7.2, 8.9, 11.1, 12.9$ con il metodo dei due gruppi. Trova i residui, disegna il grafico dei residui e stabilisci se una retta è un buon modello.
:::

::: exercise exr:fit-salary {level=2}
Due impieghi iniziano entrambi con uno stipendio di 30 000 euro l'anno. Nell'impiego A lo stipendio aumenta di 1500 euro ogni anno, e nell'impiego B del 4 per cento ogni anno. Scrivi un modello per ciascuno. In quale anno l'impiego B paga di più per la prima volta? Spiega perché prima o poi deve superare l'impiego A.
:::

::: exercise exr:fit-room {level=3}
Un corpo che si raffredda ha le temperature 80, 50 e 35 gradi in tre istanti separati da intervalli uguali. Supponi che valga la @prop:fit-newton e trova la temperatura $R$ della stanza. Poi dimostra che in generale tre temperature $T_0$, $T_1$, $T_2$ a intervalli uguali danno
$$ R = \frac{T_0 T_2 - T_1^2}{T_0 + T_2 - 2T_1}. $$
:::

::: exercise exr:fit-wrong-plot {level=3}
Traccia i punti di $y = 2^x$ con $x = 1, 2, 4, 8$ su un grafico bilogaritmico. Trova le pendenze dei tre tratti tra punti consecutivi e dimostra che i punti non stanno su una retta. Poi dimostra che su un grafico semilogaritmico nemmeno i punti di $y = x^2$ con $x = 1, 2, 3, 4$ stanno su una retta.
:::

::: exercise exr:fit-hooke {level=3}
Una molla si allunga di $y = 2.0$, $4.1$, $5.9$ e $8.1$ cm sotto i carichi $x = 1$, 2, 3 e 4 newton. La legge di Hooke dice $y = mx$. Dimostra che la somma dei quadrati dei residui è
$$ S(m) = \sum y_i^2 - 2m\sum x_iy_i + m^2\sum x_i^2, $$
ed è minima per $m = \frac{\sum x_iy_i}{\sum x_i^2}$. Trova questo $m$ per la molla.
:::

::: exercise exr:fit-converse {level=4}
Sia data una tabella con passi uguali $h$ e siano tutte le sue differenze $k$-esime uguali a un numero $s \ne 0$. Dimostra che i suoi punti stanno su un polinomio di grado $k$. È l'enunciato inverso della @prop:fit-degree.
:::

## Parliamone

1. Un giornale adatta un modello esponenziale alle vendite di sei mesi di un nuovo telefono e prevede le vendite a cinque anni. Che cosa chiederesti per primo?
2. Keplero trovò la sua legge a partire da sei pianeti, e vale ancora per pianeti scoperti successivamente. Il modello della popolazione fu adattato a otto censimenti, e dopo 40 anni non valeva più. Che differenza c'è?
3. Perché il metodo dei minimi quadrati somma i quadrati dei residui e non i residui stessi? Che cosa non funzionerebbe con la semplice somma?

Progetto: Misura il raffreddamento di una tazza di acqua calda. Registra la sua temperatura ogni due minuti per mezz'ora, e la temperatura della stanza. Traccia il grafico della temperatura, poi quello del logaritmo dell'eccesso rispetto alla stanza. Approssima con una retta il secondo grafico, scrivi il modello della @prop:fit-newton e disegna il suo grafico dei residui.
