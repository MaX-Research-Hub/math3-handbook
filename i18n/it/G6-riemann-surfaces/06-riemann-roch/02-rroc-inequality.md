---
title: La disuguaglianza di Riemann
source: content/G6-riemann-surfaces/06-riemann-roch/02-rroc-inequality.md
source_hash: "d992b23d"
translator: agent
reviewed_by: ""
---

Nella Sezione 4.7 abbiamo trovato funzioni contando i differenziali. Ripetiamo il conteggio e teniamo traccia di quello che si perde.

## Differenziali a residuo nullo

Sia $D = \sum_{i} n_i \, p_i$ un divisore effettivo su $X$, con punti $p_i$ distinti e $n_i \geq 1$. Sia $W(D)$ l'insieme dei differenziali meromorfi $\sigma$ su $X$ che sono olomorfi fuori dai $p_i$ e soddisfano due condizioni in ogni $p_i$. Il residuo è $0$ e $\sigma$ non ha polo oppure ha un polo di ordine al più $n_i + 1$. Il differenziale $0$ appartiene a $W(D)$. Per $D = 0$ si ha $\Omega(X)$. Se $f \in L(D)$, allora $df \in W(D)$, poiché la derivata di $z^{-n}$ è $-n z^{-n - 1}$ e un differenziale esatto ha residuo nullo.

Ogni $\sigma \in W(D)$ determina una classe in $H^1(X; \mathbb{C})$. Come nell'@eq:hodg-smooth-representative, sia $G_i$ una primitiva di $\sigma$ vicino a $p_i$ e $\chi_i$ una funzione di taglio uguale a $1$ vicino a $p_i$. Allora $\tilde\sigma = \sigma - \sum_i d(\chi_i G_i)$ è liscia e chiusa su $X$, e la classe $[\tilde\sigma]$ dipende solo da $\sigma$. I suoi periodi sono gli integrali di $\sigma$ lungo cicli che evitano i $p_i$.

::: lemma lem:rroc-second-kind (Conteggio dei differenziali) {lean="none: the proof needs differentials with given singularities and the count of harmonic differentials, which Mathlib does not have"}
Sia $D \geq 0$.

1. $\dim W(D) = \deg D + g$.
2. L'applicazione $d \colon L(D) \to W(D)$ è lineare con nucleo $\mathbb{C}$, e la sua immagine è il nucleo dell'applicazione $W(D) \to H^1(X; \mathbb{C})$, $\sigma \mapsto [\tilde\sigma]$.
:::

::: proof
1. Per $1 \leq m \leq n_i$, sia $\sigma_{i, m}$ un differenziale il cui unico polo è $p_i$, con parte principale $dz_i/z_i^{m + 1}$ in una carta $z_i$ centrata in $p_i$ (@thm:hodg-singularities). Sia $\sigma \in W(D)$. La sua parte principale in $p_i$ è una combinazione dei $dz_i/z_i^{m + 1}$ con $1 \leq m \leq n_i$, poiché il residuo è $0$. Quindi $\sigma - \sum c_{i, m} \sigma_{i, m}$ è olomorfo su $X$ per un'unica scelta dei numeri $c_{i, m}$. Quindi i $\deg D$ differenziali $\sigma_{i, m}$ e una base di $\Omega(X)$ formano una base di $W(D)$. Ora $\dim \Omega(X) = g$ per il @thm:hodg-dimension.
2. Il nucleo di $d$ è formato dalle costanti. Se $\sigma = df$ con $f \in L(D)$, possiamo prendere $G_i = f$ vicino a $p_i$. Allora $\tilde\sigma = d(f - \sum_i \chi_i G_i)$, e la funzione tra parentesi è liscia su $X$, poiché è $0$ vicino a ogni $p_i$. Quindi $[\tilde\sigma] = 0$. Viceversa, se $[\tilde\sigma] = 0$, allora $\sigma = df$ con $f \in L(D)$, per l'ultimo passaggio nella dimostrazione del @thm:hodg-functions-exist.
:::

