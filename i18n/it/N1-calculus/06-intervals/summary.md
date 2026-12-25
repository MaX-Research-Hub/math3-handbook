---
title: Riepilogo
source: content/N1-calculus/06-intervals/summary.md
source_hash: "a16ccb6f"
translator: agent
reviewed_by: ""
---

- Teorema dei valori intermedi: una funzione continua su $[a, b]$ assume ogni valore compreso tra $f(a)$ e $f(b)$ (@thm:intermediate-value). L'immagine di un intervallo è un intervallo (@cor:int-image-interval).
- Il metodo di bisezione conserva un cambio di segno e dimezza l'intervallo a ogni passo (@alg:bisection). Dopo $n$ passi l'intervallo ha lunghezza $(b - a)/2^n$ e il suo punto medio dista da una radice al più metà di questa lunghezza.
- Ogni polinomio di grado dispari ha una radice reale (@prop:odd-degree-root).
- Ogni applicazione continua di $[a, b]$ in $[a, b]$ ha un punto fisso, cioè un punto tale che $f(p) = p$ (@prop:fixed-point-interval).
- Una funzione continua $f$ su $[0, 1]$ con $f(0) = f(1)$ ha una corda orizzontale di lunghezza $\tfrac12$ (@prop:int-half-chord), e di lunghezza $1/n$ per ogni $n$.
- Una funzione continua su $[a, b]$ è limitata (@lem:int-bounded) e ammette un massimo e un minimo (@thm:extreme-value). La sua immagine è $[m, M]$ (@cor:int-image-closed). Il teorema può non valere su intervalli aperti o non limitati e per funzioni non continue.
- $f$ è uniformemente continua su $D$ quando un unico $\delta$ funziona per tutti i punti di $D$ contemporaneamente (@def:uniformly-continuous). Due successioni tali che $x_n - y_n \to 0$ e $|f(x_n) - f(y_n)| \ge \varepsilon$ mostrano che la condizione non è soddisfatta (@prop:int-not-uniform).
- Teorema di Heine-Cantor: una funzione continua su $[a, b]$ è uniformemente continua (@thm:heine-cantor).
- Una funzione continua e iniettiva su un intervallo è strettamente monotona (@prop:int-injective-monotone), e l'inversa di una funzione continua strettamente monotona su un intervallo è continua (@thm:continuous-inverse). Quindi $\sqrt[n]{x}$ è continua.

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $f^{-1}$ | l'inversa di una funzione iniettiva $f$ | @sec:int-inverse |
| $\sqrt[n]{x}$ | la radice $n$-esima di $x \ge 0$, inversa di $x^n$ | @sec:int-inverse |
