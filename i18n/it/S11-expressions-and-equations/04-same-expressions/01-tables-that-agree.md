---
title: Tabelle che coincidono
source: content/S11-expressions-and-equations/04-same-expressions/01-tables-that-agree.md
source_hash: "fa83fd88"
translator: agent
reviewed_by: ""
---

La macchina A calcola $2(x + 3)$ e la macchina B calcola $2x + 6$. Una prima prova è cambiare più volte l'ingresso. La @fig:sam-machine-table mette le tre macchine dell'inizio del capitolo in un'unica [[table-of-values|tabella dei valori]].

::: figure fig:sam-machine-table {fig=s11-sam-machine-table width=0.75}
I valori di $2(x + 3)$, $2x + 6$ e $2x + 3$ per sette ingressi. Le due righe colorate coincidono in ogni colonna. L'ultima riga è diversa in ogni colonna.
:::

Le righe di A e B coincidono per tutti e sette gli ingressi. Questo è un buon indizio, ma non è una dimostrazione, perché i numeri sono più di quanti una tabella possa contenere. Il motivo sta nella [[distributive-law|proprietà distributiva]]. La macchina A fa due copie di $x + 3$. La @fig:sam-tiles mostra le due copie con le tessere algebriche e poi dispone le stesse tessere in ordine.

::: figure fig:sam-tiles {fig=s11-sam-tiles width=0.75}
(a) Due copie di $x + 3$. (b) Le stesse tessere ordinate: 2 tessere lunghe e 6 tessere unità. Nessuna tessera viene aggiunta o tolta, quindi i totali sono uguali per ogni lunghezza $x$.
:::

La figura non usa la lunghezza della tessera lunga. Quindi $2(x + 3)$ e $2x + 6$ hanno lo stesso valore per ogni numero $x$. Diamo un nome a questa proprietà.

::: definition def:sam-equivalent (Espressioni equivalenti)
Due espressioni sono **equivalenti** se hanno lo stesso valore per ogni numero che sostituisci alla lettera. Se le espressioni hanno più di una lettera, devono avere lo stesso valore per ogni scelta di numeri per le lettere.
:::

::: lean def:sam-equivalent
:::

Scriviamo $2(x + 3) = 2x + 6$ intendendo che i due membri sono equivalenti. Una frase con «$=$» tra due espressioni equivalenti è vera per ogni numero. Il Capitolo 5 usa «$=$» in un altro modo, per un'equazione che è vera solo per alcuni numeri. Le parole intorno alla frase ti dicono quale dei due significati ha il segno.

::: example ex:sam-equivalent-pairs (Espressioni equivalenti)
Ogni coppia è equivalente. Il motivo è una proprietà dei numeri o il significato di una forma abbreviata.

- $x + x$ e $2x$: due copie di $x$ sono $2$ volte $x$.
- $3(a + b)$ e $3a + 3b$: la proprietà distributiva, per ogni $a$ e ogni $b$.
- $x \cdot x$ e $x^2$: la forma abbreviata $x^2$ significa $x \cdot x$.
- $x + 1$ e $1 + x$: l'ordine dei termini di una somma non cambia la somma.
:::

::: example ex:sam-not-equivalent (Non equivalenti)
Le espressioni $2(x + 3)$ e $2x + 3$ non sono equivalenti. Per $x = 0$ la prima vale $6$ e la seconda vale $3$. Nella @fig:sam-machine-table differiscono in ogni colonna. La macchina C dimentica di raddoppiare il 3.
:::

Una tabella può dirti che due espressioni non sono equivalenti: basta una colonna in cui i valori differiscono. Una tabella non può dirti che due espressioni sono equivalenti. Il riquadro «Attenzione» qui sotto mostra perché.

::: pitfall pit:sam-table-not-proof (Una tabella che coincide non è una dimostrazione)
Confronta $x$ e $x + x(x - 1)(x - 2)(x - 3)$. Per $x = 0, 1, 2, 3$ una delle parentesi è zero, quindi il prodotto è zero e i due valori coincidono. Per $x = 4$ la prima espressione vale $4$ e la seconda vale $4 + 4 \cdot 3 \cdot 2 \cdot 1 = 28$. Quattro colonne che coincidono non hanno dimostrato nulla. Una tabella che coincide è un motivo per cercare una dimostrazione, non una dimostrazione.
:::

::: check chk:sam-agree
1. Costruisci una tabella di $3(x - 2)$ e $3x - 6$ per $x = 0, 1, 2, 3$. Le righe coincidono?
2. $x + x + x$ e $x^3$ sono equivalenti? Spiega perché.
3. Due espressioni coincidono per $x = 1, 2, \ldots, 10$. Puoi dire che sono equivalenti?
:::
