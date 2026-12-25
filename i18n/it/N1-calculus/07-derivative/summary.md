---
title: Riepilogo
source: content/N1-calculus/07-derivative/summary.md
source_hash: "2fc29609"
translator: agent
reviewed_by: ""
---

- La derivata di $f$ in $a$ è il limite del rapporto incrementale: $f'(a) = \lim_{h \to 0} \big(f(a + h) - f(a)\big)/h$ (@def:derivative). È la pendenza della retta tangente $y = f(a) + f'(a)(x - a)$ (@def:tangent-line) e il tasso di variazione di $f$ in $a$.
- $f$ è derivabile in $a$ con $f'(a) = L$ se e solo se $f(a + h) = f(a) + Lh + h\,\varepsilon(h)$ con $\varepsilon(h) \to 0 = \varepsilon(0)$ (@prop:linear-approximation). La retta tangente è l'unica retta per $(a, f(a))$ con un errore piccolo rispetto a $h$.
- Una funzione derivabile è continua (@thm:differentiable-continuous). Il viceversa è falso: la derivata può mancare dove il grafico ha un punto angoloso ($|x|$), una tangente verticale ($\sqrt[3]{x}$) o un'oscillazione ($x\sin(1/x)$).
- Le regole: $(f + g)' = f' + g'$, $(cf)' = cf'$, $(fg)' = f'g + fg'$ e $(f/g)' = (f'g - fg')/g^2$ (@thm:derivative-rules); $(x^n)' = n x^{n - 1}$ (@prop:power-rule).
- La regola della catena: $(f \circ g)'(a) = f'(g(a))\,g'(a)$ (@thm:chain-rule).
- Se $f$ è continua e strettamente monotona e $f'(a) \ne 0$, allora $(f^{-1})'(f(a)) = 1/f'(a)$ (@thm:inverse-derivative). Ne segue che $(x^r)' = r x^{r - 1}$ per $r$ razionale e $x > 0$ (@cor:der-rational-power).
- Derivate superiori: $f'' = (f')'$ e $f^{(n)} = (f^{(n - 1)})'$ (@def:higher-derivative). $f$ è di classe $C^k$ quando $f^{(k)}$ esiste ed è continua (@def:class-ck); $x^k|x|$ è di classe $C^k$ ma non di classe $C^{k+1}$.

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $f'$ | la derivata di $f$, con valore $f'(a)$ in $a$ | @sec:der-definition |
| $\frac{df}{dx}$ | la derivata di $f$, nella notazione di Leibniz | @sec:der-definition |
| $f'_{+}$, $f'_{-}$ | la derivata destra e la derivata sinistra di $f$ in $a$ | @sec:der-definition |
| $f''$, $f^{(n)}$ | la derivata seconda e la derivata di ordine $n$ | @sec:der-higher |
| $C^k$, $C^\infty$ | le funzioni con $k$ derivate continue, e le funzioni lisce | @sec:der-higher |
