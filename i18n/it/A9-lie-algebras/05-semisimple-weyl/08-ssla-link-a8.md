---
title: "Collegamento: gruppi finiti"
source: content/A9-lie-algebras/05-semisimple-weyl/08-ssla-link-a8.md
source_hash: "7b467648"
translator: agent
reviewed_by: ""
---

Questa sezione mette in relazione il capitolo con *Rappresentazioni dei gruppi finiti*. Il resto di questo volume non ne dipende. Una rappresentazione di un gruppo $G$ su $V$ è un omomorfismo da $G$ a $\operatorname{GL}(V)$.

## Media su un gruppo finito {#sec:ssla-link-a8-finite link=A8}

Il teorema di Maschke sui gruppi finiti ha la stessa forma del @thm:ssla-weyl. Sia $G$ un gruppo finito e sia $V$ una rappresentazione di $G$ di dimensione finita su $\mathbb{C}$. Allora ogni sottospazio invariante $W$ ammette un complemento invariante. La dimostrazione parte da una qualsiasi proiezione lineare $\pi$ di $V$ su $W$ e prende la media
$$ \bar\pi = \frac{1}{\lvert G \rvert} \sum_{g \in G} g\pi g^{-1} . $$ {#eq:ssla-average}
Ogni $g\pi g^{-1}$ manda $V$ in $W$ ed è l'identità su $W$, quindi anche $\bar\pi$ è una proiezione su $W$. Per $u \in G$, gli elementi $ug$ percorrono $G$ al variare di $g$, quindi $u\bar\pi u^{-1} = \bar\pi$. Dunque $\ker \bar\pi$ è un complemento invariante. Questo è il passo $V = W \oplus \ker \psi$ del @thm:ssla-weyl, ma la proiezione invariante deriva da una somma sul gruppo (@fig:ssla-averaging).

::: figure fig:ssla-averaging {fig=a9-ssla-averaging width=0.95}
Due modi per ottenere un complemento invariante di $W$. A sinistra, un gruppo agisce, e la media delle proiezioni $g\pi g^{-1}$ è una proiezione invariante. A destra, un'algebra di Lie semisemplice agisce, e il lemma costruito sull'elemento di Casimir fornisce un $\psi$ invariante in $\mathcal{V}$.
:::

## Media su un gruppo compatto {#sec:ssla-link-a8-compact link=A8}

Un'algebra di Lie non ha un gruppo finito su cui mediare. La dimostrazione di Weyl del 1925 usa al suo posto un gruppo compatto [@weyl1925]. La descriviamo per $\mathfrak{sl}_2$ ed enunciamo i fatti senza dimostrazione. Si trovano in [@hall2015].

Il gruppo $\operatorname{SU}(2)$ è formato dalle matrici $\begin{bmatrix} a & -\bar b \\ b & \bar a \end{bmatrix}$ con $\lvert a \rvert^2 + \lvert b \rvert^2 = 1$. Quindi è una sfera di dimensione $3$, che è compatta, e la media di una funzione continua su di essa è definita tramite un integrale invariante. La formula dell'@eq:ssla-average, con questo integrale al posto della somma, fornisce un complemento invariante per ogni rappresentazione continua di $\operatorname{SU}(2)$.

Come si passa dal gruppo all'algebra di Lie? L'algebra di Lie di $\operatorname{SU}(2)$ è l'algebra reale $\mathfrak{su}_2$ delle matrici antihermitiane di traccia $0$. Ogni matrice di $\mathfrak{sl}_2(\mathbb{C})$ è $x + iy$ con $x, y \in \mathfrak{su}_2$ unici, cioè
$$ \mathfrak{sl}_2(\mathbb{C}) = \mathfrak{su}_2 \oplus i\,\mathfrak{su}_2 . $$ {#eq:ssla-su2}
Su un modulo complesso $V$, un sottospazio complesso è invariante per $\mathfrak{sl}_2(\mathbb{C})$ esattamente quando è invariante per $\mathfrak{su}_2$. Poiché $\operatorname{SU}(2)$ è semplicemente connesso, ogni modulo di $\mathfrak{su}_2$ di dimensione finita deriva da una rappresentazione di questo gruppo, con gli stessi sottospazi invarianti. Quindi il teorema per il gruppo compatto dà il teorema per $\mathfrak{sl}_2(\mathbb{C})$.

Questo passaggio da $\mathfrak{sl}_2(\mathbb{C})$ a un gruppo compatto è il trucco unitario di Weyl. Funziona per ogni algebra semisemplice su $\mathbb{C}$, poiché ciascuna ha una forma reale come $\mathfrak{su}_2$ che appartiene a un gruppo compatto. La dimostrazione di questo fatto richiede la teoria strutturale dei capitoli successivi.

## Le due dimostrazioni a confronto {#sec:ssla-link-a8-compare link=A8}

| | gruppo finito o compatto | algebra di Lie semisemplice |
| --- | --- | --- |
| operatore invariante | la media di $g\pi g^{-1}$ | l'elemento di Casimir $\sum_i x_iy_i$ |
| perché è invariante | $ug$ percorre $G$ al variare di $g$ | la forma $\beta_V$ è invariante |
| che cosa non deve essere $0$ | $\lvert G \rvert$ nel campo | $\dim L$ nel campo |
| dove può non valere | caratteristica $p$ che divide $\lvert G \rvert$ | caratteristica $p$ |

La dimostrazione algebrica richiede solo tracce ed equazioni lineari. Nell'@exr:ssla-weyl-su2 esegui la media per $\mathfrak{sl}_2$.

::: check chk:ssla-link-a8
1. Il gruppo con due elementi agisce su $\mathbb{C}^2$ scambiando $e_1$ ed $e_2$. Calcola la media della proiezione su $W = \mathbb{C}(e_1 + e_2)$ con nucleo $\mathbb{C}e_2$.
2. Scrivi $e$ come $x + iy$ con $x, y \in \mathfrak{su}_2$.
3. In quale punto l'@eq:ssla-average non funziona per un gruppo di $p$ elementi in caratteristica $p$?
:::
