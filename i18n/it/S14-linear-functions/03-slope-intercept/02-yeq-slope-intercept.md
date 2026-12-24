---
title: La forma esplicita
source: content/S14-linear-functions/03-slope-intercept/02-yeq-slope-intercept.md
source_hash: "b91404ac"
translator: agent
reviewed_by: ""
---

L'equazione $y = -\tfrac{1}{2}x + 2$ ci dice subito due cose sulla sua retta: la retta interseca l'asse verticale in 2 e scende di $\tfrac{1}{2}$ unità per ogni unità verso destra. Con queste due informazioni possiamo disegnare la retta senza usare una tabella. E quando vediamo una retta su una griglia, possiamo leggere queste due informazioni e scrivere la sua equazione. Questa sezione mostra che le due informazioni si combinano sempre in questo modo.

## La forma y = mx + b

::: definition def:yeq-form (Forma esplicita) {lean="none: the school name for writing a line as the graph of x to m times x plus b, with the slope m and the y-intercept b"}
Un'equazione $y = mx + b$, dove $m$ e $b$ sono numeri, è in **forma esplicita**. La sua retta ha pendenza $m$ e intercetta verticale $b$.
:::

La forma ci dice subito che cosa sono i due numeri. Il numero davanti a $x$ è la pendenza, e il numero aggiunto alla fine è l'intercetta. Ecco alcune equazioni in forma esplicita, con i due numeri.

1. $y = 4x - 1$: la pendenza è 4 e l'intercetta è $-1$.
2. $y = -x + 7$: la pendenza è $-1$ e l'intercetta è 7.
3. $y = \tfrac{2}{3}x$: la pendenza è $\tfrac{2}{3}$ e l'intercetta è 0.
4. $y = 5$: la pendenza è 0 e l'intercetta è 5. Possiamo scriverla come $y = 0x + 5$.

L'equazione $y = 3 - 2x$ non è scritta in forma esplicita, ma possiamo metterla in quella forma: $y = -2x + 3$. L'equazione $x = 4$ non si può scrivere in questa forma. La sua retta è verticale: ne parliamo nella Sezione 3.

## Ogni retta non verticale ha una di queste equazioni

Il Capitolo 2 ha mostrato che ogni equazione $y = mx + b$ dà una retta. Ora facciamo il percorso inverso, dalla retta all'equazione.

