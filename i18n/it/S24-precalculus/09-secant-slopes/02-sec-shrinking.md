---
title: "Un passo sempre più piccolo"
source: content/S24-precalculus/09-secant-slopes/02-sec-shrinking.md
source_hash: "21d14164"
translator: agent
reviewed_by: ""
---

Una velocità media riguarda un intervallo di tempo. Un tachimetro indica la velocità in un istante. Per passare dalla prima alla seconda, rendiamo l'intervallo sempre più breve e osserviamo le velocità medie. Nella figura, il secondo punto della retta secante scorre lungo la curva verso il primo.

## Tabelle da entrambe le parti

Prendi ancora $f(x) = x^2$ e il punto $(1, 1)$. Per l'@ex:sec-square, la secante per il punto di ascissa $1 + h$ ha pendenza $2 + h$. Ecco le pendenze per passi a destra e a sinistra.

| $h$ | 1 | 0.1 | 0.01 | 0.001 |
|---|---|---|---|---|
| pendenza per il passo $h$ | 3 | 2.1 | 2.01 | 2.001 |
| pendenza per il passo $-h$ | 1 | 1.9 | 1.99 | 1.999 |

Da destra le pendenze scendono verso 2, e da sinistra salgono verso 2. Nella @fig:sec-shrinking le secanti ruotano attorno al punto $(1, 1)$ e si avvicinano tutte a una stessa retta per quel punto, di pendenza 2. Quella retta tocca la parabola in $(1, 1)$.

::: figure fig:sec-shrinking {fig=s24-sec-shrinking width=0.8}
Secanti di $y = x^2$ per $(1, 1)$, verso i punti con $x = 2$, $1.5$ e $1.25$ a destra e con $x = 0$ e $0.5$ a sinistra. Man mano che il secondo punto scorre verso $(1, 1)$, le secanti ruotano verso la linea tratteggiata di pendenza 2, la tangente in $(1, 1)$.
:::

Non possiamo prendere $h = 0$. La secante avrebbe allora due punti coincidenti, che non determinano una retta, e il quoziente $\frac{f(1) - f(1)}{0}$ è $\frac{0}{0}$, che non ha valore. La formula $2 + h$ viene dal quoziente dopo aver diviso per $h \ne 0$. Il suo valore in $h = 0$ è il numero a cui tendono le pendenze, ma dobbiamo dire che cosa significa «tendere».

## La pendenza in un punto

Il Capitolo 8 ha dato un significato a «tendere» per le successioni. Facciamo quindi variare il passo lungo una successione. Con $h = \frac1n$ le pendenze delle secanti sono $2 + \frac1n$, e con $h = -\frac1n$ sono $2 - \frac1n$. Poiché $\frac1n \to 0$, entrambe le successioni tendono a 2 per il @thm:sql-rules. Lo stesso vale per ogni successione di passi che tende a 0. La @fig:sec-table-picture rappresenta le pendenze in funzione dei passi.

::: figure fig:sec-table-picture {fig=s24-sec-table-picture width=0.8}
Le pendenze delle secanti $m(h) = 2 + h$ di $y = x^2$ in $(1, 1)$, in funzione del passo $h$, per $h = \pm\frac1n$ con $n = 1, 2, \dots, 10$. I punti stanno sulla retta $m = 2 + h$ e si avvicinano all'altezza 2 da entrambe le parti. In $h = 0$ non c'è nessuna secante, quindi lì il pallino è vuoto.
:::

::: definition def:sec-slope (La pendenza di una curva in un punto)
Sia $f$ definita su un intervallo aperto che contiene $a$. Supponiamo che esista un numero $m$ con la seguente proprietà: per ogni successione $h_n$ di numeri non nulli con $h_n \to 0$ e $a + h_n$ nell'intervallo,
$$ \frac{f(a + h_n) - f(a)}{h_n} \to m. $$
Allora il grafico di $f$ ha pendenza $m$ nel punto $(a, f(a))$, e la retta per quel punto con pendenza $m$ è la retta tangente al grafico in quel punto.
:::

Questo numero è la **pendenza di una curva** in un punto. A parole: quando il passo $h$ si avvicina a 0, da qualunque lato, le pendenze delle secanti si avvicinano a $m$. Per la @prop:sql-unique una successione ha al massimo un limite, quindi una curva ha al massimo una pendenza in un punto. N1, *Analisi*, definisce direttamente il limite di una funzione e dimostra che coincide con questa definizione.

