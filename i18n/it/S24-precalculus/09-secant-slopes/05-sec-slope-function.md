---
title: "La funzione pendenza"
source: content/S24-precalculus/09-secant-slopes/05-sec-slope-function.md
source_hash: "46d2e7f1"
translator: agent
reviewed_by: ""
---

Il grafico di $y = x^2$ ha pendenza $2a$ nel punto dove $x = a$. Il punto era fissato in ogni calcolo, ma la risposta è una formula in $a$. Per $x = 1$ la pendenza è 2, per $x = 3$ è 6 e per $x = -2$ è $-4$. Quindi le pendenze di una funzione formano una nuova funzione.

## Le pendenze formano una funzione

::: definition def:sec-slope-function (La funzione pendenza)
Sia $f$ definita su un intervallo aperto e supponiamo che il suo grafico abbia una pendenza in ogni punto dell'intervallo. La funzione che associa a ogni $x$ dell'intervallo la pendenza del grafico in $(x, f(x))$ è la **funzione pendenza** di $f$.
:::

I risultati della @sec:sec-powers e della @sec:sec-exp-sin forniscono una tabella.

| funzione | $x^n$ | $\frac1x$ | $\sqrt x$ | $e^x$ | $b^x$ | $\sin x$ | $\cos x$ |
|---|---|---|---|---|---|---|---|
| funzione pendenza | $n x^{n-1}$ | $-\frac{1}{x^2}$ | $\frac{1}{2\sqrt x}$ | $e^x$ | $(\ln b)\, b^x$ | $\cos x$ | $-\sin x$ |

Qui $n \ge 1$ è un numero intero e $b > 0$. Il reciproco richiede $x \ne 0$ e la radice richiede $x > 0$. Per la @prop:sec-sum-rule, la funzione pendenza di una somma è la somma delle funzioni pendenza, e un fattore costante resta davanti. Quindi la funzione pendenza di $5x^3 - 2\sin x + 7$ è $15x^2 - 2\cos x$.

Due casi della tabella saltano all'occhio. La funzione $e^x$ è la propria funzione pendenza. La funzione $2^x$ ha funzione pendenza $(\ln 2)\, 2^x \approx 0.693 \cdot 2^x$, un multiplo fisso di sé stessa.

::: example ex:sec-growth-rate (Il tasso di crescita dei batteri)
Nell'@ex:sec-population c'erano $P(t) = 1000 \cdot 2^t$ cellule dopo $t$ ore. Per il @cor:sec-base e la regola dei multipli, la pendenza di $P$ al tempo $t$ è
$$ 1000 \cdot (\ln 2)\, 2^t = (\ln 2)\, P(t) \approx 0.693\, P(t) $$
cellule all'ora. All'inizio la coltura cresce di circa 693 cellule all'ora; quando ha 8000 cellule, di circa 5545 cellule all'ora. Il tasso di crescita è proporzionale al numero di cellule: per questo anche il tasso raddoppia ogni ora.
:::

## Disegnare a mano una funzione pendenza

Possiamo tracciare a mano una funzione pendenza partendo dal grafico, senza formula. Leggi il grafico da sinistra a destra.

1. Dove la tangente è orizzontale, la funzione pendenza è 0.
2. Dove il grafico sale, la funzione pendenza è positiva, e dove scende, la funzione pendenza è negativa.
3. Dove il grafico è più ripido, la funzione pendenza è più lontana da 0.
4. In un punto angoloso, la funzione pendenza ha un salto.

::: example ex:sec-sketch (La funzione pendenza di una cubica)
La @fig:sec-slope-function mostra il grafico di $f(x) = x^3 - 3x$ sopra e la sua funzione pendenza sotto. Il grafico sale fino a $x = -1$, scende da $-1$ a $1$ e risale dopo 1. Quindi la funzione pendenza è positiva, poi negativa, poi positiva, con zeri in $\pm 1$. Il grafico scende più ripido che altrove in $x = 0$, dove la funzione pendenza ha il suo valore minimo. La formula dell'@ex:sec-cubic conferma il disegno: la funzione pendenza è $3x^2 - 3$, una parabola con zeri in $\pm 1$ e valore minimo $-3$ in 0.
:::

