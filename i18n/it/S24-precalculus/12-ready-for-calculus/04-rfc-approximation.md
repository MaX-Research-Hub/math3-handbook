---
title: "Vicino a un punto, una curva è quasi una retta"
source: content/S24-precalculus/12-ready-for-calculus/04-rfc-approximation.md
source_hash: "bc925110"
translator: agent
reviewed_by: ""
---

Ingrandisci il grafico di $e^x$ in $(0, 1)$. In una finestra larga 1 da ogni lato, la curva e la retta $y = 1 + x$ sono ben distanti ai bordi. In una finestra larga $0.1$ da ogni lato è difficile distinguerle, come mostra la @fig:rfc-zoom. Questa sezione traduce l'immagine in formule, con una stima dell'errore.

::: figure fig:rfc-zoom {fig=s24-rfc-zoom width=1}
La curva $y = e^x$ e la retta $y = 1 + x$ in tre finestre centrate in $(0, 1)$, larghe da ogni lato 1, $0.3$ e $0.1$. Le finestre sono disegnate tutte della stessa grandezza, quindi ciascuna ingrandisce la precedente.
:::

## La retta che si adatta meglio

::: definition def:rfc-linear-approximation (Approssimazione lineare)
La curva $y = f(x)$ abbia pendenza $m$ nel punto $(a, f(a))$. L'**approssimazione lineare** di $f$ in $a$ è la retta
$$ L(x) = f(a) + m(x - a), $$
e scriviamo $f(x) \approx L(x)$ per $x$ vicino ad $a$. L'*errore* è $f(x) - L(x)$.
:::

Fra tutte le rette per $(a, f(a))$, la retta tangente ha l'errore più piccolo. Per un'altra retta l'errore si riduce come $|x - a|$, mentre per la tangente si riduce come $(x - a)^2$. Viceversa, un errore di ordine $(x - a)^2$ determina la pendenza.

::: proposition prop:rfc-error-slope (Un errore piccolo fissa la pendenza)
Supponiamo che esistano numeri $m$ e $C$ tali che
$$ |f(x) - f(a) - m(x - a)| \le C(x - a)^2 $$
per ogni $x$ vicino ad $a$. Allora le pendenze delle rette secanti $\frac{f(a + h) - f(a)}{h}$ tendono a $m$ quando $h$ tende a 0. Quindi $m$ è la pendenza della curva in $a$, e nessun altro numero $m$ soddisfa una stima di questo tipo.
:::

::: proof
Poniamo $x = a + h$ e dividiamo per $|h|$:
$$ \left| \frac{f(a + h) - f(a)}{h} - m \right| \le C|h|. $$
Il secondo membro tende a 0, quindi le pendenze delle secanti tendono a $m$. Per la @prop:sql-unique, applicata a $h = \frac1n$, non possono tendere anche a un secondo numero.
:::

## Cinque approssimazioni

::: theorem thm:rfc-five (Cinque approssimazioni lineari in 0)
1. Per $x \ge 0$: $\ 0 \le 1 + \frac{x}{2} - \sqrt{1 + x} \le \frac{x^2}{8}$.
2. Per $x \ge 0$, $n \ge 1$ intero e $nx \le \frac12$: $\ 0 \le (1 + x)^n - (1 + nx) \le (nx)^2$.
3. Per $0 < x < \frac{\pi}{2}$: $\ 0 < x - \sin x < \frac{x^3}{2}$.
4. Per $x < 1$: $\ 0 \le e^x - (1 + x) \le \frac{x^2}{1 - x}$.
5. Per $x > -1$: $\ 0 \le x - \ln(1 + x) \le \frac{x^2}{1 + x}$.

Quindi, vicino a $x = 0$,
$$ \sqrt{1 + x} \approx 1 + \frac{x}{2}, \quad (1 + x)^n \approx 1 + nx, \quad \sin x \approx x, \quad e^x \approx 1 + x, \quad \ln(1 + x) \approx x. $$
:::

::: proof
1. Poiché $\left(1 + \frac{x}{2}\right)^2 = 1 + x + \frac{x^2}{4}$, la differenza di quadrati dà
$$ 1 + \frac{x}{2} - \sqrt{1 + x} = \frac{x^2/4}{1 + \frac{x}{2} + \sqrt{1 + x}}. $$
Il denominatore è almeno 2, quindi l'errore sta tra 0 e $\frac{x^2}{8}$.

