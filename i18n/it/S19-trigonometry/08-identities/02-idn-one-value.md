---
title: "Un valore determina gli altri"
source: content/S19-trigonometry/08-identities/02-idn-one-value.md
source_hash: "f6e447c6"
translator: agent
reviewed_by: ""
---

Supponiamo di sapere che $\sin t = \frac35$. L'identità fondamentale dà $\cos^2 t = 1 - \frac{9}{25} = \frac{16}{25}$, quindi $\cos t$ è $\frac45$ oppure $-\frac45$. Un solo valore non determina l'altro, come mostra la @fig:idn-quadrants (a): due punti della circonferenza goniometrica hanno ordinata $\frac35$. Il quadrante di $t$ decide quale dei due è $P(t)$.

::: figure fig:idn-quadrants {fig=s19-idn-quadrants width=0.95}
(a) I due punti della circonferenza goniometrica con seno $\frac35$. (b) I due punti in cui la retta $y = 2x$ incontra la circonferenza goniometrica; in entrambi la tangente vale 2.
:::

## Dal seno o dal coseno

::: proposition prop:idn-from-sine (Il coseno dal seno)
Per ogni numero reale $t$,
$$ \cos t = \sqrt{1 - \sin^2 t} \quad \text{se } \cos t \ge 0, \qquad \cos t = -\sqrt{1 - \sin^2 t} \quad \text{se } \cos t < 0 . $$
Allo stesso modo, $\sin t = \pm\sqrt{1 - \cos^2 t}$, con il segno di $\sin t$.
:::

::: proof
Per l'@eq:idn-pythagorean, $\cos^2 t = 1 - \sin^2 t$. Per un numero $c$, $\sqrt{c^2} = |c|$. Quindi $|\cos t| = \sqrt{1 - \sin^2 t}$, e $\cos t$ è questa radice con il segno di $\cos t$.
:::

Il segno di $\cos t$ dipende dal quadrante: il coseno è positivo nel primo e nel quarto quadrante, e negativo nel secondo e nel terzo. Il seno è positivo nel primo e nel secondo quadrante.

::: example ex:idn-from-sine (Dal seno)
Sia $\sin t = \frac35$ con $\frac{\pi}{2} < t < \pi$. Trova $\cos t$ e $\tan t$.

Il punto $P(t)$ sta nel secondo quadrante, quindi $\cos t < 0$. Quindi $\cos t = -\sqrt{1 - \frac{9}{25}} = -\frac45$, e $\tan t = \frac{3/5}{-4/5} = -\frac34$.
:::

::: example ex:idn-from-cosine (Dal coseno)
Sia $\cos t = -\frac{5}{13}$ con $\pi < t < \frac{3\pi}{2}$. Trova $\sin t$ e $\tan t$.

Nel terzo quadrante il seno è negativo. Quindi $\sin t = -\sqrt{1 - \frac{25}{169}} = -\sqrt{\frac{144}{169}} = -\frac{12}{13}$, e $\tan t = \frac{-12/13}{-5/13} = \frac{12}{5}$. La tangente è positiva nel terzo quadrante, come deve essere.
:::

C'è anche un metodo rapido con un triangolo. Disegna un triangolo rettangolo con l'angolo acuto $\alpha$ e $\cos\alpha = \frac{5}{13}$: il cateto adiacente 5, l'ipotenusa 13, e il cateto opposto $\sqrt{169 - 25} = 12$. Allora $\sin\alpha = \frac{12}{13}$ e $\tan\alpha = \frac{12}{5}$ per la @def:rtt-trig. L'angolo $\alpha$ è l'angolo di riferimento di $t$, e i segni dipendono dal quadrante.

## Dalla tangente

::: proposition prop:idn-from-tan (Il seno e il coseno dalla tangente)
Sia $t$ un numero reale con $\cos t \ne 0$, e sia $m = \tan t$. Allora
$$ \cos^2 t = \frac{1}{1 + m^2}, \qquad \sin^2 t = \frac{m^2}{1 + m^2}, \qquad \sin t = m\cos t . $$
:::

::: proof
La prima equazione è l'@eq:idn-tangent. La terza è la definizione $\tan t = \frac{\sin t}{\cos t}$. Eleva al quadrato e usa la prima: $\sin^2 t = m^2\cos^2 t = \frac{m^2}{1 + m^2}$.
:::

La tangente si ripete con periodo $\pi$, e $P(t)$ e $P(t + \pi)$ sono punti diametralmente opposti della circonferenza. Quindi la tangente determina $P(t)$ solo a meno di questa scelta, come nella @fig:idn-quadrants (b). Anche qui decide il quadrante.

::: example ex:idn-from-tan (Dalla tangente)
Sia $\tan t = 2$ con $\pi < t < \frac{3\pi}{2}$. Trova $\sin t$ e $\cos t$.

Per la @prop:idn-from-tan, $\cos^2 t = \frac{1}{5}$. Nel terzo quadrante $\cos t < 0$, quindi $\cos t = -\frac{1}{\sqrt5} = -\frac{\sqrt5}{5}$. Allora $\sin t = 2\cos t = -\frac{2\sqrt5}{5}$. Verifica: $\frac15 + \frac45 = 1$.
:::

::: example ex:idn-letters (Tutti i valori in funzione del seno)
Sia $0 < t < \frac{\pi}{2}$ e $s = \sin t$. Scrivi $\cos t$ e $\tan t$ in funzione di $s$.

Nel primo quadrante tutti i valori sono positivi, quindi $\cos t = \sqrt{1 - s^2}$ e $\tan t = \frac{s}{\sqrt{1 - s^2}}$. Per $s = \frac12$ si ottiene $\cos t = \frac{\sqrt3}{2}$ e $\tan t = \frac{1}{\sqrt3}$, i valori di $\frac{\pi}{6}$.
:::

::: pitfall pit:idn-root (La radice di un quadrato)
$\sqrt{\cos^2 t}$ è $|\cos t|$, non $\cos t$. Per $t = \pi$, $\sqrt{\cos^2\pi} = \sqrt{1} = 1$, ma $\cos\pi = -1$. Ogni volta che estrai una radice quadrata, decidi il segno separatamente, in base al quadrante.
:::

::: check chk:idn-one-value
1. Sia $\cos t = \frac{8}{17}$ con $\frac{3\pi}{2} < t < 2\pi$. Trova $\sin t$ e $\tan t$.
2. Sia $\tan t = -\frac34$ con $\frac{\pi}{2} < t < \pi$. Trova $\sin t$ e $\cos t$.
3. Sia $\sin t = -1$. Quanto vale $\cos t$? $\tan t$ è definita?
:::
