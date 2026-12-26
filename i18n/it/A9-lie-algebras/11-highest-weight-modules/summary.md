---
title: Riepilogo
source: content/A9-lie-algebras/11-highest-weight-modules/summary.md
source_hash: "6d866e9c"
translator: agent
reviewed_by: ""
---

- I pesi a valori interi su tutte le coradici formano il reticolo dei pesi $\Lambda$, con i pesi fondamentali come base (@prop:hwm-lattice-basis). L'indice di $Q$ in $\Lambda$ è il determinante della matrice $(\langle\alpha_i, \alpha_j\rangle)$ (@prop:hwm-index).
- I pesi di un modulo di dimensione finita appartengono a $\Lambda$, e $W$ li permuta conservando le loro molteplicità (@prop:hwm-weights-integral). Ogni orbita in $\Lambda$ contiene un unico peso dominante, e l'@alg:hwm-orbit elenca l'orbita.
- Un vettore di peso massimo è un vettore di peso annullato da $\mathfrak{n}^+$. Il modulo da esso generato ha tutti i pesi $\leq \lambda$, spazi di peso di dimensione finita e un unico sottomodulo massimale (@thm:hwm-structure).
- Il modulo di Verma $M(\lambda)$ ha come base i vettori $y^av_\lambda$ (@prop:hwm-verma-free) e si applica su ogni modulo di peso massimo di peso massimo $\lambda$ (@prop:hwm-verma-universal). Le sue molteplicità sono i numeri $p(\lambda - \mu)$ (@cor:hwm-verma-dims, @alg:hwm-verma-dims).
- Per ogni $\lambda \in H^*$ esiste, a meno di isomorfismi, esattamente un modulo irriducibile $L(\lambda)$ di peso massimo $\lambda$ (@thm:hwm-classification).
- $\dim L(\lambda)$ è finita se e solo se $\lambda$ è dominante (@thm:hwm-dominant-finite). I moduli $L(\lambda)$ con $\lambda \in \Lambda^+$ sono, a meno di isomorfismi, tutti i moduli irriducibili di dimensione finita (@cor:hwm-finite-classification).
- I pesi di $L(\lambda)$ per $\lambda \in \Lambda^+$ sono le orbite dei $\mu$ dominanti con $\mu \leq \lambda$ (@prop:hwm-weight-set, @alg:hwm-dominant).
- Per $\mathfrak{sl}_n$, $L(\omega_k) \cong \Lambda^k\mathbb{C}^n$ (@prop:hwm-sl-n-fundamental). Il duale di $L(\lambda)$ è $L(-w_0\lambda)$ (@prop:hwm-dual).
- Per $\mathfrak{sl}_2$, $M(\lambda)$ è irriducibile a meno che $\lambda$ non sia un intero $\geq 0$ (@prop:hwm-sl2-verma). In generale, gli omomorfismi tra moduli di Verma sono iniettivi (@prop:hwm-verma-injective), e le catene $\mu \preceq \lambda$ stabiliscono quali di essi esistono (@sec:hwm-limits).

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $V_\mu$ | lo spazio di peso di $\mu$ nel modulo $V$ | @sec:hwm-highest |
| $\mathfrak{n}^+$, $\mathfrak{n}^-$ | la somma degli spazi delle radici positive e di quelle negative | @sec:hwm-highest |
| $\mu \leq \lambda$ | $\lambda - \mu$ è una somma di radici semplici | @sec:hwm-highest |
| $\Lambda$ | il reticolo dei pesi | @sec:hwm-weights |
| $\omega_i$ | il peso fondamentale con valore 1 sulla coradice di $\alpha_i$ e 0 su quelle delle altre radici semplici | @sec:hwm-weights |
| $\Lambda^+$ | l'insieme dei pesi dominanti | @sec:hwm-weights |
| $M(\lambda)$, $v_\lambda$ | il modulo di Verma di $\lambda$ e il suo generatore | @sec:hwm-verma |
| $p(\gamma)$ | la funzione di partizione di Kostant | @sec:hwm-verma |
| $N(\lambda)$, $L(\lambda)$ | il più grande sottomodulo proprio di $M(\lambda)$ e il quoziente irriducibile | @sec:hwm-verma |
| $L(a, b)$ | il modulo $L(\lambda)$ per il peso $a \omega_1 + b \omega_2$ in rango due | @sec:hwm-examples |
| $\rho$ | metà della somma delle radici positive | @sec:hwm-limits |
| $\mu \preceq \lambda$ | una catena di passi conduce da $\lambda$ a $\mu$ | @sec:hwm-limits |
