---
title: Primi passi nella teoria ergodica
source: content/N10-dynamical-systems/11-ergodic-basics/index.md
source_hash: "d82eac0a"
translator: agent
reviewed_by: ""
---

Segui a lungo un'orbita di un'applicazione e annota la media di una funzione lungo l'orbita. La @fig:erg-opening lo fa per $\varphi(x) = \cos 2\pi x$ lungo tre orbite. Per la rotazione aurea le medie si stabilizzano a $0$ entro cento passi. Per l'applicazione di raddoppio oscillano e tendono a $0$. Per l'applicazione logistica $L(x) = 4x(1 - x)$ si stabilizzano vicino a $0.304$, un numero che nessuna formula dell'applicazione mostra a prima vista.

::: figure fig:erg-opening {fig=n10-erg-opening panels=1 width=1.0}
Le medie $A_n = \frac1n \sum_{k < n} \cos(2\pi x_k)$ in funzione di $n$ su scala logaritmica, per tre orbite: della rotazione $x \mapsto x + \alpha \bmod 1$ con $\alpha = \frac{\sqrt5 - 1}{2}$ da $x_0 = 0$ (in colore), dell'applicazione di raddoppio da $x_0 = \sqrt2 - 1$ in aritmetica esatta (tratteggiata) e di $L$ da $x_0 = 0.3$ (linea continua). La retta tratteggiata è a $0.30424$. Per $n = 10^4$ le medie valgono rispettivamente $10^{-4}$, $0.0103$ e $0.3010$.
:::

La teoria ergodica si chiede quando una media temporale di questo tipo esiste, quanto vale e se dipende dal punto iniziale. Prende il nome dall'ipotesi di Boltzmann secondo cui la media temporale di un gas è uguale a una media su tutti i suoi stati. In questo capitolo lavoriamo con applicazioni continue di spazi metrici compatti e con integrali al posto delle misure. Un integrale invariante è un modo di fare la media che l'applicazione non altera. Ogni applicazione ne ha uno. Quando ce n'è esattamente uno, ogni media temporale converge al suo valore in modo uniforme. Le rotazioni irrazionali sono il primo esempio e danno l'equidistribuzione di Weyl di $n\alpha$ e le cifre iniziali di $2^n$. Le ultime sezioni passano dalle medie ai ritorni. La sezione di collegamento presenta i teoremi ergodici di Birkhoff e von Neumann.

## Obiettivi

Dopo questo capitolo potrai:

- calcolare le medie di Birkhoff con somma compensata e riconoscere quando dipendono dal punto iniziale;
- definire gli integrali invarianti, trovarli per le orbite periodiche e per l'applicazione logistica, e dimostrare che ogni applicazione continua di uno spazio metrico compatto ne ha uno;
- dimostrare che un'applicazione unicamente ergodica ha medie uniformemente convergenti e che le rotazioni irrazionali sono unicamente ergodiche;
- enunciare e dimostrare il criterio di Weyl, calcolare la discrepanza di una successione finita con l'ordinamento e usare i due strumenti per $n\alpha$, $n^2\alpha$ e $\sqrt n$;
- ricavare la legge di Benford per le cifre iniziali di $2^n$ e spiegare perché un omeomorfismo della circonferenza con numero di rotazione irrazionale è unicamente ergodico;
- trovare insiemi minimali, dimostrare il teorema di ricorrenza di Birkhoff con il lemma di Zorn ed enunciare il lemma di Kac per le catene di Markov.

## Prerequisiti

Dal Capitolo 1 ti servono le orbite, gli insiemi $\omega$-limite e le loro proprietà (@def:orb-forward-orbit, @def:orb-omega-limit, @eq:orb-omega-intersection), l'applicazione di raddoppio, le rotazioni della circonferenza (@thm:orb-irrational-rotation) e la coniugazione dell'applicazione a tenda con $L$ (@prop:orb-tent-logistic). Dal Capitolo 6 ti servono il numero di rotazione e la semiconiugazione di Poincaré (@def:rotn-rotation-number, @thm:rotn-poincare), e dal Capitolo 8 lo shift (@def:symb-shift). N3, Capitolo 14, dà la densità dei polinomi trigonometrici e la separabilità di $C(X)$ (@cor:sw-trigonometric, @cor:sw-separable). A2, Capitolo 1, dà il lemma di Zorn (@thm:fld-zorn) e A1, Capitolo 9, dà le catene di Markov e i loro stati stazionari (@def:stochastic-matrix, @def:steady-state).
