---
title: Esistenza della forma di Jordan
source: content/A2-advanced-linear-algebra/06-jordan-form/04-jor-existence.md
source_hash: "3ee81021"
translator: agent
reviewed_by: ""
---

Una catena di $N = T - \lambda$ è una lista $v_1, \dots, v_k$ con $N v_1 = 0$ e $N v_j = v_{j-1}$ per $j \geq 2$. In termini di $T$, ciò si scrive
$$ T v_1 = \lambda v_1, \qquad T v_j = \lambda v_j + v_{j-1} \quad (2 \leq j \leq k). $$
Quindi sul sottospazio generato dalla catena, la matrice di $T$ ha $\lambda$ sulla diagonale e uni subito sopra di essa. Queste matrici sono i blocchi della forma di Jordan.

::: definition def:jor-block (Blocco di Jordan)
Sia $\lambda$ un elemento di $F$ e $k \geq 1$. Il **blocco di Jordan** $J_k(\lambda)$ è la matrice $k \times k$ con $\lambda$ in ogni elemento diagonale, $1$ in ogni elemento $(i, i+1)$ e $0$ altrove:
$$ J_k(\lambda) = \begin{bmatrix} \lambda & 1 & & \\ & \lambda & \ddots & \\ & & \ddots & 1 \\ & & & \lambda \end{bmatrix} = \lambda I_k + N_k. $$
Qui $N_k = J_k(0)$ è lo shift nilpotente, con $N_k e_1 = 0$ e $N_k e_j = e_{j-1}$.
:::

::: lean def:jor-block
:::

Per $k = 1$ il blocco è la matrice $[\lambda]$ di dimensione $1 \times 1$. Il blocco $J_k(\lambda)$ ha un solo autovalore $\lambda$, il suo polinomio caratteristico e il suo polinomio minimo sono entrambi $(x - \lambda)^k$, e il suo autospazio è la retta di $e_1$. Quindi un blocco con $k \geq 2$ non è diagonalizzabile.

::: definition def:jor-form (Matrice di Jordan, forma di Jordan)
Una **matrice di Jordan** è una matrice a blocchi diagonali
$$ J = \begin{bmatrix} J_{k_1}(\lambda_1) & & \\ & \ddots & \\ & & J_{k_s}(\lambda_s) \end{bmatrix} = J_{k_1}(\lambda_1) \oplus \cdots \oplus J_{k_s}(\lambda_s), $$
in cui gli $\lambda_i$ non sono necessariamente distinti. Una **forma di Jordan** di un operatore $T$ è una matrice di Jordan che è la matrice di $T$ in una certa base di $V$. Una base di questo tipo è una base di Jordan per $T$. Una forma di Jordan di una matrice quadrata $A$ è una matrice di Jordan simile ad $A$.
:::

::: lean def:jor-form
:::

La @fig:jor-block-shape mostra lo schema. Gli unici elementi fuori dalla diagonale sono uni subito sopra di essa, e questi terminano a ogni confine tra due blocchi.

::: figure fig:jor-block-shape {fig=a2-jor-block-shape width=0.65}
La matrice di Jordan $J_3(2) \oplus J_1(2) \oplus J_2(-1) \oplus J_1(-1)$. La diagonale contiene gli autovalori. Ogni quadrato colorato è un blocco e, all'interno di un blocco, gli elementi immediatamente sopra la diagonale sono $1$. Tutti gli altri elementi sono $0$.
:::

::: theorem thm:jor-existence (Esistenza della forma di Jordan)
Sia $T$ un operatore su uno spazio a dimensione finita $V \neq \{0\}$ su $F$ e supponiamo che $\chi_T$ si spezzi su $F$. Allora $T$ ammette una forma di Jordan. In ogni forma di Jordan di $T$:

1. gli elementi diagonali sono gli autovalori di $T$, e ogni $\lambda$ appare tante volte quanto la sua molteplicità algebrica;
2. il numero di blocchi con autovalore $\lambda$ è la molteplicità geometrica di $\lambda$;
3. la dimensione del blocco più grande con autovalore $\lambda$ è l'esponente di $x - \lambda$ in $m_T$.
:::

::: proof
Per il @thm:jor-decomposition, $V = G_{\lambda_1} \oplus \dots \oplus G_{\lambda_k}$, e ogni $G_{\lambda_i}$ è invariante. Su $G_{\lambda_i}$ l'operatore $N_i = T - \lambda_i$ è nilpotente (@prop:jor-generalized-invariant), quindi $G_{\lambda_i}$ ammette una base a catene per $N_i$ (@thm:jor-nilpotent-structure). In questa base, la matrice di $N_i$ è una somma diretta di shift $N_{k}$, quindi la matrice di $T|_{G_{\lambda_i}} = \lambda_i + N_i$ è una somma diretta di blocchi $J_k(\lambda_i)$. L'unione di queste basi è una base di $V$, e in essa la matrice di $T$ è una matrice di Jordan.

