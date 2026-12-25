---
title: Passare per l'unità
source: content/S9-ratio-and-rate/03-unit-rates/04-unitary-method.md
source_hash: "47d32e50"
translator: agent
reviewed_by: ""
---

La sorella di Mai lavora in un panificio. Il sabato lavora 5 ore e guadagna 60. La domenica lavora 8 ore con la stessa paga oraria. Quanto guadagna la domenica? Il problema non dice la paga per 8 ore. Ma la paga per 1 ora collega i due giorni. La @fig:urt-to-one mostra le ore e la paga su due rette dei numeri, una sopra l'altra.

::: figure fig:urt-to-one {fig=s9-urt-to-one width=1}
Ore e paga su una doppia retta dei numeri. La paga è 60 per 5 ore. Torna a 1 ora e la paga è 12. Poi vai a 8 ore e la paga è 96.
:::

Da 5 ore per 60, dividi per 5: 1 ora per 12. Da 1 ora per 12, moltiplica per 8: 8 ore per 96. La sorella di Mai guadagna 96 la domenica. Il Capitolo 5 spiega per bene le doppie rette dei numeri. Qui ne usiamo una solo per mostrare il passaggio per 1.

## Il metodo

::: definition def:urt-unitary-method (Metodo di riduzione all'unità) {lean="none: school language for a way to solve a problem with a steady rate, not a statement"}
Il **metodo di riduzione all'unità** risolve in due passi un problema con un rapporto costante. Prima trovi la quantità per 1 unità, con la divisione. Poi trovi la quantità per le unità che vuoi, con la moltiplicazione.
:::

Il primo passo trova il valore unitario, come nella @sec:unit-rate. Il secondo passo usa la @prop:urt-times-amount. Quindi il metodo è corretto per ogni rapporto costante.

::: proposition prop:urt-unitary (Il metodo di riduzione all'unità dà la quantità giusta)
Un rapporto costante ha $a$ unità della prima quantità per $b$ unità della seconda. Allora $n$ unità della seconda quantità corrispondono a $(a \div b) \times n$ unità della prima quantità.
:::

::: proof
Dividiamo le $b$ unità in $b$ parti di 1 unità. Per la @prop:urt-steady, ogni parte di 1 unità corrisponde a $a \div b$ unità della prima quantità. Questo è il valore unitario. Ora $n$ unità della seconda quantità sono $n$ gruppi di 1 unità. Per la @prop:urt-times-amount, corrispondono a $n$ gruppi di $a \div b$, cioè $(a \div b) \times n$.
:::

## Il metodo in una tabella

Una tabella dei rapporti mostra i due passi in ordine. Scrivi il rapporto nella prima colonna, il valore unitario nella seconda colonna e la risposta nella terza. La @fig:urt-paint-table mostra una tabella per la vernice.

::: figure fig:urt-paint-table {fig=s9-urt-paint-table width=1}
4 L di vernice coprono 30 m$^2$ di muro. Dividi per 4: 1 L copre 7.5 m$^2$. Poi moltiplica per 10: 10 L coprono 75 m$^2$.
:::

::: example ex:urt-paint (Vernice per un muro)
4 L di vernice coprono 30 m$^2$ di muro. Quanta superficie coprono 10 L?

Passo 1. Scrivi il rapporto nella tabella, come nella @fig:urt-paint-table: 4 L e 30 m$^2$.

Passo 2. Vai all'unità. Dividi entrambi i numeri per 4: 1 L copre $30 \div 4 = 7.5$ m$^2$.

Passo 3. Vai alla quantità che vuoi. Moltiplica entrambi i numeri per 10: 10 L coprono $7.5 \times 10 = 75$ m$^2$.

Passo 4. Controlla: 10 L sono 2.5 volte 4 L, e $30 \times 2.5 = 75$. La risposta è 75 m$^2$.
:::

Non sempre devi arrivare proprio a 1. Un passo intermedio comodo può andare bene. Un'auto consuma 6 L di carburante ogni 100 km. Quanto carburante consuma per 350 km? I numeri 100 e 350 si dividono entrambi per 50, quindi vai prima a 50 km, come nella @fig:urt-fuel.

::: figure fig:urt-fuel {fig=s9-urt-fuel width=1}
Un'auto consuma 6 L ogni 100 km. Dividi per 2: 3 L per 50 km. Poi moltiplica per 7: 21 L per 350 km.
:::

Da 100 km per 6 L, dividi per 2: 50 km per 3 L. Da 50 km per 3 L, moltiplica per 7: 350 km per 21 L. L'auto consuma 21 L. Se invece vai a 1 km, ottieni $6 \div 100 = 0.06$ L al chilometro e $0.06 \times 350 = 21$ L. La risposta è la stessa, ma il numero intermedio è un decimale piccolo. Un passo intermedio comodo rende il calcolo più facile.

## Rapporti nella vita di tutti i giorni

Il metodo di riduzione all'unità funziona per ogni rapporto costante. Ecco alcuni rapporti che puoi incontrare ogni giorno.

::: example ex:urt-daily (Rapporti nella vita di tutti i giorni)
- Paga oraria. Un lavoratore guadagna 15 all'ora. Per 6 ore la paga è $6 \times 15 = 90$.
- Consumo di carburante. Un autobus consuma 30 L ogni 100 km. Per 250 km consuma $30 \div 100 \times 250 = 75$ L.
- Velocità di scrittura. Leo scrive 32 parole al minuto. In 5 minuti scrive $5 \times 32 = 160$ parole.
- Battiti cardiaci. Un cuore batte 18 volte in 15 secondi. Sono $18 \div 15 = 1.2$ battiti al secondo, quindi $60 \times 1.2 = 72$ battiti al minuto.
- Portata. Un tubo d'acqua dà 12 L al minuto. Una piscina di 900 L si riempie in $900 \div 12 = 75$ minuti.
:::

Anche una velocità, come 60 km all'ora, è un rapporto di questo tipo. Il Capitolo 4 parla di velocità, distanza e tempo, e usa gli stessi due passi.

## Quando il metodo non funziona

Il metodo richiede un rapporto costante. Alcuni prezzi non sono costanti: hanno una parte fissa e una parte che cresce. La @fig:urt-taxi mostra il prezzo di una corsa in taxi.

::: figure fig:urt-taxi {fig=s9-urt-taxi width=1}
Un taxi ha una quota fissa di 3 e poi costa 2 per ogni chilometro. Una corsa di 3 km costa 9, ma una corsa di 6 km costa 15, non $2 \times 9 = 18$.
:::

::: pitfall pit:urt-not-steady (Un rapporto che non è costante)
Una corsa in taxi di 3 km costa 9. Leo dice che una corsa di 6 km costa $2 \times 9 = 18$. Ma il taxi ha una quota fissa di 3 alla partenza, e poi costa 2 per ogni chilometro, come nella @fig:urt-taxi. Una corsa di 6 km costa $3 + 6 \times 2 = 15$. Il prezzo del taxi non è un rapporto costante: raddoppiare la distanza non raddoppia il prezzo. Prima di usare il metodo di riduzione all'unità, chiediti: ogni unità corrisponde alla stessa quantità?
:::

Ci sono altre situazioni così. Una confezione di 10 penne può costare meno di 10 penne comprate una alla volta. Un'offerta per il telefono può avere un canone fisso ogni mese. Ogni volta, trova prima la parte fissa, oppure non usare un rapporto.

::: check chk:urt-unitary
1. 6 m di stoffa costano 48. Usa il metodo di riduzione all'unità per trovare il prezzo di 11 m.
2. Una macchina riempie 450 bottiglie in 9 minuti. Quante bottiglie riempie in 20 minuti?
3. Un'auto consuma 8 L ogni 100 km. Quanto carburante consuma per 225 km?
4. Una palestra costa 20 per l'iscrizione e 5 per ogni ingresso. Puoi usare il metodo di riduzione all'unità per trovare il prezzo di 10 ingressi a partire dal prezzo di 2 ingressi?
:::
