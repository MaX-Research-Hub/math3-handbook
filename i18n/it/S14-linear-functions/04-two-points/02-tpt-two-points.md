---
title: Due punti
source: content/S14-linear-functions/04-two-points/02-tpt-two-points.md
source_hash: "aed49ea7"
translator: agent
reviewed_by: ""
---

Per due punti possiamo tracciare una retta con un righello, e una sola. Quindi due punti ci dicono tutto su una retta. Ma come si passa dai due punti all'equazione della retta? E se prendiamo altri due punti della stessa retta, otteniamo la stessa equazione? In questa sezione rispondiamo a entrambe le domande. La risposta alla seconda è «sì», e lo dimostriamo con l'algebra.

## Prima la pendenza, poi l'equazione

Prendi i punti $(1, 2)$ e $(3, 8)$. Una retta non verticale per questi punti ha un'equazione $y = mx + b$. Troviamo prima $m$, e poi $b$.

::: example ex:tpt-two (La retta per due punti)
Scrivi l'equazione della retta passante per $(1, 2)$ e $(3, 8)$. La @fig:tpt-two-points mostra la retta.

Passo 1. Trova la pendenza dal primo punto al secondo: $m = \frac{8 - 2}{3 - 1} = \frac{6}{2} = 3$.

Passo 2. Usa un punto e la pendenza nella forma punto-pendenza: $y - 2 = 3(x - 1)$.

Passo 3. Sviluppa e risolvi rispetto a $y$: $y - 2 = 3x - 3$, quindi $y = 3x - 1$.

Passo 4. Verifica con l'altro punto: $3 \times 3 - 1 = 9 - 1 = 8$. Il punto $(3, 8)$ sta sulla retta.
:::

::: figure fig:tpt-two-points {fig=s14-tpt-two-points width=0.55}
La retta per $(1, 2)$ e $(3, 8)$. La variazione orizzontale è 2 e la variazione verticale è 6, quindi la pendenza è 3. La retta interseca l'asse verticale in $-1$, e la sua equazione è $y = 3x - 1$.
:::

Nel Passo 2 avremmo potuto usare anche il punto $(3, 8)$: $y - 8 = 3(x - 3)$, quindi $y = 3x - 9 + 8 = 3x - 1$. Il risultato è lo stesso. Nel Passo 4 abbiamo verificato il punto che non avevamo usato nel Passo 2. Questo controllo costa poco e individua la maggior parte degli errori di segno.

Invece della forma punto-pendenza, possiamo trovare $b$ direttamente. Sostituisci un punto in $y = 3x + b$: $2 = 3 \times 1 + b$, quindi $b = -1$. È lo stesso lavoro, in un ordine diverso.

## Il teorema

Ora facciamo lo stesso lavoro con le lettere. Questo mostra che il metodo funziona sempre e che dà una sola risposta.

::: theorem thm:tpt-two-points (La retta per due punti)
Siano $P = (x_1, y_1)$ e $Q = (x_2, y_2)$ due punti con $x_1 \neq x_2$. Esiste esattamente un'equazione $y = mx + b$ il cui grafico passa per entrambi i punti. I suoi coefficienti sono
$$m = \frac{y_2 - y_1}{x_2 - x_1} \quad \text{e} \quad b = y_1 - m x_1.$$
Il suo grafico è la retta per $P$ e $Q$.
:::

::: proof
Mostriamo prima che esiste al più un'equazione di questo tipo. Supponi che il grafico di $y = mx + b$ passi per $P$ e $Q$. Allora
$$y_1 = m x_1 + b \quad \text{e} \quad y_2 = m x_2 + b.$$
Sottraiamo la prima equazione dalla seconda. Il numero $b$ si elimina:
$$y_2 - y_1 = m x_2 - m x_1 = m(x_2 - x_1).$$
Poiché $x_2 - x_1 \neq 0$, possiamo dividere per questo numero: $m = \frac{y_2 - y_1}{x_2 - x_1}$. Allora la prima equazione dà $b = y_1 - m x_1$. Quindi $m$ e $b$ possono essere solo questi due numeri.

Mostriamo ora che questi numeri funzionano. Siano $m$ e $b$ i due numeri del teorema. Allora $m x_1 + b = m x_1 + y_1 - m x_1 = y_1$, quindi $P$ sta sul grafico. Inoltre
$$m x_2 + b = m x_2 + y_1 - m x_1 = y_1 + m(x_2 - x_1) = y_1 + (y_2 - y_1) = y_2,$$
quindi anche $Q$ sta sul grafico.

Infine, per il Capitolo 2 il grafico di $y = mx + b$ è una retta. Passa per $P$ e $Q$, quindi è la retta per $P$ e $Q$.
:::

Il numero $m$ del teorema è la pendenza da $P$ a $Q$, come l'abbiamo definita nel Capitolo 2.

## Due punti qualsiasi danno la stessa equazione

Una retta ha molti punti. Se prendiamo altri due punti della stessa retta, i passaggi danno la stessa equazione.

::: proposition prop:tpt-any-two (La scelta dei due punti non conta)
Sia $L$ una retta non verticale e siano $R$ e $S$ due punti distinti di $L$. Il metodo del @thm:tpt-two-points, usato con $R$ e $S$, dà l'equazione $y = mx + b$ di $L$ del Capitolo 3, qualunque siano i punti $R$ e $S$ che scegliamo.
:::

