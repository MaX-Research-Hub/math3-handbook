---
title: Riepilogo
source: content/N1-calculus/05-continuity/summary.md
source_hash: "8658657b"
translator: agent
reviewed_by: ""
---

- $\lim_{x \to a} f(x) = L$ significa: per ogni $\varepsilon > 0$ esiste un $\delta > 0$ tale che $|f(x) - L| < \varepsilon$ per ogni $x$ nel dominio con $0 < |x - a| < \delta$ (@def:function-limit). Il valore in $a$ non ha alcun ruolo.
- I limiti laterali usano solo $x > a$ oppure solo $x < a$ (@def:one-sided-limit). Un limite esiste esattamente quando entrambi i limiti laterali esistono e sono uguali (@prop:cont-two-sides). Nei limiti all'infinito si sostituisce $\delta$ con una soglia $M$ (@def:limit-at-infinity).
- Criterio sequenziale: $\lim_{x \to a} f(x) = L$ esattamente quando $f(x_n) \to L$ per ogni successione $x_n \to a$ con $x_n \ne a$ (@thm:sequential-criterion). Due successioni con limiti di $f(x_n)$ diversi dimostrano che il limite non esiste.
- I limiti di somme, prodotti e quozienti sono le somme, i prodotti e i quozienti dei limiti, quando questi esistono e il limite al denominatore non è 0 (@prop:cont-limit-algebra). Il teorema del confronto vale per le funzioni (@prop:cont-squeeze).
- $f$ è continua in $a$ quando $|f(x) - f(a)| < \varepsilon$ per $|x - a| < \delta$ (@def:continuous-at); in un punto che è punto di accumulazione del dominio, ciò significa $\lim_{x \to a} f(x) = f(a)$. Equivalentemente, $x_n \to a$ implica $f(x_n) \to f(a)$ (@cor:cont-sequential).
- Le somme, i prodotti, i quozienti (@thm:continuity-algebra) e le composizioni (@thm:composition-continuous) di funzioni continue sono continue. I polinomi e le funzioni razionali sono continui nei loro domini (@prop:polynomials-continuous), così come $|x|$ e $\sqrt x$.
- Una funzione continua con $f(a) > 0$ è positiva in un intorno di $a$ (@prop:cont-sign).
- Una discontinuità è di salto quando entrambi i limiti laterali esistono e sono diversi (@def:jump-discontinuity), eliminabile quando il limite esiste ma è diverso dal valore della funzione, ed essenziale negli altri casi.
- Una funzione monotona ha limiti laterali in ogni punto, quindi le sue discontinuità sono salti e sono al più numerabili (@prop:monotone-discontinuities-countable).
- La funzione di Dirichlet non è continua in nessun punto, la funzione di Thomae lo è esattamente negli irrazionali (@prop:cont-thomae), e $x \sin(1/x)$, con valore 0 in 0, è continua ovunque.

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $\lim_{x \to a} f(x)$ | il limite della funzione $f$ in $a$ | @sec:cont-function-limits |
| $\lim_{x \to a^+} f(x)$ | il limite di $f$ in $a$ da destra; $a^-$ per il limite da sinistra | @sec:cont-function-limits |
| $\lim_{x \to \infty} f(x)$ | il limite di $f$ quando $x$ cresce oltre ogni numero | @sec:cont-function-limits |
