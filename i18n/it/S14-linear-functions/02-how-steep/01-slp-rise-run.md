---
title: Variazione verticale e variazione orizzontale
source: content/S14-linear-functions/02-how-steep/01-slp-rise-run.md
source_hash: "4bc44b01"
translator: agent
reviewed_by: ""
---

Una formica cammina su una griglia dal punto $P = (1, 2)$ al punto $Q = (5, 4)$. Possiamo descrivere il suo percorso in due parti. Prima va di 4 unità verso destra, dalla prima coordinata 1 alla prima coordinata 5. Poi va di 2 unità verso l'alto, dalla seconda coordinata 2 alla seconda coordinata 4. La @fig:slp-rise-run mostra le due parti come i cateti di un triangolo rettangolo sotto il segmento $PQ$.

::: figure fig:slp-rise-run {fig=s14-slp-rise-run width=0.6}
Da $P = (1, 2)$ a $Q = (5, 4)$. Il cateto orizzontale del triangolo colorato è la variazione orizzontale, 4. Il cateto verticale è la variazione verticale, 2. La pendenza da $P$ a $Q$ è $2 \div 4 = \tfrac{1}{2}$.
:::

La formica sale di 2 unità percorrendone 4 in orizzontale, quindi sale di $\tfrac{1}{2}$ unità per ogni unità in orizzontale. Come per le rampe all'inizio del capitolo, questo [[unit-rate|tasso unitario]] misura quanto è ripido il percorso. In questa sezione diamo un nome a questi tre numeri.

## La variazione verticale, la variazione orizzontale e la pendenza

La variazione in orizzontale e la variazione in verticale sono differenze tra coordinate. Possono essere negative, così indicano anche la direzione.

::: definition def:slp-rise-run (Variazione verticale e variazione orizzontale) {lean="none: the school names for the differences of the coordinates of two points; Mathlib writes them as q.1 - p.1 and q.2 - p.2"}
Siano $P = (x_1, y_1)$ e $Q = (x_2, y_2)$ due punti del piano cartesiano. La **variazione orizzontale** da $P$ a $Q$ è la variazione della prima coordinata, $x_2 - x_1$. La **variazione verticale** da $P$ a $Q$ è la variazione della seconda coordinata, $y_2 - y_1$.
:::

I numeri piccoli sotto le lettere sono indici. Il punto $P$ ha coordinate $x_1$ e $y_1$, e il punto $Q$ ha coordinate $x_2$ e $y_2$. Leggiamo $x_1$ come «x uno» e $x_2$ come «x due».

Una variazione orizzontale positiva significa che ci si muove verso destra, e una variazione orizzontale negativa significa che ci si muove verso sinistra. Una variazione verticale positiva significa che si sale, e una variazione verticale negativa significa che si scende. Una variazione verticale pari a 0 significa che i due punti si trovano alla stessa altezza.

::: definition def:slp-slope (Pendenza tra due punti) {lean="none: the quotient of the rise by the run; Mathlib has slope f a b for a function f, and the school form for two points is the same quotient"}
Siano $P = (x_1, y_1)$ e $Q = (x_2, y_2)$ due punti con $x_1 \neq x_2$. La **pendenza** da $P$ a $Q$ è la variazione verticale divisa per la variazione orizzontale:
$$\text{pendenza} = \frac{\text{variazione verticale}}{\text{variazione orizzontale}} = \frac{y_2 - y_1}{x_2 - x_1}.$$
:::

La pendenza è la variazione verticale per ogni unità di variazione orizzontale. Quando la pendenza è $\tfrac{1}{2}$, il percorso sale di $\tfrac{1}{2}$ unità per ogni unità in orizzontale. Quando la pendenza è $-3$, scende di 3 unità per ogni unità in orizzontale.

Abbiamo bisogno di $x_1 \neq x_2$, perché non si può dividere per 0. Quando i due punti hanno la stessa prima coordinata, uno si trova esattamente sopra l'altro. La variazione orizzontale è 0 e non c'è pendenza da uno all'altro.

::: example ex:slp-first (Pendenze dalle coordinate)
1. Da $(1, 2)$ a $(5, 4)$: la variazione orizzontale è $5 - 1 = 4$ e la variazione verticale è $4 - 2 = 2$. La pendenza è $\tfrac{2}{4} = \tfrac{1}{2}$.
2. Da $(0, 3)$ a $(2, -1)$: la variazione orizzontale è $2 - 0 = 2$ e la variazione verticale è $(-1) - 3 = -4$. La pendenza è $\tfrac{-4}{2} = -2$. Il percorso scende verso destra.
3. Da $(-2, 5)$ a $(4, 5)$: la variazione orizzontale è $4 - (-2) = 6$ e la variazione verticale è $5 - 5 = 0$. La pendenza è $\tfrac{0}{6} = 0$. Il percorso è piano.
4. Da $(3, -1)$ a $(3, 6)$: la variazione orizzontale è $3 - 3 = 0$. Non c'è pendenza, perché il percorso va dritto verso l'alto.
:::

L'ultimo caso è il controesempio della definizione. Un percorso verticale è il più ripido possibile, ma la divisione per 0 non dà nessun numero. Quindi diciamo che non ha pendenza. È sbagliato dire che la sua pendenza è 0. La pendenza 0 appartiene al percorso piano del caso 3.

## L'ordine dei due punti

Possiamo camminare da $P$ a $Q$ oppure da $Q$ a $P$. La variazione orizzontale e la variazione verticale cambiano segno. La pendenza cambia?

