---
title: Le parentesi per prime
source: content/S4-big-numbers/07-which-comes-first/02-ord-brackets.md
source_hash: "c6718180"
translator: agent
reviewed_by: ""
---

A volte vogliamo fare prima un'addizione. Allora serve un modo per dirlo: le parentesi.

## Perline sui fili

Kim fa 4 braccialetti. Ogni braccialetto ha 5 perline rosse e 3 perline bianche. Quante perline usa?

Ogni braccialetto ha $5 + 3 = 8$ perline, e i braccialetti sono 4. Quindi Kim usa $8 \times 4 = 32$ perline. Qui bisogna fare prima la somma $5 + 3$. Se scriviamo $5 + 3 \times 4$, la regola della @prop:ord-times-first dice che moltiplichiamo prima, e otteniamo 17. Questo è il numero sbagliato.

Allora mettiamo la somma tra parentesi: $(5 + 3) \times 4$. Le **parentesi** sono i due segni curvi ( e ). Tengono insieme una parte di un'espressione, e quella parte si calcola per prima:
$$(5 + 3) \times 4 = 8 \times 4 = 32.$$

La @fig:s4-ord-bracket-arrays (a) mostra le perline di Kim. Ogni riga è un braccialetto, con 5 gettoni pieni e 3 vuoti. La figura ha 4 righe da 8.

::: figure fig:s4-ord-bracket-arrays {fig=s4-ord-bracket-arrays width=1}
Le parentesi nelle figure. (a) 4 righe, ognuna con 5 gettoni pieni e 3 vuoti: $(5 + 3) \times 4 = 32$. (b) 3 righe, ognuna con 4 gettoni pieni e 5 vuoti: $3 \times (4 + 5) = 27$.
:::

Le parentesi possono stare all'inizio o alla fine dell'espressione. Nella @fig:s4-ord-bracket-arrays (b) ci sono 3 righe, e ogni riga ha 4 gettoni pieni e 5 vuoti. Ogni riga ha $4 + 5 = 9$, quindi la figura vale
$$3 \times (4 + 5) = 3 \times 9 = 27.$$
Senza parentesi, $3 \times 4 + 5 = 12 + 5 = 17$. Questo è un numero diverso, e racconta una storia diversa: 3 righe da 4, e poi altri 5.

::: example ex:ord-with-without (Con e senza parentesi)
Calcola il valore di ogni coppia. Confronta i due valori.

1. $2 \times 6 + 4$ e $2 \times (6 + 4)$
2. $20 - 8 + 2$ e $20 - (8 + 2)$
3. $24 \div 6 - 2$ e $24 \div (6 - 2)$

*Risposta.*

1. $2 \times 6 + 4 = 12 + 4 = 16$. Con le parentesi, $2 \times (6 + 4) = 2 \times 10 = 20$.
2. $20 - 8 + 2 = 12 + 2 = 14$. Con le parentesi, $20 - (8 + 2) = 20 - 10 = 10$.
3. $24 \div 6 - 2 = 4 - 2 = 2$. Con le parentesi, $24 \div (6 - 2) = 24 \div 4 = 6$.

In ogni coppia le parentesi cambiano il valore.
:::

## Un passo alla volta

Un'espressione lunga può avere parentesi e prodotti. Calcola prima le parentesi. Poi fai i prodotti e le divisioni. Poi le addizioni e le sottrazioni. La @fig:s4-ord-steps mostra i passi per $30 - (2 + 4) \times 3$. In ogni riga, il riquadro mostra la parte da calcolare subito dopo.

::: figure fig:s4-ord-steps {fig=s4-ord-steps width=0.65}
I passi di $30 - (2 + 4) \times 3$. In ogni riga il riquadro mostra la parte da calcolare subito dopo: prima le parentesi, poi il prodotto, poi la sottrazione. Il valore è 12.
:::

::: example ex:ord-long (Parentesi e un prodotto)
Calcola il valore di $(7 - 2) \times 4 + 6$ e di $50 - 3 \times (9 + 1)$.

*Risposta.* Prima le parentesi, poi il prodotto, poi la somma:
$$(7 - 2) \times 4 + 6 = 5 \times 4 + 6 = 20 + 6 = 26.$$
Nel secondo caso, prima le parentesi, poi il prodotto:
$$50 - 3 \times (9 + 1) = 50 - 3 \times 10 = 50 - 30 = 20.$$
:::

Le parentesi che non cambiano l'ordine non sono sbagliate. $5 + (3 \times 4)$ fa 17, come $5 + 3 \times 4$. Parentesi così possono aiutare chi legge.

::: pitfall pit:ord-lost-brackets (Tieni le parentesi finché non le hai calcolate)
Lan calcola $2 \times (6 + 4)$ così: $2 \times 6 + 4 = 12 + 4 = 16$. Ha tolto le parentesi prima di calcolare la somma che c'era dentro. Senza le parentesi, l'espressione ha un significato nuovo. Calcola prima quello che c'è dentro, $6 + 4 = 10$. Solo dopo togli le parentesi: $2 \times 10 = 20$.
:::

::: check chk:ord-brackets
1. Calcola il valore di $(6 + 4) \times 5$ e di $6 + 4 \times 5$.
2. Calcola il valore di $3 \times (4 + 5)$.
3. Metti le parentesi in $2 + 3 \times 4$ in modo che il valore sia 20.
:::
