---
title: "Collegamento: limiti delle medie"
source: content/T1-elementary-number-theory/05-arithmetic-functions/07-arf-link-limits.md
source_hash: "ccb49267"
translator: agent
reviewed_by: ""
---

Questa sezione riformula come limiti le stime della @sec:arf-averages, per i lettori di N1. I capitoli successivi non dipendono da essa.

## Ordini medi {#sec:arf-limits link=N1}

Le stime della @sec:arf-averages valgono per ogni $x \geq 1$ e danno subito i [[limit-of-sequence|limiti]]. Dividi il @thm:arf-divisor-sum per $x \log x$: il quoziente $D(x)/(x \log x)$ si trova entro $1/\log x$ da 1, quindi
$$
\lim_{x \to \infty} \frac{1}{x \log x} \sum_{n \leq x} \tau(n) = 1 .
$$
Si dice che $\tau(n)$ ha ordine medio $\log n$: la media di $\tau(n)$ per $n \leq x$ si comporta come $\log x$, benché $\tau(n) = 2$ per ogni primo. Allo stesso modo la @prop:arf-phi-sum dà
$$
\lim_{x \to \infty} \frac{1}{x^2} \sum_{n \leq x} \varphi(n) = \frac{3}{\pi^2}, \qquad \lim_{N \to \infty} \frac{C(N)}{N^2} = \frac{6}{\pi^2} ,
$$
quindi $\varphi(n)$ ha ordine medio $6n/\pi^2$, e la densità delle coppie coprine è $6/\pi^2$.

La dimostrazione del @lem:arf-harmonic è il criterio dell'integrale per la [[harmonic-series|serie armonica]]. N1 la raffina: la differenza $H(n) - \log n$ decresce verso la [[euler-constant|costante di Eulero]] $\gamma = 0.5772\ldots$, e l'errore è minore di $1/n$. Con questo, il metodo dell'iperbole della @prop:arf-hyperbola dà
$$
\lim_{x \to \infty} \Big( \frac{D(x)}{x} - \log x \Big) = 2\gamma - 1 ,
$$
il limite verso cui tende la @fig:arf-tau-average. Nella notazione di D1 e N1, questi risultati si scrivono $D(x) = x \log x + O(x)$, poi $D(x) = x \log x + (2\gamma - 1)x + O(\sqrt{x})$, e $\Phi(x) = 3x^2/\pi^2 + O(x \log x)$. Le stime di questo capitolo rendono esplicite le costanti nascoste in $O$.
