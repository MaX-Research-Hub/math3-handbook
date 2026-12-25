---
title: Soluzioni
source: content/S22-statistics/06-correlation/solutions.md
source_hash: "839867ed"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:crr-association
(a) Positiva: i pacchi più pesanti costano di più da spedire. (b) Nessuna: il numero di scarpe non c'entra nulla con il nome. (c) Negativa: una velocità maggiore dà un tempo minore. La forma è una curva, poiché il tempo è la distanza divisa per la velocità.
:::

::: answer chk:crr-coefficient
Le medie sono $\bar{x} = 4$ e $\bar{y} = 2.5$. Gli scarti sono $-3, -1, 1, 3$ e $1.5, -0.5, 0.5, -1.5$. I loro prodotti sono $-4.5, 0.5, 0.5, -4.5$, con somma $-8$ e media $-2$. Inoltre $\sigma_x = \sqrt{20 / 4} = \sqrt{5}$ e $\sigma_y = \sqrt{5 / 4} = \frac{\sqrt{5}}{2}$, quindi $\sigma_x \sigma_y = 2.5$. Per la @prop:crr-formula, $r = \frac{-2}{2.5} = -0.8$.
:::

::: answer chk:crr-properties
(a) Entrambi i cambi moltiplicano per un numero positivo, quindi $r = 0.6$ per la @prop:crr-units. (b) Il cambio $y' = 100 - y$ ha fattore $-1$, quindi $r = -0.6$. (c) Per la @prop:crr-swap, $r = 0.6$.
:::

::: answer chk:crr-limits
(a) No. Le persone crescono in fretta da piccole e smettono di crescere verso i 18 anni, quindi la nuvola di punti segue una curva, non una retta. (b) Non così com'è. Il giorno di chiusura è un punto influente molto lontano dalla nuvola. Riguarda una situazione diversa, quindi lo togliamo e lo diciamo nella relazione. (c) No. Le medie dei paesi danno una correlazione ecologica, che non dice che cosa accade a una persona. Non dimostra neppure una causa.
:::

::: answer chk:crr-cause
(a) Le città con molti incendi comprano più autopompe. (b) La dimensione della città: le città grandi hanno più incendi e più autopompe. (c) No. L'indagine è uno studio osservazionale, ed entrambe le spiegazioni sono compatibili con i dati senza che le autopompe causino gli incendi.
:::

## Esercizi

::: solution exr:crr-direction
(a) Positiva. Una retta va bene per gli alberi giovani, ma gli alberi vecchi crescono lentamente, quindi la nuvola di punti si incurva. (b) Negativa, se tutto il resto resta invariato. (c) Nessuna. (d) La distanza cresce nell'infanzia e cala in vecchiaia, quindi la nuvola di punti segue una curva con un massimo, e una retta non è una buona forma.
:::

::: solution exr:crr-four
Le medie sono $\bar{x} = \bar{y} = 2.5$ ed entrambe le deviazioni standard sono $\sqrt{5 / 4} = \sqrt{1.25}$. Gli scarti di $x$ sono $-1.5, -0.5, 0.5, 1.5$ e quelli di $y$ sono $-0.5, -1.5, 1.5, 0.5$. Ogni prodotto di scarti vale 0.75, quindi ogni prodotto di punteggi z vale $\frac{0.75}{1.25} = 0.6$. La media è $r = 0.6$.
:::

::: solution exr:crr-five
Le medie sono $\bar{x} = \bar{y} = 6$. Gli scarti sono $-4, -2, 0, 2, 4$ e $3, 1, 2, -2, -4$. I prodotti danno $-12 - 2 + 0 - 4 - 16 = -34$, con media $-6.8$. I quadrati danno $\sigma_x^2 = \frac{40}{5} = 8$ e $\sigma_y^2 = \frac{34}{5} = 6.8$. Quindi $r = \frac{-6.8}{\sqrt{8 \cdot 6.8}} = \frac{-6.8}{7.376} = -0.922$.

