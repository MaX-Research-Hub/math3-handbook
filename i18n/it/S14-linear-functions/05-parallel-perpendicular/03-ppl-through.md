---
title: Rette per un punto
source: content/S14-linear-functions/05-parallel-perpendicular/03-ppl-through.md
source_hash: "da80b13e"
translator: agent
reviewed_by: ""
---

Un agricoltore ha un canale rettilineo e una casa lì accanto. Vuole scavare il canale di scolo più breve dalla casa al canale. Da S12 sappiamo che il percorso più breve da un punto a una retta è la perpendicolare. Quindi gli serve la retta per la sua casa perpendicolare al canale, e il punto in cui questa incontra il canale. In questa sezione scriviamo le equazioni delle rette per un punto dato, parallele o perpendicolari a una retta data. Poi le usiamo per trovare il percorso più breve verso una retta e l'asse di un segmento.

## La perpendicolare per un punto

La Sezione 1 ha trovato la parallela per un punto. La perpendicolare è altrettanto facile da scrivere, una volta nota la sua pendenza.

::: proposition prop:ppl-perp-through (La perpendicolare per un punto)
Sia $L$ la retta $y = mx + b$ e sia $P = (x_1, y_1)$ un punto qualsiasi.

1. Se $m \neq 0$, la retta per $P$ perpendicolare a $L$ è $y - y_1 = -\tfrac{1}{m}(x - x_1)$.
2. Se $m = 0$, cioè se $L$ è orizzontale, la retta per $P$ perpendicolare a $L$ è la retta verticale $x = x_1$.
:::

::: proof
1. Sia $K$ la retta $y - y_1 = -\tfrac{1}{m}(x - x_1)$. Passa per $P$ e, per il Capitolo 4, la sua pendenza è $-\tfrac{1}{m}$. Poiché $m \times (-\tfrac{1}{m}) = -1$, la retta $K$ è perpendicolare a $L$ per il @thm:ppl-perp. Per $P$ passa una sola perpendicolare a $L$, per S12, quindi è proprio $K$.

2. La retta $L$ è orizzontale e la retta verticale $x = x_1$ passa per $P$. Una retta orizzontale e una retta verticale sono perpendicolari, come i due assi. Anche qui passa una sola perpendicolare per $P$.
:::

La @fig:ppl-through mostra la retta $y = 2x - 1$, un punto $P = (7, 3)$ e le due rette per $P$: la parallela e la perpendicolare.

::: figure fig:ppl-through {fig=s14-ppl-through width=0.6}
La retta $y = 2x - 1$ e il punto $P = (7, 3)$. La retta tratteggiata per $P$ le è parallela, $y = 2x - 11$. L'altra retta per $P$ le è perpendicolare e la incontra in $(3, 5)$, il punto della retta più vicino a $P$.
:::

::: example ex:ppl-shortest (Il percorso più breve verso una retta)
Il canale è la retta $y = 2x - 1$ e la casa si trova in $P = (7, 3)$, con l'unità di 10 m. Trova il punto del canale più vicino alla casa e la lunghezza del canale di scolo.

Passo 1. Il canale ha pendenza 2. La pendenza del canale di scolo è l'opposto del reciproco, $-\tfrac{1}{2}$.

Passo 2. Il canale di scolo sta sulla retta $y - 3 = -\tfrac{1}{2}(x - 7)$, cioè $y = -\tfrac{1}{2}x + \tfrac{13}{2}$.

Passo 3. Il canale di scolo incontra il canale dove $2x - 1 = -\tfrac{1}{2}x + \tfrac{13}{2}$. Aggiungi $\tfrac{1}{2}x + 1$ a entrambi i membri: $\tfrac{5}{2}x = \tfrac{15}{2}$, quindi $x = 3$. Allora $y = 2 \times 3 - 1 = 5$. Il punto più vicino è $(3, 5)$.

Passo 4. Da $(7, 3)$ a $(3, 5)$ la variazione orizzontale è $-4$ e la variazione verticale è 2. Per la distanza nel piano cartesiano di S12, la lunghezza è $\sqrt{4^{2} + 2^{2}} = \sqrt{20}$ unità. Con 10 m per unità, sono $\sqrt{20} \times 10 = \sqrt{2000}$ m. Poiché $44^{2} = 1936$ e $45^{2} = 2025$, la lunghezza è compresa tra 44 m e 45 m.
:::

La parallela per $P$ è più semplice: ha la stessa pendenza 2, quindi è $y - 3 = 2(x - 7)$, cioè $y = 2x - 11$.

