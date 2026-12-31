---
title: Riepilogo
source: content/G5-algebraic-topology/10-cup-products/summary.md
source_hash: "d046f113"
translator: agent
reviewed_by: ""
---

- Il prodotto cup di una $p$-cocatena e una $q$-cocatena moltiplica il valore della prima sulla $p$-faccia anteriore per il valore della seconda sulla $q$-faccia posteriore. Soddisfa la formula di Leibniz, quindi passa alla coomologia (@def:cup-cup, @prop:cup-leibniz).
- L'anello di coomologia $H^*(X; R)$ è associativo con unità, naturale rispetto alle applicazioni, calcolabile su un complesso Delta ed è graduato commutativo: $a b = (-1)^{p q} b a$ (@def:cup-ring, @thm:cup-properties, @thm:cup-commutative).
- Sul toro $\alpha \beta = \gamma = - \beta \alpha$ e i quadrati si annullano. Su $M_g$ la matrice del prodotto su $H^1$ ha $g$ blocchi. Modulo $2$ la classe di grado $1$ di $\mathbb{R}P^2$ ha un quadrato che non è $0$, e lo stesso vale per una classe della bottiglia di Klein (@prop:cup-torus, @prop:cup-surfaces, @ex:cup-rp2, @ex:cup-klein).
- In una somma wedge, i prodotti di classi da addendi diversi si annullano (@prop:cup-wedge, @prop:cup-torus-not-wedge). Due algoritmi calcolano i prodotti e la matrice su $H^1$ (@alg:cup-aw, @alg:cup-table).
- Il prodotto cross $a \times b = p_1^* a \smile p_2^* b$ dà la formula di Künneth $H^*(X; R) \otimes_R H^*(Y; R) \cong H^*(X \times Y; R)$ quando i gruppi di $Y$ sono liberi di rango finito. Quindi $H^*(T^n)$ è un'algebra esterna (@def:cup-cross, @thm:cup-kunneth, @prop:cup-tn).
- Gli anelli $H^*(\mathbb{R}P^n; \mathbb{Z}/2)$ e $H^*(\mathbb{C}P^n)$ sono anelli di polinomi troncati (@thm:cup-projective, @lem:cup-local).
- Un'applicazione dispari $S^n \to S^{n-1}$ indurrebbe un'applicazione di anelli che manda $\alpha^n$ in $0$. Quindi un'applicazione così non esiste, e ogni applicazione $S^n \to \mathbb{R}^n$ prende lo stesso valore in due punti antipodali. Un iperpiano dimezza $n$ insiemi in $\mathbb{R}^n$ (@thm:cup-borsuk-ulam, @cor:cup-ham-sandwich).
- L'invariante di Hopf di $f \colon S^{2n-1} \to S^n$ è il quadrato della classe di grado $n$ nello spazio $C_f$. L'applicazione $h$ di Hopf ha $C_h = \mathbb{C}P^2$ e l'invariante $\pm 1$, quindi non è nullomotopa (@def:cup-hopf-invariant, @thm:cup-hopf-map).

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $\varphi \smile \psi$ | il prodotto cup di due cocatene o di due classi | @sec:cup-product |
| $a \times b$ | il prodotto cross di classi di $X$ e $Y$, una classe di $X \times Y$ | @sec:cup-kunneth |
| $H(f)$ | l'invariante di Hopf di un'applicazione $f \colon S^{2n-1} \to S^n$ | @sec:cup-hopf |
