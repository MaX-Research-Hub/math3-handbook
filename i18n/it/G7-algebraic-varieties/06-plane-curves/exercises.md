---
title: Esercizi
source: content/G7-algebraic-varieties/06-plane-curves/exercises.md
source_hash: "ac5123f5"
translator: agent
reviewed_by: ""
---

Come sempre in questo libro, $k$ è un campo algebricamente chiuso.

::: exercise exr:pcrv-folium {level=1}
Trova la molteplicità e le rette tangenti di $x^3 + y^3 = 3xy$ nell'origine. Che cos'è questa curva in caratteristica $3$?
:::

::: exercise exr:pcrv-singular-points {level=1}
Trova tutti i punti singolari della curva proiettiva definita da $y^2 = x^2(x - 1)$, in ogni caratteristica. Quante rette tangenti ci sono in ognuno di questi punti?
:::

::: exercise exr:pcrv-quartics {level=1}
Trova la dimensione dello spazio proiettivo di tutte le quartiche. Qual è la dimensione del sistema lineare delle quartiche che contengono una retta assegnata $L$ come componente?
:::

::: exercise exr:pcrv-infinity {level=1}
Trova i punti all'infinito di $y^2 = x^5$, con le loro molteplicità e le rette tangenti.
:::

::: exercise exr:pcrv-one-tangent {level=2}
Sia $\operatorname{char} k \ne 2$ e sia $p$ un punto doppio di $F$ con una sola retta tangente $L$.

1. Dimostra che $p$ è una cuspide se e solo se $F|_L \ne 0$ ha uno zero di ordine esattamente $3$ in $p$.
2. Trova una quartica irriducibile con un punto doppio che ha una sola retta tangente e che non è una cuspide.
:::

::: exercise exr:pcrv-product {level=2}
1. Siano $F$ e $G$ forme non nulle. Dimostra che $m_p(FG) = m_p(F) + m_p(G)$ e trova le rette tangenti di $FG$ in $p$.
2. Dimostra che ogni curva liscia è irriducibile.
:::

::: exercise exr:pcrv-invariant {level=2}
Dimostra la terza parte della @prop:pcrv-invariant.
:::

::: exercise exr:pcrv-hyperflex {level=2}
Sia $\operatorname{char} k = 0$ e sia $F$ la curva $y = x^4$. Trova tutti i flessi. Confronta gli ordini di $h_F$ e della retta tangente nell'origine.
:::

::: exercise exr:pcrv-node-parameter {level=2}
Sia $\operatorname{char} k \ne 2$. Usa le rette per il nodo di $y^2z = x^3 + x^2z$ per trovare un morfismo suriettivo da $\mathbb{P}^1$ a questa curva. Quali punti sono raggiunti più di una volta? Quanti punti $[a : b : c]$ con $a, b, c \in \mathbb{F}_q$ ha la curva, se $q$ è dispari?
:::

::: exercise exr:pcrv-parabola {level=3}
Sia $\operatorname{char} k \ne 2$.

1. Trova il tipo dell'origine su $(y - x^2)^2 = x^5$ e su $(y - x^2)^2 = x^6$.
2. Trova una quartica con un punto di tipo $A_6$.
:::

::: exercise exr:pcrv-several {level=3}
Siano $p_1, \dots, p_r$ punti distinti e $m_1, \dots, m_r \ge 1$. Dimostra che la codimensione nella @prop:pcrv-conditions è uguale a $\sum_i \frac{1}{2}m_i(m_i + 1)$ se $d \ge m_1 + \cdots + m_r - 1$. Mostra con un esempio che in generale questo limite per $d$ non si può abbassare.
:::

::: exercise exr:pcrv-hesse {level=3}
Sia $\operatorname{char} k \ne 3$. Dimostra che $x^3 + y^3 + z^3 + 3\lambda xyz$ è liscia se e solo se $\lambda^3 \ne -1$. Quali sono le curve singolari del fascio generato da $x^3 + y^3 + z^3$ e $xyz$?
:::