::: example ex:ppl-vertical-case (Un controesempio)
Trova la retta per $(3, -2)$ perpendicolare alla retta $x = 5$. La regola «prendi l'opposto del reciproco della pendenza» non si applica, perché la retta verticale $x = 5$ non ha pendenza. Una retta perpendicolare a una retta verticale è orizzontale. Quindi la risposta è $y = -2$. La formula della @prop:ppl-perp-through richiede una retta con pendenza diversa da 0.
:::

## Il punto medio di un segmento

Per trovare l'asse di un segmento, abbiamo bisogno del suo punto medio.

::: proposition prop:ppl-midpoint (Il punto medio)
Siano $A = (x_1, y_1)$ e $B = (x_2, y_2)$ due punti. Il punto
$$M = \left(\frac{x_1 + x_2}{2}, \frac{y_1 + y_2}{2}\right)$$
sta sul segmento $AB$ ed equidista da $A$ e da $B$.
:::

::: proof
Da $A$ a $M$ lo spostamento è $\frac{x_1 + x_2}{2} - x_1 = \frac{x_2 - x_1}{2}$ in orizzontale e $\frac{y_2 - y_1}{2}$ in verticale. Da $M$ a $B$ lo spostamento è $x_2 - \frac{x_1 + x_2}{2} = \frac{x_2 - x_1}{2}$ in orizzontale e $\frac{y_2 - y_1}{2}$ in verticale, lo stesso. Quindi lo spostamento da $A$ a $B$ è lo spostamento da $A$ a $M$ fatto due volte, e $M$ sta sul segmento $AB$, tra $A$ e $B$.

Se lo spostamento non ha componente orizzontale o non ha componente verticale, allora $AM$ e $MB$ sono due metà di un segmento orizzontale o verticale e hanno la stessa lunghezza. Altrimenti $AM$ e $MB$ sono le ipotenuse di due triangoli rettangoli con cateti uguali, $\left|\frac{x_2 - x_1}{2}\right|$ e $\left|\frac{y_2 - y_1}{2}\right|$. Per S12 questi triangoli sono congruenti, quindi $AM = MB$.
:::

Le coordinate del punto medio sono la media delle prime coordinate e la media delle seconde coordinate. Per esempio, il punto medio di $(1, 2)$ e $(5, 4)$ è $\left(\frac{1 + 5}{2}, \frac{2 + 4}{2}\right) = (3, 3)$.

## L'asse di un segmento

Ricorda da S12 che l'asse di un segmento è la retta perpendicolare al segmento nel suo punto medio. Ogni punto di questa retta equidista da un estremo e dall'altro del segmento.

::: example ex:ppl-bisector (Trovare l'asse di un segmento)
Trova l'asse del segmento da $A = (1, 2)$ a $B = (5, 4)$. La @fig:ppl-bisector lo mostra.

Passo 1. Il punto medio è $M = (3, 3)$.

Passo 2. La pendenza di $AB$ è $\frac{4 - 2}{5 - 1} = \tfrac{1}{2}$, quindi la pendenza della perpendicolare è $-2$.

Passo 3. La retta per $M$ con pendenza $-2$ è $y - 3 = -2(x - 3)$, cioè $y = -2x + 9$.

Passo 4. Verifica con un punto della retta, come $C = (4, 1)$. Con la distanza di S12, $CA^{2} = 3^{2} + 1^{2} = 10$ e $CB^{2} = 1^{2} + 3^{2} = 10$. Quindi $C$ equidista da $A$ e da $B$.
:::

::: figure fig:ppl-bisector {fig=s14-ppl-bisector width=0.55}
Il segmento da $A = (1, 2)$ a $B = (5, 4)$, il suo punto medio $M = (3, 3)$ e il suo asse $y = -2x + 9$. Il punto $C = (4, 1)$ dell'asse equidista da $A$ e da $B$.
:::

::: pitfall pit:ppl-old-intercept (La vecchia intercetta)
Hoa vuole la retta per $(2, 5)$ perpendicolare a $y = 2x + 3$. Scrive $y = -\tfrac{1}{2}x + 3$. Ha trovato la pendenza giusta, ma ha tenuto l'intercetta 3 della vecchia retta. La sua retta non passa per $(2, 5)$, poiché $-\tfrac{1}{2} \times 2 + 3 = 2$. La nuova retta ha la sua intercetta. Trovala dal punto dato con la forma punto-pendenza: $y - 5 = -\tfrac{1}{2}(x - 2)$, quindi $y = -\tfrac{1}{2}x + 6$.
:::

::: check chk:ppl-through
1. Scrivi la retta per $(2, -1)$ perpendicolare a $y = -4x + 3$.
2. Scrivi la retta per $(-3, 4)$ parallela a $2x - y = 7$, e la retta per lo stesso punto perpendicolare a quella retta.
3. Trova il punto medio di $(-2, 5)$ e $(6, -1)$.
4. Trova l'asse del segmento da $(0, 0)$ a $(4, 2)$.
:::
