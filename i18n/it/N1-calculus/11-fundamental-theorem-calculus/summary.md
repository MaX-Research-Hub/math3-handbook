---
title: Riepilogo
source: content/N1-calculus/11-fundamental-theorem-calculus/summary.md
source_hash: "06f726c9"
translator: agent
reviewed_by: ""
---

- La funzione integrale $F(x) = \int_a^x f$ di una funzione integrabile $f$ è continua, con $|F(y) - F(x)| \le B |y - x|$ quando $|f| \le B$ (@def:integral-function, @prop:integral-function-continuous).
- Prima forma: se $f$ è continua in $c$, allora $F'(c) = f(c)$ (@thm:ftc-first). La dimostrazione stima la striscia sottile di larghezza $h$ mediante rettangoli. In un salto di $f$ la funzione $F$ ha un punto angoloso, e cambiare $f$ in un solo punto non modifica $F$.
- Con la regola della catena, $\frac{d}{dx} \int_0^{u(x)} f = f(u(x)) \, u'(x)$ per $f$ continua.
- Una primitiva di $f$ su un intervallo è una funzione $G$ con $G' = f$ (@def:antiderivative). Ogni funzione continua ne ha una, e due primitive su un intervallo differiscono per una costante (@prop:antiderivatives-differ-by-constant).
- Seconda forma: se $G$ è derivabile su $[a, b]$ e $G'$ è integrabile, allora $\int_a^b G' = [G]_a^b = G(b) - G(a)$ (@thm:ftc-second). La dimostrazione usa il teorema di Lagrange su ogni pezzo di una partizione. Verifica che $G$ sia derivabile sull'intero intervallo chiuso.
- Integrazione per parti: $\int_a^b f g' = [fg]_a^b - \int_a^b f' g$ (@thm:integration-by-parts). Nel disegno, due aree riempiono un rettangolo.
- Sostituzione: $\int_a^b f(g(x)) \, g'(x) \, dx = \int_{g(a)}^{g(b)} f(u) \, du$ per $g$ con derivata continua e $f$ continua (@thm:substitution). La funzione $g$ può non essere iniettiva.
- La funzione $\ell(x) = \int_1^x dt/t$ soddisfa $\ell(ab) = \ell(a) + \ell(b)$, è crescente e assume tutti i valori reali (@prop:ftc-log-properties). Le somme inferiori e superiori danno $0.69289 < \ell(2) < 0.69340$. Il Capitolo 16 mostra che $\ell = \ln$.

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $[G]_{a}^{b}$ | la variazione $G(b) - G(a)$ di una funzione $G$, di solito una primitiva, da $a$ a $b$ | @sec:ftc-second |
