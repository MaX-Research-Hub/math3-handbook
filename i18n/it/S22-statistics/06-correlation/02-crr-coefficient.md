---
title: "Il coefficiente di correlazione"
source: content/S22-statistics/06-correlation/02-crr-coefficient.md
source_hash: "9dd57083"
translator: agent
reviewed_by: ""
---

Vogliamo un solo numero per la direzione e l'intensità di un'associazione lineare. Non deve dipendere dalle unità di $x$ e $y$, né dal disegno. Il Capitolo 5 ci ha dato uno strumento privo di unità: il punteggio z.

## Prodotti di punteggi z

Tracciamo una retta verticale per $\bar{x}$ e una retta orizzontale per $\bar{y}$, come nella @fig:crr-quadrants. Si incontrano nel punto delle medie $(\bar{x}, \bar{y})$ e dividono il grafico in quattro parti.

::: figure fig:crr-quadrants {fig=s22-crr-quadrants width=0.6}
I dati delle bibite con le rette $x = \bar{x}$ e $y = \bar{y}$ per il punto delle medie. Nelle parti segnate con $+$ entrambi i punteggi z hanno lo stesso segno e il loro prodotto è positivo. Qui 10 dei 12 punti si trovano in queste parti.
:::

Sia $z_{x,i}$ il punteggio z di $x_i$ nella lista dei valori di $x$, e $z_{y,i}$ il punteggio z di $y_i$ nella lista dei valori di $y$. Un punto nella parte in alto a destra ha due punteggi z positivi. Un punto nella parte in basso a sinistra ha due punteggi z negativi. In entrambi i casi il prodotto $z_{x,i} z_{y,i}$ è positivo. Nelle altre due parti i punteggi z hanno segni opposti e il prodotto è negativo.

Quando l'associazione è positiva, la maggior parte dei punti si trova nelle parti in alto a destra e in basso a sinistra, e la maggior parte dei prodotti è positiva. Quando è negativa, la maggior parte dei prodotti è negativa. Quando non c'è associazione, i punti si distribuiscono in tutte e quattro le parti, e i prodotti positivi e negativi si compensano. Quindi la media dei prodotti misura l'associazione.

::: definition def:crr-r (Coefficiente di correlazione)
Siano $(x_1, y_1), \dots, (x_n, y_n)$ coppie di valori con $\sigma_x > 0$ e $\sigma_y > 0$. Il **coefficiente di correlazione** delle coppie è la media dei prodotti dei loro punteggi z:
$$ r = \frac{1}{n} \sum_{i=1}^{n} z_{x,i} \, z_{y,i} = \frac{1}{n} \sum_{i=1}^{n} \frac{x_i - \bar{x}}{\sigma_x} \cdot \frac{y_i - \bar{y}}{\sigma_y} . $$
:::

Spesso diciamo semplicemente «la correlazione». Un punteggio z non ha unità, quindi nemmeno $r$ ne ha. Quando tutti i valori di $x$ sono uguali, $\sigma_x = 0$ e le coppie non hanno coefficiente di correlazione. Il grafico è allora una retta verticale di punti, e $x$ non può dirci nulla su $y$.

Un punto lontano dal punto delle medie in entrambe le direzioni dà un prodotto grande. Un punto vicino a una delle due rette dà un prodotto vicino a 0, qualunque sia l'altra sua coordinata. Quindi contano di più i punti lontani in entrambe le direzioni.

## Un piccolo esempio

::: example ex:crr-study (Ore di studio e voti)
Cinque studenti dichiarano quante ore hanno studiato per una verifica e il loro voto, in numeri inventati. Calcoliamo $r$.

| Studente | 1 | 2 | 3 | 4 | 5 |
| --- | --- | --- | --- | --- | --- |
| Ore $x$ | 1 | 2 | 3 | 4 | 5 |
| Voto $y$ | 50 | 55 | 65 | 60 | 70 |

Le medie sono $\bar{x} = 3$ e $\bar{y} = 300 / 5 = 60$. Gli scarti di $x$ sono $-2, -1, 0, 1, 2$, i cui quadrati hanno somma 10, quindi $\sigma_x = \sqrt{10 / 5} = \sqrt{2}$. Gli scarti di $y$ sono $-10, -5, 5, 0, 10$, i cui quadrati hanno somma 250, quindi $\sigma_y = \sqrt{250 / 5} = 5\sqrt{2}$.

