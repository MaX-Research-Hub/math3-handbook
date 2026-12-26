---
title: Riepilogo
source: content/A6-modules/10-semisimple-modules/summary.md
source_hash: "b03b89b9"
translator: agent
reviewed_by: ""
---

- Un modulo è semplice quando non è $0$ e i suoi unici sottomoduli sono $0$ e se stesso (@def:ssm-simple-module). I moduli semplici sono gli $R/\mathfrak{m}$ con $\mathfrak{m}$ ideale sinistro massimale (@prop:ssm-simple-cyclic): $\mathbb{Z}/p$ su $\mathbb{Z}$, $k[x]/(p)$ su $k[x]$ e $D^n$ su $M_n(D)$ (@prop:ssm-matrix-simple). Ogni modulo ciclico non nullo ha un quoziente semplice (@cor:ssm-simple-quotient).
- Un'applicazione tra moduli semplici è $0$ oppure un isomorfismo, quindi l'anello degli endomorfismi di un modulo semplice è un anello a divisione (@thm:ssm-schur). Su un campo algebricamente chiuso, in dimensione finita, è il campo (@prop:ssm-schur-closed). Su $\mathbb{R}$ può essere $\mathbb{C}$.
- Un modulo è semisemplice quando è somma di sottomoduli semplici. Questo accade esattamente quando è somma diretta di sottomoduli semplici, ed esattamente quando ogni sottomodulo ha un complemento (@thm:ssm-equivalent). I sottomoduli, i quozienti e le somme dirette di moduli semisemplici sono semisemplici (@prop:ssm-sub-quotient).
- Il modulo $V_A$ di un operatore è semisemplice esattamente quando il polinomio minimo non ha fattori quadrati (@thm:ssm-operator). L'@alg:ssm-test lo stabilisce su $\mathbb{Q}$ con $\gcd(m_A, m_A')$. Un blocco di Jordan di dimensione almeno $2$ non è semisemplice.
- $k[C_n] \cong k[x]/(x^n - 1)$ è semisemplice esattamente quando $\operatorname{char} k \nmid n$. Su $\mathbb{Q}$ i suoi addendi semplici sono i campi $\mathbb{Q}[x]/(\Phi_d)$, $d \mid n$, di dimensione $\varphi(d)$ (@thm:ssm-cyclic-group, @alg:ssm-cyclic). $\mathbb{F}_2[C_2]$ ha tre sottomoduli e non è semisemplice (@prop:ssm-f2-c2).
- Un modulo semisemplice è la somma diretta delle sue componenti isotipiche (@prop:ssm-isotypic), e $\operatorname{End}(S_1^{n_1} \oplus \dots \oplus S_r^{n_r}) \cong \prod M_{n_i}(D_i)$ (@thm:ssm-end-isotypic). La molteplicità di $S$ è $\dim_D \operatorname{Hom}_R(S, M)$ (@prop:ssm-multiplicity). Il soccolo è il più grande sottomodulo semisemplice (@def:ssm-socle). Il soccolo di $\mathbb{Z}/n$ è ciclico di ordine pari al prodotto dei primi che dividono $n$ (@prop:ssm-socle-zn).
- Un anello è semisemplice quando è semisemplice come modulo sinistro su se stesso (@def:ssm-semisimple-ring). Allora ogni modulo è semisemplice e proiettivo (@thm:ssm-ring-modules), l'anello è una somma finita di ideali sinistri semplici e ha un numero finito di moduli semplici (@cor:ssm-ring-finite). Gli anelli di matrici su anelli a divisione e i loro prodotti finiti sono semisemplici (@prop:ssm-matrix-ring), mentre $\mathbb{Z}$ e $k[x]$ non lo sono.
