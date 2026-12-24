---
title: Una quantità dipende da un'altra
source: content/S14-linear-functions/01-rules-tables-graphs/01-fn-depends.md
source_hash: "1385e8f5"
translator: agent
reviewed_by: ""
---

Molte quantità nella vita quotidiana dipendono da altre quantità. Il costo del noleggio dipende dal numero di ore. L'altezza di una candela che brucia dipende dal tempo trascorso dall'accensione. L'area di un quadrato dipende dalla lunghezza del suo lato. La temperatura esterna dipende dall'ora del giorno. In ogni caso, quando conosci la prima quantità, conosci anche la seconda.

## Valore in ingresso e valore in uscita

In ogni esempio ci sono due quantità con ruoli diversi. Scegliamo liberamente la prima: il numero di ore, il tempo, il lato. La seconda segue dalla prima per una regola. Diamo un nome alle due quantità.

::: definition def:fn-input (Valore in ingresso e valore in uscita) {lean="none: school names for the two quantities of a rule; in Mathlib a function f has an argument x and a value f x"}
Una regola prende un numero e restituisce un numero. Il numero che entra nella regola è il **valore in ingresso**. Il numero che esce è il **valore in uscita**. Una regola deve restituire esattamente un valore in uscita per ogni valore in ingresso che accetta.
:::

Una regola con questa proprietà è una [[function-machine>|funzione]]. In S17 trovi la definizione completa, con insiemi di valori in ingresso e in uscita di qualsiasi tipo. In questo libro i valori in ingresso e in uscita sono numeri, e usiamo le parole «regola» e «funzione» per indicare la stessa cosa.

Per il noleggio della bicicletta, il valore in ingresso è il numero di ore e il valore in uscita è il costo. Per la candela, il valore in ingresso è il tempo e il valore in uscita è l'altezza. Per il quadrato, il valore in ingresso è il lato e il valore in uscita è l'area. Il valore in uscita dipende dal valore in ingresso. Il valore in ingresso non dipende dal valore in uscita: lo scegliamo noi.

## Quattro modi per descrivere una regola

Possiamo descrivere una regola in quattro modi. La @fig:fn-three-views ne mostra tre per il noleggio della bicicletta.

1. A parole: «il costo è 4 per ogni ora, più 6 all'inizio».
2. Come formula con lettere: $c = 4h + 6$, dove $h$ è il numero di ore e $c$ è il costo.
3. Come tabella: una riga di valori in ingresso e, sotto ciascun valore in ingresso, il relativo valore in uscita.
4. Come grafico: ogni valore in ingresso e il suo valore in uscita formano un punto $(h, c)$ nel piano cartesiano.

::: figure fig:fn-three-views {fig=s14-fn-three-views width=1}
Il noleggio della bicicletta in tre modi. A sinistra: la regola a parole. Al centro: una tabella delle ore $h$ e dei costi $c$. A destra: il grafico, con un punto $(h, c)$ per ogni colonna della tabella.
:::

Ogni modo ha il suo vantaggio. Le parole raccontano la storia. La formula è breve e dà il valore in uscita per qualsiasi valore in ingresso. La tabella fornisce subito alcuni valori in uscita, senza calcoli. Il grafico mostra la forma della regola a colpo d'occhio: qui i punti salgono da sinistra a destra, quindi un noleggio più lungo costa di più.

Le lettere nella formula sono [[variable|variabili]], come in S11. La lettera del valore in ingresso è spesso $x$, e quella del valore in uscita è spesso $y$. Nelle situazioni scegliamo lettere che richiamano le quantità, come $h$ per le ore e $c$ per il costo. La formula $c = 4h + 6$ è un'equazione con due variabili. Per ogni valore di $h$ dà esattamente un valore di $c$.

::: example ex:fn-four-views (Quattro modi per la candela)
Una candela è alta 20 cm quando la accendi. Si consuma di 2 cm ogni ora.

1. A parole: «l'altezza è 20 cm, meno 2 cm per ogni ora».
2. Formula: $y = 20 - 2t$, dove $t$ è il tempo in ore e $y$ è l'altezza in centimetri.
3. Tabella: per $t = 0, 1, 2, 3, 4$ le altezze sono 20, 18, 16, 14 e 12 cm.
4. Grafico: i punti $(0, 20)$, $(1, 18)$, $(2, 16)$, $(3, 14)$ e $(4, 12)$. Scendono da sinistra a destra, perché la candela si accorcia.

Dopo 10 ore l'altezza è $20 - 2 \times 10 = 0$. La candela si è consumata. Quindi la regola accetta i tempi da 0 a 10 ore, e non altri.
:::

L'ultima riga dell'esempio è importante. Una regola che viene da una situazione reale spesso accetta solo alcuni valori in ingresso. Il negozio di biciclette non noleggia per $-3$ ore, e una candela non brucia per 12 ore se si consuma dopo 10.

## Un valore in uscita per ogni valore in ingresso

La condizione «esattamente un valore in uscita per ogni valore in ingresso» è il cuore di una regola. Un diagramma a frecce la mostra bene. Metti i valori in ingresso in un ovale e i valori in uscita in un altro, e disegna una freccia da ogni valore in ingresso al suo valore in uscita. La @fig:fn-arrows mostra due diagrammi a frecce.

::: figure fig:fn-arrows {fig=s14-fn-arrows width=0.9}
Due diagrammi a frecce. (a) La regola «eleva al quadrato il valore in ingresso»: ogni valore in ingresso ha esattamente una freccia. I valori in ingresso $-2$ e 2 condividono il valore in uscita 4. (b) «Un numero il cui quadrato è il valore in ingresso»: il valore in ingresso 4 ha due frecce, verso 2 e verso $-2$ (tratteggiata). Questa non è una regola con un valore in uscita per ogni valore in ingresso.
:::

