---
title: Riepilogo
source: content/N1-calculus/16-elementary-functions/summary.md
source_hash: "c3e34e59"
translator: agent
reviewed_by: ""
---

- La funzione esponenziale è $\exp x = \sum x^n/n!$ (@def:exp). La serie converge assolutamente per ogni $x$. Il prodotto di Cauchy dà $\exp(x + y) = \exp x \exp y$ (@thm:exp-add) e la derivazione termine a termine dà $\exp' = \exp$ (@thm:exp-derivative). $\exp$ è positiva e strettamente crescente, $\exp x \ge 1 + x$, $\exp 1 = e$ e $\exp r = e^r$ per $r$ razionale.
- Il logaritmo naturale è l'inversa di $\exp : \mathbb{R} \to (0, \infty)$ (@def:log). Trasforma i prodotti in somme (@prop:log-rules), $\ln' x = 1/x$ e $\ln x = \int_1^x dt/t$ (@prop:elem-log-integral).
- Per $a > 0$ la potenza reale è $a^x = \exp(x \ln a)$ (@def:real-power). Soddisfa le regole delle potenze (@prop:power-rules) e $(x^r)' = r x^{r-1}$ per $r$ reale e $x > 0$.
- $\exp$ cresce più rapidamente di ogni potenza e $\ln$ più lentamente di ogni potenza positiva (@prop:exp-dominates-polynomials, @prop:elem-log-slow); $(1 + x/n)^n \to e^x$ (@prop:elem-exp-limit).
- Un computer trova $e^x$ come $2^k e^r$ con $|r| \le (\ln 2)/2$ e una serie breve per $e^r$ (@alg:exp-series), e $\sin x$ nello stesso modo con $|r| \le \pi/4$ (@alg:sin-series).
- Seno e coseno sono le somme delle loro serie (@def:sin, @def:cos). $\sin' = \cos$, $\cos' = -\sin$ (@thm:sin-cos-derivatives), $\sin^2 + \cos^2 = 1$ (@prop:sin-sq-add-cos-sq) e valgono le formule di addizione (@prop:elem-addition).
- Il coseno ha uno zero positivo minimo, compreso tra $\sqrt2$ e $1.5925$ (@thm:pi-well-defined), e $\pi$ è il doppio di questo zero (@def:pi). $\sin$ e $\cos$ hanno periodo $2\pi$, i loro zeri sono quelli che si imparano a scuola (@prop:elem-periodic) e $t \mapsto (\cos t, \sin t)$ percorre una volta la circonferenza goniometrica su $[0, 2\pi)$ (@prop:elem-circle).
- $\tan = \sin/\cos$ ha $\tan' = 1 + \tan^2$ (@def:tan); la sua inversa su $(-\pi/2, \pi/2)$ è $\arctan$ (@def:arctan), con $\arctan' x = 1/(1 + x^2)$. L'integrazione di una somma geometrica finita dà $\pi/4 = 1 - 1/3 + 1/5 - \cdots$ (@prop:leibniz-pi), con errore al massimo $1/(2n + 1)$.
- $\sinh$ e $\cosh$ sono la parte dispari e la parte pari di $\exp$ (@def:sinh, @def:cosh). Soddisfano $\cosh^2 - \sinh^2 = 1$ e tracciano un'iperbole (@prop:elem-hyperbolic).
- $\sum_{k \le n} 1/k! < e < \sum_{k \le n} 1/k! + 1/(n!\,n)$ e $e$ è irrazionale (@prop:e-irrational). Da $\sin x < x < \tan x$ (@prop:elem-sin-x-tan) segue $n \sin(\pi/n) < \pi < n \tan(\pi/n)$ e $\pi$ è irrazionale (@thm:pi-irrational).

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $\exp x$ | la funzione esponenziale, la somma della serie di $x^n/n!$ | @sec:elem-exp |
| $\ln x$ | il logaritmo naturale, l'inversa di exp | @sec:elem-log |
| $a^x$ | la potenza reale $\exp(x \ln a)$, per $a > 0$ e $x$ reale | @sec:elem-powers |
| $\sin x$ | il seno, la somma della sua serie di potenze | @sec:elem-sin-cos |
| $\cos x$ | il coseno, la somma della sua serie di potenze | @sec:elem-sin-cos |
| $\pi$ | il numero $\pi$, doppio del minimo zero positivo di $\cos$, circa 3.14159 | @sec:elem-pi |
| $\tan x$ | la tangente, $\sin x/\cos x$ | @sec:elem-tan-arctan |
| $\arctan x$ | l'arcotangente, l'inversa di $\tan$ su $(-\pi/2, \pi/2)$ | @sec:elem-tan-arctan |
| $\sinh x$ | il seno iperbolico, $(e^x - e^{-x})/2$ | @sec:elem-hyperbolic |
| $\cosh x$ | il coseno iperbolico, $(e^x + e^{-x})/2$ | @sec:elem-hyperbolic |
