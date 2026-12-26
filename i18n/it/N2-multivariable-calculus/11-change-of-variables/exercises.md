---
title: Esercizi
source: content/N2-multivariable-calculus/11-change-of-variables/exercises.md
source_hash: "d3ab1946"
translator: agent
reviewed_by: ""
---

::: exercise exr:cov-polar-practice {level=1}
Calcola in coordinate polari.

1. $\iint_E \frac{dA}{x^2 + y^2}$, dove $E$ è la corona circolare $1 \le x^2 + y^2 \le 4$.
2. $\iint_D \sqrt{x^2 + y^2} \, dA$ sul disco unitario $D$.
3. $\int_0^1 \int_0^{\sqrt{1 - x^2}} (x^2 + y^2)^{3/2} \, dy \, dx$. Disegna prima la regione.
:::

::: exercise exr:cov-space-practice {level=1}
Calcola in coordinate cilindriche o sferiche.

1. Il volume del solido compreso tra il paraboloide $z = x^2 + y^2$ e il piano $z = 4$.
2. $\iiint_B (x^2 + y^2 + z^2) \, dV$ sulla palla $B$ di raggio 2 centrata nell'origine.
3. $\iiint_H z \, dV$ sulla metà superiore $H$ della palla unitaria, e da questo il centro di massa di $H$.
:::

::: exercise exr:cov-linear-practice {level=1}
Sia $T$ il parallelogramma di vertici $(0, 0)$, $(2, 1)$, $(3, 3)$ e $(1, 2)$. Scrivi $T$ come immagine del quadrato unitario tramite una matrice, e calcola $\iint_T (x + y) \, dA$.
:::

::: exercise exr:cov-jacobian-practice {level=1}
Calcola il determinante jacobiano di ciascuna applicazione.

1. $(u, v) \mapsto (u + v, u - v)$ su $\mathbb{R}^2$.
2. $(r, \theta) \mapsto (a r \cos\theta, b r \sin\theta)$, dove $a, b > 0$.
3. $(u, v) \mapsto (e^u \cos v, e^u \sin v)$ su $\mathbb{R}^2$. Il suo determinante jacobiano non è mai nullo. L'applicazione è iniettiva su $\mathbb{R}^2$? È iniettiva sulla striscia $\mathbb{R} \times (-\pi, \pi)$?
:::

::: exercise exr:cov-triangle {level=2}
Sia $T$ il triangolo $x \ge 0$, $y \ge 0$, $x + y \le 1$. Calcola $\iint_T e^{(x - y)/(x + y)} \, dA$ con le nuove variabili $u = x - y$, $v = x + y$. L'integrando non è definita nell'origine, ma è limitata. Integra prima sulla parte di $T$ con $x + y \ge \delta$, e poi fai tendere $\delta \to 0$.
:::

::: exercise exr:cov-rotated-square {level=2}
Sia $R$ il quadrato di vertici $(\pi, 0)$, $(2\pi, \pi)$, $(\pi, 2\pi)$ e $(0, \pi)$. Calcola $\iint_R (x - y)^2 \sin^2(x + y) \, dA$ con le nuove variabili $u = x - y$ e $v = x + y$.
:::

::: exercise exr:cov-ellipsoid {level=2}
Siano $a, b, c > 0$.

1. Usa l'applicazione $(r, \theta) \mapsto (ar\cos\theta, \, br\sin\theta)$ per calcolare l'area dell'ellisse $x^2/a^2 + y^2/b^2 \le 1$, e confronta con l'@ex:cov-ellipse.
2. Trova un'applicazione dalla palla unitaria all'ellissoide $x^2/a^2 + y^2/b^2 + z^2/c^2 \le 1$ e calcola il suo volume.
3. Sia $A$ una matrice simmetrica definita positiva $2 \times 2$. Dimostra che l'ellisse $\mathbf{x} \cdot A\mathbf{x} \le 1$ ha area $\pi / \sqrt{\det A}$.
:::

::: exercise exr:cov-ball-mass {level=2}
Un pianeta è una palla di raggio $R$ la cui densità decresce dal centro alla superficie come $\delta(\rho) = \delta_0 (1 - \rho/R)$.

1. Trova la sua massa $m$.
2. Trova il suo momento d'inerzia $I$ rispetto a un asse passante per il centro, e scrivilo nella forma $I = k m R^2$. Confronta $k$ con il valore $\frac25$ nel caso di densità costante, e spiega la differenza.
3. Trova il centro di massa della semipalla $x^2 + y^2 + z^2 \le R^2$, $z \ge 0$, con densità costante.
:::

::: exercise exr:cov-half-disc {level=2}
Sia $H$ il semidisco $x^2 + y^2 \le R^2$, $y \ge 0$.

