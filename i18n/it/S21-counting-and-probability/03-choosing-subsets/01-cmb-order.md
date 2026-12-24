---
title: "L'ordine conta?"
source: content/S21-counting-and-probability/03-choosing-subsets/01-cmb-order.md
source_hash: "3c6e8431"
translator: agent
reviewed_by: ""
---

Nei due club dell'inizio del capitolo, il risultato è sempre formato da tre soci. La differenza è l'ordine. Un comitato $\{A, B, C\}$ è lo stesso comitato di $\{C, A, B\}$. Ma «presidente $A$, segretario $B$, tesoriere $C$» non è lo stesso risultato di «presidente $C$, segretario $A$, tesoriere $B$».

## Il criterio

Prima di contare, applica questo criterio.

1. Scrivi uno degli oggetti che stai contando.
2. Scrivi un secondo oggetto con gli stessi elementi in un ordine diverso.
3. Chiediti: sono lo stesso oggetto, oppure due oggetti diversi?

Se sono due oggetti diversi, l'ordine conta e stai contando elenchi, come nel Capitolo 2. Se sono lo stesso oggetto, l'ordine non conta e stai contando insiemi. Questo capitolo conta gli insiemi.

::: example ex:cmb-test (Sei conteggi)
Applica il criterio a ogni conteggio.

| Conteggio | Due oggetti con gli stessi elementi | Stesso oggetto? | L'ordine conta? |
| --- | --- | --- | --- |
| mani di 5 carte | le stesse 5 carte, raccolte in un ordine diverso | sì | no |
| codici di 4 cifre | 1234 e 4321 | no | sì |
| pizze con 3 ingredienti | prosciutto, olive, funghi e funghi, prosciutto, olive | sì | no |
| medaglie in una gara di 8 | oro ad Ana, argento a Bo, e viceversa | no | sì |
| squadre di 5 tra 12 giocatori | gli stessi 5 giocatori, elencati in un ordine diverso | sì | no |
| parole di 4 lettere | STOP e POTS | no | sì |
:::

Il criterio riguarda gli oggetti, non il modo in cui li scegli. Puoi prendere le carte di una mano una dopo l'altra, ma alla fine la mano è lo stesso insieme di carte.

::: example ex:cmb-pairs (Strette di mano)
Sei persone si incontrano e ciascuna stringe la mano a tutte le altre una volta sola. Quante strette di mano ci sono?

Applica il criterio. La stretta di mano di Ana con Bo è la stessa stretta di mano di Bo con Ana. Quindi l'ordine non conta. Contiamo prima gli elenchi: la prima persona ha 6 opzioni, e la seconda 5. Questo dà $6 \cdot 5 = 30$ elenchi. Ogni stretta di mano compare due volte, quindi ci sono $\frac{30}{2} = 15$ strette di mano.
:::

::: pitfall pit:cmb-lock (La «combinazione» di una cassaforte)
Il codice di 3 numeri di una cassaforte si chiama spesso «combinazione». Ma se il codice è 4, 17, 25, la cassaforte non si apre con 25, 17, 4. L'ordine conta, quindi i codici sono elenchi, non combinazioni nel senso di questo capitolo. Applica il criterio agli oggetti e non fidarti del nome.
:::

::: check chk:cmb-order
Applica il criterio. L'ordine conta?

1. Una classe sceglie 4 studenti per pulire l'aula.
2. Una classe sceglie un capitano e un vicecapitano.
3. Uno studente risponde a 3 delle 5 domande di una verifica.
4. Una famiglia stabilisce l'ordine di 3 visite ad amici.
:::
