---
title: Un rango che salta
source: content/G13-schemes/08-quasi-coherent-sheaves/01-qcoh-opening.md
source_hash: "9308f676"
translator: agent
reviewed_by: ""
---

## L'ideale di un punto

Sia $k$ un campo, $A = k[x, y]$ e $\mathfrak{a} = (x, y)$. Consideriamo il modulo $\mathfrak{a}$ vicino a un punto $P \in \operatorname{Spec} A$. «Vicino a $P$» significa: dopo aver invertito le funzioni $f$ con $f(P) \ne 0$. Nel limite si ottiene il modulo $\mathfrak{a}_{\mathfrak{p}}$ sull'anello locale $A_{\mathfrak{p}}$, dove $\mathfrak{p}$ è l'ideale primo di $P$.

Per il lemma di Nakayama (@prop:lclz-generators) il numero minimo di generatori di $\mathfrak{a}_{\mathfrak{p}}$ è la dimensione di uno spazio vettoriale:
$$ \dim_{\kappa(P)} \mathfrak{a} \otimes_A \kappa(P) = \dim_{\kappa(P)} \mathfrak{a}_{\mathfrak{p}} / \mathfrak{p}\mathfrak{a}_{\mathfrak{p}} . $$ {#eq:qcoh-opening-fibre}
Calcoliamola. I due generatori danno un'applicazione suriettiva $A^2 \to \mathfrak{a}$ con $(a, b) \mapsto ax + by$. Se $ax + by = 0$, allora $y$ divide $a$, perché $x$ e $y$ sono coprimi. Quindi $(a, b) = c\,(y, -x)$ per un $c \in A$. Abbiamo trovato una successione esatta
$$ A \xrightarrow{\ \binom{y}{-x}\ } A^2 \longrightarrow \mathfrak{a} \longrightarrow 0 . $$ {#eq:qcoh-opening-presentation}
Il prodotto tensoriale con $\kappa(P)$ è right esatto (@thm:tnsm-right-exact). Quindi $\mathfrak{a} \otimes \kappa(P)$ è il conucleo della matrice $\binom{y(P)}{-x(P)}$. La matrice ha rango $1$ se una delle suoi elementi non è $0$. Ha rango $0$ esattamente nell'origine. Quindi la dimensione nell'@eq:qcoh-opening-fibre è $1$ fuori dall'origine e $2$ nell'origine, come nella @fig:qcoh-opening.

Che cosa succede attorno all'origine? Fuori da essa, $\mathfrak{a}$ assomiglia all'anello: su $D(x)$ si ha $\mathfrak{a}_x = A_x$, con generatore $x$, e su $D(y)$ l'elemento $y$ genera. Ma nessun intorno dell'origine ha un generatore. Un generatore di $\mathfrak{a}_f$, per un qualche $f$ con $f(0, 0) \ne 0$, darebbe una fibra di dimensione al più $1$ nell'origine.

::: pitfall pit:qcoh-restriction
Lo spazio vettoriale $\mathfrak{a} \otimes \kappa(P)$ non è l'immagine di $\mathfrak{a}$ in $\kappa(P)$. Tutti gli elementi di $\mathfrak{a}$ si annullano nell'origine, quindi questa immagine è $0$. Ma $\mathfrak{a} \otimes \kappa(0) = \mathfrak{a}/\mathfrak{a}^2$ ha base $x, y$. La fibra appartiene al modulo $\mathfrak{a}$, e non conosce l'inclusione $\mathfrak{a} \subset A$.
:::

Allo stesso modo ogni modulo $M$ su un anello ha una fibra $M \otimes \kappa(\mathfrak{p})$ in ogni primo $\mathfrak{p}$. Se la dimensione non salta, ci si aspetta una famiglia di spazi vettoriali che assomiglia a un prodotto vicino a ogni punto. Sugli schemi ridotti questo vale per i moduli di tipo finito (@thm:qcoh-constant-rank). Per dire questo per uno schema che non è affine, serve prima il fascio.

::: check chk:qcoh-opening
1. Trova la dimensione delle fibre dell'ideale $(x, y^2)$ di $k[x, y]$ in tutti i punti del piano.
2. Trova la dimensione delle fibre dell'ideale $(x, xy)$ di $k[x, y]$.
3. Da un $\mathbb{Z}$-modulo di tipo finito la cui fibra abbia dimensione $3$ in $(2)$, dimensione $1$ in $(5)$ e dimensione $1$ in tutti gli altri punti.
4. Sia $\mathfrak{a} \ne 0$ un ideale di un dominio. Qual è la dimensione della sua fibra nel punto generico?
:::
