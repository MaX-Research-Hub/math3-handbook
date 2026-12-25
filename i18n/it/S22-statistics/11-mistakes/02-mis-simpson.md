---
title: "Il paradosso di Simpson"
source: content/S22-statistics/11-mistakes/02-mis-simpson.md
source_hash: "f0e954a4"
translator: agent
reviewed_by: ""
---

Nei sei dipartimenti della pagina iniziale, nel totale gli uomini avevano un tasso di ammissione più alto, mentre nella maggior parte dei singoli dipartimenti lo avevano le donne. Questa sezione mostra come entrambe le affermazioni possano essere vere.

## Un'inversione in una piccola tabella

Cominciamo da un piccolo esempio inventato, in cui l'inversione è completa.

::: example ex:mis-clinics (Due cliniche)
I numeri di questo esempio sono inventati. Due cliniche P e Q curano pazienti con una forma lieve e con una forma grave di una malattia. La tabella dà il numero di pazienti che guariscono, sul totale dei pazienti curati.

| | Lieve | Grave | Totale |
|---|---|---|---|
| Clinica P | 90 su 100 (90%) | 300 su 400 (75%) | 390 su 500 (78%) |
| Clinica Q | 340 su 400 (85%) | 70 su 100 (70%) | 410 su 500 (82%) |

La clinica P ha il tasso di guarigione più alto sia per la forma lieve sia per la forma grave. Ma la clinica Q ha il tasso più alto sul totale dei suoi pazienti.
:::

La tabella non contiene errori. Il motivo sta nella composizione dei due gruppi di pazienti. La clinica P cura soprattutto casi gravi, 400 su 500 pazienti. La clinica Q cura soprattutto casi lievi. I casi lievi guariscono più spesso in entrambe le cliniche. Quindi la clinica Q ottiene un tasso complessivo alto grazie ai suoi pazienti più facili.

::: definition def:mis-simpson (Paradosso di Simpson)
Supponiamo che i dati siano divisi in gruppi e che si confrontino due trattamenti, o due categorie di persone, per mezzo di un tasso. Il **paradosso di Simpson** si verifica quando un confronto vale all'interno di ogni gruppo, mentre il confronto opposto vale per i totali su tutti i gruppi.
:::

Il nome «paradosso» non è esatto, perché non c'è alcuna contraddizione. I due confronti rispondono a due domande diverse, come mostra l'enunciato successivo.

## Tassi come medie ponderate

Nel Capitolo 1 abbiamo trovato che il tasso di un gruppo con due livelli di una variabile è una media ponderata dei due tassi (@prop:sty-rate-mix). Lo stesso vale con un numero qualsiasi di gruppi.

::: proposition prop:mis-rate-weights (Il tasso totale è una media ponderata)
Dividi $n$ persone in $k$ gruppi di dimensioni $n_1, \ldots, n_k$, e sia $q_j$ il tasso di un evento nel gruppo $j$. Allora il tasso dell'evento tra tutte le $n$ persone è
$$ \sum_{j=1}^{k} w_j q_j \quad\text{con}\quad w_j = \frac{n_j}{n} . $$
I pesi $w_j$ sono positivi e hanno somma 1.
:::

::: proof
Il gruppo $j$ ha $n_j q_j$ persone con l'evento. Quindi il numero totale di persone con l'evento è $\sum_j n_j q_j$, e il tasso totale è $\frac1n \sum_j n_j q_j = \sum_j \frac{n_j}{n} q_j$. I pesi hanno somma $\frac{1}{n}\sum_j n_j = 1$.
:::

Quindi il tasso totale è una [[weighted-mean|media ponderata]] dei tassi dei gruppi (@def:dst-weighted), e i pesi sono le quote dei gruppi. Due totali possono differire perché i tassi dei gruppi differiscono, oppure perché differiscono i pesi. Con pesi uguali l'inversione non può verificarsi.

