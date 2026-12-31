---
title: Forme chiuse dalla curvatura
source: content/G8-riemannian-geometry/02-levi-civita-connection/10-lcc-link-g11.md
source_hash: "ee1158ab"
translator: agent
reviewed_by: ""
---

Questa sezione anticipa le classi caratteristiche. Nessuna sezione successiva del libro la usa.

## Polinomi nella curvatura {#sec:lcc-g11-link}

Per la @prop:lcc-bianchi la forma $\frac{i}{2\pi} \operatorname{tr} \Omega$ è chiusa per ogni fibrato complesso $E$, e la sua classe non dipende dalla connessione. Sul fibrato tautologico su $\mathbb{C}P^1$ il suo integrale è $-1$, per l'@eq:lcc-tautological-integral. Per ogni fibrato complesso su una superficie orientata compatta l'integrale è un numero intero, come dimostra G11. La classe è la prima classe di Chern di $E$.

La traccia è un esempio di polinomio $f$ sulle matrici tale che $f(a^{-1} B a) = f(B)$. Altri esempi sono $\operatorname{tr}(B^k)$ e i coefficienti di $\det(1 + tB)$. Poiché le $2$-forme commutano, $f(\Omega)$ ha senso. Per l'identità di Bianchi è chiusa:
$$ d \operatorname{tr}(\Omega^k) = k \operatorname{tr}(d\Omega \wedge \Omega^{k - 1}) = k \operatorname{tr}\big( (\Omega \wedge \omega - \omega \wedge \Omega) \wedge \Omega^{k - 1} \big) = 0 . $$
Chern e Weil trovarono l'applicazione che manda $f$ nella classe di $f(\Omega)$. G11 costruisce da essa le classi caratteristiche dei fibrati vettoriali. Un altro polinomio, una radice quadrata del determinante su matrici antisimmetriche, porta al teorema di Gauss-Bonnet-Chern.
