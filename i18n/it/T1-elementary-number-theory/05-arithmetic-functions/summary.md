---
title: Riepilogo
source: content/T1-elementary-number-theory/05-arithmetic-functions/summary.md
source_hash: "ee3cb6ce"
translator: agent
reviewed_by: ""
---

- Una funzione moltiplicativa è determinata dai suoi valori nelle potenze di primo. Se $f$ è moltiplicativa, anche $\sum_{d \mid n} f(d)$ lo è (@thm:arf-multiplicative-sum), il che dà le formule per $\tau$ e $\sigma$ (@prop:arf-tau-sigma-formulas).
- I numeri perfetti pari sono esattamente quelli della forma $2^{p-1}(2^p - 1)$ con $2^p - 1$ primo di Mersenne (@thm:arf-euclid-euler), e $2^p - 1$ può essere primo solo se $p$ è primo (@prop:arf-mersenne-prime-exponent). Non si conosce alcun numero perfetto dispari.
- Rispetto alla convoluzione di Dirichlet $f * g$, una funzione ha un inverso esattamente quando $f(1) \neq 0$ (@thm:arf-convolution-group), e le funzioni moltiplicative formano un sottogruppo (@prop:arf-convolution-multiplicative).
- L'inverso di $\mathbf{1}$ è $\mu$. Quindi $g = f * \mathbf{1}$ esattamente quando $f = g * \mu$ (@thm:arf-mobius-inversion). Esempi sono $\varphi = \mu * \mathrm{id}$ (@prop:arf-phi-mobius) e il conteggio delle collane primitive e dei polinomi irriducibili (@prop:arf-irreducible-count).
- $\sum_{n \leq x} \tau(n)$ vale $x \log x$ con un errore al più $x$ (@thm:arf-divisor-sum), e il metodo dell'iperbole migliora l'errore portandolo a $O(\sqrt{x})$ (@prop:arf-hyperbola). $\sum_{n \leq x} \varphi(n)$ vale $3x^2/\pi^2$ con un errore al più $x(2 + \log x)$ (@prop:arf-phi-sum), quindi due interi sono coprimi con probabilità vicina a $6/\pi^2$.

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $\tau(n)$ | il numero dei divisori positivi di $n$ | @sec:arf-functions |
| $\sigma(n)$ | la somma dei divisori positivi di $n$ | @sec:arf-functions |
| $\sigma_k(n)$ | la somma delle potenze $k$-esime dei divisori positivi di $n$ | @sec:arf-functions |
| $\omega(n)$ | il numero dei fattori primi distinti di $n$ | @sec:arf-functions |
| $\Omega(n)$ | il numero dei fattori primi di $n$, contati con la loro multiplicità | @sec:arf-functions |
| $\mu(n)$ | la funzione di Möbius, 0 quando un quadrato maggiore di 1 divide $n$ e $(-1)^k$ quando $n$ è prodotto di $k$ primi distinti | @sec:arf-functions |
| $\lambda(n)$ | la funzione di Liouville $(-1)^{\Omega(n)}$ | @sec:arf-functions |
| $\Lambda(n)$ | la funzione di von Mangoldt, $\log p$ quando $n$ è una potenza di un primo $p$ e 0 altrimenti | @sec:arf-functions |
| $f * g$ | la convoluzione di Dirichlet di due funzioni aritmetiche, la somma di $f(d) g(n/d)$ sui divisori $d$ di $n$ | @sec:arf-convolution |