::: proof
Per il teorema del Capitolo 3, $L$ è il grafico di un'equazione $y = mx + b$. La retta $L$ non è verticale, quindi $R$ e $S$ hanno prima coordinata diversa. Entrambi i punti stanno su $L$, quindi il grafico di $y = mx + b$ passa per entrambi. Per il @thm:tpt-two-points esiste una sola equazione con questa proprietà. Quindi il metodo, usato con $R$ e $S$, dà $y = mx + b$.
:::

Possiamo quindi parlare dell'equazione della retta per due punti. Due studenti che scelgono punti diversi della retta ottengono lo stesso risultato.

## Un secondo esempio con le frazioni

::: example ex:tpt-fractions (Numeri negativi e frazioni)
Scrivi l'equazione della retta passante per $(-4, 5)$ e $(2, 1)$.

Passo 1. La pendenza è $m = \frac{1 - 5}{2 - (-4)} = \frac{-4}{6} = -\tfrac{2}{3}$.

Passo 2. Usa il punto $(2, 1)$: $y - 1 = -\tfrac{2}{3}(x - 2)$.

Passo 3. Sviluppa: $y - 1 = -\tfrac{2}{3}x + \tfrac{4}{3}$, quindi $y = -\tfrac{2}{3}x + \tfrac{7}{3}$.

Passo 4. Verifica con $(-4, 5)$: $(-\tfrac{2}{3}) \times (-4) + \tfrac{7}{3} = \tfrac{8}{3} + \tfrac{7}{3} = \tfrac{15}{3} = 5$.
:::

## Due punti uno sopra l'altro

Che cosa succede quando i due punti hanno la stessa prima coordinata? Allora la variazione orizzontale è 0 e la pendenza non è definita. La @fig:tpt-vertical mostra questo caso a sinistra.

::: proposition prop:tpt-vertical (Due punti uno sopra l'altro)
Siano $P = (k, y_1)$ e $Q = (k, y_2)$ due punti distinti con la stessa prima coordinata $k$. Allora la retta per $P$ e $Q$ è la retta verticale $x = k$. Nessuna equazione $y = mx + b$ ha entrambi i punti sul suo grafico.
:::

::: proof
I due punti sono distinti e hanno la stessa prima coordinata, quindi $y_1 \neq y_2$. Entrambi i punti soddisfano $x = k$, e il grafico di $x = k$ è una retta per il Capitolo 3. Quindi è la retta per $P$ e $Q$.

Supponi che il grafico di $y = mx + b$ passi per entrambi i punti. Allora $y_1 = mk + b$ e $y_2 = mk + b$, quindi $y_1 = y_2$. Ma questo è falso. Quindi non esiste un'equazione di questo tipo.
:::

::: figure fig:tpt-vertical {fig=s14-tpt-vertical width=0.8}
A sinistra: i punti $(3, -1)$ e $(3, 4)$ hanno la stessa prima coordinata. La loro retta è la retta verticale $x = 3$ e non ha pendenza. A destra: i punti $(-2, 3)$ e $(4, 3)$ hanno la stessa seconda coordinata. La loro retta è la retta orizzontale $y = 3$, con pendenza 0.
:::

L'altro caso particolare è a destra della @fig:tpt-vertical. Due punti con la stessa seconda coordinata, come $(-2, 3)$ e $(4, 3)$, danno la pendenza $\frac{3 - 3}{4 - (-2)} = 0$. Il metodo del @thm:tpt-two-points funziona come al solito: $b = 3 - 0 \times (-2) = 3$, e la retta è $y = 3$.

::: example ex:tpt-same-point (Un controesempio)
I «due punti» $(2, 5)$ e $(2, 5)$ sono un solo punto. Il metodo non funziona: la variazione orizzontale e la variazione verticale sono entrambe 0, e $\frac{0}{0}$ non è un numero. E non c'è una sola retta: ogni retta per $(2, 5)$ passa per entrambi i «punti». Per determinare una retta servono due punti distinti.
:::

::: pitfall pit:tpt-order (Ordine mescolato nella pendenza)
Lan calcola la pendenza tra $(1, 2)$ e $(3, 8)$ come $\frac{8 - 2}{1 - 3} = -3$. Ha preso la variazione verticale dal primo punto al secondo, ma la variazione orizzontale dal secondo punto al primo. Il segno del risultato è sbagliato. Prendi entrambe le differenze nello stesso ordine: $\frac{8 - 2}{3 - 1}$, oppure $\frac{2 - 8}{1 - 3}$. Entrambe danno 3. Anche dare un'occhiata al disegno aiuta: la retta sale verso destra, quindi la sua pendenza deve essere positiva.
:::

::: check chk:tpt-two-points
1. Scrivi l'equazione della retta passante per $(2, 3)$ e $(5, 9)$.
2. Scrivi l'equazione della retta passante per $(-1, 4)$ e $(3, -2)$.
3. Scrivi le equazioni della retta passante per $(-5, 2)$ e $(-5, 7)$, e della retta passante per $(-5, 2)$ e $(1, 2)$.
4. Bao trova la retta per $(0, 1)$ e $(4, 3)$, e Thu trova la retta per $(2, 2)$ e $(6, 4)$. Thu dice che hanno trovato la stessa retta. Ha ragione?
:::
