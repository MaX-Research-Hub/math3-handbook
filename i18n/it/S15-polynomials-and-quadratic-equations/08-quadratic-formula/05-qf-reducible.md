---
title: Equazioni che diventano di secondo grado
source: content/S15-polynomials-and-quadratic-equations/08-quadratic-formula/05-qf-reducible.md
source_hash: "38695178"
translator: agent
reviewed_by: ""
---

Alcune equazioni non sono di secondo grado, ma una nuova lettera le rende di secondo grado. Risolviamo l'equazione di secondo grado nella nuova lettera e poi torniamo a $x$. Ogni ritorno a $x$ può dare due radici, una radice oppure nessuna, quindi serve attenzione alla fine.

## Equazioni biquadratiche

L'equazione $x^4 - 5x^2 + 4 = 0$ ha grado 4. Ma contiene solo potenze pari di $x$, e $x^4 = \left(x^2\right)^2$. Quindi è un'equazione di secondo grado in $x^2$.

::: definition def:qf-biquadratic (Equazione biquadratica)
Un'**equazione biquadratica** è un'equazione $ax^4 + bx^2 + c = 0$ con numeri $a$, $b$, $c$ e $a \ne 0$.
:::

Per risolverla, poni $t = x^2$. Allora $ax^4 + bx^2 + c = at^2 + bt + c$. Risolvi $at^2 + bt + c = 0$ rispetto a $t$. Poi, per ogni radice $t$, risolvi $x^2 = t$: ottieni due valori di $x$ se $t > 0$, uno se $t = 0$ e nessuno se $t < 0$.

::: example ex:qf-biquadratic
Risolvi $x^4 - 5x^2 + 4 = 0$.

Poni $t = x^2$: $t^2 - 5t + 4 = 0$, cioè $(t - 1)(t - 4) = 0$. Quindi $t = 1$ oppure $t = 4$.

Da $x^2 = 1$: $x = 1$ oppure $x = -1$. Da $x^2 = 4$: $x = 2$ oppure $x = -2$. L'equazione ha quattro radici: $-2$, $-1$, $1$, $2$ (@fig:qf-biquadratic).
:::

::: figure fig:qf-biquadratic {fig=s15-qf-biquadratic width=0.8}
Il grafico di $y = x^4 - 5x^2 + 4$. Interseca l'asse $x$ in $-2$, $-1$, $1$ e $2$. Il grafico è simmetrico rispetto all'asse $y$, perché $x$ e $-x$ danno lo stesso $x^2$.
:::

Le radici vengono a coppie $\pm x$, perché nell'equazione compare solo $x^2$.

::: example ex:qf-biquadratic-reject
Risolvi $x^4 + 3x^2 - 4 = 0$.

Poni $t = x^2$: $t^2 + 3t - 4 = 0$, cioè $(t - 1)(t + 4) = 0$. Quindi $t = 1$ oppure $t = -4$.

Da $x^2 = 1$: $x = \pm 1$. L'equazione $x^2 = -4$ non ha soluzioni, perché un quadrato non è mai negativo. Quindi l'equazione ha le due radici $1$ e $-1$.
:::

::: example ex:qf-biquadratic-none
Risolvi $x^4 + 5x^2 + 6 = 0$.

Poni $t = x^2$: $t^2 + 5t + 6 = 0$, quindi $t = -2$ oppure $t = -3$. Entrambi sono negativi, quindi nessun $x$ va bene. L'equazione non ha radici.

Avremmo potuto capirlo subito: $x^4 \ge 0$ e $5x^2 \ge 0$, quindi il membro di sinistra è almeno 6.
:::

::: pitfall pit:qf-stop-at-t
Le radici dell'equazione in $t$ non sono la risposta. La domanda riguarda $x$. Nell'@ex:qf-biquadratic, la risposta «$t = 1$ oppure $t = 4$» è solo metà del lavoro.
:::

Un'equazione biquadratica può avere 0, 1, 2, 3 o 4 radici. Per esempio, $x^4 - x^2 = 0$ dà $t = 0$ oppure $t = 1$, e quindi le tre radici $0$, $1$, $-1$. E $x^4 + x^2 = 0$ dà $t = 0$ oppure $t = -1$, e quindi l'unica radice $0$.

## Altre sostituzioni

Lo stesso ragionamento funziona ogni volta che un'espressione compare in un'equazione sia da sola sia al quadrato.

::: example ex:qf-substitution
Risolvi $\left(x^2 + x\right)^2 - 8\left(x^2 + x\right) + 12 = 0$.

Poni $t = x^2 + x$: $t^2 - 8t + 12 = 0$, cioè $(t - 2)(t - 6) = 0$.

Da $x^2 + x = 2$: $x^2 + x - 2 = 0$, quindi $(x - 1)(x + 2) = 0$, e $x = 1$ oppure $x = -2$.

Da $x^2 + x = 6$: $x^2 + x - 6 = 0$, quindi $(x - 2)(x + 3) = 0$, e $x = 2$ oppure $x = -3$.

Le radici sono $-3$, $-2$, $1$, $2$.
:::

