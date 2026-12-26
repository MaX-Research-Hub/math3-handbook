---
title: "Collegamento: la funzione principale della meccanica"
source: content/N9-partial-differential-equations/09-hamilton-jacobi-equation/10-phj-link-c8.md
source_hash: "7b9d282a"
translator: agent
reviewed_by: ""
---

## La funzione principale della meccanica {#sec:phj-c8-link link=C8}

Questa sezione facoltativa collega il capitolo a C8, *Meccanica classica*. Il resto del libro non la usa.

Un sistema meccanico con posizioni $x \in \mathbb{R}^n$ ha una lagrangiana $L(q, x)$, funzione della velocità $q$ e della posizione. L'azione di un percorso $\xi(\tau)$, $0 \le \tau \le t$, è $\int_0^t L(\xi', \xi) \, d\tau$. Quando i moti sono descritti da una hamiltoniana $H(p, x)$, soddisfano l'@eq:phj-hamilton, e l'azione lungo un moto cresce al tasso $p \cdot D_pH - H = L$. Quindi le caratteristiche di $u_t + H(\nabla u, x) = 0$ sono i moti del sistema. Il valore $u$ all'arrivo è $g$ alla partenza più questa azione. La funzione principale di Hamilton è l'azione del moto da $y$ a $x$ nel tempo $t$, come funzione di $x$, $y$ e $t$. Per $H = H(p)$ vale $tL\big( \frac{x - y}{t} \big)$.

In questo caso i percorsi rettilinei sono quelli migliori. Per un percorso $\xi$ di classe $C^1$ da $y$ a $x$ la disuguaglianza di Jensen per la funzione convessa $L$ dà
$$ \frac1t \int_0^t L(\xi'(\tau)) \, d\tau \ge L\Big( \frac1t \int_0^t \xi'(\tau) \, d\tau \Big) = L\Big( \frac{x - y}{t} \Big) . $$
Perciò la formula di Hopf-Lax è il minimo di $g(\xi(0)) + \int_0^t L(\xi') \, d\tau$ su tutti i percorsi di classe $C^1$ che terminano in $x$.

La meccanica usa l'equazione nella direzione opposta. Si cerca una famiglia di soluzioni $S(x, t; a)$ con $n$ parametri, che si chiama integrale completo. Per $H = H(p)$ i piani $S = a \cdot x - tH(a)$ formano una famiglia di questo tipo. Per il teorema di Jacobi le equazioni $\frac{\partial S}{\partial a_k} = b_k$ danno allora tutti i moti. Qui diventano $x - tDH(a) = b$, le rette dell'@eq:phj-lines. Per $b = 0$ questa è la condizione dell'@eq:phj-envelope per un inviluppo. C8 dimostra il teorema.
