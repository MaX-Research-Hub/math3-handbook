---
title: Rapporti tra grandezze
source: content/S9-ratio-and-rate/03-unit-rates/01-rates.md
source_hash: "2073960c"
translator: agent
reviewed_by: ""
---

Mai riempie un serbatoio nel giardino con un rubinetto. Dopo 3 minuti il serbatoio contiene 12 litri d'acqua. La @fig:urt-tap mostra il serbatoio alla fine di ogni minuto. Ogni minuto si aggiunge la stessa quantità d'acqua, 4 litri.

::: figure fig:urt-tap {fig=s9-urt-tap width=1}
Un rubinetto riempie un serbatoio. Dopo 0, 1, 2 e 3 minuti il serbatoio contiene 0, 4, 8 e 12 litri. Ogni minuto si aggiungono altri 4 litri.
:::

L'acqua e il tempo stanno in un rapporto: 12 litri per ogni 3 minuti. Ma questo rapporto non è come i rapporti del Capitolo 1. Lì potevi scrivere due lunghezze in una stessa unità, come $50 : 200$ in centimetri. Qui una quantità è un volume in litri e l'altra è un tempo in minuti. Nessuna unità può misurarle entrambe. Quindi devi tenere entrambe le unità nelle parole: 12 litri in 3 minuti.

## Che cos'è un rapporto tra grandezze

::: definition def:urt-rate (Rapporto tra grandezze) {lean="none: school language for a ratio of two quantities of different kinds; the hidden layer states the facts about the numbers"}
Un **rapporto tra grandezze** è un rapporto tra due quantità di tipo diverso, ciascuna con la propria unità. Scriviamo un rapporto tra grandezze con entrambe le unità, come in «12 litri per 3 minuti».
:::

La parola «per» significa «per ogni» o «in ogni». Quando la seconda quantità è 1, di solito diciamo «al», «all'» o «a»: «4 litri al minuto» significa «4 litri in ogni minuto». La barra è un modo breve di scriverlo: 4 L/min vuol dire 4 litri al minuto, e 60 km/h è 60 chilometri all'ora. Quando il secondo numero di un rapporto è 1, lo omettiamo: diciamo «4 litri al minuto», non «4 litri per 1 minuto».

::: example ex:urt-rates (Rapporti tra grandezze nella vita di tutti i giorni)
- Un'auto percorre 150 km in 2 ore. Il rapporto è 150 km per 2 ore. Il Capitolo 4 chiama velocità un rapporto tra spazio e tempo.
- Un negozio vende 3 kg di mele per 12. Il rapporto è un prezzo di 12 per 3 kg.
- Leo scrive 180 parole in 4 minuti. Il rapporto è 180 parole per 4 minuti.
- Un'auto consuma 6 litri di carburante per ogni 100 km. Il rapporto è 6 L per 100 km.
- Un cuore batte 18 volte in 15 secondi. Il rapporto è 18 battiti per 15 secondi.
:::

Ogni rapporto della lista confronta due quantità di tipo diverso: uno spazio e un tempo, un prezzo e una massa, un numero di parole e un tempo. Un rapporto tra due lunghezze, come quelle di un bastone di 50 cm e di una corda di 2 m, non è un rapporto tra grandezze di tipo diverso: le puoi scrivere tutte e due nella stessa unità.

::: example ex:urt-not-rate (Due numeri che non danno un rapporto utile)
Mai ha 12 anni e misura 150 cm. «150 cm per 12 anni» è un rapporto? Le due grandezze sono di tipo diverso. Ma non crescono insieme, a gruppi. Mai non è cresciuta di $150 \div 12 = 12.5$ cm in ogni anno della sua vita: è cresciuta molto di più nel primo anno che nel dodicesimo. Un rapporto è utile solo quando le grandezze crescono insieme, in gruppi che si ripetono. Quindi questa coppia di numeri non dà un rapporto utile.
:::

## Rapporti costanti