I punteggi z di $x$ sono $\frac{-2}{\sqrt{2}}, \frac{-1}{\sqrt{2}}, 0, \frac{1}{\sqrt{2}}, \frac{2}{\sqrt{2}}$. I punteggi z di $y$ sono gli scarti divisi per $5\sqrt{2}$: $\frac{-2}{\sqrt{2}}, \frac{-1}{\sqrt{2}}, \frac{1}{\sqrt{2}}, 0, \frac{2}{\sqrt{2}}$. I prodotti sono $2, \frac{1}{2}, 0, 0, 2$, con somma 4.5. Quindi
$$ r = \frac{4.5}{5} = 0.9 . $$
Gli studenti che hanno studiato di più tendono a prendere voti più alti, e i cinque punti si dispongono vicino a una retta crescente.
:::

Nei 12 giorni della @fig:crr-opening, lo stesso lavoro dà $\bar{x} = 28.5$ gradi, $\sigma_x = 3.73$ gradi, $\bar{y} = 139.3$ bibite e $\sigma_y = 28.0$ bibite. La media dei 12 prodotti è $r = 0.966$.

## Una formula per il calcolo a mano

La definizione richiede tutti i punteggi z. Con una calcolatrice, una seconda formula è spesso più breve. Usa solo le somme di $x_i$, $y_i$ e $x_i y_i$.

::: proposition prop:crr-formula (Una seconda formula per r)
Per coppie con $\sigma_x > 0$ e $\sigma_y > 0$,
$$ r = \frac{\frac{1}{n} \sum_{i=1}^{n} (x_i - \bar{x})(y_i - \bar{y})}{\sigma_x \sigma_y} = \frac{\frac{1}{n} \sum_{i=1}^{n} x_i y_i - \bar{x}\bar{y}}{\sigma_x \sigma_y} . $$
:::

::: proof
La prima forma segue dalla definizione per la @prop:sig-factor: il fattore $\frac{1}{\sigma_x \sigma_y}$ è lo stesso in ogni termine della somma, quindi si può portare fuori dalla somma.

Per la seconda forma, sviluppiamo ogni termine: $(x_i - \bar{x})(y_i - \bar{y}) = x_i y_i - \bar{x} y_i - \bar{y} x_i + \bar{x}\bar{y}$. Per la @prop:sig-add, la @prop:sig-factor e la @prop:sig-constant,
$$ \sum_{i=1}^{n} (x_i - \bar{x})(y_i - \bar{y}) = \sum_{i=1}^{n} x_i y_i - \bar{x} \sum_{i=1}^{n} y_i - \bar{y} \sum_{i=1}^{n} x_i + n\bar{x}\bar{y} . $$
Le somme degli $y_i$ e degli $x_i$ sono $n\bar{y}$ e $n\bar{x}$. Quindi il secondo membro è $\sum x_i y_i - n\bar{x}\bar{y} - n\bar{x}\bar{y} + n\bar{x}\bar{y} = \sum x_i y_i - n\bar{x}\bar{y}$. Dividiamo per $n$.
:::

::: example ex:crr-study-again (Ancora i dati sullo studio)
Nell'@ex:crr-study, i prodotti $x_i y_i$ sono 50, 110, 195, 240 e 350, con somma 945. Quindi $\frac{1}{n} \sum x_i y_i = 189$ e $\bar{x}\bar{y} = 3 \cdot 60 = 180$. Inoltre $\sigma_x \sigma_y = \sqrt{2} \cdot 5\sqrt{2} = 10$. Per la @prop:crr-formula, $r = \frac{189 - 180}{10} = 0.9$, come prima.
:::

::: pitfall pit:crr-rounding (Arrotondamenti nella seconda formula)
Nella seconda formula, i due numeri $\frac{1}{n} \sum x_i y_i$ e $\bar{x}\bar{y}$ sono spesso grandi e vicini tra loro. Se li arrotondiamo prima, la loro differenza può perdere gran parte delle cifre. Tieni tutte le cifre fino alla fine, oppure usa la prima forma con gli scarti.
:::

::: remark rem:crr-other-divisor
Molti libri e calcolatrici usano il divisore $n - 1$ per le deviazioni standard e per la somma dei prodotti. Le due modifiche si annullano nel rapporto, quindi si ottiene lo stesso $r$.
:::

::: check chk:crr-coefficient
Calcola il coefficiente di correlazione delle quattro coppie $(1, 4)$, $(3, 2)$, $(5, 3)$, $(7, 1)$.
:::
