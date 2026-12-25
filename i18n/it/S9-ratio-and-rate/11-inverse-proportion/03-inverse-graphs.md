---
title: Grafici della proporzionalità inversa
source: content/S9-ratio-and-rate/11-inverse-proportion/03-inverse-graphs.md
source_hash: "0aaa88b2"
translator: agent
reviewed_by: ""
---

Nel Capitolo 9 il grafico di una proporzionalità diretta era una retta che passa per il punto $(0, 0)$. Com'è il grafico degli imbianchini? Fai prima una tabella. Per la staccionata servono 24 ore di pittura, quindi le ore sono 24 diviso il numero di imbianchini: $24 \div$ (imbianchini).

| Imbianchini $x$ | 1 | 2 | 3 | 4 | 6 | 8 | 12 | 24 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Ore $y$ | 24 | 12 | 8 | 6 | 4 | 3 | 2 | 1 |

Ogni colonna è un punto $(x, y)$ su una griglia: gli imbianchini sull'asse orizzontale e le ore su quello verticale. La @fig:ivp-graph mostra gli otto punti.

::: figure fig:ivp-graph {fig=s9-ivp-graph width=0.85}
I punti della tabella degli imbianchini, con $x \times y = 24$ per ogni punto. Una curva liscia passa per tutti. A sinistra scende ripida, a destra si appiattisce, e non tocca nessuno dei due assi.
:::

## Tracciare un grafico da una tabella

::: example ex:ivp-plot-steps (Il grafico di una proporzionalità inversa)
Le quantità $x$ e $y$ sono inversamente proporzionali con $x \times y = 12$. Disegna il grafico per $x$ da 1 a 12.

Passo 1. Scegli valori di $x$ che dividano 12: 1, 2, 3, 4, 6 e 12.

Passo 2. Calcola ogni $y$ con $y = 12 \div x$: 12, 6, 4, 3, 2 e 1.

Passo 3. Controlla ogni coppia: $1 \times 12$, $2 \times 6$, $3 \times 4$, $4 \times 3$, $6 \times 2$ e $12 \times 1$ danno tutti 12.

Passo 4. Disegna gli assi. Il valore massimo su ogni asse è 12, quindi gradua i due assi da 0 a 12.

Passo 5. Segna i sei punti $(1, 12)$, $(2, 6)$, $(3, 4)$, $(4, 3)$, $(6, 2)$ e $(12, 1)$.

Passo 6. Se le quantità possono assumere valori tra i punti, unisci i punti con una curva liscia. Non usare il righello.
:::

Nel Passo 6, pensa alla situazione. Un tempo o una velocità possono essere 2.5 o 7.2, quindi la curva ha un significato anche tra i punti. Il numero di imbianchini deve essere un numero intero. Per gli imbianchini, a raccontare la situazione sono i punti, e la curva serve solo a guidare l'occhio.

## Rettangoli sotto la curva

Ogni punto $(x, y)$ del grafico è un vertice di un rettangolo che ha il vertice opposto in $(0, 0)$. La sua larghezza è $x$ e la sua altezza è $y$. Quindi la sua area è $x \times y$, cioè il prodotto costante. La @fig:ivp-rects mostra tre di questi rettangoli per gli imbianchini.

::: figure fig:ivp-rects {fig=s9-ivp-rects width=1}
Tre punti sulla curva $x \times y = 24$, ciascuno con il suo rettangolo da $(0, 0)$. (a) 2 per 12. (b) 4 per 6. (c) 8 per 3. I rettangoli hanno forme diverse e la stessa area, 24.
:::

È il modello con l'area della @sec:constant-product, disegnato sulla griglia. Un rettangolo alto e stretto e un rettangolo largo e basso possono avere la stessa area. Man mano che il vertice si sposta a destra lungo la curva, il rettangolo diventa più largo e più basso, e la sua area resta 24.

## La curva non incontra mai gli assi

::: proposition prop:ivp-no-axis (Il grafico non incontra gli assi)
Siano $x$ e $y$ inversamente proporzionali con prodotto costante $c$. Allora nessun punto del grafico sta su un asse, e il grafico non è una retta.
:::

