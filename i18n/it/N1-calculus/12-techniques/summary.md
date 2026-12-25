---
title: Riepilogo
source: content/N1-calculus/12-techniques/summary.md
source_hash: "f975f466"
translator: agent
reviewed_by: ""
---

- Ogni voce della tabella delle primitive ha un motivo, una derivata dal Capitolo 7 o dal Capitolo 16 (@prop:tech-table). La regola lineare, la regola per $g'/g$ e la regola per $g^r g'$ estendono la tabella. La stessa funzione può avere primitive che sembrano diverse ma differiscono per una costante.
- Ogni funzione razionale è un polinomio più una somma di parti semplici $\frac{A}{(x - a)^k}$ e $\frac{Bx + C}{(x^2 + px + q)^k}$ (@thm:partial-fractions). Ha quindi una primitiva costruita con funzioni razionali, $\ln$ e $\arctan$ (@cor:tech-rational-antiderivative). Esegui prima la divisione quando il grado del numeratore non è minore.
- Le formule di bisezione permettono di integrare potenze di $\sin$ e $\cos$. La sostituzione $x = \sin \theta$ elimina $\sqrt{1 - x^2}$, e $x = \tan \theta$ elimina $1 + x^2$. Controlla il segno della radice quadrata.
- Un integrale improprio è un limite di integrali su $[a, b]$ per $b \to \infty$, oppure al variare di un estremo verso un punto in cui $f$ non è limitata (@def:improper-integral). Con due estremi impropri, si spezza e si prendono due limiti indipendenti. $\int_1^\infty x^{-p}$ converge per $p > 1$, e $\int_0^1 x^{-p}$ converge per $p < 1$.
- Se $0 \le f \le g$, la convergenza di $\int g$ implica la convergenza di $\int f$ (@prop:improper-comparison). La convergenza assoluta implica la convergenza (@prop:tech-absolute-convergence), ma non vale il viceversa.
- Criterio dell'integrale: per $f \ge 0$ decrescente, $\sum f(k)$ e $\int_1^\infty f$ convergono insieme, e la coda della serie è compresa tra due integrali (@thm:integral-test). Dà $H_n = \ln n + \gamma + \varepsilon_n$ con $\varepsilon_n \approx \frac{1}{2n}$ e la costante di Eulero $\gamma \approx 0.5772$ (@cor:euler-constant).
- $\int_{-\infty}^{\infty} e^{-x^2} \, dx = \sqrt \pi$ (@thm:gaussian-integral). La dimostrazione deriva sotto il segno di integrale (@lem:tech-differentiate-under).
- La funzione gamma $\Gamma(x) = \int_0^\infty t^{x-1} e^{-t} \, dt$ soddisfa $\Gamma(n + 1) = n!$ e $\Gamma(\tfrac12) = \sqrt \pi$ (@def:gamma-function, @prop:gamma-factorial).
- Il prodotto di Wallis $\frac21 \cdot \frac23 \cdot \frac43 \cdot \frac45 \cdots = \frac\pi2$ deriva dagli integrali di $\sin^n$ (@thm:wallis-product). La formula di Stirling $n! \sim \sqrt{2\pi n} \, (n/e)^n$ deriva dai trapezi sotto $\ln$, con la costante ricavata dal prodotto di Wallis (@thm:stirling).

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $\int_{a}^{\infty} f$ | l'integrale improprio di $f$ su $[a, \infty)$, il limite degli integrali su $[a, b]$ per $b \to \infty$ | @sec:tech-improper |
| $\gamma$ | la costante di Eulero, il limite di $H_n - \ln n$, circa 0.5772 | @sec:tech-integral-test |
| $\Gamma(x)$ | la funzione gamma, l'integrale di $t^{x - 1} e^{-t}$ su $(0, \infty)$, con $\Gamma(n + 1) = n!$ | @sec:tech-gamma-stirling |
