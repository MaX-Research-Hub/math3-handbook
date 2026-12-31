---
title: Riepilogo
source: content/G13-schemes/08-quasi-coherent-sheaves/summary.md
source_hash: "4c02e33d"
translator: agent
reviewed_by: ""
---

- Un fascio di moduli su $X$ ha un $\mathcal{O}_X(U)$-modulo di sezioni per ogni aperto $U$. Nuclei, conucleo, prodotti tensoriali e tiraggi indietro si possono calcolare sulle spighe (@prop:qcoh-abelian, @eq:qcoh-pullback-stalk).
- Un $A$-modulo $M$ dà il fascio $\widetilde{M}$ su $\operatorname{Spec} A$, con le sezioni $M_f$ su $D(f)$ (@thm:qcoh-tilde).
- Un fascio è quasicoerente se è localmente il conucleo di un morfismo di fasci liberi. Su $\operatorname{Spec} A$ i fasci quasicoerenti sono i fasci $\widetilde{M}$ (@thm:qcoh-affine).
- L'immagine diretta rispetto a un morfismo quasicompatto e quasiseparato è quasicoerente (@thm:qcoh-direct-image). Su uno schema noetheriano un fascio coerente si estende da un aperto (@prop:qcoh-extend-coherent).
- Gli schemi chiusi corrispondono ai fasci di ideali quasicoerenti, e i morfismi affini corrispondono ai fasci di algebre quasicoerenti (@thm:qcoh-closed, @thm:qcoh-relative-spec).
- Per tipo finito, generatori di una fibra generano il fascio intorno al punto (@prop:qcoh-nakayama), e il rango salta su chiusi (@thm:qcoh-semicontinuous). Su uno schema ridotto un rango costante dà un fascio localmente libero (@thm:qcoh-constant-rank).
- Per $n \ge 1$ le sezioni di $\mathcal{O}(d)$ su $\mathbb{P}^n_A$ sono le forme di grado $d$ (@thm:qcoh-sections). Ogni fascio quasicoerente su $\mathbb{P}^n_A$ proviene da un modulo graduato (@thm:qcoh-gamma-star).
- Su un anello noetheriano un fascio coerente su un sottoschema chiuso di $\mathbb{P}^n_A$ è globalmente generato dopo un twist sufficientemente grande (@thm:qcoh-serre).

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $\mathcal{H}om(\mathcal{F}, \mathcal{G})$ | il fascio degli omomorfismi | @sec:qcoh-modules |
| $f^\ast\mathcal{G}$, $f_\ast\mathcal{F}$ | il tiraggio indietro e l'immagine diretta di un fascio di moduli | @sec:qcoh-modules |
| $\widetilde{M}$ | il fascio associato a un modulo o a un modulo graduato | @sec:qcoh-tilde, @sec:qcoh-proj |
| $\mathcal{I}_Z$ | il fascio di ideali di un sottoschema chiuso $Z$ | @sec:qcoh-ideals |
| $\operatorname{Spec}_X \mathcal{A}$ | lo spettro relativo di un fascio di algebre | @sec:qcoh-ideals |
| $\operatorname{rk}_x \mathcal{F}$ | la dimensione della fibra di $\mathcal{F}$ in $x$ | @sec:qcoh-fibres |
| $\operatorname{Supp} \mathcal{F}$ | i punti in cui la spiga non è $0$ | @sec:qcoh-fibres |
| $M(e)$ | il modulo graduato $M$ con i gradi spostati di $e$ | @sec:qcoh-proj |
| $M_{(x_i)}$ | la parte di grado $0$ di $M_{x_i}$ | @sec:qcoh-proj |
| $\mathcal{O}(d)$, $\mathcal{F}(m)$ | il fascio di torsione, e la torsione di un fascio | @sec:qcoh-proj |
| $\Gamma_\ast(\mathcal{F})$ | la somma diretta delle sezioni di tutti i $\mathcal{F}(d)$ | @sec:qcoh-proj |
