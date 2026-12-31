---
title: Riepilogo
source: content/G13-schemes/04-fibre-products/summary.md
source_hash: "efdac524"
translator: agent
reviewed_by: ""
---

- $X \times_S Y$ è lo schema i cui punti con valori in $T$ sono le coppie che coincidono su $S$ (@def:fpr-fibre-product).
- Esiste per tutti i morfismi. Per gli schemi affini è $\operatorname{Spec}(A \otimes_R B)$, e in generale si ottiene incollando questi pezzi (@thm:fpr-existence).
- I punti sopra una coppia $(x, y)$ sono i punti di $\operatorname{Spec}(\kappa(x) \otimes_{\kappa(s)} \kappa(y))$. Ce n'è almeno uno, possono essercene molti, e l'anello può avere elementi nilpotenti (@prop:fpr-points).
- La fibra $X_s$ è il cambio di base a $\operatorname{Spec}\kappa(s)$, e i suoi punti sono quelli di $f^{-1}(s)$ (@def:fpr-fibre).
- Il cambio di base generalizza la riduzione modulo $p$ e l'estensione del campo (@def:fpr-base-change). Un morfismo verso $X_{S'}$ su $S'$ è un morfismo verso $X$ su $S$.
- I sottoschemi chiusi di $\operatorname{Spec} A$ sono gli $\operatorname{Spec} A/I$ (@thm:fpr-closed-affine). Le immersioni sono stabili per composizione e cambio di base (@prop:fpr-immersions).
- L'intersezione di due sottoschemi chiusi è il loro prodotto fibrato, e ricorda la tangenza.
- Ogni chiuso ha un'unica struttura ridotta (@prop:fpr-reduced). L'immagine di un morfismo quasicompatto è un sottoschema chiuso sulla chiusura dell'immagine (@prop:fpr-image).
- Irriducibile su $\overline{k}$ significa geometricamente irriducibile (@prop:fpr-geometric-test). Su un campo perfetto, ridotto significa geometricamente ridotto (@prop:fpr-perfect).

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $\operatorname{Hom}_S(X, Y)$ | l'insieme degli $S$-morfismi da $X$ a $Y$, per due schemi su $S$ | @sec:fpr-base |
| $X \times_S Y$ | il prodotto fibrato su $S$ | @sec:fpr-base |
| $\Delta_X$ | la diagonale $X \to X \times_S X$ | @sec:fpr-base |
| $\mathbb{A}^n_S$, $\mathbb{P}^n_S$ | lo spazio affine e lo spazio proiettivo su uno schema $S$ | @sec:fpr-existence |
| $X_s$ | la fibra sopra il punto $s$ | @sec:fpr-points |
| $X_{S'}$, $X_A$ | il cambio di base a $S'$ o a $\operatorname{Spec} A$ | @sec:fpr-base-change |
| $Z \cap Z'$ | l'intersezione di sottoschemi chiusi | @sec:fpr-immersions |
| $X_{\mathrm{red}}$ | la struttura ridotta su $X$ | @sec:fpr-reduced |
| $\overline{k}$ | una chiusura algebrica di $k$ | @sec:fpr-geometric |
