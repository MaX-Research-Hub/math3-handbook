---
title: Metodi di Taylor
source: content/C1-numerical-analysis/10-one-step-methods/03-osm-taylor.md
source_hash: "1a09fe3b"
translator: agent
reviewed_by: ""
---

Il metodo di Eulero è il [[taylor-polynomial|polinomio di Taylor]] di grado 1 della soluzione: $y(t + h) \approx y(t) + h y'(t)$, con $y'(t) = f(t, y(t))$. Un polinomio di Taylor di grado superiore fornisce un metodo di ordine superiore, se sappiamo calcolare le derivate superiori di $y$ a partire da $f$.

## Derivate lungo una soluzione

Sia $y$ soluzione di $y' = f(t, y)$ e sia $f$ con derivate parziali continue. Per la regola della catena,
$$ y'' = \frac{\partial f}{\partial t} + \frac{\partial f}{\partial y} \, f , $$
dove $\partial f / \partial y$ è la matrice jacobiana e tutte le funzioni sono valutate in $(t, y(t))$. In generale, definiamo le funzioni $f^{[k]}$ su $[t_0, T] \times \mathbb{R}^{n}$ mediante
$$ f^{[0]} = f , \qquad f^{[k + 1]} = \frac{\partial f^{[k]}}{\partial t} + \frac{\partial f^{[k]}}{\partial y} \, f . $$ {#eq:osm-total-derivative}
Allora $y^{(k + 1)}(t) = f^{[k]}(t, y(t))$, per induzione e per la regola della catena: se $y^{(k + 1)} = f^{[k]}(t, y)$, allora $y^{(k + 2)} = \partial_t f^{[k]} + (\partial_y f^{[k]}) \, y'$, e $y' = f$.

::: definition def:osm-taylor (Metodo di Taylor)
Il **metodo di Taylor** di ordine $p$ è il metodo a un passo con
$$ \Phi(t, y; h) = \sum_{k = 1}^{p} \frac{h^{k - 1}}{k!} f^{[k - 1]}(t, y) , \qquad y_{n + 1} = y_n + h f(t_n, y_n) + \frac{h^{2}}{2} f^{[1]}(t_n, y_n) + \dots + \frac{h^{p}}{p!} f^{[p - 1]}(t_n, y_n) . $$ {#eq:osm-taylor}
:::

::: lean def:osm-taylor
:::

::: proposition prop:osm-taylor-order (Ordine dei metodi di Taylor) {lean="none: the proof needs the total derivatives of f along a solution up to order p, which Mathlib does not have in this form"}
Se $f$ ha derivate parziali continue di tutti gli ordini fino a $p$ su $[t_0, T] \times \mathbb{R}^{n}$, il metodo di Taylor di ordine $p$ ha ordine $p$.
:::

::: proof
La soluzione $y$ ha $p + 1$ derivate continue, con $y^{(k)} = f^{[k - 1]}(t, y)$. Per il teorema di Taylor con il resto di Lagrange (@thm:taylor-lagrange), per ogni componente $i$
$$ y_i(t_n + h) = \sum_{k = 0}^{p} \frac{h^{k}}{k!} y_i^{(k)}(t_n) + \frac{h^{p + 1}}{(p + 1)!} y_i^{(p + 1)}(\xi_i) . $$
La somma fino a $k = p$ è $y_i(t_n) + h \Phi_i(t_n, y(t_n); h)$. Quindi $\lvert \tau_{n + 1} \rvert \le h^{p + 1} \max \lvert y^{(p + 1)} \rvert / (p + 1)!$ nella norma del massimo, e il massimo sull'intervallo compatto $[t_0, T]$ è finito.
:::

Esempio: per $y' = y^{2}$ si ha $f^{[1]} = 2 y \cdot y^{2} = 2 y^{3}$, e per induzione $f^{[k]} = (k + 1)! \, y^{k + 2}$. Il metodo di Taylor di ordine $p$ è
$$ y_{n + 1} = y_n + h y_n^{2} + h^{2} y_n^{3} + \dots + h^{p} y_n^{p + 1} . $$
Con $y_0 = 1$ e $h = 0.1$, il metodo di ordine 2 dà $y_1 = 1.11$ e il metodo di ordine 4 dà $y_1 = 1.1111$. La soluzione $1/(1 - t)$ ha $y(0.1) = 1.1111\ldots$, quindi gli errori locali sono $1.1 \cdot 10^{-3}$ e $1.1 \cdot 10^{-5}$, vicini a $h^{3}$ e $h^{5}$.

## Perché i metodi di Taylor sono raramente usati

Per l'equazione scalare la derivata successiva è già lunga:
$$ f^{[2]} = f_{tt} + 2 f_{ty} f + f_{yy} f^{2} + f_y (f_t + f_y f) . $$
Il numero di termini cresce rapidamente con $k$ e, per un sistema, ogni termine è un vettore costruito da jacobiane e tensori di derivate superiori di $f$. Un programma per un metodo di Taylor di ordine elevato richiede quindi codice per queste derivate. Non può funzionare con una scatola nera che restituisce solo $f(t, y)$, che è ciò che offre la maggior parte dei programmi.

La [differenziazione automatica]{.idx} calcola i coefficienti di Taylor di $y(t_n + s) = \sum_{k} a_k s^{k}$ direttamente dal programma di $f$, mediante regole per somme, prodotti e le funzioni standard [@griewank2008]. Per $y' = y^{2}$ la regola del prodotto dà
$$ (k + 1) \, a_{k + 1} = \sum_{j = 0}^{k} a_j a_{k - j} , \qquad a_0 = y_n , $$
quindi i coefficienti fino al grado $p$ costano $O(p^{2})$ operazioni e non serve alcuna formula per $f^{[k]}$. I metodi di Taylor di ordine 20 o 30 calcolati in questo modo vengono usati dove è necessaria un'accuratezza elevata, per esempio per orbite lunghe in meccanica celeste, e nei metodi intervallari che dimostrano stime rigorose per le soluzioni.

::: check chk:osm-taylor
1. Scrivi il metodo di Taylor di ordine 2 per $y' = -y + t$.
2. Per $y' = y$, dimostra che il metodo di Taylor di ordine $p$ dà $y_{n + 1} = (1 + h + \dots + h^{p}/p!) \, y_n$.
3. Per $y' = y^{2}$, calcola $a_3$ dalla ricorrenza e confrontalo con $f^{[2]} / 3!$.
:::
