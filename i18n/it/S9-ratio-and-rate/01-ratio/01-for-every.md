---
title: Per ogni
source: content/S9-ratio-and-rate/01-ratio/01-for-every.md
source_hash: "a76f3ac6"
translator: agent
reviewed_by: ""
---

Leo prepara una collana di perle come regalo. Infila 3 perle scure, poi 2 perle chiare, poi di nuovo 3 perle scure e 2 perle chiare, e così via. La @fig:rat-beads mostra la collana dopo quattro giri.

::: figure fig:rat-beads {fig=s9-rat-beads width=1}
Una collana di perle con lo schema 3 scure, 2 chiare. Ogni graffa indica un giro dello schema. Dopo quattro giri ci sono 12 perle scure e 8 perle chiare.
:::

Ci sono 12 perle scure e 8 perle chiare. Ma i numeri 12 e 8 nascondono lo schema. Lo schema dice di più: in ogni giro ci sono 3 perle scure per ogni 2 perle chiare. Se Leo fa dieci giri, la collana ha 30 perle scure e 20 perle chiare, e lo schema è lo stesso. Le parole «per ogni» descrivono un confronto che non cambia quando la collana diventa più lunga.

## Che cos'è un rapporto

::: definition def:rat-ratio (Rapporto) {lean="none: school language for a pair of quantities that come in groups; the hidden layer states the facts about the numbers"}
Due quantità stanno in **rapporto** $a : b$ quando per ogni $a$ unità della prima quantità ci sono $b$ unità della seconda. Qui $a$ e $b$ sono numeri maggiori di 0. Si legge $a : b$ come «$a$ a $b$». I numeri $a$ e $b$ sono i termini del rapporto.
:::

Quindi le perle stanno nel rapporto $3 : 2$, che si legge «3 a 2». Anche la farina e le uova della @fig:rat-opening stanno nel rapporto $3 : 2$: 3 tazze di farina per ogni 2 uova. I due rapporti hanno gli stessi numeri, ma riguardano cose diverse. Un rapporto riguarda sempre due quantità nominate, in un ordine fisso: perle scure rispetto a perle chiare, oppure tazze di farina rispetto alle uova.

Perché nella definizione si usa la parola «unità»? Perché un rapporto confronta quantità che si misurano o si contano. La farina è in tazze e le uova si contano una a una. Per le perle, l'unità di ogni quantità è una perla.

::: example ex:rat-read-ratios (Rapporti nella vita di tutti i giorni)
- Una classe ha 2 insegnanti per ogni 25 studenti. Il rapporto tra insegnanti e studenti è $2 : 25$.
- Un tè si prepara con 1 cucchiaino di tè in foglie per ogni 2 tazze d'acqua. Il rapporto tra cucchiaini di tè e tazze d'acqua è $1 : 2$.
- Una bicicletta ha una corona da 48 denti (davanti, ai pedali) e un pignone da 16 denti (dietro, alla ruota). Il rapporto tra i denti della corona e quelli del pignone è $48 : 16$.
- Una mappa ha 1 cm sulla carta per ogni 500 m sul terreno. Il rapporto è 1 cm a 500 m. Nella @sec:order-and-units vedi come scriverlo con una sola unità.
:::

## Gruppi che si ripetono

L'idea principale di un rapporto è un gruppo che si ripete. Una dose della ricetta è il gruppo di 3 tazze e 2 uova. Un giro di perle è il gruppo di 3 perle scure e 2 perle chiare. Quando il gruppo si ripete, entrambe le quantità crescono, e crescono dello stesso fattore.

::: proposition prop:rat-groups (Gruppi ripetuti)
Due quantità stanno in rapporto $a : b$. Se ci sono $n$ gruppi interi, ci sono $n \times a$ unità della prima quantità e $n \times b$ unità della seconda. Quindi ciascuna quantità è $n$ volte il suo termine del rapporto.
:::

::: proof
Ogni gruppo ha $a$ unità della prima quantità. Con $n$ gruppi ci sono $n$ gruppi di $a$ unità, e $n$ gruppi di $a$ sono $n \times a$. Allo stesso modo ci sono $n$ gruppi di $b$ unità della seconda quantità, cioè $n \times b$. Entrambi i totali vengono dallo stesso numero $n$ di gruppi, quindi ciascuna quantità è $n$ volte il suo termine.
:::

Ecco perché le parole «per ogni» riguardano la moltiplicazione. Con 3 dosi, sia la farina sia le uova si moltiplicano per 3. Le quantità non aumentano dello stesso numero: la farina aumenta di 6 tazze e le uova di 4. Aumentano dello stesso fattore.

