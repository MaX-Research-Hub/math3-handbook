---
title: Un controesempio
source: content/S11-expressions-and-equations/04-same-expressions/02-one-counterexample.md
source_hash: "d59fad00"
translator: agent
reviewed_by: ""
---

Mia dice: «$(a + b)^2$ è $a^2 + b^2$. Si eleva al quadrato ogni parte». Ha ragione? Prova con $a = 3$ e $b = 2$. Allora $(a + b)^2 = 5^2 = 25$, ma $a^2 + b^2 = 9 + 4 = 13$. La @fig:sam-square-sum mostra i due numeri come quadrati formati da quadratini.

::: figure fig:sam-square-sum {fig=s11-sam-square-sum width=0.6}
(a) Il quadrato di lato $3 + 2$ contiene 25 quadratini. (b) I quadrati di lato 3 e di lato 2 ne contengono solo 13. Mancano i due rettangoli grigi di (a).
:::

Basta una coppia di numeri. Mia afferma che le due espressioni coincidono per ogni coppia, e la coppia $a = 3$, $b = 2$ smentisce quella affermazione.

::: definition def:sam-counterexample (Controesempio) {lean="none: a word for a way to disprove a claim, not a statement"}
Un'affermazione dice che qualcosa è vero per ogni numero. Un **controesempio** dell'affermazione è un numero, o una scelta di numeri per le lettere, per cui l'affermazione è falsa.
:::

Per dimostrare che due espressioni non sono equivalenti basta un controesempio. Per dimostrare che sono equivalenti gli esempi non bastano mai: serve una dimostrazione. La @fig:sam-counter-table controlla l'affermazione di Mia su cinque coppie.

::: figure fig:sam-counter-table {fig=s11-sam-counter-table width=0.65}
$(a + b)^2$ e $a^2 + b^2$ per cinque coppie. Nelle colonne incorniciate i valori sono uguali, perché $a = 0$ oppure $b = 0$. Ogni colonna colorata è un controesempio.
:::

La tabella ci avverte di un pericolo. Se Mia prova solo coppie che contengono uno zero, non trova nessun controesempio. Con i numeri sbagliati, una prova può nascondere la verità.

::: example ex:sam-counterexamples (Tre controesempi)
Ogni affermazione è falsa. Diamo un controesempio e controlliamolo.

1. Affermazione: $2(x + 3) = 2x + 3$. Prendi $x = 0$. Il primo membro è $2 \cdot 3 = 6$. Il secondo membro è $3$.
2. Affermazione: $\frac{x}{2} + \frac{x}{3} = \frac{x}{5}$. Prendi $x = 6$. Il primo membro è $3 + 2 = 5$. Il secondo membro è $\frac{6}{5}$.
3. Affermazione: $-(x - 3) = -x - 3$. Prendi $x = 0$. Il primo membro è $-(-3) = 3$. Il secondo membro è $-3$.
:::

::: example ex:sam-not-counter (Non è un controesempio)
Affermazione: $(2x)^2 = 4x^2$. Ben prova con $x = 3$. Il primo membro è $6^2 = 36$. Il secondo membro è $4 \cdot 9 = 36$. I valori coincidono, quindi $x = 3$ non è un controesempio. Anzi, l'affermazione è vera, perché $(2x)^2 = 2x \cdot 2x = 4 \cdot x \cdot x$.
:::

## Come cercare un controesempio

Due espressioni possono coincidere per alcuni numeri e differire per altri. La @fig:sam-test-numbers mostra $2x$ e $x^2$. Coincidono per $0$ e per $2$, ma non sono equivalenti.

::: figure fig:sam-test-numbers {fig=s11-sam-test-numbers width=0.55}
$2x$ e $x^2$ coincidono nelle colonne incorniciate, per $x = 0$ e $x = 2$. La colonna $x = 1$ è un controesempio.
:::

Segui questi passi.

1. Prova con $x = 0$, $x = 1$ e $x = 2$. Sono facili da calcolare.
2. Se i valori coincidono, prova con $x = 3$, un numero negativo e una frazione.
3. Quando i valori differiscono, ricalcola entrambi i membri con attenzione.
4. Scrivi il controesempio con entrambi i valori.

Se i valori coincidono in tutte le prove, non scrivere subito «equivalenti». Cerca una dimostrazione, come nella @sec:proofs-with-letters.

::: pitfall pit:sam-square-sum (Il quadrato di una somma)
$(a + b)^2$ non è $a^2 + b^2$. Il quadrato di una somma contiene anche i due rettangoli $ab$ della @fig:sam-square-sum. Nella @sec:proofs-with-letters dimostriamo che $(a + b)^2 = a^2 + 2ab + b^2$.
:::

::: pitfall pit:sam-check-counter (Controlla un controesempio due volte)
Leo verifica l'affermazione $(2x)^2 = 4x^2$ con $x = 3$. Calcola $4x^2$ come $(4 \cdot 3)^2 = 144$ e dice che l'affermazione è falsa. Il suo errore sta nell'ordine delle operazioni: la potenza viene prima, quindi $4x^2 = 4 \cdot 9 = 36$. Un falso controesempio è peggio di nessuno. Ricalcola ogni membro, con le parentesi, prima di dire «controesempio».
:::

::: check chk:sam-counter
1. Trova un controesempio dell'affermazione $3(x + 1) = 3x + 1$.
2. $x = 2$ è un controesempio dell'affermazione $x^2 = 2x$? E $x = 5$?
3. Trova un controesempio dell'affermazione $(a - b)^2 = a^2 - b^2$.
:::
