---
title: Esercizi
source: content/G7-algebraic-varieties/09-blowing-up/exercises.md
source_hash: "a3301bad"
translator: agent
reviewed_by: ""
---

Come sempre in questo libro, $k$ è un campo algebricamente chiuso.

::: exercise exr:blw-two-charts {level=1}
Trova la trasformata stretta di $xy = x^3 + y^3$ nell'origine in tutte e due le carte. Quale ramo vedi in quale carta?
:::

::: exercise exr:blw-cone-point {level=1}
Trova il cono tangente alla superficie $x^2 + y^2 = z^2 + z^3$ in $\mathbb{A}^3$ nell'origine. Che cosa succede in caratteristica $2$?
:::

::: exercise exr:blw-seven {level=1}
Quanti scoppiamenti servono per rendere liscia la curva $y^2 = x^7$ sopra l'origine? Trova $\delta$ e confrontalo con l'anello $k[t^2, t^7]$.
:::

::: exercise exr:blw-line-class {level=1}
Siano $p_1, p_2, p_3$ tre punti distinti su una retta $L \subseteq \mathbb{P}^2$, sia $p_4$ un punto fuori da $L$ e sia $M$ la retta per $p_1$ e $p_4$. Esegui lo scoppiamento dei quattro punti. Trova le classi delle trasformate strette di $L$ e $M$, i loro numeri di autointersezione e il loro prodotto. Che cosa dice il prodotto sulle due curve?
:::

::: exercise exr:blw-ordinary {level=2}
Sia $p$ un punto di molteplicità $m \ge 2$ su una curva piana senza fattori ripetuti. Dimostra che $p$ è un punto $m$-uplo ordinario esattamente quando la trasformata stretta ha $m$ punti distinti sopra $p$. Dimostra che questi punti sono allora lisci, che $E$ non è tangente alla curva in quei punti e che $\delta(p) = m(m - 1)/2$.
:::

::: exercise exr:blw-near-34 {level=2}
Sia $f = y^3 - x^4$.

1. Trova le molteplicità di $f$ nell'origine e nei suoi punti infinitamente vicini sulla curva, e $\delta$. Confronta con $k[t^3, t^4]$.
2. Calcola i numeri di intersezione nell'origine di $f$ con $y = 0$, con $x = 0$ e con $y^2 = x^3$, usando il @thm:blw-noether.
:::

::: exercise exr:blw-not-affine {level=2}
Sia $B$ lo scoppiamento di $\mathbb{A}^2$ nell'origine. Dimostra che $B$ non è affine. Poi dimostra che ogni funzione regolare su $B$ è della forma $f \circ \sigma$ con $f \in k[x, y]$ polinomio.
:::

::: exercise exr:blw-a6 {level=2}
1. Sia $\operatorname{char} k = 0$. Dimostra che una quartica irriducibile con un punto di tipo $A_6$ è razionale e che non ha altri punti singolari.
2. Sia $\operatorname{char} k \ne 2$. Per l'@exr:pcrv-parabola la quartica $(yz - x^2)^2 = xy^3$ ha un punto di tipo $A_6$ in $[0 : 0 : 1]$. Trova le molteplicità dei suoi punti infinitamente vicini sulla curva con gli scoppiamenti. Poi mostra che $[c^2 : c^4 : 1 + c^3]$ con $c \in k$ sono punti di questa quartica. Come trovi $c$ a partire dal punto?
:::

::: exercise exr:blw-conics {level=2}
Sia $\kappa$ la trasformazione di Cremona quadratica. Dimostra che $\kappa$ trasforma le coniche irriducibili per i tre punti $p_1, p_2, p_3$ della @prop:blw-cremona nelle rette che non contengono nessuno di questi punti. Quali sono le immagini delle coniche irriducibili che contengono $p_1$ e $p_2$, ma non $p_3$? Confronta con l'@exr:mrat-cremona-line.
:::

::: exercise exr:blw-quadric {level=3}
Dimostra la @prop:blw-quadric.
:::

::: exercise exr:blw-cone-resolved {level=3}
Sia $F \in k[x, y, z]$ una forma liscia di grado $d \ge 1$ e sia $X = V(F) \subseteq \mathbb{A}^3$. Dimostra che lo scoppiamento di $X$ in $0$ è liscio e che $E$ è isomorfa alla curva $V(F) \subseteq \mathbb{P}^2$. Per quali valori di $d$ la $X$ è liscia in $0$?
:::

::: exercise exr:blw-hyperelliptic {level=3}
Sia $\operatorname{char} k = 0$ e sia $f \in k[x]$ di grado $5$ o $6$ con solo radici semplici. Trova il genere geometrico della curva proiettiva data da $y^2 = f(x)$ usando il @thm:blw-genus. Confronta con l'@ex:cdiv-double-covering.
:::

