---
title: Parentesi di matrici triangolari
source: content/A9-lie-algebras/03-nilpotent-solvable/01-nsol-opening.md
source_hash: "1fcd57f9"
translator: agent
reviewed_by: ""
---

In tutto il capitolo $k$ è un campo, ogni algebra di Lie è un'algebra di Lie su $k$ di dimensione finita e $V$ è uno spazio vettoriale su $k$ di dimensione finita. Scriviamo $E_{ij}$ per la matrice con $1$ nella riga $i$ e colonna $j$ e $0$ altrove. Come nel Capitolo 1, $\mathfrak{b}_n$ è l'algebra di Lie delle matrici triangolari superiori $n \times n$ e $\mathfrak{n}_n$ quella delle matrici strettamente triangolari superiori, per cui $\dim \mathfrak{b}_n = n(n + 1)/2$ e $\dim \mathfrak{n}_n = n(n - 1)/2$.

Partiamo da due matrici di $\mathfrak{b}_3$ su $\mathbb{Q}$:

$$
x = \begin{pmatrix} 1 & 2 & 0 \\ 0 & 3 & 4 \\ 0 & 0 & 5 \end{pmatrix}, \qquad y = \begin{pmatrix} 2 & 0 & 1 \\ 0 & 1 & 0 \\ 0 & 0 & 1 \end{pmatrix}, \qquad [x, y] = xy - yx = \begin{pmatrix} 0 & -2 & -4 \\ 0 & 0 & 0 \\ 0 & 0 & 0 \end{pmatrix}.
$$

Sia $xy$ sia $yx$ hanno diagonale $(2, 3, 5)$, quindi la diagonale si cancella nella parentesi. Questo vale per tutte le matrici triangolari superiori: l'elemento $(i, i)$ di $xy$ e di $yx$ è $x_{ii} y_{ii}$.

Poiché $E_{ij} E_{kl}$ è $E_{il}$ quando $j = k$ e $0$ altrimenti,

$$
[E_{ij}, E_{kl}] = \delta_{jk} E_{il} - \delta_{li} E_{kj},
$$

dove $\delta_{jk}$ vale $1$ per $j = k$ e $0$ altrimenti. Chiamiamo $j - i$ il livello di $E_{ij}$, per cui la diagonale ha livello $0$ e le unità matriciali strettamente triangolari superiori hanno livello almeno $1$. Un prodotto di unità matriciali di livelli $a$ e $b$ è $0$ oppure un'unità matriciale di livello $a + b$. Per $a \ge 0$ sia $N_a$ il sottospazio generato dalle unità matriciali di livello almeno $a$. Allora $N_a N_b \subseteq N_{a + b}$ e quindi $[N_a, N_b] \subseteq N_{a + b}$. Qui $N_0 = \mathfrak{b}_n$ e $N_1 = \mathfrak{n}_n$.

::: example ex:nsol-b3-derived (Le algebre derivate di $\mathfrak{b}_3$)
Sia $L = \mathfrak{b}_3$, di dimensione $6$. Per la regola sopra, $[L, L] \subseteq N_1 = \mathfrak{n}_3$. L'uguaglianza vale, poiché $E_{12} = [E_{11}, E_{12}]$, $E_{23} = [E_{22}, E_{23}]$ e $E_{13} = [E_{12}, E_{23}]$. Quindi $[L, L] = \mathfrak{n}_3$ ha dimensione $3$.

Inoltre $[\mathfrak{n}_3, \mathfrak{n}_3] \subseteq N_2$, la retta di $E_{13}$, e contiene $E_{13} = [E_{12}, E_{23}]$. Quindi è la retta $k E_{13}$, di dimensione $1$. La parentesi di $E_{13}$ con sé stesso è $0$, quindi il termine successivo è $0$. Le dimensioni sono $6, 3, 1, 0$.
:::

Se invece prendiamo le parentesi con tutto $L$ a ogni passo, i termini di $\mathfrak{b}_3$ si fermano a $\mathfrak{n}_3$, poiché $[\mathfrak{b}_3, \mathfrak{n}_3]$ contiene $E_{12}$, $E_{23}$ e $E_{13}$. Per $\mathfrak{n}_n$ anche questo secondo modo raggiunge $0$.

::: example ex:nsol-n4-lower (Parentesi con $\mathfrak{n}_4$)
Sia $L = \mathfrak{n}_4$, di dimensione $6$, generato da $E_{12}, E_{23}, E_{34}$ di livello $1$, $E_{13}, E_{24}$ di livello $2$ e $E_{14}$ di livello $3$. Intanto $[L, L] \subseteq N_2$ e contiene $E_{13} = [E_{12}, E_{23}]$, $E_{24} = [E_{23}, E_{34}]$ e $E_{14} = [E_{12}, E_{24}]$. Quindi $[L, L] = N_2$, di dimensione $3$.

Poi $[L, N_2] \subseteq N_3 = k E_{14}$ e $E_{14} = [E_{12}, E_{24}]$ vi appartiene. Quindi $[L, [L, L]] = k E_{14}$, di dimensione $1$. Infine $[L, k E_{14}] \subseteq N_4 = 0$. Le dimensioni sono $6, 3, 1, 0$.
:::

Le due sezioni seguenti trasformano i due modi in definizioni: algebre di Lie risolubili e nilpotenti.

::: check chk:nsol-opening
1. Calcola $[E_{11} + E_{23}, E_{12} + E_{33}]$ in $\mathfrak{b}_3$ e verifica che la sua diagonale sia $0$.
2. Quanto vale $[N_1, N_2]$ dentro $\mathfrak{n}_4$? Dai una base.
3. La retta $k E_{13}$ è un ideale di $\mathfrak{b}_3$?
:::
