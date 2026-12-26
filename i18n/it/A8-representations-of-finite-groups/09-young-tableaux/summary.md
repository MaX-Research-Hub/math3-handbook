---
title: Riepilogo
source: content/A8-representations-of-finite-groups/09-young-tableaux/summary.md
source_hash: "42d1c794"
translator: agent
reviewed_by: ""
---

- Un tableau di Young riempie un diagramma con $1, \dots, n$, ed è standard quando le sue righe e le sue colonne crescono. Il gruppo di riga $R_t$ fissa il tabloide $\{t\}$, e il gruppo di colonna $C_t$ interseca $R_t$ solo nell'identità (@def:ytab-tableau, @def:ytab-standard, @def:ytab-row-column-groups).
- Il politabloide $e_t = \sum_{q \in C_t}\varepsilon(q)\{qt\}$ soddisfa $\sigma e_t = e_{\sigma t}$, e questi vettori generano in $M^\lambda$ il modulo di Specht $S^\lambda$ (@def:ytab-polytabloid, @lem:ytab-polytabloid-action, @def:ytab-specht).
- Ogni sottomodulo di $M^\lambda$ contiene $S^\lambda$ oppure gli è ortogonale. Quindi $S^\lambda$ è irriducibile con il carattere $\chi^\lambda$, e si può scrivere con matrici a elementi razionali (@lem:ytab-submodule, @thm:ytab-irreducible, @cor:ytab-rational).
- I politabloidi dei tableaux standard formano una base di $S^\lambda$, per la dominanza dei tabloidi e le relazioni di Garnir. Quindi $\chi^\lambda(1) = f^\lambda$, con matrici a elementi interi (@lem:ytab-dominance-tabloids, @prop:ytab-garnir, @thm:ytab-standard-basis, @cor:ytab-dimension).
- La restrizione di $\chi^\lambda$ a $S_{n - 1}$ è la somma dei $\chi^\mu$ per i $\mu$ che $\lambda$ copre, e $\sum_\lambda (f^\lambda)^2 = n!$ (@thm:ytab-branching, @prop:ytab-sum-squares).
- $\xi^\mu = \sum_\lambda K_{\lambda\mu}\chi^\lambda$, dove il numero di Kostka conta i riempimenti di contenuto $\mu$ le cui righe crescono debolmente e le cui colonne crescono strettamente (@def:ytab-kostka, @thm:ytab-young-rule).
- $f^\lambda = n!/\prod h(i, j)$, dimostrato con la passeggiata sugli uncini (@def:ytab-hook, @thm:ytab-hook-length).
- $\chi^\lambda$ su una classe è una somma con segno su strisce di bordo, e su un $n$-ciclo è $(-1)^k$ sugli uncini $(n - k, 1^k)$ e $0$ altrove (@def:ytab-border-strip, @thm:ytab-murnaghan-nakayama, @prop:ytab-n-cycle).

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $t(i, j)$ | il numero nella casella $(i, j)$ di un tableau $t$ | @sec:ytab-opening |
| $R_t$, $C_t$ | il gruppo di riga e il gruppo di colonna di un tableau $t$ | @sec:ytab-opening |
| $\kappa_t$ | la somma con segno del gruppo di colonna di $t$ nell'algebra di gruppo | @sec:ytab-specht |
| $e_t$ | il politabloide di un tableau $t$ | @sec:ytab-specht |
| $S^\lambda$ | il modulo di Specht della partizione $\lambda$ | @sec:ytab-specht |
| $K_{\lambda\mu}$ | il numero di Kostka | @sec:ytab-rules |
| $h(i, j)$ | la lunghezza dell'uncino della casella $(i, j)$ | @sec:ytab-hooks |
| $\operatorname{ht}(\gamma)$ | l'altezza di una striscia di bordo, il suo numero di righe meno uno | @sec:ytab-mn |
