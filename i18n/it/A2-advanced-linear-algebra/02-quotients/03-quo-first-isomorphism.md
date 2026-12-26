---
title: Il primo teorema di isomorfismo
source: content/A2-advanced-linear-algebra/02-quotients/03-quo-first-isomorphism.md
source_hash: "d1a7487a"
translator: agent
reviewed_by: ""
---

Un'applicazione lineare che è nulla su $W$ non riesce a distinguere due vettori della stessa classe laterale di $W$. Essa induce quindi un'applicazione su $V/W$. Questa sezione rende preciso tale concetto e lo utilizza per dimostrare che ogni immagine è un quoziente.

## Applicazioni uscenti da un quoziente

::: theorem thm:quo-universal (Applicazioni uscenti da un quoziente)
Sia $W$ un sottospazio di $V$ e sia $T \colon V \to U$ un'applicazione lineare tale che $W \subseteq \ker T$. Esiste allora una sola applicazione lineare $\bar{T} \colon V/W \to U$ tale che $\bar{T} \circ q = T$, ovvero $\bar{T}(v + W) = T(v)$ per ogni $v$ in $V$.
:::

::: proof
Poniamo $\bar{T}(v + W) = T(v)$. Questo non dipende dal rappresentante: se $v + W = v' + W$, allora $v - v'$ appartiene a $W$, quindi $T(v) - T(v') = T(v - v') = 0$. Questo è l'argomento della @prop:well-defined-quotient-map. L'applicazione $\bar{T}$ è lineare, poiché $\bar{T}((u + W) + (v + W)) = \bar{T}((u + v) + W) = T(u + v) = T(u) + T(v)$, e allo stesso modo per i multipli. È l'unica applicazione con questa proprietà, perché $\bar{T} \circ q = T$ ne fissa il valore su ogni classe laterale $q(v)$, e $q$ è suriettiva.
:::

::: lean thm:quo-universal
:::

Diciamo che $T$ si [fattorizza attraverso]{.idx} $V/W$: l'applicazione $T$ è l'applicazione quoziente $q$ seguita da $\bar{T}$. La condizione $W \subseteq \ker T$ non si può omettere. Se $T(w) \neq 0$ per un certo $w$ in $W$, allora $0 + W = w + W$ dovrebbe assumere i due valori $T(0) = 0$ e $T(w)$.

Ogni applicazione lineare uscente da $V/W$ si ottiene così. Se $S \colon V/W \to U$ è lineare, allora $T = S \circ q$ è lineare e nulla su $W$, e $\bar{T} = S$. Quindi le applicazioni lineari $V/W \to U$ corrispondono alle applicazioni lineari $V \to U$ che si annullano su $W$.

## Il primo teorema di isomorfismo

::: theorem thm:quo-first-isomorphism (Primo teorema di isomorfismo)
Sia $T \colon V \to U$ un'applicazione lineare. Allora $\bar{T}(v + \ker T) = T(v)$ è un isomorfismo
$$ V / \ker T \cong \operatorname{im} T . $$ {#eq:quo-first-iso}
:::

::: proof
Applichiamo il @thm:quo-universal con $W = \ker T$ e consideriamo $\bar{T}$ come un'applicazione su $\operatorname{im} T$. È suriettiva, poiché ogni $T(v)$ è $\bar{T}(v + \ker T)$. È iniettiva: se $\bar{T}(v + \ker T) = 0$, allora $T(v) = 0$, quindi $v$ appartiene a $\ker T$ e $v + \ker T$ è la classe laterale nulla.
:::

::: lean thm:quo-first-isomorphism
:::

Le classi laterali di $\ker T$ sono le fibre di $T$: $v + \ker T$ è l'insieme di tutti gli $x$ tali che $T(x) = T(v)$, per il @thm:solution-structure. Quindi il teorema afferma che contraendo ogni fibra a un punto si ottiene una copia dell'immagine. La @fig:quo-first-isomorphism lo mostra per $T(x, y) = x + y$ da $\mathbb{R}^2$ a $\mathbb{R}$.

::: figure fig:quo-first-isomorphism {fig=a2-quo-first-isomorphism width=0.95}
L'applicazione $T(x, y) = x + y$. A sinistra: le sue fibre sono le rette $x + y = c$, ovvero le classi laterali di $\ker T$. A destra: ogni fibra va nel punto $c$ di $\mathbb{R}$. L'applicazione $\bar{T}$ manda ogni retta nel suo punto, ed è un isomorfismo $\mathbb{R}^2/\ker T \cong \mathbb{R}$.
:::

Quando $V$ è di dimensione finita, il @thm:quo-dimension e l'@eq:quo-first-iso danno $\dim V - \dim \ker T = \dim \operatorname{im} T$. Questo è il teorema rango-nullità di A1 (@thm:rank-nullity-maps), con una nuova dimostrazione. La nuova dimostrazione spiega perché il teorema vale: l'immagine è lo spazio $V$ con il nucleo contratto, e contraendo un sottospazio se ne rimuove esattamente la dimensione.

::: example ex:quo-polynomials-at-point (Polinomi modulo quelli che si annullano in un punto)
Sia $V = \mathbb{R}[x]$ e sia $T \colon V \to \mathbb{R}$ l'applicazione che manda $p$ in $p(2)$. L'applicazione $T$ è lineare e suriettiva, e il suo nucleo $W$ è l'insieme dei polinomi tali che $p(2) = 0$. Per il @thm:quo-first-isomorphism, $V/W \cong \mathbb{R}$. Due polinomi appartengono alla stessa classe laterale esattamente quando assumono lo stesso valore in 2. Qui $V$ e $W$ sono entrambi di dimensione infinita, quindi il @thm:quo-dimension non può essere usato per calcolare $\dim V/W$, ma l'isomorfismo lo dà: $\dim V/W = 1$.
:::

::: example ex:quo-matrices-trace (Matrici modulo la traccia nulla)
La traccia $\operatorname{tr} \colon M_n(F) \to F$ è lineare e suriettiva. Il suo nucleo è lo spazio $W$ delle matrici di traccia 0. Quindi $M_n(F)/W \cong F$, e due matrici appartengono alla stessa classe laterale esattamente quando hanno la stessa traccia. Per il @thm:quo-dimension, $\dim W = n^2 - 1$.
:::

::: pitfall pit:quo-not-a-subspace-of-v (Il quoziente non è un sottospazio)
Lo spazio $V/W$ non è un sottospazio di $V$. I suoi elementi sono sottoinsiemi di $V$, non vettori di $V$. Un complemento $C$ di $W$ in $V$ è isomorfo a $V/W$ tramite $c \mapsto c + W$, ma ci sono molti complementi e $W$ non ne seleziona uno. Il quoziente non richiede alcuna scelta; è per questo che nei capitoli successivi lo si utilizza.
:::

::: check chk:quo-first-isomorphism
1. Sia $T \colon \mathbb{R}^3 \to \mathbb{R}^2$ definita da $T(x, y, z) = (x + y, y + z)$. Descrivi le classi laterali di $\ker T$ e dai l'isomorfismo del @thm:quo-first-isomorphism.
2. $T(x, y) = x$ su $\mathbb{R}^2$ si fattorizza attraverso $\mathbb{R}^2 / W$ quando $W$ è l'asse $x$? Quando $W$ è l'asse $y$?
:::