::: exercise exr:pcrv-hermitian {level=3}
Sia $\operatorname{char} k = p > 0$ e $F = x^{p + 1} + y^{p + 1} + z^{p + 1}$. Dimostra che $F$ è liscia e $h_F = 0$. Poi mostra che per $p \ge 3$ ogni punto di $F$ è un flesso.
:::

::: exercise exr:pcrv-fourfold {level=3}
Per $\lambda \in k \setminus \{0, 1\}$ sia $f_\lambda = xy(x - y)(x - \lambda y)$. Dimostra che per un dato $\lambda$ esistono al massimo $24$ valori $\mu$ tali che le origini di $f_\lambda$ e $f_\mu$ sono formalmente equivalenti. Quindi esistono infiniti tipi di punti quadrupli ordinari. Perché questo ragionamento non funziona per i punti tripli?
:::

::: exercise exr:pcrv-bitangents {level=4 source=plucker1839}
Una *bitangente* di una quartica liscia $F$ è una retta $L$ tale che $F|_L$ è il quadrato di una forma quadratica. Quindi $L$ è tangente in due punti, oppure ha contatto di ordine $4$ in un punto. In caratteristica $0$ ogni quartica liscia ha esattamente $28$ bitangenti. Dimostra questo per $x^4 + y^4 + z^4$ se $\operatorname{char} k \ne 2, 3$. Quante di queste hanno un solo punto di contatto?
:::

::: exercise exr:pcrv-harnack {level=4 source=harnack1876}
Sia $F$ una forma di grado $d \ge 3$ a coefficienti reali che definisce una curva liscia su $\mathbb{C}$. Dimostra che l'insieme dei suoi punti reali in $\mathbb{P}^2(\mathbb{R})$ ha al massimo $\frac{1}{2}(d - 1)(d - 2) + 1$ componenti connesse.

Puoi usare due fatti della topologia. Ogni componente è l'immagine di una circonferenza tramite un'applicazione continua iniettiva. Due curve chiuse in $\mathbb{P}^2(\mathbb{R})$ si incontrano sempre se nessuna di esse si solleva a una curva chiusa sulla sfera $S^2$. *Suggerimento:* prima dimostra che $\sum_p \operatorname{ord}_p(G) \le de$ per una forma $G$ di grado $e$ che $F$ non divide. Poi scegli $G$ di grado $d - 2$ che passa per molti punti reali.
:::

::: exercise exr:pcrv-compute {level=2 compute=true}
Prendi tutti i polinomi monici $f$ di grado $6$ su $\mathbb{F}_7$. Per ogni $n$ conta le coppie formate da un $f$ di questo tipo e un punto doppio di tipo $A_n$ su $y^2 = f(x)$ con coordinate in $\mathbb{F}_7$. Usa l'@alg:pcrv-double-type. Poi trova una formula per questi numeri e dimostrala.
:::

::: exercise exr:pcrv-lean {level=2 lean=true}
Dimostra in Lean che $y^2 - x^3$ è irriducibile su ogni campo. Qui si tratta di un polinomio in $y$ con coefficienti in $k[x]$.

```lean
import Mathlib.Algebra.Polynomial.SpecificDegree

open Polynomial

example {k : Type*} [Field k] :
    Irreducible (X ^ 2 - C (X ^ 3) : k[X][X]) := by
  sorry
```
:::

## Approfondimenti

- Spiega a un amico perché i termini di grado più basso di un'equazione danno le rette tangenti nell'origine, e perché non serve alcun limite.
- Discuti con il tuo gruppo: di che cosa puoi fidarti in un disegno reale, e per che cosa servono i punti complessi?
- Spiega l'idea principale con parole tue: come fa il completamento del quadrato con le serie di potenze a ordinare tutti i punti doppi in un unico elenco?
- Progetto: disegna le curve reali $y^2 = x^3 + ax + b$ per molte coppie $(a, b)$, segna la curva $4a^3 + 27b^2 = 0$ nel piano $(a, b)$ e descrivi come cambia la forma attraversandola. Che tipo di punto singolare ha questa curva?
