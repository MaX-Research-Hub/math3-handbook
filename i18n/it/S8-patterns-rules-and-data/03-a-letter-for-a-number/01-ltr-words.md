---
title: Dalle parole a una lettera
source: content/S8-patterns-rules-and-data/03-a-letter-for-a-number/01-ltr-words.md
source_hash: "f35af7ff"
translator: agent
reviewed_by: ""
---

Ben spiega come conta gli stecchini di una fila di quadrati: «Prendi il numero dei quadrati. Moltiplicalo per 3. Poi aggiungi 1.» Questa regola funziona per ogni fila. La @fig:ltr-words la mostra per 1, 2 e 3 quadrati.

::: figure fig:ltr-words {fig=s8-ltr-words width=1}
La regola di Ben per file di 1, 2 e 3 quadrati. Il numero dei quadrati cambia, e la regola resta la stessa.
:::

In ogni calcolo della @fig:ltr-words, le parti $\times$ 3 e + 1 restano uguali. Cambia solo il numero dei quadrati. Così Ben scrive la regola una volta sola, con una casella per il numero dei quadrati:

$$\square \times 3 + 1.$$

Per usare la regola, metti il numero dei quadrati nella casella. Per 4 quadrati: $4 \times 3 + 1 = 13$.

I matematici usano una lettera al posto della casella. Ben sceglie la lettera $n$ per il numero dei quadrati. Allora il numero degli stecchini è

$$n \times 3 + 1, \quad \text{oppure} \quad 3 \times n + 1.$$

La lettera $n$ è un numero. È il numero del passo della regolarità, quindi può essere 1, 2, 3, 100 o il numero di qualsiasi altro passo. Una regola che dà quanti elementi ha ogni passo a partire dal numero del passo è una **regola generale** della regolarità.

::: example ex:ltr-crosses (Le croci di Lan)
Le croci di Lan della @sec:grw-steps hanno una tessera al centro e 4 bracci di $n$ tessere al passo $n$. A parole: «moltiplica il numero del passo per 4 e aggiungi 1». Con una lettera: $4 \times n + 1$.
:::

::: example ex:ltr-corners (Gli angoli di Kim)
Gli angoli di Kim hanno un punto nel vertice e 2 bracci di $n$ punti. La regola generale è $2 \times n + 1$.
:::

Una regola generale non è la stessa cosa di una regola del passo. La regola del passo degli stecchini dice «parti da 4 e aggiungi 3 ogni volta». Dà il passo successivo a partire dal precedente. La regola generale $3 \times n + 1$ dà qualsiasi passo a partire dal suo numero, senza i passi precedenti.

::: pitfall pit:ltr-jump-only (Il salto non è tutta la regola)
Ben scrive la regola degli stecchini come «$+ 3$». Questo è solo il salto dell'elenco. Non dice dove comincia l'elenco e non dà subito il passo 100. La regola generale $3 \times n + 1$ dice entrambe le cose.
:::

::: check chk:ltr-words
1. Di' a parole la regola $5 \times n + 2$.
2. Scrivi la regola «moltiplica il numero del passo per 6 e togli 1» con la lettera $n$.
3. Per una fila di $n$ triangoli servono $2 \times n + 1$ stecchini. Quanti stecchini servono per 4 triangoli?
:::
