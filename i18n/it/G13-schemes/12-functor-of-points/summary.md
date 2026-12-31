---
title: Riepilogo
source: content/G13-schemes/12-functor-of-points/summary.md
source_hash: "a55b1169"
translator: agent
reviewed_by: ""
---

- Uno schema $X$ è il funtore $T \mapsto X(T)$, e le applicazioni naturali tra questi funtori sono i morfismi. I punti a valori negli anelli bastano (@thm:fop-rings), mentre i punti nei campi non bastano (@pit:fop-fields).
- Il funtore di uno schema è un fascio di Zariski (@prop:fop-sheaf). Un fascio di Zariski con un ricoprimento per sottofuntori aperti rappresentabili proviene da uno schema (@thm:fop-representable).
- Un punto di $\mathbb{P}^n$ con valori in $T$ è un quoziente di $\mathcal{O}_T^{n + 1}$ che è un fibrato in rette. Un punto di $\operatorname{Gr}(r, n)$ con valori in $T$ è un sottofascio di $\mathcal{O}_T^n$ che è localmente un addendo diretto di rango $r$. La grassmanniana è liscia e propria su $\mathbb{Z}$, di dimensione relativa $r(n - r)$ (@thm:fop-grassmannian).
- I vettori tangenti sono punti su $k[\varepsilon]$. Per uno schema formano il duale di $\mathfrak{m}/\mathfrak{m}^2$ (@prop:fop-tangent), e per la grassmanniana lo spazio $\operatorname{Hom}_k(W, V/W)$ (@prop:fop-tangent-grassmannian).
- Uno schema in gruppi ha un gruppo $G(T)$ per ogni $T$ (@def:fop-group-scheme). In caratteristica $p$ gli schemi $\mu_p$ e $\alpha_p$ hanno un solo punto e non sono lisci. In caratteristica $0$ questo non accade (@thm:fop-cartier).
- Le famiglie di $n$ punti su una retta sono i polinomi monici di grado $n$ (@prop:fop-points-on-line). I sottoschemi chiusi degli schemi proiettivi hanno uno schema di Hilbert (@thm:fop-hilbert). Il funtore $T \mapsto \operatorname{Pic}(X_T)$ non è un fascio (@prop:fop-pic).
- Uno spazio dei moduli fine porta una famiglia universale. Gli automorfismi degli oggetti possono impedirne l'esistenza (@ex:fop-no-moduli).

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $h_X$ | il funtore $T \mapsto X(T)$ | @sec:fop-yoneda |
| $\operatorname{Gr}(r, n)$ | la grassmanniana su $\mathbb{Z}$ | @sec:fop-grassmannian |
| $p_I$ | la coordinata di Plücker relativa all'indice $I$ | @sec:fop-grassmannian |
| $\mathbb{P}(\mathcal{E})$ | il fibrato proiettivo dei quozienti invertibili di $\mathcal{E}$ | @sec:fop-grassmannian |
| $T_xF$ | lo spazio tangente del funtore $F$ in $x \in F(k)$ | @sec:fop-tangent |
| $\mathbb{G}_a$, $\mathbb{G}_m$ | lo schema in gruppi additivo e quello moltiplicativo | @sec:fop-groups |
| $\operatorname{GL}_n$ | lo schema in gruppi delle matrici invertibili | @sec:fop-groups |
| $\mu_n$ | lo schema delle radici $n$-esime dell'unità | @sec:fop-groups |
| $\alpha_p$ | il nucleo dell'applicazione di Frobenius di $\mathbb{G}_a$, dove $p = 0$ | @sec:fop-groups |
| $\operatorname{Hilb}^P$ | la parte dello schema di Hilbert con il polinomio $P$ | @sec:fop-moduli |
