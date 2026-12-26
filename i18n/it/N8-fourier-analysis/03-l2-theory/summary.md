---
title: Riepilogo
source: content/N8-fourier-analysis/03-l2-theory/summary.md
source_hash: "1919a4de"
translator: agent
reviewed_by: ""
---

- L'identità di Parseval $\lVert f \rVert_2^2 = \sum_n |\hat f(n)|^2$ suddivide l'energia di $f$ tra le sue armoniche (@eq:ltwo-parseval). L'onda triangolare e la sua pendenza danno $\zeta(2) = \frac{\pi^2}{6}$ (@eq:ltwo-slope), e $\theta^2$ dà $\zeta(4) = \frac{\pi^4}{90}$ (@cor:ltwo-zeta-four).
- Le medie di Fejér di $f \in L^2(\mathbb{T})$ convergono a $f$ in $L^2$, quindi il sistema trigonometrico è completo senza il teorema di Stone-Weierstrass, e $S_N f \to f$ in $L^2$ (@thm:ltwo-parseval-fejer, @prop:ltwo-polarized).
- Ogni successione a quadrato sommabile è la successione dei coefficienti di un'unica $f \in L^2(\mathbb{T})$, e $f \mapsto \hat f$ è un'applicazione unitaria su $\ell^2(\mathbb{Z})$ (@thm:ltwo-riesz-fischer).
- Lo spazio di Sobolev $H^s(\mathbb{T})$ è definito con i pesi $(1 + n^2)^s$ (@def:ltwo-sobolev). Per $s$ intero contiene le funzioni con $s$ derivate in $L^2$ (@prop:ltwo-sobolev-derivatives), e per $s > \frac12$ le sue funzioni hanno serie assolutamente convergenti (@thm:ltwo-sobolev-embedding). L'onda quadra appartiene a $H^s$ esattamente per $s < \frac12$, e l'onda triangolare per $s < \frac32$.
- Una funzione di Hölder di ordine $\alpha > \frac12$ ha una serie di Fourier assolutamente convergente (@thm:ltwo-bernstein). Per il lemma di Wiener, se $\sum |\hat f(n)| < \infty$ e $f$ non ha zeri, allora $1/f$ ha la stessa proprietà.
- Una misura complessa sulla circonferenza ha coefficienti di Fourier-Stieltjes limitati (@def:ltwo-fourier-stieltjes), che la determinano (@prop:ltwo-measure-unique). Una successione è definita positiva (@def:ltwo-positive-definite) esattamente quando è la successione dei coefficienti di una misura positiva finita (@thm:ltwo-herglotz).
- La serie di Fourier dei polinomi di Bernoulli dà tutti i valori $\zeta(2k)$ con i numeri di Bernoulli (@prop:ltwo-bernoulli), con $\zeta(2) = 1.6449341$ e $\zeta(4) = 1.0823232$ (@alg:ltwo-zeta).

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $\mathcal{T}_N$ | i polinomi trigonometrici di grado al più $N$ | @sec:ltwo-completeness |
| $\ell^p$ | le successioni complesse indicizzate dagli interi con somma di $\lvert c_n \rvert^p$ finita, usate qui per $p = 2$ come $\ell^2(\mathbb{Z})$ | @sec:ltwo-riesz-fischer |
| $H^s(\mathbb{T})$ | lo spazio di Sobolev di ordine $s$ sulla circonferenza | @sec:ltwo-sobolev |
| $\lVert f \rVert_{H^s}$ | la norma di $H^s$, la radice quadrata della somma di $(1 + n^2)^s \lvert \hat f(n) \rvert^2$ | @sec:ltwo-sobolev |
| $\hat\mu(n)$ | l'$n$-esimo coefficiente di Fourier-Stieltjes di una misura $\mu$ | @sec:ltwo-measures |
