---
title: "Collegamento: il teorema di Weyl in N10"
source: content/N8-fourier-analysis/04-series-at-work/08-fwrk-link-n10.md
source_hash: "c01057fb"
translator: agent
reviewed_by: ""
---

Questa sezione confronta la Sezione 4.4 con la dimostrazione ergodica di N10. Niente di quello che segue ne dipende.

## Equidistribuzione e rotazioni {#sec:fwrk-n10-link link=N10}

N10 chiama equidistribuita una successione in $[0, 1)$ quando ogni intervallo riceve la sua quota di termini (@def:erg-equidistributed). È la distribuzione uniforme modulo $1$ della @def:fwrk-uniform-distribution, applicata alle parti frazionarie. N10 enuncia il criterio di Weyl con le stesse tre condizioni (@thm:erg-weyl). Le sue dimostrazioni che (1) implica (2) e che (2) implica (3) sono quelle del @thm:fwrk-weyl-criterion. Il passo da (3) a (2) usa la densità dei polinomi trigonometrici, per il teorema di Stone-Weierstrass in N10 e per il teorema di Fejér qui.

Per i multipli $n\alpha$, N10 stima le somme geometriche dell'@eq:fwrk-geometric nello stesso modo (@eq:erg-rotation-sum). Considera inoltre $n\alpha$ come l'orbita di $0$ sotto la rotazione $R_\alpha(x) = x + \alpha$ modulo $1$, che per $\alpha$ irrazionale ha una sola misura invariante (@thm:erg-rotation). Questa ergodicità unica dà di più: le medie $\frac1N \sum_{n} \varphi(x + n\alpha)$ tendono a $\int_0^1 \varphi$ uniformemente rispetto al punto iniziale $x$, per ogni $\varphi$ continua di periodo $1$.

N10 misura anche la rapidità con cui i conteggi si avvicinano ai loro limiti, con la discrepanza a stella $D_N^*$ (@alg:erg-discrepancy). Per $n\sqrt2$, $n = 1, \dots, 1000$, vale $0.0016944$. Le somme nella condizione (3) del criterio permettono di stimarla. La disuguaglianza di Erdős e Turán maggiora $D_N^*$ con una media pesata di queste somme per $1 \le k \le K$, più un termine dell'ordine di $1/K$ [@kuipers1974, Capitolo 2]. Quindi le somme geometriche dell'@eq:fwrk-geometric danno stime della rapidità, che dipendono da quanto bene le frazioni approssimano $\alpha$.
