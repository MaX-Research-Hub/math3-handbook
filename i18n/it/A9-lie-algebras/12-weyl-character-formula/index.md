---
title: La formula dei caratteri di Weyl
source: content/A9-lie-algebras/12-weyl-character-formula/index.md
source_hash: "f33f790b"
translator: agent
reviewed_by: ""
---

Il Capitolo 11 ha dato un nome a ogni modulo irriducibile di dimensione finita, il suo peso massimo. Non ha detto quanto è grande il modulo. La @fig:wchf-opening mostra le dimensioni per $\mathfrak{sl}_3$.

::: figure fig:wchf-opening {fig=a9-wchf-opening width=0.8}
La dimensione del modulo irriducibile $L(a, b)$ di $\mathfrak{sl}_3$, scritta nel peso dominante $a\omega_1 + b\omega_2$. La figura mostra tutte le coppie con $a + b \leq 4$, e anche $(3, 3)$. Le due frecce sono i pesi fondamentali.
:::

I numeri $1, 3, 6, 8, 10, 15, 27, 64$ sono valori di un polinomio in $a$ e $b$. Questo capitolo dimostra una formula di questo tipo per ogni algebra di Lie semisemplice. Deriva da un risultato più forte. Le molteplicità di tutti i pesi di $L(\lambda)$ sono i coefficienti di un quoziente di due somme sul gruppo di Weyl. Il denominatore è lo stesso per ogni $\lambda$, ed è anche un prodotto sulle radici positive.

## Obiettivi

Dopo questo capitolo saprai:

- scrivere il carattere di un modulo come elemento di un anello, e calcolare con somme e prodotti tensoriali;
- determinare il vettore di Weyl e dimostrare l'identità del denominatore;
- descrivere come agisce il centro dell'algebra inviluppante su un modulo di peso massimo;
- calcolare le molteplicità dall'alto verso il basso con la formula di Freudenthal;
- dimostrare la formula dei caratteri di Weyl con l'elemento di Casimir;
- calcolare la dimensione di ogni modulo irriducibile di dimensione finita;
- trovare singole molteplicità con la formula di Kostant, e decomporre prodotti tensoriali.

## Prerequisiti

Dal Capitolo 11 servono il [[weight-lattice|reticolo dei pesi]] $\Lambda$, i [[dominant-weight|pesi dominanti]] $\Lambda^+$, i [[verma-module|moduli di Verma]] $M(\lambda)$, i loro quozienti $L(\lambda)$ e la [[kostant-partition-function|funzione di partizione]] $p$. Il Capitolo 5 dà l'[[casimir-element|elemento di Casimir]] e il teorema di Weyl (@thm:ssla-weyl). Dal Capitolo 6 serve la forma su $H^*$, e dal Capitolo 8 l'azione del [[weyl-group|gruppo di Weyl]] $W$ sulle camere. Il Capitolo 10 dà l'[[universal-enveloping-algebra|algebra inviluppante]] $U(\mathfrak{g})$. Il Capitolo 2 fornisce i moduli $V(m)$ di $\mathfrak{sl}_2$. Da «Anelli» usiamo gli anelli di polinomi e il fatto che un prodotto di elementi non nulli in un [[integral-domain|dominio d'integrità]] non è $0$.

## Convenzioni

Manteniamo le convenzioni del Capitolo 11. Tutti gli spazi vettoriali sono su $\mathbb{C}$, e $\mathfrak{g} \neq 0$ è un'[[semisimple-lie-algebra|algebra di Lie semisemplice]] di dimensione finita. Fissiamo una sottoalgebra di Cartan $H$, le radici $\Phi$, una base $\Delta = \{\alpha_1, \dots, \alpha_\ell\}$ e le radici positive $\Phi^+$. Lo spazio reale generato dalle radici è $E$. Le riflessioni semplici sono $s_1, \dots, s_\ell$. Il reticolo delle radici $Q$ è l'insieme delle somme $\sum k_i\alpha_i$ con $k_i \in \mathbb{Z}$, e $Q^+$ è il sottoinsieme con tutti $k_i \geq 0$. Scriviamo $\mu \leq \lambda$ se $\lambda - \mu \in Q^+$, cioè se $\lambda - \mu$ è una somma di radici semplici (@eq:hwm-order).

La forma $(\,\cdot\,,\,\cdot\,)$ su $H^*$ deriva dalla forma di Killing (@eq:rtsp-form-dual). È definita positiva su $E$, e $W$ la conserva. Poniamo $\lvert v\rvert^2 = (v, v)$ per $v \in E$. Per una radice $\alpha$, $\langle\mu, \alpha\rangle = 2(\mu, \alpha)/(\alpha, \alpha) = \mu(h_\alpha)$.

Scriviamo $1$ per l'identità di $W$. Le radici semplici sono numerate come nel Capitolo 9, che segue Bourbaki. In rango due scriviamo $(a, b)$ per $a\omega_1 + b\omega_2$. Per $B_2$ la radice $\alpha_1$ è lunga, e per $G_2$ è corta.