Ora sia $J = J_{k_1}(\mu_1) \oplus \dots \oplus J_{k_s}(\mu_s)$ una qualsiasi forma di Jordan di $T$. È triangolare superiore, quindi $\chi_T = \chi_J = \prod_j (x - \mu_j)^{k_j}$, e la parte 1 segue. Per la parte 2, $J - \lambda I$ è a blocchi diagonali, con blocchi $J_{k_j}(\mu_j - \lambda)$. Un blocco con $\mu_j \neq \lambda$ è invertibile, e un blocco con $\mu_j = \lambda$ è lo shift $N_{k_j}$, il cui nucleo ha dimensione $1$. Quindi $\dim \ker (J - \lambda I)$ è il numero di blocchi con autovalore $\lambda$. Per la parte 3, un polinomio $p$ annulla $J$ esattamente quando annulla ogni blocco. Il polinomio minimo di $J_k(\mu)$ è $(x - \mu)^k$, quindi $p$ annulla $J$ esattamente quando ogni $(x - \mu_j)^{k_j}$ divide $p$. Il polinomio monico $p$ di grado minimo con questa proprietà ha, per ogni $\lambda$, l'esponente del blocco più grande con autovalore $\lambda$.
:::

::: lean thm:jor-existence
:::

::: example ex:jor-existence (Due forme di Jordan)
Per $A$ dell'@ex:jor-four, la base a catene dell'@ex:jor-chains è una base di Jordan. Con $S = [\, s_1 \mid s_2 \mid s_3 \mid s_4 \,]$, dove $s_1 = (1, 0, 1, 2)$, $s_2 = (0, -1, 0, -1)$, $s_3 = e_1$ e $s_4 = e_4$,
$$ S^{-1} A S = J_3(2) \oplus J_1(2) = \begin{bmatrix} 2 & 1 & 0 & 0 \\ 0 & 2 & 1 & 0 \\ 0 & 0 & 2 & 0 \\ 0 & 0 & 0 & 2 \end{bmatrix}. $$
L'autovalore $2$ ha molteplicità algebrica $4$, molteplicità geometrica $2$ (due blocchi) ed esponente $3$ in $m_A$ (il blocco più grande). Per $B$ dell'@ex:jor-three, la catena $(1, 0, 1), e_2$ di $B - 3I$ e l'autovettore $e_3$ danno $J_2(3) \oplus J_1(2)$.
:::

Il teorema permette di leggere $\chi_T$ e $m_T$ da una forma di Jordan. Fornisce anche di nuovo il criterio di diagonalizzabilità del Capitolo 5: $T$ è diagonalizzabile esattamente quando ogni blocco ha dimensione $1$, cioè quando $m_T$ non ha radici ripetute (@thm:minp-diagonalizable). Su $\mathbb{C}$ ogni polinomio caratteristico si spezza, quindi si ottiene la forma che la maggior parte dei testi enuncia.

::: corollary cor:jor-complex (Ogni matrice complessa ammette una forma di Jordan)
Ogni matrice quadrata complessa $A$ è simile a una matrice di Jordan: $A = S J S^{-1}$ per una $S$ complessa invertibile e una matrice di Jordan $J$.
:::

::: lean cor:jor-complex
:::

Una base di Jordan non è affatto unica. Nell'@ex:jor-chains si può sostituire $e_1$ con $e_1 + e_4$, oppure con $2 e_1$, e si ottiene un'altra catena di lunghezza $3$. Anche l'ordine dei blocchi è libero. La Sezione 6.5 dimostra che i blocchi stessi non cambiano: a meno del loro ordine, dipendono solo da $T$.

::: pitfall pit:jor-ones-position (Uni sopra o sotto)
Questo libro colloca gli uni di $J_k(\lambda)$ sopra la diagonale. Alcuni testi li pongono sotto. Le due convenzioni differiscono per l'inversione della base: se $P$ inverte l'ordine di $e_1, \dots, e_k$, allora $P^{-1} J_k(\lambda) P$ ha gli uni sotto la diagonale. Un teorema in una convenzione vale nell'altra dopo questo cambio di base.
:::

::: check chk:jor-existence
Scrivi una matrice di Jordan con $\chi = (x - 1)^3 (x + 2)^2$, $m = (x - 1)^2 (x + 2)$. È unica a meno dell'ordine dei blocchi?
:::
