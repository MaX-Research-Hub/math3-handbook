---
title: Riepilogo
source: content/C5-data-analysis/10-random-projections/summary.md
source_hash: "c3653767"
translator: agent
reviewed_by: ""
---

- Una proiezione casuale gaussiana è l'applicazione $f(x) = Gx/\sqrt{k}$, dove la matrice $G$ di tipo $k \times d$ ha elementi normali standard indipendenti (@def:jll-random-projection, @alg:jll-gaussian). In media conserva ogni lunghezza al quadrato.
- Una variabile aleatoria è sub-gaussiana con parametro di varianza $\sigma^2$ quando la sua funzione generatrice dei momenti è al più $e^{\sigma^2 t^2/2}$ (@def:jll-subgaussian). Le variabili normali e limitate con media 0 sono sub-gaussiane (@prop:jll-gaussian-bounded). Le code decrescono come $2e^{-s^2/(2\sigma^2)}$ (@prop:jll-subgaussian-tail), e i parametri di varianza di termini indipendenti si sommano (@thm:jll-subgaussian-sum). Da questo segue la disuguaglianza di Hoeffding.
- Per un $x$ fissato, $\lVert Gx \rVert^2 / \lVert x \rVert^2$ ha legge $\chi^2(k)$, e $P(\lvert Q/k - 1 \rvert \ge \varepsilon) \le 2 e^{-k(\varepsilon^2/2 - \varepsilon^3/3)/2}$ (@thm:jll-chi-squared). Le matrici di segni e le matrici di segni sparse soddisfano la stessa stima (@prop:jll-signs, @alg:jll-signs).
- Il lemma di Johnson-Lindenstrauss: $k \ge 4 \ln n / (\varepsilon^2/2 - \varepsilon^3/3)$ righe conservano tutte le distanze al quadrato di $n$ punti entro $1 \pm \varepsilon$ con probabilità almeno $1/n$, in qualsiasi dimensione (@thm:jll-lemma). In generale nessuna applicazione può fare meglio di $c \, \varepsilon^{-2} \ln n$ (@prop:jll-lower-bound).
- Esiste una $\rho$-rete della sfera $S^{d-1}$ con al più $(1 + 2/\rho)^d$ punti (@thm:jll-net). Con il @lem:jll-net-norm si dimostra che $m$ righe gaussiane dell'ordine di $(d + \ln(1/\delta))/\varepsilon^2$ immergono un intero sottospazio di dimensione $d$ (@def:jll-subspace-embedding, @thm:jll-subspace).
- Il metodo riduci e risolvi sostituisce $\min \lVert Xb - y \rVert$ con $\min \lVert S(Xb - y) \rVert$. Se $S$ immerge lo spazio delle colonne di $[X \ y]$, il residuo al quadrato è al più $(1 + \varepsilon)/(1 - \varepsilon)$ volte quello minimo (@def:jll-sketch, @thm:jll-sketch, @alg:jll-sketch-ls). Lo sketch fornisce anche un precondizionatore.
- La ricerca dell'immagine nella SVD randomizzata proietta a caso le righe di $A$. I primi vicini nello spazio proiettato sono i più vicini entro il fattore $(1 + \varepsilon)/(1 - \varepsilon)$, e l'@alg:jll-knn-recall misura quanti dei primi vicini si ritrovano.

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $G$ | la matrice $k \times d$ di normali standard di una proiezione casuale | @sec:jll-opening |
| $\varepsilon$ | la distorsione: le lunghezze al quadrato restano entro i fattori $1 \pm \varepsilon$ | @sec:jll-opening |
| $\operatorname{subG}(\sigma^2)$ | le variabili aleatorie sub-gaussiane con parametro di varianza $\sigma^2$ | @sec:jll-subgaussian |
| $\chi^2(k)$ | la distribuzione chi-quadrato con $k$ gradi di libertà | @sec:jll-norm |
| $S$ | la matrice casuale di uno sketch, con $m$ righe e $n$ colonne | @sec:jll-subspace |
