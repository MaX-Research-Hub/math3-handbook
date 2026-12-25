---
title: Soluzioni
source: content/S24-precalculus/02-new-from-old/solutions.md
source_hash: "c62fedd0"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:nfo-sums-products
1. La radice richiede $x \ge -2$ e la frazione richiede $x \neq 0$. Il dominio è $x \ge -2$ con $x \neq 0$.
2. Poiché $-1 \le \cos x \le 1$, il grafico si trova tra $y = 2x - 1$ e $y = 2x + 1$. Tocca la retta superiore dove $\cos x = 1$, cioè in $x = 2k\pi$, e quella inferiore dove $\cos x = -1$, cioè in $x = (2k + 1)\pi$, per $k$ interi.
3. $x^3$ è dispari e $\cos x$ è pari, quindi per la @prop:nfo-parity $x^3 \cos x$ è dispari. La somma $x + \cos x$ non lo è: il suo valore in 0 è $1 \neq 0$, quindi non è dispari, e i suoi valori in 1 e in $-1$ sono circa $1.54$ e $-0.46$, quindi non è pari.
4. $e^x > 0$ per ogni $x$, quindi $(x - 2) e^x$ ha il segno di $x - 2$. È positivo per $x > 2$.
:::

::: answer chk:nfo-quotients
1. Il denominatore $x^2 - 9 = (x - 3)(x + 3)$ si annulla in $\pm 3$, quindi il dominio è $x \neq \pm 3$. Per $x \neq -3$ il quoziente è $\frac{1}{x - 3}$. Il grafico ha un buco in $(-3, -\frac{1}{6})$ e un asintoto verticale $x = 3$.
2. Gli zeri sono 0 e 3, e il denominatore si annulla in $-1$. Un diagramma dei segni dà: negativo per $x < -1$, positivo per $-1 < x < 0$, negativo per $0 < x < 3$, positivo per $x > 3$. Quindi il quoziente è negativo per $x < -1$ e per $0 < x < 3$.
3. I valori sono circa $0.49958$ e $0.4999958$. Il quoziente sembra avvicinarsi a $\frac{1}{2}$. L'@exr:nfo-cos-ratio spiega il perché.
4. $\frac{\sin (-x)}{-x} = \frac{-\sin x}{-x} = \frac{\sin x}{x}$. È il quoziente di due funzioni dispari.
:::

::: answer chk:nfo-compositions
1. $\sqrt{\cos x}$: prima il coseno, poi la radice quadrata. $e^{\sin x}$: prima il seno, poi l'esponenziale di base $e$. La seconda è definita per ogni $x$; la prima solo dove $\cos x \ge 0$.
2. $f(g(x)) = 2x^2 + 1$ e $g(f(x)) = (2x + 1)^2 = 4x^2 + 4x + 1$. Sono uguali quando $2x^2 + 4x = 0$, cioè in $x = 0$ e $x = -2$.
3. Per $x \ge 0$ la funzione interna $-x^2$ decresce ed $e^u$ cresce. Per la @prop:nfo-monotone, $e^{-x^2}$ decresce.
4. $1 - e^x > 0$ significa $e^x < 1$, cioè $x < 0$.
:::

::: answer chk:nfo-transformations
1. Qui $a = 3$, $b = 1$, $c = -1$ e $d = -4$. Traslazione di 1 verso sinistra, dilatazione verticale del fattore 3 e traslazione di 4 verso il basso. Il vertice $(0, 0)$ va in $(-1, -4)$.
2. Scrivi $-\cos (2x + \pi) + 3 = -\cos \left(2\left(x + \frac{\pi}{2}\right)\right) + 3$. L'ampiezza è 1, il periodo è $\pi$, lo sfasamento è $\frac{\pi}{2}$ verso sinistra e la linea media è $y = 3$. Infatti $\cos (2x + \pi) = -\cos 2x$, quindi la funzione è $\cos 2x + 3$.
3. $|x^2 - 4|$ ribalta verso l'alto l'arco della parabola compreso tra $-2$ e 2, quindi ha degli angoli in $(\pm 2, 0)$ e vale 4 in 0. $|x|^2 - 4 = x^2 - 4$, perché $|x|^2 = x^2$.
4. $2e^{3x - 6} = 2e^{3(x - 2)}$, quindi $a = 2$, $b = 3$, $c = 2$ e $d = 0$. Per la @prop:nfo-move il punto $(1, e)$ va in $\left(2 + \frac{1}{3}, 2e\right) = \left(\frac{7}{3}, 2e\right)$.
:::

