---
title: Esercizi
source: content/S22-statistics/11-mistakes/exercises.md
source_hash: "205ce031"
translator: agent
reviewed_by: ""
---

::: exercise exr:mis-bars {level=1}
Un grafico a barre mostra i valori 40 e 44 su un asse che parte da 38. Trova il rapporto tra le lunghezze disegnate delle due barre e il rapporto reale tra i valori.
:::

::: exercise exr:mis-circle {level=1}
Una mappa mostra le vendite di due negozi con due cerchi. Il raggio del cerchio maggiore è 3 volte il raggio del minore. Quale rapporto tra le aree vede chi guarda la mappa? Quale rapporto tra i raggi mostrerebbe onestamente un rapporto di vendite uguale a 3?
:::

::: exercise exr:mis-points {level=1}
Il tasso di disoccupazione di un paese sale dal 5% al 6%. Indica l'aumento in punti percentuali e in percentuale. Per ciascuno dei due numeri scrivi un titolo di giornale onesto.
:::

::: exercise exr:mis-updown {level=1}
Il prezzo di un'azione di 100 euro sale del 30% in un mese e scende del 30% nel mese successivo. Trova il prezzo finale e la variazione totale in percentuale.
:::

::: exercise exr:mis-library {level=1}
Una città apre una nuova biblioteca. Nell'anno successivo il numero di furti in città diminuisce. Un consigliere comunale dice: «Le biblioteche riducono la criminalità». Nomina l'errore e indica due altre possibili cause della diminuzione.
:::

::: exercise exr:mis-grid {level=1}
I numeri di questo esercizio sono inventati. In un campo di ricerca si verificano 2000 ipotesi nulle. In 400 di esse c'è un effetto reale. Ogni test usa il livello 0.05 e ha potenza 0.5. Trova il numero di risultati significativi dovuti a effetti reali e a ipotesi nulle vere, e la frazione di risultati significativi che provengono da un'$H_0$ vera.
:::

::: exercise exr:mis-cut {level=2}
Un grafico a barre mostra i valori 50 e 60. Da dove deve partire l'asse perché il rapporto disegnato tra le due barre sia 3? Da dove deve partire perché il rapporto disegnato sia 6?
:::

::: exercise exr:mis-berkeley {level=2}
Usa la tabella di Berkeley della Sezione 2.

(a) Trova il tasso di ammissione del dipartimento F per uomini e donne insieme. (b) Trova la percentuale di tutti gli uomini e la percentuale di tutte le donne che hanno fatto domanda al dipartimento A o B. (c) Spiega in due frasi perché il tasso totale degli uomini viene spinto verso l'alto.
:::

::: exercise exr:mis-make {level=2}
Costruisci una tabella per due trattamenti S e T e due gruppi di pazienti. Il trattamento S deve avere il tasso di guarigione più alto in ciascun gruppo, e T il tasso più alto complessivamente. Verifica la tua tabella con la @prop:mis-rate-weights.
:::

::: exercise exr:mis-top {level=2}
Nell'@ex:mis-skill-luck, prendi gli studenti con il primo punteggio pari a 5 o più. Trova il loro numero, il loro punteggio medio della prima prova e quello della seconda.
:::

::: exercise exr:mis-back {level=2}
(a) Un prezzo scende del 20%. Di quanto per cento deve salire per tornare al suo valore iniziale? (b) Dimostra che dopo una diminuzione di $a \cdot 100\%$, con $0 < a < 1$, l'aumento che riporta il prezzo al valore iniziale è $\frac{a}{1 - a} \cdot 100\%$.
:::

::: exercise exr:mis-fifty {level=2}
Uno studio cerca un legame tra 50 geni e una malattia. In realtà nessun gene ha un legame e i test sono indipendenti. (a) Trova la probabilità di almeno un risultato significativo quando ogni test usa il livello 0.05. (b) Trova il livello di ogni test con la correzione di Bonferroni e il livello complessivo 0.05, e la probabilità di almeno un risultato significativo con questo livello.
:::

::: exercise exr:mis-mix {level=3}
Due cliniche P e Q trattano casi lievi e gravi. La clinica P ha i tassi di guarigione $p_m$ e $p_s$, e la clinica Q ha i tassi $q_m$ e $q_s$, con $p_m > q_m$ e $p_s > q_s$. La quota di casi lievi è $a$ alla clinica P e $b$ alla clinica Q, e $q_m \geq q_s$. Dimostra che se $a \geq b$, allora la clinica P ha il tasso totale più alto. Spiega perché questo mostra che l'inversione dell'@ex:mis-clinics richiede che la clinica migliore tratti più casi gravi.
:::

::: exercise exr:mis-small-luck {level=3}
Modifica l'@ex:mis-skill-luck in modo che la fortuna $\ell_1$ e $\ell_2$ sia uno dei valori $-1$, 0 e 1, mentre l'abilità è di nuovo uno dei valori da 1 a 5. Trova il punteggio medio della seconda prova degli studenti con ciascun primo punteggio $t$ da 0 a 6. Per quali valori di $t$ non c'è affatto regressione? Confronta con la @prop:mis-regression e spiega la differenza.
:::

::: exercise exr:mis-falls {level=3}
Dimostra che la frazione nella @prop:mis-false-share diventa più piccola quando $f$ cresce, per $\alpha > 0$ e $w > 0$ fissi.
:::

::: exercise exr:mis-bonferroni-lower {level=4 source=bonferroni1936}
Dimostra la disuguaglianza di Bonferroni dal basso: per eventi qualsiasi $A_1, \ldots, A_k$,
$$ P(A_1 \cup \cdots \cup A_k) \geq \sum_{i=1}^{k} P(A_i) - \sum_{1 \leq i < j \leq k} P(A_i \cap A_j) . $$
Verificala prima per $k = 2$ e $k = 3$.
:::

## Parliamone

1. Spiega a un amico come i dati di Berkeley possano mostrare un tasso totale più basso per le donne e un tasso più alto per le donne nella maggior parte dei dipartimenti. Usa la @fig:mis-opening e la @fig:mis-shares, e le parole «media ponderata».
2. Un amico dice: «Lo studio ha trovato p = 0.04, quindi il risultato è sicuro al 96%». Spiega che cosa dice il valore p e che cosa non dice, con l'@ex:mis-thousand.
3. Un piccolo progetto con dati reali. Trova un grafico o una percentuale su un giornale, su un sito di notizie o in una pubblicità dell'ultimo mese. Controlla da dove partono gli assi, se le aree crescono con i numeri e qual è la base di ciascuna percentuale. Se inganna, disegna una versione onesta e spiega la differenza alla classe.
