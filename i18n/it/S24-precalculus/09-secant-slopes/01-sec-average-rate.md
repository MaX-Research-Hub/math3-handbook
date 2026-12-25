---
title: "Tassi medi di variazione e rette secanti"
source: content/S24-precalculus/09-secant-slopes/01-sec-average-rate.md
source_hash: "ce435931"
translator: agent
reviewed_by: ""
---

Un sasso cade da un ponte alto. Dopo $t$ secondi, se non è ancora arrivato nell'acqua, è caduto di circa $d(t) = 5t^2$ metri. La tabella dà la distanza in alcuni istanti.

| $t$ (s) | 0 | 1 | 2 | 3 | 4 |
|---|---|---|---|---|---|
| $d(t)$ (m) | 0 | 5 | 20 | 45 | 80 |

Da $t = 1$ a $t = 3$ il sasso cade di $45 - 5 = 40$ metri in 2 secondi, quindi la sua velocità media è $\frac{40}{2} = 20$ metri al secondo. Da $t = 1$ a $t = 2$ cade di 15 metri in 1 secondo, e da $t = 2$ a $t = 3$ cade di 25 metri. Il sasso accelera, e ogni velocità media si riferisce a un intervallo di tempo, non a un istante.

## Il tasso medio di variazione

La velocità media è una variazione di distanza divisa per una variazione di tempo. Lo stesso quoziente ha senso per ogni funzione.

::: definition def:sec-average (Tasso medio di variazione)
Sia $f$ una funzione definita su un intervallo che contiene $a$ e $a + h$, con $h \ne 0$. Il **tasso medio di variazione** di $f$ tra $a$ e $a + h$ è
$$ \frac{f(a + h) - f(a)}{h}. $$
:::

Il numero $h$ è l'incremento. Può essere negativo: allora $a + h$ si trova a sinistra di $a$, e l'intervallo è $[a + h, a]$. Se scriviamo $b = a + h$, il quoziente è $\frac{f(b) - f(a)}{b - a}$. Scambiare $a$ e $b$ cambia il segno sia del numeratore sia del denominatore, quindi il quoziente resta invariato. Il tasso medio di variazione appartiene all'intervallo e non all'ordine dei suoi estremi.

L'unità di misura di un tasso medio è l'unità di $f$ divisa per l'unità di $x$. Per il sasso che cade sono metri al secondo. Per il volume d'acqua in una vasca rispetto al tempo sono litri al minuto. Per il costo di una corsa in taxi rispetto alla distanza sono euro al chilometro.

## La retta secante

Disegna il grafico di $f$ e segna i punti $P = (a, f(a))$ e $Q = (a + h, f(a + h))$. In S16 una secante di una circonferenza era una retta che incontra la circonferenza in due punti. Allo stesso modo, la retta $PQ$ si chiama retta secante del grafico.

::: proposition prop:sec-secant (La retta secante)
La retta secante per $P = (a, f(a))$ e $Q = (a + h, f(a + h))$ ha pendenza
$$ m = \frac{f(a + h) - f(a)}{h}, $$
cioè il tasso medio di variazione di $f$ tra $a$ e $a + h$. La sua equazione è $y = f(a) + m(x - a)$.
:::

::: proof
I punti $P$ e $Q$ hanno ascisse diverse, poiché $h \ne 0$. Per S14 la pendenza della retta che li unisce è lo spostamento verticale diviso per lo spostamento orizzontale, $\frac{f(a + h) - f(a)}{(a + h) - a}$, e il denominatore è $h$. La retta per $P$ con pendenza $m$ ha [[point-slope-form|equazione]] $y - f(a) = m(x - a)$.
:::

Quindi il tasso medio di variazione e la **pendenza di una retta secante** sono lo stesso numero, letto in due modi: come tasso nella tabella e come inclinazione nel disegno (@fig:sec-secant).

::: figure fig:sec-secant {fig=s24-sec-secant width=0.7}
Il grafico di $y = x^2$ e la retta secante per $P = (1, 1)$ e $Q = (2, 4)$. Lo spostamento orizzontale è $h = 1$ e quello verticale è $f(2) - f(1) = 3$, quindi la secante ha pendenza 3.
:::

