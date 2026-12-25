---
title: La formula dell'interesse
source: content/S9-ratio-and-rate/08-simple-interest/02-interest-formula.md
source_hash: "220960ef"
translator: agent
reviewed_by: ""
---

Mai lascia 2000 in banca per 4 anni al 5% all'anno. La banca le paga 100 ogni anno. In 4 anni le paga $4 \times 100 = 400$. Questo tipo di interesse ha un nome.

::: definition def:sint-simple (Interesse semplice) {lean="none: the name of a kind of interest; the proposition of this section states the formula"}
L'**interesse semplice** è l'interesse calcolato solo sul capitale. Ogni anno l'interesse è lo stesso: il tasso applicato al capitale.
:::

## Due passi

La @fig:sint-chain mostra i due passi. Prima calcola l'interesse per un anno. Poi moltiplica per il numero di anni.

::: figure fig:sint-chain {fig=s9-sint-chain width=1}
Interesse semplice in due passi. Il capitale, 2000, per $\tfrac{5}{100}$ fa 100, l'interesse per 1 anno. Questo per 4 fa 400, l'interesse per 4 anni.
:::

Se scrivi i due passi con le lettere, ottieni una formula. Sia $P$ il capitale, $r$ % il tasso per ogni anno e $t$ il tempo in anni.

::: proposition prop:sint-formula (Interesse semplice)
Un capitale $P$ è prestato a interesse semplice, al tasso dell'$r$ % all'anno, per $t$ anni. Allora l'interesse è
$$I = P \times \frac{r}{100} \times t.$$
Il montante, cioè capitale e interesse insieme, è $A = P + I$.
:::

::: proof
L'interesse per un anno è l'$r$ % di $P$, cioè $P \times \tfrac{r}{100}$ per la @prop:pct-of. L'interesse semplice è lo stesso ogni anno, quindi l'interesse per $t$ anni è $t$ volte quello: $P \times \tfrac{r}{100} \times t$. Alla fine, il debitore restituisce il capitale e l'interesse, quindi il montante è $P + I$.
:::

Per Mai: $I = 2000 \times \tfrac{5}{100} \times 4 = 400$, e $A = 2000 + 400 = 2400$, nell'ultima colonna della @fig:sint-opening.

::: example ex:sint-leo (Leo restituisce il prestito)
Leo prende in prestito 500 all'8% all'anno per 3 anni, con interesse semplice. Quanto restituisce in tutto?

L'interesse è $I = 500 \times \tfrac{8}{100} \times 3 = 40 \times 3 = 120$. Leo restituisce $A = 500 + 120 = 620$.
:::

::: example ex:sint-half-rate (Un tasso con la virgola)
Un'associazione mette da parte 4000 al 2.5% all'anno per 6 anni. Qual è l'interesse semplice?

L'interesse per un anno è $4000 \times \tfrac{2.5}{100} = 100$. Per 6 anni è $6 \times 100 = 600$.
:::

## Proporzionale al tempo e al capitale

La formula è un prodotto. Quindi se il tempo raddoppia e il resto resta uguale, l'interesse raddoppia. Se il capitale è 3 volte più grande, l'interesse è 3 volte più grande.

::: proposition prop:sint-proportional (L'interesse è proporzionale al tempo)
A capitale e tasso fissi, l'interesse semplice per $t$ anni è $k \times t$, dove $k = P \times \tfrac{r}{100}$ è l'interesse per un anno. Quindi gli interessi per due tempi qualsiasi stanno nello stesso [[ratio|rapporto]] dei tempi.
:::

::: proof
Per la @prop:sint-formula, $I = \left(P \times \tfrac{r}{100}\right) \times t = k \times t$. Per due tempi $t_1$ e $t_2$ gli interessi sono $k \times t_1$ e $k \times t_2$. Il loro rapporto $k \times t_1 : k \times t_2$ è il rapporto $t_1 : t_2$, perché un rapporto non cambia quando dividi entrambi i termini per $k$.
:::

Lo stesso ragionamento vale per il capitale, con $\tfrac{r}{100} \times t$ al posto di $k$, e per il tasso. Quindi una tabella dei rapporti o una [[double-number-line|doppia retta dei numeri]] permettono di calcolare l'interesse semplice, come nei Capitoli 2 e 5.

::: example ex:sint-table (Interesse da un caso noto)
Una somma produce 150 di interesse semplice in 2 anni. Quanto produce in 5 anni allo stesso tasso?

In 1 anno produce $150 \div 2 = 75$. In 5 anni produce $5 \times 75 = 375$.
:::

::: pitfall pit:sint-amount-or-interest (Interesse o montante?)
Un problema può chiedere l'interesse oppure il montante. Leo calcola l'interesse su 500 all'8% per 3 anni: 120. La domanda chiede quanto restituisce in tutto, e Leo risponde 120. Ma restituisce anche il capitale: $500 + 120 = 620$. Rileggi la domanda prima di dare la risposta.
:::

::: check chk:sint-formula
1. Calcola l'interesse semplice su 1500 al 4% all'anno per 5 anni, e il montante.
2. Un prestito di 2400 al 6% all'anno dura 2 anni. Quanto si restituisce in tutto?
3. 800 produce 96 di interesse semplice in 3 anni. Quanto produce in 7 anni allo stesso tasso?
:::