1. Mostra in coordinate polari che il centro di massa di $H$ (con densità costante) è $(0, \frac{4R}{3\pi})$.
2. Fai ruotare $H$ attorno all'asse $x$. Descrive una palla di raggio $R$. Verifica che il volume della palla è $2\pi \bar y A$, dove $A$ è l'area di $H$ e $\bar y$ l'altezza del suo centro di massa.
3. Sia $D$ un insieme compatto di Jordan misurabile nel semipiano $y \ge 0$, e sia $S$ il solido che $D$ descrive ruotando attorno all'asse $x$. Usa coordinate cilindriche rispetto all'asse $x$ per dimostrare che $v(S) = 2\pi \bar y \, v(D)$. Questo è il teorema di Pappo.
:::

::: exercise exr:cov-ball-recursion {level=3}
Questo esercizio trova il volume $\omega_n$ della palla unitaria in $\mathbb{R}^n$ in altri due modi.

1. Taglia la palla con gli iperpiani $x_n = t$. Mostra che $\omega_n = \omega_{n-1} W_n$ con $W_n = \int_{-1}^1 (1 - t^2)^{(n-1)/2} \, dt$.
2. Con $t = \sin s$ e gli integrali $\int_0^{\pi/2} \cos^k s \, ds$ di N1, calcola $W_n$ e verifica il @thm:volume-ball per $n \le 5$.
3. Dimostra che $\omega_n = \pi^{n/2} / \Gamma\big( \frac{n}{2} + 1 \big)$, per induzione a partire dall'@eq:cov-ball-recursion, usando $\Gamma(x + 1) = x \, \Gamma(x)$ e $\Gamma(\frac12) = \sqrt\pi$.
4. Sia $g \colon [0, \infty) \to [0, \infty)$ continua e abbastanza rapidamente decrescente. Ammetti la formula $\int_{\mathbb{R}^n} g(\lVert \mathbf{x} \rVert) \, d\mathbf{x} = n\omega_n \int_0^\infty g(r) \, r^{n-1} \, dr$, che afferma che il guscio a raggio $r$ ha area $n \omega_n r^{n-1}$ (@rem:cov-sphere-area). Applicala a $g(r) = e^{-r^2}$ e all'@eq:cov-gauss-standard per trovare $\omega_n$ per la terza volta.
:::

::: exercise exr:cov-gaussian-matrix {level=3}
1. Calcola $\iint_{\mathbb{R}^2} e^{-(2x^2 + 2xy + 5y^2)} \, dA$.
2. Sia $A$ simmetrica definita positiva e $\mathbf{b}$ un vettore in $\mathbb{R}^n$. Completa il quadrato per mostrare che
$$ \int_{\mathbb{R}^n} e^{-\mathbf{x} \cdot A\mathbf{x} + \mathbf{b} \cdot \mathbf{x}} \, d\mathbf{x} = \frac{\pi^{n/2}}{\sqrt{\det A}} \, e^{\mathbf{b} \cdot A^{-1}\mathbf{b} / 4} . $$
3. Sia $\mathbf{X}$ una variabile con densità normale della @sec:cov-gaussian di media $\mathbf{0}$ e matrice di covarianza $\Sigma$. Mostra che la funzione $\mathbf{t} \mapsto \int e^{\mathbf{t} \cdot \mathbf{x}} \varphi(\mathbf{x}) \, d\mathbf{x}$, dove $\varphi$ è la densità, è uguale a $e^{\mathbf{t} \cdot \Sigma \mathbf{t} / 2}$.
:::

::: exercise exr:cov-improper {level=3}
1. Mostra che $\iint_{\mathbb{R}^2} \frac{dA}{(1 + x^2 + y^2)^p}$ è finito esattamente quando $p > 1$, e trova il suo valore in tal caso.
2. Per quali $p$ l'integrale $\iiint_{\mathbb{R}^3} \frac{dV}{(1 + x^2 + y^2 + z^2)^p}$ è finito?
3. Sia $E$ la regione non limitata $x \ge 1$, $0 \le y \le x$. Per quali $p$ l'integrale $\iint_E (x^2 + y^2)^{-p} \, dA$ è finito? Usa coordinate polari e confronta con l'integrale su un settore.
:::

::: exercise exr:cov-ball-monte-carlo {level=2 compute=true}
Stima il volume $\omega_n$ della palla unitaria in $\mathbb{R}^n$ con il metodo di Monte Carlo: estrai $N$ punti uniformi nel cubo $[-1, 1]^n$, e moltiplica la frazione di punti con $\lVert \mathbf{x} \rVert \le 1$ per $2^n$. Usa la funzione `MonteCarlo` di `examples/N2/cubature` con la funzione che vale 1 sulla palla e 0 altrove.