Nell'immagine (a), da ogni valore in ingresso parte esattamente una freccia, quindi «eleva al quadrato il valore in ingresso» è una regola. Due frecce arrivano al valore in uscita 4, perché $(-2)^{2} = 4$ e $2^{2} = 4$. Questo è consentito. La condizione riguarda i valori in ingresso: nessun valore in ingresso può avere due valori in uscita. Un valore in uscita può provenire da molti valori in ingresso.

Nell'immagine (b), chiediamo un numero il cui quadrato sia il valore in ingresso. Per il valore in ingresso 4, sia 2 sia $-2$ hanno quadrato 4. Quindi il valore in ingresso 4 ha due frecce. La descrizione non ci dice quale valore in uscita prendere. Non è una regola nel nostro senso.

::: proposition prop:fn-two-outputs (Una tabella con due valori in uscita per un valore in ingresso)
Supponi che una tabella abbia due colonne con lo stesso valore in ingresso e valori in uscita diversi. Allora nessuna regola con un valore in uscita per ogni valore in ingresso dà questa tabella.
:::

::: proof
Supponi che una regola dia la tabella. La regola dà esattamente un valore in uscita per il valore in ingresso delle due colonne. Entrambe le colonne mostrano il valore in uscita della regola per quel valore in ingresso, quindi i due valori in uscita sarebbero lo stesso numero. Ma i due valori in uscita sono diversi. Questo è impossibile, quindi nessuna regola dà la tabella.
:::

::: example ex:fn-tables (Regola o non è una regola?)
1. La tabella del noleggio della bicicletta, con i valori in ingresso 1, 2, 3, 4 e 5 e i valori in uscita 10, 14, 18, 22 e 26, deriva dalla regola $c = 4h + 6$.
2. Una classe elenca il mese di nascita di ogni studente. Il valore in ingresso è uno studente e il valore in uscita è un mese. Ogni studente ha un mese di nascita, quindi questa è una regola. Molti studenti condividono lo stesso mese, e questo è consentito.
3. Una tabella della temperatura a mezzogiorno in cinque giorni ha i valori in uscita 21, 23, 23, 19 e 22 °C. Due giorni hanno la stessa temperatura. Anche questo è consentito.
:::

::: example ex:fn-not-rule (Un controesempio)
Leo misura l'altezza degli studenti della sua classe, in centimetri, e scrive una tabella con l'altezza come valore in ingresso e l'età come valore in uscita. Due studenti sono alti 152 cm. Uno ha 13 anni e l'altro 14. Quindi il valore in ingresso 152 ha i valori in uscita 13 e 14. Per la @prop:fn-two-outputs, l'età non è data da una regola sull'altezza. L'altezza non determina l'età.
:::

## Un metodo per verificare una regola

::: example ex:fn-method-check (La tabella è una regola?)
La tabella di Mai ha i valori in ingresso 2, 5, 2, 7 e 5 e i valori in uscita 9, 18, 9, 24 e 17. Esiste una regola con un valore in uscita per ogni valore in ingresso che dia questa tabella?

Passo 1. Trova i valori in ingresso che appaiono più di una volta. Il valore in ingresso 2 appare due volte, e il valore in ingresso 5 appare due volte.

Passo 2. Confronta i valori in uscita di ogni valore in ingresso ripetuto. Per il valore in ingresso 2 i valori in uscita sono 9 e 9. Sono uguali, quindi non c'è un problema.

Passo 3. Per il valore in ingresso 5 i valori in uscita sono 18 e 17. Sono diversi.

Passo 4. Per la @prop:fn-two-outputs, nessuna regola dà questa tabella. Mai dovrebbe ricontrollare le sue misure per il valore in ingresso 5.
:::

Se nessun valore in ingresso si ripete, oppure ogni valore in ingresso ripetuto ha ogni volta lo stesso valore in uscita, allora la tabella non viola la condizione. Esiste una regola che la produce: la tabella stessa, letta colonna per colonna. Una tabella con tutti i valori in ingresso diversi è sempre una regola. Nelle prossime sezioni ci chiediamo se la regola ha una formula breve.

::: pitfall pit:fn-same-output (Due valori in ingresso con un valore in uscita sono ammessi)
Alcuni pensano che una regola non possa dare lo stesso valore in uscita per due valori in ingresso. Dicono che «eleva al quadrato il valore in ingresso» non è una regola, perché $-3$ e 3 danno entrambi 9. Questo è sbagliato. La condizione è un valore in uscita per ogni valore in ingresso. Due valori in ingresso possono condividere un valore in uscita, come molti studenti condividono un mese di nascita. Controlla le frecce che partono da ogni valore in ingresso. Non contare le frecce che arrivano a un valore in uscita.
:::

::: check chk:fn-depends
1. Un idraulico chiede 30 per una visita e 20 per ogni ora di lavoro. Indica il valore in ingresso e il valore in uscita, e scrivi la regola come formula.
2. Una tabella ha i valori in ingresso 1, 2, 3, 1 e i valori in uscita 5, 7, 9, 6. Una regola può dare questa tabella? Spiega perché.
3. Cinque persone di una famiglia condividono lo stesso telefono di casa. «Il numero di telefono di casa di una persona» è una regola con un valore in uscita per ogni valore in ingresso? «La persona con questo numero di telefono di casa» è una regola di questo tipo?
4. Scrivi a parole la regola della candela $y = 20 - 2t$, e dai i valori in uscita per $t = 5$ e $t = 7.5$.
:::
