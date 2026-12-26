---
title: Riepilogo
source: content/A9-lie-algebras/12-weyl-character-formula/summary.md
source_hash: "a948fee9"
translator: agent
reviewed_by: ""
---

- Il carattere formale $\operatorname{ch} V$ registra i pesi di $V$ con le loro molteplicità. Trasforma somme dirette in somme e prodotti tensoriali in prodotti (@prop:wchf-character-ring), e determina $V$ a meno di isomorfismo (@prop:wchf-character-determines).
- Il vettore di Weyl $\rho$ è metà della somma delle radici positive, ed è la somma dei pesi fondamentali (@prop:wchf-rho).
- L'identità del denominatore afferma che $\prod_{\alpha \in \Phi^+} (e^{\alpha/2} - e^{-\alpha/2}) = \sum_{w \in W} \varepsilon(w)e^{w\rho}$ (@prop:wchf-denominator).
- Il centro di $U(\mathfrak{g})$ agisce su un modulo di peso massimo come moltiplicazione per un numero (@prop:wchf-center-scalar). Per il teorema di Harish-Chandra, $\chi_\lambda = \chi_\mu$ esattamente quando $\lambda + \rho$ e $\mu + \rho$ stanno nella stessa orbita di $W$ (@thm:wchf-harish-chandra). Abbiamo enunciato questo risultato senza dimostrazione.
- L'elemento di Casimir associato alla forma di Killing agisce come $\lvert\lambda + \rho\rvert^2 - \lvert\rho\rvert^2$ (@prop:wchf-casimir-value).
- La formula di Freudenthal dà le molteplicità dall'alto verso il basso (@thm:wchf-freudenthal, @alg:wchf-freudenthal).
- La formula dei caratteri di Weyl è $\operatorname{ch} L(\lambda) = A_{\lambda + \rho}/A_\rho$ (@thm:wchf-character-formula). Il suo limite è la formula per la dimensione $\dim L(\lambda) = \prod_{\alpha \in \Phi^+} (\lambda + \rho, \alpha)/(\rho, \alpha)$ (@thm:wchf-dimension, @alg:wchf-dimension).
- La formula di Kostant esprime una molteplicità come somma alternata di valori di $p$ (@prop:wchf-kostant).
- Per un prodotto tensoriale, si sommano i pesi di un fattore a $\mu + \rho$ e si riflettono i punti nella camera fondamentale con i segni (@lem:wchf-tensor, @prop:wchf-tensor-sl3).

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $\mathbb{Z}[\Lambda]$, $e^\mu$ | l'anello di gruppo del reticolo dei pesi, e il suo elemento di base per il peso $\mu$ | @sec:wchf-characters |
| $\operatorname{ch} V$ | il carattere formale del modulo $V$ | @sec:wchf-characters |
| $m_\lambda(\mu)$ | la molteplicità del peso $\mu$ in $L(\lambda)$ | @sec:wchf-characters |
| $\rho$ | il vettore di Weyl, metà della somma delle radici positive | @sec:wchf-denominator |
| $\varepsilon(w)$ | il segno di $w$, il suo determinante su $E$ | @sec:wchf-denominator |
| $A_\nu$ | la somma alternata dei termini $\varepsilon(w) e^{w \nu}$ sul gruppo di Weyl | @sec:wchf-denominator |
| $D$ | il denominatore di Weyl | @sec:wchf-denominator |
| $Z(\mathfrak{g})$ | il centro dell'algebra inviluppante di $\mathfrak{g}$ | @sec:wchf-infinitesimal |
| $\chi_\lambda$ | il carattere infinitesimale di un modulo di peso massimo di peso massimo $\lambda$ | @sec:wchf-infinitesimal |
| $\mathcal{E}$ | l'anello delle somme formali degli $e^\mu$ con pesi limitati superiormente | @sec:wchf-character-formula |