::: example ex:sec-square (Pendenze delle rette secanti del quadrato)
Sia $f(x) = x^2$ e $a = 1$. Per $h \ne 0$,
$$ \frac{(1 + h)^2 - 1}{h} = \frac{2h + h^2}{h} = 2 + h. $$
La retta secante da $(1, 1)$ a $(2, 4)$ ha $h = 1$ e pendenza 3. La secante per $(1.5, 2.25)$ ha pendenza $2.5$, e la secante per $(0, 0)$ ha $h = -1$ e pendenza 1. La formula $2 + h$ le dà tutte in una volta.
:::

La divisione per $h$ è lecita perché $h \ne 0$. Dopo la divisione, la formula $2 + h$ ha senso anche per $h = 0$. Lo useremo nella @sec:sec-shrinking.

Per una retta, tutte le secanti coincidono con la retta stessa, quindi tutti i tassi medi di variazione sono uguali. Vale anche il viceversa.

::: proposition prop:sec-linear (Il tasso medio è costante solo per le rette)
Una funzione $f$ definita su tutti i numeri reali ha lo stesso tasso medio di variazione $m$ su ogni intervallo esattamente quando $f(x) = mx + c$ per un numero $c$.
:::

::: proof
Se $f(x) = mx + c$, allora $\frac{f(a + h) - f(a)}{h} = \frac{m(a + h) + c - ma - c}{h} = \frac{mh}{h} = m$. Viceversa, supponiamo che ogni tasso medio sia $m$. Prendiamo $a = 0$ e un qualsiasi $x \ne 0$ come incremento. Allora $\frac{f(x) - f(0)}{x} = m$, quindi $f(x) = mx + f(0)$. Questo vale anche per $x = 0$, quindi $f(x) = mx + c$ con $c = f(0)$.
:::

## Tassi in contesto

Per il sasso che cade, la velocità media tra $1$ e $1 + h$ secondi è
$$ \frac{5(1 + h)^2 - 5}{h} = 5(2 + h) = 10 + 5h $$
metri al secondo, per l'@ex:sec-square. Per $h = 2$ vale 20, per $h = 1$ vale 15 e per $h = 0.5$ vale $12.5$. La @fig:sec-speed mostra due di queste rette secanti nel grafico della distanza in funzione del tempo. Più è ripida la secante, più velocemente cade il sasso in quell'intervallo.

::: figure fig:sec-speed {fig=s24-sec-speed width=0.75}
La distanza $d = 5t^2$ percorsa da un sasso, in funzione del tempo $t$. La secante da $t = 1$ a $t = 3$ ha pendenza 20, e la secante da $t = 1$ a $t = 2$ ha pendenza 15: le velocità medie in metri al secondo.
:::

::: example ex:sec-population (Una popolazione in crescita)
Una coltura di batteri ha 1000 cellule all'inizio e raddoppia ogni ora, quindi dopo $t$ ore ha $P(t) = 1000 \cdot 2^t$ cellule. Nella prima ora il tasso medio di variazione è $\frac{2000 - 1000}{1} = 1000$ cellule all'ora. Nella seconda ora è 2000 cellule all'ora, e nella terza 4000. Sulle prime tre ore insieme è $\frac{8000 - 1000}{3} \approx 2333$ cellule all'ora. Anche il tasso raddoppia ogni ora, come la popolazione. La @sec:sec-slope-function spiega perché.
:::

::: pitfall pit:sec-average-of-rates (La velocità media non è la media delle velocità)
Un ciclista percorre 30 km fino a una città a 15 km/h e torna indietro a 10 km/h. La velocità media non è $\frac{15 + 10}{2} = 12.5$ km/h. L'andata dura 2 ore e il ritorno 3, quindi la velocità media è $\frac{60}{5} = 12$ km/h. Dividi la variazione totale per il tempo totale. La regola «fare la media delle velocità» funziona solo quando gli intervalli di tempo hanno la stessa durata.
:::

::: check chk:sec-average-rate
1. Calcola il tasso medio di variazione di $f(x) = x^3$ tra 1 e 3, e tra $-1$ e 1.
2. Trova l'equazione della retta secante di $y = \frac{1}{x}$ per i punti con $x = 1$ e $x = 4$.
3. Una città aveva 24 000 abitanti nel 2005 e 30 000 nel 2020. Calcola il tasso medio di variazione della sua popolazione, con le unità.
4. Dimostra che il tasso medio di variazione di $f(x) = x^2$ tra $a$ e $a + h$ è $2a + h$.
:::
