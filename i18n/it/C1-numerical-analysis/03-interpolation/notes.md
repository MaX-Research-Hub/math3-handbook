---
title: Note
source: content/C1-numerical-analysis/03-interpolation/notes.md
source_hash: "9e993724"
translator: agent
reviewed_by: ""
---

## Cenni storici

I. Newton usò le differenze divise per l'interpolazione di tabelle, e la forma dell'@eq:itp-newton porta il suo nome. E. Waring pubblicò la forma di Lagrange nel 1779 [@waring1779]; J.-L. Lagrange la diede di nuovo nelle sue lezioni del 1795, e porta il suo nome. C. Hermite studiò l'interpolazione di valori e derivate nel 1878. C. Runge trovò nel 1901 che l'interpolazione di $1/(1 + 25 x^2)$ in punti equispaziati diverge, e determinò la regione di convergenza con il ragionamento sul potenziale della @sec:itp-error [@runge1901]. G. Faber dimostrò nel 1914 che nessuna famiglia fissa di nodi garantisce la convergenza per ogni funzione continua, e S. Bernstein aveva mostrato nel 1912 che gli interpolanti di $\lvert x \rvert$ in punti equispaziati divergono.

I. Schoenberg introdusse le spline nel 1946, in un articolo su come lisciare i dati di una tabella [@schoenberg1946]. J. Holladay dimostrò la proprietà di curvatura minima nel 1957 [@holladay1957], e il libro di C. de Boor [@deboor2001] fece delle B-spline lo strumento standard. La formula baricentrica è antica, ma J.-P. Berrut e L. N. Trefethen mostrarono nel 2004 che dovrebbe essere il metodo standard di valutazione [@berrut2004], e N. Higham ne dimostrò la stabilità nello stesso anno [@higham2004].

## Dove porta

Il Capitolo 4 dimostra che i polinomi di Chebyshev hanno la norma minima tra i polinomi monici, il che spiega il limite $2^{1 - n}$ della @prop:itp-weights-chebyshev, e dimostra il tasso $\rho^{-n}$ della @fig:itp-convergence. Il Capitolo 5 interpola funzioni periodiche con polinomi trigonometrici e calcola gli interpolanti di Chebyshev con la FFT. Il Capitolo 6 integra l'interpolante: le formule di Newton-Cotes usano nodi equispaziati, e le formule di Gauss usano la formula dell'errore di Hermite @eq:itp-hermite-error. Il Capitolo 7 risolve il sistema tridiagonale della spline. Il Capitolo 11 costruisce i metodi di Adams per le equazioni differenziali a partire dall'interpolazione di valori passati.

## Altri libri

Trefethen [@trefethen2019] tratta l'interpolazione di Chebyshev, la formula baricentrica, le costanti di Lebesgue e il punto di vista del potenziale in brevi capitoli con programmi; la @sec:itp-error e la @sec:itp-runge seguono la sua esposizione. Süli e Mayers [@suli2003] danno la teoria classica dell'interpolazione e delle spline con dimostrazioni complete. De Boor [@deboor2001] è il libro standard sulle spline.