Il rubinetto della @fig:urt-tap riempie il serbatoio a ritmo costante. Significa che in tempi uguali dà quantità uguali d'acqua: 4 litri in ogni minuto, 2 litri in ogni mezzo minuto, e così via. La maggior parte dei rapporti di questo libro è costante, oppure lo trattiamo come se lo fosse. Un'auto non va esattamente alla stessa velocità per 2 ore, e il prezzo delle mele non si calcola mela per mela. Ma un rapporto costante è un buon modello per molte situazioni, e permette di fare i calcoli.

Con un rapporto costante puoi dividere la seconda quantità in parti uguali, e la prima quantità si divide nello stesso numero di parti uguali.

::: proposition prop:urt-steady (Dividere un rapporto costante)
Un rapporto costante è di $a$ unità della prima quantità per $b$ unità della seconda. Dividi le $b$ unità in $n$ parti uguali. Allora a ogni parte corrispondono $a \div n$ unità della prima quantità.
:::

::: proof
Le $n$ parti della seconda quantità sono uguali. Il rapporto è costante, quindi a parti uguali della seconda quantità corrispondono quantità uguali della prima. Queste $n$ quantità uguali insieme formano tutte le $a$ unità. Quindi ciascuna è $a$ diviso in $n$ parti uguali, cioè $a \div n$ unità.
:::

Per il rubinetto, i 3 minuti sono 3 parti uguali di 1 minuto. Quindi a ogni minuto corrispondono $12 \div 3 = 4$ litri. È quello che mostra la @fig:urt-tap. Grazie a questa proposizione, la sezione successiva può passare da 12 litri in 3 minuti a 4 litri in 1 minuto.

## Scrivere un rapporto tra grandezze

Per scrivere un rapporto tra grandezze a partire da una situazione, di' quali sono le due quantità, trova le loro unità e mantieni l'ordine del testo.

::: example ex:urt-write-rate (Una stampante)
Una stampante stampa 90 pagine in 3 minuti. Scrivi il rapporto e il numero di pagine in 1 minuto.

Passo 1. Di' quali sono le quantità e le loro unità. La prima quantità è il numero di pagine. La seconda è il tempo, in minuti.

Passo 2. Scrivi il rapporto nell'ordine del testo: 90 pagine per 3 minuti.

Passo 3. Dividi il tempo in parti di 1 minuto. I 3 minuti sono 3 parti uguali, quindi per la @prop:urt-steady a ogni minuto corrispondono $90 \div 3 = 30$ pagine.

Passo 4. Rispondi con le unità. La stampante stampa 30 pagine al minuto, oppure 30 pagine/min.
:::

A volte un tempo è dato in due unità, come 1 ora e 30 minuti. Prima di scrivere un rapporto, scrivi il tempo in una sola unità.

::: pitfall pit:urt-hours-minutes (1 ora e 30 minuti non è 1.3 ore)
Un treno percorre 120 km in 1 ora e 30 minuti. Leo scrive il tempo come 1.3 ore. È sbagliato, perché un'ora ha 60 minuti, non 100. 30 minuti sono $\tfrac{30}{60} = \tfrac{1}{2}$ di ora, quindi il tempo è 1.5 ore, oppure 90 minuti. Il rapporto è 120 km per 1.5 ore, oppure 120 km per 90 minuti. Prima di scrivere un tempo come decimale, trasforma i minuti in una frazione di ora.
:::

::: check chk:urt-rates
1. Quali di questi sono rapporti tra grandezze? (a) 3 tazze di farina per ogni 2 uova. (b) Un bastone di 40 cm e una corda di 3 m. (c) 25 litri d'acqua in 5 minuti.
2. Una pompa sposta 600 litri in 4 minuti a ritmo costante. Quanti litri sposta in 1 minuto?
3. Scrivi 2 ore e 15 minuti in ore, come decimale.
4. Un negozio vende 5 kg di patate per 20. Scrivi questo rapporto con la parola «per».
:::
