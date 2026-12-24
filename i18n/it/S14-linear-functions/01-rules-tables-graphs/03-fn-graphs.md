---
title: Il grafico di una regola
source: content/S14-linear-functions/01-rules-tables-graphs/03-fn-graphs.md
source_hash: "5222d108"
translator: agent
reviewed_by: ""
---

Una tabella mostra alcune coppie di un valore in ingresso e del suo valore in uscita. Ogni coppia è formata da due numeri in un ordine preciso, quindi è un punto del [[coordinate-plane|piano cartesiano]]: il valore in ingresso in orizzontale e quello in uscita in verticale. Quando segniamo nel piano i punti di una tabella, vediamo la forma della regola. La @fig:fn-plot mostra due tabelle come punti. La prima è la funzione lineare $y = 3x + 1$. La seconda è l'area $y = x^{2}$ di un quadrato di lato $x$.

::: figure fig:fn-plot {fig=s14-fn-plot width=0.95}
(a) I punti di $y = 3x + 1$ da $x = 0$ a 4. Ogni passo tratteggiato avanza di 1 e sale di 3. (b) I punti dell'area $y = x^{2}$ da $x = 0$ a 4. I passi avanzano di 1 e salgono di 1, 3, 5 e 7.
:::

Nella figura (a) i punti salgono come una scala a gradini uguali e sembrano allineati su una retta. Nella figura (b) i gradini diventano sempre più alti e la fila di punti si incurva verso l'alto. La differenza tra le due figure è la differenza tra le tabelle che abbiamo visto nella @sec:fn-steps.

## Punti sul grafico

Il grafico di una regola è l'insieme di tutti i punti (valore in ingresso, valore in uscita) della regola. In S17 lo chiamiamo [[function-graph>|grafico di una funzione]]. Per la regola $y = 3x + 1$, il grafico contiene i punti $(0, 1)$, $(1, 4)$ e $(2, 7)$ della tabella. Contiene anche un punto per ogni altro valore in ingresso, come $(\tfrac{1}{3}, 2)$ e $(-2, -5)$. Una tabella mostra solo alcuni dei punti. Il grafico li contiene tutti.

::: proposition prop:fn-on-graph (Un punto sul grafico)
Il punto $(p, q)$ appartiene al grafico della funzione lineare $y = mx + b$ esattamente quando $q = mp + b$.
:::

::: proof
Il punto $(p, q)$ appartiene al grafico quando $q$ è il valore in uscita della regola per il valore in ingresso $p$. La regola dà il valore in uscita $mp + b$ per il valore in ingresso $p$. Quindi il punto appartiene al grafico quando $q = mp + b$, e solo in quel caso. Se $q$ è un numero diverso, il punto sta sopra o sotto il grafico, per il valore in ingresso $p$.
:::

Quindi, per verificare un punto, [[substitution|sostituiamo]] la sua prima coordinata nella formula e confrontiamo il risultato con la sua seconda coordinata. È lo stesso test che usiamo per una soluzione di un'equazione in S11. Il grafico di $y = mx + b$ è l'insieme delle soluzioni $(x, y)$ dell'equazione con due incognite.

::: example ex:fn-on-graph (Verificare dei punti)
Quali di questi punti appartengono al grafico di $y = -2x + 5$?

1. $(1, 3)$: $-2 \times 1 + 5 = 3$. Sì.
2. $(4, -3)$: $-2 \times 4 + 5 = -3$. Sì.
3. $(-1, 3)$: $-2 \times (-1) + 5 = 7$, e $7 \ne 3$. No. Il punto $(-1, 7)$ appartiene al grafico, 4 unità sopra $(-1, 3)$.
4. $(0, 5)$: $-2 \times 0 + 5 = 5$. Sì. Questo è il punto in cui il grafico interseca l'asse $y$.
:::

## La scala a gradini di una funzione lineare

La scala a gradini della @fig:fn-plot (a) ha gradini uguali. Questo vale per ogni funzione lineare, e la @prop:fn-equal-steps ce ne dà la ragione.

::: proposition prop:fn-staircase (Gradini uguali sul grafico)
Prendi i punti di una funzione lineare $y = mx + b$ per i valori in ingresso $x_1$, $x_1 + h$, $x_1 + 2h$ e così via, con un passo fisso $h$. Da ogni punto al successivo, il grafico avanza di $h$ in orizzontale e sale di $m \times h$ in verticale. Quando $m \times h$ è negativo, scende del numero opposto.
:::

::: proof
Dal valore in ingresso precedente a quello successivo, il valore in ingresso aumenta di $h$. Per la @prop:fn-equal-steps il valore in uscita aumenta di $m \times h$ in ogni punto. Il valore in ingresso è il movimento in orizzontale e quello in uscita è il movimento in verticale. Quindi ogni gradino della scala avanza di $h$ in orizzontale e sale di $m \times h$ in verticale.
:::