::: proposition prop:slp-order (L'ordine non conta)
Siano $P$ e $Q$ due punti con prime coordinate diverse. La pendenza da $P$ a $Q$ è uguale alla pendenza da $Q$ a $P$.
:::

::: proof
Siano $P = (x_1, y_1)$ e $Q = (x_2, y_2)$. Da $Q$ a $P$, la variazione orizzontale è $x_1 - x_2 = -(x_2 - x_1)$ e la variazione verticale è $y_1 - y_2 = -(y_2 - y_1)$. Quindi sia la variazione orizzontale sia la variazione verticale sono gli opposti di quelle da $P$ a $Q$. Quando dividiamo un numero per un numero e cambiamo il segno a entrambi, il quoziente non cambia: $\frac{-a}{-c} = \frac{a}{c}$. Quindi le due pendenze sono uguali.
:::

Quindi possiamo parlare della pendenza tra $P$ e $Q$, in qualsiasi ordine. Nella @fig:slp-rise-run la formica torna indietro da $Q$ a $P$: la variazione orizzontale è $-4$, la variazione verticale è $-2$ e la pendenza è di nuovo $\frac{-2}{-4} = \tfrac{1}{2}$. I due segni ci dicono che la formica va a sinistra e verso il basso. La pendenza ci dice quanto è ripido il percorso, e questo non dipende dalla direzione del cammino.

Quello che non dobbiamo fare è prendere i punti in un ordine al numeratore e nell'altro ordine al denominatore. Il quoziente $\frac{y_2 - y_1}{x_1 - x_2}$ ha il segno sbagliato. Prendi entrambe le differenze a partire dallo stesso punto iniziale.

::: example ex:slp-method (Calcolare una pendenza passo dopo passo)
Calcola la pendenza tra $A = (-3, 4)$ e $B = (5, -2)$.

Passo 1. Scegli il punto iniziale. Partiamo da $A$, quindi $x_1 = -3$, $y_1 = 4$, $x_2 = 5$ e $y_2 = -2$.

Passo 2. Calcola la variazione orizzontale: $x_2 - x_1 = 5 - (-3) = 8$.

Passo 3. Calcola la variazione verticale: $y_2 - y_1 = (-2) - 4 = -6$.

Passo 4. Dividi e semplifica: $\frac{-6}{8} = -\tfrac{3}{4}$.

Passo 5. Verifica con l'altro ordine. Da $B$ ad $A$ la variazione orizzontale è $(-3) - 5 = -8$ e la variazione verticale è $4 - (-2) = 6$. La pendenza è $\frac{6}{-8} = -\tfrac{3}{4}$. Le due risposte coincidono. Il percorso da $A$ a $B$ scende di $\tfrac{3}{4}$ unità per ogni unità in orizzontale.
:::

## Torniamo alle rampe

Ora possiamo confrontare le due rampe dell'introduzione con le nuove parole. Metti l'inizio di ogni rampa nell'origine. La rampa A va da $(0, 0)$ a $(5, 2)$, quindi la sua variazione orizzontale è 5, la sua variazione verticale è 2 e la sua pendenza è $\tfrac{2}{5}$. La rampa B va da $(0, 0)$ a $(8, 3)$, quindi la sua pendenza è $\tfrac{3}{8}$.

Per confrontare le due frazioni, scrivile con denominatore comune 40: $\tfrac{2}{5} = \tfrac{16}{40}$ e $\tfrac{3}{8} = \tfrac{15}{40}$. Quindi la rampa A ha la pendenza maggiore. È più ripida, ma di poco. In molti paesi, una rampa per le sedie a rotelle deve avere una pendenza di al massimo $\tfrac{1}{12}$. Entrambe le rampe sono troppo ripide per rispettare questa norma. Una rampa con pendenza $\tfrac{1}{12}$ che sale di 2 m ha bisogno di una variazione orizzontale di 24 m.

Nella vita quotidiana la pendenza di una strada è spesso espressa in percentuale. Un cartello che indica 8% significa che la strada sale di 8 m per ogni 100 m in orizzontale, una pendenza di $\tfrac{8}{100} = 0.08$. Una rampa con pendenza $\tfrac{1}{12}$ ha una pendenza percentuale di circa 8%.

::: pitfall pit:slp-swap (Variazione orizzontale fratto variazione verticale)
Mai calcola la pendenza da $(1, 2)$ a $(5, 4)$ come $\frac{5 - 1}{4 - 2} = 2$. Ha diviso la variazione orizzontale per la variazione verticale. Il suo numero dice che il percorso avanza di 2 unità in orizzontale per ogni unità in verticale, che è un'altra cosa. Nella pendenza la variazione della seconda coordinata sta sempre al numeratore: la variazione verticale sopra, quella orizzontale sotto. Un controllo rapido è confrontare con la pendenza 1. Il percorso nella @fig:slp-rise-run è meno ripido di un percorso con pendenza 1, quindi la sua pendenza deve essere minore di 1.
:::

::: check chk:slp-rise-run
1. Calcola la variazione orizzontale, la variazione verticale e la pendenza da $(2, 1)$ a $(6, 9)$.
2. Calcola la pendenza tra $(-1, 3)$ e $(3, -5)$. Poi calcolala di nuovo con i punti nell'altro ordine.
3. Tra quali due di questi punti non c'è pendenza: $(4, 2)$, $(4, -7)$, $(0, 2)$? Tra quali due la pendenza è 0?
4. Una strada sale di 30 m su 400 m in orizzontale. Calcola la sua pendenza come frazione e come percentuale.
:::
