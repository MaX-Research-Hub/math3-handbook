---
title: Le proprietà dell'addizione
source: content/S10-integers-and-rational-numbers/03-adding-integers/04-laws-of-adding.md
source_hash: "edcc102f"
translator: agent
reviewed_by: ""
---

Leo controlla il suo conto in banca per una settimana. Lunedì riceve 12 per aver aiutato un vicino. Martedì paga 5 per un libro, e mercoledì 8 per un biglietto. Giovedì un amico gli restituisce 3, e venerdì paga 6 per il pranzo. Ha iniziato la settimana a 0. A quanto è adesso il suo conto? Potrebbe sommare i numeri uno alla volta. C'è un modo più veloce?

## L'ordine e il raggruppamento non contano

Per i numeri maggiori o uguali a 0 conosci due proprietà dell'addizione. La proprietà commutativa dice che $a + b = b + a$: l'ordine non conta. La proprietà associativa dice che $(a + b) + c = a + (b + c)$: il raggruppamento non conta. Queste proprietà valgono ancora quando alcuni numeri sono negativi? La @fig:iad-swap controlla la prima con $-2 + 5$ e $5 + (-2)$.

::: figure fig:iad-swap {fig=s10-iad-swap width=1}
L'ordine dell'addizione. (a) Partendo da 0, lo spostamento $-2$ e poi lo spostamento $+5$ arriva a 3. (b) Partendo da 0, lo spostamento $+5$ e poi lo spostamento $-2$ arriva ancora a 3. Quindi $-2 + 5 = 5 + (-2)$.
:::

::: proposition prop:iad-laws (Le proprietà dell'addizione per tutti i numeri)
Per tutti i numeri $a$, $b$ e $c$, positivi, negativi o uguali a 0:

1. $a + b = b + a$ (proprietà commutativa);
2. $(a + b) + c = a + (b + c)$ (proprietà associativa);
3. $a + 0 = a$.
:::

::: proof
Pensa ai numeri interi come a gruppi di gettoni. La somma $a + b$ è il gruppo che ottieni quando metti insieme i gettoni di $a$ e i gettoni di $b$. Unire $b$ ad $a$ dà lo stesso mucchio che unire $a$ a $b$. Quindi $a + b = b + a$. Con tre numeri, metti insieme tre gruppi. Non conta quali due unisci prima, perché il mucchio finale ha gli stessi gettoni. Quindi $(a + b) + c = a + (b + c)$. Aggiungere 0 significa non aggiungere nessun gettone, quindi $a + 0 = a$. Per le frazioni e i numeri decimali, usiamo gli spostamenti: l'arrivo di una catena di spostamenti dipende solo da quanto vai a destra e a sinistra in tutto.
:::

Le proprietà dicono che una somma di molti numeri ha un solo valore, qualunque siano l'ordine e il raggruppamento. Quindi possiamo scrivere $-2 + 5 + (-4)$ senza parentesi di raggruppamento, e possiamo sommare i numeri in qualsiasi ordine.

::: example ex:iad-laws (Usare le proprietà per sommare in fretta)
1. $-37 + 59 + 37$. Metti insieme gli opposti: $-37 + 37 = 0$. Quindi la somma è $0 + 59 = 59$.
2. $-6 + 13 + (-4)$. Metti insieme i numeri negativi: $-6 + (-4) = -10$. Poi $-10 + 13 = 3$.
3. $2.5 + (-7) + 7.5$. Metti insieme $2.5$ e $7.5$: $10$. Poi $10 + (-7) = 3$.
:::

::: example ex:iad-laws-non (Un controesempio)
Leo scambia i numeri di $8 + (-3)$ e scrive $3 + (-8)$. Questa non è la stessa somma: $8 + (-3) = 5$, ma $3 + (-8) = -5$. Ha spostato il segno meno da un numero all'altro. Un segno appartiene al suo numero. Quando cambi l'ordine, ogni numero tiene il suo segno: $8 + (-3) = -3 + 8$.
:::

## Raccogliere i numeri positivi e quelli negativi

Le proprietà danno un metodo veloce per una somma lunga. Raccogli tutti i numeri positivi, raccogli tutti i numeri negativi, somma ogni gruppo e poi somma i due risultati. La @fig:iad-chain mostra la settimana di Leo come una catena di spostamenti da 0.

::: figure fig:iad-chain {fig=s10-iad-chain width=1}
Il conto di Leo per una settimana, come spostamenti da 0, impilati dal basso verso l'alto: $+12$, $-5$, $-8$, $+3$ e $-6$. L'ultimo spostamento arriva a $-4$.
:::

::: example ex:iad-collect (Una settimana di spese)
Calcola $12 + (-5) + (-8) + 3 + (-6)$.

Passo 1. Raccogli i numeri positivi. $12 + 3 = 15$.

Passo 2. Raccogli i numeri negativi. $-5 + (-8) + (-6) = -19$, con la regola per lo stesso segno.

Passo 3. Somma i due risultati. $15 + (-19)$ ha segni diversi. $19 - 15 = 4$, e $-19$ ha il valore assoluto maggiore. Quindi la somma è $-4$.

Passo 4. Rispondi alla domanda. Il conto di Leo è a $-4$: deve 4. La @fig:iad-chain mostra lo stesso arrivo.
:::

Con questo metodo un solo passo richiede la regola per i segni diversi. In ogni gruppo i numeri hanno lo stesso segno, e sono facili da sommare.

::: example ex:iad-scores (Punti in un quiz)
In un quiz, una risposta giusta vale $+4$, una risposta sbagliata vale $-1$ e nessuna risposta vale 0. Le risposte di Mai valgono $4$, $-1$, $4$, $0$, $-1$, $-1$, $4$, $-1$. I suoi punti positivi danno $4 + 4 + 4 = 12$. I suoi punti negativi danno $-1 + (-1) + (-1) + (-1) = -4$. Il suo totale è $12 + (-4) = 8$.
:::

::: pitfall pit:iad-lose-sign (Ogni numero mantiene il suo segno)
Quando riordini una somma lunga, copia ogni numero con il suo segno. Può aiutarti cerchiare prima i numeri negativi, e poi barrare ogni numero quando lo metti in un gruppo. Alla fine conta i numeri nei tuoi gruppi: devono essere tanti quanti i numeri della somma.
:::

::: check chk:iad-laws-of-adding
1. Calcola $-45 + 18 + 45$ a mente.
2. Calcola $-3 + 8 + (-7) + 2 + (-5)$ raccogliendo i numeri positivi e quelli negativi.
3. Un ascensore parte dal piano 0. Si sposta di $+6$, $-4$, $-5$, $+2$ e $-3$ piani. Dove arriva?
4. $-9 + 4$ è uguale a $4 + (-9)$? È uguale a $9 + (-4)$? Spiega.
:::