I gradini della scala hanno in ogni punto la stessa larghezza e la stessa altezza. Il Capitolo 2 mostra con i triangoli simili che punti di questo tipo stanno su un'unica retta e che ogni punto del grafico compreso tra loro sta sulla stessa retta. Per ora, tracciamo il grafico di una funzione lineare che passa per i suoi punti con un righello e verifichiamo la retta con un terzo punto.

::: example ex:fn-method-graph (Tracciare il grafico di una funzione lineare)
Traccia il grafico di $y = -2x + 3$ per i valori in ingresso da $-1$ a 3.

Passo 1. Costruisci una tabella per i valori in ingresso $-1$, 0, 1, 2 e 3. I valori in uscita sono $5$, $3$, $1$, $-1$ e $-3$.

Passo 2. Traccia gli assi. I valori in ingresso vanno da $-1$ a 3 e quelli in uscita da $-3$ a 5. Quindi segna l'asse $x$ da $-2$ a 4 e l'asse $y$ da $-4$ a 6.

Passo 3. Segna nel piano i cinque punti $(-1, 5)$, $(0, 3)$, $(1, 1)$, $(2, -1)$ e $(3, -3)$. Ogni passo avanza di 1 in orizzontale e scende di 2 in verticale, perché $m = -2$.

Passo 4. I punti formano una fila rettilinea. Traccia una retta che li attraversi con un righello.

Passo 5. Verifica: il valore in ingresso $\tfrac{1}{2}$ dà $-1 + 3 = 2$. Il punto $(\tfrac{1}{2}, 2)$ sta sulla tua retta, esattamente a metà tra $(0, 3)$ e $(1, 1)$.
:::

## Punti o una retta?

Il grafico di una situazione può essere una fila di punti oppure una retta intera. Dipende dai valori in ingresso che hanno senso. La @fig:fn-dots-or-line mostra i due casi.

::: figure fig:fn-dots-or-line {fig=s14-fn-dots-or-line width=0.95}
(a) Il costo dei biglietti a 5 ciascuno. Puoi comprare 0, 1, 2 o più biglietti, ma non $2\tfrac{1}{2}$ biglietti, quindi il grafico è una fila di punti. (b) L'acqua in un serbatoio: 10 litri all'inizio e 4 litri in più ogni minuto. Ogni istante ha senso, quindi il grafico è una retta intera. Dopo 2.5 minuti il serbatoio contiene 20 litri.
:::

I biglietti seguono la regola $y = 5x$ e l'acqua segue la regola $y = 4t + 10$. Entrambe sono funzioni lineari. Per i biglietti, solo i numeri interi 0, 1, 2, ... sono valori in ingresso, quindi il grafico è formato dai punti separati. Per l'acqua, ogni istante dall'inizio al momento in cui il serbatoio è pieno è un valore in ingresso, quindi il grafico è l'intero segmento. La formula da sola non decide la forma del grafico. È la situazione a decidere quali valori in ingresso la regola accetta.

::: example ex:fn-join (Un controesempio)
Mai disegna il grafico del numero di ruote $x$ biciclette, $y = 2x$, da $x = 0$ a 5. Unisce i punti con una retta. Ma la retta passa per il punto $(2\tfrac{1}{2}, 5)$, e due biciclette e mezzo non hanno senso. Il grafico di questa regola è formato dai sei punti $(0, 0)$, $(1, 2)$, ..., $(5, 10)$, senza alcuna retta che li colleghi. Una linea tratteggiata che passa per i punti può aiutare l'occhio. Non fa parte del grafico.
:::

::: pitfall pit:fn-scale (Tacche non uniformi su un asse)
Quando Leo traccia un grafico, scrive i valori in uscita 1, 4, 7, 10 a distanze uguali sull'asse $y$, un numero su ogni quadretto della carta millimetrata. Allora i punti di $y = 3x + 1$ sembrano quelli di $y = x + 1$. Sull'asse, a distanze uguali devono corrispondere differenze uguali tra i numeri. Scegli un passo per ciascun asse, come 1 o 2 o 5 per ogni quadretto, e mantienilo lungo tutto l'asse.
:::

::: check chk:fn-graphs
1. Quali dei punti $(2, 1)$, $(-1, -8)$ e $(0, -5)$ appartengono al grafico di $y = 3x - 5$?
2. Traccia il grafico di $y = x - 2$ per i valori in ingresso da $-2$ a 4.
3. Un biglietto dell'autobus costa 2 e il costo di $n$ biglietti è $2n$. I punti del suo grafico vanno uniti? Spiega perché.
4. Sul grafico di $y = 4x - 1$, i punti hanno valori in ingresso 1, 3, 5 e 7. Di quanto avanza in orizzontale e di quanto sale in verticale ogni passo da un punto al successivo?
:::
