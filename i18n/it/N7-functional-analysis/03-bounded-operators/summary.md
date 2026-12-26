---
title: Riepilogo
source: content/N7-functional-analysis/03-bounded-operators/summary.md
source_hash: "425b65bd"
translator: agent
reviewed_by: ""
---

- I quattro operatori del libro sono l'operatore di Volterra $V$, l'operatore $K$ della corda, gli shift $S$ e $S^*$ e gli operatori di moltiplicazione $M_g$ (@sec:bop-examples). Un operatore integrale $T_k$ integra rispetto a un nucleo $k$ (@def:bop-integral-operator). $K f$ risolve $-u'' = f$ con $u(0) = u(1) = 0$.
- $B(X, Y)$ è uno spazio di Banach esattamente quando lo è $Y$, se su $X$ c'è un funzionale limitato non nullo (@thm:bop-complete). $\lVert S \rVert = \lVert S^* \rVert = 1$ e $\lVert M_g \rVert = \lVert g \rVert_\infty$ (@prop:bop-mult-norm). La norma di un nucleo in $L^2$ maggiora la norma dell'operatore (@prop:bop-kernel-bound), e il criterio di Schur la maggiora con dei pesi (@prop:bop-schur). Il criterio dà $\lVert V \rVert \le 2/\pi$ e $\cos(\pi x/2)$ dà l'uguaglianza (@ex:bop-volterra-norm). Il criterio dà anche la disuguaglianza di Hilbert con la costante $\pi$ (@thm:bop-hilbert-inequality). Il metodo delle potenze calcola la norma di una matrice (@alg:bop-power).
- Un operatore vicino a un operatore invertibile è invertibile. $\lVert V^n \rVert \le 1/n!$ (@prop:bop-volterra-powers), quindi $I - \lambda V$ è invertibile per ogni $\lambda$ e il suo inverso è $I$ più un operatore integrale con nucleo $\lambda e^{\lambda (x - y)}$ (@thm:bop-volterra-inverse). L'@alg:bop-neumann somma la serie di Neumann su un calcolatore.
- Il duale $X^*$ è lo spazio di Banach dei funzionali lineari limitati, con la norma di un funzionale (@def:bop-dual, @prop:bop-dual-complete). $c_0^* \cong \ell^1$, $(\ell^1)^* \cong \ell^\infty$ (@thm:bop-dual-ell1) e $(\ell^p)^* \cong \ell^q$ per $1 < p < \infty$ (@thm:bop-dual-ellp). Un funzionale $\varphi_a$ su $c_0$ raggiunge la sua norma solo quando $a$ ha solo un numero finito di termini non nulli (@exr:bop-dual-c0-attain).
- Il duale di $C(K)$ è lo spazio delle misure di Radon con segno, con la norma di variazione totale (@sec:bop-measures). Su $C[a, b]$ un funzionale è un integrale di Stieltjes e la sua norma è la variazione dell'integratore (@ex:bop-variation). Il duale di $C[0, 1]$ non è separabile.
- Il nucleo di un operatore limitato è chiuso, mentre la sua immagine può non esserlo. L'immagine di $V$ è densa e non chiusa (@prop:bop-volterra-range), quindi $V f = u$ è un problema mal posto. Un operatore limitato inferiormente su uno spazio di Banach ha immagine chiusa (@thm:bop-closed-range).
- Un isomorfismo isometrico è una biiezione lineare che conserva le norme (@def:bop-isometric-iso) e $\ell^2 \cong L^2[0, 1]$ (@ex:bop-ell2-l2). In dimensione finita un'applicazione lineare che conserva le norme è suriettiva, e lo shift a destra mostra che questo non vale in $\ell^2$ (@prop:bop-shift-isometry). Un operatore unitario su uno spazio di Hilbert è un isomorfismo isometrico su se stesso (@ex:bop-unitary).

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $B(X, Y)$ | lo spazio delle applicazioni lineari limitate da $X$ a $Y$, con la norma operatore; $B(X) = B(X, X)$ | @sec:bop-examples |
| $T_k$ | l'operatore integrale con nucleo $k$ | @sec:bop-examples |
| $V$ | l'operatore di Volterra, $V f(x)$ è l'integrale di $f$ da 0 a $x$ | @sec:bop-examples |
| $K$ | l'operatore della corda su $L^2[0, 1]$, con nucleo $\min(x, y) - xy$ | @sec:bop-examples |
| $S$ | lo shift a destra su uno spazio di successioni | @sec:bop-examples |
| $S^*$ | lo shift a sinistra su uno spazio di successioni, l'aggiunto dello shift a destra $S$ | @sec:bop-examples |
| $M_g$ | l'operatore di moltiplicazione $f \mapsto gf$ su $L^2[0, 1]$; $M$ è $M_g$ con $g(x) = x$ | @sec:bop-examples |
| $X^*$ | il duale di uno spazio normato $X$, lo spazio dei suoi funzionali lineari limitati | @sec:bop-dual |
| $\varphi_b$ | il funzionale $x \mapsto \sum_k b_k x_k$ su uno spazio di successioni | @sec:bop-dual |
| $X \cong Y$ | $X$ e $Y$ sono isomorfi isometricamente | @sec:bop-isometry |