Sviluppare le parentesi darebbe un'equazione di grado 4 con tutte le potenze di $x$. La sostituzione lo evita.

::: example ex:qf-root-substitution
Risolvi $x - 5\sqrt{x} + 6 = 0$.

Il radicale $\sqrt{x}$ richiede $x \ge 0$. Poni $t = \sqrt{x} \ge 0$, quindi $x = t^2$: $t^2 - 5t + 6 = 0$, e $t = 2$ oppure $t = 3$. Entrambi sono almeno 0. Da $\sqrt{x} = 2$: $x = 4$. Da $\sqrt{x} = 3$: $x = 9$.

Verifica: $4 - 5 \cdot 2 + 6 = 0$ e $9 - 5 \cdot 3 + 6 = 0$.
:::

## Equazioni con frazioni

::: example ex:qf-fraction
Risolvi $x + \dfrac{6}{x} = 5$.

La frazione richiede $x \ne 0$. Moltiplica entrambi i membri per $x$: $x^2 + 6 = 5x$, cioè $x^2 - 5x + 6 = 0$. Quindi $x = 2$ oppure $x = 3$. Nessuno dei due è 0, quindi entrambi sono radici. Verifica: $2 + 3 = 5$ e $3 + 2 = 5$. La @fig:qf-fraction mostra le due soluzioni come punti d'incontro.
:::

::: figure fig:qf-fraction {fig=s15-qf-fraction width=0.75}
Il grafico di $y = x + \frac{6}{x}$ per $x > 0$ e la retta $y = 5$. Si incontrano in $x = 2$ e $x = 3$, le radici di $x + \frac{6}{x} = 5$. Il punto più basso della curva è in $x = \sqrt{6}$, con $y = 2\sqrt{6} \approx 4.9$.
:::

Moltiplicare per $x$ è un passo sicuro solo se $x \ne 0$. Quando il denominatore contiene $x$, una radice della nuova equazione può annullare il denominatore di partenza. Un numero di questo tipo non è una radice dell'equazione di partenza.

::: example ex:qf-fraction-false
Risolvi $\dfrac{x^2}{x - 1} = \dfrac{1}{x - 1}$.

Le frazioni richiedono $x \ne 1$. Moltiplica per $x - 1$: $x^2 = 1$, quindi $x = 1$ oppure $x = -1$. Ma $x = 1$ annulla il denominatore, quindi non è una radice. L'unica radice è $x = -1$.

Verifica: $\frac{1}{-2} = \frac{1}{-2}$.
:::

::: pitfall pit:qf-domain-first
Scrivi i valori vietati prima di moltiplicare. Alla fine, elimina ogni candidato vietato. Una verifica dimenticata porta a una «radice» che annulla un denominatore.
:::

## Equazioni con una radice quadrata

::: example ex:qf-root-equation
Risolvi $x = \sqrt{x + 6}$.

Eleva al quadrato entrambi i membri: $x^2 = x + 6$, quindi $x^2 - x - 6 = 0$, e $(x - 3)(x + 2) = 0$. I candidati sono $3$ e $-2$.

Verifica con $x = 3$: $\sqrt{9} = 3$. È una radice. Verifica con $x = -2$: $\sqrt{4} = 2$, non $-2$. Non è una radice. L'unica radice è $x = 3$.
:::

Da dove viene $-2$? Per la @prop:zp-squaring, $x^2 = \left(\sqrt{x + 6}\right)^2$ vale esattamente quando $x = \sqrt{x + 6}$ oppure $x = -\sqrt{x + 6}$. Il numero $-2$ risolve la seconda equazione: $-\sqrt{4} = -2$. La @fig:qf-root-curve mostra la retta $y = x$ e le due curve $y = \sqrt{x + 6}$ e $y = -\sqrt{x + 6}$.

::: figure fig:qf-root-curve {fig=s15-qf-root-curve width=0.75}
La retta $y = x$ incontra la curva superiore $y = \sqrt{x + 6}$ in $(3, 3)$ e la curva inferiore $y = -\sqrt{x + 6}$ in $(-2, -2)$. Dopo l'elevamento al quadrato, l'equazione non distingue più le due curve, quindi dà entrambi i punti. Solo il primo è una radice di $x = \sqrt{x + 6}$.
:::

::: pitfall pit:qf-no-check
Dopo l'elevamento al quadrato, la verifica non è una scelta: fa parte della soluzione. Una radice quadrata non è mai negativa, quindi un candidato che rende negativo l'altro membro non è mai una radice.
:::

::: check chk:qf-reducible
1. Risolvi: (a) $x^4 - 13x^2 + 36 = 0$ (b) $x^4 - 2x^2 - 8 = 0$ (c) $2x^4 + 7x^2 + 3 = 0$.
2. Risolvi $x - \dfrac{12}{x} = 1$.
3. Risolvi $x + 2 = \sqrt{4x + 13}$ e verifica entrambi i candidati.
4. Scrivi un'equazione biquadratica che abbia esattamente le radici $-3$ e $3$.
:::
