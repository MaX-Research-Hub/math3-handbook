---
title: La formula di Weyl per la dimensione
source: content/G12-lie-groups/09-weyl-formulas/06-wint-dimension.md
source_hash: "3e6a3452"
translator: agent
reviewed_by: ""
---

La dimensione di $V(\lambda)$ è $\chi_\lambda(e)$. Ma in $e$ il quoziente della formula del carattere è $\frac00$. Quindi ci avviciniamo a $e$ lungo una curva di elementi regolari.

::: corollary cor:wint-dimension (Formula di Weyl per la dimensione) {lean="none: the proof needs the Weyl character formula, which this library has not stated yet"}
Sia $\lambda \in X^*(T)$ dominante. Per ogni prodotto scalare su $i\mathfrak{t}^*$ che $W$ lascia invariante,
$$ d_{V(\lambda)} = \prod_{\alpha \in \Phi^+} \frac{(\lambda + \rho, \alpha)}{(\rho, \alpha)} = \prod_{\alpha \in \Phi^+} \frac{(\lambda + \rho)(\alpha^\vee)}{\rho(\alpha^\vee)} . $$ {#eq:wint-dimension}
:::

::: proof
I due prodotti coincidono, perché $\mu(\alpha^\vee) = 2(\mu, \alpha)/(\alpha, \alpha)$ per ogni $\mu \in i\mathfrak{t}^*$. (Per $s_\alpha\mu = \mu - \mu(\alpha^\vee)\alpha$ e poiché $s_\alpha$ lascia invariante il prodotto scalare, tutti e due i membri danno la stessa riflessione.) Per $\nu \in i\mathfrak{t}^*$ sia $H_\nu \in i\mathfrak{t}$ l'elemento tale che $\mu(H_\nu) = (\mu, \nu)$ per ogni $\mu$.

*Una simmetria.* Per $s$ reale e $\nu, \nu' \in \rho + X^*(T)$
$$ A_\nu(isH_{\nu'}) = \sum_{w \in W} \det(w)\, e^{is(w\nu, \nu')} = \sum_{w \in W} \det(w)\, e^{is(w\nu', \nu)} = A_{\nu'}(isH_\nu) . $$ {#eq:wint-swap}
Per il passaggio centrale usa $(w\nu, \nu') = (\nu, w^{-1}\nu')$, e scrivi $w$ al posto di $w^{-1}$.

*Il limite.* Avvicinati a $e$ lungo il gruppo a un parametro $s \mapsto \exp(isH_\rho)$. Per l'@eq:wint-swap con $\nu = \lambda + \rho$ e $\nu' = \rho$, e per l'@eq:wint-a-rho,
$$ A_{\lambda + \rho}(isH_\rho) = A_\rho(isH_{\lambda + \rho}) = \prod_{\alpha \in \Phi^+} \big( e^{is(\lambda + \rho, \alpha)/2} - e^{-is(\lambda + \rho, \alpha)/2} \big) = \prod_{\alpha \in \Phi^+} 2i\sin\frac{s(\lambda + \rho, \alpha)}{2} . $$
Per $\lambda = 0$ ottieni $A_\rho(isH_\rho)$. I numeri $(\rho, \alpha)$ sono positivi, quindi per $s > 0$ abbastanza piccolo nessun fattore di $A_\rho(isH_\rho)$ è $0$. Quindi
$$ \chi_\lambda(\exp(isH_\rho)) = \prod_{\alpha \in \Phi^+} \frac{\sin(s(\lambda + \rho, \alpha)/2)}{\sin(s(\rho, \alpha)/2)} . $$ {#eq:wint-principal}
Per $s \to 0$ il primo membro tende a $\chi_\lambda(e) = d_{V(\lambda)}$, e ogni fattore tende a $(\lambda + \rho, \alpha)/(\rho, \alpha)$.
:::

::: example ex:wint-dimensions (Quattro gruppi)
*$SU(3)$.* Le radici positive sono $\alpha_1$, $\alpha_2$ e $\alpha_1 + \alpha_2$, e la coradice dell'ultima è $\alpha_1^\vee + \alpha_2^\vee$. Quindi
$$ \dim V(a, b) = \tfrac12(a + 1)(b + 1)(a + b + 2) . $$ {#eq:wint-su3-dimension}

| Dimensione | $1$ | $3$ | $6$ | $8$ | $10$ | $15$ | $21$ | $24$ | $27$ |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| $(a, b)$ | $(0,0)$ | $(1,0)$ | $(2,0)$ | $(1,1)$ | $(3,0)$ | $(2,1)$, $(4,0)$ | $(5,0)$ | $(3,1)$ | $(2,2)$ |

Insieme a $(a, b)$ anche $(b, a)$ ha la dimensione nella tabella. Quindi ci sono quattro rappresentazioni di dimensione $15$.

*$U(n)$.* Per $\alpha = \theta_j - \theta_k$ si ha $\rho(\alpha^\vee) = k - j$, quindi
$$ d_{V(\lambda)} = \prod_{j < k} \frac{\lambda_j - \lambda_k + k - j}{k - j} . $$ {#eq:wint-un-dimension}

*$Sp(2)$.* Le radici positive sono $\theta_1 \pm \theta_2$, $2\theta_1$ e $2\theta_2$. Quindi $\rho = 2\theta_1 + \theta_2$, e per $\lambda = \lambda_1\theta_1 + \lambda_2\theta_2$ con $\lambda_1 \ge \lambda_2 \ge 0$ la dimensione è $\frac16(\lambda_1 - \lambda_2 + 1)(\lambda_1 + \lambda_2 + 3)(\lambda_1 + 2)(\lambda_2 + 1)$. Le dimensioni più piccole sono $1$, $4$, $5$, $10$, $14$, $16$ e $20$.

*$G_2$.* Sia $G$ un gruppo compatto connesso con sistema di radici $G_2$, e sia $\alpha_1$ la radice corta della base. Qui $\mathbb{Z}\Phi = P$, quindi esiste una rappresentazione per ogni $(a, b) = a\omega_1 + b\omega_2$. Le dimensioni cominciano con $1$, $7$, $14$, $27$, $64$, $77$ e $77$ (@fig:wint-g2).
:::

::: figure fig:wint-g2 {fig=g12-wint-g2 width=0.8}
I pesi dominanti di $G_2$ con le dimensioni delle rappresentazioni. Il cono ombreggiato è la camera chiusa. Ha angolo $30^\circ$. Le frecce sono le due radici della base.
:::

## Due dimostrazioni di una formula

A9 contiene la formula del carattere (@thm:wchf-character-formula) e la formula della dimensione (@thm:wchf-dimension) per un'algebra di Lie complessa semisemplice.

La dimostrazione in A9 è algebrica. Scrive il carattere di $L(\lambda)$ come combinazione di caratteri di moduli di Verma, che hanno dimensione infinita. L'elemento di Casimir e la simmetria rispetto a $W$ fissano i coefficienti. La dimostrazione non ha bisogno di gruppi, di integrali o di topologia. Costruisce anche $L(\lambda)$ per ogni $\lambda \in P$ dominante.

La dimostrazione qui è analisi su un gruppo compatto. Servono la misura di Haar, il grado dell'applicazione $q$ e, per l'esistenza di $V(\lambda)$, il teorema di Peter e Weyl. In cambio il passaggio centrale è di una sola riga: una somma di quadrati di interi è $1$. Il risultato vale anche per gruppi con centro di dimensione positiva, come $U(n)$. Dice anche quali pesi stanno nel gruppo. Ma non costruisce $V(\lambda)$.

Tutte e due le dimostrazioni usano l'identità del denominatore, che trasforma la somma alternata $A_\rho$ in un prodotto. Per un $G$ semisemplice i risultati coincidono, perché $V(\lambda)$ ha per derivata $L(\lambda)$.

::: check chk:wint-dimension
1. Dimostra che $d_{V(\rho)} = 2^N$ con $N = |\Phi^+|$, se $\rho \in X^*(T)$.
2. Calcola le dimensioni di $V(2, 1, 0)$ e $V(5, 4, 3)$ per $U(3)$.
3. Usa l'@eq:wint-principal per $SU(2)$. Quale formula ottieni?
:::
