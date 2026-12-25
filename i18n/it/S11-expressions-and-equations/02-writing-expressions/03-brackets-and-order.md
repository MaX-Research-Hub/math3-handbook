---
title: Parentesi e ordine
source: content/S11-expressions-and-equations/02-writing-expressions/03-brackets-and-order.md
source_hash: "384dd76c"
translator: agent
reviewed_by: ""
---

Chiedi a due amici di pensare al numero 5. Il primo amico aggiunge 3 e poi raddoppia. Il secondo amico raddoppia e poi aggiunge 3. Il primo amico ottiene 16, ma il secondo ottiene 13. I passi sono gli stessi, ma l'ordine è diverso. La @fig:wri-machines mostra i due ordini come due file di macchine.

::: figure fig:wri-machines {fig=s11-wri-machines width=0.8}
(a) La prima macchina aggiunge 3 e la seconda raddoppia: $5$ diventa $8$ e poi $16$. (b) La prima macchina raddoppia e la seconda aggiunge 3: $5$ diventa $10$ e poi $13$.
:::

Con una lettera, la prima regola è $2(n + 3)$ e la seconda regola è $2n + 3$. Il Capitolo 1 ha dato l'ordine delle operazioni: prima le parentesi, poi le potenze, poi i prodotti, poi le somme. Senza parentesi, il prodotto $2n$ viene prima della somma. Quindi se le parole dicono di aggiungere prima, ti servono le parentesi.

## Le parentesi seguono le parole

Per scrivere una regola con più passi, scrivi i passi nell'ordine delle parole. Ogni volta che un passo agisce sul risultato totale fino a quel momento, metti quel risultato tra parentesi.

::: example ex:wri-three-steps (Tre passi)
Aggiungi 4 a $n$, moltiplica il risultato per 3 e poi togli 2.

Passo 1. Aggiungi 4: $n + 4$.

Passo 2. Moltiplica il risultato intero per 3. La somma deve venire prima, quindi va tra parentesi: $3(n + 4)$.

Passo 3. Togli 2: $3(n + 4) - 2$. Una sottrazione alla fine non ha bisogno di parentesi, perché il prodotto viene prima.

Passo 4. Verifica con $n = 1$. Le parole danno $1 + 4 = 5$, poi $15$, poi $13$. L'espressione dà $3 \cdot 5 - 2 = 13$.
:::

Uno schema a barre mostra perché le due regole della @fig:wri-machines sono diverse. Nella @fig:wri-order-bars, la regola $2(n + 3)$ ha due copie della barra $n + 3$. La regola $2n + 3$ ha due barre $n$ e una sola parte 3.

::: figure fig:wri-order-bars {fig=s11-wri-order-bars width=0.8}
La barra di $2(n + 3)$ è fatta di due copie di $n + 3$, quindi contiene la parte 3 due volte. La barra di $2n + 3$ contiene la parte 3 una volta. Per $n = 5$ le barre sono lunghe $16$ e $13$.
:::

Il disegno mostra anche che la prima barra è sempre 3 più lunga della seconda, per ogni $n$.

## Quadrati e parentesi

Le potenze seguono la stessa regola. «Aggiungi 1 a $n$, poi eleva al quadrato» è $(n + 1)^2$. «Eleva $n$ al quadrato, poi aggiungi 1» è $n^2 + 1$. Per $n = 3$ la prima vale $4^2 = 16$ e la seconda $3^2 + 1 = 10$. La @fig:wri-square-plus le disegna con i quadratini.

::: figure fig:wri-square-plus {fig=s11-wri-square-plus width=0.6}
Per $n = 3$, il quadrato $(n + 1)^2$ ha lato 4 e contiene 16 quadratini. Il quadrato $n^2$ ha lato 3 e contiene 9, e $n^2 + 1$ aggiunge un altro quadratino e arriva a 10.
:::

::: example ex:wri-half-sum (Metà di una somma)
Scrivi «metà della somma di $a$ e $b$».

Passo 1. La somma: $a + b$.

Passo 2. Metà della somma intera: $\frac{a + b}{2}$. La linea di frazione funziona come una parentesi, perché sta sotto tutto $a + b$.

Passo 3. Verifica con $a = 6$ e $b = 10$. La somma è 16, e la sua metà è 8. L'espressione dà $\frac{16}{2} = 8$. L'espressione $a + \frac{b}{2}$ dà $6 + 5 = 11$, quindi è un'espressione diversa.
:::

## Una frase con due significati

La frase «tre volte un numero più uno» non dà un'unica espressione. Può significare $3n + 1$ oppure $3(n + 1)$, e per $n = 2$ i valori sono 7 e 9. Una frase con due significati non è una buona regola. Di' invece «uno in più del triplo di $n$» per $3n + 1$, e «il triplo della somma di $n$ e uno» per $3(n + 1)$.

::: pitfall pit:wri-brackets (Parentesi dimenticate)
Molti scrivono «il doppio della somma di $n$ e 3» come $2n + 3$, oppure «il quadrato di $n + 1$» come $n + 1^2$. In entrambi i casi mancano le parentesi. Quando un passo agisce su un risultato intero, metti il risultato tra parentesi: $2(n + 3)$ e $(n + 1)^2$. Verifica con un numero: per $n = 5$, $2(n + 3) = 16$ ma $2n + 3 = 13$.
:::

::: check chk:wri-brackets
1. Scrivi come espressioni: «aggiungi 5 a $n$, poi moltiplica per 4»; «moltiplica $n$ per 4, poi aggiungi 5». Trova entrambi i valori per $n = 2$.
2. Scrivi «togli 1 da $n$, poi eleva al quadrato» come espressione, e trova il suo valore per $n = 6$.
3. Di' a parole i passi di $\frac{x + 2}{3}$.
4. Quale frase dà $3(n + 1)$: «uno in più del triplo di $n$», oppure «il triplo del numero che è uno in più di $n$»?
:::