::: answer chk:nfo-domain-hunt
1. La radice richiede $-3 \le x \le 3$ e il logaritmo richiede $x > 0$. Il dominio è $0 < x \le 3$.
2. La radice deve essere positiva, perché si trova al denominatore: $x^2 - x - 6 = (x - 3)(x + 2) > 0$. Il dominio è $x < -2$ oppure $x > 3$.
3. $\sin x > 0$ per $0 < x < \pi$ e per $2\pi < x < 3\pi$. Questi due intervalli sono il dominio nell'intervallo $0 < x < 4\pi$.
4. No. La prima richiede $\frac{x}{x - 1} > 0$, cioè $x < 0$ oppure $x > 1$. La seconda richiede $x > 0$ e $x > 1$, cioè $x > 1$. Le due funzioni coincidono per $x > 1$, ma solo la prima è definita per $x < 0$.
:::

## Esercizi

::: solution exr:nfo-domain-sum
(a) $x \ge 1$ e $x < 5$: il dominio è $1 \le x < 5$. (b) $x \neq 0$ e $x \ge -4$. (c) $x > 0$, perché $e^x$ è definita ovunque.
:::

::: solution exr:nfo-parity
(a) Dispari: una funzione pari per una dispari. (b) Dispari: una somma di due funzioni dispari. (c) Pari: sostituire $x$ con $-x$ scambia i due termini. (d) Nessuna delle due: $x \cos x$ è dispari, ma il termine 1 rovina tutto, perché il valore in 1 è circa $1.54$ e in $-1$ circa $0.46$. (e) Pari: un quoziente di due funzioni dispari.
:::

::: solution exr:nfo-cancel
$x^2 + x - 6 = (x + 3)(x - 2)$, quindi per $x \neq 2$ il quoziente è $x + 3$. Il grafico è la retta $y = x + 3$ con un buco in $(2, 5)$.
:::

::: solution exr:nfo-chains
(a) Moltiplica per 3 e aggiungi 1, poi eleva alla quinta. (b) Coseno, poi $e$ elevato al risultato. (c) Eleva al quadrato, aggiungi 1, poi prendi il logaritmo. (d) Sottrai 2, prendi la radice quadrata, poi prendi il reciproco.
:::

::: solution exr:nfo-compose-pair
$f(g(x)) = \sqrt{x} + 3$, con dominio $x \ge 0$. $g(f(x)) = \sqrt{x + 3}$, con dominio $x \ge -3$.
:::

::: solution exr:nfo-shift-read
Qui $a = -2$, $b = 1$, $c = 1$ e $d = 4$. Rifletti rispetto all'asse $x$ e dilata verticalmente del fattore 2, poi trasla di 1 verso destra e di 4 verso l'alto. Il punto $(0, 0)$ va in $(1, 4)$ e $(1, 1)$ va in $(2, -2 + 4) = (2, 2)$.
:::

::: solution exr:nfo-damped-cos
L'inviluppo è $y = \pm e^{-x}$. Il grafico tocca l'inviluppo superiore dove $\cos 2x = 1$, cioè in $x = 0$, $\pi$ e $2\pi$, e quello inferiore dove $\cos 2x = -1$, cioè in $x = \frac{\pi}{2}$ e $\frac{3\pi}{2}$. I suoi zeri sono in $x = \frac{\pi}{4} + \frac{k\pi}{2}$. Le oscillazioni si riducono del fattore $e^{-\pi} \approx 0.043$ a ogni periodo, quindi dopo la prima oscillazione l'onda è difficile da vedere.
:::

::: solution exr:nfo-sign-chart
$\frac{x^2 - 1}{x^2 - 4x} = \frac{(x - 1)(x + 1)}{x(x - 4)}$. Gli zeri sono $\pm 1$ e gli asintoti verticali sono $x = 0$ e $x = 4$. Contando i fattori negativi: positivo per $x < -1$, negativo per $-1 < x < 0$, positivo per $0 < x < 1$, negativo per $1 < x < 4$, positivo per $x > 4$.
:::

::: solution exr:nfo-hole-asymptote
$\frac{(x - 1)(x - 2)}{(x - 1)(x + 1)} = \frac{x - 2}{x + 1}$ per $x \neq 1$. In $x = 1$ il quoziente semplificato vale $-\frac{1}{2}$, quindi c'è un buco in $(1, -\frac{1}{2})$. In $x = -1$ il numeratore vale $-3 \neq 0$, quindi $x = -1$ è un asintoto verticale.
:::

::: solution exr:nfo-tan-ratio
Sia $0 < x < \frac{\pi}{2}$. Allora $\cos x > 0$, e $\frac{\tan x}{x} = \frac{\sin x}{x} \cdot \frac{1}{\cos x} > \cos x \cdot \frac{1}{\cos x} = 1$ per il @thm:nfo-sinc. La funzione è pari, quindi vale lo stesso per $-\frac{\pi}{2} < x < 0$. La tabella dà $1.0926$, $1.00335$ e $1.0000333$. Quando $x$ si avvicina a 0, sia $\frac{\sin x}{x}$ sia $\cos x$ si avvicinano a 1, quindi $\frac{\tan x}{x}$ si avvicina a 1.
:::