::: proposition prop:sec-square-slope (La pendenza del quadrato)
Il grafico di $y = x^2$ ha pendenza $2a$ nel punto $(a, a^2)$. La retta tangente in quel punto è $y = 2ax - a^2$.
:::

::: proof
Per $h \ne 0$, la pendenza della secante è
$$ \frac{(a + h)^2 - a^2}{h} = \frac{2ah + h^2}{h} = 2a + h. $$
Sia $h_n \ne 0$ e $h_n \to 0$. Per il @thm:sql-rules, $2a + h_n \to 2a + 0 = 2a$. La tangente è $y = a^2 + 2a(x - a) = 2ax - a^2$.
:::

Questa è la tangente della @prop:sys-tangent-slope in S15, dove era l'unica retta con quella pendenza che incontra la parabola in un solo punto. La nuova definizione non richiede la forma particolare di una parabola, quindi funziona per ogni curva.

L'idea è la stessa della velocità nella @sec:pmc-speed, dove l'intervallo di tempo diventava sempre più piccolo. Per il sasso che cade nella @sec:sec-average-rate, la velocità media tra $1$ e $1 + h$ secondi è $10 + 5h$, che tende a 10 per ogni successione di passi $h_n \to 0$. Quindi nell'istante $t = 1$ il sasso cade a 10 metri al secondo. È quello che segnerebbe un tachimetro, se un sasso ne avesse uno.

::: pitfall pit:sec-zero (Non sostituire h = 0 nel quoziente)
Il quoziente $\frac{(1 + h)^2 - 1}{h}$ in $h = 0$ è $\frac00$, che non ha valore. Non significa 0, 1 o «qualsiasi cosa». Prima semplifica e dividi per $h \ne 0$, e solo dopo fai tendere $h$ a 0.
:::

## Un angolo non ha pendenza

Non ogni curva ha una pendenza in ogni punto. Il grafico di $|x|$ ha un punto angoloso nell'origine (@fig:sec-corner).

::: proposition prop:sec-corner (Nessuna pendenza nel punto angoloso)
Il grafico di $y = |x|$ non ha pendenza in $(0, 0)$.
:::

::: proof
La pendenza della secante per il passo $h \ne 0$ è $\frac{|h| - 0}{h}$, che vale 1 per $h > 0$ e $-1$ per $h < 0$. Prendiamo $h_n = \frac{(-1)^n}{n}$, che tende a 0. Le pendenze delle secanti sono $-1, 1, -1, 1, \dots$, cioè $(-1)^n$, e questa successione non ha limite. Quindi nessun numero $m$ ha la proprietà della @def:sec-slope.
:::

::: figure fig:sec-corner {fig=s24-sec-corner width=0.7}
(a) Il grafico di $y = |x|$. Ogni secante dall'origine a un punto a destra ha pendenza 1, e ogni secante verso un punto a sinistra ha pendenza $-1$. (b) Le pendenze delle secanti in funzione del passo $h$. Per quanto piccolo sia il passo, le due parti non vanno d'accordo, e il grafico non ha pendenza nel punto angoloso.
:::

In ogni altro punto, $|x|$ ha una pendenza. Per $a > 0$ e $|h| < a$, il punto $a + h$ è positivo, quindi $|a + h| - |a| = h$ e ogni pendenza della secante è 1. Per $a < 0$ ogni pendenza è $-1$.

::: pitfall pit:sec-one-side (Una tabella da un solo lato non basta)
Per $|x|$ in 0, i passi $h = 1, 0.1, 0.01, 0.001$ danno le pendenze $1, 1, 1, 1$. Una tabella con questi soli passi suggerisce la pendenza 1. I passi a sinistra danno ogni volta $-1$. Costruisci sempre la tabella da entrambe le parti.
:::

::: check chk:sec-shrinking
1. Costruisci una tabella delle pendenze delle secanti di $y = x^2$ in $(3, 9)$ per $h = \pm 0.1$ e $\pm 0.01$. Quale pendenza suggeriscono? Dimostralo con la formula $2a + h$.
2. Un sasso cade di $d(t) = 5t^2$ metri in $t$ secondi. Con che velocità cade in $t = 2$?
3. Trova la retta tangente a $y = x^2$ in $(-2, 4)$.
4. Il grafico di $y = |x - 2|$ ha una pendenza in $(2, 0)$? In $(5, 3)$?
:::
