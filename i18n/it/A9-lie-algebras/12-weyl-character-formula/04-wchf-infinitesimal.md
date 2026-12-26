---
title: Caratteri infinitesimali
source: content/A9-lie-algebras/12-weyl-character-formula/04-wchf-infinitesimal.md
source_hash: "e7ec6003"
translator: agent
reviewed_by: ""
---

L'elemento di Casimir commuta con $\mathfrak{g}$ e agisce su $V(m)$ come un numero. Ora consideriamo tutti gli elementi di $U(\mathfrak{g})$ che commutano con $\mathfrak{g}$.

## Il centro agisce per scalari

Sia $Z(\mathfrak{g})$ il centro dell'anello $U(\mathfrak{g})$, l'insieme dei $z$ tali che $zu = uz$ per ogni $u \in U(\mathfrak{g})$. Nel Capitolo 1 la stessa lettera indica il centro di un'algebra di Lie. Il centro dell'algebra di Lie $\mathfrak{g}$ qui è $0$, quindi non serve distinguere.

Poiché $\mathfrak{g}$ genera $U(\mathfrak{g})$, un elemento che commuta con ogni $x \in \mathfrak{g}$ appartiene a $Z(\mathfrak{g})$. La dimostrazione della @prop:ssla-casimir-commutes vale in $U(\mathfrak{g})$ con i prodotti $x_iy_i$ di $U(\mathfrak{g})$. Quindi l'elemento di Casimir di una forma simmetrica invariata non degenere è un elemento di $Z(\mathfrak{g})$.

::: proposition prop:wchf-center-scalar (Il centro su un modulo di peso massimo) {lean="none: needs the center of the enveloping algebra acting on highest weight modules; Mathlib does not have it"}
Sia $\lambda \in H^*$. Esiste un unico omomorfismo di algebre $\chi_\lambda : Z(\mathfrak{g}) \to \mathbb{C}$ tale che ogni $z \in Z(\mathfrak{g})$ agisca su ogni modulo di peso massimo di peso massimo $\lambda$ come il numero $\chi_\lambda(z)$.
:::

::: proof
Sia $z \in Z(\mathfrak{g})$ e sia $v_\lambda$ il generatore di $M(\lambda)$. Per $h \in H$ si ha $hzv_\lambda = zhv_\lambda = \lambda(h)zv_\lambda$. Quindi $zv_\lambda \in M(\lambda)_\lambda = \mathbb{C}v_\lambda$ (@thm:hwm-structure), e $zv_\lambda = \chi_\lambda(z)v_\lambda$ per un numero $\chi_\lambda(z)$. Per $u \in U(\mathfrak{g})$, $zuv_\lambda = uzv_\lambda = \chi_\lambda(z)uv_\lambda$. Quindi $z$ agisce su $M(\lambda)$ come $\chi_\lambda(z)$. Un modulo di peso massimo di peso massimo $\lambda$ è isomorfo a un quoziente di $M(\lambda)$ (@prop:hwm-verma-universal), quindi $z$ vi agisce come lo stesso numero. Il prodotto $zz'$ agisce come $\chi_\lambda(z)\chi_\lambda(z')$, e le somme e i multipli si comportano allo stesso modo. Quindi $\chi_\lambda$ è un omomorfismo. È unico, perché $M(\lambda) \neq 0$.
:::

::: definition def:wchf-infinitesimal (Carattere infinitesimale) {lean="none: needs highest weight modules and the center of the enveloping algebra, which Mathlib does not have"}
L'omomorfismo $\chi_\lambda : Z(\mathfrak{g}) \to \mathbb{C}$ della @prop:wchf-center-scalar è il **carattere infinitesimale** di $M(\lambda)$, di $L(\lambda)$ e di ogni altro modulo di peso massimo di peso massimo $\lambda$.
:::

Questo oggetto è diverso dal carattere formale. È una funzione sul centro e non determina le molteplicità.

I caratteri infinitesimali restringono le applicazioni tra moduli. Se esiste un omomorfismo non nullo $M(\mu) \to M(\lambda)$, allora $\chi_\mu = \chi_\lambda$. Infatti $z$ agisce sull'immagine con entrambi i numeri.

## Il caso di $\mathfrak{sl}_2$

