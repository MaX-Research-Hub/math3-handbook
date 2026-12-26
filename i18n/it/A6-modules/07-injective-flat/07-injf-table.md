---
title: Una tabella di gruppi abeliani
source: content/A6-modules/07-injective-flat/07-injf-table.md
source_hash: "2c7cf4e8"
translator: agent
reviewed_by: ""
---

## Tre tipi di moduli

La @fig:injf-dual-triangles mette a confronto le tre proprietà di questo capitolo e del Capitolo 3. Un modulo proiettivo solleva applicazioni lungo applicazioni suriettive, un modulo iniettivo estende applicazioni lungo applicazioni iniettive e un modulo piatto mantiene iniettive le applicazioni iniettive dopo il prodotto tensoriale. Per ogni tipo, uno tra i funtori $\operatorname{Hom}_R(P, -)$, $\operatorname{Hom}_R(-, E)$ e $- \otimes_R N$ diventa esatto.

::: figure fig:injf-dual-triangles {fig=a6-injf-dual-triangles width=0.95}
Tre proprietà di un modulo. (a) $P$ è proiettivo: ogni applicazione $P \to C$ si solleva lungo ogni applicazione suriettiva $B \to C$. (b) $E$ è iniettivo: ogni applicazione $A \to E$ si estende lungo ogni applicazione iniettiva $A \to B$. (c) $N$ è piatto: ogni applicazione iniettiva $A \to B$ resta iniettiva dopo $- \otimes N$.
:::

Ogni modulo proiettivo è piatto (@prop:injf-projective-flat) e, su un anello commutativo, $N$ è piatto esattamente quando $N^+$ è iniettivo (@prop:injf-lambek). Su un dominio a ideali principali le tre proprietà sono facili da verificare. Un modulo finitamente generato è proiettivo esattamente quando è libero (@thm:proj-pid-free). Un modulo è piatto esattamente quando non ha torsione (@thm:injf-flat-torsion-free) ed è iniettivo esattamente quando è divisibile (@thm:injf-pid-divisible). Su $\mathbb{Z}$, ogni modulo proiettivo è libero, poiché è un sottogruppo di un gruppo libero, e un sottogruppo di un gruppo abeliano libero è libero [@rotman1995, Capitolo 10].

## La tabella

La @fig:injf-table contrassegna otto $\mathbb{Z}$-moduli. Qui $\mathbb{Z}^{(\mathbb{N})}$ è la somma diretta di una quantità numerabile di copie di $\mathbb{Z}$, mentre $\mathbb{Z}^{\mathbb{N}}$ è il loro prodotto diretto.

::: figure fig:injf-table {fig=a6-injf-table width=0.9}
Otto $\mathbb{Z}$-moduli e cinque proprietà: finitamente generato, libero, proiettivo, piatto e iniettivo. Un punto pieno contrassegna una proprietà che il modulo possiede, un cerchio vuoto una proprietà che non possiede. Su $\mathbb{Z}$, piatto significa senza torsione e iniettivo significa divisibile.
:::

Le ragioni dei contrassegni sono le seguenti.

- $\mathbb{Z}$ e $\mathbb{Z}^{(\mathbb{N})}$ sono liberi, quindi proiettivi e piatti. Non sono divisibili.
- $\mathbb{Z}/n$ con $n \geq 2$ ha torsione, quindi non è piatto, ed è finito, quindi non è divisibile.
- $\mathbb{Z}^{\mathbb{N}}$ non ha torsione, quindi è piatto. Non è libero (@thm:pidm-baer-specker), quindi non è proiettivo, e non è divisibile.
- $\mathbb{Z}_{(p)}$ e $\mathbb{Q}$ sono piatti per la @prop:injf-localization-exact e non sono finitamente generati, poiché un sottogruppo finitamente generato di $\mathbb{Q}$ ha un denominatore comune. Un gruppo proiettivo non nullo ammette un'applicazione non nulla in $\mathbb{Z}$, come si vede dalla dimostrazione della @prop:injf-q-not-projective, e questi due gruppi non ne ammettono alcuna (@exr:injf-zp-not-projective). $\mathbb{Q}$ è divisibile, mentre $\mathbb{Z}_{(p)}$ non lo è, poiché $1 \notin p\mathbb{Z}_{(p)}$.
- $\mathbb{Q}/\mathbb{Z}$ e $\mathbb{Z}(p^\infty)$ sono divisibili, quindi iniettivi. Sono gruppi di torsione, quindi non sono piatti e non sono finitamente generati.

Un gruppo finitamente generato non nullo $A$ non è mai divisibile. Per il @cor:snf-abelian-groups, $A \cong \mathbb{Z}^r \oplus T$ con $T$ finito. Se $r > 0$, allora $A$ ha un'applicazione suriettiva su $\mathbb{Z}$, e un quoziente di un gruppo divisibile è divisibile (@exr:injf-quotient-divisible). Se $r = 0$, allora $A$ è finito. Quindi nessun gruppo abeliano finitamente generato non nullo è iniettivo.