::: solution exr:nfo-domain-hard
(a) La radice richiede $-2 \le x \le 2$, il logaritmo richiede $x > -1$ e il denominatore richiede $\ln (x + 1) \neq 0$, cioè $x \neq 0$. Il dominio è $-1 < x \le 2$ con $x \neq 0$. (b) $e^x > 2$ significa $x > \ln 2$. (c) $x - \lfloor x \rfloor \ge 0$ per ogni $x$, quindi il dominio è tutta la retta.
:::

::: solution exr:nfo-riders
Il tetto è di 500 mila giocatori. La metà si raggiunge in $t = 20$, quando l'esponente è 0. Il giorno del lancio, $N(0) = \frac{500}{1 + e^{6}} \approx \frac{500}{404.4} \approx 1.24$, cioè circa 1240 giocatori.
:::

::: solution exr:nfo-abs-sin
$|\sin x|$ è una fila di archi uguali sopra l'asse ed è periodica di periodo $\pi$. $\sin |x|$ vale $\sin x$ per $x \ge 0$ ed è l'immagine simmetrica per $x < 0$. Ha un angolo solo in $x = 0$, quindi non è periodica: una traslazione di un grafico periodico ripeterebbe l'angolo.
:::

::: solution exr:nfo-compose-parity
Se $g$ è pari, allora $f(g(-x)) = f(g(x))$. Se $f$ e $g$ sono dispari, allora $f(g(-x)) = f(-g(x)) = -f(g(x))$. Quindi $e^{-x^2}$ è pari, perché $-x^2$ è pari, e $\sin (x^3)$ è dispari, perché $\sin$ e $x^3$ sono dispari.
:::

::: hint exr:nfo-wave-fit
La linea media è a metà tra 1 e 5 e l'ampiezza è metà della distanza. Il seno ha il suo massimo in $\frac{\pi}{2}$.
:::

::: solution exr:nfo-wave-fit
L'ampiezza è $a = \frac{5 - 1}{2} = 2$ e la linea media è $d = 3$. Il periodo $\frac{2\pi}{b} = 4$ dà $b = \frac{\pi}{2}$. Il massimo del seno si ha per $b(x - c) = \frac{\pi}{2}$ e lo vogliamo in $x = 1$: $\frac{\pi}{2}(1 - c) = \frac{\pi}{2}$, quindi $c = 0$. Una risposta è $y = 2 \sin \frac{\pi x}{2} + 3$. Va bene anche qualsiasi $c = 4k$ con $k$ intero.
:::

::: hint exr:nfo-cos-ratio
Scrivi il quoziente come $\frac{1}{2} \left(\frac{\sin (x/2)}{x/2}\right)^2$.
:::

::: solution exr:nfo-cos-ratio
$\frac{1 - \cos x}{x^2} = \frac{2 \sin^2 (x/2)}{x^2} = \frac{1}{2} \left(\frac{\sin (x/2)}{x/2}\right)^2$. Avvicinandosi a 0, anche $\frac{x}{2}$ si avvicina a 0. Per il @thm:nfo-sinc, $\frac{\sin (x/2)}{x/2}$ si avvicina a 1, quindi il quoziente si avvicina a $\frac{1}{2}$.
:::

::: hint exr:nfo-two-roots
Entrambe le radici richiedono una condizione su $\sin x$. Quali numeri la soddisfano entrambe?
:::

::: solution exr:nfo-two-roots
La prima radice richiede $\sin x \ge 0$ e la seconda richiede $\sin x \le 0$. Entrambe valgono solo dove $\sin x = 0$, cioè in $x = k\pi$ con $k$ intero. Lì il valore è 0. Quindi il grafico è una fila di punti isolati $(k\pi, 0)$, senza nulla in mezzo.
:::

::: hint exr:nfo-x-plus-sin
Prendi $a > b$ e $t = \frac{a - b}{2}$. Dimostra che $|\sin t| < t$ per ogni $t > 0$.
:::

::: solution exr:nfo-x-plus-sin
Sia $a > b$ e $t = \frac{a - b}{2} > 0$. Allora
$$ (a + \sin a) - (b + \sin b) = 2t + 2 \cos \frac{a + b}{2} \sin t. $$
Innanzitutto $|\sin t| < t$: per $0 < t < \frac{\pi}{2}$ è il @thm:nfo-sinc, mentre per $t \ge \frac{\pi}{2}$ si ha $|\sin t| \le 1 < \frac{\pi}{2} \le t$. Quindi il secondo termine ha modulo al massimo $2|\sin t| < 2t$ e la differenza è positiva. Perciò $a + \sin a > b + \sin b$ ogni volta che $a > b$.
:::
