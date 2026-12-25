---
title: Formule con la divisione
source: content/S11-expressions-and-equations/11-formulas/03-formulas-with-division.md
source_hash: "ce4c03a1"
translator: agent
reviewed_by: ""
---

Un viaggio è lungo $120$ km. Il tempo necessario dipende dalla velocità: a $60$ km all'ora servono $2$ ore, a $40$ km all'ora ne servono $3$. La @fig:for-speed-table elenca altre velocità.

::: figure fig:for-speed-table {fig=s11-for-speed-table width=0.85}
Il tempo $t$ in ore per un viaggio di $120$ km alla velocità $v$ in km all'ora. In ogni colonna $v \cdot t = 120$. Per $v = 0$ non c'è nessun tempo: l'auto non arriva mai.
:::

La velocità è la distanza divisa per il tempo: $v = \frac{d}{t}$. In ogni colonna della tabella, $v \cdot t = 120$. Quindi il tempo è la distanza divisa per la velocità: $t = \frac{120}{v}$. Ora ricaviamo questa formula inversa con le lettere.

::: example ex:for-time-subject (Ricavare t da v = d/t)
Ricava $t$ da $v = \frac{d}{t}$. Qui $t > 0$ e $v > 0$.

$$
\begin{aligned} v&=\frac{d}{t}&& \text{inizio}\\ vt&=d&& \text{moltiplica per } t\\ t&=\frac{d}{v}&& \text{dividi per } v \end{aligned}
$$

Verifica con la tabella: $d = 120$ e $v = 40$ danno $t = \frac{120}{40} = 3$. Copri la parte destra e rifai i passi.
:::

La lettera $t$ stava sotto la linea di frazione. Il primo passo la porta via da lì: moltiplica entrambi i membri per $t$. Poi $t$ è un fattore, e una divisione per $v$ la lascia da sola.

::: proposition prop:for-divide-subject (Ricavare t da v = d/t)
Siano $d$, $v$, $t$ numeri con $t \ne 0$ e $v \ne 0$. Allora $v = \frac{d}{t}$ è vero esattamente quando $t = \frac{d}{v}$ è vero.
:::

::: proof
Supponiamo che $v = \frac{d}{t}$. Moltiplichiamo entrambi i membri per $t$: $vt = d$. Dividiamo entrambi i membri per $v$, il che è lecito perché $v \ne 0$: $t = \frac{d}{v}$. Ora supponiamo che $t = \frac{d}{v}$. Moltiplichiamo entrambi i membri per $v$: $tv = d$. Dividiamo entrambi i membri per $t$, il che è lecito perché $t \ne 0$: $v = \frac{d}{t}$.
:::

::: lean prop:for-divide-subject
:::

## Un aiuto per la memoria

Molti studenti disegnano il triangolo della @fig:for-triangle. Copri la lettera che vuoi trovare. Le altre due lettere ti mostrano la formula: affiancate si moltiplicano, una sopra l'altra si dividono.

::: figure fig:for-triangle {fig=s11-for-triangle width=0.85}
(a) Il triangolo con $d$ in alto e $v$, $t$ in basso. (b) Copri $d$: vedi $vt$. (c) Copri $v$: vedi $d$ sopra $t$. (d) Copri $t$: vedi $d$ sopra $v$.
:::

Il triangolo ti aiuta a ricordare, ma non spiega il perché. Il perché sta nei due passi della dimostrazione: moltiplica entrambi i membri, dividi entrambi i membri. Il triangolo funziona solo per una formula con un prodotto di due lettere, come $d = vt$ o $A = lw$. Non vale per $F = 1.8C + 32$, perché quella formula aggiunge anche un numero. I passi sui due membri funzionano per ogni formula.

::: pitfall pit:for-divide-zero (Non dividere per una lettera che può essere 0)
Guarda questo ragionamento sbagliato: $0 \cdot 2 = 0 \cdot 5$, quindi dividi entrambi i membri per $0$ e ottieni $2 = 5$. La divisione per $0$ è il passo sbagliato. Quando dividi entrambi i membri per una lettera, quella lettera non deve essere $0$. Da $A = lw$ si ottiene $w = \frac{A}{l}$ solo per $l \ne 0$. Per il viaggio, $t = \frac{120}{v}$ non ha valore per $v = 0$, come mostra l'ultima colonna della @fig:for-speed-table.
:::

::: pitfall pit:for-wrong-inverse (Usa l'operazione inversa giusta)
Da $v = \frac{d}{t}$ alcuni studenti scrivono $t = dv$ o $t = \frac{v}{d}$. Verifica con $d = 120$, $t = 2$ e $v = 60$. Allora $dv = 7200$ e $\frac{v}{d} = 0.5$, ma $t = 2$. Solo $t = \frac{d}{v} = \frac{120}{60} = 2$ supera la verifica. Una verifica con i numeri scopre subito l'errore.
:::

::: example ex:for-mean (Ricavare b dalla media)
La media di due voti $a$ e $b$ è $m = \frac{a + b}{2}$. Ricava $b$.

$$
\begin{aligned} m&=\frac{a+b}{2}&& \text{inizio}\\ 2m&=a+b&& \text{moltiplica per 2}\\ 2m-a&=b&& \text{togli } a\\ b&=2m-a&& \text{scambia i membri} \end{aligned}
$$

Verifica: se $a = 12$ e vuoi la media $m = 15$, serve $b = 30 - 12 = 18$. Infatti $\frac{12 + 18}{2} = 15$.
:::

::: check chk:for-division
1. Ricava $d$ da $v = \frac{d}{t}$.
2. Un viaggio di $150$ km richiede $t$ ore a $50$ km all'ora. Trova $t$ con una formula.
3. Ricava $l$ da $A = lw$. Per quale valore di $w$ non si può fare?
4. Un amico scrive $t = \frac{v}{d}$ da $v = \frac{d}{t}$. Mostra con i numeri che è sbagliato.
:::