::: figure fig:sec-slope-function {fig=s24-sec-slope-function width=0.85}
Sopra, il grafico di $f(x) = x^3 - 3x$, con tangenti orizzontali nel massimo $(-1, 2)$ e nel minimo $(1, -2)$. Sotto, sulla stessa scala di $x$, la sua funzione pendenza $3x^2 - 3$. È positiva dove $f$ sale, negativa dove $f$ scende, e 0 sotto il massimo e il minimo.
:::

## Massimi, minimi e flessi orizzontali

Una funzione $f$ ha un massimo in $a$ se $f(x) \le f(a)$ per ogni $x$ in un intervallo aperto attorno ad $a$. Ha un minimo in $a$ se $f(x) \ge f(a)$ per ogni $x$ di un intervallo così. In cima a una collina dolce, per un istante, il sentiero è orizzontale. Il teorema seguente lo dice con le pendenze.

::: theorem thm:sec-peak (La pendenza in un massimo o in un minimo)
Se $f$ ha un massimo o un minimo in $a$, e il suo grafico ha una pendenza in $(a, f(a))$, allora questa pendenza è 0.
:::

::: proof
Supponiamo che $f$ abbia un massimo in $a$ e sia $m$ la pendenza. Per i passi $h_n = \frac1n$, da un certo indice in poi $a + h_n$ appartiene all'intervallo, quindi $f(a + h_n) - f(a) \le 0$ e le pendenze delle rette secanti sono $\le 0$. Un limite di numeri $\le 0$ è $\le 0$, per l'@exr:sql-sign, quindi $m \le 0$. Per $h_n = -\frac1n$ il numeratore è $\le 0$ e il denominatore è negativo, quindi le pendenze delle rette secanti sono $\ge 0$, e $m \ge 0$. Quindi $m = 0$. Se $f$ ha un minimo in $a$, allora lì $-f$ ha un massimo, con pendenza $-m$ per la @prop:sec-sum-rule. Quindi $-m = 0$.
:::

Il viceversa è falso. Il grafico di $y = x^3$ ha pendenza $3 \cdot 0^2 = 0$ nell'origine, ma sale da entrambe le parti: $x^3 < 0$ per $x < 0$ e $x^3 > 0$ per $x > 0$. L'origine è un flesso orizzontale: né un massimo né un minimo. La @fig:sec-peaks mostra i tre casi.

::: figure fig:sec-peaks {fig=s24-sec-peaks width=0.9}
(a) Un massimo e un minimo di $y = x^3 - 3x$, con tangenti orizzontali. (b) Un flesso orizzontale di $y = x^3$ nell'origine: la tangente è l'asse $x$, ma il grafico sale da entrambe le parti e la attraversa.
:::

::: example ex:sec-box (Di nuovo la scatola di volume massimo)
Nell'@ex:ieq-box un foglio di lato 12 è diventato una scatola aperta con volume $V(x) = x(12 - 2x)^2 = 4x^3 - 48x^2 + 144x$, per $0 < x < 6$. La sua funzione pendenza è
$$ 12x^2 - 96x + 144 = 12(x - 2)(x - 6). $$
Nell'intervallo $0 < x < 6$ vale 0 solo in $x = 2$. Il volume è piccolo vicino a entrambi gli estremi, e N1 dimostra che c'è un valore massimo all'interno. Per il @thm:sec-peak, questo valore si trova dove la pendenza è 0, quindi in $x = 2$, con $V(2) = 128$. La disuguaglianza tra le medie del Capitolo 3 ha dato la stessa scatola.
:::

::: pitfall pit:sec-flat (Una pendenza nulla non è sempre un massimo)
Uno zero della funzione pendenza indica un candidato, non un massimo. Il punto potrebbe essere un minimo o un flesso orizzontale, come per $x^3$ in 0. E in un massimo la pendenza può anche non esistere: $-|x|$ ha un massimo in 0, ma lì non ha pendenza. Controlla ogni candidato con i segni della pendenza da entrambe le parti, e controlla anche i punti angolosi e gli estremi dell'intervallo.
:::

::: check chk:sec-slope-function
1. Scrivi le funzioni pendenza di $4x^5 - x^2$, $3e^x + \cos x$ e $10^x$.
2. Disegna un grafico che sale, ha una tangente orizzontale in $x = 2$ e poi scende. Sotto, disegna la sua funzione pendenza.
3. Trova i massimi e i minimi di $x^3 - 12x$ e di' quali sono massimi e quali minimi.
4. La pendenza di $f(x) = x^4$ in 0 è 0. L'origine è un massimo, un minimo o un flesso orizzontale?
:::
