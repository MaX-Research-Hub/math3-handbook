---
title: Dove una retta interseca gli assi
source: content/S14-linear-functions/03-slope-intercept/01-yeq-intercepts.md
source_hash: "0d4e5bc0"
translator: agent
reviewed_by: ""
---

Un taxi fa pagare 3 quando si sale, e 2 per ogni chilometro. La tariffa per un tragitto di $x$ km è $y = 2x + 3$. Per un tragitto di 0 km la tariffa è 3. Sul grafico, questo corrisponde al punto $(0, 3)$, dove la retta interseca l'asse verticale. Il numero 3 è il valore iniziale della situazione. Una retta non verticale interseca l'asse verticale in esattamente un punto, e quel punto ha un nome.

## Le due intercette

::: definition def:yeq-intercepts (Intercette) {lean="none: the school names for the second coordinate of the meeting point with the vertical axis and the first coordinate of the meeting point with the horizontal axis"}
Sia $L$ una retta nel piano cartesiano. Se $L$ incontra l'asse verticale in esattamente un punto $(0, b)$, il numero $b$ è l'**intercetta verticale** di $L$. Se $L$ incontra l'asse orizzontale in esattamente un punto $(a, 0)$, il numero $a$ è l'**intercetta orizzontale** di $L$.
:::

In Italia l'intercetta verticale si chiama anche ordinata all'origine. Quando diciamo «l'intercetta» senza altre parole, intendiamo quella verticale. Un'intercetta è un numero, non un punto. L'intercetta verticale 3 della retta del taxi appartiene al punto $(0, 3)$. Sull'asse verticale la prima coordinata è sempre 0, quindi basta il numero 3 per indicare il punto. Sull'asse orizzontale la seconda coordinata è sempre 0.

La @fig:yeq-intercepts mostra una retta con entrambe le intercette. La maggior parte delle rette le ha entrambe. Una retta orizzontale come $y = 4$ non incontra mai l'asse orizzontale, quindi non ha intercetta orizzontale. Una retta verticale come $x = -2$ non ha intercetta verticale. Una retta per l'origine ha intercetta orizzontale 0 e intercetta verticale 0.

::: figure fig:yeq-intercepts {fig=s14-yeq-intercepts width=0.55}
La retta $y = -\tfrac{1}{2}x + 2$. Incontra l'asse verticale in $(0, 2)$, quindi la sua intercetta verticale è 2. Incontra l'asse orizzontale in $(4, 0)$, quindi la sua intercetta orizzontale è 4.
:::

## Le intercette di y = mx + b

Per una retta data da un'equazione, troviamo le intercette con un po' di algebra. I punti sull'asse verticale sono i punti con prima coordinata 0. I punti sull'asse orizzontale sono i punti con seconda coordinata 0.

