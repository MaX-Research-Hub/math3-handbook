---
title: Riepilogo
source: content/A7-commutative-algebra/06-nullstellensatz/summary.md
source_hash: "eb38886a"
translator: agent
reviewed_by: ""
---

- Un campo che è un'algebra affine su $k$ è un'estensione finita di $k$ (@thm:nlst-zariski). Quindi, tra algebre affini, la controimmagine di un ideale massimale è massimale (@prop:nlst-residue-fields).
- Su un campo algebricamente chiuso gli ideali massimali di $k[x_1, \dots, x_n]$ sono gli ideali $\mathfrak{m}_a$, e un sistema senza zeri ha un certificato $1 = \sum g_i f_i$ (@thm:nlst-weak). Su un campo qualsiasi gli zeri stanno in $\overline{k}^n$, mentre il certificato ha i coefficienti in $k$ (@cor:nlst-any-field).
- $f \in \operatorname{rad}(J)$ esattamente quando $1 \in (J, 1 - tf)$, per il trucco di Rabinowitsch (@lem:nlst-rabinowitsch). Quindi $I(V(J)) = \operatorname{rad}(J)$ su un campo algebricamente chiuso (@thm:nlst-strong).
- Gli ideali radicali corrispondono alle varietà affini, gli ideali primi alle varietà irriducibili e gli ideali massimali ai punti (@prop:nlst-varieties).
- Ogni algebra affine $A \neq 0$ è finita su un anello di polinomi $k[y_1, \dots, y_d]$ (@prop:nlst-finite-field-normalization). Per $k$ infinito gli $y_j$ possono essere combinazioni lineari dei generatori (@thm:nlst-noether-normalization).
- La dimensione di un dominio affine è il grado di trascendenza del suo campo delle frazioni, e tutte le catene massimali di primi hanno questa lunghezza (@thm:nlst-dimension). In particolare $\dim k[x_1, \dots, x_n] = n$ (@cor:nlst-polynomial-dimension).
- In un dominio affine $\operatorname{ht}\mathfrak{p} + \dim A/\mathfrak{p} = \dim A$ (@prop:nlst-catenary).
- In un anello di Jacobson ogni primo è intersezione di ideali massimali. Un'algebra finitamente generata su un anello di Jacobson è un anello di Jacobson (@prop:nlst-jacobson), e i campi residui di $\mathbb{Z}[x_1, \dots, x_n]$ sono finiti (@prop:nlst-z-residue).
- Per $n \geq 2$ e polinomi di grado al più $d$ in $n$ variabili senza zeri comuni in $\overline{k}^n$ esiste un certificato con $\deg(g_i f_i) \leq \max(3, d)^n$ (@eq:nlst-kollar). Possono essere necessari gradi dell'ordine di $d^n$ (@ex:nlst-degree, @exr:nlst-degree-three).

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $V(J)$ | gli zeri comuni in $k^n$ dei polinomi in $J$ | @sec:nlst-opening |
| $k[a_1, \dots, a_n]$ | l'algebra affine su $k$ generata da $a_1, \dots, a_n$ | @sec:nlst-zariski |
| $\mathfrak{m}_a$ | l'ideale massimale $(x_1 - a_1, \dots, x_n - a_n)$ del punto $a$ | @sec:nlst-weak |
| $\overline{k}$ | una chiusura algebrica di $k$ | @sec:nlst-weak |
| $I(X)$ | l'ideale dei polinomi che si annullano su $X$ | @sec:nlst-strong |
| $k[X]$ | l'anello delle coordinate di una varietà affine $X$ | @sec:nlst-strong |
