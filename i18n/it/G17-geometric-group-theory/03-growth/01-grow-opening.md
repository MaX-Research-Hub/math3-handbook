---
title: Contare le palle
source: content/G17-geometric-group-theory/03-growth/01-grow-opening.md
source_hash: "af4cf399"
translator: agent
reviewed_by: ""
---

La tabella mostra $b(n)$ per cinque gruppi. I primi quattro sono nella @sec:wmet-gallery, con i loro generatori usuali. Il gruppo $\mathfrak{G}$ è il gruppo di Grigorchuk con quattro generatori di ordine $2$, e la @sec:grow-intermediate lo definisce.

| $n$ | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| $\mathbb{Z}^2$ | 5 | 13 | 25 | 41 | 61 | 85 | 113 | 145 | 181 |
| $H(\mathbb{Z})$ | 5 | 17 | 53 | 135 | 299 | 593 | 1069 | 1793 | 2845 |
| $L_2$ | 4 | 10 | 22 | 44 | 84 | 155 | 278 | 490 | 850 |
| $\mathfrak{G}$ | 5 | 11 | 23 | 40 | 68 | 108 | 176 | 271 | 427 |
| $F_2$ | 5 | 17 | 53 | 161 | 485 | 1457 | 4373 | 13121 | 39365 |

Per $n$ piccolo i numeri non mostrano quale gruppo alla lunga cresca più in fretta. Per $n = 9$ il gruppo di Heisenberg è davanti al gruppo del lampionaio. Ma le palle di $L_2$ crescono come $1.618^n$ (@ex:grow-lamplighter), mentre le palle di $H(\mathbb{Z})$ crescono solo come una potenza di $n$.

Quale potenza? Una matrice in $H(\mathbb{Z})$ ha tre coordinate, quindi ti aspetti $n^3$. I numeri dicono un'altra cosa. Se $b(n)$ è vicino a $cn^d$, allora $b(2n)/b(n)$ è vicino a $2^d$. Per $\mathbb{Z}^2$ si ha $b(8)/b(4) = 3.54$, che tende a $2^2$ al crescere di $n$. Per $H(\mathbb{Z})$ un calcolatore trova
$$ b(12) = 8871 , \qquad b(24) = 141225 , \qquad \log_2 \frac{b(24)}{b(12)} = 3.993 . $$
Quindi la potenza è $4$. Il motivo è l'elemento $z = [x, y]$: con $4n$ passi si raggiunge $z^{n^2}$ per la @prop:wmet-heisenberg-centre. Nella direzione di $z$ la palla ha dimensione $n^2$ e non $n$, e $1 + 1 + 2 = 4$.

Una relazione breve come $yx = xyz^{-1}$ rende molte parole uguali, e allora $b(n)$ resta piccola. Ecco la domanda di questo capitolo. *Quali gruppi hanno palle che crescono al più come una potenza di $n$?* Il gruppo di Heisenberg è nilpotente. Vedremo che questo non è un caso.

::: check chk:grow-opening
1. Calcola $\log_2 (b(8)/b(4))$ per $H(\mathbb{Z})$ e per $F_2$ dalla tabella. Quale dei due numeri cresce se prendi $b(2n)/b(n)$ per $n$ più grande?
2. $b(n)$ è al più $1 + 4 + 4 \cdot 3 + \dots + 4 \cdot 3^{n-1}$ per ogni gruppo con generatori $x^{\pm 1}, y^{\pm 1}$? Perché?
:::
