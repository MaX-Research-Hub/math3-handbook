---
title: Esercizi
source: content/G17-geometric-group-theory/07-amenability/exercises.md
source_hash: "95cc6958"
translator: agent
reviewed_by: ""
---

::: exercise exr:amen-cube {level=1}
Sia $F$ il cubo dei punti $(p, q, r) \in \mathbb{Z}^3$ con $0 \leq p, q, r < n$. Calcola $|\partial F| / |F|$ per i sei generatori abituali.
:::

::: exercise exr:amen-product {level=1}
Dimostra che $F_2 \times \mathbb{Z}$ non è amenabile, benché abbia un sottogruppo normale $\mathbb{Z}$ che lo è.
:::

::: exercise exr:amen-tree-balls {level=1}
Calcola $|\partial F| / |F|$ per la palla $F = B(r)$ in $F_2$, e trova il limite per $r \to \infty$.
:::

::: exercise exr:amen-squares {level=1}
Dimostra che ogni misura finitamente additiva invariante su $\mathbb{Z}$ assegna all'insieme dei quadrati $Q = \{ 0, 1, 4, 9, \dots \}$ la misura $0$.
:::

::: exercise exr:amen-two-normal {level=2}
Siano $M$ e $N$ sottogruppi normali amenabili di $G$. Dimostra che $MN$ è amenabile.
:::

::: exercise exr:amen-return-integers {level=2}
Sia $S = \{ 1, -1 \}$ in $\mathbb{Z}$. Dimostra che $p_{2n}(1)$, la probabilità di tornare a $0$ dopo $2n$ passi, soddisfa $\sqrt{\pi n} \, p_{2n}(1) \to 1$. Quanto vale $\|A\|$?
:::

::: exercise exr:amen-sl2 {level=2}
Dimostra che $SL(2, \mathbb{Z})$ non è amenabile, prima con l'@ex:hypg-sanov. Poi trova una dimostrazione senza un gruppo libero. Trasporta una misura invariante sull'orbita del vettore $(1, 0)$, e usa i due insiemi del piano $|x| > |y|$ e $|x| < |y|$.
:::

::: exercise exr:amen-finite-normal {level=2}
Sia $N$ un sottogruppo normale finito di $G$. Dimostra che $G$ è amenabile esattamente quando lo è $G/N$. Non supporre che $G$ sia finitamente generato.
:::

::: exercise exr:amen-solvable-sets {level=3}
Scrivi gli elementi di $BS(1, 2)$ come applicazioni $u \mapsto 2^ku + d$ con $k \in \mathbb{Z}$ e $d \in \mathbb{Z}[\frac12]$. I generatori sono $a \colon u \mapsto u + 1$ e $t \colon u \mapsto 2u$ con i loro inversi. Trova insiemi finiti $F_n$ con $|\partial F_n| / |F_n| \leq \frac4n$, e calcola il rapporto esattamente.
:::

::: exercise exr:amen-compact {level=3}
Un gruppo amenabile $G$ agisce per omeomorfismi su uno spazio metrico compatto non vuoto $X$. Dimostra che esiste una misura di probabilità di Borel $\nu$ su $X$ tale che $\nu(gE) = \nu(E)$ per ogni $g \in G$ e per ogni insieme di Borel $E$. Dimostra che l'azione di $F_2$ sullo spazio delle sue parole ridotte infinite (moltiplicare a sinistra e ridurre) non ha nessuna misura di probabilità di questo tipo.
:::

::: exercise exr:amen-four-pieces {level=3}
Dimostra che una decomposizione paradossale ha almeno quattro pezzi. Dimostra che un gruppo che ne possiede una con esattamente quattro pezzi contiene un gruppo libero di rango $2$.
:::

::: exercise exr:amen-chou {level=4 source=chou1980}
Sia $G$ un gruppo elementare amenabile finitamente generato in cui ogni elemento ha ordine finito. Dimostra che $G$ è finito. Deduci che il gruppo di Grigorchuk $\mathfrak{G}$ è amenabile ma non elementare amenabile.
:::

::: exercise exr:amen-ball-norms {level=2 compute=true}
Calcola i numeri $\lambda_R$ della @prop:amen-finite-bounds per $R \leq 10$, per il gruppo di Heisenberg con $x^{\pm 1}, y^{\pm 1}$ e per $F_2$. Dimostra che per $F_2$ le funzioni di $|x|$ bastano, quindi una matrice con $R + 1$ righe dà $\lambda_R$. Quanto rapidamente i numeri si avvicinano a $\|A\|$?
:::

::: exercise exr:amen-lean-gap {level=2 lean=true}
Per $F_2$ la prima disuguaglianza dell'@eq:amen-cheeger dice $\frac18 \leq 1 - \frac{\sqrt3}{2}$. Dimostrala in Lean.
:::

## Approfondimenti

1. Spiega con le monete perché un grande quadrato della griglia del piano è povero e l'albero è ricco.
2. Un amico dice che un gruppo di crescita esponenziale non può essere amenabile, poiché le sue palle hanno bordo grande. Che cosa c'è di sbagliato?
