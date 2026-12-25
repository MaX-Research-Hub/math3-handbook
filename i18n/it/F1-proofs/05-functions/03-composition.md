---
title: Composizione
source: content/F1-proofs/05-functions/03-composition.md
source_hash: "c9ff7e96"
translator: agent
reviewed_by: ""
---

Per calcolare $(2x + 1)^2$ con $x = 3$, prima calcoli $2 \cdot 3 + 1 = 7$ e poi elevi al quadrato: $7^2 = 49$. Applica una funzione e poi una seconda al risultato. Questa sezione dà un nome a questa operazione e ne dimostra la prima legge.

## La composizione di due funzioni

::: definition def:composition (Composizione)
Siano $f \colon A \to B$ e $g \colon B \to C$. La **composizione** di $g$ e $f$ è la funzione
$$ g \circ f \colon A \to C, \qquad (g \circ f)(a) = g(f(a)) . $$
Si legge $g \circ f$ come «$g$ composta con $f$».
:::

La regola $a \mapsto g(f(a))$ è una funzione da $A$ a $C$: ogni $a$ dà un $f(a) \in B$, e questo elemento dà un $g(f(a)) \in C$. Il codominio di $f$ deve essere il dominio di $g$, o almeno un sottoinsieme di esso, così che $g$ possa prendere ogni valore di $f$. All'inizio l'ordine delle lettere può sorprenderti. In $g \circ f$ la funzione $f$ agisce per prima, perché sta accanto all'argomento in $g(f(a))$.

La @fig:composition-chain mostra una composizione con diagrammi di frecce. Nella parte (a) segui una freccia di $f$ e poi una freccia di $g$. Nella parte (b) la composizione ha una freccia per ciascuno di questi percorsi di due passi.

::: figure fig:composition-chain {fig=f1-composition-chain width=0.95}
(a) Una funzione $f$ da $A = \{1, 2, 3\}$ a $B = \{p, q, r, s\}$ e una funzione $g$ da $B$ a $C = \{x, y\}$. (b) La composizione $g \circ f$ da $A$ a $C$. Per esempio, $1 \mapsto p \mapsto y$, quindi $(g \circ f)(1) = y$.
:::

::: example ex:fun-compose-formulas (L'ordine conta)
Siano $f, g \colon \mathbb{R} \to \mathbb{R}$ con $f(x) = 2x + 1$ e $g(x) = x^2$. Allora
$$ (g \circ f)(x) = g(2x + 1) = (2x + 1)^2, \qquad (f \circ g)(x) = f(x^2) = 2x^2 + 1 . $$
Con $x = 1$ la prima dà $9$ e la seconda dà $3$. Quindi $g \circ f \neq f \circ g$: la composizione non è commutativa.
:::

A volte solo una delle due composizioni ha senso. Per $f \colon \mathbb{N} \to \mathbb{R}$, $f(n) = \sqrt{n}$, e $g \colon \mathbb{R} \to \mathbb{R}$, $g(x) = x - 5$, la composizione $g \circ f$ è una funzione da $\mathbb{N}$ a $\mathbb{R}$. La composizione $f \circ g$ non è definita, poiché $g(1) = -4$ non sta nel dominio $\mathbb{N}$ di $f$.

## La composizione è associativa

Tre funzioni si possono comporre in due modi. Entrambi danno la stessa funzione.

::: proposition prop:fun-comp-assoc (Associatività della composizione)
Siano $f \colon A \to B$, $g \colon B \to C$ e $h \colon C \to D$. Allora
$$ h \circ (g \circ f) = (h \circ g) \circ f . $$
:::

::: proof
Entrambi i membri sono funzioni da $A$ a $D$. Per la @prop:fun-equal-functions basta confrontarne i valori. Per ogni $a \in A$,
$$ (h \circ (g \circ f))(a) = h((g \circ f)(a)) = h(g(f(a))) $$
e
$$ ((h \circ g) \circ f)(a) = (h \circ g)(f(a)) = h(g(f(a))) . $$
I valori coincidono, quindi le funzioni sono uguali.
:::

::: lean prop:fun-comp-assoc
:::

Così possiamo scrivere $h \circ g \circ f$ senza parentesi: applica $f$, poi $g$, poi $h$. Lo stesso vale per catene più lunghe.

## Funzioni identità

Su ogni insieme c'è una funzione che non fa nulla.

::: definition def:fun-identity (Funzione identità)
La **funzione identità** di un insieme $A$ è la funzione $\operatorname{id}_A \colon A \to A$ con $\operatorname{id}_A(a) = a$ per ogni $a \in A$.
:::

Comporre con una funzione identità non cambia nulla. Per $f \colon A \to B$,
$$ f \circ \operatorname{id}_A = f \qquad\text{e}\qquad \operatorname{id}_B \circ f = f , $$
perché entrambi i membri danno $f(a)$ per ogni $a \in A$. Le funzioni identità svolgono il ruolo del numero 1 nella moltiplicazione. Nella @sec:inverse-functions ci aiutano a dire che cosa significa annullare l'effetto di una funzione.

## Composizioni e controimmagini

La controimmagine rispetto a una composizione nasce da due controimmagini, prese nell'ordine opposto: per $T \subseteq C$,
$$ (g \circ f)^{-1}(T) = f^{-1}(g^{-1}(T)) . $$
Per verificarlo, prendi $a \in A$. Allora $a$ sta nel membro di sinistra quando $g(f(a)) \in T$, cioè quando $f(a) \in g^{-1}(T)$, cioè quando $a$ sta nel membro di destra. L'ordine si inverte perché torniamo indietro: prima indietro lungo $g$, poi indietro lungo $f$.

::: example ex:fun-composite-machine (Scomporre una formula in passi)
La funzione $F(x) = \sqrt{x^2 + 1}$ su $\mathbb{R}$ è una composizione. Siano $f(x) = x^2$, $g(y) = y + 1$ e $h(z) = \sqrt{z}$ su $[0, \infty)$. Allora $F = h \circ g \circ f$, dove $f$ va da $\mathbb{R}$ a $[0, \infty)$ e $g$ da $[0, \infty)$ a $[0, \infty)$. La regola di derivazione delle funzioni composte calcola la derivata di una tale composizione a partire dalle derivate dei passi.
:::

::: check chk:fun-composition
1. Per le funzioni della @fig:composition-chain, trova $(g \circ f)(2)$ e $(g \circ f)(3)$. C'è un elemento di $A$ che $g \circ f$ manda in $y$?
2. Siano $f(x) = x + 3$ e $g(x) = 2x$ su $\mathbb{R}$. Trova $g \circ f$, $f \circ g$ e $f \circ f$.
3. Trova funzioni $f$ e $g$ da $\mathbb{R}$ a $\mathbb{R}$, nessuna delle due l'identità, tali che $g \circ f = f \circ g$.
:::