::: proposition prop:mis-equal-weights (Con pesi uguali non c'è inversione)
Siano due trattamenti con tassi $p_j$ e $q_j$ nei gruppi $j = 1, \ldots, k$, con $p_j \geq q_j$ per ogni $j$. Se entrambi i trattamenti hanno gli stessi pesi $w_1, \ldots, w_k$, allora
$$ \sum_{j=1}^{k} w_j p_j \geq \sum_{j=1}^{k} w_j q_j . $$
Se $p_j > q_j$ per almeno un $j$, la disuguaglianza è stretta.
:::

::: proof
La differenza tra i due membri è $\sum_j w_j (p_j - q_j)$. Ogni termine è un peso positivo moltiplicato per un numero maggiore o uguale a 0, quindi la somma è maggiore o uguale a 0. Se un termine ha $p_j > q_j$, quel termine è positivo, e lo è anche la somma.
:::

Nell'@ex:mis-clinics i pesi sono diversi. La clinica P ha pesi 0.2 e 0.8 per le forme lieve e grave, mentre la clinica Q ha 0.8 e 0.2. I tassi totali sono $0.2 \cdot 90\% + 0.8 \cdot 75\% = 78\%$ e $0.8 \cdot 85\% + 0.2 \cdot 70\% = 82\%$. Se assegniamo alla clinica Q i pesi della clinica P, il suo tasso diventa $0.2 \cdot 85\% + 0.8 \cdot 70\% = 73\%$. Ora P è migliore, come afferma la @prop:mis-equal-weights.

Quindi un'inversione richiede due cose: tassi di guarigione che variano molto da gruppo a gruppo e due trattamenti con composizioni di gruppi diverse. La variabile che definisce i gruppi, qui la forma della malattia, è una [[confounding-variable|variabile confondente]] (@def:sty-confounding): è legata alla clinica e modifica la probabilità di guarigione.

## Le ammissioni a Berkeley

Ora possiamo leggere i dati della pagina iniziale. La tabella dà i conteggi per i sei dipartimenti più grandi nel 1973 [@bickel1975].

| Dipartimento | Uomini ammessi | Uomini candidati | Tasso | Donne ammesse | Donne candidate | Tasso |
|---|---|---|---|---|---|---|
| A | 512 | 825 | 62.1% | 89 | 108 | 82.4% |
| B | 353 | 560 | 63.0% | 17 | 25 | 68.0% |
| C | 120 | 325 | 36.9% | 202 | 593 | 34.1% |
| D | 138 | 417 | 33.1% | 131 | 375 | 34.9% |
| E | 53 | 191 | 27.7% | 94 | 393 | 23.9% |
| F | 22 | 373 | 5.9% | 24 | 341 | 7.0% |
| Totale | 1198 | 2691 | 44.5% | 557 | 1835 | 30.4% |

La @fig:mis-shares mostra i pesi, cioè le quote dei candidati che hanno fatto domanda in ciascun dipartimento. Dei 2691 uomini, 825 + 560 = 1385, ovvero il 51.5%, hanno fatto domanda ad A e B. Questi dipartimenti hanno ammesso più del 60% dei loro candidati. Delle 1835 donne, solo 133, ovvero il 7.2%, hanno fatto domanda ad A e B. Le altre donne hanno fatto domanda soprattutto a C, D, E e F, che hanno ammesso al massimo il 35% dei loro candidati.

::: figure fig:mis-shares {fig=s22-mis-shares width=1}
La percentuale di tutti i candidati uomini (barre bianche) e di tutte le candidate donne (barre a tratteggio) che hanno fatto domanda in ciascuno dei sei dipartimenti di Berkeley nel 1973 [@bickel1975]. Sotto ogni dipartimento è indicato il suo tasso di ammissione per uomini e donne insieme.
:::

Per la @prop:mis-rate-weights il tasso complessivo degli uomini è una media ponderata con pesi elevati sui dipartimenti più facili. Il tasso complessivo delle donne ha pesi elevati sui dipartimenti più difficili. Quindi i tassi complessivi confrontano soprattutto le scelte dei candidati tra i dipartimenti, non le decisioni dei dipartimenti.

::: example ex:mis-standard (Pesi uguali per Berkeley)
Assegna ai tassi delle donne i pesi degli uomini. Cioè $\frac{825}{2691}$ per A, $\frac{560}{2691}$ per B, e così via. La media ponderata dei tassi delle donne è allora circa il 51.6%, contro il 44.5% degli uomini con gli stessi pesi. Ora assegna ai tassi degli uomini i pesi delle donne. La media ponderata è circa il 30.2%, contro il 30.4% delle donne. Con l'una e l'altra scelta di pesi uguali, il tasso delle donne è almeno pari al tasso degli uomini.
:::

Bickel, Hammel e O'Connell hanno studiato tutti i dipartimenti di Berkeley in questo modo [@bickel1975]. Hanno concluso che la differenza nei totali derivava dai dipartimenti a cui le donne avevano fatto domanda, e non da una distorsione dei dipartimenti nei confronti delle donne. I dipartimenti scelti da molte donne avevano più candidati per posto, e ammettevano una quota minore di tutti i loro candidati.

::: pitfall pit:mis-always-split (Suddividere non è sempre giusto)
Dopo questo esempio si potrebbe pensare che la tabella suddivisa sia sempre quella giusta. È falso. La suddivisione deve usare una variabile che precede il trattamento e che influisce sul risultato, come la forma della malattia o il dipartimento. Se suddividiamo per una variabile che il trattamento stesso modifica, la suddivisione può nascondere un effetto reale. Quale tabella usare dipende dalla domanda, non dall'aritmetica.
:::

::: check chk:mis-simpson
1. Nell'@ex:mis-clinics, assegna alla clinica P i pesi della clinica Q, 0.8 per la forma lieve e 0.2 per la forma grave. Calcola il suo tasso e confrontalo con l'82%.
2. Una scuola ha un tasso di promozione del 70% per i ragazzi e del 60% per le ragazze in ciascuna di due materie. Le ragazze possono avere il tasso di promozione più alto considerando insieme le due materie? Spiega usando i pesi.
3. Nella tabella di Berkeley, calcola il tasso del dipartimento A per uomini e donne insieme.
:::
