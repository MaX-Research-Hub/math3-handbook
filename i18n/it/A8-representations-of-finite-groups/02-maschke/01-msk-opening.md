---
title: Uno scorrimento che non si spezza
source: content/A8-representations-of-finite-groups/02-maschke/01-msk-opening.md
source_hash: "162ad18f"
translator: agent
reviewed_by: ""
---

Una sottorappresentazione $W$ di $V$ ha un complemento invariante quando $V = W \oplus U$ per una sottorappresentazione $U$.

## Lo scambio sui numeri reali

Il gruppo $C_2 = \{1, s\}$ agisce su $\mathbb{R}^2$ con $s(x, y) = (y, x)$. La retta $W$ di $(1, 1)$ è una sottorappresentazione. Per trovare un complemento, si parte da una qualsiasi proiezione su $W$, per esempio $\pi(x, y) = (x, x)$. La sua immagine è $W$, e $\pi$ è l'identità su $W$, ma il suo nucleo è l'asse $y$, che $s$ porta sull'asse $x$. Quindi $\pi$ non è un'applicazione equivariante: $s\pi \neq \pi s$. Ora si fa la media di $\pi$ sul gruppo:
$$ \bar{\pi} = \tfrac{1}{2}\left(\pi + s\pi s^{-1}\right), \qquad s\pi s^{-1}(x, y) = s\pi(y, x) = (y, y), \qquad \bar{\pi}(x, y) = \left(\tfrac{x + y}{2}, \tfrac{x + y}{2}\right) . $$
L'applicazione $\bar{\pi}$ ha tre proprietà. La sua immagine è $W$. È l'identità su $W$, poiché lo sono sia $\pi$ sia $s\pi s^{-1}$. Infine commuta con $s$, poiché $s\bar{\pi}s^{-1} = \tfrac{1}{2}(s\pi s^{-1} + \pi) = \bar{\pi}$. Quindi $\bar{\pi}$ è una proiezione su $W$ e un'applicazione equivariante, e il suo nucleo, la retta $U$ di $(1, -1)$, è una sottorappresentazione per la @prop:rgal-kernel-image. Così $\mathbb{R}^2 = W \oplus U$.

## Lo scorrimento sul campo con due elementi

Il gruppo $C_2 = \{1, g\}$ agisce su $\mathbb{F}_2^2$ con lo scorrimento $g \mapsto A = \begin{pmatrix} 1 & 1 \\ 0 & 1 \end{pmatrix}$, e sia $W$ la retta di $e_1$. Qualsiasi proiezione su $W$ ha la forma $\pi(x, y) = (x + cy, 0)$ per un certo $c \in \mathbb{F}_2$. Poiché $A^{-1} = A$,
$$ A\pi A^{-1}(x, y) = A\pi(x + y, y) = (x + y + cy, 0), \qquad \pi + A\pi A^{-1} = \begin{pmatrix} 2 & 1 + 2c \\ 0 & 0 \end{pmatrix} = \begin{pmatrix} 0 & 1 \\ 0 & 0 \end{pmatrix} . $$
La somma commuta con $A$, ma su $W$ è $2 = 0$ volte l'identità, quindi annulla $W$ invece di fissarla. Su $\mathbb{R}$ abbiamo diviso la somma per $2 = |C_2|$. In $\mathbb{F}_2$ non si può dividere per $2$. La colpa non è del metodo: per la @sec:rgal-small non esiste un complemento invariante di $W$. La somma dei coniugati di una proiezione è $|G|$ volte l'identità su $W$, e l'intero capitolo ruota attorno al fatto che $|G|$ sia invertibile in $k$.

## Rappresentazioni completamente riducibili

::: definition def:msk-completely-reducible (Rappresentazione completamente riducibile)
Una rappresentazione $V$ di $G$ su $k$ è **completamente riducibile** quando è una somma diretta $V = V_1 \oplus \dots \oplus V_m$ di sottorappresentazioni irriducibili. La rappresentazione nulla è la somma vuota.
:::

::: lean def:msk-completely-reducible
:::

Per il @thm:rgal-modules una rappresentazione è un $k[G]$-modulo, e $V$ è completamente riducibile esattamente quando questo modulo è semisemplice. Quindi il @thm:ssm-equivalent si applica: $V$ è completamente riducibile esattamente quando ogni sottorappresentazione di $V$ ha un complemento invariante. Lo scambio è completamente riducibile, poiché $\mathbb{R}^2 = W \oplus U$. Lo scorrimento su $\mathbb{F}_2$ non lo è, poiché la sua unica sottorappresentazione irriducibile è $W$, e $W \neq \mathbb{F}_2^2$. Una sottorappresentazione e un quoziente di una rappresentazione completamente riducibile sono completamente riducibili, per la @prop:ssm-sub-quotient.

## Lo scorrimento come modulo su un anello di polinomi

Il gruppo $C_2$ è ciclico, quindi una rappresentazione di $C_2$ è una matrice $A$ con $A^2 = I$. A4 studia una matrice attraverso il modulo $V_A$ su $k[x]$, con $f \cdot v = f(A)v$ (@def:canf-module-of-operator). Il polinomio $x^2 - 1$ annulla $V_A$, e $k[C_2] \cong k[x]/(x^2 - 1)$.

- Per lo scambio su $\mathbb{R}$, $x^2 - 1 = (x - 1)(x + 1)$ ha due radici distinte, e $V_s \cong \mathbb{R}[x]/(x - 1) \oplus \mathbb{R}[x]/(x + 1)$. Queste sono le rette $W$ e $U$.
- Per lo scorrimento su $\mathbb{F}_2$, $x^2 - 1 = (x + 1)^2$. Il vettore $e_2$ genera $V_A$, poiché $(A + I)e_2 = e_1$, quindi $V_A \cong \mathbb{F}_2[x]/((x + 1)^2)$. Questo è un divisore elementare nella forma del @thm:snf-elementary. Il modulo è indecomponibile, ma non è semplice.

Quindi per i gruppi ciclici il teorema di struttura di A4, Capitolo 9, vede già la differenza. Per un gruppo che non è ciclico, una rappresentazione non è una singola matrice, e quando $G$ non è abeliano, $k[G]$ non è nemmeno commutativo. Il teorema di Maschke prende il posto del teorema di struttura: non descrive tutti i moduli, ma afferma che tutti essi sono semisemplici quando la caratteristica non divide $|G|$.

::: check chk:msk-opening
1. Per lo scambio, fai la media della proiezione $\pi(x, y) = (y, y)$ su $W$. Ottieni lo stesso $\bar{\pi}$?
2. Su $\mathbb{F}_3$, lo scorrimento $A$ ha ordine $3$. $\pi + A\pi A^{-1} + A^2\pi A^{-2}$ è l'identità su $W$, oppure $0$?
3. La rappresentazione $g \mapsto -1$ di $C_2$ su $\mathbb{R}$ è completamente riducibile?
:::
