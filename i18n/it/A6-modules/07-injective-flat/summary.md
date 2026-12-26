---
title: Riepilogo
source: content/A6-modules/07-injective-flat/summary.md
source_hash: "7ac4425a"
translator: agent
reviewed_by: ""
---

- Un modulo $E$ è iniettivo quando ogni applicazione $A \to E$ si estende lungo ogni applicazione iniettiva $A \to B$. Allora $\operatorname{Hom}_R(-, E)$ è esatto ed $E$ è un addendo diretto di ogni modulo che lo contiene (@prop:injf-injective-forms).
- Per il criterio di Baer basta estendere le applicazioni dagli ideali sinistri di $R$ (@thm:injf-baer). Su un dominio a ideali principali, iniettivo significa divisibile (@thm:injf-pid-divisible). Quindi $\mathbb{Q}$, $\mathbb{Q}/\mathbb{Z}$ e i gruppi di Prüfer $\mathbb{Z}(p^\infty)$ sono iniettivi, mentre $\mathbb{Z}$ e $\mathbb{Z}/n$ non lo sono.
- $\mathbb{Q}/\mathbb{Z}$ è la somma diretta dei gruppi $\mathbb{Z}(p^\infty)$, i cui sottogruppi propri sono i gruppi ciclici finiti $H_k$ (@prop:injf-prufer). La divisione per $n$ in $\mathbb{Z}(p^\infty)$ ha $p^j$ soluzioni, dove $p^j$ è la potenza di $p$ in $n$ (@alg:injf-prufer).
- I caratteri $M \to \mathbb{Q}/\mathbb{Z}$ separano gli elementi di $M$ (@prop:injf-character). Quindi ogni modulo è un sottomodulo di un modulo iniettivo $\operatorname{Hom}_{\mathbb{Z}}(R, D)$, dove $D$ è un prodotto di copie di $\mathbb{Q}/\mathbb{Z}$ (@thm:injf-enough-injectives).
- Un modulo $N$ è piatto quando $- \otimes_R N$ conserva le applicazioni iniettive. I moduli proiettivi sono piatti (@prop:injf-projective-flat) e su un dominio a ideali principali piatto significa privo di torsione (@thm:injf-flat-torsion-free). Quindi $\mathbb{Q}$, $\mathbb{Z}_{(p)}$ e $\mathbb{Z}^{\mathbb{N}}$ sono piatti ma non proiettivi. Su un anello commutativo, $N$ è piatto esattamente quando $N^+$ è iniettivo (@prop:injf-lambek).
- Il modulo localizzato $S^{-1}M$ ha le frazioni $m/s$, con $m/s = m'/s'$ quando $u(s'm - sm') = 0$ per un certo $u \in S$ (@def:injf-localized-module). È $S^{-1}R \otimes_R M$ (@thm:injf-localization-tensor), e $\mathbb{Z}_{(p)} \otimes \mathbb{Z}/n \cong \mathbb{Z}/p^e$ dove $p^e$ è la potenza di $p$ in $n$ (@eq:injf-zp-zn).
- La localizzazione è esatta, quindi $S^{-1}R$ è piatto (@prop:injf-localization-exact). Un modulo è $0$, e un'applicazione è iniettiva o suriettiva, esattamente quando ciò vale in ogni ideale massimale (@thm:injf-local-global).
- Su $\mathbb{Z}$: libero e proiettivo coincidono, piatto equivale a privo di torsione e iniettivo equivale a divisibile. La @fig:injf-table contrassegna otto gruppi con queste proprietà.
