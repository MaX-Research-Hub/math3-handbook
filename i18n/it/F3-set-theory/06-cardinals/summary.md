---
title: Riepilogo
source: content/F3-set-theory/06-cardinals/summary.md
source_hash: "ec8fc2d1"
translator: agent
reviewed_by: ""
---

- Un ordinale iniziale è un ordinale non equinumeroso a un ordinale più piccolo, e un cardinale è un ordinale iniziale (@def:crd-initial-ordinal, @def:crd-cardinal). Per un insieme $A$ munito di un buon ordinamento, $|A|$ è l'ordinale minimo equinumeroso ad $A$, e $|A| \le |B|$ esattamente quando $A \preceq B$ (@prop:crd-compare).
- Il teorema di Hartogs dà, per ogni insieme $A$, l'ordinale minimo $h(A)$ che non si inietta in $A$, senza usare l'assioma della scelta (@thm:crd-hartogs). Il cardinale successore è $\kappa^+ = h(\kappa)$.
- Gli aleph sono $\omega_0 = \omega$, $\omega_{\alpha + 1} = \omega_\alpha^+$ e $\omega_\lambda = \sup_{\alpha < \lambda} \omega_\alpha$ (@def:crd-aleph). Elencano ogni cardinale infinito una sola volta, in ordine (@prop:crd-alephs). L'ordinale $\omega_1$ è l'insieme degli ordinali numerabili.
- La somma e il prodotto tra cardinali sono le cardinalità di un'unione disgiunta e di un prodotto (@def:crd-sum, @def:crd-product). Sono commutativi e associativi, e la moltiplicazione è distributiva rispetto all'addizione (@prop:crd-laws). La funzione di accoppiamento di Cantor mostra che $\aleph_0 \cdot \aleph_0 = \aleph_0$ (@alg:crd-cantor-pairing).
- L'ordine canonico elenca le coppie di ordinali strato per strato (@def:crd-canonical-order, @prop:crd-canonical-order, @alg:crd-canonical-order). Su $\omega_\alpha \times \omega_\alpha$ ha tipo $\omega_\alpha$, quindi $\kappa \cdot \kappa = \kappa$ per ogni $\kappa$ infinito (@thm:crd-hessenberg). Quindi $\kappa + \lambda = \kappa \cdot \lambda = \max(\kappa, \lambda)$ quando uno è infinito ed entrambi sono non nulli (@prop:crd-max).
- La potenza $\kappa^\lambda$ è la cardinalità dell'insieme delle funzioni da $\lambda$ a $\kappa$ (@def:crd-power). Soddisfa $\kappa^{\lambda + \mu} = \kappa^\lambda \cdot \kappa^\mu$ e $(\kappa^\lambda)^\mu = \kappa^{\lambda \cdot \mu}$ (@prop:crd-power-laws). $|\mathcal{P}(A)| = 2^{|A|}$, e $\kappa < 2^\kappa$.
- $|\mathbb{R}| = 2^{\aleph_0} = \aleph_0^{\aleph_0} = \mathfrak{c}$, e $|\mathbb{R}^n| = \mathfrak{c}$ (@prop:crd-continuum).
- L'unione di $|I|$ insiemi di cardinalità al più $\kappa$ ha cardinalità al più $|I| \cdot \kappa$. La dimostrazione sceglie un'enumerazione di ogni insieme (@thm:crd-union-bound). Il cardinale $\aleph_\omega$ è l'unione di un'infinità numerabile di insiemi più piccoli.
- I numeri beth sono $\beth_0 = \aleph_0$, $\beth_{\alpha + 1} = 2^{\beth_\alpha}$ e gli estremi superiori negli ordinali limite (@def:crd-beth). $|C(\mathbb{R})| = \beth_1$, e $|\mathbb{R}^{\mathbb{R}}| = |\mathcal{P}(\mathbb{R})| = \beth_2$ (@prop:crd-continuous-functions).
- In Mathlib, `Cardinal.mk`, `Cardinal.mul_eq_self`, `Cardinal.add_eq_max`, `Cardinal.cantor`, `Cardinal.aleph`, `Cardinal.beth`, `Cardinal.power_def` e `Cardinal.mk_real` enunciano i fatti di questo capitolo.

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $\lvert A \rvert$ | il cardinale di un insieme $A$, l'ordinale minimo equinumeroso ad $A$ | @sec:crd-cardinals |
| $\omega_\alpha$ | l'ordinale iniziale di indice $\alpha$, l'$\alpha$-esimo cardinale infinito come ordinale | @sec:crd-hartogs |
| $\aleph_\alpha$ | aleph $\alpha$, il cardinale infinito di indice $\alpha$ | @sec:crd-hartogs |
| $h(A)$ | il numero di Hartogs di $A$, l'ordinale minimo che non si inietta in $A$ | @sec:crd-hartogs |
| $\kappa^{+}$ | il cardinale successore di $\kappa$, il minimo cardinale maggiore di $\kappa$ | @sec:crd-hartogs |
| $\mathfrak{c}$ | il cardinale del continuo, 2 elevato all'aleph zero | @sec:crd-exponentiation |
| $\beth_\alpha$ | beth $\alpha$, il numero beth di indice $\alpha$ | @sec:crd-beth |