::: example ex:wchf-sl2-infinitesimal (Due pesi con un carattere infinitesimale)
Sia $\mathfrak{g} = \mathfrak{sl}_2$ e indichiamo con $\lambda$ il numero $\lambda(h)$. Per la @prop:pbw-center-sl2, $Z(\mathfrak{g}) = \mathbb{C}[c]$ con $c = ef + fe + \tfrac12h^2$. Sul vettore $v_\lambda$ si ha $fev_\lambda = 0$ ed $efv_\lambda = \lambda v_\lambda$. Quindi
$$ \chi_\lambda(c) = \lambda + \tfrac12\lambda^2 = \tfrac12\lambda(\lambda + 2) = \tfrac12\bigl((\lambda + 1)^2 - 1\bigr) . $$ {#eq:wchf-sl2-scalar}
Poiché $\mathbb{C}[c]$ è generato da $c$, $\chi_\lambda = \chi_\mu$ se e solo se $(\lambda + 1)^2 = (\mu + 1)^2$. Quindi i pesi $\lambda$ e $-\lambda - 2$ hanno lo stesso carattere infinitesimale, e nessun altro peso lo ha.

Qui $\rho = 1$. I due pesi sono scambiati da $\lambda \mapsto s(\lambda + \rho) - \rho$, dove $s$ è la riflessione. Per un intero $m \geq 0$ il modulo $M(-m - 2)$ è il sottomodulo di $M(m)$ per cui si fa il quoziente per ottenere $V(m)$.
:::

L'elemento $c$ è l'elemento di Casimir della forma $\operatorname{tr}(xy)$ di $\mathbb{C}^2$. La forma di Killing di $\mathfrak{sl}_2$ è $4\operatorname{tr}(xy)$, quindi il suo elemento di Casimir è $\tfrac14c$, con valore $\tfrac18\lambda(\lambda + 2)$ (@ex:ssla-casimir-sl2). Nella sezione successiva usiamo la forma di Killing.

## Il teorema di Harish-Chandra

::: theorem thm:wchf-harish-chandra (Teorema di Harish-Chandra, senza dimostrazione) {lean="none: Mathlib has no theorem of Harish Chandra, and the book gives no proof"}
Sia $\mathfrak{g}$ un'algebra di Lie semisemplice di dimensione finita su $\mathbb{C}$ e siano $\lambda, \mu \in H^*$. Allora $\chi_\lambda = \chi_\mu$ esattamente quando
$$ \mu + \rho = w(\lambda + \rho) \quad \text{per un certo } w \in W . $$
:::

Questo è il **teorema di Harish-Chandra** [@harishchandra1951]. Una dimostrazione si trova in [@etingof2024, Teorema 14.1]. Il risultato completo dice di più: per ogni $z \in Z(\mathfrak{g})$ esiste una funzione polinomiale $f_z$ su $H^*$ invariante per $W$, tale che $\chi_\lambda(z) = f_z(\lambda + \rho)$ per ogni $\lambda$. L'applicazione $z \mapsto f_z$ è un isomorfismo di $Z(\mathfrak{g})$ sull'anello delle funzioni polinomiali invarianti per $W$. Per $\mathfrak{sl}_2$ le funzioni $\lambda \mapsto \chi_\lambda(z)$ sono i polinomi in $(\lambda + 1)^2$.

Non usiamo questo teorema in alcuna dimostrazione. Per la formula dei caratteri basta un elemento di $Z(\mathfrak{g})$, l'elemento di Casimir. Dà una condizione più debole del teorema, come mostra l'esempio successivo. L'@exr:wchf-linked dimostra un'implicazione del teorema.

::: example ex:wchf-casimir-weaker (L'elemento di Casimir non separa tutti i pesi)
Sia $\mathfrak{g} = \mathfrak{sl}_3$. I moduli $\mathbb{C}^3 = L(1, 0)$ e $(\mathbb{C}^3)^* = L(0, 1)$ sono duali, e l'elemento di Casimir ha lo stesso valore su entrambi. Infatti su $V^*$ agisce come la trasposta della sua azione su $V$ (si veda anche @eq:wchf-casimir-sl3). Ma $(1, 0) + \rho = (2, 1)$ e $(0, 1) + \rho = (1, 2)$ sono due punti diversi della camera fondamentale. Quindi non appartengono alla stessa orbita di $W$ (@prop:wgrp-fundamental-domain). Per il teorema di Harish-Chandra un certo elemento di $Z(\mathfrak{sl}_3)$ agisce sui due moduli con numeri diversi.
:::

::: check chk:wchf-infinitesimal
1. Per quali $\lambda \in \mathbb{C}$ il peso $\lambda$ non condivide il suo carattere infinitesimale con nessun altro peso di $\mathfrak{sl}_2$?
2. Siano $\mathfrak{g} = \mathfrak{sl}_3$ e $\lambda = 0$. Quanti pesi $\mu$ hanno $\chi_\mu = \chi_0$? Confronta con l'@ex:hwm-six.
:::