Uno schema a barre mostra bene i gruppi. Nella @fig:rat-bars ogni quantità è una barra di caselle uguali, con 3 caselle per la farina e 2 caselle per le uova. Tutte le caselle sono grandi uguali. Nel pannello (a) ogni casella vale 1, per una dose. Nel pannello (b) ogni casella vale 3, per tre dosi.

::: figure fig:rat-bars {fig=s9-rat-bars width=1}
Il rapporto $3 : 2$ come barre di caselle uguali. (a) Per una dose ogni casella vale 1, quindi le barre sono 3 tazze e 2 uova. (b) Per tre dosi ogni casella vale 3, quindi le barre sono 9 tazze e 6 uova. Il numero di caselle resta lo stesso.
:::

::: example ex:rat-scale-batches (I pancake di Mai)
La ricetta di Mai usa 3 tazze di farina per ogni 2 uova. Mai ha 10 uova. Di quanta farina ha bisogno?

Passo 1. Trova il numero di gruppi. Un gruppo ha 2 uova, e $10 \div 2 = 5$, quindi 10 uova formano 5 gruppi.

Passo 2. Moltiplica l'altro termine per il numero di gruppi. Ogni gruppo ha 3 tazze, e $5 \times 3 = 15$.

Passo 3. Rispondi e controlla. Mai ha bisogno di 15 tazze di farina. Controllo: 5 dosi hanno $5 \times 3 = 15$ tazze e $5 \times 2 = 10$ uova.
:::

## Rapporto o differenza?

Puoi confrontare due numeri in due modi. Un albero è alto 12 m e un palo è alto 4 m. Puoi dire che l'albero è più alto del palo di 8 m. Questo è un confronto per differenza, con la sottrazione: $12 - 4 = 8$. Oppure puoi dire che l'albero è alto 3 volte il palo. Questo è un confronto per rapporto, con la divisione: $12 \div 4 = 3$. Il rapporto tra le altezze è $12 : 4$, che è lo stesso confronto di $3 : 1$. La @fig:rat-compare mostra entrambi i confronti.

::: figure fig:rat-compare {fig=s9-rat-compare width=1}
Due modi per confrontare un albero di 12 m con un palo di 4 m. (a) Per differenza: la casella tratteggiata sono gli 8 m in più dell'albero. (b) Per rapporto: tre pali, uno sull'altro, sono alti come l'albero.
:::

Entrambi i confronti sono veri. Il problema ti dice quale serve. Una domanda con «quanto in più» o «quanto più lungo» chiede una differenza. Una domanda con «per ogni», «volte tanto» o «che frazione di» chiede un rapporto. Una ricetta ha sempre bisogno di un rapporto, perché deve funzionare per qualsiasi numero di dosi.

::: example ex:rat-not-a-ratio (Una differenza che non è un rapporto)
Mai ha 12 anni e suo fratello ne ha 4. Mai dice: «Ho tre volte la tua età.» Oggi è vero. Tra 4 anni Mai ne avrà 16 e suo fratello 8, e il rapporto tra le loro età è $16 : 8$, che è lo stesso di $2 : 1$. Il rapporto tra le loro età cambia di anno in anno. La differenza non cambia: Mai ha sempre 8 anni in più. Quindi per le età, la differenza è il confronto che resta uguale. Le età mostrano che non sempre il rapporto resta uguale: non sono fatte di gruppi che si ripetono.
:::

::: pitfall pit:rat-add-same (Sommare quando il problema chiede di moltiplicare)
Leo vuole una collana più lunga con lo stesso schema. Ha una collana con 3 perle scure e 2 perle chiare, e aggiunge 4 perle di ogni colore. Ora ha 7 perle scure e 6 perle chiare. Questo non è lo schema «3 per ogni 2». Nello schema, le perle scure sono una volta e mezza le chiare: $2 \times 1.5 = 3$. Ma $6 \times 1.5 = 9$, e Leo ha 7 perle scure, non 9. Per mantenere un rapporto, moltiplica entrambi i termini per lo stesso numero. Per verificare una modifica, chiediti: la nuova quantità è un numero intero di gruppi?
:::

::: check chk:rat-for-every
1. Una ciotola di frutta ha 4 mele per ogni 3 pere. Scrivi il rapporto tra mele e pere.
2. Una ricetta per il riso usa 2 tazze d'acqua per ogni tazza di riso. Quanta acqua ti serve per 4 tazze di riso?
3. Una collana di perle ha 3 perle scure per ogni 2 perle chiare. Ha 18 perle scure. Quante perle chiare ha?
4. Mai dice: «La mia borsa pesa 2 kg più di quella di Leo.» Questo è un confronto per rapporto o per differenza?
:::
