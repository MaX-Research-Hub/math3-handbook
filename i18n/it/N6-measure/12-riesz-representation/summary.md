---
title: Riepilogo
source: content/N6-measure/12-riesz-representation/summary.md
source_hash: "9a8fe7dd"
translator: agent
reviewed_by: ""
---

- $X$ è uno spazio di Hausdorff localmente compatto. Una misura di Radon su $X$ è una misura di Borel finita sugli insiemi compatti, esternamente regolare su tutti gli insiemi di Borel e internamente regolare sugli insiemi aperti (@def:rmk-radon).
- $C_c(X)$ è lo spazio delle funzioni continue a supporto compatto (@def:rmk-cc). Tra un insieme compatto $K$ e un insieme aperto $U \supseteq K$ esiste una funzione $f$ con $K \prec f \prec U$, e i ricoprimenti aperti finiti di $K$ ammettono partizioni dell'unità (@thm:rmk-urysohn-lch, @prop:rmk-partition-unity).
- Un funzionale lineare positivo su $C_c(X)$ assume valori non negativi sulle funzioni non negative (@def:rmk-positive-functional). È limitato sulle funzioni a supporto contenuto in un compatto fissato (@eq:rmk-bound).
- Ogni funzionale lineare positivo è un integrale rispetto a una sola misura di Radon, con $\mu(U) = \sup \{\Lambda f : f \prec U\}$ e $\mu(K) = \inf \{\Lambda f : K \prec f\}$ (@thm:rmk-riesz, @eq:rmk-formulas). L'@alg:rmk-measure calcola la misura di un intervallo a partire da queste formule.
- Se ogni insieme aperto è σ-compatto, come in $\mathbb{R}^n$, ogni misura di Borel finita sugli insiemi compatti è una misura di Radon ed è internamente regolare su tutti gli insiemi di Borel (@thm:rmk-regular). Per una misura di Radon, $C_c(X)$ è denso in $L^p(\mu)$ per $1 \le p < \infty$ (@thm:rmk-cc-dense), e una funzione di Borel diventa continua modificandola su un insieme di misura piccola (@prop:rmk-lusin).
- I funzionali lineari limitati su $C_0(X)$ sono gli integrali rispetto alle misure di Radon con segno, e $\lVert \Lambda \rVert = |\nu|(X)$ (@thm:rmk-dual). Le misure finite convergono debolmente quando convergono gli integrali di tutte le funzioni continue limitate (@def:rmk-weak-convergence), come avviene per le somme di Riemann (@prop:rmk-riemann-sums).
- Una misura di Haar su un gruppo localmente compatto è una misura di Radon invariante per traslazioni a sinistra. Esiste ed è unica a meno di un fattore costante (@thm:rmk-haar). Esempi sono $m_n$, la lunghezza d'arco su $\mathbb{T}$, $dx/x$ su $(0, \infty)$ e $|\det X|^{-n} \, dX$ su $\mathrm{GL}_n(\mathbb{R})$ (@prop:rmk-haar-examples).

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $C_c(X)$ | lo spazio delle funzioni continue a supporto compatto su $X$ | @sec:rmk-cc |
| $K \prec f$, $f \prec U$ | $f \in C_c(X)$, $0 \le f \le 1$, e $f = 1$ su $K$, oppure $\operatorname{supp} f \subseteq U$ | @sec:rmk-cc |
| $\Lambda$ | un funzionale lineare positivo su $C_c(X)$, oppure un funzionale lineare limitato su $C_0(X)$ | @sec:rmk-functionals |
| $\lVert f \rVert_X$ | la norma uniforme di $f$ su $X$ | @sec:rmk-functionals |
| $C_0(X)$ | lo spazio delle funzioni continue su $X$ che tendono a zero all'infinito | @sec:rmk-dual |
| $\mathbb{T}$ | il gruppo della circonferenza, cioè dei numeri complessi di modulo 1 | @sec:rmk-haar |
| $\mathrm{GL}_n(\mathbb{R})$ | le matrici reali invertibili $n$ per $n$, il gruppo lineare generale | @sec:rmk-haar |
