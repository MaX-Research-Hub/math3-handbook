---
title: La formula del carattere di Weyl
source: content/G12-lie-groups/09-weyl-formulas/04-wint-character.md
source_hash: "00ef4865"
translator: agent
reviewed_by: ""
---

Il carattere di $V_m$ sul toro di $SU(2)$ è $\frac{\sin(m+1)t}{\sin t}$. Sia il numeratore che il denominatore sono funzioni dispari di $t$: l'elemento $w \ne e$ di $W$ ne cambia il segno. Questo è lo schema per tutti i gruppi.

## Somme alternate

Per $\nu \in \rho + X^*(T)$ sia
$$ A_\nu = \sum_{w \in W} \det(w)\, e^{w\nu} . $$ {#eq:wint-alternating}
Se $\rho$ non sta in $X^*(T)$, allora $e^\nu$ non è una funzione su $T$. Consideriamo $e^\nu$ e $A_\nu$ come funzioni su $\mathfrak{t}$, con $e^\nu(H) = e^{\nu(H)}$. Ma per $\nu = \mu + \rho$ e $\nu' = \mu' + \rho$ con $\mu, \mu' \in X^*(T)$ le funzioni
$$ e^{-\rho}A_\nu = \sum_{w \in W} \det(w)\, e^{w\mu + (w\rho - \rho)} , \qquad A_\nu\overline{A_{\nu'}} = \sum_{w, w' \in W} \det(ww')\, e^{w\nu - w'\nu'} $$ {#eq:wint-descend}
contengono solo pesi in $X^*(T)$, perché $w\rho - \rho \in \mathbb{Z}\Phi$. Quindi sono funzioni su $T$. Per il @lem:wint-denominator
$$ e^{-\rho}A_\rho = \prod_{\alpha \in \Phi^+} (1 - e^{-\alpha}) , \qquad |A_\rho|^2 = J . $$ {#eq:wint-a-rho}
Quindi $A_\rho$ non è $0$ negli elementi regolari. Per $H \in \mathfrak{t}$ e $w \in W$ si ha $A_\nu(wH) = \det(w)A_\nu(H)$. Chiamiamo una funzione con questa proprietà *alternante*.

::: lemma lem:wint-alternating (Somme alternate ortogonali) {lean="none: the statement uses the alternating sums over the Weyl group, which this library has not defined yet"}
Siano $\nu, \nu' \in \rho + X^*(T)$ con valori positivi su tutti gli $\alpha_i^\vee$.

1. La media di $A_\nu\overline{A_{\nu'}}$ su $T$ è $|W|$ se $\nu = \nu'$, e $0$ altrimenti.
2. Sia $f = \sum_\kappa c_\kappa e^\kappa$ una somma finita su $\kappa \in \rho + X^*(T)$, e supponi che $f$ sia alternante. Allora $f = \sum_\nu c_\nu A_\nu$, dove $\nu$ varia tra gli elementi di $\rho + X^*(T)$ con valori positivi su tutti gli $\alpha_i^\vee$.
:::

::: proof
*Parte 1.* Nell'@eq:wint-descend la media di $e^{w\nu - w'\nu'}$ è $1$ se $w\nu = w'\nu'$ e $0$ altrimenti. Per il @lem:wint-dominant, $w\nu = w'\nu'$ vale solo per $\nu = \nu'$ e $w = w'$. (Le dimostrazioni lì valgono anche per i punti di $\rho + X^*(T)$.) Quindi per $\nu = \nu'$ la media è $\sum_w \det(w)^2 = |W|$.

*Parte 2.* I coefficienti $c_\kappa$ sono determinati da $f$: moltiplica per $e^{-\rho}$ e usa il fatto che pesi diversi sono funzioni ortogonali su $T$. Da $f(w^{-1}H) = \det(w)f(H)$ viene $c_{w^{-1}\kappa} = \det(w)c_\kappa$. Se $\kappa(\alpha^\vee) = 0$ per una radice $\alpha$, allora $s_\alpha\kappa = \kappa$, quindi $c_\kappa = -c_\kappa = 0$. Ogni altro $\kappa$ è della forma $w\nu$ per un opportuno $w$ e un opportuno $\nu$ come nel lemma, e allora $c_\kappa = \det(w)c_\nu$. La somma di questi termini su $w$ è $c_\nu A_\nu$.
:::

## La formula

::: theorem thm:wint-character-formula (Formula del carattere di Weyl) {lean="none: the proof needs the Weyl integration formula, which this library has not stated yet"}
Sia $V$ una rappresentazione irriducibile di un gruppo di Lie compatto e connesso $G$. Esiste esattamente un peso $\lambda$ di $V$ tale che $\mu \le \lambda$ per tutti i pesi $\mu$ di $V$. È dominante e ha molteplicità $1$. Sugli elementi regolari di $T$
$$ \chi_V = \frac{A_{\lambda + \rho}}{A_\rho} = \frac{\sum_{w \in W} \det(w)\, e^{w(\lambda + \rho)}}{\sum_{w \in W} \det(w)\, e^{w\rho}} . $$ {#eq:wint-character-formula}
:::

Chiamiamo $\lambda$ il [[highest-weight-module|peso massimo]] di $V$.

::: proof
*Un termine.* Poni $f = \chi_VA_\rho$. Per l'@eq:wint-character-sum questa è una somma finita di $e^\kappa$ con $\kappa \in \rho + X^*(T)$ e con coefficienti interi. Poiché $W$ lascia invariante $\chi_V$, la funzione $f$ è alternante. Quindi $f = \sum_\nu c_\nu A_\nu$ con interi $c_\nu$, come nel @lem:wint-alternating. Ora integriamo. La media di $|\chi_V|^2$ su $G$ è $1$ (@cor:pewe-characters), quindi per l'@eq:wint-class e l'@eq:wint-a-rho
$$ 1 = \frac{1}{|W|}\int_T |\chi_V|^2|A_\rho|^2 \, dt = \frac{1}{|W|}\int_T |f|^2 \, dt = \sum_\nu c_\nu^2 . $$ {#eq:wint-one-term}
Una somma di quadrati di interi è uguale a $1$ solo se uno di essi è $\pm1$ e tutti gli altri sono $0$. Quindi $f = \pm A_{\lambda + \rho}$ per un $\lambda \in X^*(T)$, e $\lambda$ è dominante per il @lem:wint-dominant.

*Il termine più alto.* Sia $\mu$ un peso di $V$ massimale nell'ordine. Un peso così è dominante: se $\mu(\alpha_i^\vee)$ fosse negativo, allora il peso $s_i\mu = \mu - \mu(\alpha_i^\vee)\alpha_i$ di $V$ sarebbe maggiore. Cerchiamo il coefficiente di $e^{\mu + \rho}$ in $f$. Un prodotto $e^\kappa e^{w\rho}$ dà questo termine se $\kappa = \mu + (\rho - w\rho)$. Per la dimostrazione del @lem:wint-dominant, con $\rho$ al posto di $\lambda$, si ha $\rho - w\rho \ge 0$. Quindi $\kappa \ge \mu$, cioè $\kappa = \mu$ e $w\rho = \rho$, che significa $w = e$. Il coefficiente è $\dim V_\mu > 0$. In $\pm A_{\lambda + \rho}$ l'unico termine $e^\nu$ con valori positivi $\nu(\alpha_i^\vee)$ è $\pm e^{\lambda + \rho}$. Quindi $\mu = \lambda$, il segno è $+$, e $\dim V_\lambda = 1$.

Quindi $V$ ha un solo peso massimale, cioè $\lambda$. Ogni peso di $V$ è minore o uguale a uno massimale, quindi è $\le \lambda$.
:::

Dove $A_\rho = 0$, il quoziente non ha significato. Lì $\chi_V$ è il limite del quoziente, oppure il valore della somma finita dell'@eq:wint-character-sum.

::: example ex:wint-characters (Tre caratteri)
*Toro.* Qui $A_\nu = e^\nu$, quindi $\chi_V = e^\lambda$.

*$SO(3)$.* I pesi dominanti sono $\lambda = l\alpha$ con $l \ge 0$, e $\rho = \frac\alpha2$. Con $e^\alpha = e^{i\theta}$ e dopo la moltiplicazione per $e^{-\rho}$
$$ \chi_V(R(\theta)) = \frac{e^{il\theta} - e^{-i(l+1)\theta}}{1 - e^{-i\theta}} = e^{il\theta} + e^{i(l-1)\theta} + \dots + e^{-il\theta} . $$
Questo è il carattere di dimensione $2l + 1$ nell'@eq:sutw-character-so3.

*$SU(3)$.* Sia $V$ l'algebra di Lie complessificata con $\operatorname{Ad}$. Ha dimensione $8$. Le sei radici hanno molteplicità $1$, e $0$ ha molteplicità $2$. Il peso più grande è $\lambda = \alpha_1 + \alpha_2 = \rho$, quindi il numeratore è $A_{2\rho}$. Il prodotto della somma a otto termini con i sei termini di $A_\rho$ ha $48$ termini, e $42$ di essi si cancellano. La @fig:wint-alternating mostra quello che resta.
:::

::: figure fig:wint-alternating {fig=g12-wint-alternating width=0.95}
Le due somme alternate per la rappresentazione di dimensione $8$ di $SU(3)$. A sinistra: i sei punti $w\rho$ di $A_\rho$ con i segni $\det(w)$. A destra: i sei punti $w(\lambda + \rho)$ di $A_{\lambda + \rho}$ con $\lambda = \rho$. Le rette sono gli specchi, e i puntini sono i pesi in $P$.
:::

Per l'@ex:mtor-su3-triangle le classi di $SU(3)$ corrispondono ai punti di un triangolo. La @fig:wint-character mostra i valori dello stesso carattere sul triangolo.

::: figure fig:wint-character {fig=g12-wint-character width=0.62}
Il carattere della rappresentazione di dimensione $8$ sul triangolo $T/W$ di $SU(3)$, con le curve su cui è costante. È $|\operatorname{tr} g|^2 - 1$. Quindi vale $8$ nei vertici, che sono gli elementi del centro, e $-1$ nel punto centrale, dove la traccia è $0$.
:::

::: check chk:wint-character
1. Scrivi $\chi_V$ per $SU(2)$ e $\lambda = m\frac\alpha2$ come quoziente e come somma.
2. Sia $V$ una qualsiasi rappresentazione di $G$, e sia $\chi_VA_\rho = \sum_\nu c_\nu A_\nu$ come nel @lem:wint-alternating. Quali sono i numeri $c_\nu$?
3. La funzione $e^{\theta_1} + e^{\theta_2} - 1$ sul toro di $U(2)$ è invariante rispetto a $W$. È il carattere di una rappresentazione?
:::
