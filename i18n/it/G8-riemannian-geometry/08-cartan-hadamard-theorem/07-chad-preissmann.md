---
title: Il teorema di Preissmann
source: content/G8-riemannian-geometry/08-cartan-hadamard-theorem/07-chad-preissmann.md
source_hash: "a71cadc5"
translator: agent
reviewed_by: ""
---

Il toro ha il gruppo $\mathbb{Z}^2$ e ha una metrica piatta. Una varietà compatta con gruppo $\mathbb{Z}^2$, o con un gruppo più grande che lo contiene, può avere una metrica con $K < 0$?

::: theorem thm:chad-preissmann (Preissmann)
Sia $M$ una varietà compatta e connessa con $K < 0$. Allora ogni sottogruppo abeliano di $\pi_1(M)$ con più di un elemento è ciclico infinito.
:::

Questo è il **teorema di Preissmann**. *Piano:* un elemento $\beta$ che commuta con $\alpha$ lascia invariante l'asse di $\alpha$. Poiché l'asse è unico, l'intero gruppo agisce su una sola retta.

::: proof
Sia $H$ il rivestimento universale e sia $\Gamma \cong \pi_1(M)$ il gruppo delle trasformazioni di rivestimento. Sia $A \subseteq \Gamma$ abeliano e sia $\alpha \in A$ con $\alpha \ne \mathrm{id}$. Per la @prop:chad-axis, 3, $\alpha$ ha un asse $c$, con $\alpha(c(t)) = c(t + \ell)$ e $\ell > 0$. Per il @cor:chad-one-axis è l'unico.

*Il gruppo lascia invariante l'asse.* Sia $\beta \in A$. Allora $\alpha(\beta(c(t))) = \beta(\alpha(c(t))) = \beta(c(t + \ell))$. Quindi $\beta \circ c$ è un asse di $\alpha$ e $\beta(c(\mathbb{R})) = c(\mathbb{R})$. Quindi $\beta(c(t)) = c(\pm t + b)$ per un numero $b$. Con il segno $-$ il punto $c(\frac{b}{2})$ sarebbe fisso, e allora $\beta = \mathrm{id}$, che ha il segno $+$. Quindi $\beta(c(t)) = c(t + b(\beta))$.

*Il gruppo è ciclico.* L'applicazione $b \colon A \to \mathbb{R}$ è un omomorfismo. È iniettiva, perché $b(\beta) = 0$ dà punti fissi. Il punto $c(0)$ ha una palla di un certo raggio $\varepsilon > 0$ che è disgiunta dalle sue immagini con tutti i $\beta \ne \mathrm{id}$. Quindi $|b(\beta)| \ge \varepsilon$ per questi $\beta$. Un sottogruppo di $\mathbb{R}$ con questa proprietà che non è $0$ è generato dal suo elemento positivo minimo. Quindi $A \cong \mathbb{Z}$.
:::

La @fig:chad-preissmann mostra due elementi che non commutano.

::: figure fig:chad-preissmann {fig=g8-chad-preissmann width=0.62}
Due trasformazioni di rivestimento $a$ e $b$ di $\mathbb{H}^2$ per la superficie di genere $2$. L'asse di $a$ è $c$, e l'asse di $bab^{-1}$ è $b(c)$. L'applicazione $b$ porta il punto $y$ di $c$ nel punto $by$ di $b(c)$. Se $a$ e $b$ commutassero, tutte e due le rette sarebbero l'asse di $a$. Le rette $c$ e $b(c)$ sono diverse, quindi $ab \ne ba$.
:::

::: corollary cor:chad-products (Tori e prodotti)
Queste varietà non hanno metriche con $K < 0$:

1. il toro $T^n$ per $n \ge 2$;
2. ogni prodotto $A \times B$ di varietà compatte e connesse di dimensione almeno $1$.
:::

::: proof
Per la parte 1, $\pi_1(T^n) \cong \mathbb{Z}^n$ (@cor:fgrp-torus, @prop:fgrp-product) è abeliano e non ciclico.

Per la parte 2, supponi che $A \times B$ abbia una metrica con $K < 0$. Il suo rivestimento universale $\tilde{A} \times \tilde{B}$ è diffeomorfo a $\mathbb{R}^m$, quindi è contraibile. Mostriamo che $\pi_1(A)$ non è banale. Altrimenti $\tilde{A} = A$ sarebbe una varietà compatta di dimensione $k \ge 1$. Per $q \in \tilde{B}$, la composizione $A \to A \times \tilde{B} \to A$ di $x \mapsto (x, q)$ e della proiezione è l'identità. Quindi l'identità di $H_k(A; \mathbb{Z}/2)$ si fattorizza attraverso $H_k(\mathbb{R}^m; \mathbb{Z}/2) = 0$. Ma $H_k(A; \mathbb{Z}/2) \cong \mathbb{Z}/2$ per il @thm:pdual-top-homology, e questa è una contraddizione. Allo stesso modo $\pi_1(B)$ non è banale.

Sia ora $\alpha \in \pi_1(A)$ e $\beta \in \pi_1(B)$ diversi da $1$. In $\pi_1(A \times B) = \pi_1(A) \times \pi_1(B)$ (@prop:fgrp-product) commutano. Per il @cor:chad-torsion-free hanno ordine infinito, quindi generano un gruppo $\mathbb{Z}^2$. È abeliano e non ciclico, in contraddizione con il @thm:chad-preissmann.
:::

::: example ex:chad-genus-two-product (Non positiva non significa negativa)
Sia $\Sigma$ una superficie orientabile chiusa di genere $2$ con una metrica con $K = -1$. La metrica prodotto su $\Sigma \times \Sigma$ ha $K \le 0$ (@exr:chad-product). Il gruppo contiene $\mathbb{Z}^2$, quindi nessuna metrica su questa varietà ha $K < 0$. Lo stesso vale per la bottiglia di Klein, che ha una metrica piatta: nell'@ex:chad-flat-manifolds gli elementi $\alpha^2$ e $\beta$ generano $\mathbb{Z}^2$.
:::

::: pitfall pit:chad-compact (La varietà deve essere compatta)
La metrica $dr^2 + e^{2r}(dx^2 + dy^2)$ su $\mathbb{R} \times T^2$ è completa e ha $K = -1$. Il suo gruppo è $\mathbb{Z}^2$. Il rivestimento universale è $\mathbb{H}^3$ e le trasformazioni di rivestimento sono le traslazioni $(x, y) \mapsto (x + k, y + l)$ del semispazio. Non hanno assi, come $z \mapsto z + 1$ nell'@ex:chad-plane-isometries.
:::

::: check chk:chad-preissmann
1. Perché $\pi_1$ di una varietà compatta $M$ di dimensione $n \ge 2$ con $K < 0$ non è abeliano? Usa l'@exr:chad-centre-trivial.
2. Quali passi della dimostrazione non valgono per il toro piatto?
3. $S^1 \times S^2$ ha una metrica con $K < 0$? Trova due ragioni.
:::
