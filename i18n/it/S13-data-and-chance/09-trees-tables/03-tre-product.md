---
title: La regola del prodotto
source: content/S13-data-and-chance/09-trees-tables/03-tre-product.md
source_hash: "72ed3298"
translator: agent
reviewed_by: ""
---

Un albero con 2 rami iniziali e 3 rami dopo ciascuno ha $2 \times 3 = 6$ percorsi. Una tabella con 6 righe e 6 colonne ha $6 \times 6 = 36$ celle. Possiamo contare gli esiti senza disegnare tutti i percorsi.

## Contare gli esiti di due fasi

::: theorem thm:tre-product (La regola del prodotto per il conteggio)
Supponiamo che la prima fase di un esperimento abbia $m$ risultati e che dopo ciascuno di essi la seconda fase abbia $n$ risultati. Allora l'esperimento ha $m \times n$ esiti.
:::

::: proof
Disegna il diagramma ad albero. Ha $m$ rami iniziali. Dopo ogni ramo iniziale ci sono $n$ rami di seconda fase, e con ciascuno di questi finisce un percorso. Quindi i percorsi si dividono in $m$ gruppi, uno per ogni ramo iniziale, con $n$ percorsi in ogni gruppo. Ogni percorso è un esito, e il numero dei percorsi è $n + n + \ldots + n$ con $m$ termini, cioè $m \times n$.
:::

Il numero $n$ deve essere lo stesso dopo ogni primo risultato, ma i risultati stessi possono cambiare. Estraendo senza reinserimento da un sacchetto con 3 gettoni, ci sono 3 primi risultati e 2 secondi risultati dopo ciascuno, quindi $3 \times 2 = 6$ esiti, come nella @fig:tre-bag.

::: example ex:tre-lock (Una serratura con una lettera e una cifra)
Una serratura si apre con un codice: una delle lettere A, B e C, poi una delle cifre da 0 a 9. Quanti codici ci sono? Leo ha dimenticato il codice e ne prova uno a caso. Trova la probabilità che la serratura si apra.

Passo 1. La prima fase ha $m = 3$ risultati, e dopo ciascuno di essi la seconda fase ha $n = 10$ risultati.

Passo 2. Per il @thm:tre-product ci sono $3 \times 10 = 30$ codici.

Passo 3. Uno dei 30 codici equiprobabili apre la serratura, quindi la probabilità è $\tfrac{1}{30}$.
:::

::: pitfall pit:tre-add-counts (Sommare o moltiplicare?)
Mai dice che la serratura ha $3 + 10 = 13$ codici. Ma ogni lettera può stare con ogni cifra: A0, A1, ..., A9 sono già 10 codici, e B e C danno ciascuno altri 10. I numeri di risultati delle fasi si moltiplicano, come righe per colonne.
:::

## Moltiplicare le probabilità

Quando le coppie di un esperimento in due fasi sono equiprobabili, la regola del prodotto dà anche la probabilità di «A nella prima fase, poi B nella seconda fase».

::: proposition prop:tre-multiply (Le probabilità di due fasi si moltiplicano)
Considera un esperimento in due fasi con $m$ risultati nella prima fase e $n$ nella seconda, e supponi che tutte le $m \times n$ coppie siano equiprobabili. Sia A un evento della prima fase e B un evento della seconda fase. Allora
$$P(\text{A, poi B}) = P(\text{A}) \times P(\text{B}).$$
:::

::: proof
Supponiamo che A contenga $a$ degli $m$ risultati della prima fase, e che B contenga $b$ degli $n$ risultati della seconda. Le coppie con il primo risultato in A e il secondo in B formano un esperimento in due fasi con $a$ e poi $b$ risultati. Per il @thm:tre-product ci sono $a \times b$ di queste coppie tra le $m \times n$ coppie equiprobabili. Quindi $P(\text{A, poi B}) = \tfrac{a \times b}{m \times n} = \tfrac{a}{m} \times \tfrac{b}{n} = P(\text{A}) \times P(\text{B})$.
:::

Alla fiera della scuola, $P(\text{testa, poi rosso}) = \tfrac{1}{2} \times \tfrac{1}{3} = \tfrac{1}{6}$, come mostra la tabella della @fig:tre-opening. Con due dadi, $P(\text{due 6}) = \tfrac{1}{6} \times \tfrac{1}{6} = \tfrac{1}{36}$ e $P(\text{due numeri pari}) = \tfrac{1}{2} \times \tfrac{1}{2} = \tfrac{1}{4}$.

La regola spiega anche la simulazione dei rigori di Leo nel Capitolo 8. La @fig:tre-penalties mostra l'albero dei due rigori, con le coppie di cifre da 00 a 99 che danno ogni percorso.

::: figure fig:tre-penalties {fig=s13-tre-penalties width=0.9}
Due rigori: ognuno è un gol G con probabilità 0.7 o un errore E con probabilità 0.3. Un gol è una delle 7 cifre da 0 a 6. Alla fine dei rami c'è il numero di coppie di cifre: 49 per GG, 21 per GE, 21 per EG e 9 per EE, 100 in tutto.
:::

::: example ex:tre-two-goals (Due gol)
Le 100 coppie di cifre sono equiprobabili. Un gol è una delle 7 cifre, quindi GG è una delle $7 \times 7 = 49$ coppie, e $P(\text{GG}) = \tfrac{49}{100} = 0.7 \times 0.7 = 0.49$. Esattamente un gol è GE o EG, con $21 + 21 = 42$ coppie, quindi la sua probabilità è 0.42. Verifica: $0.49 + 0.42 + 0.09 = 1$.
:::

::: example ex:tre-no-multiply (Un controesempio: senza reinserimento)
In un sacchetto ci sono 2 gettoni rossi e 1 gettone blu, e Mai prende due gettoni senza reinserimento. Leo moltiplica: $P(\text{rosso}) \times P(\text{rosso}) = \tfrac{2}{3} \times \tfrac{2}{3} = \tfrac{4}{9}$. Ma nell'@ex:tre-bag abbiamo trovato $\tfrac{1}{3}$. La @prop:tre-multiply non si applica, perché la seconda fase dipende dalla prima. Dopo un gettone rosso, solo 1 dei 2 gettoni rimasti è rosso.
:::

::: check chk:tre-product
1. Un bar offre 4 panini e 3 bevande. In quanti modi si possono scegliere un panino e una bevanda?
2. Trova la probabilità di ottenere testa e poi un 5, con una moneta e un dado.
3. Leo segna un rigore con probabilità 0.7. Trova la probabilità che sbagli due rigori.
4. Una ruota ha 5 parti uguali, 2 delle quali rosse. Si fa girare due volte. Trova la probabilità che esca rosso tutte e due le volte.
:::
