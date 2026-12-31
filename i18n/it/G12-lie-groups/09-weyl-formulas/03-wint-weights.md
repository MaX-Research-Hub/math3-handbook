---
title: Pesi e reticoli
source: content/G12-lie-groups/09-weyl-formulas/03-wint-weights.md
source_hash: "71698d67"
translator: agent
reviewed_by: ""
---

Le rappresentazioni irriducibili di un toro $T$ sono gli $e^\lambda$ con $\lambda \in X^*(T)$. Ora restringiamo una rappresentazione di $G$ a $T$ e osserviamo quali pesi compaiono.

## Due reticoli del toro

::: definition def:wint-cocharacter-lattice (Reticolo dei cocaratteri)
Il **reticolo dei cocaratteri** di $T$ è $X_*(T) = \{H \in i\mathfrak{t} : \exp(2\pi iH) = e\}$.
:::

::: lean def:wint-cocharacter-lattice
:::

::: definition def:wint-integral-weights (Pesi interi)
Un **peso analiticamente intero** di $T$ è un elemento di
$$ X^*(T) = \{\lambda \in i\mathfrak{t}^* : \lambda(H) \in \mathbb{Z} \text{ per ogni } H \in X_*(T)\} . $$ {#eq:wint-integral}
È dominante se $\lambda(\alpha^\vee) \ge 0$ per ogni $\alpha \in \Phi^+$.
:::

::: lean def:wint-integral-weights
:::

Questi sono i reticoli dell'@eq:mtor-lattices, e tutti e due hanno rango $\dim T$. In A9 un peso è intero se i suoi valori sulle coradici sono interi. Scrivi
$$ P = \{\lambda \in i\mathfrak{t}^* : \lambda(\alpha^\vee) \in \mathbb{Z} \text{ per ogni } \alpha \in \Phi\} . $$ {#eq:wint-algebraic}
Se $G$ è semisemplice, questo è il [[weight-lattice|reticolo dei pesi]] di A9. Dipende solo dall'algebra di Lie. Il reticolo $X^*(T)$ dipende dal gruppo.

::: proposition prop:wint-lattices (Tre reticoli) {lean="none: the statement uses the roots of a compact Lie group, which this library has not defined yet"}
Sia $G$ semisemplice. Allora $\mathbb{Z}\Phi \subseteq X^*(T) \subseteq P$, tutti e tre sono reticoli in $i\mathfrak{t}^*$ di rango $\dim T$, e ognuno ha indice finito nel successivo.
:::

::: proof
Le radici sono pesi della rappresentazione $\operatorname{Ad}$, quindi $\Phi \subset X^*(T)$. Le coradici stanno in $X_*(T)$ per il @thm:mtor-su2-root. Quindi su queste i valori di $\lambda \in X^*(T)$ sono interi, e $\lambda \in P$.

Poiché $G$ è semisemplice, $\mathfrak{z} = 0$, e la base $\alpha_1, \dots, \alpha_\ell$ è una base di $i\mathfrak{t}^*$ (@prop:mtor-roots-a9). Quindi $\mathbb{Z}\Phi$ è un reticolo di rango $\ell = \dim T$. Con le riflessioni negli specchi delle $\alpha_i$ ottieni ogni radice dalla base (@thm:wgrp-generated), e $s_i\beta = \beta - \beta(\alpha_i^\vee)\alpha_i$. Le coradici $\alpha_1^\vee, \dots, \alpha_\ell^\vee$ formano una base di $i\mathfrak{t}$. Quindi i $\lambda$ con valori interi su queste formano un reticolo di rango $\ell$, e $P$ ne fa parte. Quindi $P$ è un reticolo, e un sottogruppo di $P$ con lo stesso rango ha indice finito in $P$.
:::

Se $G$ ha un centro di dimensione positiva, allora le due inclusioni valgono ancora, ma $\mathbb{Z}\Phi$ ha rango minore e $P$ non è un reticolo. Per $U(n)$ le radici generano solo uno spazio di dimensione $n - 1$. I multipli $c(\theta_1 + \dots + \theta_n)$ con $c$ reale stanno tutti in $P$. Il reticolo $X^*(T)$ è formato dai $\lambda = \lambda_1\theta_1 + \dots + \lambda_n\theta_n$ con $\lambda_j$ interi, e $\lambda$ è dominante esattamente quando $\lambda_1 \ge \dots \ge \lambda_n$. Gli elementi possono essere negativi. Scrivi anche $\lambda = (\lambda_1, \dots, \lambda_n)$.

::: example ex:wint-lattices (Rango uno e rango due)
*$SU(2)$ e $SO(3)$.* Tutti e due i gruppi hanno una coppia di radici $\pm\alpha$, e $P = \mathbb{Z}\frac\alpha2$. Per $SU(2)$ la coradice $\operatorname{diag}(1, -1)$ è una base di $X_*(T)$, quindi $X^*(T) = P$. Per $SO(3)$ la coradice è il doppio di una base, quindi $X^*(T) = \mathbb{Z}\alpha$. Qui $\rho = \frac\alpha2$, e per $SO(3)$ *non* sta in $X^*(T)$.

*$SU(3)$.* Le coradici $\operatorname{diag}(1, -1, 0)$ e $\operatorname{diag}(0, 1, -1)$ formano una base di $X_*(T)$, quindi $X^*(T) = P$. I [[fundamental-weight|pesi fondamentali]] sono $\omega_1 = \theta_1$ e $\omega_2 = \theta_1 + \theta_2$. I pesi dominanti sono gli $a\omega_1 + b\omega_2$ con interi $a, b \ge 0$, e $\rho = \omega_1 + \omega_2 = \alpha_1 + \alpha_2$. Il peso $a\omega_1 + b\omega_2$ sta in $\mathbb{Z}\Phi$ esattamente quando $a - b$ è divisibile per $3$ (@fig:wint-lattices).
:::

::: figure fig:wint-lattices {fig=g12-wint-lattices width=0.75}
I pesi di $SU(3)$. I punti grandi sono i punti del reticolo delle radici $\mathbb{Z}\Phi$, e quelli piccoli sono gli altri punti di $P = X^*(T)$. Il cono ombreggiato contiene i pesi dominanti, che partono da $0$, $\omega_1$ e $\omega_2$. Le frecce sono le radici $\alpha_1$ e $\alpha_2$.
:::

## I pesi di una rappresentazione

Sia $V$ una rappresentazione di $G$. Gli elementi di $T$ agiscono come operatori unitari che commutano tra loro, quindi $V$ è la somma ortogonale degli spazi
$$ V_\mu = \{v \in V : tv = e^\mu(t)v \text{ per ogni } t \in T\} , \qquad \mu \in X^*(T) . $$ {#eq:wint-weight-spaces}
I $\mu$ con $V_\mu \ne 0$ sono i pesi di $V$, e $\dim V_\mu$ è la molteplicità di $\mu$. Quindi su $T$ il carattere è una somma finita con coefficienti interi,
$$ \chi_V|_T = \sum_{\mu} (\dim V_\mu)\, e^\mu , \qquad \dim V_{w\mu} = \dim V_\mu \;\; \text{per } w \in W . $$ {#eq:wint-character-sum}
Per la seconda uguaglianza sia $w = nT$. Allora $nV_\mu = V_{w\mu}$, perché $tnv = n(n^{-1}tn)v = e^\mu(w^{-1}t)nv = e^{w\mu}(t)nv$.

Per il @thm:mtor-conjugacy il carattere è noto su $G$ quando lo è su $T$. Quindi per il @cor:pewe-characters i pesi di $V$ con le loro molteplicità determinano $V$ a meno di isomorfismo. I pesi di $\mathbb{C}^n$ rispetto a $U(n)$ sono $\theta_1, \dots, \theta_n$. I pesi di $\mathfrak{g}_{\mathbb{C}}$ rispetto a $\operatorname{Ad}$ sono le radici, ognuna una volta, e $0$ con molteplicità $\dim T$.

## L'ordine

Per $\mu, \lambda \in i\mathfrak{t}^*$ scriviamo $\mu \le \lambda$ se $\lambda - \mu = k_1\alpha_1 + \dots + k_\ell\alpha_\ell$ con interi $k_i \ge 0$. Questo è l'ordine parziale di A9. Per i pesi $\mu, \lambda \in X^*(T)$ di $U(n)$ questo significa che le somme di tutti gli elementi coincidono, e che $\mu_1 + \dots + \mu_j \le \lambda_1 + \dots + \lambda_j$ per ogni $j$. Se $G$ è un toro, allora $\mu \le \lambda$ solo se $\mu = \lambda$.

::: lemma lem:wint-dominant (Pesi dominanti e orbite) {lean="none: the statement uses dominant weights, which this library has not defined yet"}
1. Ogni orbita di $W$ in $X^*(T)$ contiene esattamente un peso dominante.
2. Se $\lambda \in X^*(T)$ è dominante, allora $w\lambda \le \lambda$ per ogni $w \in W$.
3. $\lambda \in X^*(T)$ è dominante esattamente quando $(\lambda + \rho)(\alpha_i^\vee) > 0$ per ogni $i$. In tal caso i $w(\lambda + \rho)$ con $w \in W$ sono $|W|$ punti distinti.
:::

::: proof
*Parte 1.* Il prodotto scalare dell'@eq:mtor-form identifica $i\mathfrak{t}^*$ con $i\mathfrak{t}$. Manda $\lambda$ in un punto di $\overline{C}$ esattamente quando $\lambda$ è dominante. Ogni orbita di $W$ in $i\mathfrak{t}$ incontra $\overline{C}$ in un punto (@prop:wgrp-fundamental-domain).

*Parte 2.* Sia $\mu$ nell'orbita di $\lambda$, e sia $\mu'$ un elemento massimale dell'orbita con $\mu \le \mu'$. Per ogni $i$ il numero $\mu'(\alpha_i^\vee)$ è un intero, e $s_i\mu' = \mu' - \mu'(\alpha_i^\vee)\alpha_i$. Se l'intero fosse negativo, allora $s_i\mu' > \mu'$, contro la scelta di $\mu'$. Quindi $\mu'$ è dominante. Per la parte 1, $\mu' = \lambda$.

*Parte 3.* Vale $\rho(\alpha_i^\vee) = 1$ per la dimostrazione del @lem:wint-denominator, e $\lambda(\alpha_i^\vee)$ è un intero. Ogni coradice positiva è una somma di coradici semplici, quindi basta guardare gli $\alpha_i^\vee$. Quindi $\lambda(\alpha_i^\vee) \ge 0$ equivale a $(\lambda + \rho)(\alpha_i^\vee) > 0$. Un punto così corrisponde a un punto della camera $C$, e solo $w = e$ lo fissa.
:::

::: check chk:wint-weights
1. Trova i pesi di $S^2\mathbb{C}^3$ rispetto a $U(3)$. Quale è il massimo nell'ordine?.
2. Il peso $\rho$ sta in $X^*(T)$ per $U(2)$? E per $U(3)$?
3. Quali $a\omega_1 + b\omega_2$ hanno la proprietà che $e^{a\omega_1 + b\omega_2}$ vale $1$ sul centro di $SU(3)$?
:::