::: proposition prop:yeq-y-intercept (L'intercetta verticale di y = mx + b)
L'intercetta verticale della retta $y = mx + b$ è $b$.
:::

::: proof
Un punto dell'asse verticale ha prima coordinata 0. Il punto della retta con prima coordinata 0 ha seconda coordinata $m \times 0 + b = b$. Quindi la retta incontra l'asse verticale in $(0, b)$ e in nessun altro punto, perché a ogni valore in ingresso di una funzione lineare corrisponde un solo valore in uscita. L'intercetta verticale è quindi $b$.
:::

Quindi $b$ è il valore in uscita per il valore in ingresso 0, il valore iniziale del Capitolo 1. Per il taxi è la quota fissa 3, e per la candela è l'altezza iniziale 20.

::: proposition prop:yeq-x-intercept (L'intercetta orizzontale di y = mx + b)
Sia $m \neq 0$. L'intercetta orizzontale della retta $y = mx + b$ è la soluzione dell'equazione $mx + b = 0$, cioè il numero $-\tfrac{b}{m}$.
:::

::: proof
Un punto dell'asse orizzontale ha seconda coordinata 0. Quindi la retta incontra l'asse orizzontale nei punti $(x, 0)$ con $mx + b = 0$. Questa è un'[[linear-equation|equazione lineare]] in $x$. Sottrai $b$ da entrambi i membri: $mx = -b$. Dividi entrambi i membri per $m$, che non è 0: $x = -\tfrac{b}{m}$. L'equazione ha esattamente una soluzione, quindi la retta incontra l'asse orizzontale in esattamente un punto, e l'intercetta orizzontale è $-\tfrac{b}{m}$.
:::

Non c'è bisogno di memorizzare la formula $-\tfrac{b}{m}$. Basta porre $y = 0$ e risolvere. Quando $m = 0$, la retta $y = b$ è orizzontale. Se $b \neq 0$ non ha intercetta orizzontale, e se $b = 0$ coincide con l'asse orizzontale stesso.

::: example ex:yeq-find-intercepts (Trovare le intercette)
1. Per $y = 3x - 6$: l'intercetta verticale è $-6$. Poniamo $y = 0$: $3x - 6 = 0$, quindi $x = 2$. L'intercetta orizzontale è 2.
2. Per $y = -\tfrac{1}{2}x + 2$: l'intercetta verticale è 2. Poniamo $y = 0$: $-\tfrac{1}{2}x + 2 = 0$, quindi $\tfrac{1}{2}x = 2$ e $x = 4$. Questa è la retta della @fig:yeq-intercepts.
3. Per $y = 5x$: entrambe le intercette sono 0. La retta passa per l'origine.
4. Per $y = -7$: l'intercetta verticale è $-7$, e non c'è intercetta orizzontale.
:::

## Le intercette in una situazione

In una situazione, le due intercette rispondono spesso alle due domande naturali: da dove si parte, e quando si arriva a zero?

::: example ex:yeq-story (Un serbatoio che si svuota)
Un serbatoio contiene 600 litri d'acqua. Una pompa preleva 40 litri al minuto. Trova le intercette del grafico e di' cosa significano.

Passo 1. Scrivi la regola. Dopo $t$ minuti il serbatoio contiene $w = 600 - 40t$ litri, quindi $w = -40t + 600$.

Passo 2. L'intercetta verticale è 600. È l'acqua iniziale, per $t = 0$.

Passo 3. Poni $w = 0$: $-40t + 600 = 0$, quindi $40t = 600$ e $t = 15$. L'intercetta sull'asse $t$ è 15. Dopo 15 minuti il serbatoio è vuoto.

Passo 4. Verifica: $600 - 40 \times 15 = 600 - 600 = 0$.
:::

In una situazione le lettere spesso non sono $x$ e $y$. Allora le intercette prendono il nome dal loro asse: qui l'intercetta verticale sta sull'asse $w$, e quella orizzontale sull'asse $t$.

Non tutte le intercette hanno senso in una situazione. La retta del taxi $y = 2x + 3$ ha intercetta orizzontale pari a $-\tfrac{3}{2}$, perché $2 \times (-\tfrac{3}{2}) + 3 = 0$. Ma una corsa di $-\tfrac{3}{2}$ km non significa nulla. Il grafico della situazione inizia in $x = 0$, e comprende solo la parte della retta a destra dell'asse verticale.

::: pitfall pit:yeq-swap (Le due intercette confuse)
Leo trova l'intercetta orizzontale di $y = 3x - 6$ ponendo $x = 0$ e ottiene $-6$. Quella è l'intercetta verticale. Per trovare dove una retta interseca un asse, poni a 0 l'altra coordinata. L'intercetta orizzontale sta sull'asse orizzontale, dove $y = 0$. L'intercetta verticale sta sull'asse verticale, dove $x = 0$. Un rapido schizzo della retta aiuta a non confonderle.
:::

::: check chk:yeq-intercepts
1. Trova entrambe le intercette di $y = 4x + 8$ e di $y = -x + 5$.
2. Quale retta ha un'intercetta verticale ma nessuna intercetta orizzontale: $y = 2x$, $y = 3$, $x = 3$?
3. Un telefono ha il 90% della carica e perde il 6% ogni ora. Trova entrambe le intercette del grafico della carica rispetto al tempo, e di' cosa significano.
4. La retta $y = mx + 4$ ha intercetta orizzontale 2. Trova $m$.
:::
