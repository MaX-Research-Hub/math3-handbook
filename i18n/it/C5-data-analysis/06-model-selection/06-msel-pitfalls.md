---
title: Attenzione
source: content/C5-data-analysis/06-model-selection/06-msel-pitfalls.md
source_hash: "d6894ac1"
translator: agent
reviewed_by: ""
---

La validazione incrociata è onesta solo se ogni passaggio che guarda le risposte viene ripetuto all'interno di ogni blocco. Questa sezione mostra su rumore simulato quanto può essere grande l'errore di una scorciatoia e come la validazione incrociata annidata lo corregge.

## Selezione esterna ai blocchi

Un'analisi comune ha molte misurazioni e poche righe. Prima tiene le misurazioni che differiscono di più tra le classi, poi esegue la validazione incrociata di un classificatore sulle misurazioni conservate. La selezione ha usato le etichette di tutte le righe, comprese quelle che ogni blocco terrà fuori dopo.

Simuliamo dati privi di qualsiasi segnale. Ciascuno dei 50 insiemi di dati, con semi da 1 a 50, ha 50 righe. Il generatore SplitMix64 con il seme dell'insieme estrae tre cose in questo ordine: prima un'etichetta 0 o 1 per ogni riga con una moneta equilibrata, poi 1000 caratteristiche normali standard per ogni riga, infine i 10 blocchi dell'@alg:msel-kfold. Le caratteristiche sono indipendenti dalle etichette, quindi ogni classificatore ha tasso di errore vero 1/2.

Il classificatore è la regola del centroide più vicino: assegna una riga alla classe il cui valore medio delle caratteristiche conservate è più vicino. Conserva le $m$ caratteristiche con la maggiore differenza tra le due medie di classe. Ne calcoliamo la validazione incrociata in due modi (@fig:msel-pitfall).

- Esterna: si scelgono le $m$ caratteristiche una volta su tutte le 50 righe, poi si esegue la validazione incrociata a 10 blocchi della regola su queste caratteristiche.
- Interna: in ogni blocco, si scelgono le $m$ caratteristiche sulle 45 righe di addestramento del blocco e si misura la regola sulle 5 righe tenute fuori.

::: figure fig:msel-pitfall {fig=c5-msel-pitfall width=0.85}
Il tasso di errore con validazione incrociata a 10 blocchi della regola del centroide più vicino su rumore simulato, in funzione del numero $m$ di caratteristiche conservate su scala logaritmica. Ogni punto è la media su 50 insiemi di dati con 50 righe e 1000 caratteristiche ciascuno. Con le caratteristiche scelte all'interno dei blocchi la stima rimane vicina all'errore vero 1/2 (linea tratteggiata). Con le caratteristiche scelte una volta su tutte le righe scende verso 0.
:::

Con la selezione interna ai blocchi, il tasso di errore medio è compreso tra 0.47 e 0.52 per ogni $m$, come ci si aspetta. Con la selezione esterna, è 0.307 per $m = 1$ e 0.010 per $m = 100$. La seconda analisi riporterebbe un classificatore quasi perfetto su puro rumore. Tra 1000 caratteristiche di rumore, alcune differiscono per puro caso tra le due classi delle 50 righe date, e la selezione le trova usando anche le righe che poi dovrà prevedere.

::: pitfall pit:msel-select-outside (Selezione prima della validazione incrociata)
Ogni scelta fatta con le risposte appartiene ai blocchi: la scelta delle misurazioni, del grado, di un peso, e anche la standardizzazione o l'imputazione che usano i dati. Se una scelta viene fatta una volta su tutte le righe, la validazione incrociata misura quanto bene la scelta si adatta a queste righe, non quanto bene il metodo prevede righe nuove. P2 diede lo stesso avvertimento per gli intervalli dopo una scelta (@pit:ols-select-then-test).
:::

## Validazione incrociata annidata

L'errore del modello scelto è un'altra insidia. Nella @sec:msel-cv il minimo errore con validazione incrociata del lasso, 0.422, è il minimo di 100 valori rumorosi, quindi è distorto verso il basso come stima dell'errore dell'adattamento scelto. La scelta e la stima hanno bisogno di dati diversi.

Entrambe possono avvenire all'interno di un unico insieme di dati, con la **validazione incrociata annidata**. Il ciclo esterno suddivide le righe in $K$ blocchi. Per ogni blocco esterno, una validazione incrociata interna sulle altre righe sceglie il modello, il modello scelto viene adattato a queste righe e la sua perdita viene misurata sul blocco esterno. La media delle perdite esterne stima l'errore dell'intero procedimento, scelta inclusa. Con 10 blocchi esterni, 10 blocchi interni e 100 pesi, servono $10 \cdot 10 \cdot 100$ adattamenti più 10 riadattamenti.

La stima esterna misura un procedimento, non un singolo modello adattato. Ogni blocco esterno può scegliere un peso diverso. Il modello finale è la scelta del procedimento interno su tutte le righe, e la stima annidata è il suo errore onesto.

## Righe non scambiabili

La validazione incrociata suppone che le righe siano estrazioni indipendenti, così che una riga tenuta fuori sia come una nuova riga. Due casi comuni violano questa ipotesi.

- Ordine temporale. Se le righe sono misurazioni nel tempo, un blocco casuale permette all'adattamento di usare il futuro per predire il passato. Tieni fuori intervalli di tempo e adatta solo su blocchi precedenti.
- Gruppi. Se diverse righe provengono dallo stesso paziente, da un modello di automobile o da un produttore di vino, un blocco casuale mette righe dello stesso gruppo su entrambi i lati. Assegna gruppi interi ai blocchi.

In entrambi i casi una suddivisione casuale fornisce una stima troppo piccola, perché l'adattamento ha visto righe vicine alla riga che deve predire.

::: check chk:msel-pitfalls
1. Un programma standardizza tutti i 1199 vini di addestramento e poi esegue la validazione incrociata a 10 blocchi. Quali righe hanno preso parte alla standardizzazione del primo blocco ma non avrebbero dovuto?
2. Perché l'errore interno nella @fig:msel-pitfall non scende sotto 1/2 al crescere di $m$?
3. Con 5 blocchi esterni, 10 blocchi interni e una griglia di 20 modelli, quanti adattamenti richiede la validazione incrociata annidata?
:::
