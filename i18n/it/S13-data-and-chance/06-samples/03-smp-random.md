---
title: Campioni casuali
source: content/S13-data-and-chance/06-samples/03-smp-random.md
source_hash: "168be7a5"
translator: agent
reviewed_by: ""
---

Come deve scegliere Mai i suoi 40 alunni? Qualsiasi metodo che avvantaggia alcuni alunni è distorto. Quindi usa un metodo che non avvantaggia nessuno: lascia scegliere al caso.

## Scegliere con il caso

::: definition def:smp-random (Campione casuale) {lean="none: the school description of a random sample by a fair draw in which every group of the same size has the same chance, before probability is defined"}
Un **campione casuale** di $n$ membri è scelto con un metodo che dà a ogni gruppo di $n$ membri della popolazione la stessa probabilità di essere il campione. Un metodo è scrivere ogni nome su una carta uguale, mescolare bene le carte in una scatola ed estrarre $n$ carte senza guardare.
:::

Il Capitolo 7 dice esattamente che cosa significa «la stessa probabilità». Per ora il nostro modello è un'estrazione onesta da una scatola.

Per 600 alunni ci vuole molto a preparare le carte. Allora Mai assegna a ogni alunno un numero da 001 a 600 e usa cifre casuali. Una tabella di cifre casuali elenca cifre generate con un metodo casuale, come una ruota della fortuna equilibrata con dieci settori. Anche una calcolatrice o un computer possono generare numeri casuali. La @fig:smp-digits mostra una parte di una tabella di cifre casuali, letta a gruppi di tre.

::: figure fig:smp-digits {fig=s13-smp-digits width=0.85}
Una tabella di numeri casuali di tre cifre. Leggendo lungo le righe, i numeri in ombra sono i primi 10 numeri da 001 a 600 che non sono già usciti.
:::

::: example ex:smp-digits (Scegliere 10 alunni su 600)
Usa la @fig:smp-digits per scegliere un campione casuale di 10 alunni tra i 600.

Passo 1. Assegna a ogni alunno un numero da 001 a 600, per esempio nell'ordine dell'elenco della scuola.

Passo 2. Leggi la tabella lungo le righe, tre cifre alla volta: 482, 917, 056, 733, 482, 260, e così via.

Passo 3. Tieni un numero quando è da 001 a 600 e non è già uscito. Salta 917 e 733, che sono troppo grandi, e salta il secondo 482. Più avanti, salta 000.

Passo 4. I primi 10 numeri tenuti sono 482, 056, 260, 391, 004, 127, 573, 238, 341 e 519. Gli alunni con questi numeri sono il campione.
:::

::: example ex:smp-not-random (Un controesempio: chi incontra Ben)
Ben attraversa il cortile durante la ricreazione e ferma 40 alunni che incontra. Dice di averli scelti «a caso». Ma gli alunni in biblioteca, in aula o a casa ammalati non possono mai essere scelti, e Ben potrebbe fermare gli alunni che gli sembrano simpatici. Scegliere senza un piano non dà un campione casuale. Un campione casuale richiede un metodo basato sul caso, come le carte o le cifre casuali.
:::

## Stime da un campione casuale

Con un campione casuale, la frazione nel campione è una buona stima della frazione nella popolazione, e la media del campione è una buona stima della media della popolazione. La stima non è certa, ma non pende da una parte. E la stima di un conteggio non contraddice mai i fatti certi della @prop:smp-sure.

::: proposition prop:smp-estimate (La stima sta nei limiti certi)
Una popolazione ha $N$ membri e un campione di $n$ di essi ha $a$ membri con una certa proprietà. Allora la stima $\dfrac{a}{n} \times N$ sta tra $a$ e $N - n + a$.
:::

::: proof
Poiché $N \geq n$, si ha $\dfrac{a}{n} \times N \geq \dfrac{a}{n} \times n = a$. Per l'altro limite,
$$
(N - n + a) - \frac{a}{n} \times N = (N - n) - \frac{a}{n} \times (N - n) = (N - n) \times \left(1 - \frac{a}{n}\right).
$$
Entrambi i fattori sono almeno 0, poiché $N \geq n$ e $a \leq n$. Quindi la stima è al massimo $N - n + a$.
:::

Per esempio, il campione casuale di 40 alunni di Mai ha un tempo medio di lettura di 72 minuti, e 6 su 40 vengono in bicicletta. Mai dice alla preside: «Stimiamo che gli alunni leggano circa 72 minuti a settimana e che circa 90 dei 600 alunni vengano in bicicletta.»

::: pitfall pit:smp-random-exact (Un campione casuale non dà la risposta esatta)
L'amica di Mai dice: «Il tuo campione era casuale, quindi 90 è il numero vero di ciclisti.» È sbagliato. Un campione casuale non favorisce nessuno, ma può comunque essere sfortunato. Un altro campione casuale di 40 alunni darebbe una stima diversa. La sezione seguente mostra quanto variano le stime da un campione casuale.
:::

::: check chk:smp-random
1. Descrivi come scegliere un campione casuale di 5 alunni in una classe di 30 con le carte.
2. Usa la @fig:smp-digits, dall'inizio della terza riga, per scegliere 3 alunni tra i 600.
3. In un campione casuale di 50 alunni tra i 1200 di una scuola, 9 giocano a scacchi. Stima il numero di giocatori di scacchi nella scuola.
4. Leo sceglie un nome ogni dieci dall'elenco alfabetico degli alunni. Due alunni vicini nell'elenco possono essere entrambi nel suo campione? È un campione casuale secondo la nostra definizione?
:::