::: exercise exr:blw-dual-cubic {level=3}
Sia $\operatorname{char} k = 0$, sia $C = V(F)$ una cubica liscia e sia $C^*$ la sua curva duale (@def:tspc-dual). Dimostra che $C \to C^*$, $p \mapsto T_pC$ è una risoluzione di $C^*$ e che i punti singolari di $C^*$ sono nove cuspidi. Per l'@exr:bzt-dual-degree il grado di $C^*$ è $6$. Dimostra di nuovo questo fatto usando la risoluzione. Verifica la formula del genere. *Suggerimento:* vicino a un punto $p$ la curva è $v = au^2 + bu^3 + \cdots$ in opportune coordinate affini.
:::

::: exercise exr:blw-total {level=3}
Sia $p$ un punto liscio di una superficie $S$ e sia $f \in \mathcal{O}_{S, p}$ un elemento di $\mathfrak{m}_p^m$ ma non a $\mathfrak{m}_p^{m + 1}$. Dimostra che vicino a ogni punto $q \in E$ si ha $f \circ \sigma = e^mf'$, dove $e$ è un'equazione di $E$ e $f'$ è una funzione regolare che non si annulla su tutta $E$. Quindi la trasformata totale contiene $E$ con molteplicità $m$. Poi mostra che per lo scoppiamento di punti di $\mathbb{P}^2$ il prodotto della classe di una trasformata totale con la classe di $E_i$ è $0$.
:::

::: exercise exr:blw-noether-ordinary {level=4 source=noether1871}
Sia $\operatorname{char} k = 0$. Dimostra che un numero finito di trasformazioni di Cremona quadratiche, ognuna in coordinate opportune, trasforma una data curva piana irriducibile in una curva che ha solo punti multipli ordinari. *Suggerimento:* sia $p$ un punto multiplo non ordinario. Porta $p$ in $[0 : 0 : 1]$ e scegli le rette di coordinate il più possibile generali. Poi studia la somma di $\delta$ sui punti che non sono ordinari.
:::

::: exercise exr:blw-double-points {level=4 source=duval1934}
Sia $\operatorname{char} k \ne 2$. Eseguiamo lo scoppiamento dei punti singolari di una superficie in $\mathbb{A}^3$ finché non è liscia, e disegniamo un diagramma: un punto per ogni curva eccezionale e un arco se due di queste si incontrano.

1. Per la superficie $xy = z^{n + 1}$ con $n \ge 1$ dimostra che il diagramma è una catena di $n$ punti e che tutte le curve eccezionali sono isomorfe a $\mathbb{P}^1$.
2. Per la superficie $x^2 + yz(y + z) = 0$ dimostra che il diagramma ha quattro punti, uno dei quali unito agli altri tre.
:::

::: exercise exr:blw-compute {level=2 compute=true}
Sia $\operatorname{char} k = 0$. Calcola il genere geometrico delle curve $y^a = x^b + 1$ per $1 \le a, b \le 7$ usando l'@alg:blw-genus. Confronta il risultato con la formula di Riemann e Hurwitz (@thm:cdiv-hurwitz) per la funzione $x$ e trova una formula in $a$, $b$ e $\gcd(a, b)$.
:::

::: exercise exr:blw-lean {level=2 lean=true}
Dimostra in Lean i due passi del calcolo per il nodo: la divisione per $x^2$ nella prima carta e l'equazione per la pendenza in un punto con $x \ne 0$.

```lean
import Mathlib.Tactic.LinearCombination
import Mathlib.Tactic.Ring

example {R : Type*} [CommRing R] (x s : R) :
    (x * s) ^ 2 - x ^ 3 - x ^ 2 = x ^ 2 * (s ^ 2 - x - 1) := by
  sorry

example {k : Type*} [Field k] {x y : k} (hx : x ≠ 0) :
    y ^ 2 = x ^ 3 + x ^ 2 ↔ (y / x) ^ 2 = x + 1 := by
  sorry
```
:::

## Approfondimenti

- Spiega a un amico perché due curve con rette tangenti diverse in un punto non hanno un punto comune su $E$ dopo lo scoppiamento.
- Discuti con il tuo gruppo: una cuspide e un punto liscio si assomigliano dopo uno scoppiamento. Dove è finita l'informazione sulla cuspide?
- Spiega l'idea principale con parole tue: come fanno le molteplicità dei punti infinitamente vicini a dare sia un numero di intersezione sia un genere?
- Progetto: disegna la curva reale $y^2 = x^3 + tx^2$ e la sua trasformata stretta per diversi valori di $t$. Descrivi ciò che succede vicino a $E$ quando $t$ attraversa $0$.
