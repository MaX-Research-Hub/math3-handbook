---
title: Riepilogo
source: content/N5-complex-analysis/04-integral-formula/summary.md
source_hash: "c456b08a"
translator: agent
reviewed_by: ""
---

- Se $\bar D(a, r)$ è contenuto nell'insieme aperto in cui $f$ è olomorfa, allora $f(z) = \frac{1}{2\pi i} \oint_{C(a, r)} \frac{f(\zeta)}{\zeta - z} \, d\zeta$ per $|z - a| < r$ (@thm:cif-integral-formula). Nel centro dice che $f(a)$ è la media di $f$ sulla circonferenza (@prop:cif-mean-value).
- Una funzione olomorfa è analitica: la sua serie di Taylor in $a$ converge a $f$ nel più grande disco centrato in $a$ contenuto nel dominio, con coefficienti dati da integrali (@thm:cif-analytic). Possiede derivate di ogni ordine, date dall'@eq:cif-derivatives (@cor:cif-smooth, @thm:cif-derivative-formula).
- Le stime di Cauchy dicono che $|f^{(n)}(a)|$ è al più $n! M_r/r^n$ (@thm:cif-estimates). Danno il teorema di Liouville, secondo cui le funzioni intere limitate sono costanti (@thm:cif-liouville), la sua forma polinomiale (@prop:cif-polynomial-growth) e il teorema fondamentale dell'algebra (@thm:cif-fta).
- Una funzione continua il cui integrale su ogni triangolo è $0$ è olomorfa (@thm:cif-morera). Un limite localmente uniforme di funzioni olomorfe è olomorfo, e anche le derivate convergono (@def:cif-locally-uniform, @thm:cif-weierstrass, @cor:cif-series). Gli integrali con parametro olomorfo sono olomorfi (@prop:cif-integral-holomorphic).
- Ogni zero di una funzione olomorfa che non è $0$ in un suo intorno ha un ordine finito, e $f(z) = (z - a)^m g(z)$ con $g(a) \ne 0$ (@def:cif-order-of-zero, @prop:cif-factor). Gli zeri sono isolati, e due funzioni olomorfe su una regione che coincidono su un insieme con un punto di accumulazione nella regione sono uguali (@prop:cif-zeros-isolated, @thm:cif-identity).
- Su una regione, $|f|$ non ha massimo locale a meno che $f$ non sia costante, quindi sulla chiusura compatta il massimo sta sul bordo (@thm:cif-maximum-modulus, @cor:cif-maximum-boundary). In assenza di zeri, lo stesso vale per il minimo (@cor:cif-minimum-modulus).
- Se il ciclo $\Gamma$ non avvolge alcun punto esterno a $U$, allora $n(\Gamma, z) f(z) = \frac{1}{2\pi i} \oint_\Gamma \frac{f(\zeta)}{\zeta - z} \, d\zeta$ e $\oint_\Gamma f = 0$. La dimostrazione di Dixon usa la continuità del rapporto incrementale e il teorema di Liouville (@lem:cif-difference-quotient, @thm:cif-general-formula).
- Il metodo dei trapezi con $N$ punti su una circonferenza dà i coefficienti di Taylor come somma discreta di Fourier (@alg:cif-coefficients). Il suo errore è la somma di aliasing dell'@eq:cif-aliasing, che decresce come $(r/\rho)^N$ (@prop:cif-trapezoid-error), più un errore di arrotondamento di circa $\varepsilon \max |f|/r^n$ (@eq:cif-rounding).