2. La stima dal basso è la disuguaglianza di Bernoulli (@prop:dbl-bernoulli). Per quella dall'alto, il [[binomial-theorem-school|teorema del binomio]] dà $(1 + x)^n - 1 - nx = \sum_{k=2}^{n} \binom{n}{k} x^k$. Per $k \ge 2$, $\binom{n}{k} = \frac{n(n-1)\cdots(n-k+1)}{k!} \le \frac{n^k}{2}$, quindi con $t = nx \le \frac12$ la somma è al massimo
$$ \frac12\left(t^2 + t^3 + t^4 + \cdots\right) = \frac{t^2}{2(1 - t)} \le t^2. $$

3. Per il @thm:nfo-sinc, $x \cos x < \sin x < x$, quindi $0 < x - \sin x < x(1 - \cos x)$. Per la @prop:rad-cos-bound, $1 - \cos x < \frac{x^2}{2}$.

4. La stima dal basso è il @lem:rfc-exp-line. Applicato a $-x$, lo stesso lemma dà $e^{-x} \ge 1 - x > 0$, quindi $e^x \le \frac{1}{1 - x}$ e
$$ e^x - 1 - x \le \frac{1}{1 - x} - (1 + x) = \frac{1 - (1 - x^2)}{1 - x} = \frac{x^2}{1 - x}. $$

5. Per il @lem:rfc-log-bounds, $\frac{x}{1 + x} \le \ln(1 + x) \le x$, quindi $0 \le x - \ln(1 + x) \le x - \frac{x}{1 + x} = \frac{x^2}{1 + x}$.
:::

Con un'altra costante, le stime valgono anche a sinistra di 0. Per $|x| \le \frac12$, quelle dei punti 4 e 5 sono al massimo $2x^2$. Il punto 1 vale per $-\frac12 \le x < 0$, dove il denominatore è maggiore di $1.2$. La dimostrazione del punto 2 con $|x|$ al posto di $x$ limita l'errore con $(nx)^2$ per $|nx| \le \frac12$. Il punto 3 si estende ai valori negativi di $x$ perché il seno è dispari. Quindi la @prop:rfc-error-slope si applica a ogni punto, e le pendenze delle cinque curve in $x = 0$ sono $\frac12$, $n$, 1, 1 e 1. Per $e^x$ si ritrova il risultato della @sec:rfc-slope-area. La @fig:rfc-lines mostra quattro delle curve con le rispettive rette.

::: figure fig:rfc-lines {fig=s24-rfc-lines width=1}
Quattro curve e le loro approssimazioni lineari in 0, per $-1 \le x \le 1$: (a) $\sqrt{1 + x}$ e $1 + \frac{x}{2}$; (b) $\sin x$ e $x$; (c) $e^x$ e $1 + x$; (d) $\ln(1 + x)$ e $x$. Ogni curva tocca la propria retta in 0 e se ne allontana da entrambe le parti.
:::

## Quanto in fretta si riduce l'errore

La tabella dà gli errori in $x = 0.1$ e $x = 0.01$, e il rapporto di ciascun errore con $x^2$, oppure con $x^3$ per il seno.

| approssimazione | errore in $0.1$ | errore in $0.01$ | errore $\div x^2$ in $0.1$ |
|---|---|---|---|
| $\sqrt{1 + x} \approx 1 + \frac{x}{2}$ | 0.001191 | 0.0000124 | 0.119 |
| $e^x \approx 1 + x$ | 0.005171 | 0.0000502 | 0.517 |
| $\ln(1 + x) \approx x$ | 0.004690 | 0.0000497 | 0.469 |
| $\sin x \approx x$ | 0.000167 | 0.000000167 | $0.1666$ (errore $\div x^3$) |

Quando $x$ è dieci volte più piccolo, i primi tre errori sono cento volte più piccoli, e i loro rapporti con $x^2$ si stabilizzano vicino a $\frac18$, $\frac12$ e $\frac12$. L'errore del seno è mille volte più piccolo: la funzione è dispari, quindi non ha un termine in $x^2$. N1 spiega i numeri $\frac18$, $\frac12$ e $\frac16$ con la serie di Taylor, che aggiunge alla retta le potenze $x^2$, $x^3$ e così via.

## Lontano da 0

