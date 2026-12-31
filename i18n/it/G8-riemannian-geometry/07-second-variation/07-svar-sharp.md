---
title: Il limite è ottimale?
source: content/G8-riemannian-geometry/07-second-variation/07-svar-sharp.md
source_hash: "b32d7b0e"
translator: agent
reviewed_by: ""
---

## Curvatura positiva senza un limite

::: example ex:svar-paraboloid (Il paraboloide)
Il paraboloide $z = \frac12 (x^2 + y^2)$ è un sottoinsieme chiuso di $\mathbb{R}^3$, quindi è completo (@prop:hori-submanifold). Alla distanza $r$ dall'asse la sua curvatura è $K = (1 + r^2)^{-2} > 0$ per la @prop:gcv-revolution, e non è compatto (@fig:svar-paraboloid). Quindi nel @thm:svar-bonnet-myers il limite $k$ non può essere sostituito da $\operatorname{Ric} > 0$. La lunghezza d'arco su un meridiano dal punto più basso è $s = \frac12 (r \sqrt{1 + r^2} + \operatorname{arsinh} r)$. Per $r$ grande è vicina a $\frac{r^2}{2}$, quindi $s^2 K \to \frac14$. Se $\operatorname{Ric} \ge (n - 1) c/s^2$ lontano da un punto alla distanza $s$, con qualche $c > \frac14$, e $n \ge 2$, allora $M$ è compatta (@exr:svar-ricci-decay).
:::

::: figure fig:svar-paraboloid {fig=g8-svar-paraboloid width=0.95}
(a) Il paraboloide con un meridiano. (b) La curvatura $K$ lungo il meridiano in funzione della lunghezza d'arco $s$ dal punto più basso, e la curva $\frac{1}{4s^2}$, alla quale si avvicina dall'alto.
:::

## Limite e diametro

::: example ex:svar-five (Cinque spazi)
Per una metrica di Einstein con $\operatorname{Ric} = \lambda g$ il limite è $\pi \sqrt{(n - 1)/\lambda}$. La @fig:svar-diameters lo mostra insieme al diametro effettivo.

- $S^n$ ha $\lambda = n - 1$. Limite e diametro sono $\pi$.
- $\mathbb{R}P^n$ ha lo stesso limite $\pi$. Il diametro è $\frac{\pi}{2}$.
- $S^2 \times S^2$ ha $\lambda = 1$ e $n = 4$ (@ex:rcur-einstein-product). Il limite è $\pi\sqrt3 = 5.4414$, il diametro $\pi\sqrt2 = 4.4429$: in un prodotto i quadrati delle distanze si sommano.
- $S^3 \times S^3$ ha $\lambda = 2$ e $n = 6$. Il limite è $\pi\sqrt{5/2} = 4.9673$, il diametro è di nuovo $4.4429$.
- $\mathbb{C}P^2$ con $1 \le K \le 4$ ha $\lambda = 6$ (@cor:rcur-cpn). Il limite è $\frac{\pi}{\sqrt2} = 2.2214$, il diametro $\frac{\pi}{2} = 1.5708$.
:::

::: figure fig:svar-diameters {fig=g8-svar-diameters width=0.9}
Il limite $\pi/\sqrt{k}$ del @thm:svar-bonnet-myers (cerchi vuoti) e il diametro (cerchi pieni) di cinque spazi.
:::

Per $S^m \times S^m$ con $m \ge 2$ il rapporto tra diametro e limite è $\sqrt{\frac{2m - 2}{2m - 1}}$. Tende a $1$ per $m \to \infty$, ma non è mai $1$. Cheng dimostrò che l'uguaglianza vale solo per la sfera: se $M$ è completa e connessa con $\operatorname{Ric} \ge (n-1)k > 0$ e $\operatorname{diam} M = \pi/\sqrt{k}$, allora $M$ è isometrica alla sfera di raggio $1/\sqrt{k}$ [@cheng1975]. Il volume pianificato G41 dà la dimostrazione. Per i quozienti della sfera vedi l'@exr:svar-quotients.

## Gruppi di Lie compatti

::: corollary cor:svar-weyl (Weyl)
Sia $G$ un gruppo di Lie compatto e connesso con centro finito. Allora $\pi_1(G)$ è finito.
:::

::: proof
Se $\dim G = 0$, allora $G$ è banale. In dimensione $1$ un gruppo connesso è commutativo e infinito, quindi il suo centro non è finito. Sia $\dim G \ge 2$. Poiché $G$ è compatto, ha una metrica biinvariante (@prop:rmet-biinvariant). Sia $X$ un versore della sua algebra di Lie $\mathfrak{g}$ e $X = e_1, \dots, e_n$ una base ortonormale. Per la @prop:rcur-biinvariant
$$ \operatorname{Ric}(X, X) = \frac14 \sum_{i=2}^{n} |[X, e_i]|^2 . $$ {#eq:svar-group-ricci}
Supponi che sia $0$. Allora $[X, Y] = 0$ per ogni $Y \in \mathfrak{g}$. Quindi $\exp(sX)$ commuta con $\exp(Y)$ per ogni $s$ e $Y$. Gli elementi $\exp(Y)$ generano il gruppo connesso $G$, quindi tutti i $\exp(sX)$ stanno nel centro. Per $|s|$ piccolo sono distinti, quindi il centro è infinito, e questa è una contraddizione. Quindi $\operatorname{Ric}(X, X) > 0$ sulla sfera unitaria di $\mathfrak{g}$. Le traslazioni a sinistra sono isometrie, quindi $\operatorname{Ric} > 0$ su $G$, e il @cor:svar-betti si applica.
:::

Poiché $\operatorname{ad} X$ è antisimmetrica, il secondo membro dell'@eq:svar-group-ricci è $-\frac14 \operatorname{tr}(\operatorname{ad} X)^2$, che non dipende dalla metrica biinvariante. I gruppi $SU(n)$ per $n \ge 2$ e $SO(n)$ per $n \ge 3$ hanno centro finito, poiché solo i multipli dell'identità commutano con tutto il gruppo. Il centro del gruppo unitario $U(n)$ è una circonferenza. Il suo gruppo fondamentale è infinito: il determinante manda il laccio $\operatorname{diag}(e^{2\pi i t}, 1, \dots, 1)$ in un generatore di $\pi_1(S^1)$.

::: check chk:svar-sharp
1. Calcola il limite e il diametro per il prodotto di due sfere $S^2$ di raggio $2$.
2. Dai a $S^2 \times S^3$ il prodotto delle metriche rotonde. Quale $k$ si può prendere nel @thm:svar-bonnet-myers?
3. Perché il @cor:svar-weyl non si applica al toro $T^n$?
:::
