---
title: Dimostrazioni con le lettere
source: content/S11-expressions-and-equations/04-same-expressions/04-proofs-with-letters.md
source_hash: "94324e11"
translator: agent
reviewed_by: ""
---

Due studenti contano i fiammiferi in una fila di $n$ quadrati. Sara conta 4 fiammiferi per ogni quadrato, cioè $4n$. Poi vede che ogni lato in comune è contato due volte. I lati in comune sono $n - 1$, quindi li toglie una volta e ottiene $4n - (n - 1)$. Tom conta 1 fiammifero per il lato sinistro e poi 3 per ogni quadrato, cioè $3n + 1$. La @fig:sam-shared mostra il caso $n = 4$.

::: figure fig:sam-shared {fig=s11-sam-shared width=0.45}
Una fila di 4 quadrati. Il conteggio $4 \cdot 4$ conta due volte ogni fiammifero in comune. Togliendo una volta i $4 - 1 = 3$ fiammiferi in comune si ottiene 13, il numero di fiammiferi della fila.
:::

Entrambi i conteggi danno 13 per $n = 4$. Le due espressioni sono equivalenti? Sono entrambe di primo grado, quindi si può usare il criterio dei due valori. Una dimostrazione con le lettere, però, va bene per ogni espressione, di primo grado o no, e la usiamo qui.

## Una catena di espressioni equivalenti

Partiamo da un'espressione e la cambiamo passo per passo. Ogni passo usa una proprietà dei numeri, quindi ogni nuova espressione è equivalente alla precedente. L'ultima espressione è allora equivalente alla prima.

$$
\begin{aligned} 4n - (n - 1) &= 4n - n + 1 && \text{un meno davanti a una parentesi cambia entrambi i segni} \\ &= 3n + 1 && \text{riduci i termini simili} \end{aligned}
$$

Quindi $4n - (n - 1)$ e $3n + 1$ sono equivalenti, e Sara e Tom contano lo stesso numero di fiammiferi per ogni fila.

::: example ex:sam-chain (Una dimostrazione in due passi)
Dimostra che $3(x + 2) + 2(x - 1)$ è equivalente a $5x + 4$.

Passo 1. [[expand|Sviluppa]] entrambe le parentesi con la proprietà distributiva: $3x + 6 + 2x - 2$.

Passo 2. Riduci i [[like-terms|termini simili]]: $3x + 2x = 5x$ e $6 - 2 = 4$. Questo dà $5x + 4$.

La @fig:sam-chain controlla la catena con due numeri. Ogni riga della catena ha lo stesso valore, come deve essere.
:::

::: figure fig:sam-chain {fig=s11-sam-chain width=0.65}
Ogni riga della catena, con il suo passo e i suoi valori per $x = 5$ e per $x = -1$. I valori in ogni colonna colorata sono uguali.
:::

Un controllo con i valori non dimostra la catena, ma scopre la maggior parte degli errori. Se due righe di una catena hanno valori diversi per un dato numero, un passo è sbagliato.

## Il quadrato di una somma

Ora possiamo trovare la regola corretta per $(a + b)^2$.

::: proposition prop:sam-square-of-sum (Il quadrato di una somma)
Per tutti i numeri $a$ e $b$, $(a + b)^2 = a^2 + 2ab + b^2$.
:::

::: proof
$(a + b)^2$ significa $(a + b)(a + b)$. Usiamo la proprietà distributiva sulla prima parentesi: $(a + b)(a + b) = a(a + b) + b(a + b)$. Usiamola ancora su ogni parte: $a(a + b) = a^2 + ab$ e $b(a + b) = ba + b^2$. Poiché $ba = ab$, la somma è $a^2 + ab + ab + b^2$. Riduciamo i termini simili, $ab + ab = 2ab$, e otteniamo $a^2 + 2ab + b^2$. Ogni passo vale per tutti i numeri, quindi il risultato vale per tutti i numeri.
:::

::: lean prop:sam-square-of-sum
:::

La @fig:sam-area-letters mostra la dimostrazione con lunghezze $a$ e $b$. È la @fig:sam-square-sum con le lettere al posto dei numeri.

::: figure fig:sam-area-letters {fig=s11-sam-area-letters width=0.4}
Un modello dell'area di un quadrato di lato $a + b$. Ha quattro parti: $a^2$, due rettangoli $ab$ e $b^2$.
:::

Anche il trucco del Capitolo 1 è una catena. Pensa a $n$, raddoppialo, aggiungi 6, dimezza e sottrai $n$. Con le lettere si scrive $\frac{2n + 6}{2} - n$. Dimezzando $2n + 6$ si ottiene $n + 3$, e $n + 3 - n = 3$. Quindi l'espressione è equivalente a $3$, per ogni numero $n$.

::: pitfall pit:sam-minus-bracket (Un meno davanti a una parentesi)
Uno studente scrive $4n - (n - 1) = 4n - n - 1 = 3n - 1$. Controlla per $n = 1$: la prima espressione è $4 - 0 = 4$, ma $3n - 1$ è $2$. Il segno meno davanti alla parentesi toglie tutto $n - 1$. Togliere $-1$ equivale ad aggiungere $1$, quindi la riga corretta è $4n - n + 1$.
:::

I computer possono controllare dimostrazioni come queste. Nell'assistente di dimostrazioni Lean, la libreria Mathlib ha un comando chiamato `ring` che dimostra un'equivalenza come $(a + b)^2 = a^2 + 2ab + b^2$ a partire dalle proprietà dei numeri [@mathlib2026].

::: check chk:sam-proofs
1. Dimostra che $2(x + 4) + 3x$ è equivalente a $5x + 8$. Indica ogni passo.
2. Dimostra che $(x + 1)^2 = x^2 + 2x + 1$ e controlla il risultato per $x = 3$.
3. Trova l'errore: $10 - (x + 2) = 10 - x + 2 = 12 - x$.
:::
