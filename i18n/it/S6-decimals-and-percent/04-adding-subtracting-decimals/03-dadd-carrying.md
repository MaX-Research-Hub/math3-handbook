---
title: Il riporto attraverso la virgola
source: content/S6-decimals-and-percent/04-adding-subtracting-decimals/03-dadd-carrying.md
source_hash: "419c4a3e"
translator: agent
reviewed_by: ""
---

In S2 hai fatto il riporto quando una colonna aveva 10 o più: 10 unità formano 1 decina. I numeri decimali funzionano allo stesso modo. 10 centesimi formano 1 decimo, e 10 decimi formano 1 unità. Un riporto può andare dai centesimi ai decimi, e dai decimi attraverso la virgola alle unità.

## Dieci centesimi formano un decimo

Calcola $0.47 + 0.35$ su un quadrato da cento. Nella @fig:dadd-carry-square le prime 47 caselle sono colorate: 4 colonne intere e 7 caselle. Poi 35 caselle sono tratteggiate. Il tratteggio prosegue lungo le colonne, dopo le caselle colorate.

::: figure fig:dadd-carry-square {fig=s6-dadd-carry-square width=0.4}
Un quadrato da cento. Le prime 47 caselle sono colorate. Le 35 caselle successive sono tratteggiate. Insieme riempiono 8 colonne e altre 2 caselle.
:::

Conta le colonne intere e le caselle singole. Le 4 colonne colorate e le 3 colonne tratteggiate formano 7 colonne. Le 7 caselle singole colorate e le 5 caselle singole tratteggiate formano 12 caselle. Dieci di queste riempiono un'altra colonna, e restano 2 caselle. Quindi ci sono 8 colonne intere e 2 caselle: $0.47 + 0.35 = 0.82$.

La colonna intera che le 12 caselle formano è il riporto. Nel metodo in colonna, scriviamo 2 nei centesimi e riportiamo 1 nei decimi.

## Dieci decimi formano un'unità

Calcola $3.67 + 2.85$. La @fig:dadd-carry-steps mostra il calcolo posizione per posizione, da destra.

::: figure fig:dadd-carry-steps {fig=s6-dadd-carry-steps width=0.95}
3.67 + 2.85 in colonna, in tre passaggi. La posizione su cui si lavora è colorata. (a) I centesimi: $7 + 5 = 12$. Scrivi 2 e riporta 1 decimo. (b) I decimi: $1 + 6 + 8 = 15$. Scrivi 5 e riporta 1 unità. (c) Le unità: $1 + 3 + 2 = 6$.
:::

- *Centesimi.* $7 + 5 = 12$ centesimi. Questo è 1 decimo e 2 centesimi. Scrivi 2 e riporta 1 nella colonna dei decimi.
- *Decimi.* $1 + 6 + 8 = 15$ decimi. Questo è 1 unità e 5 decimi. Scrivi 5 e riporta 1 attraverso la virgola nella colonna delle unità.
- *Unità.* $1 + 3 + 2 = 6$ unità. Scrivi 6.

Metti la virgola del risultato sotto le altre virgole. Quindi $3.67 + 2.85 = 6.52$.

La virgola è un segno tra le unità e i decimi. Non è una colonna, e un riporto la attraversa come se non ci fosse. Infatti 10 decimi formano 1 unità, proprio come 10 unità formano 1 decina.

::: proposition prop:dadd-whole-numbers (Una somma di numeri decimali è una somma di numeri naturali)
Quando due numeri decimali hanno lo stesso numero di cifre dopo la virgola, la loro somma ha le cifre della somma dei due numeri naturali che si ottengono eliminando le virgole. Anche la somma ha lo stesso numero di cifre dopo la virgola.
:::

::: proof (Perché funziona)
Prendi due numeri con due cifre dopo la virgola, come 3.67 e 2.85. In centesimi sono $\frac{367}{100}$ e $\frac{285}{100}$. Per la @prop:dadd-same-place, la somma è $\frac{367 + 285}{100} = \frac{652}{100}$, che è 6.52. Il metodo in colonna somma 367 e 285 come numeri naturali, con gli stessi riporti. I numeri con una cifra o tre cifre dopo la virgola funzionano allo stesso modo, con decimi o millesimi.
:::

Quindi i riporti non richiedono una nuova regola. Riempi gli spazi vuoti con zeri in modo che i due numeri abbiano lo stesso numero di cifre dopo la virgola. Poi somma come con i numeri naturali e rimetti la virgola.

::: example ex:dadd-race (Due giri)
Ben fa un giro di pista in 58.75 secondi. Poi ne fa un secondo in 61.4 secondi. Per quanto tempo corre in tutto? Scrivi $58.75 + 61.40$. I centesimi: $5 + 0 = 5$. I decimi: $7 + 4 = 11$. Scrivi 1 e riporta 1. Le unità: $1 + 8 + 1 = 10$. Scrivi 0 e riporta 1. Le decine: $1 + 5 + 6 = 12$. Scrivi 12. Quindi Ben corre in tutto per 120.15 secondi.
:::

::: pitfall pit:dadd-carry-lost (Un riporto attraverso la virgola è facile da dimenticare)
Alcuni scrivono $3.67 + 2.85 = 5.52$. Riportano dai centesimi ai decimi, ma dimenticano il riporto dai decimi alle unità, perché la virgola è in mezzo. Una stima mostra l'errore. 3.67 è vicino a 4 e 2.85 è vicino a 3, quindi la somma deve essere vicina a 7. La somma 5.52 è troppo piccola.
:::

::: check chk:dadd-carrying
1. Calcola $0.58 + 0.34$. Disegna un quadrato da cento.
2. Calcola $4.76 + 3.48$ in colonna. Mostra i riporti.
3. Calcola $9.9 + 0.1$ e $0.99 + 0.01$.
:::
