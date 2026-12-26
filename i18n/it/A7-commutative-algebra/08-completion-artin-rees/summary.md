---
title: Riepilogo
source: content/A7-commutative-algebra/08-completion-artin-rees/summary.md
source_hash: "ffbab6c8"
translator: agent
reviewed_by: ""
---

- I sottomoduli $I^nM$ sono intorni di $0$ nella topologia $I$-adica di $M$. È di Hausdorff esattamente quando $\bigcap I^nM = 0$. Tutte le $I$-filtrazioni stabili inducono questa topologia e differiscono per uno spostamento limitato (@prop:acmp-same-topology).
- Il completamento $\hat{M} = \varprojlim M/I^nM$ è formato da successioni compatibili. Il completamento di $k[x]$ rispetto a $(x)$ è $k[[x]]$ (@prop:acmp-power-series) e quello di $\mathbb{Z}$ rispetto a $(p)$ è $\mathbb{Z}_p$.
- Se $I$ è finitamente generato, allora $\hat{M}$ è completo e $\hat{M}/I^n\hat{M} \cong M/I^nM$ (@prop:acmp-complete). Il completamento rispetto a un ideale massimale è un anello locale con lo stesso campo residuo (@prop:acmp-local).
- Su un anello noetheriano l'algebra di Rees è noetheriana (@prop:acmp-rees-noetherian). Quindi per $N \subseteq M$ con $M$ finitamente generato, $N \cap I^nM = I^{n-c}(N \cap I^cM)$ per ogni $n \ge c$ (@thm:acmp-artin-rees).
- Il completamento è esatto sui moduli finitamente generati su un anello noetheriano (@thm:acmp-exact) e in tal caso $\hat{A} \otimes_A M \cong \hat{M}$ (@prop:acmp-tensor).
- Il completamento di un anello noetheriano è noetheriano (@thm:acmp-noetherian), così come gli anelli di serie formali su di esso (@cor:acmp-power-series).
- Per $M$ finitamente generato su un anello noetheriano, $\bigcap I^nM$ è annullato da un elemento $1 - r$ con $r \in I$. È $0$ se $I$ è contenuto nel radicale di Jacobson, e $\bigcap I^n = 0$ in un dominio d'integrità con $I \neq A$ (@thm:acmp-krull-intersection). Quindi un anello locale noetheriano si immerge nel proprio completamento (@cor:acmp-embeds). Se l'anello non è noetheriano, può non essere vero (@ex:acmp-roots-of-x).
- In un anello locale completo una radice semplice modulo $\mathfrak{m}$ si solleva in un'unica radice (@prop:acmp-hensel). Il metodo di Newton raddoppia il numero di cifre esatte a ogni passo (@alg:acmp-newton).

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $\hat{A}$, $\hat{M}$ | i completamenti $I$-adici di un anello e di un modulo | @sec:acmp-completion |
| $\mathbb{Z}_p$ | l'anello degli interi $p$-adici | @sec:acmp-completion |
| $k[[x]]$ | l'anello delle serie formali su $k$ | @sec:acmp-opening |
| $A[[x_1, \dots, x_n]]$ | l'anello delle serie formali su un anello $A$ | @sec:acmp-completion |
| $A[It]$ | l'algebra di Rees di un ideale $I$ | @sec:acmp-artin-rees |
| $\operatorname{gr}_I(A)$ | l'anello graduato associato $\bigoplus I^n/I^{n+1}$ | @sec:acmp-noetherian |
| $\operatorname{in}(f)$ | la forma iniziale di un elemento $f$ | @sec:acmp-noetherian |