::: theorem thm:rroc-riemann-inequality (La disuguaglianza di Riemann) {lean="none: the proof needs the meromorphic functions that the Hodge decomposition gives, and the genus, and Mathlib has neither"}
Sia $D$ un divisore effettivo su una superficie di Riemann compatta $X$ di genere $g$. Vale la **disuguaglianza di Riemann**
$$ l(D) \geq \deg D + 1 - g $$ {#eq:rroc-riemann-inequality}
Più precisamente, se $r(D)$ è il rango dell'applicazione $W(D) \to H^1(X; \mathbb{C})$, allora
$$ l(D) = \deg D + 1 - g + (2g - r(D)) . $$ {#eq:rroc-inequality-rank}
:::

::: proof
Per la parte 2 del @lem:rroc-second-kind, $l(D) - 1$ è la dimensione del nucleo di un'applicazione lineare da $W(D)$. Per la parte 1 questa dimensione è $\deg D + g - r(D)$. Questa è @eq:rroc-inequality-rank. Per il @thm:hodg-dimension, $\dim H^1(X; \mathbb{C}) = 2g$, quindi $r(D) \leq 2g$.
:::

La dimostrazione ha bisogno di $D \geq 0$, perché abbiamo definito $W(D)$ solo in questo caso. La disuguaglianza vale per ogni divisore, e la Sezione 6.3 lo dimostra. Fino ad allora la usiamo solo per divisori effettivi.

::: example ex:rroc-torus-rank (Il rango su un toro)
Sia $X = \mathbb{C}/\Lambda$ e $D = n [0]$. Lo spazio $W(0)$ è generato da $dz$, i cui periodi sono gli elementi di $\Lambda$, non tutti $0$. Quindi $r(0) = 1$, e l'@eq:rroc-inequality-rank dà $l(0) = 0 + 1 - 1 + (2 - 1) = 1$. Per $n \geq 1$, lo spazio $W(n [0])$ ha per base $dz, \wp \, dz, \wp' \, dz, \dots, \wp^{(n - 1)} \, dz$. I differenziali $\wp^{(k)} \, dz = d \wp^{(k - 1)}$ con $k \geq 1$ hanno classe $0$. Nessuna combinazione $a \, dz + b \wp \, dz$ con $(a, b) \neq (0, 0)$ è esatta, perché la sua primitiva sarebbe una funzione con esattamente un polo semplice, oppure una funzione non costante senza poli. Quindi $r(n [0]) = 2$ per $n \geq 1$, e $l(n [0]) = n$.
:::

## L'eccesso non cresce mai

Se $D \leq E$ sono effettivi, allora $W(D) \subseteq W(E)$, quindi $r(D) \leq r(E)$. Quindi l'eccesso $2g - r(D)$ dell'@eq:rroc-excess non cresce mai quando si aggiungono punti. Per un punto $p$ i numeri
$$ l(n p) - (n + 1 - g) , \qquad n = 0, 1, 2, \dots $$
formano una successione di interi non negativi che non cresce mai. Inizia con $l(0) - (1 - g) = g$, quindi è costante per $n$ abbastanza grande. Nelle tabelle della Sezione 6.1 il valore finale è $0$, cioè $l(np) = n + 1 - g$ per $n$ abbastanza grande. Equivalentemente, per $n$ abbastanza grande i differenziali in $W(n p)$ hanno tutti i periodi possibili. Non sappiamo ancora che questo valga su ogni superficie. Segue dal teorema di Riemann-Roch, come mostra la @prop:rroc-large-degree, e basta $n \geq 2g - 1$.

::: check chk:rroc-inequality
1. Su $y^2 = x^5 - 1$ usa la tabella della Sezione 6.1 per trovare $r(n \infty)$ per $n = 0, 1, 2, 3, 4$.
2. Sia $g \geq 1$ e $p \in X$. Dimostra che $r(p) = r(0) + 1$. Usa il fatto che $l(p) = 1$ per il @cor:brc-simple-pole.
3. Su $\mathbb{P}^1$ trova $W(D)$ per $D = 2 [0]$, e verifica la parte 1 del @lem:rroc-second-kind.
:::
