---
title: Riepilogo
source: content/A9-lie-algebras/09-dynkin-classification/summary.md
source_hash: "6aa488c2"
translator: agent
reviewed_by: ""
---

- La matrice di Cartan di una base ha elementi $c_{ij} = \langle\alpha_i, \alpha_j\rangle$ (@def:dynk-cartan-matrix). Determina il sistema di radici a meno di isomorfismi (@thm:dynk-cartan-determines) e i suoi minori principali sono positivi (@prop:dynk-det).
- Il grafo di Coxeter ha $c_{ij}c_{ji}$ archi tra $i$ e $j$. Il diagramma di Dynkin aggiunge frecce verso le radici più corte e contiene le stesse informazioni della matrice (@def:dynk-diagram). È connesso esattamente quando il sistema di radici è irriducibile (@prop:dynk-connected).
- I vettori unitari di una base formano un insieme ammissibile. Il suo grafo non ha cicli e ha al più tre archi in un vertice, e le catene possono essere ridotte (@lem:dynk-admissible-rules).
- I diagrammi di Dynkin connessi sono $A_n$, $B_n$, $C_n$, $D_n$, $E_6$, $E_7$, $E_8$, $F_4$ e $G_2$ (@thm:dynk-diagrams). Gli alberi con tre rami soddisfano $1/p + 1/q + 1/r > 1$.
- Ciascuno di essi appartiene a uno e un solo sistema di radici irriducibile a meno di isomorfismi (@thm:dynk-root-systems). $F_4$, $E_8$, $E_7$ ed $E_6$ hanno rispettivamente $48$, $240$, $126$ e $72$ radici (@prop:dynk-exceptional-roots).
- Un sistema di radici irriducibile ha una sola radice massima, e la si raggiunge da ogni radice positiva aggiungendo radici semplici (@prop:dynk-highest).
- Le relazioni di Serre valgono in ogni algebra di Lie semisemplice (@prop:dynk-serre-hold). Il teorema di Serre, enunciato senza dimostrazione, afferma che esse definiscono un'algebra semisemplice con il sistema di radici dato (@thm:dynk-serre).
- Algebre semisemplice con sistemi di radici isomorfi sono isomorfe (@thm:dynk-isomorphism).
- Le algebre di Lie semplici su $\mathbb{C}$ sono le quattro serie classiche e cinque algebre eccezionali di dimensioni $14$, $52$, $78$, $133$ e $248$ (@thm:dynk-classification).
- I diagrammi A, D ed E classificano anche i quiver con un numero finito di rappresentazioni indecomponibili (@prop:dynk-gabriel), e la piegatura dà gli altri tipi.

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $C = (c_{ij})$ | la matrice di Cartan, con l'accoppiamento di $\alpha_i$ e $\alpha_j$ nella posizione $(i, j)$ | @sec:dynk-cartan-matrix |
| $T_{p,q,r}$ | l'albero con tre rami di $p$, $q$ e $r$ vertici che condividono un vertice | @sec:dynk-classification-diagrams |
| $E_6$, $E_7$, $E_8$, $F_4$ | i sistemi di radici eccezionali oltre a $G_2$, e i loro diagrammi | @sec:dynk-construction |
| $\theta$ | la radice massima | @sec:dynk-construction |
| $e_i$, $f_i$, $h_i$ | i generatori che appartengono alla radice semplice $\alpha_i$ | @sec:dynk-isomorphism |
| $L(C)$ | l'algebra di Lie con le relazioni di Serre di $C$ | @sec:dynk-isomorphism |
| $\mathfrak{e}_6$, $\mathfrak{e}_7$, $\mathfrak{e}_8$, $\mathfrak{f}_4$, $\mathfrak{g}_2$ | le algebre di Lie eccezionali | @sec:dynk-classification |
| $N$ | il numero di radici positive | @sec:dynk-classification |
| $q(d)$ | la forma quadratica di un quiver | @sec:dynk-ade |