1. Per $n = 2, 4, 6, 8, 10, 12$ e $N = 10^6$, metti in tabella la stima, il suo errore standard, il valore esatto dal @thm:volume-ball, e l'errore relativo.
2. Spiega perché l'errore standard relativo cresce con $n$, con la frazione $p = \omega_n / 2^n$ del cubo che la palla riempie. Quanti punti servirebbero in dimensione 20 per un errore relativo del 10 per cento?
:::

::: exercise exr:cov-disc-lean {level=2 lean=true}
In Mathlib, `polarCoord` è l'applicazione polare come omeomorfismo parziale di `ℝ × ℝ`, e `integral_comp_polarCoord_symm` è il @thm:polar-integral per l'integrale di Lebesgue sull'intero piano, `∫ p in polarCoord.target, p.1 • f (polarCoord.symm p) = ∫ p, f p`. L'insieme di arrivo è `Set.Ioi 0 ×ˢ Set.Ioo (-π) π`. Dimostra in Lean che l'integrale su `ℝ × ℝ` della funzione che vale 1 sull'insieme `{p | p.1 ^ 2 + p.2 ^ 2 < 1}` e 0 altrove è `π`. Nota che la norma su `ℝ × ℝ` in Mathlib è la norma del massimo, quindi la palla di raggio 1 lì è un quadrato, e dobbiamo scrivere il disco tramite la sua equazione.
:::

::: lean exr:cov-disc-lean
:::

::: exercise exr:cov-full-proof {level=4 source=schwartz1954}
Questo esercizio completa la dimostrazione del @thm:change-of-variables. La formula con il determinante jacobiano risale a Jacobi nel 1841 [@jacobi1841]. La dimostrazione con cubi piccoli e l'applicazione inversa, che segue la @sec:cov-theorem, è vicina a quella che Schwartz pubblicò nel 1954 [@schwartz1954].

1. Sia $D$ un insieme compatto di Jordan misurabile e sia $h$ continua su $D$, estesa per 0 all'esterno di $D$. Per una griglia di cubi di lato $s$, sia $S_s$ la somma di $(\sup_C h) \, v(C)$ sui cubi $C$ della griglia che incontrano $D$. Dimostra che $S_s \to \int_D h$ quando $s \to 0$. Tratta separatamente i cubi contenuti nell'interno di $D$ e i cubi che incontrano $\partial D$.
2. Dimostra che $\partial \boldsymbol{\Phi}(D) = \boldsymbol{\Phi}(\partial D)$ per un diffeomorfismo $\boldsymbol{\Phi} \colon U \to V$ e un insieme compatto $D \subseteq U$.
3. Dimostra che un cubo $C$ e la sua immagine tramite una matrice $T$ soddisfano $v\big( \mathbf{p} + T(C) \big) = |\det T| \, v(C)$ per ogni vettore $\mathbf{p}$. Spiega perché una traslazione non cambia il volume.
4. Scrivi per esteso la dimostrazione del @thm:change-of-variables, utilizzando i risultati dei punti da 1 a 3, il @lem:cov-near-parallelogram e il @cor:cov-boundary.
5. Sia $\boldsymbol{\Phi}(u, v) = (u^3, v)$ su $D = [-1, 1]^2$. Questa applicazione è di classe $C^1$ e iniettiva, ma il suo determinante jacobiano è 0 sulla retta $u = 0$ interna a $D$, quindi il @thm:change-of-variables non si applica. Verifica che l'@eq:cov-formula vale ancora per $f = 1$ e spiega come il @cor:cov-boundary la fornisca per ogni funzione continua $f$ quando si divide $D$ in due parti.
:::

## Riflessioni

- In una variabile la regola di sostituzione ha il fattore $\varphi'(t)$ con il suo segno, ma il teorema di cambio di variabili ha $|\det J_{\boldsymbol{\Phi}}|$ senza segno. Spiega a un amico perché il segno scompare.
- L'applicazione $(u, v) \mapsto (e^u \cos v, e^u \sin v)$ ha un determinante jacobiano che non è mai nullo, ma non è iniettiva. Quale ipotesi del teorema non vale, e che cosa va storto nella formula se la si ignora?
- La palla unitaria in $\mathbb{R}^{20}$ riempie meno di una parte su dieci milioni del cubo che la circonda. Rifletti su che cosa significa per un computer che esplora uno spazio di 20 parametri con punti casuali.
- Insegna il fattore $r$ in $dA = r \, dr \, d\theta$ a qualcuno che conosce solo le coordinate cartesiane, con un disegno di un rettangolo polare.
- Un piccolo progetto: scrivi un programma che calcoli l'area di un'ellisse, il volume di una palla e l'integrale di $e^{-x^2 - y^2}$ su un disco con il metodo di Monte Carlo. Mostra i risultati accanto ai valori esatti di questo capitolo.
