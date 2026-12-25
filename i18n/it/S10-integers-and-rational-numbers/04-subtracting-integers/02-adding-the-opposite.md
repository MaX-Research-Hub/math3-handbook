---
title: Aggiungere l'opposto
source: content/S10-integers-and-rational-numbers/04-subtracting-integers/02-adding-the-opposite.md
source_hash: "9742265f"
translator: agent
reviewed_by: ""
---

Gli spostamenti sulla retta dei numeri funzionano bene per numeri piccoli. Ma quanto fa $-348 - 275$? Contare unità su una retta è lento. Nel Capitolo 3 hai imparato regole veloci per sommare. In questa sezione dimostri una regola che trasforma ogni sottrazione in un'addizione. Poi al resto pensano le regole dell'addizione.

## Due strade verso lo stesso punto

Guarda $3 - 5$ e $3 + (-5)$. La prima è lo spostamento da 5 a 3, che va di 2 unità a sinistra, quindi $3 - 5 = -2$. La seconda parte da 3 e si sposta di 5 unità a sinistra, e arriva a $-2$. La @fig:isb-same-move mostra i due casi. I risultati sono gli stessi.

::: figure fig:isb-same-move {fig=s10-isb-same-move width=1}
(a) $3 - 5$ è lo spostamento da 5 a 3, che è $-2$. (b) $3 + (-5)$ parte da 3 e si sposta di 5 unità a sinistra, fino a $-2$. Quindi $3 - 5 = 3 + (-5)$.
:::

Lo stesso succede con altri numeri. La tabella confronta alcune differenze con alcune somme.

| Differenza | Somma | Valore |
| --- | --- | --- |
| $8 - 3$ | $8 + (-3)$ | $5$ |
| $2 - 6$ | $2 + (-6)$ | $-4$ |
| $-1 - 4$ | $-1 + (-4)$ | $-5$ |
| $-7 - (-2)$ | $-7 + 2$ | $-5$ |

In ogni riga, la somma aggiunge l'[[opposite-number|opposto]] del numero dopo il segno meno. Una tabella mostra uno schema, ma non dimostra che lo schema vale per tutti i numeri. La dimostrazione arriva ora.

::: theorem thm:isb-add-opposite (Sottrarre è aggiungere l'opposto)
Per due numeri qualsiasi $a$ e $b$,
$$a - b = a + (-b).$$
:::

::: proof
Per definizione, $a - b$ è il numero che sommi a $b$ per ottenere $a$. Dobbiamo quindi mostrare che $a + (-b)$ è proprio quel numero, cioè che $b$ più $a + (-b)$ dà $a$. Per le proprietà commutativa e associativa possiamo cambiare l'ordine e i raggruppamenti in una somma. Quindi $b + (a + (-b)) = a + (b + (-b))$. Un numero più il suo opposto fa 0, come nel Capitolo 3, quindi il risultato è $a + 0 = a$. Inoltre c'è un solo spostamento da $b$ ad $a$, quindi un solo numero sommato a $b$ dà $a$. Quel numero è $a - b$, ed è anche $a + (-b)$.
:::

## Sottrarre con i gettoni

Anche i gettoni mostrano la stessa regola. Per trovare $2 - 5$, parti da 2 gettoni positivi. Devi togliere 5 gettoni positivi, ma ne hai solo 2. Allora aggiungi 3 [[zero-pair|coppie che si annullano]]. Valgono 0, quindi il gruppo vale ancora 2, ma ora hai 5 gettoni positivi. Toglili. Restano tre gettoni negativi, quindi $2 - 5 = -3$. La @fig:isb-take-positive mostra i due passi.

::: figure fig:isb-take-positive {fig=s10-isb-take-positive width=0.9}
$2 - 5$ con i gettoni. (a) Il numero 2 come 5 gettoni positivi e 3 gettoni negativi: sono state aggiunte tre coppie che si annullano. (b) I 5 gettoni positivi vengono tolti e restano 3 gettoni negativi. Quindi $2 - 5 = -3$.
:::

Togliere 5 gettoni positivi lascia lo stesso gruppo che si ottiene aggiungendo 5 gettoni negativi e poi togliendo 5 coppie che si annullano. Quindi togliere 5 ha lo stesso effetto che aggiungere $-5$: $2 - 5 = 2 + (-5)$.

::: example ex:isb-add-opp (Aggiungere l'opposto)
1. $4 - 9 = 4 + (-9) = -5$.
2. $-6 - 2 = -6 + (-2) = -8$.
3. $-348 - 275 = -348 + (-275) = -623$.
4. $1.5 - 4 = 1.5 + (-4) = -2.5$.
5. $\tfrac{1}{3} - \tfrac{1}{2} = \tfrac{1}{3} + (-\tfrac{1}{2}) = \tfrac{2}{6} + (-\tfrac{3}{6}) = -\tfrac{1}{6}$.
:::

::: example ex:isb-add-opp-non (Un controesempio)
Leo scrive $4 - 9 = -4 + 9 = 5$. Ha cambiato il segno del primo numero. Invece la regola cambia solo il numero dopo il segno meno. Il primo numero resta com'è. La risposta giusta è $4 - 9 = 4 + (-9) = -5$. Un controllo rivela l'errore: $9 + 5 = 14$, non 4, mentre $9 + (-5) = 4$.
:::

## Un metodo per ogni differenza

::: example ex:isb-rewrite (Sottrarre due numeri qualsiasi)
Calcola $-15 - 27$.

Passo 1. Trasforma la sottrazione nell'addizione dell'opposto. L'opposto di 27 è $-27$, quindi $-15 - 27 = -15 + (-27)$.

Passo 2. Guarda i segni. Entrambi i numeri sono negativi, quindi usa la regola per lo stesso segno del Capitolo 3.

Passo 3. Somma i valori assoluti: $15 + 27 = 42$.

Passo 4. Tieni il segno. Entrambi i numeri sono negativi, quindi $-15 - 27 = -42$.

Passo 5. Controlla con la definizione: $27 + (-42) = -15$. È giusto.
:::

::: pitfall pit:isb-change-both (Due cambiamenti, non uno)
Per usare la regola, fai due cambiamenti. Il segno meno diventa un segno più, e il numero che lo segue diventa il suo opposto. Lascia il primo numero com'è. Se fai un solo cambiamento, la risposta è sbagliata: $8 - 3$ non è $8 + 3$, e non è $8 - (-3)$.
:::

::: check chk:isb-adding-the-opposite
1. Scrivi ogni differenza come una somma e calcola: $3 - 8$, $-5 - 4$ e $0 - 7$.
2. Calcola $2.5 - 6$ e $-\tfrac{1}{4} - \tfrac{1}{2}$.
3. Mostra $1 - 4$ con i gettoni. Quante coppie che si annullano devi aggiungere?
4. Mai dice: «La regola $a - b = a + (-b)$ vale solo quando $b$ è positivo.» Ha ragione? Guarda la dimostrazione.
:::
