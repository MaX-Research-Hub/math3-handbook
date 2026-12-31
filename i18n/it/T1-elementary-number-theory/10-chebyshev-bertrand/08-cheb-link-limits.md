---
title: "Collegamento: il linguaggio dei limiti"
source: content/T1-elementary-number-theory/10-chebyshev-bertrand/08-cheb-link-limits.md
source_hash: "5e00a351"
translator: agent
reviewed_by: ""
---

Questa sezione riformula i risultati del capitolo come limiti, per i lettori di N1. I capitoli successivi non ne dipendono.

## Enunciati asintotici {#sec:cheb-limits link=N1}

Due funzioni positive $f$ e $g$ sono asintotiche, e si scrive $f(x) \sim g(x)$, quando $f(x)/g(x)$ tende a 1 per $x \to \infty$, nel senso di un [[limit-of-sequence|limite]]. Il teorema dei numeri primi si scrive $\pi(x) \sim x/\log x$. Le stime di Chebyshev dicono meno: il rapporto $\pi(x)/(x/\log x)$ resta tra due costanti positive, ma potrebbe oscillare. Nella notazione di N1 e D1, $\pi(x) = O(x/\log x)$ e $x/\log x = O(\pi(x))$.

Un'approssimazione migliore di $x/\log x$ è l'integrale logaritmico dell'@rem:cheb-pnt, un [[riemann-integral|integrale di Riemann]] della densità di Gauss:
$$
\operatorname{li}(x) = \int_2^x \frac{dt}{\log t} .
$$
Integrando per parti ottieni $\operatorname{li}(x) = x/\log x + \int_2^x dt/\log^2 t - 2/\log 2$, e l'ultimo integrale è piccolo rispetto a $x/\log x$. Quindi $\operatorname{li}(x) \sim x/\log x$, e il teorema dei numeri primi si può scrivere $\pi(x) \sim \operatorname{li}(x)$. Per $x = 10^9$, $x/\log x$ vale circa $4.8 \cdot 10^7$, mentre $\pi(x) = 50847534$ e $\operatorname{li}(x)$ vale circa $5.0849 \cdot 10^7$, con uno scarto dello 0.004 per cento.

La dimostrazione della @prop:cheb-reciprocals confronta una somma con la [[harmonic-series|serie armonica]], le cui somme parziali crescono come $\log x$. La somma $\sum 1/p$ diverge come $\log \log x$, e il teorema di Mertens afferma che $\sum_{p \leq x} 1/p - \log \log x$ tende al limite $M$, quindi è una [[convergent-sequence|successione convergente]] al crescere di $x = 1, 2, 3, \dots$. Nello stesso linguaggio, la formula di Legendre dà $v_p(n!) / n \to 1/(p - 1)$, e la @prop:cheb-gaps dà $\limsup p_{k + 1}/p_k \leq 2$. Il teorema dei numeri primi migliora quest'ultima stima in $p_{k + 1}/p_k \to 1$.
