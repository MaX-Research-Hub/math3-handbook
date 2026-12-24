---
title: La scelta migliore in una regione
source: content/S14-linear-functions/11-half-planes/04-hpl-stories.md
source_hash: "ee74822f"
translator: agent
reviewed_by: ""
---

Un laboratorio produce tavoli e sedie. Un tavolo richiede 4 unità di legno e una sedia ne richiede 2. Il laboratorio ha 40 unità di legno a settimana. Sia un tavolo sia una sedia richiedono 2 ore di lavoro, e il laboratorio ha 24 ore a disposizione. Guadagna 30 su un tavolo e 20 su una sedia. Quanti tavoli e quante sedie deve produrre per guadagnare il più possibile?

## La regione di una situazione

Sia $x$ il numero di tavoli e $y$ il numero di sedie. Per il legno vale $4x + 2y \leq 40$, cioè $2x + y \leq 20$. Per le ore vale $2x + 2y \leq 24$, cioè $x + y \leq 12$. I numeri non possono essere negativi, quindi $x \geq 0$ e $y \geq 0$. La regione di queste quattro disequazioni è una figura con quattro vertici. Il laboratorio guadagna $30x + 20y$, e vogliamo trovare il punto della regione in cui questa espressione è massima.

## Valori lungo un segmento

Il guadagno $30x + 20y$ è un'espressione del tipo $px + qy$. La proposizione seguente mostra come un'espressione di questo tipo varia lungo un segmento.

::: proposition prop:hpl-segment (Valori lungo un segmento)
Sia $v = px + qy$ e siano $A$ e $B$ due punti, con valori $v_A$ e $v_B$. Per $0 \leq t \leq 1$, il punto che si trova alla frazione $t$ del percorso da $A$ a $B$ ha valore $v_A + t \times (v_B - v_A)$. Quindi ogni valore sul segmento $AB$ è compreso tra $v_A$ e $v_B$, e il valore massimo sul segmento si trova in $A$ oppure in $B$.
:::

::: proof
Sia $A = (a_1, a_2)$ e $B = (b_1, b_2)$. Il punto alla frazione $t$ del percorso da $A$ a $B$ è $(a_1 + t(b_1 - a_1), a_2 + t(b_2 - a_2))$, come nel Capitolo 4. Il suo valore è
$$p a_1 + pt(b_1 - a_1) + q a_2 + qt(b_2 - a_2) = v_A + t \times (v_B - v_A).$$
Al variare di $t$ da 0 a 1, il valore passa da $v_A$ a $v_B$ e rimane sempre compreso tra i due.
:::

I lati della regione sono segmenti tra vertici. Per la @prop:hpl-segment, il valore massimo su ogni lato si trova in un vertice. Un punto interno alla regione si trova su un segmento orizzontale tra due punti dei lati, quindi il suo valore non supera quello in uno di questi due punti. Quindi il valore massimo sulla regione si trova in un vertice.

::: example ex:hpl-workshop (Tavoli e sedie)
Trova il piano di produzione con il guadagno massimo.

Passo 1. Trova i vertici. Tre sono facili: $(0, 0)$; $(10, 0)$, dove $2x + y = 20$ incontra $y = 0$; e $(0, 12)$, dove $x + y = 12$ incontra $x = 0$. Il quarto vertice soddisfa $2x + y = 20$ e $x + y = 12$. Sottraendo le due equazioni, come nel Capitolo 8, si ottiene $x = 8$, e quindi $y = 4$.

Passo 2. Verifica che i vertici soddisfino tutte e quattro le disequazioni. Per esempio, $(10, 0)$ dà $10 + 0 \leq 12$, e $(0, 12)$ dà $0 + 12 \leq 20$.

Passo 3. Calcola il guadagno nei vertici: $(0, 0)$ dà 0, $(10, 0)$ dà 300, $(0, 12)$ dà 240, e $(8, 4)$ dà $240 + 80 = 320$.

Passo 4. Il piano migliore è 8 tavoli e 4 sedie, con un guadagno di 320. Usa $32 + 8 = 40$ unità di legno e $16 + 8 = 24$ ore, cioè tutte le risorse.
:::

La @fig:hpl-workshop mostra la regione e i valori nei suoi vertici.

::: figure fig:hpl-workshop {fig=s14-hpl-workshop width=0.65}
I piani di produzione del laboratorio: la regione di $2x + y \leq 20$, $x + y \leq 12$, $x \geq 0$ e $y \geq 0$. I suoi vertici $(0, 0)$, $(10, 0)$, $(8, 4)$ e $(0, 12)$ danno i guadagni 0, 300, 320 e 240. Il piano migliore è il vertice $(8, 4)$.
:::

::: example ex:hpl-not-whole (Un controesempio: un vertice con coordinate non intere)
Un secondo laboratorio ha la regione $3x + y \leq 20$, $x + 2y \leq 16$, $x \geq 0$, $y \geq 0$, e anche il suo guadagno è $30x + 20y$. Le due rette di confine inclinate si incontrano in $\left(\frac{24}{5}, \frac{28}{5}\right)$, dove il guadagno è 256. Ma il laboratorio non può produrre $\frac{24}{5}$ tavoli. Tra i punti con coordinate intere, il migliore è $(5, 5)$, con un guadagno di 250, e non è un vertice. Quando il vertice non è un punto a coordinate intere, controlla i punti a coordinate intere vicini.
:::

::: pitfall pit:hpl-words (Al massimo e minore di)
«Al massimo 40 unità» significa $\leq 40$: usare esattamente 40 è consentito, e la retta di confine è continua. «Minore di 40 unità» significa $< 40$, e la retta è tratteggiata. «Almeno» significa $\geq$. Leggi con attenzione ogni condizione del problema e verifica con un punto che puoi controllare a mano.
:::

::: check chk:hpl-stories
1. Una classe compra penne a 3 l'una e quaderni a 5 l'uno, e può spendere al massimo 60. Scrivi le disequazioni per $x$ penne e $y$ quaderni.
2. Calcola il guadagno $30x + 20y$ del laboratorio nel punto medio tra i vertici $(0, 12)$ e $(8, 4)$, e confronta con la @prop:hpl-segment.
3. Il laboratorio guadagna 10 su un tavolo e 30 su una sedia. Quale vertice è il migliore adesso?
4. Una regione ha i vertici $(0, 0)$, $(6, 0)$, $(4, 3)$ e $(0, 5)$. Trova il valore massimo di $x + 2y$ sulla regione.
:::
