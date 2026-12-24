---
title: Due onde formano un'onda
source: content/S19-trigonometry/09-addition-formulas/04-afm-one-wave.md
source_hash: "908671eb"
translator: agent
reviewed_by: ""
---

Due diapason con la stessa altezza suonano contemporaneamente. Ognuno fa muovere l'aria come un'onda sinusoidale con lo stesso periodo, ma possono iniziare in momenti diversi. Come suona la somma? In questa sezione dimostriamo che la somma è di nuovo un'onda sinusoidale con lo stesso periodo. Le formule di addizione e sottrazione ci danno la sua ampiezza e il suo sfasamento.

## La forma armonica

Osserva $y = 3\sin x + 4\cos x$ nella @fig:afm-waves. Il suo grafico sembra un'onda sinusoidale con ampiezza 5, spostata un po' a sinistra. Ora dimostriamo che è esattamente così.

::: figure fig:afm-waves {fig=s19-afm-waves width=1}
I grafici di $y = 3\sin x$ e $y = 4\cos x$ (tratteggiati) e della loro somma $y = 3\sin x + 4\cos x$ (continua). La somma è un'onda con ampiezza 5 e periodo $2\pi$. Il suo punto più alto si trova in $x = \frac{\pi}{2} - \varphi \approx 0.64$, dove $\cos\varphi = \frac35$ e $\sin\varphi = \frac45$.
:::

::: theorem thm:afm-harmonic (Da due onde una sola)
Siano $a$ e $b$ numeri, non entrambi nulli, e sia $R = \sqrt{a^2 + b^2}$. Esiste un angolo $\varphi$ tale che
$$ \cos\varphi = \frac{a}{R} \quad \text{e} \quad \sin\varphi = \frac{b}{R} , $$
e per ogni $x$
$$ a\sin x + b\cos x = R\sin(x + \varphi) . $$ {#eq:afm-harmonic}
:::

::: proof
Il punto $\left(\frac{a}{R}, \frac{b}{R}\right)$ appartiene alla circonferenza goniometrica, poiché $\frac{a^2}{R^2} + \frac{b^2}{R^2} = \frac{a^2 + b^2}{R^2} = 1$. Per il Capitolo 5, ogni punto della circonferenza goniometrica è il punto di un angolo. Sia $\varphi$ un tale angolo; allora $\cos\varphi = \frac{a}{R}$ e $\sin\varphi = \frac{b}{R}$. Per il @thm:afm-addition,
$$ R\sin(x + \varphi) = R\sin x \cos\varphi + R\cos x \sin\varphi = a\sin x + b\cos x . $$
:::

Il membro di destra dell'@eq:afm-harmonic è la **forma armonica** di $a\sin x + b\cos x$. Per il Capitolo 7, il suo grafico è il grafico di $y = \sin x$ traslato di $\varphi$ a sinistra e dilatato del fattore $R$ nella direzione dell'asse $y$. Quindi l'ampiezza della somma è $R = \sqrt{a^2 + b^2}$ e il periodo è $2\pi$.

::: example ex:afm-sin-plus-cos (Seno più coseno)
Per $\sin x + \cos x$ si ha $a = b = 1$ e $R = \sqrt2$. L'angolo $\varphi$ soddisfa $\cos\varphi = \sin\varphi = \frac{1}{\sqrt2}$, quindi $\varphi = \frac{\pi}{4}$. Quindi $\sin x + \cos x = \sqrt2 \sin\left(x + \frac{\pi}{4}\right)$. Il valore massimo di $\sin x + \cos x$ è $\sqrt2$, in $x = \frac{\pi}{4}$.
:::

::: example ex:afm-root3 (Uno sfasamento a destra)
Scrivi $\sqrt3 \sin x - \cos x$ in forma armonica. Qui $a = \sqrt3$, $b = -1$ e $R = \sqrt{3 + 1} = 2$. Servono $\cos\varphi = \frac{\sqrt3}{2}$ e $\sin\varphi = -\frac12$. Il punto $\left(\frac{\sqrt3}{2}, -\frac12\right)$ è il punto di $-\frac{\pi}{6}$. Quindi
$$ \sqrt3 \sin x - \cos x = 2\sin\left(x - \frac{\pi}{6}\right) . $$
Verifica in $x = 0$: il membro di sinistra è $-1$ e quello di destra è $2\sin\left(-\frac{\pi}{6}\right) = -1$.
:::

## Il valore massimo e il valore minimo

::: proposition prop:afm-max (L'immagine di $a\sin x + b\cos x$)
Siano $a$ e $b$ numeri, non entrambi nulli. I valori di $a\sin x + b\cos x$ sono esattamente i numeri da $-\sqrt{a^2 + b^2}$ a $\sqrt{a^2 + b^2}$.
:::

::: proof
Per il @thm:afm-harmonic l'espressione è $R\sin(x + \varphi)$. Quando $x$ percorre tutti i numeri reali, anche $x + \varphi$ li percorre tutti, e il seno assume tutti i valori da $-1$ a 1 (Capitolo 7). Moltiplica per $R > 0$.
:::

::: example ex:afm-largest (Il valore massimo di una somma)
Per $y = 3\sin x + 4\cos x$ si ottiene $R = 5$, quindi $-5 \le y \le 5$. Il valore massimo 5 viene raggiunto dove $\sin(x + \varphi) = 1$, cioè in $x = \frac{\pi}{2} - \varphi$, più un multiplo qualsiasi di $2\pi$. Qui $\cos\varphi = \frac35$ e $\sin\varphi = \frac45$, quindi $\varphi \approx 0.927$ e $x \approx 0.644$, come nella @fig:afm-waves.

Pensare che il valore massimo sia $3 + 4 = 7$ è un errore: $\sin x$ e $\cos x$ non sono mai uguali a 1 per lo stesso $x$.
:::

Allo stesso modo si risolvono equazioni come $3\sin x + 4\cos x = 2$: questa diventa $5\sin(x + \varphi) = 2$, un'equazione del tipo risolto nel Capitolo 12.

::: pitfall pit:afm-phase-quadrant (Il quadrante di $\varphi$)
Le due condizioni $\cos\varphi = \frac{a}{R}$ e $\sin\varphi = \frac{b}{R}$ fissano il punto di $\varphi$, e quindi ne fissano il quadrante. La sola condizione $\tan\varphi = \frac{b}{a}$ non lo fa. Per $-\sin x - \cos x$ si ottiene $\tan\varphi = 1$, ma $\varphi = \frac{\pi}{4}$ è sbagliato. Il punto $\left(-\frac{1}{\sqrt2}, -\frac{1}{\sqrt2}\right)$ è il punto di $\frac{5\pi}{4}$, quindi $-\sin x - \cos x = \sqrt2 \sin\left(x + \frac{5\pi}{4}\right)$.
:::

::: check chk:afm-one-wave
1. Scrivi $\sin x - \cos x$ in forma armonica.
2. Trova il valore massimo e il valore minimo di $5\sin x - 12\cos x$.
3. Scrivi $\cos x - \sqrt3 \sin x$ nella forma $R\sin(x + \varphi)$ con $R > 0$.
:::