::: theorem thm:yeq-unique (L'equazione di una retta)
Sia $L$ una retta non verticale. Sia $m$ la sua pendenza e sia $b$ la sua intercetta. Allora $L$ è il grafico di $y = mx + b$. Nessun'altra equazione in forma esplicita ha per grafico $L$.
:::

::: proof
La retta $L$ non è verticale, quindi interseca l'asse verticale in esattamente un punto $A = (0, b)$. Quindi l'intercetta $b$ esiste. La retta $L$ ha anche una pendenza $m$, per il Capitolo 2.

Sia $B = (1, m + b)$. La pendenza da $A$ a $B$ è $\frac{(m + b) - b}{1 - 0} = m$. Per il criterio del Capitolo 2 per un punto su una retta, $B$ sta su $L$. Quindi $L$ è la retta per $A$ e $B$. Per il teorema principale del Capitolo 2, il grafico di $y = mx + b$ è anch'esso la retta per $A$ e $B$. Per due punti distinti passa una sola retta. Quindi $L$ è il grafico di $y = mx + b$.

Ora supponiamo che $L$ sia anche il grafico di $y = m'x + b'$. Per la @prop:yeq-y-intercept l'intercetta di questo grafico è $b'$, e per il Capitolo 2 la sua pendenza è $m'$. Ma la retta $L$ ha una sola intercetta e una sola pendenza. Quindi $b' = b$ e $m' = m$, e le due equazioni coincidono.
:::

Ogni retta non verticale ha un «nome» $y = mx + b$, e due nomi diversi danno due rette diverse. È per questo che possiamo parlare di «l'equazione» di una retta.

## Da un'equazione a una retta

Per disegnare $y = mx + b$, parti dall'intercetta e spostati seguendo la pendenza, come nel Capitolo 2.

::: example ex:yeq-draw (Disegnare una retta dalla sua equazione)
Disegna la retta $y = \tfrac{3}{4}x - 2$, come nella @fig:yeq-draw.

Passo 1. Leggi i due numeri. L'intercetta è $-2$ e la pendenza è $\tfrac{3}{4}$.

Passo 2. Segna il punto $(0, -2)$ sull'asse verticale.

Passo 3. La pendenza $\tfrac{3}{4}$ significa una variazione orizzontale di 4 con una variazione verticale di 3. Spostati di 4 verso destra e di 3 verso l'alto, fino a $(4, 1)$. Ripeti, e arrivi a $(8, 4)$.

Passo 4. Traccia la retta per i punti. Controlla un punto nell'equazione: $\tfrac{3}{4} \times 4 - 2 = 3 - 2 = 1$.
:::

::: figure fig:yeq-draw {fig=s14-yeq-draw width=0.6}
La retta $y = \tfrac{3}{4}x - 2$. Si parte dall'intercetta $-2$, poi ci si sposta di 4 verso destra e di 3 verso l'alto, due volte.
:::

## Da una retta a un'equazione

Per scrivere l'equazione di una retta dal suo grafico, leggi l'intercetta e trova la pendenza usando due punti della retta che stanno sui nodi della griglia.

::: example ex:yeq-read (Leggere un'equazione da un grafico)
La @fig:yeq-read mostra una retta. Scrivi la sua equazione.

Passo 1. La retta interseca l'asse verticale in $(0, 3)$. Quindi $b = 3$.

Passo 2. Trova un secondo punto della retta su un nodo della griglia. La retta passa per $(2, -2)$.

Passo 3. La pendenza da $(0, 3)$ a $(2, -2)$ è $\frac{(-2) - 3}{2 - 0} = -\tfrac{5}{2}$.

Passo 4. L'equazione è $y = -\tfrac{5}{2}x + 3$.

Passo 5. Controlla con un terzo punto. La retta passa per $(4, -7)$, e $-\tfrac{5}{2} \times 4 + 3 = -10 + 3 = -7$.
:::

::: figure fig:yeq-read {fig=s14-yeq-read width=0.5}
Una retta per $(0, 3)$, $(2, -2)$ e $(4, -7)$. La sua intercetta è 3 e la sua pendenza è $-\tfrac{5}{2}$.
:::

Quando la retta non interseca l'asse verticale su un nodo della griglia, non possiamo leggere bene $b$ dal disegno. Allora usiamo due punti sui nodi per trovare la pendenza, e calcoliamo $b$. Il Capitolo 4 fa questo in generale.

::: example ex:yeq-not-form (Un controesempio)
L'equazione $y = x^{2} + 1$ ha la forma «qualcosa più 1», ma non è in forma esplicita. Il suo membro di destra non è un numero per $x$ più un numero. Il suo grafico non è una retta: la pendenza da $(0, 1)$ a $(1, 2)$ è 1, e la pendenza da $(0, 1)$ a $(2, 5)$ è 2. Anche l'equazione $y = \tfrac{2}{x}$ non è in forma esplicita, perché $x$ è al denominatore.
:::

::: pitfall pit:yeq-sign-of-b (Il segno di b)
Mai legge l'intercetta di $y = 3x - 4$ come 4. Ma $3x - 4 = 3x + (-4)$, quindi $b = -4$, e la retta interseca l'asse verticale sotto l'origine. Il segno meno fa parte del numero. Allo stesso modo, la pendenza di $y = -x + 2$ è $-1$, non 1 e non 0.
:::

::: check chk:yeq-form
1. Scrivi la pendenza e l'intercetta di $y = -3x + 5$, $y = x - 8$, $y = 6 - \tfrac{1}{2}x$ e $y = -2$.
2. Disegna la retta $y = -\tfrac{2}{3}x + 1$ usando l'intercetta e la pendenza.
3. Una retta passa per $(0, -1)$ e $(3, 5)$. Scrivi la sua equazione.
4. Scrivi l'equazione della retta con pendenza 0 per $(4, -6)$.
:::
