---
title: Regole per le funzioni inverse
source: content/S19-trigonometry/11-inverse-trig/03-atr-rules.md
source_hash: "f25ff042"
translator: agent
reviewed_by: ""
---

Le funzioni inverse obbediscono a regole che derivano dalle regole del seno, del coseno e della tangente. In questa sezione ne dimostriamo due e impariamo a semplificare espressioni come $\cos(\arcsin x)$.

## L'arcoseno e l'arcocoseno insieme

Per $x = \frac12$ si ha $\arcsin\frac12 = \frac{\pi}{6}$ e $\arccos\frac12 = \frac{\pi}{3}$. La loro somma è $\frac{\pi}{2}$. Questo vale per ogni $x$.

::: theorem thm:atr-complement (Angoli complementari)
Per ogni $x$ in $[-1, 1]$,
$$ \arcsin x + \arccos x = \frac{\pi}{2} . $$ {#eq:atr-complement}
:::

::: proof
Sia $a = \arcsin x$, quindi $-\frac{\pi}{2} \le a \le \frac{\pi}{2}$ e $\sin a = x$. Allora $0 \le \frac{\pi}{2} - a \le \pi$, e $\cos\left(\frac{\pi}{2} - a\right) = \sin a = x$ per il @thm:uci-symmetry. Quindi $\frac{\pi}{2} - a$ è l'angolo in $[0, \pi]$ il cui coseno è $x$. Cioè $\arccos x = \frac{\pi}{2} - a$.
:::

Per $0 < x < 1$ la regola ha una rappresentazione geometrica. In un triangolo rettangolo i due angoli acuti hanno somma $\frac{\pi}{2}$ e il seno di uno è il coseno dell'altro.

## Un triangolo per le composizioni

Come si trova $\cos(\arcsin x)$? Sia $\theta = \arcsin x$, quindi $\sin\theta = x$. Per $0 < x < 1$, disegna un triangolo rettangolo con ipotenusa 1 e cateto $x$ opposto all'angolo $\theta$, come nella @fig:atr-triangle. Per il teorema di Pitagora l'altro cateto è $\sqrt{1 - x^2}$.

::: figure fig:atr-triangle {fig=s19-atr-triangle width=0.5}
L'angolo $\theta = \arcsin x$ in un triangolo rettangolo con ipotenusa 1. Il cateto opposto è $x$, e il cateto adiacente è $\sqrt{1 - x^2}$.
:::

Dal triangolo si legge
$$ \cos(\arcsin x) = \sqrt{1 - x^2} , \qquad \tan(\arcsin x) = \frac{x}{\sqrt{1 - x^2}} . $$ {#eq:atr-cos-arcsin}

Il triangolo mostra solo il caso $0 < x < 1$. La prima regola vale per ogni $x$ in $[-1, 1]$. Infatti $\cos^2\theta = 1 - \sin^2\theta = 1 - x^2$ per l'identità $\sin^2\theta + \cos^2\theta = 1$ del Capitolo 8. Poiché $\theta$ appartiene a $\left[-\frac{\pi}{2}, \frac{\pi}{2}\right]$, si ha $\cos\theta \ge 0$, e si prende la radice positiva. La seconda regola vale per $-1 < x < 1$.

::: proposition prop:atr-compositions (Composizioni)
$$ \sin(\arccos x) = \sqrt{1 - x^2} \quad (-1 \le x \le 1), \qquad \cos(\arctan x) = \frac{1}{\sqrt{1 + x^2}} , \qquad \sin(\arctan x) = \frac{x}{\sqrt{1 + x^2}} . $$
:::

::: proof
Sia $\phi = \arccos x$. Allora $\sin^2\phi = 1 - x^2$, e $\sin\phi \ge 0$ poiché $0 \le \phi \le \pi$. Questo dà la prima regola.

Sia $\theta = \arctan x$, con $-\frac{\pi}{2} < \theta < \frac{\pi}{2}$, quindi $\cos\theta > 0$. Dividi $\sin^2\theta + \cos^2\theta = 1$ per $\cos^2\theta$ per ottenere $\tan^2\theta + 1 = \frac{1}{\cos^2\theta}$. Quindi $\cos^2\theta = \frac{1}{1 + x^2}$ e $\cos\theta = \frac{1}{\sqrt{1 + x^2}}$. Infine $\sin\theta = \tan\theta \cos\theta = \frac{x}{\sqrt{1 + x^2}}$.
:::

::: example ex:atr-compose (Due composizioni)
Calcola $\sin\left(\arccos\frac35\right)$ e $\cos\left(2\arcsin\frac13\right)$.

Per la @prop:atr-compositions, $\sin\left(\arccos\frac35\right) = \sqrt{1 - \frac{9}{25}} = \frac45$. Questo è il triangolo con lati 3, 4 e 5.

Per la seconda, sia $a = \arcsin\frac13$. La formula di duplicazione del Capitolo 10 (@eq:dha-double) dà $\cos 2a = 1 - 2\sin^2 a = 1 - \frac29 = \frac79$. Qui non serve $\cos a$.
:::

::: pitfall pit:atr-sign (Il segno della radice)
In $\sin(\arccos x) = \sqrt{1 - x^2}$ la radice è positiva anche quando $x$ è negativo. Per esempio, $\sin\left(\arccos\left(-\frac35\right)\right) = \frac45$, poiché $\arccos\left(-\frac35\right)$ è un angolo nel secondo quadrante. Un triangolo disegnato con un lato negativo non ci dice il segno. Ce lo dice l'immagine della funzione inversa.
:::

## L'arcotangente di un reciproco

Per $x > 0$, disegna un triangolo rettangolo con cateti 1 e $x$. I suoi angoli acuti sono $\arctan x$ e $\arctan\frac1x$, e hanno somma $\frac{\pi}{2}$. Quindi
$$ \arctan x + \arctan\frac1x = \frac{\pi}{2} \qquad (x > 0) . $$ {#eq:atr-reciprocal}
Per $x < 0$ la somma è $-\frac{\pi}{2}$, poiché l'arcotangente è una funzione dispari. L'@exr:atr-reciprocal-pair chiede una dimostrazione senza triangolo.

::: check chk:atr-rules
1. Calcola $\arcsin\frac{2}{7} + \arccos\frac{2}{7}$ senza calcolatrice.
2. Semplifica $\tan\left(\arccos\frac{5}{13}\right)$ e $\cos\left(\arctan\frac{3}{4}\right)$.
3. Dimostra che $\cos(2\arctan x) = \frac{1 - x^2}{1 + x^2}$.
:::
