---
title: "Collegamento: inclusione ed esclusione"
source: content/T1-elementary-number-theory/05-arithmetic-functions/08-arf-link-counting.md
source_hash: "32479f09"
translator: agent
reviewed_by: ""
---

Questa sezione mette in relazione l'inversione di Möbius con i metodi di conteggio di D1. I capitoli successivi non dipendono da essa.

## L'inversione di Möbius come inclusione ed esclusione {#sec:arf-inclusion link=D1}

Sia $n$ un intero con fattori primi distinti $p_1, \dots, p_r$. Per contare i $k \leq n$ coprimi con $n$, sia $A_i$ l'insieme dei multipli di $p_i$ in $\{1, \dots, n\}$. Per un insieme $S$ di indici, l'intersezione degli $A_i$ con $i \in S$ è l'insieme dei multipli di $d_S = \prod_{i \in S} p_i$, e ha $n/d_S$ elementi. Il [[inclusion-exclusion|principio di inclusione ed esclusione]] dà
$$
\varphi(n) = \sum_{S \subseteq \{1, \dots, r\}} (-1)^{|S|} \frac{n}{d_S} = \sum_{d \mid n} \mu(d) \frac{n}{d} ,
$$
poiché i numeri $d_S$ sono esattamente i divisori privi di quadrati di $n$, e $\mu(d_S) = (-1)^{|S|}$. Si ritrova la @prop:arf-phi-mobius; D1 la dimostra in questo modo.

La corrispondenza è generale. I divisori di un intero privo di quadrati $n = p_1 \cdots p_r$ corrispondono ai sottinsiemi di $\{1, \dots, r\}$, e $d \mid e$ esattamente quando il sottinsieme di $d$ è contenuto in quello di $e$. Con questa corrispondenza, l'inversione di Möbius sui divisori di $n$ è la formula di inclusione ed esclusione per i sottinsiemi. Per un $n$ con fattori quadrati, i divisori formano una griglia, come nella @fig:arf-divisor-lattice, e $\mu$ è il prodotto delle funzioni relative a ogni primo. Quindi $\mu(e/d)$ è non nullo solo quando $e/d$ è privo di quadrati, cioè quando $d$ si trova al più un passo sotto $e$ in ogni direzione della griglia.

Nel 1964 Rota notò che tutti e due sono casi di un'unica idea. Ogni [[partial-order|insieme parzialmente ordinato]] finito ha una funzione di Möbius, definita con un inverso come nel @thm:arf-convolution-group, e una formula di inversione. Per i sottinsiemi di un insieme dà il principio di inclusione ed esclusione, e per i divisori di $n$ dà la $\mu$ classica.

D1 conta tutte le collane, primitive o no, con le rotazioni di una circonferenza. Il conteggio è
$$
\frac{1}{n} \sum_{d \mid n} \varphi(d) \, a^{n/d} ,
$$
per il lemma di Burnside: la rotazione di $k$ posizioni fissa $a^{\gcd(k, n)}$ stringhe, e $\gcd(k, n) = n/d$ per esattamente $\varphi(d)$ valori di $k$. Per $a = 2$ e $n = 4$ ottieni $(16 + 4 + 2 \cdot 2)/4 = 6$: le 3 collane primitive della @sec:arf-mobius, insieme a $0000$, $1111$ e $0101$.