Un cambio di variabile sposta le cinque approssimazioni in altri punti. Vicino a $x = 100$,
$$ \sqrt{100 + h} = 10\sqrt{1 + \frac{h}{100}} \approx 10\left(1 + \frac{h}{200}\right) = 10 + \frac{h}{20}. $$
La retta $10 + \frac{h}{20}$ è l'approssimazione lineare di $\sqrt{x}$ in 100, con pendenza $\frac{1}{20}$. Per il punto 1 del @thm:rfc-five l'errore è al massimo $10 \cdot \frac{1}{8}\left(\frac{h}{100}\right)^2 = \frac{h^2}{8000}$ per $h \ge 0$.

::: example ex:rfc-mental (A mente)
$\sqrt{101} \approx 10.05$ (valore esatto $10.0499$, errore al massimo $\frac{1}{8000}$). $\sqrt{4.1} = 2\sqrt{1.025} \approx 2.025$ (valore esatto $2.02485$). $1.02^5 \approx 1.10$ (valore esatto $1.10408$, errore al massimo $0.1^2 = 0.01$). $e^{0.05} \approx 1.05$ (valore esatto $1.05127$). $\ln 1.03 \approx 0.03$ (valore esatto $0.02956$).
:::

## Due applicazioni

::: example ex:rfc-pendulum (L'orologio a pendolo)
Un pendolo di lunghezza $L$ che oscilla con angoli piccoli ha periodo $T = 2\pi\sqrt{L/g}$, con $g = 9.81$ metri al secondo quadrato. Per $L = 1$ m, $T = 2.006$ s. Anche la formula si basa sull'[[small-angle-approximation|approssimazione per angoli piccoli]] $\sin\theta \approx \theta$, applicata alla forza di gravità.

In una giornata calda l'asta si allunga dello $0.1\%$. Il nuovo periodo è
$$ T\sqrt{1.001} \approx T\left(1 + \frac{0.001}{2}\right) = 1.0005\,T. $$
L'orologio rallenta dello $0.05\%$. Un giorno ha $86\,400$ secondi, quindi l'orologio perde circa $0.0005 \cdot 86\,400 = 43$ secondi al giorno.
:::

::: example ex:rfc-interest (L'interesse composto e la regola del 70)
Un prestito cresce dell'$1\%$ al mese. Dopo un anno è moltiplicato per $1.01^{12}$. Il punto 2 del @thm:rfc-five dà $1.01^{12} \approx 1.12$, un aumento del $12\%$, con un errore di al massimo $0.12^2 = 0.0144$. Il fattore esatto è $1.12683$, un aumento del $12.7\%$. L'[[compound-interest|interesse composto]] aggiunge lo $0.7\%$ in più: sono gli interessi sugli interessi.

Quanto tempo ci vuole perché il denaro raddoppi a un tasso del $r\%$ l'anno? Serve $\left(1 + \frac{r}{100}\right)^n = 2$, cioè $n = \frac{\ln 2}{\ln(1 + r/100)}$. Il punto 5 dà $\ln\left(1 + \frac{r}{100}\right) \approx \frac{r}{100}$, quindi
$$ n \approx \frac{100 \ln 2}{r} = \frac{69.3}{r} \approx \frac{70}{r}. $$
Al $5\%$ la regola del 70 dà 14 anni. Il valore esatto è $14.2$ anni.
:::

::: pitfall pit:rfc-far (Troppo lontano dal punto, oppure in gradi)
Un'approssimazione lineare è buona solo vicino al proprio punto. In $x = 1$, $e^x \approx 1 + x$ dà 2 invece di $2.718$, e $\sqrt{1 + 3} \approx 2.5$ invece di 2. Un'altra trappola è l'unità di misura: $\sin x \approx x$ vale in radianti. $\sin 5^\circ$ non è vicino a 5; converti prima, $5^\circ = 0.0873$, e $\sin 5^\circ = 0.0872$.
:::

::: check chk:rfc-approximation
1. Stima $\sqrt{26}$ con l'approssimazione lineare in 25, e stima l'errore.
2. Stima $0.99^{20}$ e $e^{-0.03}$.
3. Quale approssimazione è migliore per $x = 0.2$: $\sin x \approx x$ oppure $e^x \approx 1 + x$? Usa le stime dell'errore.
4. Trova l'approssimazione lineare di $\ln x$ in $x = 1$ e usala per stimare $\ln 0.98$.
:::
