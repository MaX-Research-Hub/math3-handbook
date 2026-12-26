---
title: Riepilogo
source: content/N8-fourier-analysis/12-applications-to-differential-equations/summary.md
source_hash: "e7780ae6"
translator: agent
reviewed_by: ""
---

- La trasformata in $x$ cambia un'equazione a coefficienti costanti in un'equazione ordinaria in $t$ per ogni frequenza. Una funzione test che è una soluzione all'indietro dimostra l'unicità (@lem:fpde-product).
- $K_t * f$ risolve l'equazione del calore per ogni $f \in \mathcal{S}'(\mathbb{R}^n)$, e tende a $f$ nel senso adatto a $f$, ma non in norma $L^\infty$ (@thm:fpde-heat). È liscia per $t > 0$ (@cor:fpde-heat-smoothing) ed è unica tra le soluzioni a crescita polinomiale (@prop:fpde-heat-uniqueness).
- L'equazione delle onde ha come fattori $\cos(2\pi t|\xi|)$ e $\frac{\sin(2\pi t|\xi|)}{2\pi|\xi|}$ (@thm:fpde-wave). Per $n = 1$ ottieni la formula di d'Alembert (@prop:fpde-dalembert). L'energia è costante (@prop:fpde-wave-energy).
- $P_y * f$ è l'unica funzione armonica limitata sul semipiano con valori al bordo limitati e continui $f$ (@thm:fpde-half-plane). La sua coniugata ha valori al bordo $Hf$ (@prop:fpde-conjugate).
- Un moltiplicatore di Fourier a crescita temperata agisce su $\mathcal{S}'$, e uno limitato agisce su $L^2$ (@def:fpde-multiplier). Per $u - \Delta u = f$ la soluzione ha due derivate in più di $f$ (@thm:fpde-elliptic).
- L'equazione di Schrödinger libera conserva ogni norma $H^s$ (@thm:fpde-schrodinger), mentre vale $|u| \le (4\pi|t|)^{-n/2} \lVert f \rVert_1$ (@prop:fpde-dispersion).

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $K_t$ | il nucleo del calore su tutto lo spazio | @sec:fpde-heat |
| $C_t$ | il fattore della posizione nell'equazione delle onde | @sec:fpde-wave |
| $S_t$ | il fattore della velocità nell'equazione delle onde | @sec:fpde-wave |
| $E(t)$ | l'energia di un'onda al tempo $t$ | @sec:fpde-wave |
| $P_y$ | il nucleo di Poisson per il semipiano | @sec:fpde-half-plane |
| $\tilde P_y$ | il nucleo coniugato per il semipiano | @sec:fpde-half-plane |
| $T_m$ | l'operatore con moltiplicatore $m$ | @sec:fpde-multipliers |
| $h_t$ | il moltiplicatore dell'equazione di Schrödinger libera | @sec:fpde-schrodinger |
| $g_z$ | il nucleo del calore a tempo complesso $z$ | @sec:fpde-schrodinger |
