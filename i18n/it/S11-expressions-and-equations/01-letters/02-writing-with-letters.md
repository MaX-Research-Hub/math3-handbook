---
title: Scrivere con le lettere
source: content/S11-expressions-and-equations/01-letters/02-writing-with-letters.md
source_hash: "798327dc"
translator: agent
reviewed_by: ""
---

Un negozio vende dolcetti in sacchetti. Ogni sacchetto contiene lo stesso numero di dolcetti, e chiamiamo quel numero $n$. Compri 3 sacchetti e 2 dolcetti sciolti, come nella @fig:let-bags. Quanti dolcetti hai? Ogni sacchetto dà $n$ dolcetti, quindi i sacchetti danno $n + n + n$ dolcetti, che è $3 \times n$. Con i 2 dolcetti sciolti hai $3 \times n + 2$ dolcetti.

::: figure fig:let-bags {fig=s11-let-bags width=0.5}
Tre sacchetti con $n$ dolcetti ciascuno e due dolcetti sciolti. Insieme fanno $3n + 2$ dolcetti, qualunque sia il numero $n$.
:::

Se un sacchetto contiene 10 dolcetti, hai 32 dolcetti. Se un sacchetto ne contiene 25, hai 77. L'espressione breve $3 \times n + 2$ contiene tutte queste risposte insieme.

## Forme brevi

I matematici scrivono le lettere in modo breve. Ecco le regole che usiamo in tutto il libro.

| Forma lunga | Forma breve | Si legge |
| --- | --- | --- |
| $3 \times n$ | $3n$ | «tre $n$» |
| $n \times 3$ | $3n$ | il numero viene prima |
| $1 \times n$ | $n$ | l'1 non si scrive |
| $a \times b$ | $ab$ | «$a$ $b$» |
| $n \times n$ | $n^2$ | «$n$ al quadrato» |
| $n \times n \times n$ | $n^3$ | «$n$ al cubo» |
| $n \div 4$ | $\frac{n}{4}$ | «$n$ su 4» |
| $3 \times (n + 2)$ | $3(n + 2)$ | «tre volte, aperta parentesi, $n$ più 2» |

Tra due numeri teniamo un segno per il «per», perché $3 \times 4$ scritto come $34$ è un numero diverso. In questo libro il segno è un punto a metà altezza: $3 \cdot 4 = 12$. Il segno $\times$ è facile da confondere con la lettera $x$, quindi lo usiamo sempre meno, da quando compaiono le lettere.

Il quadrato $n^2$ ha un'immagine: è il numero di quadratini piccoli in un quadrato con $n$ quadratini su ogni lato. La @fig:let-square mostra i primi quattro.

::: figure fig:let-square {fig=s11-let-square width=0.7}
Un quadrato di lato $n$ contiene $n \cdot n = n^2$ quadratini piccoli. I numeri $1, 4, 9, 16$ sono i primi quadrati perfetti.
:::

## Espressioni

La scritta $3n + 2$ è un'espressione. Ti dice come calcolare un numero quando conosci $n$.

::: definition def:let-expression (Espressione) {lean="none: a word of school algebra; Lean has its own terms"}
Un'**espressione** è una fila di numeri, lettere, segni di operazione e parentesi che dà un numero quando a ogni lettera si assegna un numero. Un'espressione con almeno una lettera si chiama anche **espressione algebrica**.
:::

::: example ex:let-expressions (Espressioni)
Ogni riga è un'espressione.

- $3n + 2$, i dolcetti della @fig:let-bags.
- $2a + 2b$, il perimetro di un rettangolo con lati $a$ e $b$.
- $n^2$, il numero di quadratini piccoli in un quadrato di lato $n$.
- $\frac{p}{4}$, la quota di ciascuno di 4 amici che dividono $p$ euro.
- $7$, un'espressione senza lettere. Il suo valore è sempre 7.
:::

Queste due file di segni non sono espressioni. La fila $3 + \times n$ non ha senso, perché il segno $+$ non ha nulla alla sua destra. La fila $3n + 2 = 17$ è una frase che dice che due espressioni sono uguali: è vera per un numero $n$ e falsa per tutti gli altri. Una frase così è un'equazione, e il Capitolo 5 parla di equazioni. Un'espressione non è vera né falsa; è una ricetta per un numero.

## Dalle parole alle lettere

Per scrivere un'espressione a partire da una regola, scegli una lettera per il numero che cambia, di' che cosa rappresenta, e poi scrivi ogni passo della regola.

::: example ex:let-words (Da una regola a un'espressione)
Un biglietto per il cinema costa 9 euro e una bibita costa 3 euro. In un gruppo di $g$ amici ciascuno compra un biglietto e una bibita. Scrivi il costo totale.

Passo 1. La lettera: $g$ è il numero di amici.

Passo 2. Un amico paga $9 + 3 = 12$ euro.

Passo 3. Il gruppo paga $12$ euro $g$ volte, cioè $12g$ euro.

Se sommi separatamente i biglietti e le bibite, ottieni $9g + 3g$ euro. È lo stesso numero per ogni $g$, e il Capitolo 3 mostra come vederlo subito.
:::

::: pitfall pit:let-three-forms (Tre espressioni che si somigliano)
Le espressioni $2n$, $n + 2$ e $n^2$ sono diverse. Per $n = 5$ valgono $10$, $7$ e $25$. Leggile ad alta voce: «due volte $n$», «$n$ più due», «$n$ per $n$». Non scrivere $n2$ al posto di $2n$: il numero va prima.
:::

::: check chk:let-writing
1. Scrivi in forma breve: $5 \times x$, $y \times 4$, $1 \times t$, $m \times m$.
2. Una matita costa $p$ centesimi. Scrivi il costo di 6 matite e un righello che costa 80 centesimi.
3. La riga $4 + 5 = 9$ è un'espressione?
4. Per $n = 3$, calcola $2n$, $n + 2$ e $n^2$.
:::