Con la seconda formula: $\sum x_i y_i = 18 + 28 + 48 + 32 + 20 = 146$, quindi $\frac{1}{5} \sum x_i y_i - \bar{x}\bar{y} = 29.2 - 36 = -6.8$, e si ottiene di nuovo $r = -0.922$.
:::

::: solution exr:crr-match
(a) 0. (b) 0.99. (c) $-0.9$. (d) 0.3.
:::

::: solution exr:crr-units
(a) 0.8, poiché entrambi i fattori sono positivi (@prop:crr-units). (b) $-0.8$, poiché il fattore delle aperture delle braccia è $-1$. (c) 0.8, per la @prop:crr-swap.
:::

::: solution exr:crr-true
(a) Falso: i punti dell'@ex:crr-parabola hanno $r = 0$, ma $y$ è determinato da $x$. (b) Falso: per la @prop:crr-units, $r$ non cambia. (c) Vero: l'intensità è la vicinanza di $|r|$ a 1, e $0.8 > 0.6$. (d) Falso: per il @thm:crr-line, i punti stanno su una retta crescente, come $y = 2x + 5$, non su $y = x$.
:::

::: solution exr:crr-two-points
Due punti con $x_1 \ne x_2$ stanno sulla retta che li unisce, con pendenza $\frac{y_2 - y_1}{x_2 - x_1} \ne 0$. Inoltre $\sigma_x > 0$ e $\sigma_y > 0$, poiché i valori di ogni lista sono diversi. Per il @thm:crr-line, $r = 1$ quando la pendenza è positiva, cioè quando alla $x$ maggiore corrisponde la $y$ maggiore, e $r = -1$ altrimenti.
:::

::: solution exr:crr-differences
I punteggi z sono $\frac{1}{\sqrt{2}}(-2, -1, 0, 1, 2)$ e $\frac{1}{\sqrt{2}}(-2, -1, 1, 0, 2)$. Le differenze sono $0, 0, \frac{1}{\sqrt{2}}, -\frac{1}{\sqrt{2}}, 0$. I loro quadrati danno $\frac{1}{2} + \frac{1}{2} = 1$, con media $\frac{1}{5} = 0.2$. Inoltre $2(1 - r) = 2(1 - 0.9) = 0.2$.
:::

::: solution exr:crr-spoil
Ora $\bar{x} = 3$ e $\bar{y} = \frac{10}{5} = 2$. Gli scarti sono $-2, -1, 0, 1, 2$ e $-1, 0, 1, 2, -2$. I prodotti sono $2, 0, 0, 2, -4$, con somma 0. Quindi $r = 0$. Un punto lontano dalla retta può cambiare $r$ da 1 a 0.
:::

::: solution exr:crr-deviations
Per la @prop:sig-add e la @prop:sig-factor,
$$ \sum_{i=1}^{n} (x_i - \bar{x})(y_i - \bar{y}) = \sum_{i=1}^{n} (x_i - \bar{x}) \, y_i - \bar{y} \sum_{i=1}^{n} (x_i - \bar{x}) . $$
Gli scarti hanno somma 0, come nella dimostrazione della @prop:zsc-mean-sd. Quindi l'ultima somma è 0. Per la @prop:crr-formula, $r = \frac{\frac{1}{n} \sum (x_i - \bar{x}) \, y_i}{\sigma_x \sigma_y}$.
:::

::: solution exr:crr-symmetric
Mettiamo i punti a coppie $(\bar{x} + d, y)$ e $(\bar{x} - d, y)$. I prodotti degli scarti di una coppia sono $d(y - \bar{y})$ e $-d(y - \bar{y})$, con somma 0. Un punto sulla retta $x = \bar{x}$ ha prodotto 0. Quindi la somma di tutti i prodotti è 0, e $r = 0$ per la @prop:crr-formula. La parabola dell'@ex:crr-parabola ha questa proprietà.
:::

