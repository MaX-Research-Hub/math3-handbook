---
title: "Principi di indeterminazione"
source: content/N8-fourier-analysis/11-uncertainty/index.md
source_hash: "259b88ca"
translator: agent
reviewed_by: ""
---

La gaussiana $e^{-\pi a x^2}$ ha come trasformata $a^{-1/2} e^{-\pi \xi^2 / a}$. Per $a = 4$ la funzione è stretta e la sua trasformata è larga. Per $a = \frac14$ la funzione è larga e la sua trasformata è stretta (@fig:uncp-opening). L'ampiezza della funzione a metà altezza è $2 \sqrt{\ln 2 / (\pi a)}$, e quella della trasformata è $2 \sqrt{a \ln 2 / \pi}$. Il prodotto è $\frac{4 \ln 2}{\pi} = 0.8825$ per ogni $a$.

::: figure fig:uncp-opening {fig=n8-uncp-opening width=0.95}
A sinistra: le gaussiane $e^{-\pi a x^2}$ per $a = \frac14, 1, 4$. A destra: le loro trasformate, con le altezze $2, 1, \frac12$. I punti segnano la metà di ciascuna altezza.
:::

In questo capitolo mostriamo che nessuna funzione sfugge a questo scambio. I risultati sono i principi di indeterminazione, e ciascuno ha il proprio modo di misurare l'ampiezza. La disuguaglianza di Heisenberg usa le varianze. Il teorema di Hardy usa maggiorazioni gaussiane, e il teorema di Paley-Wiener usa il supporto. Su un gruppo ciclico finito contiamo i punti in cui una funzione non è $0$. L'ultima sezione descrive una funzione nel tempo e nella frequenza insieme, con una finestra mobile.

## Obiettivi

Dopo questo capitolo potrai:

- calcolare le dispersioni di una funzione e della sua trasformata, e confrontarne il prodotto con $\frac{1}{4\pi}$;
- dimostrare la disuguaglianza di Heisenberg su $L^2(\mathbb{R})$, e trovare tutte le funzioni per cui vale l'uguaglianza;
- interpretare la disuguaglianza come autovalore minimo dell'oscillatore armonico;
- dimostrare il teorema di Hardy con un principio di massimo per i settori;
- riconoscere una funzione a banda limitata dalla crescita della sua estensione a $\mathbb{C}$;
- stimare i supporti di una funzione su $\mathbb{Z}/N\mathbb{Z}$ e della sua trasformata;
- calcolare una trasformata di Fourier a finestra e leggere uno spettrogramma.

## Prerequisiti

Dal Capitolo 5 ti servono la trasformata della gaussiana (@thm:ftr-gaussian), le regole per traslazione e dilatazione (@prop:ftr-rules) e la formula di inversione (@thm:ftr-inversion). Dal Capitolo 6 ti servono il teorema di Plancherel (@thm:plch-plancherel) e le funzioni di Hermite (@def:plch-hermite). La Sezione 11.5 continua lo studio delle funzioni a banda limitata della Sezione 7.6 (@def:psum-band-limited). Da N5 ti servono le funzioni intere (@def:hol-entire), il teorema d'identità (@thm:cif-identity), il teorema di Liouville (@thm:cif-liouville) e il principio del modulo massimo (@cor:cif-maximum-boundary). Da N6 ti servono la convergenza dominata (@thm:mct-dominated), il teorema di Fubini (@thm:fub-fubini) e le funzioni assolutamente continue (@def:ldiff-absolutely-continuous). La Sezione 11.6 usa la trasformata su $\mathbb{Z}/N\mathbb{Z}$ (@def:fagr-fourier) e la richiama.

Come al solito, $\hat f(\xi) = \int f(x) e^{-2\pi i x \xi} \, dx$ e $\langle f, g \rangle = \int \overline{f} g$. Per $f \in L^2(\mathbb{R})$ indichiamo con $\hat f$ anche la sua trasformata di Fourier-Plancherel $\mathcal{F} f$ (@def:plch-transform-l2). La norma di $L^2(\mathbb{R})$ è $\lVert \cdot \rVert$, senza pedice. Per una funzione $g$ che non appartiene a $L^2(\mathbb{R})$ poni $\lVert g \rVert = \infty$. Scrivi $xf$ e $\xi \hat f$ per le funzioni $x \mapsto x f(x)$ e $\xi \mapsto \xi \hat f(\xi)$.
