---
title: Una tabella di primitive
source: content/N1-calculus/12-techniques/01-tech-table.md
source_hash: "108fe38e"
translator: agent
reviewed_by: ""
---

Per la seconda forma del teorema fondamentale (@thm:ftc-second), $\int_a^b f = [G]_a^b$ quando $f$ è integrabile su $[a, b]$ e $G$ è una primitiva di $f$ su un intervallo che contiene $[a, b]$. Quindi una tabella di primitive è una tabella di integrali. Qui ogni voce è un'affermazione su una derivata, che noi dimostriamo. La tabella usa funzioni del Capitolo 16: la funzione esponenziale $e^x = \exp x$ (@def:exp), il logaritmo naturale $\ln$ (@def:log), il seno e il coseno (@def:sin, @def:cos), e la tangente e l'arcotangente (@def:tan, @def:arctan).

| $f(x)$ | una primitiva $G(x)$ | intervallo | motivo |
| --- | --- | --- | --- |
| $x^n$, $n \ge 0$ intero | $\dfrac{x^{n+1}}{n+1}$ | $\mathbb{R}$ | @prop:power-rule |
| $x^n$, $n \le -2$ intero | $\dfrac{x^{n+1}}{n+1}$ | $(0, \infty)$ oppure $(-\infty, 0)$ | @prop:power-rule |
| $x^r$, $r \ne -1$ reale | $\dfrac{x^{r+1}}{r+1}$ | $(0, \infty)$ | @eq:elem-xr-derivative |
| $\dfrac1x$ | $\ln \lvert x \rvert$ | $(0, \infty)$ oppure $(-\infty, 0)$ | @thm:elem-log-derivative |
| $e^{ax}$, $a \ne 0$ | $\dfrac{e^{ax}}{a}$ | $\mathbb{R}$ | @thm:exp-derivative |
| $\sin x$ | $-\cos x$ | $\mathbb{R}$ | @thm:sin-cos-derivatives |
| $\cos x$ | $\sin x$ | $\mathbb{R}$ | @thm:sin-cos-derivatives |
| $\dfrac{1}{\cos^2 x}$ | $\tan x$ | $(-\pi/2, \pi/2)$ | @eq:elem-tan-derivative |
| $\dfrac{1}{1 + x^2}$ | $\arctan x$ | $\mathbb{R}$ | @eq:elem-arctan-derivative |
| $\dfrac{1}{\sqrt{1 - x^2}}$ | $\arcsin x$ | $(-1, 1)$ | @exr:elem-arcsin |
| $\ln x$ | $x \ln x - x$ | $(0, \infty)$ | la regola del prodotto |

::: proposition prop:tech-table (La tabella delle primitive)
In ogni riga della tabella qui sopra, la funzione $G$ è una primitiva di $f$ su ciascun intervallo della riga.
:::

::: proof
Deriviamo $G$ in ogni riga. La regola di derivazione delle potenze (@prop:power-rule) dà $(x^{n+1})' = (n + 1) x^n$ per ogni intero $n$, su $\mathbb{R}$ per $n \ge 0$ e lontano da 0 per $n \le -2$. Dividiamo per $n + 1 \ne 0$. Per un reale $r$, l'@eq:elem-xr-derivative dà $(x^{r+1})' = (r + 1) x^r$ su $(0, \infty)$. Su $(0, \infty)$ si ha $\ln' x = 1/x$ per il @thm:elem-log-derivative. Su $(-\infty, 0)$ la regola della catena (@thm:chain-rule) dà $\big(\ln(-x)\big)' = \frac{1}{-x} \cdot (-1) = \frac1x$. Per il @thm:exp-derivative e la regola della catena, $(e^{ax})' = a e^{ax}$. Le righe del seno e del coseno sono il @thm:sin-cos-derivatives: $(-\cos)' = \sin$ e $\sin' = \cos$. Le righe della tangente e dell'arcotangente sono l'@eq:elem-tan-derivative e l'@eq:elem-arctan-derivative. La riga dell'arcoseno è la parte 2 dell'@exr:elem-arcsin. Nell'ultima riga la regola del prodotto (@thm:derivative-rules) dà $(x \ln x - x)' = \ln x + x \cdot \frac1x - 1 = \ln x$.
:::

::: lean prop:tech-table
:::

## Tre regole che estendono la tabella

La regola della catena trasforma ogni voce in una famiglia di voci.

