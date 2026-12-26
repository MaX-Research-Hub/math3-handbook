---
title: Riepilogo
source: content/A7-commutative-algebra/07-principal-ideal-theorem/summary.md
source_hash: "d63ca620"
translator: agent
reviewed_by: ""
---

- Un ideale contenuto in un'unione finita di primi è contenuto in uno di essi (@prop:kpit-avoidance). Al posto dei primi non si possono mettere ideali qualsiasi (@exr:kpit-avoidance-fails).
- L'altezza di un ideale è la minima altezza di un primo che lo contiene, o anche di un primo minimale sopra di esso (@def:kpit-ideal-height). Per ogni ideale proprio, $\operatorname{ht}(I) + \dim A/I \le \dim A$ (@prop:kpit-height-dim), con uguaglianza nei domini affini.
- In un anello noetheriano, un primo minimale sopra un ideale principale ha altezza al più $1$ (@thm:kpit-principal). La dimostrazione passa a un anello locale, usa la lunghezza finita di $A/(x)$ e mostra che le potenze simboliche di un primo più piccolo si stabilizzano. In un dominio noetheriano ogni primo minimale sopra un elemento non nullo e non invertibile ha altezza $1$ (@prop:kpit-principal-prime).
- In un anello noetheriano, un primo minimale sopra un ideale con $n$ generatori ha altezza al più $n$ (@thm:kpit-height). Quindi un anello locale noetheriano soddisfa $\dim A \le \dim_k \mathfrak{m}/\mathfrak{m}^2$, e ogni primo di un anello noetheriano ha altezza finita (@cor:kpit-local-finite).
- Viceversa, un primo di altezza $n$ in un anello noetheriano è minimale sopra $n$ elementi opportuni, scelti uno alla volta con lo scansamento dei primi (@thm:kpit-converse). Un anello locale noetheriano di dimensione $d$ ha $d$ elementi tali che il radicale dell'ideale da essi generato è l'ideale massimale.
- Un dominio noetheriano è un dominio a fattorizzazione unica esattamente quando ogni primo di altezza $1$ è principale (@prop:kpit-ufd). Per un anello noetheriano, $\dim A[x] = \dim A + 1$ (@thm:kpit-polynomial).
- L'ideale della cubica gobba è primo di altezza $2$ e richiede tre generatori (@prop:kpit-twisted-cubic). Su un campo algebricamente chiuso bastano due equazioni, a meno del radicale (@sec:kpit-examples). L'anello di Nagata è noetheriano di dimensione infinita (@exr:kpit-nagata).
- Per un omomorfismo locale di anelli locali noetheriani, $\dim B \le \dim A + \dim B/\mathfrak{m}B$ (@prop:kpit-fibre-dimension). La disuguaglianza può essere stretta (@ex:kpit-blow-up).

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $\operatorname{ht}(I)$ | l'altezza di un ideale $I$, la minima altezza di un primo che lo contiene | @sec:kpit-avoidance |
