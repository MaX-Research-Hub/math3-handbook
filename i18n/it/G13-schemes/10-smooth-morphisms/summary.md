---
title: Riepilogo
source: content/G13-schemes/10-smooth-morphisms/summary.md
source_hash: "1ab3b4b5"
translator: agent
reviewed_by: ""
---

- Il modulo $\Omega_{B/A}$ ha come generatori i $db$ e rappresenta le derivazioni di $B$ su $A$. Per $B = A[x_1, \dots, x_n]/(f_1, \dots, f_r)$ è il conucleo della matrice delle derivate parziali (@prop:smo-jacobian).
- Due successioni esatte calcolano i differenziali per $A \to B \to C$ e per un quoziente $C = B/J$ (@thm:smo-sequences). Per un'estensione finitamente generata $K/k$ con $k$ perfetto, $\dim\Omega_{K/k}$ è il grado di trascendenza (@prop:smo-fields).
- I moduli si incollano nel fascio $\Omega_{X/S}$, il fascio conormale della diagonale (@prop:smo-affine-sheaf). Su $\mathbb{P}^n$ la successione di Eulero lo calcola (@thm:smo-euler).
- Un morfismo è liscio se localmente è dato da $r$ equazioni in $n$ variabili con un minore $r \times r$ invertibile. Allora $\Omega_{X/S}$ è localmente libero di rango $n - r$ (@prop:smo-locally-free).
- Su un campo, liscio significa che il rango di $\Omega$ è la dimensione. Liscio implica regolare e su un campo perfetto vale anche il viceversa (@thm:smo-regular). La curva $y^2 = x^p - t$ è regolare ma non liscia (@ex:smo-regular-not-smooth).
- Étale significa liscio di dimensione relativa $0$. Un morfismo liscio è localmente étale su uno spazio affine (@thm:smo-etale-local).
- I morfismi lisci, non ramificati ed étale sono quelli per i quali i restringimenti di primo ordine ammettono sollevamenti locali, al più un sollevamento e esattamente un sollevamento (@thm:smo-lifting). Il lemma di Hensel ne è una conseguenza (@cor:smo-hensel).
- Il fascio canonico è $\omega_X = \det\Omega_X$. Per un'ipersuperficie liscia di grado $d$ in $\mathbb{P}^n$ è $\mathcal{O}(d - n - 1)$ (@cor:smo-hypersurface).
- Su $\mathbb{C}$, i morfismi lisci tra schemi lisci sono le applicazioni algebriche che sono submersioni di varietà (@prop:smo-submersion).
- I primi cattivi di una curva piana si trovano con i risultanti (@alg:smo-bad-primes).

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $A[\varepsilon]$ | i numeri duali $A[x]/(x^2)$ | @sec:smo-opening |
| $\Omega_{B/A}$, $d$ | il modulo delle differenziali di Kähler con la sua derivazione | @sec:smo-kaehler |
| $\Omega_{X/S}$ | il fascio delle differenziali di $X$ su $S$ | @sec:smo-sheaf |
| $\mathcal{I}/\mathcal{I}^2$ | il fascio conormale di un'immersione chiusa | @sec:smo-sheaf |
| $\det\mathcal{E}$ | la potenza esterna superiore di un fascio localmente libero | @sec:smo-canonical |
| $\omega_{X/S}$, $\omega_X$ | il fascio canonico | @sec:smo-canonical |
| $K_X$ | un divisore canonico | @sec:smo-canonical |
