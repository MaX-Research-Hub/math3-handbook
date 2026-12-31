---
title: Piani tangenti delle superfici regolari
source: content/G4-manifolds/02-tangent-spaces/08-tgt-link-g3.md
source_hash: "0463b92f"
translator: agent
reviewed_by: ""
---

G3 ha definito i piani tangenti e i differenziali per le superfici in $\mathbb{R}^3$, con le curve. Questa sezione mostra che coincidono con gli spazi tangenti e i differenziali di questo capitolo, attraverso l'inclusione della superficie in $\mathbb{R}^3$.

## Il piano tangente e il differenziale di G3 {#sec:tgt-link-g3-planes link=G3}

Sia $S$ una [[regular-surface|superficie regolare]]. Per la @prop:smf-regular-surface, è una varietà liscia di dimensione $2$ le cui carte sono le inverse delle sue parametrizzazioni. G3 chiama un vettore $\mathbf{w} \in \mathbb{R}^3$ tangente a $S$ in $\mathbf{p}$ quando è la velocità di una curva su $S$ passante per $\mathbf{p}$, e l'insieme di questi vettori è il [[tangent-plane-surface|piano tangente]] $T_{\mathbf{p}}S$ di G3 (@def:rsf-tangent-plane). Per il @thm:rsf-tangent-plane, è l'immagine $d\mathbf{x}_{\mathbf{q}}(\mathbb{R}^2)$ per una parametrizzazione $\mathbf{x}$ con $\mathbf{x}(\mathbf{q}) = \mathbf{p}$.

Le carte di $S$ soddisfano le condizioni della @prop:tgt-level-set. Una parametrizzazione $\mathbf{x}$ è liscia in $\mathbb{R}^3$, e la sua inversa è, vicino a ogni punto, la restrizione di una funzione liscia su un insieme aperto di $\mathbb{R}^3$, per il @lem:rsf-smooth-inverse di G3. Dopo aver ristretto le carte, la @prop:tgt-level-set si applica, e $d\iota_{\mathbf{p}}$ è un isomorfismo dello spazio tangente $T_{\mathbf{p}}S$ della @def:tgt-tangent-space sul piano tangente di G3. I vettori tangenti coordinati della carta $\mathbf{x}^{-1}$ vanno nei vettori $\mathbf{x}_u(\mathbf{q})$ e $\mathbf{x}_v(\mathbf{q})$, per l'@eq:tgt-coordinate-vector:
$$ d\iota_{\mathbf{p}}\Big( \frac{\partial}{\partial u}\Big|_{\mathbf{p}} \Big) = \mathbf{x}_u(\mathbf{q}) , \qquad d\iota_{\mathbf{p}}\Big( \frac{\partial}{\partial v}\Big|_{\mathbf{p}} \Big) = \mathbf{x}_v(\mathbf{q}) . $$

Ora sia $\boldsymbol{\varphi} \colon S_1 \to S_2$ un'[[smooth-map-of-surfaces|applicazione liscia tra superfici]] (@def:rsf-smooth-map). Nelle carte $\mathbf{x}^{-1}$ e $\mathbf{y}^{-1}$ il suo rappresentante locale è $\mathbf{y}^{-1} \circ \boldsymbol{\varphi} \circ \mathbf{x}$, quindi è un'applicazione liscia tra varietà nel senso della @def:tgt-smooth-map, e viceversa. G3 definisce il suo [[differential-of-map|differenziale]] mediante $d\boldsymbol{\varphi}_{\mathbf{p}}(\boldsymbol{\alpha}'(0)) = (\boldsymbol{\varphi} \circ \boldsymbol{\alpha})'(0)$ (@def:rsf-differential). Per la @prop:tgt-velocity-derivation, il differenziale della @def:tgt-differential obbedisce alla stessa regola. Quindi, con l'identificazione data da $d\iota$, i due differenziali sono la stessa applicazione lineare.

Il teorema della funzione inversa per le superfici, il @thm:rsf-inverse-function, è il caso $\dim = 2$ del @thm:tgt-inverse-function. G3 lo ha dimostrato nello stesso modo, passando alle carte e usando il teorema di N2.

Che cosa aggiunge il nuovo punto di vista per le superfici? Il piano tangente di G3 è un piano in $\mathbb{R}^3$, e due piani tangenti in punti diversi possono incontrarsi. Gli spazi tangenti di questo capitolo appartengono alla superficie stessa, e sono disgiunti per costruzione, come le fibre di $TS$. Un vettore tangente di G3 è un vettore di $\mathbb{R}^3$, e un vettore tangente di questo capitolo è una derivazione; la @prop:tgt-level-set mette in corrispondenza i due. La via delle derivazioni funziona su $\mathbb{R}P^2$, che non è una superficie regolare, come abbiamo notato nel Capitolo 1. G3 ha usato anche il vettore normale $\mathbf{N}$ di una superficie, che richiede lo spazio ambiente. Una varietà non ha vettore normale, e il Capitolo 9 sostituisce la scelta di una normale unitaria con un orientamento.

::: check chk:tgt-link-g3
1. Sia $\mathbf{x}(u, v) = (\cos u \cos v, \sin u \cos v, \sin v)$ la parametrizzazione di $S^2$ mediante longitudine e latitudine. Trova $d\iota(\partial/\partial u)$ e $d\iota(\partial/\partial v)$ nel punto $(1, 0, 0)$.
2. Sia $\boldsymbol{\varphi}$ la rotazione di $S^2$ di $\pi/2$ attorno all'asse $z$. Quanto vale $d\boldsymbol{\varphi}_{\mathbf{p}}$ in $\mathbf{p} = (1, 0, 0)$, come applicazione tra piani in $\mathbb{R}^3$?
:::