1. Se $G$ è una primitiva di $f$ su un intervallo e $a \ne 0$, allora $\frac1a G(ax + b)$ è una primitiva di $f(ax + b)$, sull'insieme degli $x$ tali che $ax + b$ sta in quell'intervallo.
2. Se $g$ è derivabile e non si annulla su un intervallo, allora $\ln \lvert g \rvert$ lì è una primitiva di $g'/g$. Il motivo è la riga di $1/x$ insieme alla regola della catena.
3. Se $g$ è derivabile su un intervallo e $r \ne -1$, allora $g^{r+1}/(r + 1)$ è una primitiva di $g^r g'$, con $g > 0$ quando $r$ non è intero.

La terza regola è la sostituzione (@thm:substitution) letta al contrario, e lo sono anche le altre due. L'integrazione per parti (@thm:integration-by-parts) fornisce un'altra voce: per $\ln x = 1 \cdot \ln x$ prendi $g' = 1$. Allora
$$ \int_1^x \ln t \, dt = \big[ t \ln t \big]_1^x - \int_1^x t \cdot \frac1t \, dt = x \ln x - x + 1 . $$

::: example ex:tech-table (Integrali dalla tabella)
1. Per la regola 1 con $a = 2$, $\int_0^1 e^{2x} \, dx = \big[ \tfrac12 e^{2x} \big]_0^1 = \tfrac12 (e^2 - 1) \approx 3.1945$.
2. Per la regola 1 con $a = 2$ e la riga dell'arcotangente, $\int_0^{1/2} \frac{dx}{1 + 4x^2} = \big[ \tfrac12 \arctan(2x) \big]_0^{1/2} = \tfrac12 \arctan 1 = \frac\pi8$, poiché $\arctan 1 = \pi/4$ per il Capitolo 16.
3. Per la regola 2 con $g(x) = 1 + x^2$, $\int_0^1 \frac{x}{1 + x^2} \, dx = \tfrac12 \big[ \ln(1 + x^2) \big]_0^1 = \tfrac12 \ln 2 \approx 0.3466$.
4. Per la regola 2 con $g = \cos$, che è positiva su $(-\pi/2, \pi/2)$, la funzione $-\ln(\cos x)$ su quell'intervallo è una primitiva di $\tan x = \sin x / \cos x$. Quindi $\int_0^{\pi/4} \tan x \, dx = -\ln \cos(\pi/4) = \ln \sqrt 2 = \tfrac12 \ln 2$, con $\cos(\pi/4) = 1/\sqrt 2$ dal Capitolo 16.
5. Per la regola 3 con $g(x) = 1 + x^3$ e $r = \tfrac12$, $\int_0^2 x^2 \sqrt{1 + x^3} \, dx = \tfrac13 \cdot \tfrac23 \big[ (1 + x^3)^{3/2} \big]_0^2 = \tfrac29 (27 - 1) = \tfrac{52}{9}$.
:::

::: pitfall pit:tech-different-forms
Due metodi possono dare primitive che sembrano diverse. Per $2 \sin x \cos x$, la regola 3 con $g = \sin$ dà $\sin^2 x$, e la regola 3 con $g = \cos$ dà $-\cos^2 x$. Entrambe sono corrette. Differiscono per la costante $\sin^2 x + \cos^2 x = 1$ (@prop:sin-sq-add-cos-sq), come afferma la @prop:antiderivatives-differ-by-constant. Prima di cercare un errore, controlla se le due risposte differiscono per una costante.
:::

## Funzioni senza una formula per la primitiva

Ogni funzione continua ammette una primitiva, cioè la sua funzione integrale (@cor:ftc-antiderivative-exists). Ma la primitiva può non avere una formula costruita con le funzioni della tabella. Joseph Liouville dimostrò negli anni Trenta dell'Ottocento che $e^{-x^2}$, $\sin x / x$ e $1/\ln x$ non hanno una primitiva costruita con funzioni razionali, $\exp$, $\ln$, le funzioni goniometriche e le loro inverse mediante somme, prodotti, quozienti e composizioni. Qui non lo dimostriamo. Per tali funzioni calcoliamo integrali particolari con altri mezzi, come nella @sec:tech-gaussian per $e^{-x^2}$ su tutta la retta reale. Il Capitolo 13 calcola gli altri numericamente.

::: check chk:tech-table
1. Calcola $\int_0^1 \frac{dx}{2x + 1}$ e $\int_0^{\pi/2} \cos(2x) \, dx$.
2. Trova una primitiva di $\frac{e^x}{1 + e^x}$ su $\mathbb{R}$.
3. Perché $\ln \lvert x \rvert$ non è una primitiva di $1/x$ su $[-1, 1]$?
:::
