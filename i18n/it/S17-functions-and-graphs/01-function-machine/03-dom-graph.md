---
title: "Il grafico di una funzione"
source: content/S17-functions-and-graphs/01-function-machine/03-dom-graph.md
source_hash: "d2a509d1"
translator: agent
reviewed_by: ""
---

Una tabella mostra alcuni valori di una funzione. Un grafico li mostra tutti insieme. In S14, Capitolo 1, e in S15, Capitolo 9, abbiamo disegnato grafici di rette e di parabole. Ora definiamo il grafico di una funzione qualsiasi e determiniamo quali curve del piano sono grafici.

## Punti del grafico

::: definition def:dom-graph (Grafico di una funzione)
Sia $f$ una funzione il cui dominio e il cui codominio sono insiemi di numeri reali. Il **grafico di una funzione** $f$ è l'insieme di tutti i punti $(x, f(x))$ del piano cartesiano, al variare di $x$ nel dominio di $f$.
:::

Quindi un punto $(a, b)$ appartiene al grafico di $f$ esattamente quando valgono due condizioni: $a$ sta nel dominio e $b = f(a)$. La prima coordinata è l'ingresso, la seconda coordinata è l'uscita. Diciamo anche che il grafico di $f$ è la curva di equazione $y = f(x)$.

::: example ex:dom-on-graph
Sia $f(x) = x^2 + 1$. Il punto $(2, 5)$ sta nel grafico? Sì, perché $f(2) = 4 + 1 = 5$. Il punto $(-3, 8)$ sta nel grafico? No, perché $f(-3) = 10 \ne 8$. Il punto $(5, 2)$ sta nel grafico? No: $f(5) = 26$. Il punto $(2, 5)$ sta nel grafico, ma con le coordinate nell'altro ordine non ci sta.
:::

Il grafico di una funzione con dominio finito è un insieme finito di punti, come nella @fig:dom-temperature. Quando il dominio è un intervallo, il grafico è di solito una curva. Un disegno ne mostra solo una parte, e solo con l'accuratezza della matita. È la definizione, non il disegno, a stabilire quali punti appartengono al grafico.

## Il criterio della retta verticale

Quali insiemi di punti sono grafici di funzioni? Guarda una retta verticale $x = a$. I suoi punti hanno prima coordinata $a$. Un punto del grafico di $f$ con prima coordinata $a$ deve essere il punto $(a, f(a))$. C'è un solo punto così, e solo quando $a$ sta nel dominio.

::: theorem thm:dom-vertical-line (Criterio della retta verticale)
Sia $G$ un insieme di punti del piano cartesiano. Allora $G$ è il grafico di una funzione esattamente quando ogni retta verticale incontra $G$ in al più un punto. In tal caso il dominio della funzione è l'insieme dei numeri $a$ per i quali la retta $x = a$ incontra $G$.
:::

Questa condizione è il **criterio della retta verticale**.

::: proof
Supponi prima che $G$ sia il grafico di una funzione $f$ con dominio $A$. Prendi una retta verticale $x = a$. Se la retta incontra $G$ in un punto $(a, b)$, allora $a$ sta in $A$ e $b = f(a)$, per la definizione di grafico. Quindi ogni punto comune alla retta e a $G$ è il punto $(a, f(a))$. Ce n'è al massimo uno.

Ora supponi che ogni retta verticale incontra $G$ in al più un punto. Sia $A$ l'insieme dei numeri $a$ per i quali la retta $x = a$ incontra $G$. Per $a$ in $A$, la retta $x = a$ incontra $G$ in esattamente un punto $(a, b)$. Definisci $f(a) = b$. Quindi ogni elemento di $A$ ha esattamente un'uscita, quindi $f$ è una funzione con dominio $A$. Il suo grafico è l'insieme dei punti $(a, f(a))$, e sono tutti i punti di $G$. Quindi $G$ è il grafico di $f$.
:::

::: example ex:dom-circle
La circonferenza $x^2 + y^2 = 25$ non supera il criterio (@fig:dom-vlt, pannello (b)). La retta $x = 3$ la incontra in $(3, 4)$ e in $(3, -4)$, perché $9 + 16 = 25$. Quindi la circonferenza non è il grafico di una funzione: all'ingresso 3 corrisponderebbero due uscite.

La metà superiore della circonferenza supera il criterio. Su di essa $y \ge 0$, quindi $y = \sqrt{25 - x^2}$. Per ogni $a$ con $-5 \le a \le 5$, la retta $x = a$ incontra la metà superiore in esattamente un punto, e per gli altri $a$ non la incontra in nessun punto. Quindi la metà superiore è il grafico della funzione $x \mapsto \sqrt{25 - x^2}$ con dominio i numeri da $-5$ a $5$.
:::

