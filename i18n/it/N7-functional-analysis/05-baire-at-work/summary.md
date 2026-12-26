---
title: Riepilogo
source: content/N7-functional-analysis/05-baire-at-work/summary.md
source_hash: "494bad25"
translator: agent
reviewed_by: ""
---

- Su uno spazio non completo, una famiglia di funzionali limitati può avere valori limitati in ogni punto ma norme non limitate, come mostrano i rapporti incrementali sui polinomi (@prop:omap-polynomials). Su uno spazio di Banach il principio di limitatezza uniforme lo esclude (@sec:omap-examples).
- Gli operatori convergono fortemente se convergono in ogni punto (@def:omap-strong-convergence). Tra spazi di Banach, questo vale esattamente quando le norme hanno un maggiorante comune e gli operatori convergono su un insieme denso (@thm:omap-banach-steinhaus). Le somme parziali di Fourier hanno norme $L_n \to \infty$ (@alg:omap-lebesgue). Le formule di quadratura convergono per ogni funzione continua esattamente quando le somme $\sum_j |w_{n, j}|$ hanno un maggiorante comune e le formule convergono sui polinomi (@prop:omap-quadrature), e le formule chiuse di Newton-Cotes non soddisfano questa condizione (@alg:omap-weights). Un insieme debolmente limitato è contenuto in una palla (@prop:omap-weakly-bounded), e un'applicazione bilineare separatamente continua su uno spazio di Banach è continua (@prop:omap-bilinear).
- Un operatore limitato da uno spazio di Banach su un altro spazio di Banach manda insiemi aperti in insiemi aperti (@thm:omap-open-mapping). La dimostrazione usa il teorema di Baire per una palla nella chiusura di $T(B_X)$, e le approssimazioni successive per eliminare la chiusura.
- Una biiezione limitata tra spazi di Banach ha un inverso limitato, e un operatore iniettivo $T$ con immagine chiusa soddisfa $\lVert T x \rVert \ge c \lVert x \rVert$ per un $c > 0$ (@thm:omap-bounded-inverse). Se una di due norme complete è maggiorata da un multiplo costante dell'altra, le norme sono equivalenti (@prop:omap-equivalent-norms). L'applicazione di Fourier di $L^1[-\pi, \pi]$ in $c_0$ è iniettiva ma non suriettiva (@prop:omap-fourier-not-onto). Ogni spazio di Banach separabile è un quoziente di $\ell^1$ (@prop:omap-quotient-ell1).
- Un operatore chiuso è un operatore, definito su un dominio, il cui grafico è un insieme chiuso (@def:omap-closed-operator). Un operatore chiuso su tutto uno spazio di Banach è un operatore limitato (@thm:omap-closed-graph). La derivata su $C^1[0, 1]$ è un operatore chiuso ma non limitato (@prop:omap-derivative-closed). Un operatore simmetrico su tutto uno spazio di Hilbert è un operatore limitato (@thm:omap-hellinger-toeplitz).
- Una proiezione con immagine chiusa e nucleo chiuso è un operatore limitato, quindi un sottospazio chiuso ha un complementare chiuso esattamente quando è l'immagine di una proiezione limitata (@thm:omap-complemented). Ogni sottospazio chiuso di uno spazio di Hilbert ha un complementare chiuso, e $c_0$ non ne ha nessuno in $\ell^\infty$ (@sec:omap-complemented).
- Nel teorema della funzione inversa basta che la derivata sia biettiva (@cor:omap-inverse-function). Per $u + V(u^2) = g$ su $C[0, 1]$ ogni derivata è una biiezione, e il metodo di Newton converge quadraticamente (@alg:omap-newton).

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $B_X$ | la palla unitaria aperta di $X$ | @sec:omap-open-mapping |
| $L_n$ | la costante di Lebesgue, la norma della $n$-esima somma parziale di Fourier | @sec:omap-banach-steinhaus |
| $C_{2\pi}$ | le funzioni continue su $[-\pi, \pi]$ con $f(-\pi) = f(\pi)$ | @sec:omap-banach-steinhaus |
| $\operatorname{dom} T$ | il dominio di un operatore $T$ | @sec:omap-closed-graph |
| $\Gamma_T$ | il grafico di $T$ in $X \times Y$ | @sec:omap-closed-graph |
