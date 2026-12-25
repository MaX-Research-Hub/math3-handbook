---
title: Riepilogo
source: content/F2-logic/09-definability-theories/summary.md
source_hash: "d0c74aa1"
translator: agent
reviewed_by: ""
---

- Un insieme è definibile in una struttura quando una formula, con o senza parametri, individua i suoi elementi (@def:dfn-definable). Gli automorfismi che fissano i parametri mandano insiemi definibili in sé stessi (@thm:dfn-automorphism), e questo dimostra che alcuni insiemi non sono definibili.
- Una teoria è completa quando ha un modello e decide ogni enunciato (@def:dfn-complete-theory). $\operatorname{Th}(\mathfrak{A})$ è completa, e una teoria è completa esattamente quando i suoi modelli sono elementarmente equivalenti (@prop:dfn-complete-iff-equivalent).
- Due ordini lineari densi numerabili senza estremi sono isomorfi, mediante il metodo avanti e indietro (@thm:dfn-cantor).
- Una teoria in un linguaggio numerabile senza modelli finiti che è categorica in qualche cardinalità infinita è completa (@thm:dfn-vaught). Quindi $\mathrm{DLO}$, $\mathrm{ACF}_0$ e $\mathrm{ACF}_p$ sono complete.
- Il Duplicatore vince il gioco di Ehrenfeucht-Fraïssé a $n$ turni esattamente quando le strutture concordano sugli enunciati di rango dei quantificatori al massimo $n$, per un linguaggio relazionale finito (@thm:dfn-ef). Gli ordini lineari di cardinalità almeno $2^n - 1$ concordano fino al rango $n$, quindi la parità della cardinalità non è una proprietà del primo ordine (@prop:dfn-even-not-definable).
- $\mathrm{DLO}$ ha eliminazione dei quantificatori (@thm:dfn-dlo-qe), e un programma elimina i quantificatori uno alla volta (@alg:dfn-dlo-qe). I sottoinsiemi definibili di $(\mathbb{Q}, <)$ sono le unioni finite di punti e intervalli, e i sottoinsiemi definibili di $(\mathbb{N}, +)$ sono gli insiemi definitivamente periodici.
- Un'interpretazione definisce una copia di una struttura dentro un'altra (@def:dfn-interpretation) e traduce gli enunciati (@prop:dfn-interpretation-transfer), e questo trasferisce la decidibilità in un verso e l'indecidibilità nell'altro.
- La completezza di $\mathrm{ACF}_p$ e la compattezza danno il principio di Lefschetz (@lem:dfn-lefschetz). Da ciò segue che un'applicazione polinomiale iniettiva di $\mathbb{C}^n$ è suriettiva, perché lo stesso vale sui campi finiti (@prop:dfn-ax-grothendieck).