::: figure fig:dom-vlt {fig=s17-dom-vlt width=1}
Il criterio della retta verticale. (a) La parabola $y = x^2 - 2$ incontra ogni retta verticale una volta: è un grafico. (b) La retta $x = 3$ incontra la circonferenza $x^2 + y^2 = 25$ due volte: non è un grafico. (c) La retta $x = 4$ incontra la curva $x = y^2$ in $(4, 2)$ e $(4, -2)$: non è un grafico.
:::

::: pitfall pit:dom-horizontal-test (La direzione sbagliata)
Il criterio usa le rette verticali, non quelle orizzontali. La parabola $y = x^2$ incontra la retta orizzontale $y = 4$ due volte, in $x = 2$ e $x = -2$, e rimane comunque il grafico di una funzione. Una retta orizzontale che incontra un grafico due volte mostra due ingressi con la stessa uscita, e questo è lecito. Nel Capitolo 6 le rette orizzontali servono per un'altra domanda.
:::

## Leggere un grafico

Un grafico risponde a domande sulla funzione senza una formula.

1. Il valore $f(a)$: parti da $a$ sull'asse delle $x$ e sali verticalmente fino al grafico, poi vai orizzontalmente all'asse delle $y$.
2. Il dominio: l'insieme dei punti dell'asse delle $x$ che stanno sotto o sopra un punto del grafico. È l'ombra del grafico sull'asse delle $x$.
3. L'immagine: l'ombra del grafico sull'asse delle $y$.
4. Le soluzioni di $f(x) = c$: le prime coordinate dei punti in cui la retta orizzontale $y = c$ incontra il grafico.

La lettura da un disegno è approssimativa. La formula dà poi la risposta esatta.

::: example ex:dom-read
Sia $f(x) = \frac12 (x + 1)(x - 1)(x - 3)$ per ogni $x$ reale (@fig:dom-read). Il grafico incontra l'asse delle $x$ in $-1$, $1$ e $3$, quindi queste sono le soluzioni di $f(x) = 0$. Il grafico incontra l'asse delle $y$ in $f(0) = \frac12 \cdot 1 \cdot (-1) \cdot (-3) = \frac32$.

Quali valori di ingresso danno $\frac32$? La retta orizzontale $y = \frac32$ incontra il grafico tre volte, approssimativamente in $x = -0.3$, $x = 0$ e $x = 3.3$. Ora l'algebra. Sviluppa: $f(x) = \frac12 (x^3 - 3x^2 - x + 3)$. L'equazione $f(x) = \frac32$ diventa $x^3 - 3x^2 - x + 3 = 3$, cioè $x(x^2 - 3x - 1) = 0$. Quindi $x = 0$ oppure $x^2 - 3x - 1 = 0$. La formula risolutiva dà
$$ x = \frac{3 + \sqrt{13}}{2} \approx 3.30, \qquad x = \frac{3 - \sqrt{13}}{2} \approx -0.30. $$
La lettura dal grafico era corretta fino alla prima cifra decimale.
:::

::: figure fig:dom-read {fig=s17-dom-read width=0.8}
Il grafico di $f(x) = \frac12 (x + 1)(x - 1)(x - 3)$ e la retta orizzontale $y = \frac32$. La retta incontra il grafico in $x = 0$ e in $x = \frac{3 \pm \sqrt{13}}{2}$, cioè circa $-0.30$ e $3.30$.
:::

::: example ex:dom-two-graphs
Dove $x^2 - 2x$ è più grande di $x + 4$? Disegna i grafici di $f(x) = x^2 - 2x$ e $g(x) = x + 4$. I grafici si incontrano dove $x^2 - 2x = x + 4$, cioè $x^2 - 3x - 4 = (x - 4)(x + 1) = 0$, in $x = -1$ e $x = 4$. La parabola sta sopra la retta a sinistra di $-1$ e a destra di $4$. Quindi $f(x) > g(x)$ esattamente per $x < -1$ e per $x > 4$. Nel Capitolo 12 dimostriamo risposte di questo tipo con uno schema dei segni.
:::

::: check chk:dom-graph
1. Sia $f(x) = 2x^2 - 3$. Quali dei punti $(1, -1)$, $(-2, 5)$, $(0, 3)$ e $(-1, -1)$ stanno sul suo grafico?
2. La retta $x = 2$ è il grafico di una funzione? E la retta $y = 2$?
3. La curva $y^2 = x + 1$ è il grafico di una funzione? E la sua metà inferiore $y = -\sqrt{x + 1}$?
4. Nell'@ex:dom-read, quante soluzioni ha $f(x) = 5$? Usa il grafico.
:::
