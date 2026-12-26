---
title: Il secondo e il terzo teorema di isomorfismo
source: content/A2-advanced-linear-algebra/02-quotients/04-quo-more-isomorphisms.md
source_hash: "3ad30608"
translator: agent
reviewed_by: ""
---

Altri due isomorfismi derivano dal primo. Confrontano quozienti di somme e quozienti di quozienti. Entrambi nascono dal trovare un'applicazione con il nucleo e l'immagine giusti.

## Il secondo teorema di isomorfismo

::: theorem thm:quo-second-isomorphism (Secondo teorema di isomorfismo)
Siano $U$ e $W$ sottospazi di $V$. Allora $u + (U \cap W) \mapsto u + W$ è un isomorfismo
$$ U / (U \cap W) \cong (U + W) / W . $$ {#eq:quo-second-iso}
:::

::: proof
Sia $T \colon U \to (U + W)/W$ l'applicazione che manda $u$ in $u + W$. È lineare, poiché è l'applicazione quoziente di $U + W$ ristretta a $U$. È suriettiva: una classe laterale $(u + w) + W$ coincide con $u + W$, poiché $w$ appartiene a $W$. Il suo nucleo è l'insieme degli $u$ in $U$ con $u \in W$, cioè $U \cap W$. Ora applica il @thm:quo-first-isomorphism.
:::

::: lean thm:quo-second-isomorphism
:::

Il teorema dice che aggiungere $U$ a $W$ aggiunge esattamente quanto $U$ ha fuori da $W$. In dimensione finita, il @thm:quo-dimension trasforma l'@eq:quo-second-iso in
$$ \dim U - \dim (U \cap W) = \dim (U + W) - \dim W , $$
che è la formula di A1 per la dimensione di una somma (@thm:dimension-of-sum). La @fig:quo-diamond disegna i quattro spazi con i due quozienti che il teorema mette in corrispondenza.

::: figure fig:quo-diamond {fig=a2-quo-diamond width=0.8}
I quattro sottospazi del secondo teorema di isomorfismo, con ogni arco che sale verso uno spazio più grande. I due archi nel primo colore portano quozienti isomorfi, $U/(U \cap W) \cong (U + W)/W$. Scambiando $U$ e $W$ si ottiene lo stesso per gli altri due archi.
:::

::: example ex:quo-two-planes (Due piani nello spazio)
Siano $U$ e $W$ due piani diversi passanti per l'origine in $\mathbb{R}^3$. Si incontrano in una retta $L = U \cap W$, e $U + W = \mathbb{R}^3$. Il teorema dice che $U/L \cong \mathbb{R}^3/W$. Entrambi i lati sono rette: le classi laterali di $L$ in $U$ sono le rette di $U$ parallele a $L$, e le classi laterali di $W$ sono i piani paralleli a $W$. Ogni retta di $U$ parallela a $L$ sta in un unico piano parallelo a $W$.
:::

## Il terzo teorema di isomorfismo

::: theorem thm:quo-third-isomorphism (Terzo teorema di isomorfismo)
Siano $U \subseteq W$ sottospazi di $V$. Allora $W/U$ è un sottospazio di $V/U$, e $(v + U) + W/U \mapsto v + W$ è un isomorfismo
$$ (V/U) / (W/U) \cong V/W . $$ {#eq:quo-third-iso}
:::

::: proof
L'insieme $W/U$ delle classi laterali $w + U$ con $w$ in $W$ è chiuso rispetto alle operazioni di $V/U$, quindi è un sottospazio. Sia $T \colon V/U \to V/W$ l'applicazione che manda $v + U$ in $v + W$. È ben definita per il @thm:quo-universal, applicato all'applicazione quoziente $V \to V/W$, che è nulla su $U$ poiché $U \subseteq W$. È suriettiva. Il suo nucleo è l'insieme dei $v + U$ con $v$ in $W$, che è $W/U$. Ora applica il @thm:quo-first-isomorphism.
:::

::: lean thm:quo-third-isomorphism
:::

A parole: prendere il quoziente per $U$ e poi per l'immagine di $W$ equivale a prendere il quoziente per $W$ direttamente. La @fig:quo-third-isomorphism mostra le tre applicazioni.

::: figure fig:quo-third-isomorphism {fig=a2-quo-third-isomorphism width=0.8}
Il terzo teorema di isomorfismo. Le due applicazioni quoziente da $V$ e l'applicazione $V/U \to V/W$ con nucleo $W/U$ formano un triangolo che commuta: scendere lungo il lato destro dopo $q_U$ equivale a $q_W$.
:::

## Sottospazi di un quoziente

La dimostrazione del @thm:quo-third-isomorphism ha usato il fatto che ogni sottospazio $W$ compreso tra $U$ e $V$ dà il sottospazio $W/U$ di $V/U$. Ogni sottospazio di $V/U$ è di questa forma.

::: theorem thm:quo-correspondence (Sottospazi di un quoziente)
Sia $U$ un sottospazio di $V$, con applicazione quoziente $q \colon V \to V/U$. Le applicazioni $W \mapsto W/U = q(W)$ e $S \mapsto q^{-1}(S)$ sono biiezioni inverse l'una dell'altra tra i sottospazi $W$ di $V$ che contengono $U$ e i sottospazi $S$ di $V/U$. Esse preservano l'inclusione.
:::

::: proof
L'immagine inversa $q^{-1}(S)$ è un sottospazio, poiché $q$ è lineare. Contiene $U = q^{-1}(0)$. Poiché $q$ è suriettiva, $q(q^{-1}(S)) = S$. Se $W$ contiene $U$, allora $q^{-1}(q(W))$ è l'insieme dei $v$ con $v + U = w + U$ per un certo $w$ in $W$, cioè $v \in w + U \subseteq W$. Quindi $q^{-1}(q(W)) = W$. Entrambe le applicazioni preservano l'inclusione, come avviene per immagini e immagini inverse.
:::

::: lean thm:quo-correspondence
:::

Quindi i sottospazi di $V/U$ sono una copia dei sottospazi di $V$ che stanno sopra $U$. Per esempio, le rette di $\mathbb{R}^3/L$, per una retta $L$, corrispondono ai piani di $\mathbb{R}^3$ che contengono $L$.

::: check chk:quo-more-isomorphisms
1. In $\mathbb{R}^4$ sia $U$ generato da $e_1, e_2$ e $W$ da $e_2, e_3$. Calcola le dimensioni di entrambi i membri dell'@eq:quo-second-iso.
2. Quali sottospazi di $\mathbb{R}^3$ corrispondono ai sottospazi di $\mathbb{R}^3/W$ quando $W$ è un piano?
:::
