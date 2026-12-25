---
title: Riepilogo
source: content/N1-calculus/08-mean-value/summary.md
source_hash: "efa56993"
translator: agent
reviewed_by: ""
---

- $f$ ha un massimo locale in $c$ quando $f(x) \le f(c)$ per ogni $x$ vicino a $c$ (@def:local-maximum). Se $f$ è derivabile in un estremo locale interno $c$, allora $f'(c) = 0$ (@thm:fermat-extremum). Il valore massimo di una funzione continua su $[a, b]$ è in un estremo dell'intervallo oppure in un punto critico.
- Teorema di Rolle: se $f$ è continua su $[a, b]$, derivabile su $(a, b)$ e $f(a) = f(b)$, allora $f'(c) = 0$ per un certo $c \in (a, b)$ (@thm:rolle).
- Teorema di Lagrange: nelle stesse ipotesi senza $f(a) = f(b)$, si ha $f(b) - f(a) = f'(c)(b - a)$ per un certo $c \in (a, b)$ (@thm:mean-value). La forma di Cauchy è $\big(f(b) - f(a)\big) g'(c) = \big(g(b) - g(a)\big) f'(c)$ (@thm:cauchy-mean-value).
- Su un intervallo: $f' = 0$ dà una funzione costante (@prop:zero-derivative-constant); $f' \ge 0$ dà una funzione crescente e $f' > 0$ una strettamente crescente (@prop:derivative-sign-monotone); $|f'| \le M$ dà $|f(x) - f(y)| \le M|x - y|$ (@prop:mvt-lipschitz).
- Una derivata assume tutti i valori compresi tra due suoi valori (@prop:darboux), quindi non ha salti (@cor:mvt-no-jump).
- Regola di L'Hôpital: se $f(x) \to 0$ e $g(x) \to 0$ e $f'(x)/g'(x) \to L$, allora $f(x)/g(x) \to L$ (@thm:lhopital). Le ipotesi vanno verificate ogni volta prima di applicare la regola.
- $f$ è convessa quando il suo grafico sta sotto ogni corda (@def:convex-function). Una funzione $f$ derivabile è convessa se e solo se $f'$ cresce, e una funzione $f$ due volte derivabile è convessa se e solo se $f'' \ge 0$ (@prop:convex-second-derivative). La disuguaglianza di Jensen dice che il valore di $f$ in una media non supera la media dei valori (@prop:jensen-finite).
- Per tracciare un grafico, trova il dominio, gli zeri, i segni di $f'$ e $f''$, gli estremi, i punti di flesso (@def:mvt-inflection-point) e il comportamento agli estremi del dominio.

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $f'$ | la derivata di $f$; il suo segno indica dove $f$ cresce e dove decresce | @sec:mvt-consequences |
| $f''$ | la derivata seconda di $f$; il suo segno indica dove $f$ è convessa e concava | @sec:mvt-convex |