::: proof
Un punto sull'asse verticale ha $x = 0$. Allora $x \times y = 0 \times y = 0$, qualunque sia $y$. Ma il prodotto deve essere $c$, e $c$ è maggiore di 0, perché $x$ e $y$ sono maggiori di 0. Quindi nessun punto del grafico ha $x = 0$. Allo stesso modo, un punto con $y = 0$ ha prodotto 0, quindi nessun punto del grafico sta sull'asse orizzontale.

Ora prendiamo i tre punti $(1, c)$, $(2, c \div 2)$ e $(4, c \div 4)$ del grafico. Dal primo punto al secondo, $x$ aumenta di 1 e $y$ diminuisce di $c \div 2$. Dal secondo punto al terzo, $x$ aumenta di 2, il doppio, quindi su una retta $y$ diminuirebbe di $2 \times (c \div 2) = c$. Invece $y$ diminuisce solo di $c \div 2 - c \div 4 = c \div 4$. Quindi i tre punti non stanno su un'unica retta.
:::

Puoi vedere la prima parte anche nella situazione. Con zero imbianchini la staccionata non si dipinge mai, quindi non esiste un punto per $x = 0$. E nessuna squadra di imbianchini finisce in 0 ore. Al crescere del numero di imbianchini, il tempo diventa sempre più piccolo, ma non è mai 0. La curva si avvicina sempre di più all'asse orizzontale senza toccarlo mai.

## Proporzionalità diretta e inversa a confronto

La @fig:ivp-two-graphs mostra i due tipi di grafico uno accanto all'altro. La tabella qui sotto riassume le differenze.

::: figure fig:ivp-two-graphs {fig=s9-ivp-two-graphs width=1}
Due grafici. (a) Una proporzionalità diretta, $y = 2 \times x$: una retta che sale e passa per $(0, 0)$. (b) Una proporzionalità inversa, $y = 12 \div x$: una curva che scende e non incontra gli assi.
:::

| | Proporzionalità diretta | Proporzionalità inversa |
| --- | --- | --- |
| Che cosa resta costante | $y \div x$ | $x \times y$ |
| Al crescere di $x$, $y$ | cresce | diminuisce |
| Forma del grafico | una retta | una curva |
| Passa per $(0, 0)$? | sì | no, non incontra mai un asse |

::: example ex:ivp-line-down (Un controesempio: una retta che scende)
Anche l'acqua che resta nel serbatoio della @fig:ivp-tank diminuisce al crescere del tempo. Ma i suoi punti stanno su una retta, e la retta incontra entrambi gli assi: in $(0, 60)$ quando il rubinetto si apre, e in $(6, 0)$ quando il serbatoio è vuoto. Un grafico che scende non è sempre una proporzionalità inversa. Se i punti stanno su una retta, o se il grafico incontra un asse, le quantità non sono inversamente proporzionali.
:::

::: pitfall pit:ivp-ruler (Unire i punti con il righello)
Kim segna i punti $(1, 12)$, $(2, 6)$ e $(4, 3)$ e unisce $(1, 12)$ a $(4, 3)$ con un solo segmento. Poi legge sul segmento il valore per $x = 2$ e trova 9, non 6. Il grafico di una proporzionalità inversa è curvo. Tra due punti lontani la curva sta sotto il segmento. Segna più punti e disegna una curva liscia.
:::

::: check chk:ivp-graphs
1. Le quantità $x$ e $y$ sono in proporzionalità inversa con $x \times y = 36$. Costruisci una tabella per $x = 1, 2, 3, 4, 6, 9, 12, 18$ e $36$, e segna i punti.
2. Sam dice: «Il mio grafico di una proporzionalità inversa passa per $(0, 10)$.» Spiega perché non può essere giusto.
3. Quali di questi punti stanno sulla curva $x \times y = 18$: $(2, 9)$, $(3, 5)$, $(6, 3)$, $(9, 2)$, $(18, 0)$?
:::