::: solution exr:crr-classes
Gli scarti sono $-2, 0, 2$ e $-6, -1, 7$, con prodotti che danno $12 + 0 + 14 = 26$ e media $\frac{26}{3}$. Inoltre $\sigma_x^2 = \frac{8}{3}$ e $\sigma_y^2 = \frac{86}{3}$. Quindi $r = \frac{26 / 3}{\sqrt{8 \cdot 86} / 3} = \frac{26}{26.23} = 0.991$. Questa è una correlazione ecologica. Non dà la correlazione per gli alunni, che è probabilmente molto più debole, come nell'@ex:crr-schools.
:::

::: solution exr:crr-range
Per i sei giorni, $\bar{x} = 31.67$, $\sigma_x = 1.97$, $\bar{y} = 162$, $\sigma_y = 17.18$ e $r = 0.905$. L'intervallo delle temperature è più piccolo, quindi la nuvola di punti è più corto lungo la retta. La dispersione attorno alla retta resta più o meno la stessa, quindi la nuvola di punti appare più rotondo e $r$ è più piccolo.
:::

::: solution exr:crr-confound
(a) La dimensione della città: le città grandi hanno più chiese e più reati. (b) L'età: i bambini più grandi hanno mani più grandi e fanno meno errori di ortografia. (c) La pioggia: nei giorni di pioggia le persone comprano ombrelli, e le strade sono bagnate e pericolose.
:::

::: hint exr:crr-mean-point
La nuova coppia ha scarti 0 e 0, quindi la somma dei prodotti degli scarti non cambia, e nemmeno le medie. Nemmeno le somme dei quadrati cambiano, quindi $\sigma_x^2$ diventa $\frac{n}{n + 1} \sigma_x^2$, e lo stesso vale per $\sigma_y^2$. Sostituisci nella @prop:crr-formula. Per i dati dello studio, il nuovo $r$ è $\frac{45 / 6}{(5/6) \cdot 10} = 0.9$.
:::

::: hint exr:crr-sum-list
La media degli $s_i$ è $\bar{x} + \bar{y}$, e $s_i - \bar{s} = (x_i - \bar{x}) + (y_i - \bar{y})$. Dimostra che la media dei prodotti $(x_i - \bar{x})(s_i - \bar{s})$ è $\sigma^2 (1 + r)$ e che $\sigma_s^2 = 2\sigma^2 (1 + r)$. Poi usa la @prop:crr-formula.
:::

::: hint exr:crr-cauchy
Con media 0, le deviazioni standard sono $\sigma_a = \sqrt{\frac{1}{n} \sum a_i^2}$ e $\sigma_b = \sqrt{\frac{1}{n} \sum b_i^2}$. Dimostra che $r = \frac{\sum a_i b_i}{\sqrt{\sum a_i^2 \sum b_i^2}}$ ed eleva al quadrato la disuguaglianza $|r| \le 1$.
:::

::: hint exr:crr-zero-cases
Prendi $x = -2, -1, 0, 1, 2$ e $y = x^3 - cx$. Con $\bar{x} = 0$, la condizione $r = 0$ è $\sum x_i y_i = 0$. Trova $c$. Una soluzione è $c = 3.4$, con i punti $(-2, -1.2)$, $(-1, 2.4)$, $(0, 0)$, $(1, -2.4)$, $(2, 1.2)$.
:::

::: hint exr:crr-robinson
All'interno di uno stato o di una divisione, molte cose oltre al colore influenzano se una persona sa leggere. Nella media di un gruppo numeroso, queste altre cose si compensano, e le medie conservano soprattutto la differenza tra le regioni. Pensa a che cos'altro differiva tra le regioni nel 1930, per esempio le scuole. Le medie di gruppi più grandi conservano meno della dispersione delle persone, quindi si avvicinano a una retta.
:::

::: hint exr:crr-quartet
Usa gli stessi cinque valori di $x$ in entrambe le liste. Allora le medie e la deviazione standard di $x$ coincidono. Per la @prop:crr-formula, resta da far coincidere $\sum y_i$, $\sum y_i^2$ e $\sum x_i y_i$: tre equazioni in cinque incognite. Fissa due valori della seconda lista dove vuoi e risolvi per gli altri.
:::
