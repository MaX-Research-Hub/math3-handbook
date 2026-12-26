---
title: Prodotti tensoriali
source: content/A9-lie-algebras/12-weyl-character-formula/09-wchf-tensor.md
source_hash: "b1abebbc"
translator: agent
reviewed_by: ""
---

Per il teorema di Weyl $L(\lambda) \otimes L(\mu)$ è una somma diretta di moduli $L(\tau)$. Quali $\tau$ compaiono, e con quale frequenza? Per $\mathfrak{sl}_2$ la formula di Clebsch-Gordan @eq:sltw-clebsch-gordan risponde a questa domanda. Ora trattiamo il caso generale con i caratteri.

## Leggere gli addendi

Sia $V$ un modulo di dimensione finita e sia $n_\tau$ il numero degli addendi $L(\tau)$ in una decomposizione di $V$. Per la formula dei caratteri
$$ A_\rho \cdot \operatorname{ch} V = \sum_{\tau \in \Lambda^+} n_\tau A_{\tau + \rho} . $$ {#eq:wchf-decompose}
Ogni $A_{\tau + \rho}$ contiene esattamente un peso strettamente dominante, $\tau + \rho$. Quindi $n_\tau$ è il coefficiente di $e^{\tau + \rho}$ in $A_\rho \cdot \operatorname{ch} V$. Per un prodotto tensoriale possiamo dire di più.

::: lemma lem:wchf-tensor (Un carattere per una somma alternata) {lean="none: needs the Weyl character formula and alternating sums, which Mathlib does not have"}
Sia $V$ un modulo di dimensione finita e $\mu \in \Lambda^+$. Allora
$$ \operatorname{ch} V \cdot A_{\mu + \rho} = \sum_{\nu} (\dim V_\nu)\, A_{\mu + \rho + \nu} , $$
dove la somma è estesa ai pesi $\nu$ di $V$.
:::

::: proof
Per ogni $w \in W$ si ha $\operatorname{ch} V = \sum_\nu (\dim V_\nu)e^{w\nu}$, perché $w$ fissa $\operatorname{ch} V$. Quindi il primo membro è $\sum_w \varepsilon(w)\sum_\nu (\dim V_\nu)e^{w\nu}e^{w(\mu + \rho)}$. Basta scambiare le due somme.
:::

Prendiamo $V = L(\lambda)$. Per il @thm:wchf-character-formula il primo membro è $A_\rho \cdot \operatorname{ch}(L(\lambda) \otimes L(\mu))$. Quindi gli addendi del prodotto tensoriale provengono dai punti $\mu + \rho + \nu$, al variare di $\nu$ tra i pesi di $L(\lambda)$ con la loro molteplicità:

- Se il punto giace su uno specchio, cioè $(\mu + \rho + \nu, \alpha) = 0$ per una radice $\alpha$, allora $A_{\mu + \rho + \nu} = 0$ e non contribuisce.
- Altrimenti esiste un unico $w \in W$ tale che $w(\mu + \rho + \nu)$ è strettamente dominante. Il punto aggiunge $\varepsilon(w)$ al conteggio di $L(w(\mu + \rho + \nu) - \rho)$.

Se tutti i punti $\mu + \nu$ sono dominanti, non serve nessuna correzione e gli addendi sono gli $L(\mu + \nu)$.

::: example ex:wchf-clebsch-gordan (La formula di Clebsch-Gordan)
Per $\mathfrak{sl}_2$ sia $m \geq n \geq 0$. I pesi di $V(n)$ sono $\nu = n, n - 2, \dots, -n$. Tutti i $m + \nu$ sono $\geq 0$. Quindi $V(n) \otimes V(m) \cong V(m + n) \oplus V(m + n - 2) \oplus \dots \oplus V(m - n)$. Questo è di nuovo il @thm:sltw-clebsch-gordan.
:::

## Piccoli prodotti per $\mathfrak{sl}_3$

::: proposition prop:wchf-tensor-sl3 (Due prodotti tensoriali) {lean="none: a computation of characters of modules of sl3; needs the Weyl character formula, which Mathlib does not have"}
Per $\mathfrak{sl}_3$,
$$ \mathbb{C}^3 \otimes \mathbb{C}^3 \cong L(2, 0) \oplus L(0, 1), \qquad \mathbb{C}^3 \otimes (\mathbb{C}^3)^* \cong L(1, 1) \oplus L(0, 0) . $$
Le dimensioni sono $9 = 6 + 3$ e $9 = 8 + 1$.
:::

::: proof
I pesi di $\mathbb{C}^3 = L(1, 0)$ sono $(1, 0)$, $(-1, 1)$ e $(0, -1)$, ciascuno una volta. Qui $(\mathbb{C}^3)^* = L(0, 1)$ e $\rho = (1, 1)$.

Per $\mu = (1, 0)$ i punti $\mu + \rho + \nu$ sono $(3, 1)$, $(1, 2)$ e $(2, 0)$. Quest'ultimo giace su uno specchio. I primi due sono strettamente dominanti e meno $\rho$ danno $(2, 0)$ e $(0, 1)$.

Per $\mu = (0, 1)$ i punti sono $(2, 2)$, $(0, 3)$ e $(1, 1)$. Il secondo giace su uno specchio. Gli altri danno $(1, 1)$ e $(0, 0)$.
:::

La prima decomposizione è la scomposizione dei tensori in parte simmetrica e parte alternante, $\mathbb{C}^3 \otimes \mathbb{C}^3 \cong S^2\mathbb{C}^3 \oplus \Lambda^2\mathbb{C}^3$ (@fig:wchf-tensor-sl3). La seconda è la scomposizione delle matrici $3 \times 3$ in quelle di traccia $0$ e nei multipli dell'identità.

::: figure fig:wchf-tensor-sl3 {fig=a9-wchf-tensor-sl3 width=0.98}
I pesi di $\mathbb{C}^3 \otimes \mathbb{C}^3$ a sinistra, con le molteplicità $1$ e $2$. Si scompongono nei sei pesi del quadrato simmetrico $L(2, 0)$ e nei tre pesi del quadrato esterno $L(0, 1)$.
:::

::: example ex:wchf-tensor-adjoint (Un prodotto con una correzione)
Siano $\lambda = (1, 1)$ e $\mu = (1, 0)$. I pesi di $L(1, 1)$ sono le sei radici $\pm(2, -1)$, $\pm(-1, 2)$, $\pm(1, 1)$ una volta ciascuna, e $0$ due volte. Aggiungiamoli a $\mu + \rho = (2, 1)$.

- Le radici $(1, 1)$ e $(-1, 2)$ danno i punti strettamente dominanti $(3, 2)$ e $(1, 3)$, cioè $L(2, 1)$ e $L(0, 2)$.
- Le radici $(2, -1)$, $(-2, 1)$ e $(-1, -1)$ danno $(4, 0)$, $(0, 2)$ e $(1, 0)$, che giacciono su specchi.
- Il peso $0$ dà $(2, 1)$ due volte, cioè $L(1, 0)$ due volte.
- La radice $(1, -2)$ dà $(3, -1)$. La riflessione $s_2$ lo manda in $(2, 1)$. Quindi aggiunge $-1$ al conteggio di $L(1, 0)$.

Quindi $L(1, 1) \otimes L(1, 0) \cong L(2, 1) \oplus L(0, 2) \oplus L(1, 0)$, e $8 \cdot 3 = 15 + 6 + 3$.
:::

La funzione `Decompose` di `examples/A9/characters` usa l'@eq:wchf-decompose. Dà, per esempio, $L(1, 1) \otimes L(1, 1) \cong L(2, 2) \oplus L(3, 0) \oplus L(0, 3) \oplus 2L(1, 1) \oplus L(0, 0)$ per $\mathfrak{sl}_3$, dove $2L(1, 1)$ significa due copie. Per $G_2$ dà $L(1, 0) \otimes L(1, 0) \cong L(2, 0) \oplus L(0, 1) \oplus L(1, 0) \oplus L(0, 0)$, con $49 = 27 + 14 + 7 + 1$.

::: check chk:wchf-tensor
1. Scomponi $L(2, 0) \otimes L(1, 0)$ per $\mathfrak{sl}_3$ mediante i pesi di $L(1, 0)$.
2. Siano $\lambda, \mu \in \Lambda^+$. Con quale frequenza compare $L(\lambda + \mu)$ in $L(\lambda) \otimes L(\mu)$?
:::
